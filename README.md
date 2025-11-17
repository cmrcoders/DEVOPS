# 🧩 Setup Jenkins on AWS (Ubuntu Instance)

## 🎯 Aim
Set up Jenkins on AWS using an Ubuntu EC2 instance.

## 🧰 Tools Required
- AWS Account
- MobaXterm

---

## 🚀 Steps to Remember

### 🖥️ Step 1: Create AWS Account
- Search **AWS Free Tier** in browser.
- Create an account or **log in as Root User**.

---

### ⚙️ Step 2: Launch EC2 Instance
- Go to **EC2 → Launch Instance**
- **Instance Name:** Jenkins  
- **OS:** Ubuntu  
- **Instance Type:** t2.medium  
- **Key Pair:** Create new → Name: `Exp3` → Type: `.pem` → Download it  
- **Number of Instances:** 1  
- Click **Launch Instance**

---

### 🔒 Step 3: Set Security Rules
- Open the created instance → Click **Security**
- Select **Security Group (blue link)**
- Click **Edit Inbound Rules**
- Add rules:
  | Type | Port | Source |
  |------|-------|--------|
  | HTTP | 80 | Anywhere (IPv4) |
  | Custom TCP | 8080 | Anywhere (IPv4) |
- Click **Save Rules**

---

### 💻 Step 4: Connect to Instance
- **EC2 Dashboard → Instances → Jenkins → Connect**
- Open terminal using **MobaXterm SSH** or **EC2 browser terminal**
- Run:
  ```bash
  clear

---

### ⚙️ Step 5: Install Jenkins
a) Add Jenkins key and repo
  ```bash
  sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
  echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```
b) Update system
```bash
sudo apt-get update
```

---

### ☕ Step 6: Install Java
Check Java:
```bash
java --version
```
If Java not found, install:
```bash
sudo apt install fontconfig openjdk-17-jre -y
```

---

### ⚡ Step 7: Install Jenkins
```
sudo apt-get install jenkins -y
```
Enable and start Jenkins:
```
sudo systemctl enable jenkins
sudo systemctl start jenkins
```
Check status:
```
sudo systemctl status jenkins
```

---

### 🌍 Step 8: Access Jenkins in Browser
Open browser and enter:
```
http://<instance-public-ip>:8080
```

---

### 🔑 Step 9: Unlock Jenkins
Jenkins will display a red path to the password.
Copy the path and run:
```
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
Copy the password → Paste it in browser → Click Continue

---

### ⚙️ Step 10: Final Setup
Choose Install Suggested Plugins
Create Admin User (username + password)
Click Save & Continue → Save & Finish → Start Using Jenkins


-----
----
----
# Setup Prometheus for DevOps

## 🎯 Aim
To set up Prometheus for monitoring using Kubernetes on Google Cloud.

---

## 🚀 Simple Procedure

### 1️⃣ Create a Kubernetes Cluster
Create a Kubernetes cluster on **Google Cloud Platform (GKE)**.

---

### 2️⃣ Add the Prometheus Helm Repository
```bash
helm repo add prometheus https://prometheus-community.github.io/helm-charts
```

---

### Update Helm Repositories
```
helm repo update
```

---

### Install Prometheus Stack
This installs Prometheus, Grafana, and Alertmanager.
```
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace
```

---

### Verify Prometheus Pods and Services
```
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

---

### Access Prometheus via Port Forwarding
```
kubectl port-forward svc/prometheus-kube-prometheus-prometheus 9090:9090 -n monitoring
```

---

### Open Prometheus Dashboard
Click Web Preview in Google Cloud Shell
Change the port to 9090
Click Preview in Browser
