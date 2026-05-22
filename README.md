# WordPress & MySQL Deployment on Kubernetes (Minikube)

This project demonstrates a production-ready, highly available WordPress website integrated with a MySQL database deployed locally on a Kubernetes cluster using Minikube.

## 🛠️ Architecture & Components Used
* **WordPress Frontend:** Deployed using a `LoadBalancer` service to route external traffic.
* **MySQL Backend Database:** Securely linked with a Dedicated ClusterIP Service.
* **Persistent Storage (PVC):** Built using `PersistentVolumeClaims` to ensure zero data loss for both website content and database records.

## 🚀 How to Run the Project
Run the following commands in sequence to deploy the entire stack:

```bash
kubectl apply -f mysql-pvc.yaml
kubectl apply -f mysql-service.yaml
kubectl apply -f mysql-deployment.yaml
kubectl apply -f wordpress-pvc.yaml
kubectl apply -f wordpress-app.yaml

to access the live website:

minikube service wordpress

