# rsi-study-starter wiki

설치, 매주 할 일, hook 10개, 고정·자유 범위는 [README](https://github.com/pko89403/rsi-study-starter#readme)에 있습니다.
이 위키는 README에서 링크하는 자세한 내용(데이터 형식·구성, RSI 층, 결과 표, 로드맵)과 설계 배경을 다룹니다. 같은 내용은 한 곳에만 둡니다.

매주 할 일은 코딩 어시스턴트에게 "N주차 시작, method: ..."라고 하면 repo의 `AGENTS.md` 절차대로 진행됩니다. 운영자 작업은 없습니다.

| 페이지 | 내용 |
|---|---|
| [주차별 로드맵](주차별-로드맵) | 매주 흐름 그림, 주차별 method 예, 4주차 `code` 블록(노드 본문·`route`) 예 |
| [결과 표](결과-표) | 매주 채우는 7칸과 읽는 법 |
| [설계 이유](설계-이유) | 과제·데이터·지표·모델·loop 규칙을 이렇게 정한 이유 |
| [데이터 형식](데이터-형식) | 문제·pool·예측·patch·`rounds.jsonl` 형식, 상태 파일, Spider 확인 결과 |
| [데이터 구성](데이터-구성) | 고정 데이터를 어떻게 골랐나: 주차별 고칠 문제, validation·test 같은 비율, gold 오류 제외, v0 |
| [Improver 자기 개선](Improver-자기-개선) | RSI 층: 파라미터(KNOBS) 계약, `meta-propose` / `meta-eval` / `meta-adopt`, 판정 카드 읽는 법 |
| [로컬 LM Studio](로컬-LM-Studio) | OpenRouter 대신 로컬 모델로 돌리는 법 (참고 실험) |
