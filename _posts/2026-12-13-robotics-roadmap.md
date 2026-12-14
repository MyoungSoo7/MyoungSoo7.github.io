---
layout: post
title: "6개월 로봇공학 로드맵 — 저장소 21개 별점과 대학 강의 11개를 직접 열어 봤다"
date: 2026-12-13 10:50:00 +0900
categories: [robotics, AI]
tags: [robotics, ros2, lerobot, so-101, fact-check, learning-roadmap, sim-to-real]
---

> **요약.** X에서 도는 「6개월 만에 로봇 공학 엔지니어 되기」 로드맵(@0xMovez, 2026-12-05)을 숫자만 따로 검증했다. 결과는 다섯 줄이다.
>
> 1. **"20개 GitHub 저장소"는 실제로 21개가 나열돼 있다.** 별점은 2026-11-24 기준값과 최대 4.3% 차이로 전부 맞는다. 숫자는 조작되지 않았다.
> 2. **11개 대학 강의 중 영상으로 끝까지 갈 수 있는 건 6개.** CMU 16-735는 2010년 페이지, MIT 2.12는 2005년 노트뿐, ETH Robot Dynamics는 자료가 Moodle 안에 있다.
> 3. **$339는 SO-101 공식 BOM과 정확히 일치한다.** 다만 한국에서 리더·팔로워 한 쌍을 사면 55만원이다. Isaac Sim을 쓰려면 RTX 4080·16GB VRAM이 최소 사양이라 "$0 경로"에 숨은 하드웨어 값이 있다.
> 4. **"$0으로 6개월"은 개념은 되지만 제어 주기와 배선은 시뮬레이터가 가르쳐 주지 않는다.** 같은 정책·같은 팔에서 추론 주기만 15Hz에서 30Hz로 바꿨더니 성공률이 4/10에서 9/10이 된 실측이 있다.
> 5. **원문이 인용한 취업 보고서를 직접 읽으면, 그 보고서는 "입문 공고 11%, 시니어 30%"라고 적는다.** 6개월은 경력이 아니라 면접에서 꺼낼 물건이다.

⚠️ 이 로드맵은 12월 10일 글([무료 6개월 로보틱스 로드맵](/2026/12/10/free-6-month-robotics-roadmap-review/))에서 한 번 다뤘다. 그때는 원문 저자와 링크 생존 여부를 확인했다. 이번 글은 **원문이 적은 수치를 하나씩 대조한 기록**이고, 가격·별점·강의 공개 형태는 2026-12-13에 다시 조회한 값이다.

---

## 원문과 이 글의 범위

원문은 Movez(@0xMovez)가 2026-12-05 X 아티클로 올린 「How to become a Robotics Engineer in 6 months (Full-Course)」다. X 아티클은 로그인 없이 읽기 어려워, 본문 전문이 실린 전재본([Agientry](https://agientry.com/en/articles/robotics-engineer-6-month-course))을 기준으로 대조했다. 전재본은 스스로 "full reproduction"이라고 밝히고 있고, 41분 분량에 엔지니어링 시트 15장·사진·데모 영상이 함께 실려 있다.

원문의 골격은 이렇다.

- **4개 트랙**(전자·펌웨어·소프트웨어·제어와 학습)을 26주에 걸쳐 나란히 굴린다.
- 월별 마일스톤이 있고, 매달 끝에 "영상으로 찍을 수 있는 결과물"이 나온다.
- 무료 재료: 대학 강의 11개, GitHub 저장소 20개(원문 표기), 유튜브 채널 12개, 엔지니어링 시트 15장, AI 프롬프트 14개.
- 하드웨어 예산 3트랙: **$0 / 표준 ≈$339 / 프로 ≈$553**.

아래에서는 이 중 **검증 가능한 것만** 다룬다. "6개월이면 취업된다" 같은 결론은 검증 대상이 아니라 판단 대상이므로, 근거가 되는 보고서를 따로 읽어 수치만 옮겼다.

---

## ① 저장소 "20개" → 실제 21개, 별점은 맞다

원문은 "Stars as of Nov 24, 2026"이라고 기준일을 밝힌다. 좋은 신호다. 그래서 2026-12-13에 GitHub API로 전부 다시 읽었다.

| 저장소 | 원문 표기 | 실측(12-13) | 표기 대비 | 라이선스 | 마지막 push |
| --- | --- | --- | --- | --- | --- |
| kiloreux/awesome-robotics | 7.3K | 7,358 | +0.8% | 기타(NOASSERTION) | 2024-09-22 |
| jslee02/awesome-robotics-libraries | 3.1K | 3,141 | +1.3% | CC0-1.0 | 2026-12-10 |
| TheRobotStudio/SO-ARM100 | 8.2K | 8,480 | +3.4% | Apache-2.0 | 2026-11-20 |
| simplefoc/Arduino-FOC | 3.1K | 3,215 | +3.7% | MIT | 2026-10-07 |
| linorobot/linorobot2 | 1.1K | 1,108 | +0.7% | Apache-2.0 | 2026-12-12 |
| HybridRobotics/Berkeley-Humanoid-Lite | (표기 없음) | 2,374 | — | MIT | 2026-03-10 |
| ros-navigation/navigation2 | 5.1K | 5,206 | +2.1% | 기타(NOASSERTION) | 2026-12-12 |
| ros-controls/ros2_control | 1.1K | 1,086 | −1.3% | Apache-2.0 | 2026-12-11 |
| SteveMacenski/slam_toolbox | 2.7K | 2,815 | +4.3% | LGPL-2.1 | 2026-12-11 |
| AtsushiSakai/PythonRobotics | 31K | 31,103 | +0.3% | 기타(NOASSERTION) | 2026-12-07 |
| petercorke/robotics-toolbox-python | 3.6K | 3,623 | +0.6% | MIT | 2026-12-10 |
| opencv/opencv | 91.7K | 92,008 | +0.3% | Apache-2.0 | 2026-12-12 |
| moveit/moveit2 | 2.1K | 2,148 | +2.3% | BSD-3-Clause | 2026-12-13 |
| RobotLocomotion/drake | 4.3K | 4,278 | −0.5% | 기타(NOASSERTION) | 2026-12-12 |
| huggingface/lerobot | 29.1K | 29,424 | +1.1% | Apache-2.0 | 2026-12-12 |
| tonyzhaozh/act | 2.4K | 2,370 | −1.3% | MIT | **2024-07-23** |
| real-stanford/diffusion_policy | 4.7K | 4,771 | +1.5% | MIT | **2024-12-24** |
| Physical-Intelligence/openpi | 14.7K | 14,927 | +1.5% | Apache-2.0 | 2026-08-24 |
| google-deepmind/mujoco | 18.5K | 18,944 | +2.4% | Apache-2.0 | 2026-12-12 |
| isaac-sim/IsaacLab | 8.7K | 8,841 | +1.6% | 기타(NOASSERTION) | 2026-12-12 |
| leggedrobotics/legged_gym | 3.2K | 3,217 | +0.5% | 기타(NOASSERTION) | **2025-05-29** |

읽을 점 네 가지다.

**[사실] 별점은 신뢰할 만하다.** 기준일(11-24)에서 3주가 지났는데 차이는 −1.3%에서 +4.3% 사이다. 대부분 소폭 증가했고, 감소한 두 개(ros2_control, drake, act)도 반올림 오차 범위다. 로드맵 글에서 흔한 "별점 부풀리기"가 여기엔 없다.

**[사실] 개수가 하나 어긋난다.** 원문은 "20 repos"라고 쓰고, 실제 나열은 21개다. 위 표의 Berkeley-Humanoid-Lite까지 세면 21이다. 사소하지만, 이런 글을 쓸 때 숫자와 목록이 어긋나는 건 대개 마지막에 하나를 추가하고 제목을 안 고친 흔적이다.

**[사실] `legged_gym`은 저장소 주소가 틀리다.** 원문은 이름만 적는데, GitHub에서 그 이름으로 검색되는 원본은 `erikijl/legged_gym`이 아니라 **`leggedrobotics/legged_gym`**이다(전자는 404). ETH 로보틱스 시스템랩(RSL) 쪽이 원본이고, 3,217★.

**[사실] 별점이 높다고 살아 있는 코드가 아니다.** `act`는 마지막 push가 2024-07, `diffusion_policy`는 2024-12다. 둘 다 논문 구현체로 지금도 읽을 값이 있지만, "이 분야가 현재 쓰는 코드"는 아니다. 지금 굴러가는 쪽은 `lerobot`(29.4K, 매일 커밋)과 `openpi`(14.9K, VLA)다. 6개월 차 학습에 둘을 함께 놓은 건 원문의 선택이 맞다고 본다.

라이선스도 한 줄 짚어 둔다. `opencv`·`lerobot`·`SO-ARM100`·`ros2_control`은 Apache-2.0, `moveit2`는 BSD-3, `slam_toolbox`는 LGPL-2.1이다. `navigation2`·`drake`·`IsaacLab`·`awesome-robotics`는 GitHub가 라이선스를 특정하지 못한(NOASSERTION) 저장소다. 회사 코드에 붙이기 전에 저장소의 LICENSE 파일을 직접 읽어야 한다.

---

## ② 대학 강의 11개: 영상이 있는 것과 없는 것

"11개 대학 강의"는 개수는 맞다. 문제는 **공개 형태가 제각각**이라는 점이다. 2026-12-13에 각 페이지를 열어 확인했다.

| 강의 | 기관 | 공개 형태 | 영상 | 기준 연도 |
| --- | --- | --- | --- | --- |
| Robotic Manipulation (Tedrake) | MIT | 온라인 교재 + 유튜브 강의 | 있음 | 계속 갱신 |
| Underactuated Robotics (Tedrake) | MIT | 온라인 교재 + 유튜브 강의 | 있음 | 계속 갱신 |
| 2.12 Introduction to Robotics | MIT OCW | **노트·과제·프로그래밍 과제만** | **없음** | Fall 2005 |
| 18.06 Linear Algebra | MIT OCW | 강의 영상·과제 | 있음 | Spring 2010 |
| 6.0001 Python | MIT OCW | 강의 영상·과제 | 있음 | Fall 2016 |
| CS223A Introduction to Robotics | Stanford SEE | **강의 영상 16개** + 과제 | 있음 | 2000년대 후반 녹화 |
| CS231n Computer Vision | Stanford | 슬라이드·과제 + 유튜브 재생목록 | 있음 | **Spring 2026** |
| Programming for Robotics: ROS | ETH Zurich RSL | 슬라이드·실습 | 일부 | 최신 갱신 |
| Robot Dynamics | ETH Zurich RSL | **목차만 공개, 자료는 Moodle** | 없음 | HS 2024 안내 |
| CS 287 Advanced Robotics (Abbeel) | Berkeley | 슬라이드·과제 | 미확인 | Fall 2019 |
| 16-735 Robotic Motion Planning (Choset) | CMU | **2010년 학기 페이지**, 과제·프로젝트 설명 | 없음 | **Fall 2010** |

**[사실] 확인 결과.**

- 영상으로 끝까지 갈 수 있는 것은 **6개**다. Tedrake 교재 2개, MIT OCW 2개(6.0001·18.06), CS223A, CS231n.
- **MIT 2.12는 영상이 없다.** OCW 페이지의 자료 유형은 시험·강의 노트·문제 세트·프로그래밍 과제뿐이다. 2005년판이고, 강사는 Harry Asada와 John Leonard다(원문 표기와 일치).
- **CMU 16-735 페이지는 Fall 2010 학기 사이트다.** 슬라이드·과제 설명은 남아 있지만 16년 전 구성이고, 영상은 없다. 운동 계획의 고전을 훑는 용도로는 충분하지만 "지금 이 강의를 듣는다"는 느낌으로 접근하면 실망한다.
- **ETH Robot Dynamics는 무료 공개 강의가 아니다.** 페이지에는 초록·목차·시간표만 있고, "강의 자료는 Moodle로 배포한다"고 적혀 있다. 원문이 "ETH Zurich — Robot Dynamics"를 무료 강의 목록에 넣은 건 근거가 약하다.
- **CS231n은 2026년 봄 학기 페이지가 살아 있고**, 유튜브 재생목록 링크도 걸려 있다. 11개 중 가장 최신이다.
- CS223A는 16개 강의 영상이 전부 mp4로 열린다. 2000년대 후반 녹화지만 운동학·동역학·제어 입문은 시간이 지나도 변하지 않는다.

**[추론] 그래서 11개를 어떻게 쓸 것인가.** 이 목록은 "코스"가 아니라 **"골라 보는 강의실"**로 읽어야 한다. 5개월 차에 CS223A 16강 + Tedrake 교재 해당 장, 6개월 차에 CS231n 필요한 부분 + ETH 2026 로봇 학습 강의(아래)가 실제 동선이다. 11개를 순서대로 듣는 계획을 세우면 26주 안에 끝나지 않는다.

---

## ③ $339는 BOM과 정확히 맞는다. 한국 가격은 다르다

원문의 표준 트랙은 이렇게 쌓인다.

| 월 | 구매 | 원문 가격 |
| --- | --- | --- |
| 1 | 스타터 키트 $42.99 + Pinecil V2 인두 $25.99 | $68.98 |
| 2 | ESP32 DevKit | ≈$5 |
| 3 | SO-101 팔로워 암 부품 | $121.94 |
| 4 | Raspberry Pi 4 (RAM 따라 $35–75) | $35 기준 |
| 6 | SO-101 리더 암 | $107.94 |
| 합계 | | **≈$339** |

**[사실] 부품 단가는 공식 BOM과 일치한다.** [SO-ARM100 저장소](https://github.com/TheRobotStudio/SO-ARM100)의 BOM을 보면 Feetech STS3215 서보가 개당 **$13.89**, 모터 제어보드가 개당 **$10.6**이다. 팔로워 한 대 BOM 합계가 **$121.94**, 리더·팔로워 두 대 합계가 **$229.88**로 원문 숫자와 소수점까지 같다. 리더 암 $107.94도 두 대 합계에서 역산한 값이다. 원문의 339달러는 지어낸 값이 아니다.

**[사실] 빠진 항목도 원문이 밝힌다.** "3D 프린팅, 배송비, 세금은 포함하지 않는다"고 표에 적어 두었다. BOM에도 3D 프린팅 파츠 값은 없다.

**[사실] 한국에서 사면 55만원이다.** SO-ARM100 README의 국가별 판매처 목록에 한국 업체 두 곳(RoboSEasy, BrainUs)이 올라 있다. RoboSEasy의 A-Ba(SO-ARM101) MAX는 **550,000원**(배송비 3,000원)이고, 자사 문서에는 "직구도 관세·배송 포함 50만원 수준, 자사 키트는 카메라 홀더 포함 55만원"이라고 적혀 있다. 2026-12-13 원/달러 환율 1,325원으로 계산하면 원문의 두 대 값 $229.88은 **약 30.5만원**이다. 국내 키트 한 쌍(55만원)은 원문 **표준 트랙 전체($339 ≈ 44.9만원)보다 비싸다.**

**[추론] 이 차이는 로드맵의 난이도에 영향을 준다.** 원문은 "매달 필요한 것만 산다"는 분할 결제를 전제로 339달러를 만든다. 국내에서 55만원을 한 번에 내야 한다면 3개월 차 진입 장벽이 원문이 의도한 것보다 훨씬 높다. 프린터가 없다면 국내 키트가 합리적이지만, **1·2개월 차를 Wokwi·Falstad·브레드보드로 끝내고 3개월 차에만 지출하는 순서**를 지키는 게 중요하다.

**[사실] "$0 경로"에 숨은 하드웨어 값이 있다.** 원문은 시뮬레이터 사다리의 맨 위에 Isaac Sim을 두고 "(선택)"이라고 표시한다. 그런데 NVIDIA 공식 요구 사양표의 **최소(minimum) 항목이 GeForce RTX 4080, VRAM 16GB, RAM 32GB**다. MuJoCo와 Gazebo는 노트북에서도 돌지만, 사진처럼 사실적인 씬에서 학습까지 하려면 그 급의 GPU가 필요하다. "$0"은 회로·보드·팔에 대한 이야기이고, 6개월 차 강화학습 실습은 별개의 장비 이야기다.

---

## ④ "$0으로 6개월": 시뮬레이터가 대신하는 것과 못 하는 것

원문의 주장은 이렇다. 0달러 트랙은 Falstad·Wokwi로 회로를, Robotics Lab(원문 저자가 만든 브라우저 랩)으로 배선을, Gazebo·MuJoCo로 로봇을 대신한다. 그리고 이렇게 덧붙인다. **"당신이 놓치는 건 '불이 붙는' 교훈이지 개념이 아니다."**

이 문장은 정직하다. 문제는 그 "불이 붙는 교훈"의 무게다.

**[사실] 같은 모델, 같은 팔인데 추론 주기만 바꿨더니 성공률이 2배가 됐다.** 클래스메소드의 2026-03-07 실습 기록([DevelopersIO](https://dev.classmethod.jp/articles/lerobot-so-arm101-act-training-eval/))을 보자. SO-ARM101 팔로워·리더로 "빨간 큐브를 케이스에 넣기"를 50회 시연(40,075 프레임)하고, ACT(52M)를 10만 스텝 학습했다(약 7시간, DGX Spark).

| 추론 장치 | 추론 주기 | 학습 시 30Hz 대비 | 성공률 |
| --- | --- | --- | --- |
| Mac(MPS) | 약 15Hz | 50% | **4/10** |
| DGX Spark(CUDA) | 약 30Hz | 100% | **9/10** |

학습 데이터·가중치·로봇이 모두 같다. 달라진 건 초당 액션을 몇 번 내보내느냐뿐이다. 시연할 때의 시간 감각과 추론 주기가 어긋나면 팔이 덜컹거리고, 그 덜컹거림이 곧 실패율이 된다.

이게 시뮬레이터 학습의 사각지대를 정확히 보여준다. MuJoCo 안에서는 스텝 간격이 이상적으로 일정하다. 실물에서는 카메라 두 대를 30fps로 읽고, 정책을 돌리고, 서보에 명령을 쓰는 시간이 겹치면서 주기가 무너진다. **주기·지터·지연은 소프트웨어 문제이면서 하드웨어 문제이고, 책상 위 로봇 없이는 자기 것으로 만들 수 없다.**

**[사실] 원문이 든 휴머노이드 예시도 "지난주 공개"가 아니다.** 원문은 도입부에서 "지난주 UC 버클리 휴머노이드가 전면 오픈소스로 풀렸다"고 쓴다(인용한 X 게시물은 2026-11-26). 실제 Berkeley Humanoid Lite의 논문은 arXiv 2504.17249로, **2025년 4월 제출**된 RSS 2025 논문이다. 저장소도 2025-03-17에 만들어졌다. 11월 게시물은 재조명이지 최초 공개가 아니다. 이 대목은 "지금 흐름"을 강조하려고 시점을 압축한 서술이다.

같은 논문에서 확인되는 수치는 원문과 맞는다. 로봇은 **0.8m·16kg·액추에이터 22개**(6512 10개 + 5010 12개), 부품표 합계는 미국 **$4,312**, 중국 **$3,236**이고 **81%가 액추에이터**다. 6512 액추에이터 하나가 $188이라, 원문이 권하는 "액추에이터 하나만 만들어 자세 유지시키기"는 실제로 $188 프로젝트다.

**그래서 $0 경로로 무엇이 되고, 무엇이 안 되나.** 백엔드·AI 개발자 관점에서 정리하면 이렇다.

**[추론] 시뮬레이터로 충분한 것**

- 운동학·동역학·제어 이론. CS223A·Tedrake 교재·Modern Robotics는 실물 없이 끝까지 간다.
- ROS 2의 구조. 노드·토픽·서비스·액션, URDF/xacro, TF 트리, launch, ros2 bag은 Gazebo에서 전부 연습된다.
- SLAM·Nav2. 시뮬레이션 라이다로 지도 만들고 목표점 주행까지 재현된다. 이건 오히려 실물보다 시뮬레이터가 편하다(바퀴 오도메트리 오차를 마음대로 주입해 볼 수 있다).
- 학습 파이프라인. 데이터셋 구성, 학습, 롤아웃, 성공률 집계, 실패 원인 분류 — 6개월 차의 절반이 이 작업이다.
- 알고리즘 코드 읽기. PythonRobotics·robotics-toolbox는 시뮬레이터만으로도 다 읽힌다.

**[추론] 실물 없이는 남는 것**

- **배선.** 공통 접지 하나 빠져서 보드가 리셋되는 문제, 5V를 3.3V 핀에 넣는 실수, 레벨 시프터를 빠뜨리는 문제. 원문도 "로봇은 코드보다 배선에서 훨씬 자주 고장 난다"고 1개월 차부터 경고한다. 이건 읽어서 아는 것과 손으로 겪는 것의 차이가 큰 영역이다.
- **계측.** 멀티미터로 어디를 재야 원인을 가르는지. 원문 프롬프트가 "전원이 증명되기 전엔 코드 수정을 제안하지 마라"고 못 박은 이유가 이것이다.
- **실시간성.** 위의 15Hz 대 30Hz 사례. 시뮬레이터는 이 실패를 보여주지 않는다.
- **기구 공차와 마모.** 서보 백래시, 3D 프린트 치수 오차, 브래킷 처짐. IK가 맞는데 그리퍼가 2mm 빗나가는 문제는 실물에서만 나온다.
- **센서 노이즈와 조명.** 카메라 색 임계값이 형광등 하나로 깨지는 경험. 원문 5개월 차가 "램프를 옮겨 일부러 깨 보라"고 하는 이유다.
- **열과 전류.** 모터가 뜨겁고 전원이 순간 떨어지는 문제. 액추에이터 하나($188)를 만들면 이게 곧 과제가 된다.

**[추론] 전이되는 것과 새로 사야 하는 것.** 백엔드 개발자가 이미 가진 자산은 적지 않다. 테스트와 CI, 로그·관측, 데이터 파이프라인, 평가 지표 설계, 도커로 환경 고정 — 6개월 차 LeRobot 루프는 사실상 "실험 관리 + 회귀 평가"다. 반대로 새로 사야 하는 건 **손기술과 계측 감각**이다. 회로를 읽고, 재고, 원인을 가르는 일은 코드 리뷰로 대체되지 않는다. 6개월 중 1~2개월을 여기에 쓰는 원문의 배분은 합리적이다.

---

## ⑤ 취업 주장: 원문이 인용한 보고서를 직접 읽었다

원문은 "1월 보고서에 따르면 한 주에 로봇 공학 공고가 2,724개 열려 있었고, 그중 160개가 NVIDIA와 아마존에 있었다"고 쓴다. 보고서를 찾았다. [CareersInRobotics, 「Robotics Hiring Report: January 2026」](https://careersinrobotics.com/hiring-report)(2026-01-07)이다. 원문이 인용한 숫자는 **정확하다.**

| 항목 | 보고서 기재 |
| --- | --- |
| 분석 대상 공고 | 2,724개(2026-01-05~08 활성) |
| 미국 | 1,640개(60.2%). 캘리포니아 544개가 미국의 33% |
| 근무 형태 | **현장 85.5%**, 하이브리드 11.4%, 원격 3.1%(85개) |
| 상위 기업 | NVIDIA 81개 + Amazon 79개 = **160개** |
| 경력 분포 | **시니어 30%, 입문 11%** (3:1) |
| 직무 | Robotics Engineer 317개, 중위 연봉 $170,050 |

**[사실] 원문이 인용한 2,724·160·85.5%는 전부 맞는다.** 같은 보고서를 인용했는데 숫자를 골라 쓰지 않았다.

**[추론] 다만 같은 보고서가 다른 말도 한다.** 입문 공고가 11%인데 시니어가 30%다. 즉 이 시장은 **경력자를 뽑는 시장**이고, 신입 문은 전체의 1/9이다. 보고서는 또 "현장 근무가 85.5%"라서 원격으로 시작하는 경로가 사실상 없다고 말한다. 그리고 표본은 영어권 공고에 치우쳐 있어("아시아·동유럽은 실제보다 적게 잡힐 수 있다"고 스스로 밝힌다) 한국 시장을 이 숫자로 읽으면 안 된다.

그래서 6개월 로드맵의 효용을 이렇게 정리하는 게 맞다고 본다. **6개월은 경력을 만드는 기간이 아니라, "이 사람은 로봇을 만들어 본 사람"이라고 말할 물건을 만드는 기간이다.** 원문 6개월 차의 마지막 장이 "Teach the arm, then get hired"이고, 포트폴리오 요건이 "6개 프로젝트, 각 15초 영상, 실제 수치 하나, 무엇이 깨졌고 어떻게 고쳤는지 세 줄"인 이유가 여기 있다. 면접에서 읽는 건 성공담이 아니라 디버깅 기록이다.

---

## ⑥ 그대로 따라간다면: 26주 조정안

원문 구성을 유지하되, 검증 결과를 반영해 손볼 지점만 적는다.

| 시점 | 원문 | 조정 |
| --- | --- | --- |
| 1개월 | 스타터 키트 + 인두, 6개 회로 납땜 | 유지. 단 멀티미터를 먼저 산다(1만~3만원). 원문 1개월의 목표가 "고장을 찾는 것"이다 |
| 2개월 | ESP32, 모터·센서, 로봇 2대 | 유지. 라인트레이서·벽 따라가기는 부품이 싸고 실패가 빨리 보인다 |
| 3개월 | SO-101 팔로워 조립 + CAD·PCB 읽기 | **여기서 돈이 든다.** 국내 키트 55만원 또는 직구 30만원대. 프린터가 없으면 키트를 권한다 |
| 4개월 | ROS 2 Lyrical, Gazebo, SLAM·Nav2 | 배포판은 **Lyrical(2026-05-22 공개, 2031-05까지 지원)** 또는 **Jazzy(2024-05-23, 2029-05까지)**. Kilted는 2026-11-30에 지원이 끝났다(원문은 "12월 종료"로 적었다) |
| 5개월 | 제어·운동학·비전 | CS223A 16강 + Modern Robotics 2과목 + OpenCV. 실물 벽 따라가기 로봇으로 PID 튜닝 |
| 6개월 | ACT 학습 + 포트폴리오 | 리더 암 추가. 학습은 **ETH 2026 Robot Learning**(슬라이드·녹화·과제 공개)과 **Cornell CS4756 2026sp**(슬라이드·과제 공개)로 보강 |

**[사실] 6개월 차 보강 자료는 실제로 열려 있다.** ETH 취리히의 「Robot Learning: From Fundamentals to Foundation Models」는 2026년 봄 학기 강의로, 주차별 슬라이드·녹화 링크와 과제 저장소가 페이지에 그대로 걸려 있다. Cornell CS4756도 2026년 봄 학기 슬라이드와 GitHub 과제가 공개돼 있다. 원문이 소개한 이 두 강의는 11개 목록에는 없지만, 6개월 차에는 이쪽이 더 최신이다.

**[사실] 원문의 "주 10~15시간"은 Coursera 자체 기준을 인용한 값이다.** 원문도 그렇게 밝힌다. 조립·배선·디버깅이 포함된 26주에 이 기준을 그대로 적용하면 하한선이 된다. 납땜 불량 하나로 주말이 날아가는 일이 이 코스에서 예외가 아니다.

**[미확인] 몇 가지는 확인하지 못했다.**
- "엔지니어링 시트 15장"은 전재본에서 Sheet 01~15가 모두 확인된다(15/15).
- "AI 프롬프트 14개"는 전재본에서 **월별 프롬프트 6개 + 초기 설정 1개 = 7개**만 확인된다. 나머지 7개는 전재본에 없다.
- "X에서 가져온 17개 프로젝트·강의"라고 하는데, 본문의 X 인용 블록은 18개다.
- 클래스메소드가 쓴 "3D 프린트 팔 한 쌍 $230"은 원문 표기이며, 해당 키트의 정확한 가격은 확인하지 못했다.

---

## 정리

- **숫자는 대체로 정직하다.** 저장소 별점은 기준일 값과 최대 4.3% 차이, 가격은 공식 BOM과 소수점까지 일치, 취업 보고서 인용도 정확하다. 이런 글에서 흔한 과장이 별점·가격·인용에서 발견되지 않았다.
- **어긋나는 건 숫자가 아니라 전제다.** ①"20개"라고 쓴 목록은 21개, ②"11개 무료 강의" 중 영상으로 끝까지 가는 건 6개, ③"지난주 오픈소스"는 1년 8개월 전 논문, ④"$0"은 GPU 값을 빼고 센 값이다.
- **$339는 미국 부품값이다.** 한국에서 리더·팔로워 한 쌍만 사도 55만원으로, 원문 표준 트랙 전체보다 비싸다. 1·2개월을 시뮬레이터와 브레드보드로 끝내고 3개월에 지출하는 순서가 중요하다.
- **$0 경로의 진짜 한계는 개념이 아니라 타이밍이다.** 15Hz에서 40%, 30Hz에서 90%. 같은 모델이 추론 주기 하나로 두 배 차이가 난다. 이건 시뮬레이터가 가르쳐 주지 않는, 실물 로봇만 주는 교훈이다.
- **6개월의 산출물은 취업이 아니라 증거다.** 원문이 인용한 보고서 자체가 입문 공고 11%·시니어 30%라고 적는다. 6개월 뒤 손에 남아야 하는 건 "6개 프로젝트, 실제 수치, 깨진 것과 고친 기록"이다.

로드맵으로서는 충분히 쓸 만하다. 다만 **"6개월"이라는 제목을 읽을 때는, 그 6개월이 무엇을 보장하지 않는지**를 같이 읽어야 한다.

## References

1. Movez(@0xMovez), "How to become a Robotics Engineer in 6 months (Full-Course)", X 아티클, 2026-12-05. <https://x.com/0xMovez/status/2129225587289890865> — 전재본: <https://agientry.com/en/articles/robotics-engineer-6-month-course>
2. TheRobotStudio, SO-ARM100 / SO-101 저장소와 BOM. <https://github.com/TheRobotStudio/SO-ARM100>
3. Hugging Face, LeRobot. <https://github.com/huggingface/lerobot>
4. 森茂洋 (Classmethod), "SO-ARM101 に LeRobot の ACT で模倣学習させてみた", DevelopersIO, 2026-03-07. <https://dev.classmethod.jp/articles/lerobot-so-arm101-act-training-eval/>
5. Chi et al., "Demonstrating Berkeley Humanoid Lite", arXiv:2504.17249 (RSS 2025). <https://arxiv.org/abs/2504.17249> · <https://lite.berkeley-humanoid.org/>
6. HybridRobotics, Berkeley-Humanoid-Lite 저장소. <https://github.com/HybridRobotics/Berkeley-Humanoid-Lite>
7. CareersInRobotics, "Robotics Hiring Report: January 2026", 2026-01-07. <https://careersinrobotics.com/hiring-report>
8. ROS 2 Documentation, Distributions(Lyrical Luth·Kilted Kaiju·Jazzy Jalisco EOL). <https://docs.ros.org/en/rolling/Releases.html>
9. NVIDIA, Isaac Sim Requirements(최소 RTX 4080·16GB VRAM·32GB RAM). <https://docs.isaacsim.omniverse.nvidia.com/latest/installation/requirements.html>
10. MIT OCW, 2.12 Introduction to Robotics (Fall 2005). <https://ocw.mit.edu/courses/2-12-introduction-to-robotics-fall-2005/>
11. Stanford Engineering Everywhere, CS223A Introduction to Robotics(16강). <https://see.stanford.edu/Course/CS223A>
12. Stanford, CS231n Deep Learning for Computer Vision (Spring 2026). <https://cs231n.stanford.edu/>
13. CMU, 16-735 Robotic Motion Planning (Fall 2010). <https://www.cs.cmu.edu/~motionplanning/>
14. ETH Zurich RSL, Robot Dynamics(자료는 Moodle 배포). <https://rsl.ethz.ch/education-students/lectures/robotdynamics.html>
15. ETH Zurich CVG, Robot Learning — Spring 2026. <https://cvg.ethz.ch/lectures/Robot-Learning>
16. Cornell, CS 4756 Robot Learning (Spring 2026). <https://cs.cornell.edu/courses/cs4756/2026sp>
17. RoboSEasy, A-Ba(SO-ARM101) MAX·비용 분석. <https://roboseasy.ai/products/a-ba-max> · <https://roboseasy.ai/docs/a-ba>
18. Russell Tedrake, *Robotic Manipulation* / *Underactuated Robotics*. <https://manipulation.csail.mit.edu/> · <https://underactuated.mit.edu/>
