<div align="center">

# Aarav D.C.

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=620&lines=AI+Engineer+%C2%B7+LLM+apps+%26+agentic+RAG;Hybrid+retrieval+%E2%86%92+reranking+%E2%86%92+evaluation;I+measure+my+RAG+systems%2C+not+just+build+them;Open+to+AI%2FML+internships" alt="Typing SVG" /></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-aarav--dc-1f2328?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aarav-dc/)
[![Portfolio](https://img.shields.io/badge/Portfolio-aaravdc.com.np-1f2328?style=flat-square&logo=googlechrome&logoColor=white)](https://aaravdc.com.np)
[![Email](https://img.shields.io/badge/Email-dcaarav6%40gmail.com-1f2328?style=flat-square&logo=gmail&logoColor=white)](mailto:dcaarav6@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-58A6FF?style=flat-square&logo=readdotcv&logoColor=white)](https://aaravdc.com.np/resume.pdf)

</div>

---

### 👋 About me

I build **retrieval-augmented LLM systems** and then I prove they work. My focus is the part most RAG demos skip: chunking, hybrid retrieval, reranking and **evaluation with gold evidence, ablations and significance tests**. I'm a B.Tech CSE (AI & ML) student at Vignan's University with a backend side too: FastAPI, Pydantic and SQL.

> 💡 If a retrieval change can't show a number going up, it doesn't ship.

---

### 🔬 Currently building: ARA (Academic Research Assistant)

A **voice + text research assistant over academic PDFs** that runs on a **fully local LLM stack**. It uses a LangGraph agent, hybrid retrieval (BM25 + bge-m3 fused with Reciprocal Rank Fusion) and cross-encoder reranking. Every answer cites the file and page it came from.

<div align="center">

| Metric | Baseline | ARA | |
|:--|:--:|:--:|:--|
| **Recall@8** | 49% | **76%** | `+27 pts` |
| **Top-1 hit rate** | 21% | **57%** | `+36 pts` |
| **Recall, no-reranker mode** | — | **73%** | at `~0.1 s` retrieval |

<sub>Evaluated on 80 questions over 8 arXiv papers.</sub>

[![Repo](https://img.shields.io/badge/View_repo-Academic--Voice--Research--Assistant-1f2328?style=flat-square&logo=github)](https://github.com/Aarav562/Academic-Voice-Research-Assistant)

</div>

---

### 🧰 Tech stack

<div align="center">

| | |
|:--|:--|
| **LLM & RAG** | ![LangGraph](https://img.shields.io/badge/LangGraph-1f2328?style=flat-square&logo=langchain&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1f2328?style=flat-square&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-1f2328?style=flat-square&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-1f2328?style=flat-square&logo=huggingface&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-1f2328?style=flat-square) ![Groq](https://img.shields.io/badge/Groq-1f2328?style=flat-square) |
| **ML / DL** | ![PyTorch](https://img.shields.io/badge/PyTorch-1f2328?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-1f2328?style=flat-square&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-1f2328?style=flat-square&logo=keras&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1f2328?style=flat-square&logo=scikitlearn&logoColor=white) ![NLTK](https://img.shields.io/badge/NLTK-1f2328?style=flat-square) |
| **Backend** | ![Python](https://img.shields.io/badge/Python-1f2328?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-1f2328?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-1f2328?style=flat-square&logo=pydantic&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-1f2328?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-1f2328?style=flat-square&logo=sqlite&logoColor=white) ![REST API](https://img.shields.io/badge/REST_API-1f2328?style=flat-square) |
| **Data** | ![SQL](https://img.shields.io/badge/SQL-1f2328?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-1f2328?style=flat-square&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-1f2328?style=flat-square) ![Tableau](https://img.shields.io/badge/Tableau-1f2328?style=flat-square&logo=tableau&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-1f2328?style=flat-square) |
| **Apps & tools** | ![Streamlit](https://img.shields.io/badge/Streamlit-1f2328?style=flat-square&logo=streamlit&logoColor=white) ![React](https://img.shields.io/badge/React-1f2328?style=flat-square&logo=react&logoColor=white) ![Git](https://img.shields.io/badge/Git-1f2328?style=flat-square&logo=git&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-1f2328?style=flat-square&logo=jupyter&logoColor=white) |

</div>

---

### 🚀 Featured work

| Project | What it does | Highlights | Stack |
|:--|:--|:--|:--|
| [**ARA: Academic Research Assistant**](https://github.com/Aarav562/Academic-Voice-Research-Assistant) | Voice/text Q&A over academic PDFs, fully local | Recall@8 **49% → 76%**, citations to file + page | LangGraph · Ollama · ChromaDB · Streamlit |
| [**Vignan Placement Agent**](https://github.com/nabinkoirala452/Placement-Agent) <sub>team</sub> | Placement-cell assistant: sorts Gmail, posts Telegram announcements, answers questions over a SQL database | Natural-language → SQL, company prep via Tavily search | FastAPI · React · LangChain · Groq |
| [**AI Admission Assistance Chatbot**](https://github.com/nabinkoirala452/AI-Based-Admission-Assistance-Chatbot) <sub>team</sub> | RAG chatbot for university admissions, eligibility and deadlines | **489** Q&A pairs across **9** departments, LLM relevance grading | FastAPI · LangGraph · LLaMA 3 · React |
| [**Fake News Detection: Classical vs Neural**](https://github.com/Aarav562/Fake-News-Detection-Comparative-Analysis-of-Classical-vs-Neural-NLP-Models) | LR, Naive Bayes, SVM and BiLSTM compared on LIAR and ISOT | SVM **99.5% F1** on ISOT | scikit-learn · Keras · NLTK |

---

### 📊 GitHub stats

<div align="center">

<!-- Public instance below. If a card shows an error, run the workflow in .github/workflows/readme-cards.yml,
     then swap the two <img> tags for:  <img src="./profile/stats.svg" height="165" />  <img src="./profile/top-langs.svg" height="165" /> -->
<img src="https://github-readme-stats.vercel.app/api?username=Aarav562&show_icons=true&theme=transparent&hide_border=true&title_color=58A6FF&icon_color=58A6FF&cache_seconds=86400" height="165" alt="GitHub stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Aarav562&layout=compact&theme=transparent&hide_border=true&title_color=58A6FF&cache_seconds=86400" height="165" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=Aarav562&background=00000000&hide_border=true&ring=58A6FF&fire=58A6FF&currStreakLabel=58A6FF&currStreakNum=8B949E&sideNums=8B949E&sideLabels=8B949E&dates=8B949E&stroke=8B949E" alt="GitHub streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Aarav562&bg_color=00000000&color=8B949E&title_color=58A6FF&line=58A6FF&point=58A6FF&area=true&area_color=58A6FF&hide_border=true" width="100%" alt="Contribution graph" />

</div>

---

### 🎓 Education & achievements

| | |
|:--|:--|
| 🎓 **B.Tech CSE (AI & ML)** | Vignan's Foundation for Science, Technology & Research, Guntur · 2023 – present |
| 🏅 **COMPEX Scholarship** | Fully funded by the Government of India |
| 💼 **ML Data Annotator, STREET** | Jan – Apr 2026 · Annotated 50+ hours of football footage for computer vision training; refined labeling specs to cut annotator disagreement |
| 🧩 **450+ DSA problems** | Solved on LeetCode and GeeksforGeeks |
| 🤖 **Agentic AI Club** | Member |

---

### 🤝 Let's build something

I'm looking for **AI/ML internships** and happy to collaborate on **RAG, agents and retrieval evaluation**. If you're working on something where retrieval quality matters, I'd love to hear about it.

<div align="center">

[![Connect on LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-58A6FF?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aarav-dc/)
[![Email me](https://img.shields.io/badge/Email_me-1f2328?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dcaarav6@gmail.com)

<br/>

![Profile views](https://komarev.com/ghpvc/?username=Aarav562&style=flat-square&color=58A6FF&label=Profile+views)
![Last updated](https://img.shields.io/github/last-commit/Aarav562/Aarav562?style=flat-square&label=Last%20updated&color=1f2328)

</div>
