# CustomizeGPT

一個基於 Flask 和 n8n 的客製化 AI 聊天應用程式。

**[English Version Below](#english-version)**

---

## 📋 中文說明

### 項目描述

CustomizeGPT 是一個輕量級的 Web 應用，提供客製化的 AI 聊天介面。它通過 Flask 後端和 n8n webhook 連接各種 AI 服務，讓你可以快速部署自己的 AI 助手。

### 🚀 快速開始

#### 1. 創建虛擬環境

```bash
python -m venv .venv
```

#### 2. 激活虛擬環境

**Windows (PowerShell):**
```bash
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux:**
```bash
source .venv/bin/activate
```

#### 3. 安裝依賴套件

```bash
pip install flask python-dotenv requests
```

#### 4. 配置環境變數

複製 `.env.example` 並建立 `.env` 檔案：

```bash
cp .env.example .env
```

編輯 `.env` 並設置你的 n8n webhook URL：

```
N8N_WEBHOOK_URL=http://localhost:5678/webhook/your-webhook-id-here
```

#### 5. 運行應用

```bash
python app.py
```

應用將在 `http://localhost:5050` 運行

---

### 📁 項目結構

```
.
├── app.py              # Flask 主應用程式
├── templates/
│   └── index.html      # 前端聊天介面
├── .env                # 環境變數配置 (勿上傳)
├── .env.example        # 環境變數範本
└── README.md           # 本檔案
```

---

### 🔧 技術架構

| 元件 | 用途 |
|------|------|
| **app.py** | Flask 後端，提供 API 和資料處理 |
| **index.html** | 前端 UI，使用 JavaScript 與後端通信 |
| **n8n webhook** | 連接外部 AI 服務 (Gemini, ChatGPT 等) |

### 工作流程

1. 使用者在前端輸入訊息
2. JavaScript 發送請求到後端 API (`/callAI`)
3. Flask 後端轉發請求到 n8n webhook
4. n8n 調用指定的 AI 服務
5. 結果返回到前端並顯示

---

### 🔐 安全性注意

- **`N8N_WEBHOOK_URL`** 已移至 `.env` 環境變數，不會上傳到 GitHub
- `.env` 已添加至 `.gitignore`，防止洩露敏感資訊
- 線上協作時，使用 `.env.example` 作為配置參考

---

### 📦 依賴套件

- **Flask**: Web 框架
- **python-dotenv**: 環境變數管理
- **requests**: HTTP 請求庫

---

### 🤝 貢獻

若要修改或改進此項目，請：

1. Clone 此倉庫
2. 建立新分支 (`git checkout -b feature/your-feature`)
3. 提交更改 (`git commit -am 'Add new feature'`)
4. Push 到分支 (`git push origin feature/your-feature`)
5. 開啟 Pull Request

---

### 📄 授權

MIT License

---

---

## 🇬🇧 English Version

### Project Description

CustomizeGPT is a lightweight web application that provides a customizable AI chat interface. It connects to various AI services through a Flask backend and n8n webhooks, allowing you to quickly deploy your own AI assistant.

### 🚀 Getting Started

#### 1. Create Virtual Environment

```bash
python -m venv .venv
```

#### 2. Activate Virtual Environment

**Windows (PowerShell):**
```bash
.\.venv\Scripts\Activate.ps1
```

**macOS/Linux:**
```bash
source .venv/bin/activate
```

#### 3. Install Dependencies

```bash
pip install flask python-dotenv requests
```

#### 4. Configure Environment Variables

Copy `.env.example` and create `.env` file:

```bash
cp .env.example .env
```

Edit `.env` and set your n8n webhook URL:

```
N8N_WEBHOOK_URL=http://localhost:5678/webhook/your-webhook-id-here
```

#### 5. Run the Application

```bash
python app.py
```

The application will run at `http://localhost:5050`

---

### 📁 Project Structure

```
.
├── app.py              # Flask main application
├── templates/
│   └── index.html      # Frontend chat interface
├── .env                # Environment variables (do not upload)
├── .env.example        # Environment variables template
└── README.md           # This file
```

---

### 🔧 Technical Architecture

| Component | Purpose |
|-----------|---------|
| **app.py** | Flask backend, handles API and data processing |
| **index.html** | Frontend UI, communicates with backend via JavaScript |
| **n8n webhook** | Connects to external AI services (Gemini, ChatGPT, etc.) |

### Workflow

1. User enters a message in the frontend
2. JavaScript sends request to backend API (`/callAI`)
3. Flask backend forwards request to n8n webhook
4. n8n calls the specified AI service
5. Results are returned to frontend and displayed

---

### 🔐 Security Notes

- **`N8N_WEBHOOK_URL`** has been moved to `.env` environment variables and will not be uploaded to GitHub
- `.env` is added to `.gitignore` to prevent sensitive information leaks
- When collaborating online, use `.env.example` as a configuration reference

---

### 📦 Dependencies

- **Flask**: Web framework
- **python-dotenv**: Environment variable management
- **requests**: HTTP request library

---

### 🤝 Contributing

To modify or improve this project:

1. Clone this repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

### 📄 License

MIT License