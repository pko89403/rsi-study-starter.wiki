# 로컬 LM Studio

기본 경로는 OpenRouter(provider 고정)입니다. 로컬 모델로 돌리면 양자화가 달라 점수가 몇 문제 다를 수 있으니, 결과 표 "전제 조건"에 "로컬 LM Studio, <모델 파일>"을 적습니다.

## 설정 (Apple Silicon Mac에서 확인)

1. [LM Studio](https://lmstudio.ai)를 설치하면 `lms` CLI가 같이 들어옵니다.
2. 모델을 받습니다. 검색어(`lms get qwen2.5-7b-instruct`)는 staff pick만 찾아서 실패하므로 Hugging Face 주소를 그대로 씁니다. 약 4.3GB입니다.
   ```bash
   lms get https://huggingface.co/mlx-community/Qwen2.5-7B-Instruct-4bit -y
   ```
   Apple Silicon이 아니면 LM Studio 앱의 검색에서 Qwen2.5-7B-Instruct의 GGUF 버전을 받습니다.
3. 서버를 켜고 모델을 로드합니다.
   ```bash
   lms server start
   lms load qwen2.5-7b-instruct      # 출력의 identifier 를 LLM_MODEL 에 쓴다
   curl http://localhost:1234/v1/models
   ```
4. `.env`:
   ```bash
   LLM_BASE_URL=http://localhost:1234/v1
   LLM_API_KEY=none
   LLM_MODEL=qwen2.5-7b-instruct
   LLM_CONCURRENCY=1
   ```
5. 확인: `make round N=1` 이 `logs/rounds.jsonl`에 한 줄을 남기면 끝입니다.

## 실측 (MLX 4bit, 병렬 1)

- v0 test: 134/200 (1회). OpenRouter 기준 130/200과 몇 문제 차이입니다.
- 1 round: 약 3.8분(226초, LLM 호출 22회). round 1 patch가 `FEWSHOT_IDS`를 지워 agent가 죽었고 `rejected_by=error`로 거부됐습니다. 7B Improver에서 흔한 실패입니다.
- 다운로드가 중간에 끊기면 같은 명령을 다시 실행하면 이어서 받습니다.
