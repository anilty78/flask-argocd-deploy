Flask App CI/CD with Docker, Kubernetes, and ArgoCD
1. Set Up Development Environment

Use Ubuntu WSL2 or native Linux.

Install necessary tools:

sudo apt update
sudo apt install python3 python3-pip python3-venv git docker.io


Verify installations:

python3 --version
pip --version
git --version
docker --version

2. Create Flask Application

Create project folder:

mkdir flask-argocd-demo
cd flask-argocd-demo
code .


Set up Python virtual environment:

python3 -m venv venv
source venv/bin/activate
pip install flask gunicorn


Flask app (app/app.py):

from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Flask App deployed via ArgoCD!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)


Requirements (app/requirements.txt):

Flask==2.3.2
gunicorn==21.2.0

3. Dockerize Flask App

Create Dockerfile in root:

FROM python:3.10-slim
WORKDIR /app
COPY app/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ .
EXPOSE 5000
CMD ["gunicorn", "-b", "0.0.0.0:5000", "app:app"]


Build and test Docker image:

docker build -t flask-argocd-demo .
docker run -p 5000:5000 flask-argocd-demo


Tag and push to Docker Hub:

docker tag flask-argocd-demo anilty78/flask-argocd-demo:1.0
docker push anilty78/flask-argocd-demo:1.0

4. Initialize Git & GitHub Repo

Initialize Git:

git init
git config --global user.name "Anil Tyata"
git config --global user.email "tyata.anil@gmail.com"


Add files and commit:

git add .
git commit -m "Initial commit: Flask app and Dockerfile"


Add remote GitHub repo and push:

git remote add origin git@github.com:anilty78/flask-argocd-deploy.git
git push -u origin main

5. Set Up Kubernetes (Kind)

Install Kind:

sudo apt install kind


Create cluster:

kind create cluster --name flask-demo
kubectl get nodes


Enable kubectl bash completion:

source <(kubectl completion bash)
echo "source <(kubectl completion bash)" >> ~/.bashrc

6. Create Kubernetes Manifests (k8s/)

deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: flask-app
  template:
    metadata:
      labels:
        app: flask-app
    spec:
      containers:
      - name: flask-app
        image: anilty78/flask-argocd-demo:1.0
        ports:
        - containerPort: 5000


service.yaml

apiVersion: v1
kind: Service
metadata:
  name: flask-service
spec:
  selector:
    app: flask-app
  type: NodePort
  ports:
    - port: 5000
      targetPort: 5000
      nodePort: 30007

7. Install ArgoCD

Create namespace and install:

kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


Access ArgoCD UI:

kubectl port-forward svc/argocd-server -n argocd 8080:443


Get initial admin password:

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

8. Connect GitHub Repo to ArgoCD

Login to ArgoCD UI (https://localhost:8080)

Add repository: https://github.com/anilty78/flask-argocd-deploy.git

Set path to k8s/ and branch main

Create application → Sync → Deploy automatically

9. Verify Deployment
kubectl get pods -n default
kubectl get svc -n default
kubectl port-forward svc/flask-service 5000:5000


Access Flask app at http://localhost:5000

10. Document in README.md

Include architecture diagram, workflow diagram, and screenshots.

Example folder structure:

flask-argocd-deploy/
├─ app/
├─ k8s/
├─ docs/
│   ├─ architecture.png
│   ├─ workflow.png
│   └─ screenshots/
│       ├─ argocd-ui.png
│       ├─ flask-app.png
│       └─ kubectl-output.png
├─ Dockerfile
└─ README.md

11. Skills Demonstrated

Docker containerization

Kubernetes cluster deployment

GitOps workflow with ArgoCD

CI/CD automation

Kubernetes manifest authoring (Deployment + Service)

GitHub version control

Local development and testing via port-forward