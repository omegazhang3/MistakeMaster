[English](README.md) | [中文](README.zh-CN.md)

# 错题宝 (MistakeMaster)

一个基于 AI 的智能错题管理系统，帮助学生高效整理、分析和复习错题。

## ✨ 主要功能

- **🤖 AI 智能分析**：自动识别题目内容，生成解析、知识点标签和同类练习题。
- **⚙️ 灵活的 AI 配置**：支持 **Google Gemini** 和 **OpenAI** (及兼容接口) 两种 AI 提供商，可直接在网页设置中动态切换和配置。
- **📚 多错题本管理**：支持按科目（如数学、物理、英语）创建和管理多个错题本。
- **🏷️ 智能标签系统**：自动提取知识点标签，支持自定义标签管理。
- **🔍 多维度筛选**：支持按掌握状态、时间范围、知识点标签、年级学期、试卷等级等多种条件筛选错题。
- **🖨️ 灵活导出打印**：一键导出筛选后的错题，支持自定义打印内容（答案/解析/知识点）和图片缩放比例，可直接打印或保存为 PDF。
- **📝 智能练习**：基于错题生成相似的练习题，巩固薄弱环节。
- **📊 数据统计**：可视化展示错题掌握情况和学习进度。
- **🔐 用户管理**：支持多用户注册、登录，数据安全隔离。
- **🛡️ 管理员后台**：可禁用/启用/删除用户。

## 🚀 快速开始

### 方式一：Docker 部署（推荐）

**选项 A：直接运行**
```bash
docker run -d --name MistakeMaster \
  -e NEXTAUTH_SECRET=*** \  -p 3000:3000 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/config:/app/config \
  ghcr.io/wttwins/wrong-notebook
```

**选项 B：Docker Compose**
1. 下载配置文件：
   ```bash
   curl -o docker-compose.yml https://raw.githubusercontent.com/wttwins/wrong-notebook/refs/heads/main/docker-compose.yml
   ```
2. 启动服务：`docker-compose up -d`

### 方式二：本地源码运行

```bash
git clone https://github.com/omegazhang3/MistakeMaster.git
cd MistakeMaster
npm install
cp .env.example .env   # 编辑 .env 文件
npx prisma migrate dev
npx prisma db seed
npm run dev
```

访问 `http://your-domain-name:3000`。

**默认管理员账户：**
- **邮箱**: `admin@localhost`
- **密码**: `123456`

## ⚙️ AI 模型配置

支持通过网页动态配置 AI，无需重启。

### 支持的 AI 提供商

| 提供商 | 关键变量 | 说明 |
|--------|----------|------|
| **Gemini** | `GOOGLE_API_KEY`, `GEMINI_MODEL` | 默认: `gemini-2.5-flash` |
| **OpenAI** | `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `OPENAI_MODEL` | 默认: `gpt-4o` |
| **Azure OpenAI** | `AZURE_OPENAI_API_KEY`, `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_DEPLOYMENT` | 需 Azure 门户配置 |

## 📸 其他功能

- **屏幕截图 (HTTPS)**：Docker 或局域网中使用截图功能需启用 HTTPS，参考 [HTTPS 配置指南](https://github.com/wttwins/wrong-notebook/blob/main/doc/HTTPS_SETUP.md)
- **PWA 支持**：可添加到手机主屏幕，获得原生应用体验
- **表格识别**：增强 AI 对表格题目的识别能力
- **错因分析**：支持记录错误解答原文、错因分析和作答状态

## 🛠️ 实用脚本

```bash
# 重置密码
node scripts/reset-password.js <邮箱> <新密码>
```

## 📄 许可证

MIT License

## 🙏 致谢

基于 [Smart Wrong Notebook](https://github.com/wttwins/wrong-notebook) by wttwins。
