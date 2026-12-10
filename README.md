<div align="center">

# ![Hemanth Kumar K](assets/profile-banner.svg)

**Python backends, offline computer vision, and local document search.**

[![Portfolio](https://img.shields.io/badge/Portfolio-A23F2E?style=for-the-badge&logo=cloudflarepages&logoColor=FFF4E2)](https://the-portfolio-of-hemanth-kumar-k.pages.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-536133?style=for-the-badge)](https://www.linkedin.com/in/profile-of-hemanth-kumar/)
[![Public GitHub repositories](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fhemanth-kumar28&query=%24.public_repos&label=Public%20repos&style=for-the-badge&logo=github&logoColor=FFF4E2&color=88581E)](https://github.com/hemanth-kumar28?tab=repositories)

[ReturnBench](#returnbench) &nbsp;·&nbsp; [Selected projects](#selected-projects) &nbsp;·&nbsp; [Languages and tools](#languages-and-tools)

</div>

## [ReturnBench](https://the-portfolio-of-hemanth-kumar-k.pages.dev/returnbench)

An offline kit-return station that checks the item class, printed asset ID, and mapped bay before committing an inspection receipt to SQLite.

![OpenCV](https://img.shields.io/badge/OpenCV-773E4B?style=flat-square&logo=opencv&logoColor=FFF4E2)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-A23F2E?style=flat-square&logo=onnx&logoColor=FFF4E2)
![Tesseract OCR](https://img.shields.io/badge/Tesseract%20OCR-88581E?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-536133?style=flat-square&logo=sqlite&logoColor=FFF4E2)

A single asset ID changes the verdict in these two generated replays.

![ReturnBench replay verdicts. Clean return completes with both bays verified. A wrong label goes to review because the mouse ID is unlisted.](assets/returnbench-replay-verdicts.svg)

<details>
<summary>Follow a frame through the inspection</summary>

~~~mermaid
flowchart LR
    frame["Camera frame"] --> evidence["Item class, printed ID, and bay"]
    evidence --> visit["Check two observations in one visit"]
    visit --> receipt["SQLite audit receipt"]
~~~

Each OCR result carries its source frame and visit. The inspection checks both before accepting evidence, so a result arriving after a bay switch or sign-off cannot change the receipt.

</details>

## Selected projects

### [AuthService](https://the-portfolio-of-hemanth-kumar-k.pages.dev/authservice)

A notes and tags API with rotating refresh tokens and queries scoped to the resource owner. The PostgreSQL integration suite covers authentication, validation, and isolation between users. [Source code](https://github.com/hemanth-kumar28/AuthService)

![FastAPI](https://img.shields.io/badge/FastAPI-3E5840?style=flat-square&logo=fastapi&logoColor=FFF4E2)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-6D4936?style=flat-square&logo=postgresql&logoColor=FFF4E2)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-A23F2E?style=flat-square&logo=sqlalchemy&logoColor=FFF4E2)
[![42 recorded PostgreSQL integration tests passed](https://img.shields.io/badge/PostgreSQL%20tests-42%20passed-536133?style=flat-square&logo=pytest&logoColor=FFF4E2)](https://the-portfolio-of-hemanth-kumar-k.pages.dev/authservice)

### [Credit Risk Inference API](https://the-portfolio-of-hemanth-kumar-k.pages.dev/credit-risk-api)

A FastAPI service that serves a versioned credit-default model trained on generated labels. It caches repeat predictions by model version and input hash and traces requests through PostgreSQL records and Prometheus metrics. [Source code](https://github.com/hemanth-kumar28/credit-fraud-prediction-using-ml-and-api-avail)

![scikit-learn](https://img.shields.io/badge/scikit--learn-88581E?style=flat-square&logo=scikitlearn&logoColor=FFF4E2)
![Redis](https://img.shields.io/badge/Redis-A23F2E?style=flat-square&logo=redis&logoColor=FFF4E2)
![Prometheus](https://img.shields.io/badge/Prometheus-8F412B?style=flat-square&logo=prometheus&logoColor=FFF4E2)
![Grafana](https://img.shields.io/badge/Grafana-685232?style=flat-square&logo=grafana&logoColor=FFF4E2)

### [Local Semantic PDF Search](https://the-portfolio-of-hemanth-kumar-k.pages.dev/local-pdf-search)

Searches PDF passages by meaning using local MiniLM embeddings and cosine ranking in ChromaDB. The embedding code supports AMD ROCm and a CPU fallback. [Source code](https://github.com/hemanth-kumar28/Local-RAG-PDF-Search-on-AMD-iGPU-ROCm-)

![PyMuPDF](https://img.shields.io/badge/PyMuPDF-753A36?style=flat-square)
![Sentence Transformers](https://img.shields.io/badge/Sentence%20Transformers-6D4936?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-536133?style=flat-square)
![AMD ROCm](https://img.shields.io/badge/AMD%20ROCm-8F412B?style=flat-square&logo=amd&logoColor=FFF4E2)

### CursorMove

A Windows utility that lets you move and click the pointer from the keyboard, with adjustable acceleration, configurable hotkeys, and system tray controls. [Source code](https://github.com/hemanth-kumar28/cursormove)

![C++14](https://img.shields.io/badge/C%2B%2B14-536133?style=flat-square&logo=cplusplus&logoColor=FFF4E2)
![Win32 API](https://img.shields.io/badge/Win32%20API-6D4936?style=flat-square)

## Languages and tools

![Python](https://img.shields.io/badge/Python-6D4936?style=flat-square&logo=python&logoColor=FFF4E2)
![SQL](https://img.shields.io/badge/SQL-536133?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-88581E?style=flat-square&logo=javascript&logoColor=FFF4E2)
![PyTorch](https://img.shields.io/badge/PyTorch-A23F2E?style=flat-square&logo=pytorch&logoColor=FFF4E2)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-4D4239?style=flat-square&logo=docker&logoColor=FFF4E2)
![pytest](https://img.shields.io/badge/pytest-685232?style=flat-square&logo=pytest&logoColor=FFF4E2)
![Git](https://img.shields.io/badge/Git-8F412B?style=flat-square&logo=git&logoColor=FFF4E2)
