# 유동길 (Donggil You)

수중 로봇의 위치추정과 3차원 복원을 연구합니다. SLAM, 소나, LiDAR

## 학력과 경력

- **POSTECH 전자전기공학과 박사과정** (2027 예정)
- **연구원, 포스텍-한수원 로봇연구센터** (2026.02 ~ 현재)
- **오토노머스에이투지 정밀지도개발팀, 매니저** (2024.08 ~ 2025.10)
- **광운대학교 로봇학과 석사** (2022.03 ~ 2024.02)
- **광운대학교 로봇학부 학사** (2015.03 ~ 2022.02)

## 주요 프로젝트

### GTBot: 수중 로봇 실측 궤적 측정 시스템
ArUco 마커를 단 수상 로봇 여러 대로 수중 로봇의 이동 경로를 측정합니다. 팀 프로젝트에서 제어를 제외한 하드웨어 설계, 위치와 자세 인식, LiDAR, 통신과 시간 동기를 맡았습니다. ([GTGUI](https://github.com/Donggil-You/GTGUI), [3dlidar](https://github.com/Donggil-You/3dlidar))

### 수중 벽면 3차원 복원 (한수원)
수중 로봇이 벽면을 레이저로 스캔하고, 그 결과로 벽의 형상을 3차원으로 복원합니다.

<img src="assets/wall_laser.jpg" height="200" alt="수중 로봇이 벽면에 레이저를 비추는 모습">

### 전방주사소나 특징점 매칭 (ICCAS 2026)
수중 점검을 위한 contrastive patch descriptor 기반 소나 영상 매칭 방법입니다.

<img src="assets/sonar_matching.jpg" height="420" alt="소나 특징점 매칭 결과 비교">

### 자율주행 정밀지도 자동 갱신 (오토노머스에이투지)
주행 점군과 기존 지도를 비교해 연석, 차선, 표지판 변화를 탐지하고, 동적 위험요소를 수집하고 검증했습니다.

### 고방사선 폐쇄공간 드론 SLAM과 방사선 3차원 매핑 (한수원)
<img src="assets/radiation_map.jpg" height="240" alt="3차원 방사선 지도">

### 저조도 환경 Visual Odometry
CycleGAN 기반 영상 개선으로 어두운 환경의 위치추정 성능을 높였습니다. (석사 학위논문, IJCAS 2023)

<img src="assets/lowlight.jpg" width="100%" alt="원본, EnlightenGAN, 제안 방법의 영상 비교"><br><sub>왼쪽부터 원본, EnlightenGAN, 제안 방법</sub>

### F1TENTH 자율주행 레이싱 (IROS 2021)
2D LiDAR 기반 주행 알고리즘으로 가상 부문 34팀 중 3위, 국내 1위를 했습니다.

<img src="assets/f1tenth.jpg" height="220" alt="F1TENTH 3위 상장">

## 논문
**학술지**
- J. Jung, **D. You**, K. Lee, J. Oh, "3D Radiation Mapping Using Gaussian Process Regression with Intensity Projection," *Advanced Intelligent Systems*, 2024
- **D. You**, J. Jung, J. Oh, "Enhancing Low-light Images for Monocular Visual Odometry in Challenging Lighting Conditions," *IJCAS*, 2023
- **D. You**, J. Jung, J. Oh, "Image Enhancement Methods for Visual SLAM in Low-Light Environments," *로봇학회논문지*, 2023

**학술대회**
- **D. You** et al., "Contrastive Patch Descriptors based Feature Matching Method using Forward-Looking Sonar for Underwater Inspection," ICCAS 2026
- **D. You** et al., "Enhancing Depth Image with Richer Convolution Feature for Improved Perception," ICCAS 2023
- 국내 학술대회 3편 (2022, 2023)

## 기술
C++, Python, ROS / ROS 2, PyTorch, SLAM (ORB-SLAM3, Cartographer), PostgreSQL, Docker
