<h1 align="center">Hi 👋, I'm Malyavantham Giri</h1>
<h3 align="center">Python Backend & AI/ML Engineer | FastAPI • LLMs • GenAI • Computer Vision</h3>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=GiriMalyavantham99&label=Profile%20Views&color=0e75b6&style=flat" alt="Profile Views" />
  <img src="https://img.shields.io/badge/Status-Open%20to%20Work-2ea44f?style=flat" alt="Open to Work" />
  <img src="https://img.shields.io/badge/Location-Hyderabad%2C%20India-blue?style=flat" alt="Hyderabad, India" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/malyavanthamgiri/" target="_blank">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:girimalyavantham99@gmail.com">
    <img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

---

### 🌐 Public Projects

| Project | Stack | Highlights | Live / Code |
| :--- | :--- | :--- | :--- |
| **Showing Day Planner** | Python, Supabase, Vercel | Backend API, planner workflows, and automated `tests/` | [Repo](https://github.com/GiriMalyavantham99/showing-day-planner) • [Live Demo](https://showing-day-planner-flax.vercel.app) |
| **Leads API** | Python, Supabase, Vercel | REST API service with environment config and `tests/` suite | [Repo](https://github.com/GiriMalyavantham99/leads-api) • [Live Demo](https://leads-api-one.vercel.app) |
| **Hand Gesture Recognition** | Python, OpenCV | Real-time computer vision gesture classification | [Repo](https://github.com/GiriMalyavantham99/Hand-Gesture-Recognition) |

---

### 🏗️ Production & AI Engineering Projects (Case Studies)
> *Note: The systems below were built in production at Yalavarthi Software Solutions Pvt. Ltd. Source code is proprietary under NDA and cannot be published; architecture, design decisions, and measurable outcomes are shared below.*

```mermaid
flowchart LR
    C[Mobile / Web Client] -->|Auth + App Check| API[FastAPI Gateway]
    API -->|Intent / Task Routing| Q[RabbitMQ Async Queue]
    Q --> W1[LLM / VLM & RAG Workers]
    Q --> W2[GPU Vision & Media Workers]
    W1 --> DB[(MongoDB)]
    W2 --> S3[(Amazon S3)]
    W2 -->|FCM / Webhook| C
```

- 🎨 **AI-Powered Multimodal Image & Chat Platform** *(Python, FastAPI, LLMs, Amazon S3)*
  - Built LLM-based intent classification + rule-based routing across **9 request categories** (text chat, text-to-image, image-to-image, interior, exterior, garden, wall, floor, image enhancement).
  - Implemented server-to-server AI orchestration routing requests to specialized generation/transformation services with **Amazon S3** asset storage.

- 🤝 **AI Companion & Chat** *(Python, FastAPI, RabbitMQ, MongoDB, RAG, Firebase App Check & FCM)*
  - Built a personalized conversational AI platform with session-aware context (interests, hobbies, personality, relationship preferences).
  - Engineered async processing with **RabbitMQ + MongoDB** (**20% faster request handling**), automatic RabbitMQ reconnection, **Firebase App Check**, and **FCM** notifications.

- 🎭 **Image & Video Face Swap** *(Python, FastAPI, RabbitMQ, MongoDB, Computer Vision, GPU Optimization)*
  - Delivered single/couple image swaps and frame-by-frame video swaps preserving motion and audio fidelity.
  - Reduced GPU memory consumption by **30%** and improved video throughput by **40%** via parallel frame execution and cached face-analysis data.

- 🍽️ **Food Analysis System** *(Python, Vision-Language Models, GPU Optimization)*
  - Vision-based meal detection estimating item weights and calories with structured prompting and validation to prevent hallucinated/duplicate detections.
  - Cut GPU memory usage by **25%** and sped up inference by **30%**.

- ➗ **Math Problem Solver** *(Python, Computer Vision, Mathematical Reasoning, MathJax)*
  - Text + image math solver supporting **5 operations** (solve, simplify, differentiate, integrate, evaluate), preserving fractions, matrices, superscripts/subscripts, and returning structured MathJax solutions.

- 🤖 **AutoApply AI – Autonomous Multi-Portal Job Application Agent** *(Python, Playwright, Gemini 2.5 Flash, Groq)*
  - Automated end-to-end applications across LinkedIn Easy Apply, Naukri, and Indeed SmartApply (**100+ applications/day**).
  - Built a **3-tier screening-answer engine** (regex rules + persistent answer cache + Gemini 2.5 Flash / Groq LLMs), persistent 2FA browser sessions, resilient DOM recovery, and CSV audit telemetry.

---

### 👨‍💻 About Me

Software Engineer with **1+ year of production experience** building scalable REST APIs, asynchronous AI inference pipelines, and LLM/VLM/Computer Vision applications using **Python** and **FastAPI**.

- 🎯 **Open to Roles:** `Python Developer` • `FastAPI Developer` • `Python Backend Developer` • `AI Engineer` • `GenAI Engineer` • `LLM Engineer` • `Machine Learning Engineer`
- 💼 **Recent Experience:** Software Engineer at **Yalavarthi Software Solutions Pvt. Ltd.** *(Oct 2025 – Nov 2026)*
  - Cut API latency by **30%** and GPU utilization by **25%** via inference pipeline optimization
  - Reduced async request processing delays by **20%** using **FastAPI + RabbitMQ + MongoDB**
  - Triaged and resolved production incidents **35% faster** end-to-end
- 💬 **Ask me about:** Python, FastAPI, Async Queues (RabbitMQ), PyTorch, LLMs/VLMs, RAG, Computer Vision, GPU Memory Optimization, MongoDB, Docker
- 📫 **Reach me at:** [girimalyavantham99@gmail.com](mailto:girimalyavantham99@gmail.com)

---

### 🛠️ Tech Stack

**Languages & Frameworks**
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**AI/ML, GenAI & Computer Vision**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Transformers](https://img.shields.io/badge/Transformers-FF9D00?style=for-the-badge)
![LLMs & VLMs](https://img.shields.io/badge/LLMs%20%26%20VLMs-412991?style=for-the-badge)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![Diffusion Models](https://img.shields.io/badge/Diffusion%20Models-8A2BE2?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![GPU Optimization](https://img.shields.io/badge/GPU%20Optimization-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

**Data, Messaging, Automation & Cloud**
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%2FUbuntu-FCC624?style=for-the-badge&logo=linux&logoColor=black)

---

### 🎓 Education & Certifications

- **Bachelor of Technology (B.Tech)** — Jawaharlal Nehru Technological University, Anantapur *(2020 – 2024)* • **CGPA: 7.43**
- **Full Stack Python Certification** — NareshIT, Hyderabad
- **Python 101 for Data Science** — IBM Cognitive Class *(Nov 2024)*
- **SQL and Relational Databases** — IBM Cognitive Class *(Mar 2025)*
