<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f0c29,40:302b63,70:00d4ff,100:7c3aed&height=260&section=header&text=NAKUL%20DAGADE&fontSize=64&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Backend%20Engineer%20%C2%B7%20Computer%20Vision%20%C2%B7%20DevOps&descAlignY=60&descSize=20" width="100%"/>

<a href="https://github.com/nakuldagade">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=700&color=00D4FF&center=true&vCenter=true&width=720&height=45&lines=Event-driven+systems+with+Spring+Boot+%26+Kafka+%E2%9A%A1;Seeing+through+camouflage+with+YOLOv8+%2B+SINet-V2+%F0%9F%91%81;Racket-sports+analytics+from+a+single+phone+%F0%9F%8F%B8;3x+Hackathon+Winner+%F0%9F%8F%86;B.Tech+IT+%E2%80%A2+Honors+in+DevOps+%E2%80%A2+CGPA+9.215" alt="Typing SVG" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/DJSCE-Mumbai-7c3aed?style=for-the-badge" />
<img src="https://img.shields.io/badge/CGPA-9.215-00d4ff?style=for-the-badge" />
<img src="https://img.shields.io/badge/Hackathons-3x%20Winner-f59e0b?style=for-the-badge" />
<img src="https://img.shields.io/badge/Open%20to-Internships-22c55e?style=for-the-badge" />

</div>

<br/>

## 👨‍💻 About Me

I build **resilient backends** and **vision systems that work outside the lab**. Backend by habit, ML by curiosity.

```text
nakul@mumbai:~$ whoami
> B.Tech IT (Honors in DevOps) @ DJSCE
> Java · Spring Boot · Kafka · Redis  →  event-driven backends
> PyTorch · YOLO · OpenCV             →  computer vision
> Docker · Jenkins · CI/CD            →  ship it, monitor it
nakul@mumbai:~$ status --open-to
> internships · collaborations
```

### 🏆 Hackathon Wins
<div align="center">

| 🏅 | Event | Result |
|:--:|---|---|
| 🥉 | **Elevate 1.0 Hackathon**, organized by DJS NSDC | 2nd Runner-Up · 900+ teams |
| 🥈 | **RSET Trigon 2.0 – Doomsday Data Hackathon**, organized by Rajasthani Sammelan Education Trust (RSET) | 2nd Position |
| 🥈 | **Project Presentation**, DJS ISME | 2nd Position |

</div>

<br/>

## 🛠 Tech Arsenal

<div align="center">

**Languages**<br/>
<img src="https://skillicons.dev/icons?i=java,python,js,ts,cpp&theme=dark" />

**Backend & Data**<br/>
<img src="https://skillicons.dev/icons?i=spring,kafka,redis,fastapi,nodejs,postgres,mysql,prisma&theme=dark" />

**Frontend**<br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,html,css,threejs&theme=dark" />

**AI / ML**<br/>
<img src="https://skillicons.dev/icons?i=pytorch,opencv,sklearn,numpy,pandas&theme=dark" />

**DevOps & Cloud**<br/>
<img src="https://skillicons.dev/icons?i=docker,git,github,jenkins,aws,azure,prometheus,grafana&theme=dark" />

</div>

<br/>

## 🚀 Featured Projects

<details open>
<summary><b>👁 CamoVisionX: Camouflaged Human & Weapon Detection</b></summary>
<br/>

Multi-stage surveillance pipeline that finds **camouflaged humans (ghillie suits)** and **concealed weapons**. Combines YOLOv8m unified detection, SINet-V2 camouflage segmentation with refinement, and a confidence-fusion layer exported to **ONNX**.

| Metric | Value |
|---|---|
| mAP@0.5 | **86.3%** |
| Precision / Recall | 91.4% / 80.3% |
| Camouflaged humans | **88.2%** |
| Dataset | 33K images from 5 public sources |
| SINet-V2 fine-tune | ~6,000 frames · MAE 0.0177 |

Fusion rule labels each person **Confirmed** or **Uncertain**.

![YOLOv8](https://img.shields.io/badge/-YOLOv8-00FFFF?style=flat-square) ![SINet-V2](https://img.shields.io/badge/-SINet--V2-7c3aed?style=flat-square) ![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![ONNX](https://img.shields.io/badge/-ONNX-005CED?style=flat-square)

🔗 [Repository](https://github.com/nakuldagade/CamoVisionX)

</details>

<details open>
<summary><b>🛡 FraudGuard: Real-Time Fraud Detection Platform</b></summary>
<br/>

Event-driven platform on **Spring Boot + Kafka (4 topics)** with the **transactional outbox pattern**, idempotent producers, exponential-backoff retries and a dead-letter queue.

- ⚡ **Hybrid decision engine**: 4 configurable rules (Redis Lua, 5-min and 1-hr velocity features) plus an ML score
- 🔌 **Circuit breaker + 1.5 s timeout**: falls back to rules-only if ML is down
- 🔁 **Feedback loop**: analyst labels feed retraining, and a promotion gate only deploys a model that beats the current one (hot reload, score calibration)
- 📈 **Observability**: Prometheus/Grafana monitoring and k6 load tests

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Kafka](https://img.shields.io/badge/-Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

🔗 [Repository](https://github.com/nakuldagade/FraudGuard)

</details>

<details open>
<summary><b>🏸 RallyOS: Racket-Sports Analytics Platform</b></summary>
<br/>

Turns **one smartphone video** into match records across **6 sports**, with no training required.

- 🎯 Court fingerprinting, camera self-calibration, YOLO11 pose estimation
- 🏸 Physics-guided shuttle tracking (Viterbi candidate selection, drag model, Kalman filter)
- 🔊 Audio-visual hit detection (spectral-flux onsets with speed-of-sound correction)
- 🧠 Grounded LLM coach: every claim must cite verified stats, with template fallback
- ⚡ Live analysis in 5-second chunks over HTTP/SSE: **3.3–4.5 s latency, 0.6–0.73 real-time factor on a laptop CPU**
- ✅ **336 automated tests**

![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Three.js](https://img.shields.io/badge/-Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) ![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![SQLModel](https://img.shields.io/badge/-SQLModel-009688?style=flat-square)

🔗 [Repository](https://github.com/nakuldagade/RallyOS)

</details>

<details>
<summary><b>💸 ExpenseFlow: Reimbursement Management</b></summary>
<br/>

3-role (Admin / Manager / Employee) platform with a configurable approval engine: sequential or parallel approvers, required approvers and a minimum-approval percentage. JWT + BCrypt, RBAC, full approval history, OCR receipt pre-fill (Tesseract.js), live currency conversion, CSV export, 7 JUnit tests.

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

🔗 [Repository](https://github.com/nakuldagade/ExpenseFlow)

</details>

<br/>

## 📊 GitHub Analytics

<div align="center">

<img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=nakuldagade&theme=tokyonight&hide_border=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api?username=nakuldagade&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nakuldagade&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=nakuldagade&theme=tokyo-night&hide_border=true&area=true" width="100%"/>

<br/>

<img src="https://github-profile-trophy.vercel.app/?username=nakuldagade&theme=tokyonight&no-frame=true&row=1&column=7" />

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nakuldagade/nakuldagade/output/github-snake-dark.svg" />
  <img alt="snake eating contributions" src="https://raw.githubusercontent.com/nakuldagade/nakuldagade/output/github-snake.svg" width="100%" />
</picture>

</div>

<br/>

## 🎓 Certifications

<div align="center">

![ML Specialization](https://img.shields.io/badge/Machine%20Learning-DeepLearning.AI%20%26%20Stanford-00d4ff?style=for-the-badge)
![Agentic AI](https://img.shields.io/badge/Agentic%20AI-Vanderbilt-7c3aed?style=for-the-badge)
![DevOps](https://img.shields.io/badge/DevOps-Jenkins%20%C2%B7%20Azure%20DevOps-D24939?style=for-the-badge)

</div>

<br/>

## 📚 Currently Exploring

<div align="center">

![Agentic AI](https://img.shields.io/badge/-Agentic%20AI-302b63?style=for-the-badge)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![MLOps](https://img.shields.io/badge/-MLOps-1B1B2F?style=for-the-badge)
![Microservices](https://img.shields.io/badge/-Spring%20Cloud-6DB33F?style=for-the-badge&logo=spring&logoColor=white)

</div>

<br/>

## 🌐 Let's Connect

<div align="center">

<a href="https://www.linkedin.com/in/nakul-dagade-6b5b68344"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:nakuldagade146@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/nakuldagade"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=4000&pause=1000&color=7C3AED&center=true&vCenter=true&width=500&lines=Thanks+for+stopping+by!+%E2%9C%A8;Let's+build+something+great+together." />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:00d4ff,100:0f0c29&height=120&section=footer" width="100%"/>

</div>
