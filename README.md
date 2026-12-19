# FlaskSible – Ansible Automation for 3-Tier Flask Stack

**FlaskSible** is an Ansible-based automation project that streamlines the deployment of a complete **3-Tier Flask (Nginx, Gunicorn, Redis)** environment on **LXD containers**.  
It is built around three modular roles:  

- **Common** → standard system setup, `/etc/hosts`, and user management  
- **Database** → automated Redis deployment and configuration  
- **Webserver** → Flask, Gunicorn, and Nginx application setup and deployment  

This structure ensures **idempotency, consistency, and least-privilege security** across environments, making it ideal for labs, testing, or repeatable deployments.  

---

## 📌 Project Overview

FlaskSible simplifies provisioning and configuring a multi-tier Python web stack without hardcoded values.  
With a single playbook, you can:  

- Standardize container setup (packages, `/etc/hosts` block, `flaskapp` system user, `~/.ssh` with `0700` permissions).  
- Deploy a configured Redis database tier with `requirepass` and `protected-mode`.  
- Launch a Flask application behind **Gunicorn** (`systemd`) and **Nginx** reverse proxy.  

The modular roles allow flexibility—apply them together across `flask_cluster` or target individual tiers with `--limit`.  

---

## 🚀 Roles

### 1. Common Role
Handles **baseline container setup**:  
- Updates `apt` cache and installs baseline packages (`curl`, `git`, `ca-certificates`, `python3`, `python3-venv`).  
- Populates `/etc/hosts` dynamically from `flask_cluster` (`10.145.180.11/12`, `10.145.180.21/22`).  
- Creates the dedicated `flaskapp` system user/group and secures `~/.ssh` (`0700`).  

---

### 2. Database Role (`dbservers`)
Automates **Redis deployment and security**:  
- Installs `redis-server` on `dbserver1` and `dbserver2`.  
- Renders `redis.conf.j2` with `bind`, `port`, `protected-mode`, and `requirepass` (`0640`, `redis:redis`).  
- Manages `redis-server` via `systemd` with change-triggered `handlers`.  

---

### 3. Webserver Role (`webservers`)
Prepares and runs the **Flask + Gunicorn + Nginx stack**:  
- Installs `webserver_packages` (`python3-pip`, `nginx`) on `webserver1` and `webserver2`.  
- Creates the Python `venv` and installs `flask`, `redis`, and `gunicorn` as `flaskapp`.  
- Deploys `app.py`, `flaskapp.service`, and Nginx site config with `systemd` reload/restart handlers.  

---

## 📂 Project Structure

```text
FlaskSible/
├── .gitignore
├── README.md
├── ansible.cfg
├── playbook.yml
├── group_vars/
│   └── all.yml
├── inventory/
│   └── hosts
└── roles/
    ├── common/
    │   ├── handlers/
    │   │   └── main.yml
    │   └── tasks/
    │       └── main.yml
    ├── database/
    │   ├── handlers/
    │   │   └── main.yml
    │   ├── tasks/
    │   │   └── main.yml
    │   └── templates/
    │       └── redis.conf.j2
    └── webserver/
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            ├── app.py.j2
            ├── flaskapp.service.j2
            └── nginx.conf.j2

```


## ✅ Requirements
- Ansible installed on the control node with LXD connection support.
- Target LXD containers running Ubuntu (dbserver1, dbserver2, webserver1, webserver2).
- Python 3 available on target containers.
- Network/DNS access for apt and pip (with Acquire::ForceIPv4 "true"; if IPv6-only mirrors time out).

---

## ⚙️ Key Configuration (group_vars/all.yml)
- Single Source of Truth: common_packages, webserver_packages, flask_app_user, flask_app_home, flask_python_packages.
- Redis Tier: redis_port, redis_bind_ip, redis_password, redis_host (hostvars[groups['dbservers'][0]]['private_ip']).
- Web Tier: gunicorn_workers, gunicorn_bind, nginx_listen_port, app_title, app_message.

---

## 🔑 Why FlaskSible?
- Idempotent – safe to re-run (changed=0, failed=0 on second run).
- Least Privilege – app runs under flaskapp with restricted SSH directory permissions.
- Centralized – non-hardcoded variables and change-driven systemd handlers.
- DevOps-Ready – clean layout ready for CI/CD gates or future Terraform/Kubernetes parity.

 