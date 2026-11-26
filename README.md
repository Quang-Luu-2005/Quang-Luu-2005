<div align="center">

# Hi 👋, I'm Lưu Huy Minh Quang

### Computer Science Student @ HCMUS
### AI Engineering • Computer Vision • LLM / RAG

<p>
  <a href="mailto:lhmquang232@clc.fitus.edu.vn">
    <img src="https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=flat-square&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/Quang-Luu-2005">
    <img src="https://img.shields.io/badge/GitHub-Quang--Luu--2005-181717?style=flat-square&logo=github&logoColor=white" />
  </a>
</p>

📍 Ho Chi Minh City, Vietnam

</div>

---

## 👨‍💻 About Me

I'm a third-year **Computer Science student at HCMUS (VNU-HCM)** focused on **AI engineering**: computer vision models, LLM/RAG systems, and the evaluation that shows whether they actually work.

- 🧠 **Computer vision:** text-guided medical segmentation (QaTaLViT), CLIPSeg with LoRA and SAM, image classification apps
- 💬 **LLM / RAG:** retrieval pipelines, OCR for scientific PDFs, self-hosted LLMs on vLLM
- 📏 **Evaluation first:** fixed protocols, ablations, paired confidence intervals, reproducible Kaggle GPU runs
- ⚙️ **Shipping:** FastAPI services and small web demos around the models

---

## 🛠️ Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,ts,pytorch,opencv,fastapi,postgres,mongodb,git,docker,linux" />
</p>

- **AI / ML:** PyTorch · Hugging Face · OpenCV · LoRA · RAG (LlamaIndex, embeddings, vector search) · vLLM · RAGAS · OCR
- **Backend / data:** FastAPI · Node.js · PostgreSQL · MongoDB · NumPy · pandas
- **Tools:** Git · Docker · Linux · pytest · Kaggle / Colab GPUs

---

## 🚀 Featured Projects

### 🫁 QaTaLViT: Text-Guided Medical Image Segmentation with Few Labels

**Python • PyTorch • Vision-Language • Semi-supervised Learning**

Extended LViT for lung-infection segmentation: clinical text prompts, BiomedBERT embeddings, image–text cross-attention and pseudo-label control. Every change was checked with ablations on **QaTa-COV19** (X-ray) and **MosMedData+** (CT).

- **85.28% Dice / 77.25% IoU** on QaTa-COV19 with full labels (LViT paper: 83.66 / 75.11)
- **+3.80 Dice** over the re-run LViT baseline with only **25%** of the masks
- Fewer parameters than LViT (25.9M vs 29.7M)

🔗 [View Repository](https://github.com/Quang-Luu-2005/ADIVP)

---

### 💬 Vietnamese Traditional-Medicine RAG Chatbot + Scientific PDF OCR

**Python • LlamaIndex • bge-m3 • vLLM • FastAPI • RAGAS** · *team project (4 members)*

A RAG assistant over Vietnamese medical books. LLM schema extraction feeds a bge-m3 vector store, an embedding router picks the right knowledge bucket, and a FastAPI web app serves the answers.

- **My part:** the OCR tool (scan/digital PDF detection, table and equation handling, EN→VI scientific translation, Word export with native equations)
- **My part:** a controlled re-evaluation on Kaggle: one self-hosted vLLM judge for both systems, pinned and hash-checked inputs, sharded jobs, paired bootstrap confidence intervals

🔗 [View Repository](https://github.com/Quang-Luu-2005/OCR_PDF)

---

### ✂️ CLIPSeg on PhraseCut: LoRA on the CLIP Encoder + SAM Refinement

**Python • PyTorch • Hugging Face • LoRA • Segment Anything**

Reproduced CLIPSeg's text-prompted segmentation, then looked for where accuracy was limited. Decoder changes stopped helping, so the frozen CLIP encoder was adapted with LoRA.

- **47.71% mIoU** on the full PhraseCut test split, 14,354 queries (paper PC+: 43.4)
- LoRA: **+0.50 mIoU** over the same-budget baseline, 95% CI [+0.41, +0.59]. The LoRA adapters add only 246K parameters
- SAM refinement from CLIPSeg prompts: about **+3 mIoU**

🔗 [View Repository](https://github.com/Quang-Luu-2005/XLAV)

---

### ♻️ WasteLens: Waste Classification App

**Python • PyTorch • OpenCV • Streamlit**

Six-class waste classification on TrashNet. A from-scratch MLP baseline is compared with an MLP ensemble on image descriptors and a fine-tuned MobileNetV3, all served in one web app with webcam and video modes.

- Test accuracy on 377 images: MLP baseline **58.62%** → descriptor ensemble **85.68%** → MobileNetV3 **94.69%**

🔗 [View Repository](https://github.com/Quang-Luu-2005/wastelens) · 🌐 [Live Demo](https://wastelens-eight.vercel.app)

---

### 🌊 FloodRoute HCMC

**Python • FastAPI • AI Search Algorithms**

A flood-aware route-planning backend on directed road graphs. It implements Uniform Cost Search, Weighted A*, Held–Karp and Nearest Neighbor, behind a RESTful API with automated tests.

🔗 [View Repository](https://github.com/Quang-Luu-2005/AI_SearchAlgProject)

---

### 🛡️ Sentinel AIoT Access Monitoring

**PostgreSQL • TypeScript • ESP32 • AIoT**

ESP32/ESP32-CAM devices connected to a web monitoring platform, with access events, camera snapshots, security alerts, and PostgreSQL row-level security.

🔗 [View Repository](https://github.com/Quang-Luu-2005/DKHTM) · 🌐 [Live Demo](https://quang-luu-2005.github.io/DKHTM/)

---

### 📚 Online Learning Platform

**Node.js • Express • MongoDB • EJS**

A role-based learning platform for learners, lecturers, admins and guests, deployed on Railway and used by real users.

🔗 [View Repository](https://github.com/Quang-Luu-2005/Web_Edu_FCO)

---

## 🔥 Contribution Streak

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=Quang-Luu-2005&theme=github-dark-blue&hide_border=true)](https://streak-stats.demolab.com)

</div>

---

## 📫 Contact

<div align="center">

<a href="mailto:lhmquang232@clc.fitus.edu.vn">
  <img src="https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<a href="https://github.com/Quang-Luu-2005">
  <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br><br>

**Email:** [lhmquang232@clc.fitus.edu.vn](mailto:lhmquang232@clc.fitus.edu.vn)

<br>

⭐ **Code • Learn • Build**

</div>
