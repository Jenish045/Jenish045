```{=html}
<h1 align="center">
```
Hi, I'm Jenish Upadhyay
```{=html}
</h1>
```
```{=html}
<h3 align="center">
```
Machine Learning · Generative AI · Software Engineering
```{=html}
</h3>
```
```{=html}
<p align="center">
```
Computer Engineering undergraduate at Pandit Deendayal Energy University
(PDEU), graduating in 2027. I build practical machine learning systems,
retrieval-augmented applications, and software products.
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<a href="https://www.linkedin.com/in/jenishupadhyay/">`{=html}LinkedIn`</a>`{=html}
· `<a href="https://github.com/Jenish045">`{=html}GitHub`</a>`{=html} ·
Ahmedabad, Gujarat, India
```{=html}
</p>
```

------------------------------------------------------------------------

## About

I am a Computer Engineering undergraduate focused on applied Machine
Learning, Deep Learning, Generative AI, and software development.

I enjoy working across the lifecycle of an application: understanding
the problem, preparing data, building and evaluating models, developing
the surrounding application, and making the result usable through an
interface or API.

**Areas of focus** - Machine Learning: classification, anomaly
detection, fraud detection, and time-series forecasting - Deep Learning:
Autoencoders, LSTMs, TensorFlow, Keras, and PyTorch - Generative AI: LLM
applications, RAG, embeddings, retrieval evaluation, and prompt
engineering - Software Engineering: Python applications, REST APIs, web
development, testing, and deployment - Data & Analytics: preprocessing,
feature engineering, model evaluation, and visualization

I am interested in early-career opportunities in **Machine Learning / AI
Engineering, Generative AI, Software Engineering, and Data/Analytics**.

------------------------------------------------------------------------

## Technical Skills

### Programming Languages

-   Python
-   SQL
-   JavaScript
-   TypeScript

### Machine Learning & Data Science

-   Scikit-learn
-   XGBoost
-   LightGBM
-   Random Forest
-   Isolation Forest
-   DBSCAN
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Plotly

### Deep Learning

-   TensorFlow
-   Keras
-   PyTorch
-   Autoencoders
-   LSTM Networks

### Generative AI & LLM Applications

-   Large Language Models (LLMs)
-   Retrieval-Augmented Generation (RAG)
-   LangChain
-   LlamaIndex
-   Hugging Face
-   Sentence Transformers
-   FAISS
-   BM25
-   Cross-Encoder Reranking
-   RAGAS
-   Prompt Engineering
-   Google Gemini API

### Software & Web Development

-   Next.js
-   React
-   Node.js
-   Tailwind CSS
-   Streamlit
-   REST APIs
-   HTML
-   CSS

### Tools & Platforms

-   Git
-   GitHub
-   Jupyter Notebook
-   Docker
-   Vercel
-   Google Sheets API
-   Resend

------------------------------------------------------------------------

## Featured Projects

### 1. RAG Benchmark Studio

**An evaluation-driven platform for comparing and improving
Retrieval-Augmented Generation pipelines.**

Built a multi-document RAG application that compares retrieval quality,
answer grounding, and latency across different retrieval strategies.

**What I implemented** - Multi-document PDF ingestion with source and
page metadata. - Configurable recursive text chunking. - Dense retrieval
using Sentence Transformers and FAISS. - BM25 keyword retrieval and
score-normalized hybrid retrieval. - Cross-encoder reranking for a
second-stage relevance pass. - Grounded answer generation with Google
Gemini and source citations. - Retrieval benchmarking using Recall@K,
Hit Rate@K, MRR, and latency. - Lightweight generation checks for
faithfulness, context relevance, precision, and recall. - Interactive
Streamlit interface for chat, retrieval comparison, context inspection,
benchmarking, and experiments. - Automated tests covering core
application workflows.

**Benchmark observations** - Hybrid retrieval achieved MRR of 1.00 on
the project's benchmark query set, with approximately 17.4 ms retrieval
latency. - Cross-encoder reranking also achieved MRR of 1.00, with
higher latency of approximately 376 ms. - The benchmark corpus contained
564 chunks and four representative queries; these results are specific
to that evaluation set.

**Tech:** Python, Streamlit, FAISS, Sentence Transformers, BM25,
Cross-Encoders, Google Gemini API, Plotly, Pytest.

[Repository](https://github.com/Jenish045/rag-benchmark-studio)

------------------------------------------------------------------------

### 2. Multi-Domain Financial Fraud Detection System

**A machine learning system for detecting suspicious activity across
credit-card, insurance, and e-commerce data.**

Developed separate modeling workflows for three domains because their
data structures and fraud patterns differ.

**What I implemented** - Credit-card fraud detection using an
Autoencoder and reconstruction-error scoring. - Insurance fraud
classification using Random Forest and XGBoost. - Sequential e-commerce
fraud detection using an LSTM. - Domain-specific preprocessing and
feature engineering. - A unified inference layer to route inputs to the
relevant model workflow. - Class-imbalance handling and validation-based
threshold tuning. - Evaluation using precision, recall, F1-score, and
ROC-AUC. - Streamlit dashboard with transaction-level predictions,
prediction history, analytics, and CSV export. - Model artifact
retrieval from Hugging Face for deployment.

The project processes more than 1.5 million records across the three
domains.

**Tech:** Python, Scikit-learn, TensorFlow, Keras, Random Forest,
XGBoost, LSTM, Streamlit, Hugging Face.

[Repository](https://github.com/Jenish045/Multi-Domain-Financial-Fraud-Detection-System)
· [Live
Demo](https://multi-domain-financial-fraud-detection-system-jxevkcse9kou7mtw.streamlit.app/)

------------------------------------------------------------------------

### 3. Network Anomaly Detection System

**An unsupervised learning application for identifying anomalous network
traffic.**

Implemented and compared three complementary anomaly-detection
approaches using the NSL-KDD dataset.

**What I implemented** - Isolation Forest for tree-based anomaly
isolation. - DBSCAN for density-based clustering and noise detection. -
Deep Autoencoder trained on normal traffic, using reconstruction error
as an anomaly score. - Data ingestion, categorical encoding, scaling,
and reusable preprocessing components. - Evaluation on the unseen
KDDTest+ split. - Interactive Streamlit dashboard with Plotly
visualizations, model comparison, prediction exports, and security
reports.

**Reported test-set results** - Isolation Forest: 0.8525 recall and
0.8283 F1-score. - DBSCAN: 0.1756 recall and 0.2363 F1-score. -
Autoencoder: 0.9821 recall and 0.9022 F1-score.

The comparison highlights the trade-off between detection coverage,
precision, and model behavior rather than assuming every algorithm
performs equally well.

**Tech:** Python, Scikit-learn, TensorFlow, Keras, Isolation Forest,
DBSCAN, Autoencoders, Pandas, Plotly, Streamlit.

[Repository](https://github.com/Jenish045/network-anomaly-detection) ·
[Live Demo](https://network-anomaly-detection-system.streamlit.app/)

------------------------------------------------------------------------

### 4. Drift-Aware Retail Demand Forecasting

**A time-aware demand forecasting pipeline designed to monitor changing
demand patterns.**

Developed a forecasting workflow using historical product demand across
categories and warehouses, with emphasis on temporal validation and
business-aligned evaluation.

**What I implemented** - Time-based preprocessing and chronological
validation. - Lag features, rolling statistics, calendar features,
growth indicators, and category/warehouse encoding. - Model
experimentation from a global Random Forest baseline to LightGBM and
category-segmented LightGBM models. - Log transformation for a
heavy-tailed demand target. - Category-level outlier handling and
volatility-aware features. - Weighted WMAPE evaluation and drift
monitoring using distribution/performance checks. - Serialized category
models and an inference-routing workflow.

The repository reports a final weighted WMAPE of 6.6% for its documented
architecture. This result is specific to the dataset and validation
setup described in the repository.

**Tech:** Python, Pandas, NumPy, Scikit-learn, LightGBM, Joblib, Pytest,
TimeSeriesSplit.

[Repository](https://github.com/Jenish045/drift-aware-demand-forecasting-ml)

------------------------------------------------------------------------

### Additional Software Project: Grade Scale Academy Website

Developed the website for an overseas education consultancy using
Next.js 15, React, TypeScript, and Tailwind CSS.

**Work included** - Responsive multi-page frontend and reusable UI
components. - Consultation form workflow with TypeScript validation. -
Google Sheets API integration to record enquiries in a client-manageable
spreadsheet. - Resend integration for email notifications. - UI
interactions, animations, SEO, and accessibility considerations.

The source repository is private, so it is intentionally not linked
here.

**Tech:** Next.js 15, React, TypeScript, Tailwind CSS, Node.js, Google
Sheets API, Resend, Framer Motion.

------------------------------------------------------------------------

## Experience

### AI/ML Developer Intern --- Whizent Software Solutions LLP

**May 2026 -- July 2026 · Rajkot, Gujarat, India**

Worked on extending existing fraud-detection and
network-anomaly-detection systems.

-   Implemented additional ML approaches, including deep
    Autoencoder-based reconstruction-error anomaly detection alongside
    statistical and clustering methods.
-   Worked on data preprocessing, feature engineering, model
    development, evaluation, threshold tuning, and debugging.
-   Refactored workflows into modular preprocessing, training, and
    inference stages to improve reuse and testability.
-   Developed and deployed interactive Streamlit applications for model
    comparison, scoring, visualization, and result export.

------------------------------------------------------------------------

## Education

**Pandit Deendayal Energy University (PDEU)**\
B.Tech --- Computer Engineering\
2023 -- 2027\
CGPA: **8.13 / 10**

------------------------------------------------------------------------

## Certifications & Learning

-   **Machine Learning Specialization** --- DeepLearning.AI / Coursera,
    January 2026\
    [Verify
    Certificate](https://coursera.org/verify/specialization/YQMKMF4YDJ9B)
-   **AWS ML Engineer Associate Learning Plan (includes labs)** ---
    Amazon Web Services, February 2026\
    Learning-plan completion; not the AWS Certified Machine Learning
    Engineer -- Associate exam certification.

------------------------------------------------------------------------

## What I'm Working Toward

I am continuing to strengthen my foundations in machine learning, deep
learning, LLM application development, retrieval systems, and software
engineering. I am particularly interested in building AI applications
that are measurable, testable, and useful beyond a notebook
demonstration.

**Open to:** ML/AI Engineering · Generative AI · RAG/LLM Applications ·
Software Engineering · Data & Analytics

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<i>`{=html}Building practical systems by combining data, machine
learning, and software engineering.`</i>`{=html}
```{=html}
</p>
```
