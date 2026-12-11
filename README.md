# Akif Jawad

**AI/ML engineer · computer vision · LLMs and agents · GPU performance**

Final-year Computer Science student at **FAST-NUCES Islamabad** (graduating May 2027), based in Rawalpindi. I take models from experiment to something runnable and measured: held-out test sets, baselines, latency targets, and honest negative results.

**Open to internships and entry-level roles** in AI engineering, computer vision and ML systems. On-site in Islamabad/Rawalpindi or remote.

[![Email](https://img.shields.io/badge/-Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:akifJawad@proton.me)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akif-jawad-6ba39a288/)
[![Hugging Face](https://img.shields.io/badge/-Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/AkifJK)
[![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/AKIF-jk)

## Selected work

| Project | What it is | Headline result |
|---|---|---|
| **[TrialMatch](https://github.com/AKIF-jk/trialmatch)** · [video](https://youtu.be/ii5_kt-9xic) · [adapters](https://huggingface.co/AkifJK/trialmatch-qwen2.5-1.5b-lora) | LoRA-tuned Qwen2.5-1.5B that screens patients against clinical-trial criteria and cites the supporting sentences. KV-cache, tiled-attention and speculative decoders written from scratch. | Macro-F1 **0.431** vs 0.226 baseline on held-out patients; KV cache **15.7x** faster; 487 tests; test set opened once |
| **[LoreWeaver](https://github.com/MIsmail2524/LoreWeaver)** · [live demo](https://loreweaver.up.railway.app/) (team of 3, project lead) | LLM game characters that stay consistent and keep secrets. A deterministic validator checks every LLM proposal against a world graph before the engine commits it. I proposed the idea, led design and planning, and built the web UI, Railway deployment, evaluation runs and paper (AI tool use is declared in the repo). | Secret leaks **31% to 6%** and illegal actions **9% to 0%** vs a prompt-only baseline (405 scripted turns, one seed); live demo |
| **[Explainable Defect Inspector](https://github.com/AKIF-jk/xAI_Defects)** · [live demo](https://huggingface.co/spaces/AkifJK/xAI_Defect) | Zero-shot industrial anomaly detection on a frozen OpenCLIP ViT-L/14 with AdaptCLIP adapters, Grad-CAM, SHAP and a one-sentence explanation for non-ML inspectors. | **84.3%** image AUROC, 0-shot on MVTec AD; runs as a free CPU Space |
| **[Image Restoration and Face-to-Sketch GAN](https://github.com/AKIF-jk/image-restoration-face2sketch)** | Restores noisy, blurred and occluded photos; routes by corruption type; generates sketches from faces. Optuna, ONNX, FastAPI, Docker, React. | SSIM **0.897** over 36,690 restorations; corruption classifier **99.2%**; routed specialists scored lower (0.763), reported as is |
| **[GPU-Accelerated KLT Tracker](https://github.com/AKIF-jk/cuda-klt-tracker)** (team of 3) | Sequential C++ feature tracker taken to CUDA after profiling with gprof; OpenACC rewrite for comparison. | **10.85x** faster on 4K video (81.3 s to 7.5 s); OpenACC reached 1.32x |
| **[Vision-Based Tetris Advisor](https://github.com/AKIF-jk/vision-Tetris)** | Classical OpenCV pipeline (Otsu, perspective warp, HSV masking, Hu moments) reads a screenshot and recommends the best move. No deep learning, no GPU. | **107 / 107** pieces classified correctly at about 100-300 ms per frame |
| **SmartBid** (private repo, walkthrough on request) | Retrieval-augmented agent that matches freelance projects to an agency portfolio and drafts evidence-backed bid briefs for human review. I own the agents layer in a team of 3. | Skill-extraction F1 **0.990**; p50 retrieval **78.9 ms** vs 2,000 ms target; 196 tests |

## What I work with

- **Models and training:** PyTorch, Hugging Face Transformers / PEFT (LoRA), scikit-learn, Optuna, Weights & Biases
- **Vision:** OpenCV, OpenCLIP, GANs and autoencoders, Grad-CAM, SHAP
- **Retrieval and agents:** hybrid BM25 + dense retrieval (pgvector), reranking, human-in-the-loop decision layers
- **Serving:** FastAPI, Docker, ONNX Runtime, Gradio, Hugging Face Spaces, React
- **Performance:** CUDA, OpenACC, C/C++, gprof, NVIDIA Nsight Systems
- **Languages:** Python, C/C++, SQL, Java, JavaScript

## Interests

Video analytics, industrial vision, explainable models, and fast ML inference.

<details>
  <summary>Other software engineering projects</summary>

- **[LifeLine](https://github.com/AKIF-jk/LifeLine)**: blood bank management system in Java 17, JavaFX and SQLite with layered architecture, role-based access control and JUnit tests.
- [Plagiarism Detector](https://github.com/AKIF-jk/Plagiarism-Detector), [Temporal Graph Analytics for Football](https://github.com/AKIF-jk/Temporal-Graph-Analytics-for-Football), [GitLite](https://github.com/AKIF-jk/GitLite---Simplified-Version-Control-System-)

</details>
