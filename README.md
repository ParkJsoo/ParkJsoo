**한국어** · [English](README.en.md)

<picture>
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg" />
  <img src="assets/header.svg" width="100%" alt="Henry · 박정수 — Computer Vision / Machine Learning / Robotics" />
</picture>

두 카메라로 로봇팔이 어디에 있는지 읽고, 다음 명령으로 집게가 얼마나 움직일지 예측합니다. 예측한 위치와 실제로 멈춘 위치가 얼마나 다른지 실물 로봇팔로 확인합니다.

## [MotionBrain](https://github.com/ParkJsoo/motionbrain) · 두 카메라로 제어하는 5축 로봇팔

[![외부와 집게 위 카메라로 본 로봇팔이 분홍 기둥을 들어 올려 내려놓는 과정](https://raw.githubusercontent.com/ParkJsoo/motionbrain/main/docs/assets/motionbrain-preview.gif)](https://github.com/ParkJsoo/motionbrain/blob/main/docs/assets/motionbrain-90s-ko.mp4?raw=true)

**[90초 프로젝트 소개](https://github.com/ParkJsoo/motionbrain/blob/main/docs/assets/motionbrain-90s-ko.mp4?raw=true)** · 미리보기는 실물 시험 5회차를 4배속으로 재생합니다.

**물체를 내려놓았는데 왜 실패로 기록했을까요?** 팔은 기둥을 세워 놓았지만, 후퇴를 끝내기로 한 순간 어깨각이 기준에 1.67° 못 미쳤습니다. [실물 시험 기록](https://github.com/ParkJsoo/motionbrain/blob/main/PORTFOLIO.md)에는 동작을 단계별로 판정한 근거를 담았습니다.

### 조작과 관제를 한 화면에서

[![왼쪽에는 카메라 영상과 어깨각 그래프, 오른쪽에는 로봇팔 수동 조작과 명령 이력](https://raw.githubusercontent.com/ParkJsoo/motionbrain/main/docs/assets/robot-console.png)](https://github.com/ParkJsoo/motionbrain/blob/main/docs/assets/robot-console.mp4?raw=true)

**[실물 조작 영상 · 13.3초](https://github.com/ParkJsoo/motionbrain/blob/main/docs/assets/robot-console.mp4?raw=true)** · 오른쪽에서 어깨를 내렸다 올리면 왼쪽의 영상과 각도 그래프가 함께 바뀝니다.

ESP32 모터 펌웨어부터 웹 관제까지 직접 구현했습니다. 버튼을 놓으면 제어기가 명령을 받았는지와 5축 출력이 모두 꺼졌는지를 따로 확인합니다.

### 영상으로 무엇을 예측할 수 있을까?

- **[이동 예측](https://github.com/ParkJsoo/motionbrain/blob/main/docs/visual-action-learning.md#팔꿈치-이동-예측과-두-기준선)** · 팔꿈치 동작 37건 중 시작 자세가 모델 범위에 든 33건을 비교했습니다. 명령별 평균 이동량을 쓸 때보다 동작 전 영상과 명령을 함께 쓸 때 두 카메라 영상에서 모두 평균 위치 오차가 작았습니다.
- **[한국어로 물체 찾기](https://github.com/ParkJsoo/motionbrain/blob/main/docs/vlm-object-selection.md)** · Qwen2.5-VL과 Grounding DINO로 물체를 찾고 주변을 다시 확인하도록 했습니다. 같은 사진 3장에서 요청한 물체를 모두 찾은 경우가 18건 중 10건에서 14건으로 늘었습니다.

첫 영상 속 팔은 시연 자세와 단계별 규칙에 따라 움직입니다. 위 두 모델은 별도 실험에서 평가했습니다.

[소스 코드](https://github.com/ParkJsoo/motionbrain) · [개발 포트폴리오](https://github.com/ParkJsoo/motionbrain/blob/main/PORTFOLIO.md) · [학습과 평가](https://github.com/ParkJsoo/motionbrain/blob/main/docs/visual-action-learning.md)

## 기술 스택

**언어**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C / C++](https://img.shields.io/badge/C%20%2F%20C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**비전 · 학습**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![torchvision](https://img.shields.io/badge/torchvision-B83A22?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**실험 · 시각화**

![Rerun](https://img.shields.io/badge/Rerun-516D65?style=flat-square) ![W&B](https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black) ![RViz](https://img.shields.io/badge/RViz-415A77?style=flat-square&logo=ros&logoColor=white) ![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat-square&logo=gazebo&logoColor=white) ![MuJoCo](https://img.shields.io/badge/MuJoCo-6D5B97?style=flat-square)

**시스템 · 임베디드**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![ROS2](https://img.shields.io/badge/ROS2-22314E?style=flat-square&logo=ros&logoColor=white) ![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

**애플리케이션 · 데이터**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

<details>
<summary>개발 도구 · 그 외 사용 경험</summary>

<br />

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)

- **프레임워크 · 데이터** · Next.js, Nuxt, React Native, Expo, Flutter, SQLAlchemy, Redis, Supabase
- **상태 · 폼 관리** · Pinia, Zustand, Vuex, TanStack Query(React Query), React Hook Form
- **운영 · 인터페이스** · Nginx, systemd, Shell Script, REST API
- **협업** · GitLab, Jira, Slack, Notion

</details>

[블로그](https://velog.io/@integer) · [LinkedIn](https://www.linkedin.com/in/jeongsu-park-%EB%B0%95%EC%A0%95%EC%88%98-2b1504375/)
