# Self-Hosted Private Cloud

A robust personal cloud infrastructure built with **Docker**, **Nextcloud**, **MariaDB**, and **Nginx**. This project is designed for data sovereignty and enterprise-grade scalability.

**Key Highlights:**
* **Microservices Architecture:** Fully containerized stack orchestrated via Docker Compose.
* **Automated Deployment:** Features a CI/CD pipeline using **GitHub Actions (Self-Hosted Runner)** to enable seamless updates behind corporate firewalls.
* **Security:** Isolated network layers with Nginx acting as a reverse proxy.

**Quick Start:** Copy `.env.example` to `.env` and run `docker-compose up -d`.
