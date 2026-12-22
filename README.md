<p align="center">
  <img src="assets/hero-robot.svg" width="100%" alt="Vũ Xuân Dương: Robotics &amp; AI R&amp;D Engineer and full-stack web developer">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/xuanduong1009"><img src="https://img.shields.io/badge/LinkedIn-xuanduong1009-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://may-studio-red.vercel.app"><img src="https://img.shields.io/badge/Live_demo-M%C3%82Y_Studio-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo: MÂY Studio"></a>
  <img src="https://img.shields.io/badge/Ho_Chi_Minh_City-Vietnam-0E7490?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Ho Chi Minh City, Vietnam">
</p>

## 👋 About me

- 🤖 **Robotics & AI R&D Engineer.** I train reinforcement-learning controllers for a 29-DoF humanoid in NVIDIA Isaac Lab and build the ROS 2 autonomy around them.
- 🌐 **Full-stack web developer.** I design, test and ship web apps end to end: a live e-commerce store with Vietnamese payments, and a factory MES running on live CNC machine data.
- 🎓 **BSc in Information Technology**, HUFLIT (2022 – 2026).
- 🧪 **How I work:** measure before changing, and every change ships with a way to check it (tests, before/after numbers, logs).
- 💬 Vietnamese (native) · English (technical docs, papers, READMEs).

## 🛠️ Tech stack

<table>
  <tr>
    <td><b>Web</b></td>
    <td><img src="https://skillicons.dev/icons?i=nextjs,react,ts,vite,tailwind,threejs,nodejs,fastapi,postgres,prisma,redis&perline=11" alt="Next.js, React, TypeScript, Vite, Tailwind CSS, Three.js, Node.js, FastAPI, PostgreSQL, Prisma, Redis"></td>
  </tr>
  <tr>
    <td><b>Robotics & AI</b></td>
    <td><img src="https://skillicons.dev/icons?i=py,pytorch,ros&perline=11" alt="Python, PyTorch, ROS"> <img src="https://img.shields.io/badge/NVIDIA-Isaac_Lab_%2F_Isaac_Sim-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA Isaac Lab / Isaac Sim"> <img src="https://img.shields.io/badge/MuJoCo-simulation-1F6FEB?style=flat-square" alt="MuJoCo"></td>
  </tr>
  <tr>
    <td><b>DevOps & tools</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,githubactions,vercel,linux,git,supabase&perline=11" alt="Docker, GitHub Actions, Vercel, Linux, Git, Supabase"></td>
  </tr>
</table>

## 🚀 Featured projects

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://may-studio-red.vercel.app"><img src="assets/projects/may-studio.jpg" alt="MÂY Studio storefront"></a>
      <p><b>MÂY Studio</b>: bilingual fashion store, live</p>
      <p>Stock per colour × size reserved in a database transaction, VietQR (EMVCo) and VNPay payments confirmed by webhook, admin back office. 42 unit tests plus Playwright end-to-end; Lighthouse SEO 100.</p>
      <p><sub>Next.js 16 · TypeScript · Drizzle · Turso · Playwright</sub></p>
      <p><a href="https://may-studio-red.vercel.app">Live site</a> · <a href="https://github.com/xuanduong1009/may-studio">Code</a></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/xuanduong1009/rag-docs-chat"><img src="assets/projects/docs-chat.jpg" alt="Docs Chat answering from a document library"></a>
      <p><b>Docs Chat</b>: RAG chatbot with citations</p>
      <p>Answers questions from your own documents and cites the exact passages. Hybrid search (pgvector HNSW plus PostgreSQL full-text, merged by reciprocal rank fusion) and streamed answers. 21 tests; CI publishes the Docker image.</p>
      <p><sub>Next.js · PostgreSQL + pgvector · Drizzle · Transformers.js</sub></p>
      <p><a href="https://github.com/xuanduong1009/rag-docs-chat">Code</a></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/xuanduong1009/realtime-factory-dashboard"><img src="assets/projects/factory-dashboard.jpg" alt="Live factory dashboard with six machines"></a>
      <p><b>Realtime factory dashboard</b></p>
      <p>Machine states pushed to the browser over tRPC WebSocket subscriptions. Redis pub/sub lets several stateless API replicas serve one stream, and clients resume after a reconnect. Runs on simulated telemetry from 6 CNC machines.</p>
      <p><sub>React · tRPC · Redis · Prisma · PostgreSQL</sub></p>
      <p><a href="https://github.com/xuanduong1009/realtime-factory-dashboard">Code</a></p>
    </td>
  </tr>
</table>

## 🏭 Professional work

<sub>Built at my day job. The code is not public.</sub>

- **Manufacturing execution system (MES)**: a shop-floor system piloted on a live Haas VF-4 machining centre. React 19, FastAPI and PostgreSQL; 17 screens, 68 REST endpoints, 180 automated tests. Machine data is read-only by design: MTConnect and Haas Q-commands go through an allowlist, and tests prove no write command can be built.
- **Humanoid reinforcement learning**: whole-body control for a 29-DoF humanoid in Isaac Lab (PPO on 1,024 GPU environments). Raised the hardest sub-task from 0/16 to 16/16 held-out conditions across 150+ logged configurations.
- **Robot cell simulation**: rebuilt a cobot model from CAD (link positions within 0.01 mm) for Isaac Sim and settled a machine-tending cell's robot-base design with reach analysis before any hardware was built.

## 📂 More on GitHub

- [**DASpamMail**](https://github.com/xuanduong1009/DASpamMail): bilingual spam-email classifier, 98.6 % accuracy and 0.998 ROC-AUC on 1,139 held-out emails (TF-IDF, Naive Bayes, Linear SVM, Streamlit demo).
- [**AppNhanDienDoVat**](https://github.com/xuanduong1009/AppNhanDienDoVat): on-device object detection for Android (CameraX, TensorFlow Lite).
- [**WebGiaiTri**](https://github.com/xuanduong1009/WebGiaiTri): short-video web app (Next.js, Supabase).

## 🐍 Contribution activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xuanduong1009/xuanduong1009/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/xuanduong1009/xuanduong1009/output/github-snake.svg">
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/xuanduong1009/xuanduong1009/output/github-snake.svg">
</picture>

---

<p align="center">
  Open to full-stack web roles and freelance projects. The quickest way to reach me is <a href="https://www.linkedin.com/in/xuanduong1009">LinkedIn</a>.
</p>
