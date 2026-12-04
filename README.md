<p align="center">
  <img src="assets/banner.svg" alt="Lee Jeonghwan - Embedded and Automotive Software" width="100%">
</p>

<p align="center">
  <b>한국어</b> · <a href="https://github.com/ijeonghwan/ijeonghwan/blob/main/README.en.md">English</a> · <a href="https://github.com/ijeonghwan/ijeonghwan/blob/main/README.ja.md">日本語</a>
</p>

## 👋 안녕하세요, 이정환입니다

임베디드와 차량 소프트웨어에 관심이 있는 개발자입니다.
하드웨어가 실제로 움직이는 코드를 좋아하고, 만든 것은 수치로 검증하려고 합니다.

- 🎓 국민대학교 전자공학부 (2019 – 2026.08)
- 💻 삼성 청년 SW 아카데미(SSAFY) Java 트랙 교육 중 (2026.07 –)
- 🚗 관심 분야: 임베디드 시스템, 차량 통신(CAN), ROS2, 센서 신호처리

## 🛠 기술

**언어**

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge)

**임베디드 · 통신**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![ROS2](https://img.shields.io/badge/ROS2-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![CAN Bus](https://img.shields.io/badge/CAN%20Bus-444444?style=for-the-badge)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

**웹**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)

## 📂 프로젝트

### 🚘 [Face Detection based eCall](https://github.com/ijeonghwan/face-detection-ecall)

운전자 얼굴을 분석해 졸음·전방 미주시를 감지하면 **경고 → 구조 요청 → 차량 제어**까지 수행하는 다중 ECU 시스템

<p align="center">
  <a href="https://github.com/ijeonghwan/face-detection-ecall"><img src="assets/ecall-flow.svg" alt="eCall 신호 흐름: Camera ECU가 ROS2로 UI ECU와 Gateway ECU에 경고 값을 보내고, Gateway가 CAN으로 Control ECU를 제어하며 MQTT로 SOS를 보낸다" width="100%"></a>
</p>

- **역할**: UI ECU 설계·개발 (C++ ROS2 노드), 카메라 구동, 요구사항 분석
- **결과**: ECU 간 단방향 지연 최대 2.2 ms · 1만 건 전송 중 누락 0건
- `C++` `ROS2` `CAN Bus` `MQTT` `Raspberry Pi` `FreeRTOS`

### 📡 [Co-Link 실내 측위](https://github.com/ijeonghwan/colink-indoor-positioning)

UWB·Wi-Fi·BLE를 융합해 GPS가 닿지 않는 실내에서 위치를 추적하는 센서 융합 노드

- **역할**: Wi-Fi 측위 환경 구축, RSSI 거리 추정과 삼변측량 구현
- **결과**: 20 m × 20 m 공간에서 최대 오차 30 cm 이내
- `Python` `UWB` `Wi-Fi RSSI` `BLE` `Raspberry Pi`

### 🎛 [MATLAB Audio Synthesis GUI](https://github.com/ijeonghwan/matlab-audio-synthesis-gui)

STFT 분석, 필터링, 위상 보코더, 그래뉼러·FM 합성을 하나로 묶은 오디오 신호처리 도구 (개인 프로젝트)

- **역할**: 기획부터 GUI 설계, 신호처리 구현까지 전 과정
- `MATLAB` `DSP` `STFT` `App Designer`

### 📈 [Auto CoinT Trading](https://github.com/2022-ELCO-Exhibition/Auto_CoinT_Trading)

강화학습(A2C) 에이전트가 주가 차트를 보고 매수·매도·관망을 결정하도록 학습시키는 자동매매 실험 (2022 ELCO 전시회 출품)

- 오픈소스 [RLTrader](https://github.com/quantylab/rltrader)를 기반으로 전시회 시연에 맞게 구성과 설정을 변경
- `Python` `PyTorch` `Reinforcement Learning`

## 💻 SSAFY 프로젝트

삼성 청년 SW 아카데미(SSAFY) 교육과정에서 만든 프로젝트입니다.

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [골든타임](https://github.com/ijeonghwan/goldentime-photo-planner) | 은하수·일출·일몰·바다갈라짐을 언제 어디서 찍을지 계획해 주는 Agent. 천문·기상·물때·이동시간 데이터를 겹쳐 촬영 가능 시간을 계산 | Python, FastAPI, Agent, RAG |
| [LocalHub](https://github.com/ijeonghwan/localhub) | 서울의 장소·축제·생활 정보를 한국어·영어·일본어로 탐색하는 로컬 커뮤니티 웹 서비스 | Vue 3, Vite, Netlify Functions |
| [StudyMate](https://github.com/ijeonghwan/studymate) | 학습 기록과 목표 달성률을 관리하고 AI 코칭을 제공하는 REST API (2인 페어) | Java, Spring Boot, MyBatis, MySQL |
| [팀플메이트](https://github.com/ijeonghwan/teamplmate-chatbot) | 회의록·팀 규칙에서 누가 무엇을 하기로 했는지 찾아 주는 문서 챗봇 (2인 페어) | Python, FastAPI, Chroma, RAG |
| [빌려쓰다](https://github.com/ijeonghwan/borrow-db) | 교내 공용 물품의 대여·반납을 관리하는 웹 서비스 (2인 페어) | Java, Servlet/JSP, JDBC, MySQL |
| [Game Lab](https://github.com/ijeonghwan/game-lab-rag) | 게임을 고르면 Wikidata와 위키백과에서 근거를 찾아 답하는 RAG 서비스 | Python, Streamlit, LangGraph, Chroma |

## 🏆 수상

| 시기 | 수상 | 대회 |
|---|---|---|
| 2026.03 | **혁신상** · 자율주행 모빌리티 레이스 1/10 Advanced 부문 ([상장](https://github.com/ijeonghwan/ijeonghwan/blob/main/assets/award-ev-autonomous-2026.jpg)) | 제5회 국제 대학생 EV 자율주행 경진대회 (제13회 국제e모빌리티엑스포 조직위원회 · 세계전기차협의회 주관) |
| 2022.12 | **입선** · 지능형 휴머노이드 부문 (팀 ELCO) | 제20회 임베디드 소프트웨어 경진대회 (임베디드소프트웨어·시스템산업협회) |

## 🌱 활동

| 기간 | 활동 |
|---|---|
| 2019 – | 국민대학교 전자공학부 학술소모임 **ELCO** · 2024–2025 회장 |
| 2023, 2025 | 한국과학창의재단 **쏙쏙캠프** 교육봉사 · 2025 팀장 |

<p align="center">
  <img src="assets/footer.svg" alt="" width="100%">
</p>
