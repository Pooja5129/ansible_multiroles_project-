# 🚀 Ansible Multi-Role Project – Automated Web & Container Setup

## 📌 Project Overview

This project demonstrates infrastructure automation using Ansible by implementing a multi-role architecture. It automates the installation and configuration of a web server and containerization platform, along with dynamic website deployment.

---

## ⚙️ Key Features

* Automated installation and configuration of Nginx web server
* Automated installation and management of Docker service
* Deployment of a dynamic website using Ansible templates (Jinja2)
* Implementation of reusable Ansible roles for modular design
* Service management using handlers to ensure efficient execution

---

## 🛠️ Tools & Technologies

* Ansible (Playbooks, Roles, Templates, Handlers)
* Linux (Ubuntu)
* Nginx
* Docker

---

## 📁 Project Structure

```
ansible-project/
├── inventory
├── site.yml
└── roles/
    ├── webserver/
    │   ├── tasks/
    │   ├── handlers/
    │   ├── templates/
    │   ├── vars/
    │   └── defaults/
    └── docker/
        ├── tasks/
        └── handlers/
```

---

## ▶️ Execution Steps

1. Clone the repository:

```
git clone https://github.com/your-username/ansible-multirole-project.git
cd ansible-multirole-project
```

2. Run the Ansible playbook:

```
ansible-playbook -i inventory site.yml -K
```

3. Provide sudo password when prompted.

---

## 🌐 Expected Output

* Nginx and Docker services will be installed and started
* A dynamic website will be deployed on the local server
* Access the application via:

```
http://localhost
```

---

## 🎯 Learning Outcomes

* Practical understanding of Ansible roles and modular design
* Experience in automating multi-service infrastructure
* Hands-on knowledge of configuration management and deployment
* Implementation of dynamic configurations using templates

---

## 💼 Use Case

This project simulates a real-world DevOps scenario where infrastructure provisioning and application deployment are automated for consistency, scalability, and efficiency.

---

## 📌 Author

Your Name

---

## ⭐ Note

This project is designed as a beginner-to-intermediate level DevOps practice to demonstrate automation skills using Ansible.
