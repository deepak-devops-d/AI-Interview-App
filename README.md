# Career AI — Intelligent Career & Interview Platform

Career AI is a cloud-native, AI-powered career development platform that combines resume analysis, career recommendations and interactive video interviews. It uses ReactJS, Python Flask, machine learning and AWS managed services, with containerized deployment on Amazon EKS.

## Features

- Resume upload and text extraction from PDF documents.
- Machine learning-based career recommendations and ATS-style resume analysis.
- Resume builder and candidate dashboard.
- AI video interviews with camera and microphone recording.
- Speech-to-text processing using Amazon Transcribe.
- Rubric-based answer evaluation and feedback using Amazon Bedrock.
- Interview session management and media storage.
- Containerized frontend and backend with Kubernetes health checks and rolling deployments.

AI-generated recommendations and interview evaluations are advisory and should not be treated as definitive hiring decisions.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | ReactJS, JavaScript, HTML, CSS, NGINX |
| Backend | Python, Flask, Gunicorn, REST APIs |
| Machine learning | scikit-learn, TF-IDF, serialized models |
| Document processing | PDF text extraction, Tesseract OCR |
| Generative AI | Amazon Bedrock |
| Speech recognition | Amazon Transcribe |
| Storage | Amazon S3, DynamoDB |
| Containers | Docker, Amazon ECR |
| Orchestration | Kubernetes, Amazon EKS |
| Infrastructure as Code | Terraform |
| Networking | Amazon VPC, Application Load Balancer, Route 53 |
| Security | IAM, EKS Pod Identity, ACM, AWS WAF, Secrets Manager |

## System Architecture

```mermaid
flowchart TD
    U[Candidate browser] --> DNS[Route 53]
    DNS --> ALB[Application Load Balancer / HTTPS]
    WAF[AWS WAF] -. protects .-> ALB
    ACM[ACM certificate] -. TLS .-> ALB
    ALB -->|Frontend routes| FE[React / NGINX Service]
    ALB -->|API routes| BE[Flask Backend Service]
    subgraph EKS[Amazon EKS]
        FE --> FP[Frontend Pods]
        BE --> BP[Backend Pods]
    end
    BP --> ML[Resume ML models]
    BP --> S3[Amazon S3]
    BP --> DB[DynamoDB]
    BP --> BR[Amazon Bedrock]
    BP --> TR[Amazon Transcribe]
    TR --> S3
    IAM[EKS Pod Identity / IAM] -. permissions .-> BP
    ECR[Amazon ECR] -. container images .-> EKS
    TF[Terraform] -. infrastructure provisioning .-> EKS
```

## Application Workflows

### Resume analysis

1. The candidate uploads a resume through the React interface.
2. Flask extracts document text, using OCR where applicable.
3. The backend transforms text into numerical features using TF-IDF.
4. The trained model predicts relevant career categories.
5. The API returns analysis and recommendations to the frontend.

### AI video interview

1. The candidate configures an interview and grants camera/microphone permissions.
2. The backend creates an interview session.
3. The browser records the candidate's answer.
4. Interview media is uploaded to Amazon S3 through the backend.
5. Amazon Transcribe converts the recorded audio into text.
6. Amazon Bedrock evaluates the transcript against an interview rubric.
7. Feedback and session results are stored and displayed to the candidate.

## Repository Layout

The following is a representative layout; check the filenames and directories in your checkout before running commands.

```text
career-ai/
├── src/                    # React components and pages
│   ├── App.js
│   └── pages/
│       └── AIVideoInterview.js
├── public/                 # Static frontend assets
├── app.py                  # Flask backend
├── requirements.txt
├── package.json
├── models/                 # Trained ML artifacts
├── Dockerfile.frontend
├── Dockerfile.backend
├── terraform/              # AWS infrastructure configuration
├── kubernetes/             # Kubernetes manifests (directory may vary)
├── scripts/                # Deployment automation
└── README.md
```

## Local Development

### Prerequisites

Install Git, Node.js, npm, Python, Docker and the required project dependencies. AWS CLI, kubectl and Terraform are required for cloud deployment.

### Backend

From the directory containing `app.py` and `requirements.txt`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
flask --app app run --host=127.0.0.1 --port=5000
```

Place the original compatible trained models in the model directory expected by the backend. Configure AWS access and environment variables before testing cloud-dependent features.

### Frontend

From the directory containing `package.json`:

```bash
npm ci
npm start
```

Use `npm install` if a compatible lockfile is unavailable. Configure the frontend API base URL or development proxy to reach Flask on port 5000. Do not send API requests to the React development server unless its proxy is configured.

## Configuration

Example backend environment variables (adapt to the actual deployment):

```dotenv
AWS_REGION=ap-south-1
APP_ENV=production
BEDROCK_MODEL_ID=<supported-model-or-inference-profile-id>
INTERVIEW_TABLE_NAME=<dynamodb-table>
INTERVIEW_MEDIA_BUCKET=<s3-bucket>
INTERVIEW_MEDIA_PREFIX=interviews
TRANSCRIBE_LANGUAGE_CODE=en-US
CORS_ORIGINS=https://your-domain.example
```

Use Kubernetes Secrets or AWS Secrets Manager for sensitive values. Use EKS Pod Identity for AWS API access rather than embedding access keys in images or source code.

## API Reference

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Backend health |
| GET | `/ready` | Backend readiness |
| POST | `/predict` | Resume prediction |
| POST | `/api/v1/ai-interview/start` | Start interview |
| GET | `/api/v1/ai-interview/session/<session_id>` | Retrieve session |
| POST | `/api/v1/ai-interview/media` | Upload answer media |
| GET | `/api/v1/ai-interview/transcription/<job_name>` | Check transcription |
| POST | `/api/v1/ai-interview/answer` | Evaluate answer |
| POST | `/api/v1/ai-interview/integrity` | Record client-reported integrity signals |
| POST | `/api/v1/ai-interview/complete` | Complete interview |

Confirm request schemas and authentication requirements against the current Flask routes. The AI interview uses the `ai-interview` namespace, not the legacy interview API.

## AWS Infrastructure

Terraform manages the cloud infrastructure configuration. The deployment uses Amazon EKS, ECR, VPC networking, an Application Load Balancer and IAM integrations. Route 53 and ACM provide DNS and HTTPS; AWS WAF protects public traffic.

For an existing environment, inspect the current Terraform state and plan before applying changes:

```bash
cd terraform
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Only apply a reviewed plan in the intended AWS account and workspace. Do not create a duplicate EKS cluster when reusing existing infrastructure.

## Docker and Amazon ECR Deployment

Run from the repository root containing both Dockerfiles. Use Bash and a new immutable image tag for each release.

```bash
export AWS_REGION=ap-south-1
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export REGISTRY="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
export VERSION=v1.0.0

aws ecr get-login-password --region "$AWS_REGION" | \
  docker login --username AWS --password-stdin "$REGISTRY"

# The ECR repositories must already exist.
docker build -f Dockerfile.frontend -t "$REGISTRY/career-ai/frontend:$VERSION" .
docker build -f Dockerfile.backend -t "$REGISTRY/career-ai/backend:$VERSION" .

docker push "$REGISTRY/career-ai/frontend:$VERSION"
docker push "$REGISTRY/career-ai/backend:$VERSION"
```

## Kubernetes Deployment

The following commands update an existing deployment. For a first-time installation, review and apply the repository's namespace, ConfigMaps, Secrets, Services, Deployments and Ingress manifests first.

```bash
aws eks update-kubeconfig --region "$AWS_REGION" --name career-ai-prod
kubectl config current-context
kubectl get nodes
kubectl get deployments -n career-ai-prod

kubectl -n career-ai-prod set image deployment/career-ai-backend \
  backend="$REGISTRY/career-ai/backend:$VERSION"
kubectl -n career-ai-prod rollout status deployment/career-ai-backend --timeout=5m

kubectl -n career-ai-prod set image deployment/career-ai-frontend \
  frontend="$REGISTRY/career-ai/frontend:$VERSION"
kubectl -n career-ai-prod rollout status deployment/career-ai-frontend --timeout=5m

kubectl get pods,svc,ingress -n career-ai-prod
```

### Ingress routing

| Path | Destination |
|---|---|
| `/` | React frontend |
| `/api` | Flask backend |
| `/predict` | Flask backend |
| `/health` | Flask backend |
| `/ready` | Flask backend |

Use the same HTTPS origin for the frontend and API. Configure the AWS Load Balancer Controller, ACM certificate and DNS records for your domain.

## Verification and Troubleshooting

```bash
kubectl get pods -n career-ai-prod -o wide
kubectl logs deployment/career-ai-backend -n career-ai-prod --since=15m
kubectl get events -n career-ai-prod --sort-by=.lastTimestamp
curl -i https://your-domain.example/health
```

| Problem | Resolution |
|---|---|
| ECR immutable tag conflict | Build and push with a new release tag. |
| Media upload returns HTTP 403 | Inspect WAF sampled requests and backend authorization. Prefer targeted rule tuning or presigned S3 uploads over a blanket WAF bypass. |
| Transcribe `AccessDeniedException` | Verify the backend Pod Identity role and scoped Transcribe permissions, including `transcribe:TagResource` when jobs are tagged. |
| Camera or microphone unavailable | Use HTTPS, verify browser permissions and check supported recording formats. |
| API returns HTML instead of JSON | Verify the frontend API URL and ALB path routing. |
| Model loading fails | Verify artifact filenames, dependencies and model compatibility. |

### Rollback

```bash
kubectl -n career-ai-prod rollout undo deployment/career-ai-backend
kubectl -n career-ai-prod rollout undo deployment/career-ai-frontend
```

Verify rollout status after rollback. Database or configuration changes may require separate recovery procedures.

## Security and Privacy

- Use HTTPS and least-privilege IAM policies.
- Keep interview media private in S3 and configure appropriate retention policies.
- Never commit credentials, `.env` files, Terraform state, private keys or candidate recordings.
- Restrict API access and validate uploaded file types and sizes.
- Treat browser integrity events as review signals, not proof of cheating.
- Review AI evaluations for accuracy and fairness before using them in consequential decisions.

## Future Improvements

- Automated CI/CD pipelines and integration tests.
- Presigned S3 media uploads and asynchronous processing.
- Enhanced observability, alerts and centralized logging.
- Expanded cross-browser testing and model evaluation.

## Author

**Deepakpandi P.** — DevOps Engineer

Project focus: AWS cloud infrastructure, Kubernetes, containerization, Infrastructure as Code and AI application deployment.

## License

No license is specified here. Add a LICENSE file after choosing the appropriate license for the repository.
