
<div align="center">

# Jenish Upadhyay

### Machine Learning | Generative AI | Software Engineering

Computer Engineering Undergraduate · PDEU · Class of 2027

Building practical machine learning systems, LLM-powered applications, and software products.

[GitHub](https://github.com/Jenish045) · [LinkedIn](https://www.linkedin.com/in/jenishupadhyay/)

</div>

---

## About Me

I'm a Computer Engineering undergraduate at **Pandit Deendayal Energy University (PDEU)**, graduating in 2027.

My primary interests are Machine Learning, Deep Learning, Generative AI, and software engineering. I enjoy building systems that go beyond experimentation — from data preparation and model development to backend engineering, evaluation, and application development.

My work spans three areas:

- **Machine Learning:** Developing predictive systems for fraud detection, network anomaly detection, and demand forecasting.
- **Generative AI:** Exploring LLM applications, Retrieval-Augmented Generation, semantic search, and AI-powered developer tools.
- **Software Engineering:** Building full-stack applications, backend services, APIs, and practical tools using modern development technologies.

I prefer understanding how the complete system works rather than treating individual models or frameworks as isolated tools.

**Currently exploring:** ML Engineering · GenAI · LLM Applications · AI Systems · Backend Development

---

# Projects

A selection of projects covering AI/ML engineering, Generative AI, and software development.

## 01. RepoLens — AI-Powered Repository Intelligence

[GitHub Repository](https://github.com/Jenish045/RepoLens)

RepoLens is an AI-powered developer tool designed to help developers understand unfamiliar GitHub repositories through structured code analysis and intelligent exploration.

I independently conceptualized, architected, and developed the project, handling the frontend, backend, repository analysis pipeline, database integration, and AI-related workflows.

**Key implementation areas**

- GitHub OAuth authentication and repository access.
- Repository ingestion using a shallow-clone analysis pipeline.
- Source-code parsing and metadata extraction using Tree-sitter.
- Repository structure and dependency information extraction.
- Code chunking, embeddings, and semantic retrieval.
- FAISS-based vector search for repository exploration.
- LLM-assisted repository analysis.
- FastAPI backend with modular service architecture.
- PostgreSQL persistence using Neon, SQLAlchemy, and Alembic.
- Secure OAuth state validation, encrypted server-side GitHub token handling, and signed sessions.
- Analysis triggering, status tracking, and backend job management.

**Technologies:** Python, FastAPI, Tree-sitter, FAISS, LLMs, PostgreSQL, Neon, SQLAlchemy, Alembic, Next.js, React, TypeScript, Tailwind CSS, Docker.

---

## 02. RAG Benchmark Studio — Document Intelligence & RAG Evaluation

A Retrieval-Augmented Generation application designed to explore document-based question answering and evaluate retrieval quality.

**Key implementation areas**

- Multi-document ingestion and processing.
- Document chunking and embedding generation.
- FAISS-based vector retrieval.
- Dense, keyword-based, and hybrid retrieval approaches.
- Multi-turn conversational question answering.
- Streaming responses.
- RAG evaluation using RAGAS.
- Automated testing across application components.

**Testing:** 122 tests passed, with 1 warning in the reported test run.

**Technologies:** Python, LangChain, FAISS, RAG, Embeddings, RAGAS, Streamlit.

---

## 03. Multi-Domain Financial Fraud Detection System

[GitHub Repository](https://github.com/Jenish045/Multi-Domain-Financial-Fraud-Detection-System)  
[Live Streamlit Application](https://multi-domain-financial-fraud-detection-system.streamlit.app/)

An end-to-end fraud detection system covering credit-card transactions, insurance claims, and e-commerce orders.

**Key implementation areas**

- Processed 1.75M+ transaction records across three financial domains.
- Built separate preprocessing and modelling pipelines for different data structures.
- Used an Autoencoder for credit-card fraud detection.
- Implemented Random Forest and XGBoost for insurance fraud detection.
- Used LSTM for sequential e-commerce transaction analysis.
- Combined domain-specific predictions using a weighted ensemble.
- Addressed class imbalance using class weighting and validation-based threshold tuning.
- Evaluated models using ROC-AUC, precision, recall, and F1-score.
- Developed an interactive Streamlit application for transaction-level predictions and analysis.

**Reported performance**

| Metric | Result |
|---|---:|
| ROC-AUC | 0.9367 |
| F1-score | 0.7407 |
| Recall | 0.8378 |
| Transactions | 1.75M+ |

**Technologies:** Python, Pandas, NumPy, Scikit-learn, TensorFlow, Keras, XGBoost, Streamlit.

---

## 04. Network Anomaly Detection System

[GitHub Repository](https://github.com/Jenish045/network-anomaly-detection)  
[Live Streamlit Application](https://network-anomaly-detection-system.streamlit.app/)

An unsupervised network anomaly detection system developed using the KDDTrain+ and KDDTest+ datasets.

**Key implementation areas**

- Analysed 148K+ network connection records with 40+ features.
- Implemented Isolation Forest, DBSCAN, and Deep Autoencoder.
- Used reconstruction error for Autoencoder-based anomaly scoring.
- Developed preprocessing pipelines for categorical encoding and feature scaling.
- Performed exploratory data analysis and outlier analysis.
- Evaluated models using precision, recall, F1-score, and confusion matrices.
- Created interactive Plotly visualizations.
- Developed a Streamlit application supporting data upload, anomaly detection, model comparison, and prediction downloads.

**Technologies:** Python, Pandas, NumPy, Scikit-learn, TensorFlow, Keras, Plotly, Streamlit.

---

## 05. Grade Scale Academy — Official Website

[GitHub Repository](https://github.com/Jenish045/grade-scale-academy)  
[Live Website](https://gradescaleacademy.com/)

Developed the official website for Grade Scale Academy, an overseas education consultancy.

This project demonstrates my experience building and integrating a complete web application for a real-world business.

**Key implementation areas**

- Developed a responsive, multi-page application.
- Built reusable components and structured application layouts.
- Implemented pages for Home, About, Services, Countries, Contact, and Blog.
- Developed a consultation booking workflow.
- Integrated Google Sheets API for enquiry management without requiring a separate custom admin dashboard.
- Integrated Resend for automated email notifications.
- Implemented TypeScript-based form validation.
- Worked on SEO, accessibility, animations, and responsive UI.
- Managed application configuration and deployment workflows.

**Technologies:** Next.js 15, React, TypeScript, Tailwind CSS, Node.js, Google Sheets API, Resend, Framer Motion, Vercel.

---

## 06. Drift-Aware Retail Demand Forecasting Pipeline

[GitHub Repository](https://github.com/Jenish045/drift-aware-demand-forecasting-ml)

An end-to-end demand forecasting pipeline designed to account for changing demand patterns and identify distribution shifts.

**Key implementation areas**

- Processed 1.05M+ historical records.
- Engineered calendar, cyclical, lag, and rolling-window features.
- Created product- and warehouse-level aggregations.
- Implemented Random Forest, XGBoost, and LightGBM.
- Used TimeSeriesSplit for temporal validation.
- Evaluated models using MAE, RMSE, and WMAPE.
- Integrated Kolmogorov-Smirnov drift detection to identify distribution shifts and support data-driven retraining.
- Organized the workflow into modular components and reproducible experiments.

**Technologies:** Python, Pandas, NumPy, Scikit-learn, Random Forest, XGBoost, LightGBM.

---

## 07. EduPredict — Machine Learning From Scratch

A student performance prediction project developed with a zero third-party machine learning dependency approach.

**Key implementation areas**

- Developed custom mathematical and numerical operations.
- Implemented Linear Regression, K-Nearest Neighbours, and Decision Tree algorithms.
- Built preprocessing and model evaluation components.
- Worked with the UCI Student Performance dataset.
- Developed automated unit and integration tests.

**Testing:** 98 automated unit and integration tests passing.

**Technologies:** Python, NumPy, Mathematics, Custom ML Algorithms, Unit Testing.

---

# Technical Skills

My technical experience is primarily Python and ML-focused, with additional hands-on work in Generative AI, backend development, and frontend engineering.

### 1. Programming Languages

- Python
- SQL
- JavaScript
- TypeScript

### 2. Machine Learning & Deep Learning Frameworks

- Scikit-learn
- TensorFlow
- Keras
- PyTorch
- XGBoost
- LightGBM

### 3. Machine Learning Algorithms & Techniques

- Linear Regression
- Logistic Regression
- K-Nearest Neighbours (KNN)
- Decision Trees
- Random Forest
- Isolation Forest
- DBSCAN
- Gradient Boosting
- Autoencoders
- Long Short-Term Memory Networks (LSTM)
- Ensemble Learning
- Feature Engineering
- Model Training and Evaluation
- Hyperparameter Tuning

### 4. Generative AI & LLM Technologies

- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- LangChain
- LlamaIndex
- Hugging Face Transformers
- FAISS
- Embeddings and Semantic Search
- Vector Search
- Prompt Engineering
- RAG Evaluation
- RAGAS
- LoRA and QLoRA

### 5. Data Analysis & Scientific Computing

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook
- Exploratory Data Analysis
- Data Preprocessing
- Statistical Analysis
- Time Series Analysis

### 6. Backend & API Development

- FastAPI
- Node.js
- REST API Development
- Pydantic
- SQLAlchemy
- Alembic
- Server Actions
- API Integration

### 7. Frontend & Web Development

- Next.js
- React
- TypeScript
- JavaScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- Responsive Web Development

### 8. Databases & Data Storage

- PostgreSQL
- MySQL
- MongoDB
- Neon
- FAISS
- Google Sheets API

### 9. Cloud, Deployment & Developer Tools

- Amazon Web Services (AWS)
- Docker
- Git
- GitHub
- Vercel
- Streamlit
- Resend
- Postman

---

# Experience

### AI/ML Developer Intern — Whizent Software Solutions LLP

**May 2026 – July 2026 · Rajkot, Gujarat**

Worked on extending existing fraud detection and network anomaly detection systems.

- Implemented additional ML approaches, including deep Autoencoder-based reconstruction-error anomaly detection.
- Worked on preprocessing, feature engineering, model development, evaluation, and threshold tuning.
- Modularized ML workflows into preprocessing, training, and inference stages.
- Developed interactive Streamlit applications for model comparison, scoring, visualization, and result export.

**Technologies:** Python, Pandas, NumPy, Scikit-learn, TensorFlow, Keras, Streamlit.

---

# Education

### Pandit Deendayal Energy University (PDEU)

**B.Tech — Computer Engineering**  
2023 – 2027

CGPA: 8.13 / 10

---

# Certifications

- Machine Learning Specialization — DeepLearning.AI
- AWS ML Engineer Associate Learning Plan (includes labs) — Amazon Web Services

---

# Connect With Me

I'm interested in connecting with people working in Machine Learning, Generative AI, software engineering, and AI-powered products.

- GitHub: https://github.com/Jenish045
- LinkedIn: https://www.linkedin.com/in/jenishupadhyay/

<div align="center">

### Building practical systems. Learning through engineering.

</div>
