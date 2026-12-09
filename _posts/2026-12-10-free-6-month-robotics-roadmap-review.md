---
layout: post
title: "무료 6개월 로보틱스 로드맵 — 원문 저자부터 링크 10개 실측까지 확인해 보니"
date: 2026-12-10 00:47:10 +0900
categories: [robotics]
tags: [robotics, ros2, lerobot, so-101, learning-roadmap, mit-ocw]
---

텔레그램·링크드인에 "6,500명 이상이 저장한 무료 6개월 로보틱스 로드맵"이 돌고 있다. 한국어 요약본은 출처를 "원문 학습 가이드 및 각 교육기관 공식 자료"라고만 적었다. 그래서 이 글은 세 가지를 했다. **원문이 누구 것인지 찾고**, 소개된 링크가 **살아 있는지 실측하고**, 로드맵을 따라갈 때 **알아 둘 함정**을 덧붙였다.

## 원문은 누구 것인가

원문은 Movez(@0xMovez)가 2026년 12월 5일 X 아티클로 올린 「How to become a Robotics Engineer in 6 months (Full-Course)」다. 공개 전재본이 남아 있다([Agientry 전재본](https://agientry.com/en/articles/robotics-engineer-6-month-course)). 원문 구성은 다음과 같다.

- 월별 학습 지도
- 엔지니어링 시트 15장(핀맵·H브리지·PID·IK 등)
- 무료 강의 11개, GitHub 저장소 20개, 유튜브 채널 12개
- AI 실습 파트너용 프롬프트 14개

"6,500명이 저장"은 X 북마크 수를 옮긴 것으로 보인다([AI Post](https://tg.me/aipost/9043)). 독립적으로 확인할 수는 없다.

한국어 요약본은 원문을 충실하게 줄였다. 다만 **두 가지가 빠졌다.**

1. 2개월 차 "8종 보드 3D 실습실"(robotics-lab-app.vercel.app)은 교육기관 자료가 아니다. **원문 저자가 직접 만든 브라우저 랩**이다. 원문에도 "my free browser lab"이라고 적혀 있다. 나쁜 자료라는 뜻은 아니다. 다만 MIT·스탠퍼드 강의와 같은 등급의 출처로 읽으면 안 된다.
2. 원문은 하드웨어 예산을 **세 트랙**으로 나눈다. 0달러, 표준 약 339달러, 프로 약 553달러다. 요약본에는 표준 트랙만 남았다.

## 링크 실측 — 10개 전부 살아 있다

2026-12-10에 `curl -L`로 확인했다. 모두 HTTP 200이었다.

| 월 | 자료 | 성격 | 메모 |
| --- | --- | --- | --- |
| 1 | [MIT 6.0001 Python](https://ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/) | MIT OCW | 2016년 가을 학기 녹화. Python 기초에는 지장 없음 |
| 2 | [Robotics Lab](https://robotics-lab-app.vercel.app/) | **원문 저자 개인 프로젝트** | 보드 8종 3D, 배선 미션 |
| 3 | [MIT 2.12 Introduction to Robotics](https://ocw.mit.edu/courses/2-12-introduction-to-robotics-fall-2005/) | MIT OCW | **2005년** 강의. 운동학·동역학 이론용이고 도구·실습은 낡음 |
| 4 | [ETH Programming for Robotics — ROS](https://rsl.ethz.ch/education-students/lectures/ros.html) | ETH 취리히 RSL | ROS 2 실습 |
| 5 | [MIT Robotic Manipulation](https://manipulation.csail.mit.edu/) | Russ Tedrake 교재 | 온라인 교재, 계속 갱신됨 |
| 5 | [Stanford CS223A](https://see.stanford.edu/Course/CS223A) | Stanford SEE | 운동학·동역학·제어 녹화 강의 |
| 5 | [Stanford CS231n](https://cs231n.stanford.edu/) | Stanford | 컴퓨터 비전 |
| 6 | [Hugging Face LeRobot](https://github.com/huggingface/lerobot) | 오픈소스 | 시범 학습(모방학습) 프레임워크 |
| 6 | [Berkeley CS 287 (2019)](https://people.eecs.berkeley.edu/~pabbeel/cs287-fa19/) | Pieter Abbeel | **2019년** 학기. 최신 VLA는 다루지 않음 |

1~3개월 차 강의는 10~20년 된 것이 섞여 있다. 회로·Python·운동학은 시간이 지나도 변하지 않는다. 하지만 **6개월 차 "로봇 학습"은 2019년 강의 하나로는 부족하다.** 원문도 이 점을 의식했다. 그래서 ETH가 공개한 2026년 로봇 학습 강의와 Cornell CS 4756을 추가로 소개한다([전재본 Month 6 절](https://agientry.com/en/articles/robotics-engineer-6-month-course)). 요약본에서는 이 부분이 빠졌다.

## 339달러는 어디서 나오나

원문의 표준 트랙 가격은 다음과 같다. 모두 **저자가 집계한 가격**이다.

| 월 | 구매 | 저자 기재 가격 |
| --- | --- | --- |
| 1 | 스타터 키트 + 인두(Pinecil V2) | $68.98 |
| 2 | ESP32 DevKit | ≈$5 |
| 3 | SO-101 팔로워 암 부품 | $121.94 |
| 4 | Raspberry Pi 4 | ≈$35–75(RAM에 따라 다름) |
| 6 | SO-101 리더 암 | $107.94 |

핵심은 **SO-101**이다. TheRobotStudio와 Hugging Face가 만든 오픈 로봇 팔이다. 공식 저장소 BOM을 보면 Feetech STS3215 서보가 개당 $13.89다. 리더/팔로워 한 쌍에 서보 12개가 들어간다(기어비 1/345 7개, 1/191 2개, 1/147 3개). 모터 제어보드는 개당 $10.6이다([TheRobotStudio/SO-ARM100 README](https://github.com/TheRobotStudio/SO-ARM100)). 저자 가격은 이 BOM과 맞는다.

요약본의 "6개 모터를 사용하는 로봇 팔"은 팔 한 대 기준이다. 6개월 차 시범 학습에는 **사람이 손으로 움직이는 리더 암과 그 움직임을 따라 하는 팔로워 암이 둘 다 필요하다.** 서보는 12개가 된다.

가격에서 빠진 것도 있다. 3D 프린팅, 배송비, 세금은 별도다. 한국에서 Alibaba 부품을 사면 배송비와 리드타임이 무시할 수 없는 수준이다. 공식 README에는 국가별 키트 판매처 목록이 있으니, 프린터가 없다면 출력 프레임 포함 키트를 보는 게 현실적이다.

## 따라 할 때의 함정 몇 가지

**ROS 2 배포판은 LTS를 고른다.** 4개월 차 ROS 2 실습은 장기지원(LTS) 배포판으로 시작하는 게 안전하다. Ubuntu 버전과 배포판은 짝이 정해져 있다. 비 LTS를 고르면 패키지가 빨리 끊긴다. 버전 짝은 [ROS 2 공식 배포판 목록](https://docs.ros.org/en/rolling/Releases.html)에서 확인한다.

**시뮬레이터 사양을 먼저 본다.** 원문 순서는 Falstad·Wokwi(회로) → Gazebo(ROS 2) → MuJoCo(제어·학습)다. Isaac Sim은 선택이다. 저자는 Isaac Sim 최소 사양을 RTX 4080급(VRAM 16GB)으로 적었다. 노트북으로 공부한다면 MuJoCo까지만 계획하는 게 맞다.

**"주 10~15시간"은 하한선에 가깝다.** 저자 근거는 "Coursera 로보틱스 과정이 제시하는 속도"다. 그런데 이 로드맵은 강의 몇 개에 하드웨어 조립·디버깅을 더한 것이다. 납땜 불량이나 접지 하나로 주말이 통째로 날아가는 일은 흔하다. 원문도 "로봇은 코드보다 배선에서 훨씬 자주 고장 난다"고 1개월 차부터 경고한다.

**6개월 차의 목적은 "취업 포트폴리오"다.** 원문 마지막 장의 제목이 "Teach the arm, then get hired"다. 학습 목표가 연구라면 5개월 차의 Tedrake 교재와 Lynch·Park의 *Modern Robotics*를 더 깊게 파는 게 맞다. 6개월이라는 기간은 "입문 포트폴리오"에 맞춘 것이다.

## 정리

- 원문은 Movez(@0xMovez)의 2026-12-05 X 아티클이다. 한국어 요약본은 저자를 밝히지 않았다.
- 소개 링크 10개는 2026-12-10 기준 모두 살아 있다. 다만 MIT 2.12(2005), CS 287(2019)처럼 오래된 강의가 섞여 있다.
- 339달러는 SO-101 공식 BOM과 맞는다. 이 금액은 리더/팔로워 한 쌍 기준이고 3D 프린팅·배송·세금은 별도다.
- "8종 보드 실습실"은 원문 저자 개인 프로젝트다.
- 6,500명 저장, 주 10~15시간, Isaac Sim 사양 같은 수치는 원문 저자의 주장이다. 제3자 검증은 확인하지 못했다.

출발점으로는 괜찮은 지도다. 그대로 따르기보다 **5·6개월 차를 최신 강의(ETH 2026 로봇 학습, Cornell CS 4756)로 보강하는 것**을 권한다.

## References

1. Movez(@0xMovez), "How to become a Robotics Engineer in 6 months (Full-Course)", X 아티클, 2026-12-05 — 전재본: <https://agientry.com/en/articles/robotics-engineer-6-month-course>
2. AI Post, 로드맵 소개 게시물, 2026-12-09. <https://tg.me/aipost/9043>
3. TheRobotStudio, SO-ARM100 / SO-101 README(BOM). <https://github.com/TheRobotStudio/SO-ARM100>
4. Hugging Face, LeRobot. <https://github.com/huggingface/lerobot>
5. MIT OCW, 6.0001 Introduction to Computer Science and Programming in Python (Fall 2016). <https://ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/>
6. MIT OCW, 2.12 Introduction to Robotics (Fall 2005). <https://ocw.mit.edu/courses/2-12-introduction-to-robotics-fall-2005/>
7. ETH Zurich RSL, Programming for Robotics — ROS. <https://rsl.ethz.ch/education-students/lectures/ros.html>
8. Russ Tedrake, *Robotic Manipulation* (MIT). <https://manipulation.csail.mit.edu/>
9. Stanford Engineering Everywhere, CS223A Introduction to Robotics. <https://see.stanford.edu/Course/CS223A>
10. Stanford, CS231n. <https://cs231n.stanford.edu/>
11. Pieter Abbeel, Berkeley CS 287 Advanced Robotics (Fall 2019). <https://people.eecs.berkeley.edu/~pabbeel/cs287-fa19/>
12. ROS 2 Documentation, Distributions. <https://docs.ros.org/en/rolling/Releases.html>
