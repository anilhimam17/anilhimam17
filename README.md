# Godugu Anil Himam — Software Engineer

> Building and deploying software, data and AI systems — with a focus on LLM agents and multimodal AI.

## About Me

I'm a **Junior Software Engineer** based in Edinburgh, UK, with a BSc in Computer Science with Honours in Artificial Intelligence from Heriot-Watt University.

My work sits across **software engineering, data engineering, AI/ML and multimodal systems**. I enjoy taking ideas from research and turning them into working systems: from computer-vision models and LLM agents to data pipelines and deployed web applications.

Most recently, I won a **bronze medal 🥉 (698th of 7,142, top 10%)** in Google DeepMind's **Gemma 4 Developer Agent Competition** on Kaggle. It left me with the question I'm working on now: why can a model small enough for consumer hardware find a bug, but not reliably fix it?

## Featured Projects

### 🥉 [Gemma 4 Developer Agent](https://github.com/anilhimam17/Rethinking-Deeply) — Kaggle × Google DeepMind, Dec 2026

An autonomous coding agent that fixes real issues in Python repositories, running offline on **Gemma 4 31B (INT4)** and scored SWE-bench style on hidden tests.

- Finished **698th of 7,142 (top 10%, bronze medal)**, scoring **0.17** on both the public and private leaderboards.
- Tested three levers across controlled runs: **context and prompt engineering, sub-agents and LoRA adapters**.
- **Simple won.** A code-analysis sub-agent only matched the single agent (22/75 tasks each). A LoRA adapter solved 33/87 tasks against 35/87 without it, and ran 13% slower.
- **Finding bugs was not the bottleneck; fixing them was.** In one 87-task analysis, the agent read the correct file in 92% of tasks and edited it in 77%, but solved only 40%.
- Built a trace-analysis library and CLI to explain each result from the agent's own logs.

[Code and experiment log](https://github.com/anilhimam17/Rethinking-Deeply) · [Technical report](https://drive.google.com/file/d/1MXCeGy5CfF9ip_c-CVbApauuS3_k-tod/view) · [Competition](https://www.kaggle.com/competitions/gemma-4-developer-agent)

### 🌿 [PlantCLEF 2026](https://github.com/anilhimam17/PlantCLEF-2026) — LifeCLEF / CVPR-FGVC, May 2026

Multi-species plant identification from high-resolution vegetation quadrats. Placed **35th of 121 on the private leaderboard** (32nd public).

- Developed a multiclass classification system using **tiling inference**.
- Built an end-to-end vision pipeline using **local/global crop pooling, CLS-token attention priors, multicrop inference, test-time augmentation and LogSumExp pooling**.

[Code](https://github.com/anilhimam17/PlantCLEF-2026) · [Competition](https://www.kaggle.com/competitions/plantclef-2026)

### 🔍 [AI Photo Search Engine](https://huggingface.co/spaces/LaraYouThere17/Project-Lighthouse) — Oct 2025

Natural-language image search supporting conceptual, compositional and fine-grained queries.

- Implemented **CLIP (ViT + GPT)** from scratch in PyTorch and loaded pre-trained weights into the custom modules.
- Fine-tuned with **LoRA** on Flickr30K.
- Deployed as a **Gradio** application on Hugging Face Spaces.

[App](https://huggingface.co/spaces/LaraYouThere17/Project-Lighthouse) · [Demo post](https://www.linkedin.com/posts/godugu-anil-himam-040158170_ai-deeplearning-pytorch-ugcPost-7387555041005584384-YjWS/)

### 🖐️ [Gesture Recognition for Human-Robot Interaction](https://github.com/anilhimam17/Vision-Library) — Dissertation, 2025

A real-time gesture recognition system built for the Pepper humanoid robot.

- Achieved **99.8% F1** with up to 10 novel gestures.
- Used ensemble voting to combine pre-trained gestures with user-specific gestures learned online through **few-shot training**.
- Evaluated with **12 participants** using established HRI methods (NARS, GQS).

[Code](https://github.com/anilhimam17/Vision-Library) · [Demo post](https://www.linkedin.com/posts/godugu-anil-himam-040158170_ai-robotics-computervision-ugcPost-7326286370467975168-V-dA/) · [Dissertation](https://drive.google.com/file/d/1QdT9XZFPpBnfPUjKUaokwlsXQ75-Dt8R/view)

### 🏎️ [Parc Fermé](https://github.com/anilhimam17/Mark-1) — F1 Race Debrief Platform, Sept 2026

A web application for analysing car setup and performance across a race weekend.

- Built the web app in **Reflex**, with debriefs of the 2026 British and Barcelona Grands Prix.
- Built **Mark-1**, the Python data engine underneath it, which turns raw FastF1 data into features covering pace, tyres, fuel, aerodynamics and energy.
- Precomputed each session and served it from **Cloudflare R2**, so users never wait on live data calls.

[Data engine code](https://github.com/anilhimam17/Mark-1)

### Earlier Work

- 📚 **[Research Companion](https://github.com/anilhimam17/Gemma3n-Impact-Hackathon)** (Aug 2025): an offline research assistant for questioning technical papers, built on Gemma 3n with LlamaIndex RAG and agentic query routing. [Demo](https://youtu.be/atAlguWR27c)
- 🤖 **[MineBot](https://github.com/anilhimam17/MineBot)** (Apr 2025): a conversational Minecraft assistant grounded in live game state. Led a team of 11 and designed the RAG architecture.

## Tech Stack

| Area | Tools |
|---|---|
| **Languages** | Python · C/C++ · Java · SQL |
| **ML & AI** | PyTorch · Transformers · LlamaIndex · Scikit-Learn · OpenCV · PEFT · PydanticAI · Google ADK |
| **Data & Analytics** | NumPy · Pandas · Polars · Matplotlib · Plotly · Seaborn · ChromaDB · Pydantic |
| **Engineering & DevOps** | Git · Linux · HuggingFace · Cloudflare R2 · boto3 · UV · Logfire · Reflex · Gemini-CLI |

## Experience

**Software Engineering Intern** @ IntelliDigest, Edinburgh · *Aug–Nov 2024*

- Built an ETL pipeline for **10GB+** healthcare and food-production datasets, replacing ad-hoc downstream analysis.
- Developed an automated Plotly visualisation workflow generating **10+ geography-aware statistical plots** for stakeholder decision-making.

## Education

**BSc Computer Science with Honours in Artificial Intelligence** @ Heriot-Watt University · *2023–2025*  
`Achieved:` Upper Second Class Honours (2:1) · Dissertation: First Class

**BTech Computer Science & Engineering** @ Lovely Professional University · *2021–2023*  
`Achieved:` Credit Transfer to Heriot-Watt University, Edinburgh

## What I'm Looking For

I'm interested in roles and research opportunities across **software engineering, AI/ML and data**, particularly work on LLM agents and models that run on local hardware.

If you're working in that space, I'd be glad to connect.

## Get In Touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/godugu-anil-himam-040158170/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)](https://huggingface.co/LaraYouThere17)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://www.kaggle.com/goduguanilhimam)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:anilhimamg@gmail.com)