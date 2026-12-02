# Network Security: Phishing Detection ML Pipeline

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)

An end-to-end machine learning system that detects phishing and other network security threats from structured network traffic data. The project goes beyond a notebook model: it implements the full lifecycle, from raw data to a containerized prediction service running on AWS, as a modular, config-driven pipeline.

**Live demo:** [API documentation (Swagger UI)](http://15.135.82.95:8080/docs)

> The demo runs on a single AWS EC2 instance over HTTP and may occasionally be offline.

---

## Table of Contents

- [Highlights](#highlights)
- [Architecture](#architecture)
- [Pipeline Stages](#pipeline-stages)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Docker and Deployment](#docker-and-deployment)
- [Design Decisions](#design-decisions)
- [Roadmap](#roadmap)
- [Author](#author)

## Highlights

- **Modular pipeline:** ingestion, validation, transformation, training, evaluation, and pushing are independent components. Each takes a config object and returns an artifact object.
- **Data quality gates:** schema checks and data drift detection run before any data reaches training.
- **Robust preprocessing:** KNN imputation for missing values and SMOTETomek for class imbalance, with the fitted preprocessor saved for inference.
- **Automated model selection:** several candidate models are tuned and compared, and the best one must clear an expected-accuracy threshold.
- **Experiment tracking:** parameters, metrics, and artifacts are logged with MLflow and tracked remotely on DagsHub.
- **Serving:** a FastAPI app exposes training and prediction, including batch prediction, with interactive Swagger docs.
- **Cloud deployment:** packaged with Docker and hosted on AWS EC2 through ECR.

## Architecture

```mermaid
flowchart LR
    DB[(MongoDB Atlas)] --> A[Data Ingestion]
    A --> B[Data Validation]
    B --> C[Data Transformation]
    C --> D[Model Training]
    D --> E[Model Evaluation]
    E -->|accepted| F[Model Pusher]
    D -.->|params, metrics| G[MLflow / DagsHub]
    F --> H[FastAPI Service]
    H --> I[Docker] --> J[AWS ECR] --> K[AWS EC2]
```

Every component follows the same contract: a **config** goes in and an **artifact** comes out. Each run writes to a timestamped artifact folder, so runs are traceable and reproducible.

## Pipeline Stages

| Stage | What it does | Key outputs |
|---|---|---|
| **Data Ingestion** | Reads records from MongoDB Atlas, exports them to a feature store, drops unwanted columns using a schema file, and splits the data into train and test sets | `raw.csv`, `train.csv`, `test.csv` |
| **Data Validation** | Verifies the schema and column count, confirms numerical columns exist, and detects data drift between train and test distributions | Validation status, valid/invalid file paths, drift report (YAML) |
| **Data Transformation** | Imputes missing values with a KNN Imputer inside a scikit-learn pipeline, balances classes with SMOTETomek, and fits the pipeline on train data before applying it to test data | `train.npy`, `test.npy`, `preprocessing.pkl` |
| **Model Training** | Uses a model factory with hyperparameter tuning to find the best model, computes metrics, and compares the best score with the expected accuracy | `model.pkl`, metrics artifact |
| **Model Evaluation** | Compares the new model with the current one and decides whether to accept it | Accept / reject decision |
| **Model Pusher** | Publishes the accepted model and preprocessor as versioned artifacts | Pushed model artifacts |

The final `model.pkl` bundles the preprocessor and the trained model into one object, so the same transformations are applied at training time and at prediction time.

## Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| ML | scikit-learn, imbalanced-learn, Pandas, NumPy |
| API | FastAPI, Uvicorn |
| Experiment tracking | MLflow, DagsHub |
| Database | MongoDB Atlas |
| Deployment | Docker, AWS ECR, AWS EC2 |
| Tooling | Git, GitHub |

## Project Structure

```
networksecurity/
├── networksecurity/
│   ├── components/      # ingestion, validation, transformation, model trainer
│   ├── configuration/   # builds config objects for each stage
│   ├── constants/       # pipeline-wide constants
│   ├── entity/          # config and artifact entities
│   ├── pipeline/        # training pipeline orchestration
│   ├── utils/           # shared helpers
│   ├── exception/       # custom exception handling
│   └── logging/         # structured logging
├── Artifacts/           # timestamped outputs from each pipeline run
├── config/              # schema and model configuration files
├── notebooks/           # exploration and experiments
├── templates/           # HTML templates
├── app.py               # FastAPI application
├── setup.py
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.8 or later
- A MongoDB Atlas cluster containing the dataset
- A DagsHub account for remote MLflow tracking

### 1. Clone and install

```bash
git clone https://github.com/iiitianrajan/networksecurity.git
cd networksecurity
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
MONGODB_URL=<your-mongodb-connection-string>
MLFLOW_TRACKING_URI=<your-mlflow-tracking-uri>
MLFLOW_TRACKING_USERNAME=<your-username>
MLFLOW_TRACKING_PASSWORD=<your-password>
```

> **Security:** never commit `.env` or any credentials. Make sure `.env` is listed in `.gitignore`.

### 3. Run the API

```bash
uvicorn app:app --reload
```

| Resource | URL |
|---|---|
| App | `http://127.0.0.1:8000` |
| Swagger docs | `http://127.0.0.1:8000/docs` |

From the Swagger page you can trigger the full training pipeline (ingestion, validation, transformation, training, evaluation, MLflow logging) and run predictions with the trained model.

## Docker and Deployment

The application is deployed on AWS with a container-based workflow:

```
Application → Docker image → AWS ECR → AWS EC2
```

1. **Build** the application into a Docker image.
2. **Push** the image to AWS ECR (Elastic Container Registry).
3. **Run** the image on an AWS EC2 instance, serving the FastAPI app on port `8080`.

To build and run the container locally:

```bash
docker build -t networksecurity .
docker run -p 8080:8080 --env-file .env networksecurity
```

The API is then available at `http://localhost:8080/docs`. Pass credentials through `--env-file` or your platform's secret store rather than baking them into the image.

## Design Decisions

- **Config in, artifact out.** Each stage depends only on its config and the previous stage's artifact, so components can be tested and replaced independently.
- **Validate before training.** Schema checks and drift detection stop bad or shifted data early, before it can degrade a model.
- **Persist the preprocessor.** Saving the fitted pipeline with the model prevents train/serve skew, because inference applies exactly the transformations used in training.
- **Gate on quality.** A model is only saved if it beats the expected accuracy, and only pushed if evaluation accepts it.
- **Track everything.** MLflow and DagsHub record parameters, metrics, and artifacts, so any result can be traced back to the run that produced it.

## Roadmap

- [x] Docker containerization
- [x] AWS ECR + EC2 deployment
- [ ] CI/CD with GitHub Actions
- [ ] AWS S3 for artifact storage
- [ ] Model monitoring and data drift alerts
- [ ] Automated retraining

## Author

**Rajan Kumar**, B.Tech CSE, IIIT Sonepat
[GitHub](https://github.com/iiitianrajan)

Feedback and contributions are welcome. Feel free to open an issue or pull request.
