# Dare to Dream

> **Empowering Children. Building Futures.**  
> Official web platform for Dare to Dream, a South African non-profit organisation dedicated to providing remedial education and foundational literacy/numeracy support to underprivileged children in Eersterust, Pretoria.

---

## 🚀 Linux Installation & Setup Guide

This guide provides step-by-step instructions for installing Node.js, setting up project dependencies, and running the application on Linux environments (Ubuntu, Debian, Fedora, Arch Linux, or cloud Linux VPS).

---

### 📋 Prerequisites

Ensure your system has **Git**, **cURL**, and **Node.js (v18.x or v20.x LTS)** installed.

#### 1. Update Package Index & Install Basic Tools

**Ubuntu / Debian:**
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git build-essential
```

**Fedora / RHEL:**
```bash
sudo dnf check-update
sudo dnf install -y curl git gcc-c++ make
```

**Arch Linux:**
```bash
sudo pacman -Syu
sudo pacman -S --needed curl git base-devel
```

---

#### 2. Install Node.js (v20 LTS recommended)

##### Option A: Using NodeSource (Recommended for System-wide Installation)

**Ubuntu / Debian:**
```bash
# Download and setup NodeSource Node.js 20.x repository
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

# Install Node.js
sudo apt install -y nodejs

# Verify installation
node -v   # Should output v20.x.x
npm -v    # Should output 10.x.x
```

##### Option B: Using NVM (Node Version Manager)

```bash
# Install NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Load NVM into current terminal session
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# Install and use Node.js LTS
nvm install 20
nvm use 20

# Verify installation
node -v
npm -v
```

---

### 📦 Installation Steps

#### 1. Clone the Repository

```bash
git clone https://github.com/your-username/dare-to-dream.git
cd dare-to-dream
```

#### 2. Configure Environment Variables (Optional)

If environment variables are required, copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Edit the `.env` file using your preferred text editor (e.g., `nano .env` or `vim .env`).

#### 3. Install Project Dependencies

Install all required npm dependencies:

```bash
npm install
```

If you encounter permission issues on Linux, **do not** run `sudo npm install`. Instead, fix your npm directory permissions or use `nvm`.

---

### 🛠️ Development & Build Commands

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts local development server on port 3000 (`http://localhost:3000`) |
| `npm run build` | Compiles production assets into `dist/` |
| `npm run preview` | Previews the compiled production build locally |
| `npm run lint` | Runs TypeScript type checking (`tsc --noEmit`) |
| `npm run clean` | Removes build output (`dist/`) |

---

### 🏃 Running the Application

#### Start Development Server

```bash
npm run dev
```

The app will be accessible at:
- Local: `http://localhost:3000`
- Network: `http://<your-linux-ip-address>:3000`

---

### 🌐 Production Deployment on Linux

#### 1. Build for Production

```bash
npm run build
```

This creates a static production bundle in the `dist/` directory.

#### 2. Serving with Nginx (Recommended for Linux VPS)

Install Nginx:
```bash
sudo apt install -y nginx  # Ubuntu/Debian
```

Create an Nginx server block configuration (`/etc/nginx/sites-available/dare-to-dream`):
```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;

    root /path/to/dare-to-dream/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, no-transform";
    }
}
```

Enable the site and restart Nginx:
```bash
sudo ln -s /etc/nginx/sites-available/dare-to-dream /etc/nginx/sites-available/default
sudo nginx -t
sudo systemctl restart nginx
```

---

### 🧰 Tech Stack

- **Framework**: React 19 + Vite
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **Icons**: Lucide React
- **Visualizations**: D3.js
- **Animations**: Motion

---

### 📄 License

This project is maintained for the benefit of **Dare to Dream NPO**.
