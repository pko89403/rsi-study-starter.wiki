# 로컬 LM Studio

기본 경로는 OpenRouter의 gpt-4.1-nano(provider 고정)입니다.
로컬 LM Studio로 돌리면 모델 자체가 달라지므로(평가 조건 3), 결과는 "참고 실험"입니다. 결과 표 "전제 조건"에 "로컬 LM Studio, <모델>"을 적습니다.

로컬 모델로 돌리면 양자화가 달라 점수가 몇 문제 다를 수 있습니다.
결과 표 "전제 조건"에 "로컬 LM Studio, <모델 파일>"을 적습니다.

## 설정 (Apple Silicon Mac에서 확인)

**1. LM Studio 설치**

[LM Studio](https://lmstudio.ai)를 설치하면 `lms` CLI가 같이 들어옵니다.

**2. 모델 받기**

검색어(`lms get qwen2.5-7b-instruct`)는 staff pick만 찾아서 실패합니다.
Hugging Face 주소를 그대로 씁니다. 약 4.3GB입니다.

```bash
lms get https://huggingface.co/mlx-community/Qwen2.5-7B-Instruct-4bit -y
```

- Apple Silicon이 아니면 LM Studio 앱의 검색에서 Qwen2.5-7B-Instruct의 GGUF 버전을 받습니다.
- 다운로드가 중간에 끊기면 같은 명령을 다시 실행합니다. 이어서 받습니다.

**3. 서버 켜고 모델 로드**

```bash
lms server start
lms load qwen2.5-7b-instruct -c 16384    # 출력의 identifier 를 LLM_MODEL 에 쓴다
curl http://localhost:1234/v1/models
```

- `-c 16384`(context 길이)를 꼭 줍니다.
- 기본값(8192)이면 Improver 프롬프트(1.4k~2.3k토큰, 주차가 갈수록 늘어남)와 출력 상한(`improver_max_tokens` 4096)이 넘칠 수 있습니다.
- 7B 기준 context 16384의 KV 캐시는 계산상 슬롯당 약 0.9GB입니다.

**4. `.env`**

```bash
LLM_BASE_URL=http://localhost:1234/v1
LLM_API_KEY=none
LLM_MODEL=qwen2.5-7b-instruct
LLM_CONCURRENCY=1
```

**5. 확인**

`make round N=1`이 `logs/rounds.jsonl`에 한 줄을 남기면 끝입니다.

## 실측 (M4, 24GB, MLX 4bit, 병렬 1)

- v0 test: 134/200 (3회 모두 134). 교체 전 데이터 기준이며, 같은 데이터에서 OpenRouter Qwen2.5-7B는 130/200이었습니다.
- 1 round: 약 3.8분(226초, LLM 호출 22회).
- Improver가 같은 블록을 반복하다 출력 상한까지 쓰면 그 호출 하나가 몇 분 걸립니다. 그 patch는 parse 실패로 거부됩니다.

## Improver만 다른 모델로 (참고 실험)

Improver 모델 교체는 평가 조건 3을 바꾸는 일이라, 표에 넣으려면 전원이 함께 정합니다.
혼자 비교해 보려면 `.env`에 `IMPROVER_LLM_*`를 더합니다. SQL agent는 `LLM_*` 설정 그대로입니다.

```bash
IMPROVER_LLM_BASE_URL=http://localhost:1234/v1
IMPROVER_LLM_MODEL=<lms load 출력의 identifier>
```

- 추론 모델(Qwen3, gpt-oss)은 `config.yaml`의 `improver_max_tokens`를 8192~16384로 올립니다.
- 메모리: 7B(4.3GB)와 함께 올리므로, 24GB Mac에서는 Improver가 12GB 안팎까지가 현실적입니다.
- 후보 모델이 `code` 블록 patch를 낼 수 있는지는 `uv run python -m scripts.probe_code_block --n 20 --model <id> --base-url http://localhost:1234/v1`로 잽니다.
