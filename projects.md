---
layout: default
title: Projects
---

[← Back to Home](index.html)

# Professional Experience

---

## AI Engineer | Liebherr Group

### Conversational AI Assistant for Enterprise Knowledge Management
Built a production-ready conversational AI assistant using Retrieval-Augmented Generation (RAG) to enable natural language access to enterprise documentation and knowledge bases.

**Technologies:** LangChain, LangGraph, Azure OpenAI, Vector Databases, FastAPI  
**Impact:** Enabled employees to query complex technical documentation through natural language, reducing information retrieval time and improving decision-making efficiency  
**Key Features:**
- Multi-turn conversational interface with context retention
- Agentic workflow for complex query decomposition and reasoning
- Integration with multiple enterprise data sources
- Production deployment with monitoring and evaluation pipelines

---

# Research Projects

---

## Research - Master Thesis

### Benchmarking Text-to-3D Generation
Master Thesis evaluating optimization-based text-to-3D models on attribute-specific prompts (shape, color, style) using semantic alignment, plausibility, and mesh quality metrics.

**Models Evaluated:** ProlificDreamer, LatentNeRF, GDream, MVDream, DreamFusion, Magic3D  
**Metrics:** TIFA3D, Caption3D, GPTEval3D, MeshEval  
**Key Findings:** ProlificDreamer ranked best overall; LatentNeRF led semantic alignment; GDream led mesh quality  
**Additional Study:** Cultural style preservation across T23D models  
**[View on GitHub](https://github.com/chandramitab/attribute-t23d-bench)**

---

## Agentic AI & LLM Systems

### Email-to-ERP Automation Workflow
Controlled agentic workflow that extracts order data from emails and attachments, validates against ERP rules, automates low-risk cases, and routes exceptions for human review.

**Technologies:** LangChain, Python, Pydantic, PyMuPDF, openpyxl  
**Key Features:** Prompt injection detection, structured extraction from PDF/Excel/PowerPoint, risk scoring, deterministic routing policy  
**[View on GitHub](https://github.com/chandramitab/erp-email-workflow-automation)**

---

## Computer Vision & Multimodal AI

### Human Perception of AI-Generated Portrait Artifacts
Research study analyzing how people identify and categorize artifacts in Stable Diffusion-generated portraits using a Gradio-based annotation interface.

**Technologies:** Gradio, Stable Diffusion, Python  
**Methods:** Human annotation study with 180 ratings across 47 images, artifact taxonomy development  
**Findings:** Strong inter-rater agreement in how users categorize visual flaws (unrealistic, alignment, proportions, number of features)  
**[View on GitHub](https://github.com/chandramitab/generative-portrait-artifact-study)**

---

### XAI Segmentation Benchmark for LIME
Evaluation of how image segmentation strategies (SAM, YOLO+SAM, SLIC, Felzenszwalb, Quickshift) affect LIME explanation quality and runtime for deep image classifiers.

**Technologies:** Segment Anything (SAM), YOLOv8, LIME, scikit-image, PyTorch  
**Results:** SLIC produced fastest LIME explanations (3.80s), YOLO+SAM best for object-aware explanations (4.29s)  
**[View on GitHub](https://github.com/chandramitab/xai-segmentation-benchmark)**

---

## Machine Learning & Forecasting

### Munich Subway Passenger Forecasting
Classical ML pipeline for forecasting hourly passenger demand across Munich subway stations 7 days ahead, comparing Ridge, Lasso, Random Forest, and LightGBM.

**Technologies:** scikit-learn, LightGBM, pandas, matplotlib  
**Results:** LightGBM with model-specific feature selection achieved best performance (255.77 RMSE)  
**Features:** Reproducible experiment pipeline, hyperparameter sweeps, feature ablation analysis, HTML presentation deck  
**[View on GitHub](https://github.com/chandramitab/munich-subway-passenger-forecasting)**

---

[← Back to Home](index.html)
