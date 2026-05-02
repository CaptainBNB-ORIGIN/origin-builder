# ORIGIN Builder

> **The AI-powered development platform — a premium alternative to bolt.new**
> Built by [CaptainBNB ORIGIN](https://captainbnb-origin.com)

![ORIGIN Builder](https://captainbnb-origin.com/og-image.png)

---

## ✨ Features

- 🤖 **Multi-Agent AI** — Claude Sonnet 4.6 (default), Opus 4.6, Claude 3.5 Sonnet, Haiku
- 📱 **Mobile-First** — PWA, bottom nav, touch-optimized, works perfectly on any phone
- 💻 **Monaco Editor** — Full IDE experience with syntax highlighting & IntelliSense
- 🔴 **Live Preview** — Real-time WebContainer-powered preview
- 📁 **File Explorer** — Full tree view, create/delete/rename files
- 🐙 **GitHub Integration** — OAuth login, one-click push, auto commit messages
- 🐳 **Docker Export** — Every project ships with a production Dockerfile
- 🤖 **Help Bot** — Integrated AI assistant that knows every feature
- 🔄 **Self-Edit Mode** — ORIGIN can improve itself safely with fork/preview/apply flow
- 💾 **Auto-Save** — Real-time saving everywhere, never lose work

---

## 🚀 Quick Start (Local Development)

### Prerequisites
- Node.js 20+
- npm / pnpm
- An [Anthropic API key](https://console.anthropic.com)

### 1. Clone the repository

```bash
git clone https://github.com/your-username/origin-builder.git
cd origin-builder
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment

```bash
cp .env.example .env.local
```

Edit `.env.local` and fill in your keys:

```env
ANTHROPIC_API_KEY=sk-ant-...
NEXTAUTH_SECRET=your-secret-here
NEXTAUTH_URL=http://localhost:3000
```

### 4. Set up the database

```bash
npx prisma migrate dev
```

### 5. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) 🎉

---

## 🐳 Docker Deployment (Hetzner Cloud)

### Recommended Server

| Spec | Value |
|------|-------|
| Provider | Hetzner Cloud |
| Type | CX21 (2 vCPU, 4GB RAM) or higher |
| OS | Ubuntu 22.04 LTS |
| Location | Nuremberg / Helsinki |

### Step 1 — Create Hetzner Server

1. Log in to [Hetzner Cloud Console](https://console.hetzner.cloud)
2. Create a new project → **Add Server**
3. Choose **Ubuntu 22.04**, type **CX21**
4. Add your SSH key
5. Note the server's public IP address

### Step 2 — Initial Server Setup

```bash
# SSH into your server
ssh root@YOUR_SERVER_IP

# Update system
apt update && apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com | sh
systemctl enable docker
systemctl start docker

# Install Docker Compose
apt install docker-compose-plugin -y

# Create app directory
mkdir -p /opt/origin-builder
cd /opt/origin-builder
```

### Step 3 — Upload Your Project

From your local machine:

```bash
# Option A: clone from GitHub
ssh root@YOUR_SERVER_IP "git clone https://github.com/your-username/origin-builder.git /opt/origin-builder"

# Option B: SCP upload
scp -r ./ root@YOUR_SERVER_IP:/opt/origin-builder/
```

### Step 4 — Configure Environment

```bash
cd /opt/origin-builder
cp .env.example .env
nano .env  # Fill in your production values
```

**Required variables for production:**

```env
DATABASE_URL="file:/app/data/origin.db"
NEXTAUTH_SECRET="$(openssl rand -base64 32)"
NEXTAUTH_URL="https://your-domain.com"
ANTHROPIC_API_KEY="sk-ant-..."
GITHUB_CLIENT_ID="your-github-app-id"
GITHUB_CLIENT_SECRET="your-github-app-secret"
```

### Step 5 — Configure Domain & SSL

1. In your DNS provider, add an **A record** pointing `your-domain.com` → `YOUR_SERVER_IP`

2. Edit `nginx.conf` and replace `your-domain.com` with your actual domain:

```bash
nano nginx.conf
```

3. Get SSL certificates with Certbot:

```bash
apt install certbot -y

# Stop nginx if running
docker-compose stop nginx

# Get certificate
certbot certonly --standalone -d your-domain.com

# Certificates will be at:
# /etc/letsencrypt/live/your-domain.com/fullchain.pem
# /etc/letsencrypt/live/your-domain.com/privkey.pem

# Create certs directory and symlink
mkdir -p /opt/origin-builder/certs
ln -s /etc/letsencrypt/live/your-domain.com/fullchain.pem /opt/origin-builder/certs/fullchain.pem
ln -s /etc/letsencrypt/live/your-domain.com/privkey.pem /opt/origin-builder/certs/privkey.pem
```

4. Auto-renew SSL:

```bash
# Add to crontab
crontab -e
# Add this line:
0 12 * * * /usr/bin/certbot renew --quiet && docker-compose -f /opt/origin-builder/docker-compose.yml restart nginx
```

### Step 6 — Build & Launch

```bash
cd /opt/origin-builder

# Build and start all services
docker compose up -d --build

# Check logs
docker compose logs -f app
```

### Step 7 — Verify Deployment

```bash
# Check health endpoint
curl https://your-domain.com/api/health

# Should return: {"status":"ok","timestamp":"..."}
```

🎉 **ORIGIN Builder is live at https://your-domain.com**

---

## 🔄 Updates & Maintenance

### Update the app

```bash
cd /opt/origin-builder

# Pull latest code
git pull

# Rebuild and restart
docker compose up -d --build

# Clean up old images
docker image prune -f
```

### View logs

```bash
# App logs
docker compose logs -f app

# Nginx logs  
docker compose logs -f nginx

# Or directly
docker exec origin-builder cat /var/log/app.log
```

### Backup database

```bash
# SQLite backup
docker compose exec app sqlite3 /app/data/origin.db ".backup '/app/data/backup-$(date +%Y%m%d).db'"

# Copy backup to host
docker compose cp app:/app/data/backup-$(date +%Y%m%d).db ./backups/
```

### Restart services

```bash
# Restart just the app
docker compose restart app

# Full restart
docker compose down && docker compose up -d
```

---

## 🛠 GitHub OAuth Setup

1. Go to [GitHub Developer Settings](https://github.com/settings/developers)
2. Click **New OAuth App**
3. Fill in:
   - **Application name**: ORIGIN Builder
   - **Homepage URL**: `https://your-domain.com`
   - **Authorization callback URL**: `https://your-domain.com/api/auth/callback/github`
4. Copy **Client ID** and **Client Secret** to your `.env`

---

## 🏗 Project Structure

```
origin-builder/
├── app/                    # Next.js App Router
│   ├── api/
│   │   ├── ai/            # Claude streaming API
│   │   ├── github/        # GitHub integration
│   │   ├── auth/          # NextAuth
│   │   └── health/        # Health check
│   ├── dashboard/         # Project dashboard
│   ├── editor/            # Main editor page
│   └── page.tsx           # Landing page
├── components/
│   ├── chat/              # AI chat panel
│   ├── editor/            # Monaco editor, top bar, model selector
│   ├── helpbot/           # AI help assistant
│   ├── modals/            # Settings, GitHub, Export modals
│   ├── preview/           # Live preview pane
│   ├── sidebar/           # File explorer
│   └── terminal/          # Integrated terminal
├── lib/
│   ├── store.ts           # Zustand state management
│   └── prisma.ts          # Database client
├── prisma/
│   └── schema.prisma      # Database schema
├── public/
│   └── manifest.json      # PWA manifest
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
└── .env.example
```

---

## 🔑 Environment Variables Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | ✅ | SQLite or PostgreSQL connection string |
| `NEXTAUTH_SECRET` | ✅ | Random secret for NextAuth sessions |
| `NEXTAUTH_URL` | ✅ | Your app's public URL |
| `ANTHROPIC_API_KEY` | ✅ | Claude API key from console.anthropic.com |
| `GITHUB_CLIENT_ID` | ⚠️ | GitHub OAuth app client ID |
| `GITHUB_CLIENT_SECRET` | ⚠️ | GitHub OAuth app client secret |

---

## 📱 PWA Installation

ORIGIN Builder is a Progressive Web App. On mobile:

- **Android**: Open in Chrome → Menu → "Add to Home Screen"
- **iOS**: Open in Safari → Share → "Add to Home Screen"

---

## 🤖 AI Models

| Model | ID | Use Case |
|-------|----|----------|
| Claude Sonnet 4.6 | `claude-sonnet-4-5` | **Default** — Best balance |
| Claude Opus 4.6 | `claude-opus-4-5` | Complex reasoning |
| Claude 3.5 Sonnet | `claude-3-5-sonnet-20241022` | Fast & capable |
| Claude 3 Haiku | `claude-haiku-3-5-20251001` | Lightweight tasks |

---

## 📄 License

MIT License — Built with ❤️ by [CaptainBNB ORIGIN](https://captainbnb-origin.com)

---

*Powered by CaptainBNB ORIGIN — The Future of Development*
