🔐 Nginx HTTPS Deployment using Kubernetes (mkcert)
📌 Project Overview

This project demonstrates how to deploy a secure HTTPS-enabled Nginx application inside Kubernetes using locally trusted SSL certificates.

Instead of using public Certificate Authorities like Let’s Encrypt, this project uses mkcert to generate locally trusted certificates for development purposes.

🎯 Key Features
🔒 HTTPS enabled Nginx deployment
🔐 SSL certificates managed using Kubernetes Secrets
⚙️ Configuration managed via ConfigMap
🌐 Accessible over secure connection (no browser warnings)
🧪 Fully local setup using Minikube
🧱 Technologies Used
Kubernetes (Minikube)
Nginx
mkcert
Docker
kubectl
📂 Project Structure
k8s-mkcert-nginx/
│
├── nginx.conf
├── server.crt
├── server.key
├── deployment.yaml
├── service.yaml
└── README.md
🚀 Setup Instructions (Run on Any System)
🔧 Step 1: Install Prerequisites
Install Docker

👉 https://docs.docker.com/get-docker/

Install kubectl

👉 https://kubernetes.io/docs/tasks/tools/

Install Minikube

👉 https://minikube.sigs.k8s.io/docs/start/

🔐 Step 2: Install mkcert
sudo apt update
sudo apt install libnss3-tools -y

wget https://github.com/FiloSottile/mkcert/releases/latest/download/mkcert-v1.4.4-linux-amd64
mv mkcert-v1.4.4-linux-amd64 mkcert
chmod +x mkcert
sudo mv mkcert /usr/local/bin/

Verify:

mkcert -version
🔐 Step 3: Setup Local CA
mkcert -install
🚀 Step 4: Start Minikube
minikube start --driver=docker

Get IP:

minikube ip
🔐 Step 5: Generate SSL Certificates

Replace <minikube-ip> with your actual IP:

mkcert localhost 127.0.0.1 <minikube-ip>

Rename:

mv localhost+*.pem server.crt
mv localhost+*-key.pem server.key
🔐 Step 6: Create Kubernetes Secret
kubectl create secret tls nginx-ssl-secret \
--cert=server.crt \
--key=server.key
⚙️ Step 7: Create ConfigMap
kubectl create configmap nginx-config \
--from-file=nginx.conf
🚀 Step 8: Deploy Application
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
🌐 Step 9: Access Application
minikube ip

Open in browser:

https://<minikube-ip>:30443
✅ Expected Output
Nginx welcome page
🔒 Secure HTTPS connection
No browser warning (in supported browsers like Brave)
🔍 Troubleshooting
❗ Browser shows warning
Restart browser
Try Incognito mode

Ensure mkcert CA is installed:

mkcert -install
❗ Certificate not updating
kubectl delete secret nginx-ssl-secret
kubectl delete pod -l app=nginx-ssl

Recreate secret again

❗ Verify certificate inside pod
kubectl exec -it <pod-name> -- cat /etc/nginx/ssl/tls.crt > inside-cert.crt
openssl x509 -in inside-cert.crt -text -noout
🧠 Learning Outcomes
Understanding SSL/TLS concepts
Managing secrets in Kubernetes
Configuring HTTPS in containerized environments
Debugging certificate issues in real-world scenarios
🚀 Future Improvements
Use cert-manager for automation
Integrate with Let’s Encrypt for production
Add Kubernetes Ingress for domain-based routing
