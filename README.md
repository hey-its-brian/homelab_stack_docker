# Homelab Stack (Docker)

A clean, modular Docker Compose stack for running common homelab services — including container management, monitoring, and reverse proxying.

This project is designed as a showcase of infrastructure and DevOps skills: organized, documented, and production-adjacent.

---

## 🧩 Overview

This stack includes lightweight, real-world services often used in home or small lab environments:

| Service | Purpose |
|----------|----------|
| **Portainer** | Manage containers through a browser UI |
| **Watchtower** | Automatic container updates |
| **Grafana** | Dashboard visualization |
| **Prometheus** | Metrics collection for Grafana |
| **Nginx Proxy Manager** | Reverse proxy and SSL management |
| *(Optional)* **Pi-hole** | Network-wide DNS and ad blocking |

Each service runs in its own container, connected via a shared Docker network for easy local integration.

---

## ⚙️ Tech Stack

- **Docker Engine** 24+  
- **Docker Compose** 2.x  
- **Linux / Unraid / macOS** (any host that supports Docker)  
- Optional integration with **Home Assistant**, **Frigate**, or **pfSense**

---

## 📂 Project Structure

```
homelab_stack_docker/
├── docker-compose.yml
├── .env.example
├── grafana/
│   └── dashboards/
├── prometheus/
│   └── prometheus.yml
├── proxy/
│   └── nginx_proxy.conf
├── README.md
└── LICENSE
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/homelab_stack_docker.git
cd homelab_stack_docker
```

### 2. Copy the environment file
```bash
cp .env.example .env
```
Edit `.env` and adjust paths, passwords, and ports as needed.

### 3. Launch the stack
```bash
docker compose up -d
```

### 4. Access services
| Service | URL |
|----------|-----|
| Portainer | http://localhost:9000 |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Nginx Proxy Manager | http://localhost:81 |

All services share a Docker network named `homelab_net` by default.

---

## 🧠 Environment Variables

Defined in `.env.example`:

```
COMPOSE_PROJECT_NAME=homelab
DATA_PATH=/mnt/data/homelab
GF_SECURITY_ADMIN_USER=admin
GF_SECURITY_ADMIN_PASSWORD=changeme
```

Each service uses variables to simplify configuration and keep secrets out of `docker-compose.yml`.

---

## 🔍 Example Compose Snippet

```yaml
version: "3.9"
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: unless-stopped
    ports:
      - "9000:9000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ${DATA_PATH}/portainer:/data
    networks:
      - homelab_net

  watchtower:
    image: containrrr/watchtower
    container_name: watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    command: --cleanup --interval 3600

networks:
  homelab_net:
    driver: bridge
```

---

## 🧪 Testing & Validation

To check container health:
```bash
docker ps
docker compose logs -f
```
To verify network and volumes:
```bash
docker network inspect homelab_net
docker volume ls
```

---

## 🛠 Future Plans

- Add Loki + Promtail for centralized log aggregation  
- Include Home Assistant integration example  
- Add reverse proxy templates for Frigate or Grafana dashboards  
- Optional WireGuard VPN container for secure remote access

---

## 📄 License

MIT License — use, fork, and adapt freely. Please don’t expose this setup directly to the internet without firewalls or proper TLS.

---

## 👨‍💻 Author

**Brian Meyer**  
Infrastructure & Automation Engineer  
[GitHub Profile](https://github.com/<your-username>)
