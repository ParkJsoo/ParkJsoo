[한국어](README.md) · **English**

<picture>
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg" />
  <img src="assets/header.svg" width="100%" alt="Henry · Jeongsu Park — Computer Vision / Machine Learning / Robotics" />
</picture>

I use two cameras to track a robot arm and predict how far its gripper will move after a command. I test those predictions against what the arm actually does.

## [MotionBrain](https://github.com/ParkJsoo/motionbrain/blob/main/README.en.md) · A five-axis robot arm with two cameras

[![External and gripper cameras show the arm picking up a pink block and setting it down](https://raw.githubusercontent.com/ParkJsoo/motionbrain/main/docs/assets/motionbrain-preview.gif)](https://github.com/ParkJsoo/motionbrain/blob/main/docs/assets/motionbrain-90s-en.mp4?raw=true)

**[Watch the 90-second introduction](https://github.com/ParkJsoo/motionbrain/blob/main/docs/assets/motionbrain-90s-en.mp4?raw=true)** · The preview shows physical trial 5 at 4× speed.

**Why did I count this as a failed trial?** The arm set the block down upright, but the shoulder was 1.67° short of the threshold when the controller ended the retreat. I explain how I evaluated each step in the [trial report](https://github.com/ParkJsoo/motionbrain/blob/main/PORTFOLIO.en.md).

### Manual control and live monitoring

[![Two camera feeds and shoulder angle on the left, manual controls and the command log on the right](https://raw.githubusercontent.com/ParkJsoo/motionbrain/main/docs/assets/robot-console.png)](https://github.com/ParkJsoo/motionbrain/blob/main/docs/assets/robot-console.mp4?raw=true)

**[Watch the 13.3-second recording](https://github.com/ParkJsoo/motionbrain/blob/main/docs/assets/robot-console.mp4?raw=true)** · As the operator lowers and raises the shoulder on the right, the camera feeds and angle graph update on the left.

I built the ESP32 motor firmware and the web console. When the operator releases a button, the console checks both the command acknowledgement and whether all five motor outputs have switched off.

### What can we predict from images?

- **[Motion prediction](https://github.com/ParkJsoo/motionbrain/blob/main/README.en.md#predicting-motion-from-images)** · Of 37 elbow moves, 33 started within the model’s range. On those 33, using the images and the planned command reduced mean position error in both views compared with using the average displacement per command.
- **[Object selection in Korean](https://github.com/ParkJsoo/motionbrain/blob/main/PORTFOLIO.en.md#vlms--selecting-objects-and-judging-motion)** · I tested Qwen2.5-VL and Grounding DINO on 18 requests across three photos. After I added a second check of each object and its surroundings, the system found every requested object in 14 cases, up from 10.

The arm in the first clip follows demonstrated poses and step-by-step rules. I evaluated these models separately.

[Source code](https://github.com/ParkJsoo/motionbrain) · [Portfolio](https://github.com/ParkJsoo/motionbrain/blob/main/PORTFOLIO.en.md) · [Training and evaluation (Korean)](https://github.com/ParkJsoo/motionbrain/blob/main/docs/visual-action-learning.md)

## Skills

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C / C++](https://img.shields.io/badge/C%20%2F%20C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Computer vision and machine learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![torchvision](https://img.shields.io/badge/torchvision-B83A22?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Experiments and visualization**

![Rerun](https://img.shields.io/badge/Rerun-516D65?style=flat-square) ![W&B](https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black) ![RViz](https://img.shields.io/badge/RViz-415A77?style=flat-square&logo=ros&logoColor=white) ![Gazebo](https://img.shields.io/badge/Gazebo-F58113?style=flat-square&logo=gazebo&logoColor=white) ![MuJoCo](https://img.shields.io/badge/MuJoCo-6D5B97?style=flat-square)

**Systems and embedded development**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![ROS2](https://img.shields.io/badge/ROS2-22314E?style=flat-square&logo=ros&logoColor=white) ![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

**Applications and data**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

<details>
<summary>Developer tools and other experience</summary>

<br />

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=flat-square&logo=platformio&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)

- **Frameworks and data** · Next.js, Nuxt, React Native, Expo, Flutter, SQLAlchemy, Redis, Supabase
- **State and forms** · Pinia, Zustand, Vuex, TanStack Query(React Query), React Hook Form
- **Operations and interfaces** · Nginx, systemd, Shell Script, REST API
- **Collaboration** · GitLab, Jira, Slack, Notion

</details>

[Blog (Korean)](https://velog.io/@integer) · [LinkedIn](https://www.linkedin.com/in/jeongsu-park-%EB%B0%95%EC%A0%95%EC%88%98-2b1504375/)
