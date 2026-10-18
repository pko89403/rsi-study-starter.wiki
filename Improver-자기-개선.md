# Improver 자기 개선 (RSI 층)

참가자가 hook에 method를 넣으면, Improver agent가 그 method의 **파라미터(KNOBS)**를 스스로 다듬습니다.

- 사람: "무엇을 할지" (hook 코드, method 구조)
- Improver agent: "얼마나·어떻게 할지" (파라미터 값)
- 채택: 참가자 본인이 판정 카드를 보고 정합니다.

Survey 기준으로는 "bounded self-refinement + Improver 방법 수준의 재귀적 자기수정(깊이 1), 승격은 사람이 확인"입니다. test·`rules_v0`·데이터·guard·최종 판정은 고정이라 open-ended RSI는 아닙니다.

## 세 층

그림은 [README](https://github.com/pko89403/rsi-study-starter#readme) 맨 위 "starter 구성"에 있습니다. 사람은 hook 코드를, Improver agent는 SQL agent의 EVOLVE-BLOCK과 자기 파라미터 값을 고칩니다. 판정은 고정 kernel이 합니다.

고정 파일은 세 겹으로 지킵니다: 코딩 어시스턴트 차단(`.claude/settings.json`·`AGENTS.md`), 실행 전 `ruler-vN` tag 비교(다르면 `make round`·`make test`·`make meta-*`가 멈춤), round마다 남는 `anchors_sha`. 자세한 것은 [README §6](https://github.com/pko89403/rsi-study-starter#6-고정인-것과-자유인-것).

## 파라미터(KNOBS) 계약

hook 파일에 선언합니다. 타입과 범위를 적으면 kernel이 검사합니다.

```python
# hooks/build_prompt.py
KNOBS = {
    "n_wrong":   ("int", 3, 20, 10),              # (타입, 최소, 최대, 기본값)
    "show_pool": ("int", 0, 20, 12),
    "guidance":  ("str", 400, ""),                # (타입, 최대 길이, 기본값)
    # "mode":    ("enum", ["all", "rejected_only"], "all")
    # "strict":  ("bool", False)
}
KNOB_DOCS = {   # Improver LLM이 읽는 설명. 무엇을 바꾸는 파라미터인지 한 줄
    "n_wrong": "how many wrong validation examples the patch prompt shows",
    "show_pool": "how many few-shot pool candidates the patch prompt lists",
    "guidance": "an instruction sentence added to the patch prompt",
}

def build_prompt(ctx):
    n = ctx.improver.get("n_wrong", 10)      # 현재 값. 없으면 기본값
    ...
```

- 값은 `knobs/incumbent.py`의 `IMPROVER = {...}`에 있습니다. 데이터만 있고 실행되지 않습니다 (`literal_eval` + 스키마 검사).
- 범위 밖 값, 모르는 이름은 기본값으로 되돌리고 경고를 찍습니다.
- 주차가 쌓이면 파라미터도 쌓입니다. 3주차 파라미터를 7주차에 다시 조절할 수 있습니다.
- `ctx.seed`(round 번호)로 오답 표본을 섞습니다. temperature 0에서 같은 patch가 반복되는 것을 막는 장치입니다.

## 명령

| 명령 | 하는 일 | 비용 |
|---|---|---|
| `make meta-propose` | Improver LLM이 파라미터 1~2개를 바꾼 수정안을 `knobs/challenger.py`에 씁니다. 가설 한 줄을 붙입니다. 가장 오래 안 바꾼 파라미터를 반드시 포함합니다 | LLM 1~3회 |
| `make meta-eval [FILE=...] [N=60] [SEED=0]` | 기존 값 vs 수정안 짝 비교 → 판정 카드 | LLM 약 5,000회, $1~2, 10~15분 |
| `make meta-adopt [FILE=...] [FORCE=1 REASON="..."]` | 수정안을 incumbent로 채택하고 commit | 없음 |

동료가 공유한 수정안은 `FILE=`로 받아 **내 환경에서** 다시 잽니다. 숫자를 합치지 않습니다. 같은 method라도 hook 구현과 champion이 다르면 효과가 다르기 때문입니다.

## `meta-eval`이 하는 일

1. **사전 검사:** 두 버전의 Improver 프롬프트가 모든 상황에서 같으면 `NULL`. `diagnose`·`build_prompt`·`propose`가 바뀐 파라미터를 읽지 않는 것입니다.
2. **상황 만들기:** 내 archive에서 parent 최대 6개(champion, 실제 patch의 출발점)를 고르고, seed로 오답 표본을 섞어 서로 다른 상황 N개(기본 60)를 만듭니다. 서로 다른 parent가 3개 미만이면 `HOLD`.
3. **제안:** 상황마다 기존 값과 수정안으로 각각 patch를 받습니다 (진단 + 제안, 사전 검사 포함).
4. **평가:** 서로 다른 patch만 validation 100문제로 잽니다. 점수는 `rules_v0` 순증. 무효 patch(형식 오류, no-op, guard)는 0점(ITT).
5. **판정:**
   - 효과: 상황별 차이 d = 순증(수정안) − 순증(기존)에 sign-flip 검정, 단측 α = 0.05 / (이번 주 판정 횟수).
   - 유효성: 유효 patch 비율이 떨어지지 않았는지 (McNemar식, p > 0.10).

## 판정 카드 예

```
meta-eval   challenger=7b95d7d0 (knobs/challenger.py)  vs  incumbent=52cedce7
바꾼 파라미터  {'diagnose_n': 20}
상황        서로 다른 상황 58개 / parent 4개   Improver 호출 232회
1단계       같은 patch 12%   유효 patch I/C = 41/44   유효성 악화 p=0.820 [PASS]
효과        평균 순증 차이 = +0.41   sign-flip p = 0.031 (기준 0.050, 이번 주 1번째 판정)
보조        kernel accept 가능 patch I/C = 2/5
판정        ADOPT-RECOMMENDED   (채택 권고: make meta-adopt)
```

| 라벨 | 뜻 | 기본 행동 |
|---|---|---|
| `ADOPT-RECOMMENDED` | 수정안이 통계적으로 낫고 유효성도 유지됨 | 채택 권고 |
| `KEEP` | 차이를 확인할 수 없음. 효과가 작은 수정안에서 자주 나옵니다. 다음 제안은 다른 파라미터를 시도합니다 | 기존 유지. 그래도 채택하려면 `FORCE=1 REASON="..."` |
| `REJECT` | 수정안이 더 나쁘거나 유효 patch 비율이 떨어짐 | 채택 안 함 |
| `NULL` | `diagnose`·`build_prompt`·`propose`가 그 파라미터를 읽지 않음 | 이 세 hook에서 `ctx.improver`로 읽거나, 다른 hook의 값이면 상수로 바꾼다 |
| `COSMETIC` | 두 버전의 patch가 80% 이상 같음 | 파라미터가 실제 동작을 바꾸지 않음 |
| `MECH-FAIL` | 둘 다 유효 patch를 하나도 못 냄 | hook·프롬프트부터 확인 |
| `HOLD` | 서로 다른 parent가 3개 미만 | `make round`를 더 돌린 뒤 |

- 상황 60개 기준(시뮬레이션 추정): 효과 없는 수정안을 채택할 확률 약 5%, +0.5 효과 검출력 약 0.74, +0.3은 약 0.45.
- 상황이 적으면 p의 최솟값이 커서 ADOPT가 나올 수 없습니다 (4개면 최소 0.0625). N=60을 권합니다.

## 기록과 8주차

- `logs/improver_ledger.jsonl`: 모든 제안·판정·채택(FORCE 사유 포함). 결과 표 7번 칸의 근거입니다.
- `rounds.jsonl`의 `improver_sha`: 그 round가 어느 파라미터 값으로 돌았는지.
- 8주차: `make meta-eval FILE=knobs/v0.py SEED=9000`. `knobs/v0.py`는 처음 방법(파라미터 기본값)이고 repo에 들어 있습니다.
  v0가 수정안 자리에 들어가므로, `REJECT`면 지금 Improver가 v0보다 낫다는 뜻이고 `KEEP`이면 차이가 없다는 뜻입니다. 차이가 없어도 그대로 보고합니다.

## 파라미터로 두지 않는 것

- `diagnose`·`build_prompt`·`propose` 밖 hook의 값: `meta-eval`은 이 세 hook만 실행하므로 다른 hook(`review_patch`, `after_screen`, `after_eval`, `select_parent` 등)의 값은 효과를 잴 수 없습니다. hook 안 상수로 둡니다. `KNOBS`로 선언해도 `make meta-propose`가 후보에서 빼고 알려 줍니다.
- temperature: 코드에서 0으로 고정합니다 (평가 조건 3).
- 목표 문장(`loop/prompts/patch.md`): 방향 설정은 사람 몫입니다.
- accept 문턱, `editable_blocks`, 고정 파일: kernel.
- 블록·오답 유형 자기 선택(`hooks/on_round_start.py`의 `SELF_SELECT`, `build_prompt.py`의 `TARGET_ERROR_CLASS`): `meta-eval`은 round 시작을 재현하지 않아 효과를 잴 수 없습니다. hook 상수로 둡니다.
