[English](README.md) | [中文](README.zh-CN.md)

# MistakeMaster (错题宝)

An AI-powered smart wrong question management system that helps students efficiently organize, analyze, and review their mistakes.

## ✨ Key Features

- **🤖 AI Smart Analysis**: Automatically recognize question content, generate explanations, knowledge point tags, and similar practice questions.
- **⚙️ Flexible AI Configuration**: Support **Google Gemini** and **OpenAI** (and compatible interfaces) AI providers, with dynamic switching and configuration in web settings.
- **📚 Multiple Notebooks**: Create and manage multiple wrong question notebooks by subject (Math, Physics, English, etc.).
- **🏷️ Smart Tagging**: Automatically extract knowledge point tags, support custom tag management.
- **🔍 Multi-dimensional Filtering**: Filter wrong questions by mastery status, time range, knowledge tags, grade/semester, exam level, and more.
- **🖨️ Flexible Export & Print**: One-click export of filtered wrong questions, with customizable content (answers/explanations/knowledge points) and image scaling, ready for printing or saving as PDF.
- **📝 Smart Practice**: Generate similar practice questions based on wrong answers to strengthen weak areas.
- **📊 Data Statistics**: Visualize mastery progress and learning statistics.
- **🔐 User Management**: Support multi-user registration and login with data isolation.
- **🛡️ Admin Dashboard**: Enable/disable/delete users.

## 🚀 Quick Start

### Option 1: Docker Deployment (Recommended)

**A: Direct Run**
```bash
docker run -d --name MistakeMaster \
  -e NEXTAUTH_SECRET="***" \
  -p 3000:3000 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/config:/app/config \
  ghcr.io/wttwins/wrong-notebook
```

**B: Docker Compose**
1. Download configuration:
   ```bash
   curl -o docker-compose.yml https://raw.githubusercontent.com/wttwins/wrong-notebook/refs/heads/main/docker-compose.yml
   ```
2. Start service: `docker-compose up -d`

### Option 2: Local Source Code

```bash
git clone https://github.com/omegazhang3/MistakeMaster.git
cd MistakeMaster
npm install
cp .env.example .env   # Edit .env file
npx prisma migrate dev
npx prisma db seed
npm run dev
```

Visit `http://your-domain-name:3000`.

**Default Admin Account:**
- **Email**: `admin@localhost`
- **Password**: `123456`

## ⚙️ AI Model Configuration

Supports dynamic AI configuration through web settings, no restart required.

### Supported AI Providers

| Provider | Key Variables | Notes |
|----------|---------------|-------|
| **Gemini** | `GOOGLE_API_KEY`, `GEMINI_MODEL` | Default: `gemini-2.5-flash` |
| **OpenAI** | `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` | Default: `gpt-4o` |
| **Azure OpenAI** | `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT` | Azure portal config required |

## 📸 Features

- **Screenshot (HTTPS)**: Requires HTTPS in Docker or LAN, see [HTTPS Setup Guide](https://github.com/wttwins/wrong-notebook/blob/main/doc/HTTPS_SETUP.md)
- **PWA Support**: Add to home screen for native app experience
- **Table Recognition**: Enhanced AI recognition for table questions
- **Error Analysis**: Record original wrong answers, error analysis, and answer status

## 🛠️ Useful Scripts

```bash
# Reset password
node scripts/reset-password.js <email> <new-password>
```

## 📄 License

MIT License

## 🙏 Acknowledgments

Based on [Smart Wrong Notebook](https://github.com/wttwins/wrong-notebook) by wttwins.
