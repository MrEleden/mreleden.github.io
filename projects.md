---
layout: default
title: Projects
---

[← Home](./index.html)

# Projects

Production-focused ML projects — end-to-end system design from model development through deployment and monitoring.

---

## <a name="project4"></a>From F1 to Field Hours

> **Stack**: React 19, TypeScript, Vite, Tailwind CSS, zustand, d3, Vitest, Vercel
> **Result**: Interactive decision tool showing why a 0.99 lab F1 can return almost no technician hours, and which labeling investment takes the field F1 from ~0.05 to ~0.7 (≈1,000 h/yr on an illustrative fleet, synthetic data)
> **Links**: [Demo](https://hot-hosting.vercel.app) *(in French, password-protected: [request access](./contact.html))*

![Label × sensor-linking matrix (synthetic data)](./assets/img/f1-field-hours-matrix.png)

![Assumptions: label and sensor-linking methods (synthetic data)](./assets/img/f1-field-hours-setup.png)

Interactive explainer for non-technical decision-makers: how labeling maintenance work orders turns into model quality, then into technician hours and euros, for predictive maintenance on refrigeration cabinets. Every number comes from a simulation on synthetic data: the mechanism is real, the figures are illustrative.

### Challenge
- Work orders are free text: both the failure type and the cabinet that was repaired must be extracted before a single training example exists
- Few orders name the equipment in a usable way, so most failures never reach the model and sit silently among the negatives
- Lab scores mislead: a random split on a small, biased subset leaks site identity and reports 0.99 while the field result is close to zero
- Decision-makers think in hours and euros, not in F1

### Architecture Decisions
- **Two levers, one matrix**: the label (failure type: regex → LLM → LLM + human review) brings quality; linking the order to its sensor (typed code → LLM → LLM + review) brings volume. A 3×3 matrix shows the expected field F1 of each pair, with sample size and class imbalance.
- **Hours as the objective, F1 as the proxy**: each pipeline runs at its hours-optimal threshold (anticipated failures × hours saved per planned visit − false alarms × check time). A single "worth it" rule, net hours above a negligible floor, drives every verdict on every tab.
- **Honest evaluation**: each pipeline has a random-split lab score, a grouped (site + time) score and a field result, so the 0.99 trap is visible and explained.
- **Deterministic simulation in TypeScript**: 891 pipelines (label × sensor linking × warning window × model family) with seeded noise; censoring, label noise, logging delay and response time are modeled explicitly. Band tests in Vitest pin the story.
- **Shared assumptions**: intervention hours, hourly cost and volume live in one store, and every tab (work orders, labeling, lab vs field, ROI) reacts instantly.
- **Shipping**: Vercel with a signed-cookie password gate in edge middleware (fail-closed) and a public-mode flag for demos.

### Results
- **Volume beats quality**: better sensor linking takes the field F1 from ~0.05 to ~0.45 even with plain regex labels; adding LLM labels with review reaches ~0.7
- **The lab trap**: picking the best lab score lands on a 0.99 pipeline that returns roughly zero hours
- **≈1,000 technician hours a year** in the best cell on the illustrative fleet, with a clear line between investments that pay and those that don't
- Built to turn a labeling-budget question into hours and euros that non-specialists can weigh

---

## <a name="project1"></a>Time Series Forecasting at Scale

> **Stack**: PyTorch, Hydra, MLflow, Optuna, FastAPI, Docker, Streamlit
> **Result**: 7.1% MAPE on Walmart M5 (28-day horizon, walk-forward validation, no data leakage)
> **Links**: [Repo](https://github.com/MrEleden/forecasting_demo) &#124; [Demo](https://forecastingdemo-jgkrsrcxen3wzvjcappbgra.streamlit.app/) *(~30s cold start)*

![Forecasting Dashboard](./assets/img/Screenshot%202025-10-15%20120608.png)

![Forecasting Results](./assets/img/Screenshot%202025-10-15%20120714.png)

Production-grade forecasting portfolio with reusable ML components across retail sales, rideshare demand, and inventory planning.

### Challenge
- Forecasting solutions need to generalize across diverse business domains without rewriting pipelines
- Fair model comparison requires controlled experiments: same data splits, same metrics, same preprocessing
- Scaling to 80K+ time series samples while keeping experiments reproducible

### Architecture Decisions
- **Hydra for config management** — every experiment is fully reproducible from a single YAML file. No hard-coded parameters.
- **MLflow for tracking** — all runs logged with metrics, parameters, and artifacts. Trivial to compare statistical vs. deep learning approaches across domains.
- **Optuna for HPO** — Bayesian optimization over grid search. Pruning cuts unpromising trials early, saving compute on the 10+ architecture sweep.
- **FastAPI for serving** — prediction endpoints with confidence intervals, not just point forecasts. Dockerized for consistent deployment.
- **Streamlit for stakeholder demos** — interactive dashboard lets non-ML users explore forecasts and compare models visually.

### Model Zoo
- **Statistical**: LightGBM, XGBoost, CatBoost, Prophet, ARIMA, SARIMA
- **Deep Learning**: LSTM, TCN, Transformer
- **Domains**: Walmart M5 retail, Ola rideshare, inventory planning, Transportation TSI

### Results
- **7.1% MAPE** on Walmart retail (28-day forecast horizon, walk-forward validation)
- **80K+ time series samples** across 4 real-world projects
- **Production pipeline**: data ingestion → training → serving (Dockerized)
- **10+ architectures** benchmarked with tracked experiments

---

## <a name="project2"></a>Movie Recommendation System

> **Stack**: PyTorch, Hydra, MLflow, Optuna, Gradio, Streamlit
> **Result**: RMSE ~0.323 on MovieLens (610 users, 9,742 movies, 100K+ ratings)
> **Links**: [Repo](https://github.com/MrEleden/reco_app) &#124; [Demo](https://huggingface.co/spaces/MrEleden/movie-reco-demo) *(~30s cold start)*

End-to-end recommendation system — full ML lifecycle from training through experiment tracking to production deployment with global API access.

### Challenge
- Building multiple recommendation approaches that can be fairly compared under identical conditions
- Making ML demos accessible to non-technical users while maintaining engineering rigor
- Deploying a live system with low-latency inference

### Architecture Decisions
- **4 model architectures** for systematic comparison — deep collaborative filtering (neural matrix factorization), hybrid (collaborative + content signals), traditional collaborative filtering, and content-based. Each shares the same training/eval harness.
- **Hydra + MLflow + Optuna** — same reproducibility stack as the forecasting project. Consistent tooling across projects reduces cognitive overhead.
- **Dual deployment** — Gradio for quick interactive demos, Streamlit for richer exploration. Both served from the same model artifacts.
- **Hugging Face Spaces** — zero-ops deployment with global CDN.

### Results
- **RMSE ~0.323** on MovieLens test set
- **Live deployment** on [Hugging Face Spaces](https://huggingface.co/spaces/MrEleden/movie-reco-demo)
- **Full ML lifecycle**: data pipeline → training → HPO → serving
- **Multiple interfaces**: Gradio, Streamlit, REST API

---

## <a name="project3"></a>Floorplan Wall Segmentation (2D to 3D)

> **Stack**: PyTorch, DeepLabV3, OpenCV, Hydra, ONNX
> **Result**: 99.4% pixel accuracy — wall-class F1 significantly above baseline despite 96/4 class split, 50ms inference
> **Links**: [Repo](https://github.com/MrEleden/computer_vision_2d_to_3d)

![Wall Segmentation Results](./assets/img/best_validation_sample.png)

Computer vision for semantic segmentation of architectural floorplans — identifying walls to enable automated 2D-to-3D conversion.

### Challenge
- **Extreme class imbalance** in RPLAN dataset: 96.2% background, 3.7% walls, 0.01% rooms
- Processing 80K+ architectural floorplan images (64K train, 16K val)
- Accurate wall boundary detection needed for downstream 3D reconstruction

### Architecture Decisions
- **DeepLabV3 + ResNet50** — atrous convolution captures multi-scale context, critical for walls that vary from thin lines to thick structural elements. Transfer learning from ImageNet despite the domain gap.
- **Class weighting** — standard cross-entropy would ignore the 3.7% wall class. Inverse-frequency weighting forces the model to learn wall boundaries.
- **OpenCV postprocessing** — morphological closing/opening + connected component analysis cleans up noisy predictions. Cheaper and more interpretable than a larger model.
- **Mixed precision (AMP)** — halves GPU memory, enabling larger batch sizes on the 80K dataset.
- **ONNX export** — decouples inference from PyTorch. Enables deployment on edge devices or non-Python backends.

### Results
- **99.4% pixel accuracy** — note: with 96% background, pixel accuracy alone is misleading. The model's value is in wall-class performance (F1/Dice significantly above a naive baseline)
- **80K+ images**: 64K training, 16K validation
- **50ms inference** — fast enough for interactive use
- **ONNX export** for cross-platform deployment

---

## More Projects

[GitHub profile](https://github.com/MrEleden) for additional projects and contributions.
