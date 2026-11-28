<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1016,100:E3B45C&height=210&section=header&text=Amr%20Al-Qadi&fontSize=52&fontColor=F2EFE8&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20Production%20AI&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Amr Al-Qadi, AI Engineer" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=E3B45C&center=true&vCenter=true&width=620&lines=AI+Engineer+%40+Jiwar+Global+Systems;Multi-Agent+Systems+%C2%B7+Arabic+Voice+AI;RAG+%C2%B7+GraphRAG+%C2%B7+Computer+Vision;I+build+AI+that+runs+in+production" alt="Typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/amr-al-qadi-a57a19284"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:amrragab0434@gmail.com"><img src="https://img.shields.io/badge/Email-E3B45C?style=for-the-badge&logo=gmail&logoColor=0B1016" alt="Email" /></a>
  <a href="https://huggingface.co/11Amr"><img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
  <a href="https://www.kaggle.com/amralqadi"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <a href="https://amr698.github.io/"><img src="https://img.shields.io/badge/Portfolio-0B1016?style=for-the-badge&logo=githubpages&logoColor=E3B45C" alt="Portfolio" /></a>
</p>

---

### 👋 About me

I build AI that runs in production: tested, secured, and shipped, not left in notebooks.

My rule: **deterministic logic first, LLMs only where they add real value, and safety enforced in code, never left to a prompt.** The model never decides who you are.

---

### 🏭 Live in production · Jiwar Global Systems

> Company code is private. This is what I build there, not the code.

| Product | What I built |
|---|---|
| **JIWAR HUB** · schools | Egyptian-Arabic **voice assistant** for parents: 44 features through 38 whitelisted tools, identity from the auth token, every write confirmed by the parent. **Learning AI** for students: handwritten-mistake detection, photo-to-flashcards, spaced repetition, pronunciation scoring in 4 languages, Quran recitation checking. 757 tests, 99% coverage. |
| **JIWAR Marketing** · marketing agencies | **30-agent** platform a marketing agency uses for clients in 10+ sectors: agents answer customers on WhatsApp, Messenger, and Instagram in Egyptian Arabic, book appointments, take orders, and handle ads, call analysis, and content. Agents suggest actions and the backend decides whether to run them. ~40K lines of code, 950+ tests. |
| **JIWAR Community** · residential compounds | Assistant for 17 user roles, **RAG** with database-level isolation (94% top-5 retrieval, 0 leaks in testing), and an on-premise ID-card reader (98% accuracy). |
| **JIWAR SPORT** · gyms | Real-time CCTV safety with a custom-trained **YOLOv8** fire/smoke/weapon detector (mAP50 0.83), plus crowd, fall, and intrusion detection. |

---

### 🤝 Freelance consulting

**ErgoFlow: AI-Powered Ergonomic Risk Assessment** · Technical Consultant, AI / Computer Vision · 2026

Technical consultant to a university Industrial Engineering capstone team (Saudi Arabia) building a system that scores ergonomic risk for workers in a glass manufacturing plant from ordinary phone video. I reviewed their work and designed how the full system should be built; the students build and deliver the final system.

- **Audit:** found that the prototype filled in simulated angle data when video processing failed, trained its ML model on labels derived from its own inputs (a meaningless ~100% accuracy), and measured trunk bend in a way that flagged correct straight-back lifting as risky.
- **Reference pipeline:** MediaPipe 3D pose → joint angles → full REBA scoring → Random Forest checked with leave-one-worker-out and a shuffled-label leakage test → MILP task rotation (PuLP) → Simio simulation design → Streamlit dashboard. 11 unit tests, passing on two Python/PuLP versions.
- **Guides:** a 119-page implementation guide (Arabic) and a 27-page review guide. Every code block was extracted from tested source and run end to end on real plant footage.
- **Data protocol:** filming standards, two independent raters with weighted Cohen's κ, worker consent, and automatic face and logo blurring.

`MediaPipe` `OpenCV` `scikit-learn` `PuLP (MILP)` `Simio` `Streamlit` `pytest`

> Client code, data and documents are confidential.

---

### 🚀 My own projects

<table>
<tr>
<td width="50%" valign="top">

#### 🦅 [EagleVision](https://github.com/AMR698/Eaglevision)
Real-time equipment monitoring from video: **YOLOv8 + ByteTrack** tracking, **optical flow** to tell working from idle (even when only the arm moves), and a rule-based state machine for digging / swinging / dumping / waiting. Streamed over **Kafka** to a live dashboard.

`Python` `YOLOv8` `ByteTrack` `OpenCV` `Kafka` `Streamlit`

</td>
<td width="50%" valign="top">

#### 🏥 [Medical AI Diagnostics](https://huggingface.co/11Amr)
*Graduation project · team of 3*  
**7 deep-learning models** behind one API (brain tumor 98.1%, eye disease 97.8%, kidney 97.5%, heart segmentation 97.3%, chest X-ray 96.9%, breast cancer 96.7%, skin cancer 96.2%), plus a **RAG chatbot** that explains each result to the patient in Arabic and English.

`TensorFlow` `EfficientNet` `U-Net` `LangChain` `ChromaDB` `FastAPI`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ⚖️ Legal GraphRAG · in progress
Hybrid **RAG + knowledge graph** for Egyptian law: routes each question between vector search and graph traversal, with article-level chunks and explicit citation links kept apart from LLM-suggested ones.

`Neo4j` `Vector Search` `LLMs` `Python`

</td>
<td width="50%" valign="top">

#### 🛡️ [SQL Injection Scanner](https://huggingface.co/11Amr)
RAG-based static analyzer for **8 languages**: retrieves OWASP patterns from ChromaDB and returns JSON reports with severity, risk score, exploit explanation, and the fixed code.

`LangChain` `Gemini` `ChromaDB` `Flask` `Docker`

</td>
</tr>
</table>

---

### 🛠️ Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,fastapi,nestjs,postgres,redis,kafka,docker,tensorflow,pytorch,opencv,git,linux&perline=13" alt="Tech stack" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LLMs-Claude%20·%20Gemini%20·%20OpenAI-0B1016?style=flat-square&labelColor=E3B45C" alt="LLMs" />
  <img src="https://img.shields.io/badge/RAG-LangChain%20·%20pgvector%20·%20ChromaDB%20·%20Neo4j-0B1016?style=flat-square&labelColor=E3B45C" alt="RAG" />
  <img src="https://img.shields.io/badge/Voice-Whisper%20·%20Azure%20Speech-0B1016?style=flat-square&labelColor=E3B45C" alt="Voice" />
  <img src="https://img.shields.io/badge/Vision-YOLOv8%20·%20ByteTrack-0B1016?style=flat-square&labelColor=E3B45C" alt="Vision" />
  <img src="https://img.shields.io/badge/Automation-n8n-0B1016?style=flat-square&labelColor=E3B45C" alt="Automation" />
</p>

---

### 🏆 Highlights

- 🥇 **1st place, 3 weeks in a row** · 30-Day AI & Analytics Sprint, Instant Software Solutions
- 👨‍🏫 Teaching AI automation to school students · Future Gate National Schools
- 🎓 B.Sc. Computer Science · October Higher Institute for Computer Science (CSI), 2026

---

### 🐍 Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AMR698/AMR698/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AMR698/AMR698/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/AMR698/AMR698/output/github-contribution-grid-snake.svg" alt="Contribution snake animation" />
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:E3B45C,100:0B1016&height=110&section=footer" width="100%" alt="" />
</p>
