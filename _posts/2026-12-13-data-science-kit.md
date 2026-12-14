---
layout: post
title: "'데이터 과학 필수 도구 30개 카테고리' Data Science KIT — README 489개 링크를 직접 두드려 봤다"
date: 2026-12-13 11:10:00 +0900
categories: [AI, Data]
tags: [DataScience, GitHub, awesome-list, MLOps, 데이터엔지니어링, 링크정리, 팩트체크]
---

> **요약.** "데이터 과학·엔지니어링 필수 도구와 강좌를 30개 넘는 카테고리로 정리했고, Pandas·NumPy를 넘어 Polars·DuckDB·Streamlit·Gradio는 물론 LLM 아키텍처와 스타트업 무료 크레딧까지 담았다"는 소개로 [avinash201199/Data-Science-KIT](https://github.com/avinash201199/Data-Science-KIT)가 돌고 있다. README를 직접 읽고 링크 489개를 하나씩 요청해 보니, **카테고리 수·링크 수·도구 목록은 사실**이다. 다만 이 저장소는 2026-03-19에 10분 만에 만들어진 **README 한 장짜리 링크 목록**이고, 소개에서 가장 크게 부푼 부분은 **"LLM 아키텍처"**다. 전용 섹션이 없고 관련 글 두 개와 도구 세 개가 전부다. 링크 17개는 이미 죽어 있었고, 십여 개는 회사 인수·이름 변경으로 다른 사이트로 넘어간다.

⚠️ 표기: **[사실]** 저장소 API·README 원문으로 확인 · **[추론]** 필자 해석 · **[미확인]** 확인하지 못함.

이 글은 README 원문(2026-03-19 마지막 커밋)과 GitHub API 메타데이터를 2026-12-13에 읽고, README 목록에 있는 고유 링크 **489개를 실제로 HTTP 요청해 상태 코드를 확인한 결과**를 바탕으로 쓴다. 403·429 응답은 봇 차단일 수 있어 "정상"으로도 "고장"으로도 세지 않았다. 클라우드 크레딧의 실제 금액은 신청 자격이 필요해 확인하지 않았다.

---

## 1. 저장소 실체 — "새로 공개"가 아니라 9개월 전 목록

[사실] GitHub API가 말하는 값은 이렇다.

| 항목 | 값 |
|---|---|
| 생성 | 2026-03-19 18:28 UTC (한국시간 3월 20일 새벽 3시 28분) |
| 마지막 푸시 | 2026-03-19 18:38 UTC — **생성 10분 뒤** |
| 커밋 | 2개 (`Initial commit`, `Update README.md`) |
| 기여자 | 1명(avinash201199, 커밋 2개) |
| PR(전체 상태) | 0건 |
| 이슈 | 0건 |
| 스타 / 포크 / 워치 | 74 / 14 / 0 |
| 파일 | `README.md`(43,731바이트) + `LICENSE`, 총 2개 |
| 언어 | 없음(GitHub `primaryLanguage: null`) |
| 라이선스 | MIT, Copyright (c) 2026 Avinash Singh |

저장소 트리는 README와 라이선스가 전부다. **코드 파일 0개, 노트북 0개, 데이터셋 0개.** README 안의 링크가 가리키는 남의 저장소·강좌·문서가 콘텐츠의 전부라는 뜻이다. "실행 가능한 예제"를 기대하고 들어가면 빈손으로 나온다.

포크 14개 중 13개는 마지막 푸시 시각이 원본과 같은 `2026-03-19T18:38:20Z`다. 포크한 사람이 자기 변경을 얹은 게 아니라, 포크 버튼만 눌린 상태라는 뜻이다.

### 같은 저자의 KIT 시리즈, 네 번째

[사실] 저자(Avinash Singh, 팔로워 1,332명·공개 저장소 84개)는 같은 형식의 "KIT" 목록을 시리즈로 낸다.

| 저장소 | 스타 | 생성 → 마지막 푸시 |
|---|---|---|
| DSA-KIT | 733 | 2026-03-18 06:25Z → 15:11Z |
| Python-KIT | 123 | 2026-03-18 14:52Z → 15:18Z |
| **Data-Science-KIT** | **74** | **2026-03-19 18:28Z → 18:38Z** |
| System-Design-KIT | 217 | 2026-09-25 12:31Z → 16:10Z |
| Java-KIT | 72 | 2026-09-25 01:49Z → 01:52Z |

다섯 개 모두 "만들고 몇 시간 안에 한 번 쓰고 멈춘" 이력이다. 반면 같은 저자의 `awesome-startup-credits`(125★)는 2026-05-28에 만들어 2026-10-29까지 갱신됐다. 이 사람이 꾸준히 손대는 주제와, 한 번 찍어 두는 주제가 갈린다. Data-Science-KIT는 후자다 [추론].

README도 그 흔적이 그대로다. 항목 530개 중 한 줄 설명(`*(...)*`)이 붙은 건 90개로 **17%**뿐이고, 나머지는 링크 텍스트만 있다. `PRs Welcome` 배지와 "Special thanks to all contributors" 문구가 있지만 9개월 동안 PR 0건·이슈 0건·기여자 1명이다.

## 2. 전달받은 요약 5개 vs README 원문

| 소개의 주장 | README 확인 결과 |
|---|---|
| 30개 이상 카테고리로 체계화 | ✅ **대분류 32개, 소분류 77개**. 목차(Table of Contents)도 32줄이다 [사실] |
| 입문자(통계·Python 기초) → 분석가 전환 → ML 엔지니어까지 수준별 경로 | ⚠️ 절반. 통계·수학 섹션, 책의 초급/중급/고급 구분, 로드맵 10개는 있다. 그런데 **"Python 기초" 항목은 없다** — Kaggle Learn 링크 안에 딸려 있을 뿐이다. 분석가→ML 전환용 순서도 없다. **경로가 아니라 링크 묶음**이다 [사실] |
| Pandas·NumPy를 넘어 Polars, DuckDB, Streamlit, Gradio | ✅ 넷 다 있다. Polars는 `Core Libraries > Modern Alternatives`와 파이프라인 변환에, DuckDB는 `SQL Databases`·`Query Engines`·`Python API` 세 곳에, Streamlit·Gradio는 `Dashboards & Apps`에 있다 [사실] |
| 모델링·시계열·추천 시스템 + 파이프라인 관리·모델 모니터링 | ✅ 있다. 오케스트레이션 7개(Airflow·Prefect·Dagster·Luigi·Mage·Kedro·Kestra), 모니터링·드리프트 5개(Evidently·Arize·WhyLabs·Fiddler·Alibi Detect), 시계열 11개·이상탐지 4개, 추천 8개. 단 전부 이름과 링크뿐이다 [사실] |
| LLM 아키텍처, 실습 데이터셋, 코딩 연습, 스타트업 무료 크레딧 | 데이터셋 ✅ / 연습 사이트 ✅ / 크레딧 ⚠️ / **LLM 아키텍처 ❌** [사실] |

### 가장 크게 부푼 것: "LLM 아키텍처"

README에 LLM 섹션이 없다. LLM이라는 단어가 나오는 곳은 다섯 군데뿐이다.

- `Roadmaps`의 [ML Engineer Roadmap - Maxime Labonne](https://github.com/mlabonne/llm-course)
- `Model Evaluation`의 [RAGAS](https://ragas.io/) *(LLM evaluation)*
- `Tokenization`의 [tiktoken - OpenAI](https://github.com/openai/tiktoken)
- `Key Articles`의 [Emerging Architectures for LLM Applications - a16z](https://a16z.com/emerging-architectures-for-llm-applications/), [What We Learned from a Year of Building with LLMs](https://www.oreilly.com/radar/what-we-learned-from-a-year-of-building-with-llms/)
- (간접) `NLP`의 Hugging Face Transformers

[사실] 반대로 2026년에 LLM 서비스를 만드는 사람이 먼저 찾는 것들은 하나도 없다. `vllm`, `TGI`, 벡터 DB(Pinecone·Qdrant·Weaviate·Chroma), LangChain, LlamaIndex, LoRA/PEFT, Ollama, llama.cpp — README 전체를 grep해도 0건이다. "LLM 아키텍처까지 담았다"는 요약은 **a16z 아키텍처 글 한 편**을 가리키는 말로 읽어야 한다. 2023년 목차로는 맞고 2026년 목차로는 비어 있다 [추론].

### "무료 클라우드 크레딧"에는 금액이 없다

`Startup Programs & Credits` 섹션은 13개 항목인데, 전부 프로그램 이름과 링크다. **크레딧 액수는 한 줄도 없다** [사실]. 게다가 크레딧이 아닌 항목이 섞여 있다.

- `MLflow Open Source` → mlflow.org (오픈소스 프로젝트 링크)
- `Evidently AI Open Source` → evidentlyai.com (같은 링크가 모니터링 섹션에도 있다)
- `dbt Cloud for Startups` → getdbt.com 홈 (스타트업 프로그램 페이지가 아니다)

실제 크레딧을 비교하려면 같은 저자의 [awesome-startup-credits](https://github.com/avinash201199/awesome-startup-credits)나 각 클라우드의 공식 프로그램 페이지를 봐야 한다. 이 섹션은 "무엇이 있는지"의 색인이고, "얼마인지"는 알려 주지 않는다.

### 데이터셋·연습 사이트는 실제로 쓸 만하다

- 데이터셋: 3개 분류 20개(Kaggle, UCI, Hugging Face Datasets, Papers With Code, ImageNet, COCO, Common Crawl, MIMIC, Faker·SDV 등)
- 연습: 경진 6개(Kaggle, DrivenData, AIcrowd, Zindi…), 연습 6개(LeetCode 데이터베이스, StrataScratch, HackerRank, DataCamp Projects…)

SQL 연습을 LeetCode·StrataScratch로 잡아 둔 건 실무 면접 준비에 바로 쓰이는 선택이다.

## 3. 링크를 489개 두드려 봤다

2026-12-13에 README 목록의 고유 URL 489개를 순서대로 요청한 결과다.

| 응답 | 건수 | 뜻 |
|---|---|---|
| 200 | 426 | 정상 |
| 403 | 35 | 봇 차단(O'Reilly, Reddit, DataCamp, LeetCode 등). 정상 여부 판단 보류 |
| 404 / 410 | 12 | **확정 고장** |
| 도메인 응답 없음 | 5 | **확정 고장** — 도메인 4곳(`docs.seldon.io` 2건, `normcore.tech`, `bamboolib.8080labs.com`, `files.pushshift.io`) |
| 429 | 2 | 요청 제한(hex.tech, observablehq.com). 판단 보류 |
| 000(확인 불가) | 8 | 이 작업 환경 DNS 제약. 외부 DNS로는 살아 있는 곳 다수(neptune.ai, image-net.org 등). `bentoml.com`·`docs.profiling.ydata.ai`는 레코드 이상으로 판단 보류 |

### 죽은 링크 (2026-12-13 기준)

| 항목 | 링크 | 확인 |
|---|---|---|
| InterviewBit 데이터 과학 로드맵 | interviewbit.com/blog/data-science-roadmap/ | 404 |
| "Calculus for Machine Learning - Real Python" | realpython.com/python-interview-problem-set/ | 404. **제목과 링크가 어긋난다** — 링크는 면접 문제 세트다 |
| Pandas 리셰이핑 가이드 | pandas.pydata.org/.../04_reshaping.html | 404 (문서 개편으로 경로 소멸) |
| AllenNLP | allenai.org/allennlp | 404. 저장소도 아카이브(마지막 푸시 2022-11) |
| reliability(캘리브레이션) | github.com/nickvdyck/reliability | 404. 저장소 삭제 |
| Soda Core 문서 | docs.soda.io/soda-core/overview-main.html | 404 |
| Quix Streams 문서 | quix.io/docs/quix-streams/ | 404 |
| Seldon | www.seldon.io | 404 |
| GeeksforGeeks 면접 질문 | geeksforgeeks.org/data-science-interview-questions/ | 404 |
| Dataquest 커리어 글 | dataquest.io/blog/data-science-career/ | 404 |
| Databricks Startup Program | databricks.com/learn/partners/isv | 404 (크레딧 페이지가 아니다) |
| Implicit(추천) | implicit.readthedocs.io | 410 |
| Alibi / Alibi Detect 문서 | docs.seldon.io/projects/alibi(-detect)/ | 도메인 NXDOMAIN (alibi.readthedocs.io가 이 주소로 302) |
| Normcore Tech | normcore.tech | 도메인 NXDOMAIN |
| bamboolib | bamboolib.8080labs.com | 도메인 SERVFAIL |
| Reddit 데이터셋 | files.pushshift.io/reddit/ | A/AAAA 레코드 없음 |

아카이브됐지만 페이지는 열리는 항목도 있다. `pandasql`(마지막 푸시 2024-07, 아카이브), `MXNet`(2023-10, 아카이브·문서는 1.9.1 페이지만), `Merlion`(2026-03, 아카이브), `Horovod`(2026-09, 아카이브). 목록에 실린 도구 중 상당수가 이미 유지보수가 끝난 상태다 [사실].

### 링크는 살아 있는데, 가리키는 곳이 바뀐 항목

README가 3월에 멈춰 있다는 증거는 이쪽이 더 선명하다. 링크는 200을 주지만 최종 도착지는 다른 회사 사이트다.

| 항목 | 실제 도착지 |
|---|---|
| Quandl | data.nasdaq.com (Nasdaq Data Link) |
| Papers With Code Datasets | huggingface.co/papers/trending — **데이터셋 목록이 아니다** |
| Tecton | databricks.com |
| Weights & Biases | forge.coreweave.com/wandb (문서도 docs.coreweave.com) |
| Gretel.ai | nvidia.com 합성 데이터 유스케이스 |
| Mode SQL Tutorial | thoughtspot.com/sql-tutorial |
| MLOps Community | aaif.io |
| Microsoft Recommenders | github.com/recommenders-team/recommenders |
| Google Cloud AutoML · Vertex AI | cloud.google.com/gemini/platform |
| Lambda Labs | lambda.com |
| Zindi | zindi.world |

인수·개명은 데이터 도구 업계에서 1년에 몇 번씩 일어난다. 그걸 따라가지 않으면 목록의 "최신성"은 만든 날에 멈춘다. 이 저장소가 그렇다.

## 4. 백엔드 개발자 시선 — 어디에 쓸 수 있나

나는 Java 백엔드 쪽에서 일한다. 이런 목록의 값은 "읽는 것"이 아니라 **내 파이프라인에 붙일 후보를 고르는 것**에 있다. 489개 중 실제로 손이 갈 만한 것만 골라 보면 이렇다.

**바로 써 볼 것.**

- **DuckDB** — JDBC 드라이버가 있다. 정산·로그처럼 고정된 파일을 SQL로 검증할 때 DB를 세우지 않고 쓸 수 있다. 이 목록에서 가장 실용적인 항목이다.
- **Polars** — Python 배치에서 Pandas 메모리 한계를 넘길 때. 자바 서비스에 직접 넣을 물건은 아니다.
- **dbt / Airflow / Dagster** — 팀에 이미 있는지부터 확인하라. 새로 고를 때 비교 축은 "SQL 변환은 dbt, 스케줄은 Airflow, 자산 단위 오케스트레이션이 필요하면 Dagster" 정도다.
- **Great Expectations · Pandera** — 데이터 검증. 자바 서비스의 경계 검증과 발상이 같다.
- **Evidently AI** — 모델·데이터 드리프트 리포트. 배치 잡 끝에 붙여 HTML로 남기는 용도.
- **MLflow** — 모델 레지스트리. 모델을 파일로 주고받는 팀이라면 가장 먼저 정리할 곳.
- **papermill · Jupytext · nbstripout** — 노트북을 배치로 돌리고 git에 깔끔히 넣는 도구. 데이터 팀 산출물을 운영에 올릴 때 실제로 쓰인다.

**JVM 쪽은 비어 있다.** 이 목록에 Debezium(CDC), Apache Beam, Spring Batch, Deequ(Spark 데이터 품질), Tablesaw 같은 자바·JVM 도구는 하나도 없다 [사실]. Spark조차 `PySpark` 링크로만 걸려 있고, Kafka·Flink는 링크 한 줄이 전부다. 데이터 엔지니어링을 JVM 위에서 하는 회사라면 이 목록만으로는 부족하고, 저자가 따로 둔 [Java-KIT](https://github.com/avinash201199/Java-KIT)을 같이 봐야 한다.

**걸러야 할 것.** 인프라·모니터링 항목의 상당수는 벤더 홈페이지다. Arize·WhyLabs·Fiddler·Tecton·Databricks·Snowflake 링크는 제품 소개이고, "무료 크레딧" 섹션도 마찬가지다. 링크를 따라가서 얻는 정보량은 검색 한 번과 크게 다르지 않다.

## 5. 이 목록을 어떻게 읽을까

- **체크리스트로는 좋다.** 32개 카테고리, 77개 소분류는 "데이터 쪽에서 팀이 무엇을 갖춰야 하는가"를 훑는 틀로 쓸 만하다. 이 글을 쓰면서 팀에 붙일 후보 두 개를 골랐다(데이터 검증, 드리프트 모니터링).
- **교재로는 부족하다.** 설명이 붙은 항목이 17%뿐이고, 코드도 노트북도 없다. "무엇이 있는지"만 알려 주고 "어떻게 쓰는지"는 전부 링크 밖에 있다.
- **최신성은 2026-03에 멈춰 있다.** 죽은 링크 17개, 인수·개명으로 도착지가 바뀐 항목 11개. 최신 도구를 찾는 용도로는 쓰지 않는 게 맞다.
- **"LLM 아키텍처 포함"은 사실이 아니다.** vLLM·벡터 DB·LangChain·LoRA가 전부 빠져 있다. 2026년에 이 목록을 LLM 서비스 설계에 쓰려면 그 부분은 다른 자료로 채워야 한다.

## References

1. avinash201199, "Data-Science-KIT" README, GitHub(마지막 커밋 2026-03-19). <https://github.com/avinash201199/Data-Science-KIT>
2. GitHub API — `repos/avinash201199/Data-Science-KIT`(생성일·푸시일·스타·포크·이슈·라이선스), `commits`, `contributors`, `forks`, `pulls?state=all`, `git/trees/main?recursive=1`, 2026-12-13 조회.
3. GitHub API — `users/avinash201199/repos`(KIT 시리즈 생성·푸시 이력), 2026-12-13 조회.
4. 링크 상태 실측 — README 목록의 고유 URL 489개에 대한 HTTP GET(리다이렉트 추적), 2026-12-13. 426건 200, 35건 403, 12건 404/410, 5건 도메인 응답 없음, 2건 429, 8건 확인 불가.
5. DNS 교차 확인 — Cloudflare(1.1.1.1)·Google DoH로 `docs.seldon.io`, `normcore.tech`, `files.pushshift.io`, `bamboolib.8080labs.com` 등의 A/AAAA/CNAME 조회, 2026-12-13.
