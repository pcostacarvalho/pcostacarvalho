# Hi, I'm Pamela 👋🏽

**Computational Physicist → ML/Data Science for Materials**  
Postdoctoral Researcher @ Uppsala University · PhD in Physics (USP) · MBA in Data Science (ESALQ/USP)

I build end-to-end pipelines that turn physics simulations into predictive ML models, from raw HPC outputs to published datasets and tools others can run.

Want to know me better? [See my site](https://pcostacarvalho.github.io/portfolio/).

---

## 🔬 What I do

- **ML for Materials Science** — Graph Neural Networks, Random Forest and Gradient Boosting to predict structural and electronic properties of materials
- **High-throughput workflows** — automated pipelines for large-scale first-principles simulations on HPC clusters (SLURM, Python, YAML-driven)
- **Scientific datasets** — from simulation output → structured dataset → publication. Co-created [TBHubbard](https://doi.org/10.7910/DVN/ZKLRLF), a 10,000+ MOF database published in *Nature Scientific Data*
- **Predictive modelling** — correcting systematic DFT errors in formation enthalpies using ML (active research, Uppsala University)
- **MLOps / production ML** — a portfolio demo that packages research models into APIs, dashboards, Docker, CI, and AWS-hosted demos

---

## 🚀 Featured Projects

### [EMTOFlow](https://github.com/pcostacarvalho/emtoflow)
> Python toolkit that automates high-throughput physics simulations with the EMTO code on HPC clusters

- Single YAML config drives input generation, parameter sweeps, SLURM scheduling and results extraction
- Designed for reproducibility and scalability across hundreds of concurrent jobs
- `Python` · `pandas` · `scipy` · `matplotlib` · `SLURM`

### Correcting band gaps with ML
> Making fast simulations as accurate as slow ones, by learning their systematic error

- Computer simulations show a systematic error in key properties such as the band gap, and better accuracy costs much more to compute.
- Built a model that learns that error by comparing calculated values with experimental ones, on 1500+ entries.
- After correction, the error falls by almost 40% overall, and a corrected cheap calculation has an error only about 1.5× that of a method 1000× more expensive.
- Full pipeline: merging experimental data with several public databases → cleaning → feature engineering and selection → model comparison (Random Forest, neural network, linear regression)
- Live app: [correctingaps.streamlit.app](https://correctingaps.streamlit.app/) · Preprint: [arXiv:2611.10889](https://arxiv.org/abs/2611.10889) · Code will be released upon publication
- `scikit-learn` · `PyTorch` · `matminer` · `pandas` · `Streamlit`

### [TBHubbard ML Analysis](https://github.com/pcostacarvalho/tbhubbard-ml-analysis)
> Predicting physics parameters (Hubbard U and V) for porous materials, using the TBHubbard dataset I co-created

- Benchmarked Linear Regression and Random Forest against simulation reference values on 400,000+ pair-level observations from 242 materials
- Found a non-linear relationship between the input variables and parameter V
- Best model for U: **Linear Regression** (R² = 0.970, MAE = 0.181 eV); best model for V: **Random Forest** (R² = 0.782, MAE = 0.026 eV)
- Full pipeline: EDA → preprocessing (IQR outlier filtering, VIF multicollinearity check, group-aware train/test split) → modelling → evaluation
- Based on the [TBHubbard dataset](https://doi.org/10.7910/DVN/ZKLRLF) — 1,000+ downloads since release
- `scikit-learn` · `statsmodels` · `pandas` · `matplotlib` · `seaborn`

### [TBHubbard Production](https://github.com/pcostacarvalho/tbhubbard-production)
> From thesis notebooks to a deployable ML system: train → register → serve → demo

- Serves U/V Hubbard predictions with **MLflow** model registry (`@champion`), **FastAPI**, and a **Streamlit** dashboard (Explore / Predict live / Prediction log)
- Containerized with **Docker Compose** and deployed on **AWS EC2**; GitHub Actions CI (train → pytest → image build)
- Live demo: [dashboard](http://98.92.201.17:8501) · [walkthrough video](https://youtu.be/954mYFDQLuc)
- Built on top of [TBHubbard ML Analysis](https://github.com/pcostacarvalho/tbhubbard-ml-analysis)
- `scikit-learn` · `MLflow` · `FastAPI` · `Streamlit` · `Docker` · `AWS EC2` · `pytest` · `GitHub Actions`

---

## 📄 Selected Publications

| Year | Work | Journal |
|------|------|---------|
| 2026 | [A data-driven approach for systematic correction of electronic bandgaps](https://arxiv.org/abs/2611.10889) | *arXiv preprint* |
| 2026 | [Computing band gaps of periodic materials via sample-based quantum diagonalization](https://doi.org/10.1038/s41524-026-02059-0) | *npj Computational Materials* |
| 2025 | [TBHubbard: tight-binding and Hubbard parameters for 10,000+ MOFs](https://www.nature.com/articles/s41597-025-06054-w) | *Nature Scientific Data* |
| 2025 | [Proximity-induced flipped spin state in Pt/Co/Gd heterolayers](https://doi.org/10.1038/s42005-025-01938-0) | *Communications Physics* |
| 2023 | [Interface interdiffusion and skyrmionic phases](https://pubs.acs.org/doi/10.1021/acs.nanolett.3c00428) | *Nano Letters* |

---

## 🧰 Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-3776AB?style=flat&logo=python&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-4C72B0?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-web-services&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![HPC](https://img.shields.io/badge/HPC-0071C5?style=flat&logo=intel&logoColor=white)

---

## 📊 GitHub Stats

<p align="left">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=pcostacarvalho&show_icons=true&theme=default&hide_border=true&count_private=true" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pcostacarvalho&layout=compact&theme=default&hide_border=true" />
</p>

---

## 🏅 Recognition

- 🥇 **Best Physics PhD Thesis of 2025**, Institute of Physics, University of São Paulo. Awarded for the thesis *"Formation and stability of complex magnetic nanostructures via first-principles and spin dynamics approaches"*. It explains when and why tiny magnetic patterns form and stay stable in ultra-thin metal layers, relevant to future data storage.  
  [Thesis](https://doi.org/10.11606/t.43.2025.tde-15092025-111618) · [Video](https://lnkd.in/p/dU48kZmp)
- 🥇 **Bernard Gross Prize**, XXI B-MRS Meeting (Brazilian Materials Research Society, 2023). Best oral presentation in the symposium on magnetism, spintronics and complex magnetic nanostructures, for the talk *"Correlation between interfacial atomic intermixing and the formation of skyrmions"*. The talk explained why computer simulations and lab experiments disagreed, and traced the gap to atoms mixing at layer boundaries. [Award list](https://www.sbpmat.org.br/en/xxi-b-mrs-meeting-student-awards-and-prizes/)
- 🥇 **Best student poster**, symposium on Magnetic and Superconducting Materials, XVIII B-MRS Meeting (Balneário Camboriú, Brazil), for *"Ab initio study of metallic multilayered systems"*. Undergraduate research supervised by Prof. Helena M. Petrilli. [Award list](https://www.sbpmat.org.br/en/english-xviii-b-mrs-meeting-students-awards-and-prizes/)
- 🔬 Research internships at **IBM Research Brazil** and **Uppsala University** during PhD

---

## 📬 Get in touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pamelaccarvalho)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=flat&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=mjmIIeUAAAAJ)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-00CCBB?style=flat&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Pamela-Costa-Carvalho)[![Uppsala University](https://img.shields.io/badge/Uppsala_University-9B0000?style=flat&logoColor=white)](https://www.uu.se/en/contact-and-organisation/staff?query=N22-1258)
[![Portfolio](https://img.shields.io/badge/Portfolio-1F2F4A?style=flat&logoColor=white)](https://pcostacarvalho.github.io/portfolio/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:pamelacosta.res@gmail.com)
