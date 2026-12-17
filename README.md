<div align="center">

<img src="assets/banner.svg" alt="Neural network, swipe cards and a hexagonal grid" width="100%" />

# Grigorii Lukianov

**Computer Science & AI @ University of Bath · Full-stack engineer · RL & LLM researcher**

I build AI products end-to-end — from PyTorch training loops to Postgres schemas to dashboards people use every day.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Grigorii%20Lukianov-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/grigorii-lukianov/)
[![GitHub](https://img.shields.io/badge/GitHub-%40baher228-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/baher228)
[![University of Bath](https://img.shields.io/badge/University%20of%20Bath-BSc%20CS%20%26%20AI-002664?style=flat-square)](https://www.bath.ac.uk/)
[![Location](https://img.shields.io/badge/Bath%20%C2%B7%20London-United%20Kingdom-38BDF8?style=flat-square)](https://www.google.com/maps/place/Bath)

</div>

<br>

## About me

I'm a Computer Science & AI undergraduate at the **University of Bath** (predicted First) who likes building things that actually run: a production platform used by **26 shops**, an AI fashion app with a **1,190-test CI baseline**, and reinforcement-learning agents that learn to play Catan. I learn by rebuilding from first principles — word2vec, attention and a GPT in raw NumPy — and then by shipping the result to real users.

**Right now:** follow-up experiments after placing **3rd in CXR-LT 2026** (chest X-ray classification) · a dissertation fine-tuning **Llama 3.1 70B** on Psych-201 · an always-on radar that hunts for under-priced tech across five second-hand marketplaces.

## 🔭 What I'm building

| Project | What it does | Stack |
|---|---|---|
| **[Quenya](https://github.com/baher228/quenya)** · [live](https://app.quenya.co.uk) | AI fashion discovery: describe a look, swipe matches pulled from Vinted and UK retail, and let the model assemble outfits. Hand-written dual-dialect SQL layer (SQLite ↔ Postgres), CLIP-powered tagging, a leased job queue and a 1,190-test CI baseline across 372 commits. | FastAPI · Vite PWA · PostgreSQL · Supabase · CLIP · Docker · GitHub Actions |
| **[catanRL](https://github.com/baher228/catanRL)** | A multi-agent Settlers of Catan environment with PPO agents — action masking, GAE-λ, separate actor/critic, training and visualisation notebooks. | Python · PyTorch · NetworkX · Jupyter |
| **[Analitika](https://github.com/baher228/kostroma_shop)** | Retail-operations platform in production for 26 shops: inventory, orders, QR check-ins, tasks and access control over 20k+ records. Two Android apps, a web dashboard, split Node.js backends and CI/CD that ships APKs. | TypeScript · Node.js · Android · PostgreSQL · Docker Compose |
| **[Synaptech](https://github.com/baher228/synaptech)** | A *C. elegans* connectome simulator on the OpenWorm neural graph — swap neurons and watch the network's behaviour change. Built at, and winner of, the SoTA Hackathon. | Python · FastAPI · Brian2 · Vite · TypeScript |
| **[neetcode-gpt](https://github.com/baher228/neetcode-gpt)** & **[word2vec](https://github.com/baher228/word2vec)** | A GPT and a skip-gram word2vec written from scratch in NumPy: gradient descent → attention → transformer, nothing hidden behind a library. | Python · NumPy |
| **[Demeo](https://github.com/baher228/ZBS)** & **[SecretaryAI](https://github.com/baher228/SecretaryAI)** | Gemini Live agents: an AI demo-room guide that walks B2B founders through a product, and an AI phone secretary that takes Telegram voice calls, chats and books calendar slots in English and Russian. | Python · Gemini Live · Telegram · Google Calendar |

**Also in the workshop (private):** an around-the-clock second-hand arbitrage radar (Vinted · Facebook Marketplace · Gumtree · Whatnot · eBay → live CeX valuations → Telegram alerts, 501 tests), a CS2 skin arbitrage bot with paper trading and a kill-switch dashboard, and my own LLM-router and observability plugins for an agent harness.

## 💼 Experience

| When | Role | What I did |
|---|---|---|
| Jun – Aug 2026 | **Software Engineering Intern** · NatWest, London | Built an RTM/PMO AI agent that orchestrates project reporting, risk signals, meeting organisation and follow-ups across teams; shipped inside an 8-person Scrum team. Return offer — declined to pursue an MSc in AI & ML. |
| Oct 2025 – Jun 2026 | **Software Engineer** · ABP Technologies, Dubai | Owned the Analitika platform end-to-end for 26 shops and 20k+ records: two Android apps, web dashboard, CI/CD, APK releases and live monitoring. |
| Apr – Oct 2025 | **Fullstack Developer Intern** · Ardivia, London | Next.js + NestJS + PostgreSQL + Stripe e-commerce. A product ingestor cut catalogue onboarding time by ~90% across 500+ SKUs; moving media to S3 with signed URLs cut app-server load by 52% and media TTFB by 180 ms. |
| 2025 | **Co-founder & Fullstack Developer** · Qarabura | Fintech accounting platform (NestJS, FastAPI, Next.js). Fine-tuned Llama 3.1 8B for multiclass transaction classification, built PDF bank-statement ingestion, JWT auth with RBAC and refresh tokens. |

## 🧠 Research & awards

- 🥉 **3rd place, CXR-LT 2026 — Task 1.** Chest X-ray classification across 30 findings (test mAP 0.4599); now running triplet-learning follow-up experiments on rare findings.
- 🎓 **Dissertation.** Fine-tuning Llama 3.1 70B on Psych-201: does a wider range of training tasks improve prediction of human responses to unseen tasks under a fixed training budget?
- 🏆 **6× hackathon winner.** Bittensor track at the UK AI Agent Hack (an energy-arbitrage agent that beat the previous best submission by 2.25%) · SoTA Hackathon (Synaptech) · Cognition Hackathon (GEPA prompt optimisation for an MLE-Dojo agent across 200+ Kaggle competitions).
- 📚 **Coursework I'm proud of.** Sudoku as constraint satisfaction with backtracking (every tested puzzle under 0.6 s) · zero-sum games via linear programming and best-response dynamics · a dual-Arduino timed phone-locking drawer · convolution and image filters from scratch in NumPy.

## 🛠 Tech stack

**Languages**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)

**AI / ML**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Hugging Face](https://img.shields.io/badge/LLM%20fine--tuning-Llama%203.1-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

**Web & backend**
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Data & cloud**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazonwebservices&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

## 🏔 Beyond the keyboard

When I'm not coding I'm behind a pair of CDJs, on a ski lift or planning the next alpine route. Academically I'm drawn to neuroscience, behavioural science and architectures beyond LLMs — especially world models in the spirit of LeCun's JEPA. I speak English and Russian natively and am learning Italian.

## 📊 GitHub stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=baher228&show_icons=true&theme=tokyonight&hide_border=true&hide=issues" alt="Grigorii's GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=baher228&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Grigorii's top languages" />

</div>

## 📫 Get in touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Let's%20connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/grigorii-lukianov/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow%20%40baher228-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/baher228)
[![Email](https://img.shields.io/badge/Email-grigorii.n.lukianov%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:grigorii.n.lukianov@gmail.com)

<div align="center">
<sub><i>"I am not a fatalist; I believe I can shape my future."</i></sub>
</div>
