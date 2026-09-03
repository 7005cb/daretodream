# Dare to Dream

> **Empowering Children. Building Futures.**  
> Official web platform for Dare to Dream, a South African non-profit organisation dedicated to providing remedial education and foundational literacy/numeracy support to underprivileged children in Eersterust, Pretoria.

---

### 🧰 Tech Stack

- **Framework**: React 19 + Vite
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **Icons**: Lucide React
- **Visualizations**: D3.js
- **Animations**: Motion

---

### 💻 Run Locally

For local development and testing:

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

The application will be accessible at `http://localhost:3000`.

---

### 🐳 Deploy with Docker Compose

This application is packaged as a lightweight Docker container served via Nginx.

#### a. Prerequisites
Ensure Docker and Docker Compose are installed on your server. Create the shared external Docker network once if it does not already exist:

```bash
docker network create proxy
```

#### b. Deploy
Build and launch the container in detached mode:

```bash
docker compose up -d --build
```

#### c. Update After Changes
To pull the latest code and rebuild the deployment:

```bash
git pull && docker compose up -d --build
```

#### d. View Logs
To inspect container logs in real time:

```bash
docker compose logs -f
```

---

### 🌐 Portainer + Nginx Proxy Manager Setup

If you manage your server with **Portainer** and **Nginx Proxy Manager**:

1. **Portainer Stack Deployment**:
   - In Portainer, navigate to **Stacks** > **Add stack**.
   - Select **Repository** as the build method and enter this repository's Git URL.
   - Deploy the stack. Portainer will build the `Dockerfile` and join the container to the `proxy` network.

2. **Nginx Proxy Manager Configuration**:
   - In Nginx Proxy Manager, go to **Hosts** > **Proxy Hosts** > **Add Proxy Host**.
   - **Domain Names**: Enter your subdomain (e.g., `daretodream.example.com`).
   - **Scheme**: `http`
   - **Forward Hostname / IP**: `dare-to-dream`
   - **Forward Port**: `80`
   - Enable **Block Common Exploits** and **Websockets Support**.

3. **SSL Certificate**:
   - In the Proxy Host configuration, switch to the **SSL** tab.
   - Select **Request a new SSL Certificate** with Let's Encrypt.
   - Check **I Agree to the Let's Encrypt Terms of Service** and click **Save**. Nginx Proxy Manager will request and automatically renew the SSL certificate.

---

### 📄 License

This project is maintained for the benefit of **Dare to Dream NPO**.
