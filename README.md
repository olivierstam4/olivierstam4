# Hi, I'm Olivier!

I'm a Master's student in Artificial Intelligence at the University of Amsterdam. I want to use AI/ML to tackle real problems, specifically focussing on the research side.
### My background

I am currently persuing a **MSc Artificial Intelligence at the Unversity of Amsterdam**, averaging **8.3/10** building on my **BSc in Artificial Intelligence**. Along the way I've gone deep into computer vision, medical imaging, deep learning, information retrieval, NLP and interpretability.

My BSc thesis grew into my first publication. I'm the first author of [**PA OmniNet**](https://doi.org/10.1016/j.pacs.2025.100740), published in *Photoacoustics* (Elsevier), which is a network that reconstructs medical images from new scanner setups without needing to be retrained. More about it below.

### What I'm working on

For my **MSc thesis** I'll be working on **multi-rater medical image segmentation** for radiotherapy. Experts contouring the same structure on MRI often draw different boundaries, so a contour is one expert's opinion rather than ground truth. Instead of treating these differences as noise, I want to model them: I'll train one network per clinician and combine them into a "virtual panel", whose disagreement shows where a contour is uncertain and needs review.

### From research to production

I do not just build models, I can get them into the real world too. During my MSc I've worked on production-ready ML systems: data pipelines with **Airflow** and **PySpark**, experiment tracking with **MLflow**, serving models with **FastAPI** and **Flask**, packaging everything in **Docker** and **Kubernetes**, and keeping an eye on it with **Prometheus** and **Grafana**. All of that is backed by CI/CD in **GitHub Actions**. Check out the [**repo!**]([https://doi.org/10.1016/j.pacs.2025.100740](https://github.com/olivierstam4/metro_apu_failure))

**I'm graduating in summer 2027 and looking for a full-time ML/AI role.** If you're working on something interesting, I'd love to hear about it!

### Research

**[PA OmniNet: Retraining-Free Photoacoustic Image Reconstruction](https://doi.org/10.1016/j.pacs.2025.100740)** · *Photoacoustics*, 2025

Reconstruction networks usually break when the imaging setup changes, so each new setup means retraining. PA OmniNet is a context-conditioned U-Net that adapts to unseen configurations from just **4–32 example images**, with no retraining or fine-tuning.

- Compared with a conventional U-Net: **SSIM +8.3%**, **RMSE −11.6%**, **PSNR +1.55 dB**
- In **66%** of test cases it beat U-Nets trained specifically on the target dataset
- Tested on synthetic data and on in vivo mouse and human images

**Interests:** Computer Vision · Medical Imaging · Image Reconstruction · Model Generalization · Few-Shot Learning · Interpretability · MLOps · Time-Series · Fraud Detection · Information Retrieval

---

### Tools I use

**Language**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**ML & Deep Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Lightning](https://img.shields.io/badge/PyTorch_Lightning-792EE5?style=flat-square&logo=lightning&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)

**Data & MLOps**

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Dev Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=uv&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Weights & Biases](https://img.shields.io/badge/Weights_%26_Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)
![TensorBoard](https://img.shields.io/badge/TensorBoard-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

---

### How to reach me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Olivier_Stam-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/olivier-stam-1a045b293)
[![Email](https://img.shields.io/badge/Email-olivier.j.m.stam%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:olivier.j.m.stam@gmail.com)

Currently I live in Amsterdam, Netherlands · Dutch (native), English (fluent), Norwegian (B2)
