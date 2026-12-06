<div align="center">

<img src="./assets/profile-banner.png" alt="Martim Félix | Data Science, Machine Learning and Financial Analytics" width="100%">

<br>

MSc in **Data Engineering and Data Science** at the **University of Minho**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Martim%20F%C3%A9lix-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/martim-felix-lei-um/)

</div>

---

## About Me

I am an MSc student in Data Engineering and Data Science interested in building reliable, data-driven systems, from data preparation and model evaluation to optimization, application development and cloud deployment.

My main interests lie at the intersection of **Machine Learning**, **Financial Data Science** and **Decision Support Systems**, particularly in financial risk, fraud detection and other high-impact decision problems.

### Current Focus

- **Financial Machine Learning:** fraud detection, risk analytics and data-driven financial decision-making.
- **Human-AI Decision Systems:** combining machine predictions with human expertise under operational constraints.
- **Predictive & Prescriptive Analytics:** connecting prediction, optimization and decision-making.
- **ML Engineering & MLOps:** reproducible experiments, REST APIs, containerisation, automated testing and CI/CD.

---

## Featured Project

### [FraudOps | Capacity-Aware Human-AI Fraud Review](https://github.com/martim-q-pfelix23/fraudops-human-ai-review)

[![Release](https://img.shields.io/badge/Release-v2.0.0-238636?style=flat)](https://github.com/martim-q-pfelix23/fraudops-human-ai-review/releases/tag/v2.0.0)

FraudOps is an experimental **Human-AI fraud alert review system** built on the FiFAR benchmark, with a containerised application deployed on Google Cloud Run.

The project evaluates when to defer a decision to a human, which analyst should review an alert and how capacity constraints affect routing under asymmetric decision costs.

**Experimental pipeline**

`Fraud Alert → ML Model → Deferral → Analyst Routing → Capacity-Aware Allocation → Decision`

**Key results (relative to the AI-only baseline)**

- **35.3% lower experimental decision cost** with Smart Analyst Routing.
- **32.8% lower experimental decision cost** with capacity-aware allocation at full reference capacity.
- **23.1% lower experimental decision cost** with capacity-aware allocation at 50% reference capacity.

**Software engineering and deployment**

- FastAPI REST API with six endpoints and an interactive Streamlit dashboard.
- Multi-stage Docker builds and Docker Compose orchestration.
- Google Cloud Run deployment with a public frontend, IAM-protected backend and Artifact Registry.
- Automated CI/CD with GitHub Actions and keyless authentication through Workload Identity Federation.
- 28 automated tests, Ruff quality checks, container health checks and cloud monitoring.

The deployed application serves precomputed experimental results rather than performing real-time fraud prediction. Reported cost reductions refer to experimental decision costs, not monetary savings.

**Built with:** Python · LightGBM · scikit-learn · pandas · FastAPI · Streamlit · Docker · Google Cloud · GitHub Actions · pytest · uv

> **v2.0.0 released.** Scientific methodology, experimental results, application architecture, deployment and security are documented in the repository.

---

## Other Projects

| Project | What it demonstrates |
|---|---|
| **[Predictive & Prescriptive Retail System](https://github.com/martim-q-pfelix23/predictive-prescriptive-retail-system)** | End-to-end retail decision support combining multivariate demand forecasting, metaheuristic optimization and an interactive **R Shiny** application. |
| **[ERCP Fluoroscopy Deep Learning](https://github.com/martim-q-pfelix23/ercp-image-classification)** | Leakage-aware medical image classification using **PyTorch**, transfer learning, **VAE-based augmentation**, specialist models, ensemble learning and **Grad-CAM** interpretability. |
| **[Traffic Forecasting in Porto](https://github.com/martim-q-pfelix23/Traffic-Forecasting-in-Porto)** | Temporal machine learning for urban traffic congestion prediction using traffic, time and weather data, extensive feature engineering and model comparison. |
| **[Digital Wellness Analytics](https://github.com/martim-q-pfelix23/Digital-Wellness-Analytics-CRISP-DM-End-to-End-Project)** | End-to-end **CRISP-DM** data science project covering classification, regression, clustering and interactive **Power BI** analytics. |

---

## Technical Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

</div>

| Area | Technologies and methods |
|---|---|
| **Programming & Data** | Python · R · SQL · pandas · NumPy |
| **Machine Learning & Analytics** | scikit-learn · LightGBM · PyTorch · forecasting · optimization · model evaluation |
| **APIs & Applications** | FastAPI · Pydantic · REST APIs · Streamlit · R Shiny · Power BI |
| **Software Engineering** | Git · pytest · Ruff · uv · reproducible ML pipelines |
| **Cloud & MLOps** | Docker · Docker Compose · Google Cloud Run · Artifact Registry · GitHub Actions · CI/CD |
| **Cloud Security & Observability** | IAM · Workload Identity Federation · Cloud Logging · Cloud Monitoring |

---

## What I Value

I enjoy projects where **modelling quality and engineering quality matter equally**: clear problem formulation, leakage-aware evaluation, reproducible experiments, appropriate metrics and systems designed to support real-world decisions.

---

<div align="center">

### Let's Connect

I'm interested in **Data Science, Machine Learning, AI Engineering and Financial Analytics** opportunities.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/martim-felix-lei-um/)

</div>
