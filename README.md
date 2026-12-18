<h1 align="center">Hi 👋, I'm Etisam Ul Haq</h1>
<h3 align="center">🚀 Data Scientist | AI/ML Engineer</h3>

<p align="center">
  Building <a href="https://montlify.com/">Montlify</a> • 
  <a href="https://clipinsights.org/">Clip Insights</a>
</p>

---

## 👨‍💻 About Me

* I build **LLM systems — RAG, AI agents, MCP and fine-tuning — and ship them to production**
* Bachelor’s degree in Data Science from PUCIT, University of the Punjab
* 3+ years of experience in Data Science & Machine Learning, building real-world AI and software solutions
* Built and contributed to multiple end-to-end AI/ML and full-stack projects, delivering production-ready intelligent systems
* Currently exploring **advanced LLMs, agentic workflows, and scalable AI systems**
* 235+ lessons and 50+ students taught in Python, databases, AI and data analysis — rated 5.0 ★
* Open-source contributor to [Omnigent](https://github.com/omnigent-ai/omnigent), [ECC](https://github.com/affaan-m/ECC) and [SREGym](https://github.com/SREGym/SREGym)

---

## 🚀 Featured Projects

### [Clip Insights](https://clipinsights.org/) — AI browser extension for video
A Chrome extension that turns watching a video into working with it: one-click screenshots, timestamped notes that jump back to the moment, instant summaries and key points, a chat that answers questions from what is actually said in the video, and PDF export.
<br/>🔗 [Website](https://clipinsights.org/) · [Chrome Web Store](https://chromewebstore.google.com/detail/clip-insights/ccgechmifoecebnimnccgahnoklklilj) · [Demo video](https://youtu.be/qP1heQSfVUA)

### [Montlify](https://montlify.com/) — AI productivity platform
A SaaS platform bringing together 33+ AI tools for writing, research and workflow automation, with AI chatbots, user accounts and subscription plans. Long-running tasks run in the background so the platform stays fast.
<br/>🔗 [Website](https://montlify.com/) · [Demo video](https://www.youtube.com/watch?v=MBTz4eSRZwk)

### [Sovereign](https://sovereign-compliance.vercel.app) — AI compliance auditing platform
A self-hosted platform that audits contracts against GDPR, HIPAA and SOC 2 and returns a severity-ranked risk report, with every finding cited back to the exact clause and regulation it came from. Runs on private inference, so documents never leave your infrastructure.
<br/>🔗 [Live app](https://sovereign-compliance.vercel.app)

### [Overtone](https://overtone-rho.vercel.app/) — AI earnings-call research platform
A multi-tenant platform with a Chrome extension that turns an earnings call into research you can defend. Ask questions in plain language and every answer cites the exact timestamp it came from; capture slides, take timestamped notes, see where management hedged or left questions unanswered, and draft a memo.
<br/>🔗 [Live app](https://overtone-rho.vercel.app/) · [Chrome Web Store](https://chromewebstore.google.com/detail/overtone/gampgbjfhjeakgijkdjoapihiocmkjgc)

### [Agento Wear](https://agentowear.com) — Production e-commerce platform
A live online store with guest and account checkout, secure authentication, product and order management, payment integration, automated emails and an admin dashboard.
<br/>🔗 [Live store](https://agentowear.com)

---

## 🌍 Open Source Contributions

**[Omnigent](https://github.com/omnigent-ai/omnigent)**: open-source AI agent framework for orchestrating Claude Code, Codex, Cursor and custom agents (11k+ stars)
- [#168: Close a shell-command gate bypass](https://github.com/omnigent-ai/omnigent/pull/168) (merged). The safety-policy parser didn't treat a single `&` as a command separator, so a blocked command placed after it slipped through. Fixed the split and added tests.
- [#57: Fix a crash in the skill-blocking policy](https://github.com/omnigent-ai/omnigent/pull/57) (merged). A message of just a slash and spaces (e.g. `"/ "`) raised an `IndexError` and wrongly blocked the request. Guarded the input and added tests.

**[ECC](https://github.com/affaan-m/ECC)**: agent-harness optimization system for Claude Code, Codex, Cursor and more (290k+ stars)
- [#2364: Add Python CI (ruff, mypy, pytest)](https://github.com/affaan-m/ECC/pull/2364) (merged). The LLM-abstraction package had 89 tests that never ran in CI. Added a Python 3.11/3.12 CI job and fixed the config and lint issues it surfaced.

**[SREGym](https://github.com/SREGym/SREGym)**: benchmark that tests whether AI agents can resolve production incidents (430+ stars)
- [#1177: Give same-minute runs separate log files](https://github.com/SREGym/SREGym/pull/1177) (merged). Log files were named only by the minute and opened in append mode, so two runs started in the same minute mixed their logs into one file. Each run now claims its own file atomically (`_2`, `_3`, …), with 4 tests including 16 concurrent runs.

---

## 🛠️ Skills & Tech Stack

### 💻 Programming & Core
<p>
  <img src="https://skillicons.dev/icons?i=py,cpp,c,js,bash" />
</p>

---

### 📊 Data Science & Machine Learning
<p>
  <img src="https://skillicons.dev/icons?i=sklearn,tensorflow,pytorch,opencv" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge"/>
</p>

---

### 📈 Data Visualization & Monitoring
<p>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white"/>
  <img src="https://skillicons.dev/icons?i=grafana,prometheus" />
  <img src="https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
</p>

---

### 🤖 AI / LLMs & Generative AI
<p>
  <img src="https://img.shields.io/badge/LangChain-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/RAG-FF6F00?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/VectorDB-5A67D8?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/Transformers-FF9900?style=for-the-badge"/>
</p>

---

### 🔗 Automation & AI Tools
<p>
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white"/>
  <img src="https://img.shields.io/badge/Zapier-FF4A00?style=for-the-badge&logo=zapier&logoColor=white"/>
  <img src="https://img.shields.io/badge/Make-6D28D9?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/GoHighLevel-FF6D00?style=for-the-badge"/>
</p>

---

### 🌐 Web Development
<p>
  <img src="https://skillicons.dev/icons?i=django,flask,fastapi,html,css,tailwind,bootstrap" />
</p>

---

### 🗄️ Databases & Backend Services
<p>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,mongodb,sqlite,redis,supabase" />
</p>

---

### ⚙️ DevOps & Streaming
<p>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,nginx,git,github,githubactions,linux,kafka" />
  <img src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white"/>
</p>

---

### ☁️ Cloud & Deployment
<p>
  <img src="https://skillicons.dev/icons?i=aws,gcp,azure,vercel,netlify,heroku" />
</p>

---

## [🏆 Achievements](https://drive.google.com/drive/folders/1L_tCqdSnmY5GMvi7_HQh0bqpT7PlMyqY)

- 🥇 **PUCon** – Winner (Data Quest Hackathon: LLMs, RAG, Agents)
- 🥇 **TechFest** – Winner (AI/ML Hackathon)
- 🥇 **NUTEC** – Winner (Web Development Hackathon)
- 🥇 **PUCIT FYP Exhibition** – Winner
- 🥇 **Harvard CS50x Puzzle Day** – Winner
- 🏅 **Code Sprint LA** – 21st Position (out of 392 contestants / 244 teams worldwide)
- 🏅 Selected as a Section Leader (Mentor) for Stanford University’s Code in Place X program
- 🏅 Participated in SOFTEC, NaSCon, and multiple national and international hackathons, including LabLab AI global competitions

---

## 📫 Connect With Me

<p align="left">
  <a href="https://www.linkedin.com/in/etisamulhaq">
    <img src="https://skillicons.dev/icons?i=linkedin" />
  </a>
  <a href="mailto:etisamhaq24@gmail.com">
    <img src="https://skillicons.dev/icons?i=gmail" alt="Email" />
  </a>
</p>
