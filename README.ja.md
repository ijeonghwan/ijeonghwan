<p align="center">
  <img src="assets/banner.svg" alt="Lee Jeonghwan - Embedded and Automotive Software" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ijeonghwan">한국어</a> · <a href="https://github.com/ijeonghwan/ijeonghwan/blob/main/README.en.md">English</a> · <b>日本語</b>
</p>

## 👋 はじめまして、イ・ジョンファンです

組込みと車載ソフトウェアに関心のある開発者です。
ハードウェアが実際に動くコードが好きで、作ったものは数値で検証するようにしています。

- 🎓 国民大学 電子工学部（2019 – 2026.08）
- 💻 Samsung 青年SWアカデミー（SSAFY）Javaトラック 受講中（2026.07 –）
- 🚗 関心分野：組込みシステム、車載通信（CAN）、ROS2、センサー信号処理

## 🛠 技術

**言語**

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge)

**組込み · 通信**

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

## 📂 プロジェクト

### 🚘 [Face Detection based eCall](https://github.com/ijeonghwan/face-detection-ecall)

運転者の顔を解析し、居眠りや前方不注視を検知すると **警告 → 救助要請 → 車両制御** までを行うマルチECUシステム

<p align="center">
  <a href="https://github.com/ijeonghwan/face-detection-ecall"><img src="assets/ecall-flow.svg" alt="eCallの信号フロー：Camera ECUがROS2でUI ECUとGateway ECUに警告値を送り、GatewayがCANでControl ECUを制御し、MQTTでSOSを送信する" width="100%"></a>
</p>

- **担当**：UI ECUの設計・開発（C++ ROS2ノード）、カメラ駆動、要件分析
- **結果**：ECU間の片方向遅延 最大2.2 ms · 1万件送信で欠落0件
- `C++` `ROS2` `CAN Bus` `MQTT` `Raspberry Pi` `FreeRTOS`

### 📡 [Co-Link 屋内測位](https://github.com/ijeonghwan/colink-indoor-positioning)

UWB・Wi-Fi・BLEを融合し、GPSが届かない屋内で位置を追跡するセンサーフュージョンノード

- **担当**：Wi-Fi測位環境の構築、RSSIによる距離推定と三辺測量の実装
- **結果**：20 m × 20 m の空間で最大誤差30 cm以内
- `Python` `UWB` `Wi-Fi RSSI` `BLE` `Raspberry Pi`

### 🎛 [MATLAB Audio Synthesis GUI](https://github.com/ijeonghwan/matlab-audio-synthesis-gui)

STFT解析、フィルタリング、フェーズボコーダ、グラニュラー・FM合成を一つにまとめたオーディオ信号処理ツール（個人プロジェクト）

- **担当**：企画からGUI設計、信号処理の実装まで全工程
- `MATLAB` `DSP` `STFT` `App Designer`

### 📈 [Auto CoinT Trading](https://github.com/2022-ELCO-Exhibition/Auto_CoinT_Trading)

強化学習（A2C）エージェントが株価チャートから買い・売り・様子見を判断するよう学習させる自動売買の実験（2022 ELCO展示会に出品）

- オープンソースの [RLTrader](https://github.com/quantylab/rltrader) をベースに、展示会のデモ向けに構成と設定を変更
- `Python` `PyTorch` `Reinforcement Learning`

## 💻 SSAFY プロジェクト

Samsung 青年SWアカデミー（SSAFY）の教育課程で作成したプロジェクトです。

| プロジェクト | 内容 | 技術 |
|---|---|---|
| [ゴールデンタイム](https://github.com/ijeonghwan/goldentime-photo-planner) | 天の川・日の出・日没・海割れをいつどこで撮れるかを計画するエージェント。天文・気象・潮汐・移動時間のデータを重ねて撮影可能な時間を計算 | Python, FastAPI, Agent, RAG |
| [LocalHub](https://github.com/ijeonghwan/localhub) | ソウルのスポット・祭り・生活情報を韓国語・英語・日本語で探せるローカルコミュニティWebサービス | Vue 3, Vite, Netlify Functions |
| [StudyMate](https://github.com/ijeonghwan/studymate) | 学習記録と目標達成率を管理し、AIコーチングを提供するREST API（2人ペア） | Java, Spring Boot, MyBatis, MySQL |
| [チームプルメイト](https://github.com/ijeonghwan/teamplmate-chatbot) | 議事録やチームルールから、誰が何をすると決めたかを探すドキュメントチャットボット（2人ペア） | Python, FastAPI, Chroma, RAG |
| [ビルリョスダ](https://github.com/ijeonghwan/borrow-db) | 校内の共用物品の貸出・返却を管理するWebサービス（2人ペア） | Java, Servlet/JSP, JDBC, MySQL |
| [Game Lab](https://github.com/ijeonghwan/game-lab-rag) | ゲームを選ぶとWikidataとWikipediaから根拠を探して答えるRAGサービス | Python, Streamlit, LangGraph, Chroma |

## 🏆 受賞

| 時期 | 受賞 | 大会 |
|---|---|---|
| 2026.03 | **革新賞** · 自動運転モビリティレース 1/10 Advanced 部門（[賞状](https://github.com/ijeonghwan/ijeonghwan/blob/main/assets/award-ev-autonomous-2026.jpg)） | 第5回 国際大学生EV自動運転競技大会（第13回 国際eモビリティエキスポ組織委員会 · 世界電気自動車協議会 主管） |
| 2022.12 | **入選** · 知能型ヒューマノイド部門（チーム ELCO） | 第20回 組込みソフトウェア競技大会（韓国組込みソフトウェア・システム産業協会、KESSIA） |

## 🌱 活動

| 期間 | 活動 |
|---|---|
| 2019 – | 国民大学 電子工学部 学術サークル **ELCO** · 2024–2025 会長 |
| 2023, 2025 | 韓国科学創意財団 **ソクソクキャンプ** 教育ボランティア · 2025 チームリーダー |

<p align="center">
  <img src="assets/footer.svg" alt="" width="100%">
</p>
