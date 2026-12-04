<p align="center">
  <img src="assets/banner.svg" alt="Lee Jeonghwan - Embedded and Automotive Software" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ijeonghwan">한국어</a> · <b>English</b> · <a href="https://github.com/ijeonghwan/ijeonghwan/blob/main/README.ja.md">日本語</a>
</p>

## 👋 Hi, I'm Lee Jeonghwan

I'm a developer interested in embedded and automotive software.
I like code that makes hardware actually move, and I try to verify what I build with numbers.

- 🎓 Kookmin University, School of Electrical Engineering (2019 – Aug 2026)
- 💻 Samsung Software Academy for Youth (SSAFY), Java track (Jul 2026 –)
- 🚗 Interests: embedded systems, in-vehicle networks (CAN), ROS2, sensor signal processing

## 🛠 Tech Stack

**Languages**

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge)

**Embedded · Communication**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![ROS2](https://img.shields.io/badge/ROS2-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![CAN Bus](https://img.shields.io/badge/CAN%20Bus-444444?style=for-the-badge)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

**Web**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)

## 📂 Projects

### 🚘 [Face Detection based eCall](https://github.com/ijeonghwan/face-detection-ecall)

A multi-ECU system that analyzes the driver's face and, on drowsiness or inattention, goes from **warning → rescue request → vehicle control**

<p align="center">
  <a href="https://github.com/ijeonghwan/face-detection-ecall"><img src="assets/ecall-flow.svg" alt="eCall signal flow: the Camera ECU sends warning values over ROS2 to the UI ECU and Gateway ECU; the Gateway controls the Control ECU over CAN and sends an SOS over MQTT" width="100%"></a>
</p>

- **Role**: designed and built the UI ECU (C++ ROS2 node), camera pipeline, requirements analysis
- **Result**: max one-way latency of 2.2 ms between ECUs · 0 messages lost out of 10,000
- `C++` `ROS2` `CAN Bus` `MQTT` `Raspberry Pi` `FreeRTOS`

### 📡 [Co-Link Indoor Positioning](https://github.com/ijeonghwan/colink-indoor-positioning)

A sensor-fusion node that tracks position indoors, where GPS does not reach, by combining UWB, Wi-Fi and BLE

- **Role**: set up the Wi-Fi positioning environment, implemented RSSI ranging and trilateration
- **Result**: max error within 30 cm in a 20 m × 20 m space
- `Python` `UWB` `Wi-Fi RSSI` `BLE` `Raspberry Pi`

### 🎛 [MATLAB Audio Synthesis GUI](https://github.com/ijeonghwan/matlab-audio-synthesis-gui)

An audio signal-processing tool that brings together STFT analysis, filtering, a phase vocoder, and granular and FM synthesis (solo project)

- **Role**: everything from planning to GUI design and signal-processing implementation
- `MATLAB` `DSP` `STFT` `App Designer`

### 📈 [Auto CoinT Trading](https://github.com/2022-ELCO-Exhibition/Auto_CoinT_Trading)

An automated-trading experiment in which a reinforcement-learning (A2C) agent learns to buy, sell or hold from stock price charts (shown at the 2022 ELCO exhibition)

- Based on the open-source [RLTrader](https://github.com/quantylab/rltrader), with the setup trimmed and reconfigured for the exhibition demo
- `Python` `PyTorch` `Reinforcement Learning`

## 💻 SSAFY Projects

Projects built during the Samsung Software Academy for Youth (SSAFY) program.

| Project | Description | Stack |
|---|---|---|
| [GoldenTime](https://github.com/ijeonghwan/goldentime-photo-planner) | Agent that plans when and where to photograph the Milky Way, sunrise, sunset and sea-parting by overlaying astronomy, weather, tide and travel-time data | Python, FastAPI, Agent, RAG |
| [LocalHub](https://github.com/ijeonghwan/localhub) | Local community web service for exploring Seoul places, festivals and living information in Korean, English and Japanese | Vue 3, Vite, Netlify Functions |
| [StudyMate](https://github.com/ijeonghwan/studymate) | REST API that tracks study logs and goal progress and offers AI coaching (pair project) | Java, Spring Boot, MyBatis, MySQL |
| [TeamplMate](https://github.com/ijeonghwan/teamplmate-chatbot) | Document chatbot that finds who agreed to do what in a team's meeting notes and rules (pair project) | Python, FastAPI, Chroma, RAG |
| [Borrow](https://github.com/ijeonghwan/borrow-db) | Web service for managing rental and return of shared campus equipment (pair project) | Java, Servlet/JSP, JDBC, MySQL |
| [Game Lab](https://github.com/ijeonghwan/game-lab-rag) | RAG service that answers questions about a chosen game with evidence from Wikidata and Wikipedia | Python, Streamlit, LangGraph, Chroma |

## 🏆 Awards

| Date | Award | Competition |
|---|---|---|
| Mar 2026 | **Innovation Award** · Autonomous Mobility Race 1/10 Advanced ([certificate](https://github.com/ijeonghwan/ijeonghwan/blob/main/assets/award-ev-autonomous-2026.jpg)) | 5th International University EV Autonomous Driving Competition (organized by the 13th International e-Mobility Expo Organizing Committee and the Global EV Association Network) |
| Dec 2022 | **Honorable Mention (입선)** · Intelligent Humanoid division (Team ELCO) | 20th Embedded Software Contest (Korea Embedded Software and System Industry Association, KESSIA) |

## 🌱 Activities

| Period | Activity |
|---|---|
| 2019 – | **ELCO**, academic club of the School of Electrical Engineering, Kookmin University · President 2024–2025 |
| 2023, 2025 | **Ssok-Ssok Camp**, science education volunteering run by KOFAC · Team leader in 2025 |

<p align="center">
  <img src="assets/footer.svg" alt="" width="100%">
</p>
