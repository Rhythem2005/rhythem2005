<div align="center">
  <h1>
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile-banner.svg#static">
      <img src="./assets/profile-banner.svg" width="960" alt="Rhythem Sabharwal, independent AI researcher and full-stack developer">
    </picture>
  </h1>
  <p>
    <a href="https://rhythem-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-202639?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" alt="Portfolio"></a>
    <a href="https://trinetra-research.vercel.app/"><img src="https://img.shields.io/badge/Trinetra_Research-52398B?style=for-the-badge" alt="Trinetra Research"></a>
    <a href="https://www.linkedin.com/in/rhythem-sabharwal-a9027529b/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
    <a href="mailto:rhythemsabharwal@gmail.com"><img src="https://img.shields.io/badge/Email-1D5558?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email"></a>
  </p>
</div>

**I build AI systems and the interfaces that let people see how they work.** I’m a computer science student in New Delhi and the founder of Trinetra Research. My work ranges from training small language models and inspecting their behavior to building live 3D simulations, document Q&A systems, and full-stack products.

[**Trinetra Research**](#trinetra-research) · [**Vision & simulation**](#vision-and-neural-simulation) · [**Projects & demos**](#projects-and-live-demos) · [**Stack & education**](#stack-and-education) · [**GitHub activity**](#github-activity)

## Trinetra Research

I founded Trinetra as an independent, student-led AI research lab in India. We build language models from scratch to study how they learn, then document the architecture, training, evaluation, and inference code so others can follow the work.

<a href="https://trinetra-research.vercel.app/#read/model-reference">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/trinetra-pipeline.svg#static">
    <img src="./assets/trinetra-pipeline.svg" width="960" alt="Trinetra’s model workflow, from tokenization and pretraining to evaluation and local inference">
  </picture>
</a>

### Model roadmap

| Model | Parameters | Public status |
| --- | ---: | --- |
| [**Shunya**](https://trinetra-research.vercel.app/#read/model-shunya) | 30M | Recorded TinyStories evaluation |
| [**KAAL-304M**](https://trinetra-research.vercel.app/#read/model-kaal) | 304M | Released with a local inference engine |
| [**Rudra**](https://trinetra-research.vercel.app/#read/rudra) | 500M | Custom architecture in pretraining |
| [**Bhairava**](https://trinetra-research.vercel.app/#read/bhairava) | 740M target | Planned reasoning study |

<details>
<summary><b>Open the Shunya training notes</b></summary>

Shunya is a 29,995,392-parameter decoder-only transformer with six layers, six attention heads per layer, 384-dimensional embeddings, and a 128-token context. Its saved TinyStories evaluation recorded **2.43 validation loss** and **≈11.38 perplexity**. The model was built to study the full path from weight initialization through next-token prediction and evaluation.

[Shunya evaluation and architecture](https://trinetra-research.vercel.app/#read/model-shunya)

</details>

<details>
<summary><b>Open the KAAL-304M training and release notes</b></summary>

KAAL is a 304,355,328-parameter dense decoder-only transformer with 20 layers, 16 attention heads per layer, and a 2,048-token context window. The research record documents base and continued pretraining with FineWeb as the primary corpus. The release includes a local PyTorch inference engine, HTTP API, and browser chat for macOS and Windows.

[KAAL training and evaluation records](https://trinetra-research.vercel.app/#read/model-kaal) · [Run KAAL locally](https://github.com/Rhythem2005/Inference-Engine-By-Trinetra-Research#quick-start)

</details>

### Research code and experiments

- **Kaal 2 tokenizer** · A custom byte-level BPE tokenizer with 32,768 entries, chat tokens, and digit splitting for arithmetic inputs. [Code and training notebook](https://github.com/Rhythem2005/Tokeniser-30K)
- **Weight-space programming** · We tested whether direct edits to KAAL’s parameters could reduce repetition. The selected edit reduced short exact loops on the held-out prompts and increased WikiText-2 perplexity. The original checkpoint was retained. [Research note](https://trinetra-research.vercel.app/#read/weight-space-programming) · [Experiments and results](https://github.com/Rhythem2005/Weight-Space-By-Trinetra-Research)

**Try it yourself** · Choose the next word in Trinetra’s bilingual prediction playground and adjust the temperature to see how the example probabilities change. [Open the playground](https://trinetra-research.vercel.app/#playground)

## Vision and neural simulation

### Adaptive YOLO · Real-time video object detection

I studied the trade-offs between detection quality, compute, and output freshness in driving videos. The research compares YOLOv8n-based approaches that use selective detection, optical flow, and latest-frame buffering. I also built a public annotation tool for preparing and verifying driving-video frames.

[Research overview](https://trinetra-research.vercel.app/#read/adaptive-yolo) · [BDD100K annotation tool](https://github.com/Rhythem2005/BDD100K-Annotation-Verification-Tool)

### FLY · Connectome-based flight simulation

I built a simulation to study visually triggered escape behavior in fruit flies. It compares algorithmic obstacle avoidance with neural control derived from the MaleCNS v1.0 connectome, linking visual inputs, circuit activity, and movement in a closed loop. The research is ongoing.

[FLY research overview](https://trinetra-research.vercel.app/#read/fly)

## Projects and live demos

<a href="https://circuit-room.vercel.app/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/circuit-room.svg#static">
    <img src="./assets/circuit-room.svg" width="960" alt="Open the live Circuit Room simulator. Signals travel from the input layer through hidden layers to the output layer.">
  </picture>
</a>

**Circuit Room** runs neural network computation in the browser and renders it in 3D. Design a network, watch forward passes and gradient descent, or draw a digit and inspect how a CNN processes it layer by layer. [Launch simulator](https://circuit-room.vercel.app/) · [Source code](https://github.com/Rhythem2005/CIRCUIT-ROOM)

| Project | What I built |
| --- | --- |
| [**RAG Architecture**](https://github.com/Rhythem2005/Rag-Architecture) | Document ingestion, embedding, vector retrieval, and grounded Q&A with LangChain, FAISS, and Chroma. |
| [**FlavourFind**](https://github.com/Rhythem2005/FlavourFind) | A food discovery and comparison app that turns natural-language queries into searchable options using React, FastAPI, Gemini, and Playwright. |
| [**FarmWise / AgroAI**](https://github.com/Rhythem2005/SIH-CROP-YIELD-) | Smart India Hackathon project for crop disease detection and yield prediction using OpenCV and XGBoost. [Live demo](https://sih-crop-yield.vercel.app/) |
| [**Fonebooth**](https://github.com/Rhythem2005/fonebooth) | A storefront prototype with a filterable catalog and scroll-driven canvas sequences built with React, GSAP, and Framer Motion. |

<details>
<summary><b>Explore more projects</b></summary>

- **College AI** · Compare colleges by fees, cutoffs, and placements and ask a Gemini-powered campus advisor questions. [Repository](https://github.com/Rhythem2005/College-AI)
- **NeuralLens** · Compare predictions from a custom CNN and a fine-tuned ResNet50 on CIFAR-10. [Repository](https://github.com/Rhythem2005/NEURAL-LENS)
- **Document Forgery Detector** · A work-in-progress prototype combining compression artifacts, metadata, and a PyTorch CNN to flag possible edits in financial documents. [Repository](https://github.com/Rhythem2005/Fraud-Doc-Detector)
- **ArtBot** · A full-stack art assistant for generating and customizing artwork. [Repository](https://github.com/Rhythem2005/ARTBOT)
- **LeetNotes** · A tool for generating structured DSA notes from LeetCode problems and tailoring résumés to job descriptions. [Repository](https://github.com/Rhythem2005/leetcode-notes)

</details>

## Stack and education

<p>
  <img src="https://img.shields.io/badge/Python-25345A?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-593446?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/OpenCV-393465?style=flat-square&amp;logo=opencv&amp;logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/React-25345A?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/Three.js-303453?style=flat-square&amp;logo=threedotjs&amp;logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/FastAPI-1D5558?style=flat-square&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Node.js-24533C?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js">
</p>

- **ML and data** · Transformers, LangChain, retrieval-augmented generation, YOLOv8, scikit-learn, TensorFlow, NumPy, pandas
- **Web and deployment** · JavaScript, Tailwind CSS, Flask, Express, REST APIs, MongoDB, SQL, Supabase, Git, Vercel, Render
- **Education** · B.Tech in Computer Science and Engineering, Bhagwan Parshuram Institute of Technology (2023–2027, CGPA 7.6) · Major in Artificial Intelligence, IIT Ropar (2024–2026) · Data Structures & Algorithms in C++, Coding Blocks (2025)

## GitHub activity

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Rhythem2005/rhythem2005/profile-3d-contrib/profile-season.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rhythem2005/rhythem2005/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Rhythem2005/rhythem2005/output/github-snake.svg" width="960" alt="Animated snake tracing the GitHub contribution calendar">
</picture>

<details>
<summary><b>Open the 3D contribution calendar</b></summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rhythem2005/rhythem2005/profile-3d-contrib/profile-night-rainbow.svg">
  <img src="https://raw.githubusercontent.com/Rhythem2005/rhythem2005/profile-3d-contrib/profile-season.svg" width="960" alt="3D calendar of GitHub contributions by day">
</picture>
</details>

---

<div align="center">
  <p><strong>Open to AI engineering internships, research collaborations, and startup opportunities.</strong></p>
  <p>
    <a href="mailto:rhythemsabharwal@gmail.com">Email</a> ·
    <a href="https://x.com/jaiiissssss">X</a> ·
    <a href="https://leetcode.com/u/rhythemsabahrwal/">LeetCode</a> ·
    <a href="https://github.com/Rhythem2005?tab=repositories">All repositories</a>
  </p>
</div>
