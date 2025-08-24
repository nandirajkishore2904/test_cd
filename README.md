# Iris API with Continuous Deployment, Traceability, and Auto-scaling

This project combines an Iris flower classification API with modern DevOps practices:
- Continuous Deployment using GitHub Actions
- Kubernetes deployment with health probes
- Horizontal Pod Autoscaling for handling varying loads
- Traceability logging with OpenTelemetry

## Project Structure

```
iris-api-cd/
├── .github/
│   └── workflows/
│       └── cd.yaml         # GitHub Actions workflow for CD
├── kubernetes/
│   ├── deployment.yaml     # Kubernetes deployment configuration
│   ├── service.yaml        # Kubernetes service configuration
│   └── hpa.yaml            # Horizontal Pod Autoscaler configuration
├── Dockerfile              # Container image definition
├── iris_fastapi.py         # FastAPI application with traceability
├── model.joblib            # Pre-trained ML model
└── requirements.txt        # Python dependencies
```

## Features

### FastAPI Application
- Iris flower species prediction based on sepal and petal measurements
- Structured logging for better observability
- Request tracing with OpenTelemetry
- Health check endpoints for Kubernetes probes

### Kubernetes Deployment
- Resource requests and limits for better cluster utilization
- Readiness and liveness probes for reliability
- Horizontal Pod Autoscaler for handling varying loads
- LoadBalancer service for external access

### Continuous Deployment
- Automated build and deployment on code changes
- Google Cloud integration (GKE and Artifact Registry)
- Secure credential handling

## Setup Requirements

1. A Google Kubernetes Engine (GKE) cluster
2. Google Cloud service account with appropriate permissions
3. GitHub repository with secrets configured:
   - `GCP_PROJECT_ID`: Your Google Cloud project ID
   - `GCP_SA_KEY`: Your Google Cloud service account key (JSON)
4. A service account named `telemetry-access` in your GKE cluster with permissions for Cloud Trace

## Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run the API locally
uvicorn iris_fastapi:app --host 0.0.0.0 --port 8200
```

## Deployment

The application is automatically deployed to GKE when changes are pushed to the main branch. You can also manually deploy using:

```bash
# Build the Docker image
docker build -t your-registry/iris-api:latest .

# Push to your container registry
docker push your-registry/iris-api:latest

# Apply Kubernetes configurations
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
kubectl apply -f kubernetes/hpa.yaml
```

## API Endpoints

- `GET /`: Welcome message
- `POST /predict`: Predict iris species from measurements
- `GET /live_check`: Liveness probe endpoint
- `GET /ready_check`: Readiness probe endpoint