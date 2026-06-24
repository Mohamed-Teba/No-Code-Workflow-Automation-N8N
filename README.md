# 🤖 **N8n AI Platform — No-Code Workflow Automation Suite**

**A Comprehensive Collection of 11 AI-Powered Automation Workflows Built with n8n**

![n8n](https://img.shields.io/badge/n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![AI](https://img.shields.io/badge/AI_Agents-Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Automation](https://img.shields.io/badge/Automation-No--Code-00C4B4?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![API](https://img.shields.io/badge/API_Integrations-Multi--Platform-FF9F43?style=for-the-badge)

---

### ⚡ **Automate** • **Integrate** • **Scale**

**Build, deploy, and orchestrate** intelligent workflows across Telegram, WhatsApp, Facebook, Instagram, Gmail, Google Sheets, and more — all powered by AI agents and visual node-based automation.

## 📋 **Project Overview**

This repository showcases **11 production-ready automation workflows** built on the **n8n** open-source workflow automation platform. Each workflow demonstrates practical applications of AI, API integrations, and business process automation — from intelligent chatbots to social media management, inventory systems, and HR automation.

**Key Technologies Used:**
- **n8n** — Visual workflow automation engine
- **Google Gemini** — AI chat model for intelligent responses
- **Telegram API** — Real-time messaging bots
- **WhatsApp API** — Multi-format media handling (text, image, audio, video)
- **Facebook/Instagram Graph API** — Social media automation
- **Gmail/Google Calendar** — Email and scheduling automation
- **Google Sheets** — Data storage and CRM
- **Firecrawl API** — Dynamic web scraping
- **Hugging Face** — ATS-based CV screening models
- **Pexels/VOICERSS** — Media generation services

## 🚀 **Workflow Showcase**

| # | Workflow | Description | Platform | AI |
|---|----------|-------------|----------|-----|
| **01** | 🤖 **AI Telegram Bot** | Context-aware conversational assistant with memory | Telegram | Gemini |
| **02** | 📊 **CRM Automation** | Scheduled customer outreach with Gmail + Calendar | Google Workspace | — |
| **03** | 📦 **Inventory Management** | Smart stock monitoring with human approval & auto-reorder | Gmail/Sheets | Gemini |
| **04** | 🗺️ **Web Scraping Agent** | Google Maps data extraction via chat interface | Chat | Gemini |
| **05** | 💬 **WhatsApp AI Bot** | Multi-format responses (text, image, audio, video) | WhatsApp | Gemini |
| **06** | 🔍 **Dynamic Web Scraping** | Firecrawl-powered site analysis with structured output | Web Form | Gemini |
| **07** | 📱 **Facebook Automation** | Auto-posting with AI-generated captions & Unsplash images | Facebook | Custom Code |
| **08** | 💌 **Facebook Messenger Bot** | Context-aware chatbot with memory buffer | Messenger | OpenAI/LangChain |
| **09** | 📰 **News Scraping & X Creator** | RSS aggregation, filtering, and auto-publishing to X/Twitter | X (Twitter) | JavaScript |
| **10** | 📝 **HR CV Filtration** | ATS-powered resume screening with auto-accept/reject | Web App | Hugging Face |
| **11** | 📸 **Instagram Automation** | Telegram-to-Instagram image posting pipeline | Instagram | Facebook Graph API |

---

## 🔍 **Workflow Deep Dives**

### 01 🤖 AI Telegram Bot

**Trigger:** Telegram Message Update  
**Flow:**
```
Telegram Trigger → AI Agent (Gemini) → Simple Memory → Send Text Message
```

An intelligent conversational assistant that maintains context across multiple exchanges using **Simple Memory**. Perfect for customer support, FAQs, and casual conversations.

**Key Features:**
- ✅ Real-time message processing
- ✅ Persistent conversation memory
- ✅ Context-aware responses
- ✅ Zero-latency replies

---

### 02 📊 CRM Automation

**Trigger:** Schedule Trigger (Recurring)  
**Flow:**
```
Schedule → Get Customer Data (Sheets) → Format Data → Send Email (Gmail) → Create Calendar Event
```

Automates customer relationship management by pulling leads from Google Sheets, sending personalized follow-up emails, and scheduling appointments in Google Calendar.

**Key Features:**
- ✅ Recurring scheduled outreach
- ✅ Personalized email templates
- ✅ Automatic calendar scheduling
- ✅ Customer data tracking

---

### 03 📦 Inventory Management System

**Trigger:** Schedule Trigger  
**Flow:**
```
Schedule → Read Inventory (Sheets) → Check Stock Levels → Inventory Agent (Gemini) → 
Send Approval Request → If Approved → Get Suppliers → Purchasing Agent → Send Gmail Order
```

Smart inventory monitoring that detects low stock, requests human approval via chat, and automatically sends purchase orders to suppliers via Gmail.

**Key Features:**
- ✅ Automated stock monitoring
- ✅ Human-in-the-loop approval
- ✅ AI-powered purchasing decisions
- ✅ Supplier email automation

---

### 04 🗺️ Web Scraping Agent

**Trigger:** Chat Trigger  
**Flow:**
```
Chat Trigger → Web Scraping Agent (Gemini) → HTTP Request Tool → Simple Memory → Response
```

A chat-based Google Maps lookup tool. Users send business queries, and the AI agent scrapes real-time data (addresses, ratings, reviews, phone numbers) via HTTP requests.

**Key Features:**
- ✅ Natural language queries
- ✅ Real-time Google Maps scraping
- ✅ Structured data extraction
- ✅ Follow-up question support

---

### 05 💬 WhatsApp AI Bot (4 Data Types)

**Trigger:** WhatsApp Message  
**Flow:**
```
WhatsApp Trigger → Check Message Type → 
  ├─ Text → AI Agent → Send Text Reply
  ├─ Image → Get Image URL → Analyze → Send Image Reply
  ├─ Audio → Get Audio URL → Transcribe → Send Voice Reply
  └─ Video → Get Video URL → Analyze → Send Video Reply
```

A multi-modal WhatsApp bot capable of handling **text, images, audio, and video** — using Pexels for image/video generation and VOICERSS for voice synthesis.

**Key Features:**
- ✅ 4 data type support (text, image, audio, video)
- ✅ AI image generation via Pexels
- ✅ Voice note transcription & synthesis
- ✅ Meta Developers API integration

---

### 06 🔍 Dynamic Web Scraping

**Trigger:** Form Submission  
**Flow:**
```
Form Submission → HTTP Request (Firecrawl API) → Edit Fields → AI Agent (Gemini) → 
Edit Fields → Google Sheets Append
```

Submit any website URL via a web form, and the workflow scrapes the full content using Firecrawl, processes it with Gemini to extract Title, Summary (≤250 chars), and Emails, then saves to Google Sheets.

**Key Features:**
- ✅ Full website content extraction
- ✅ AI-powered structured data extraction
- ✅ Automated spreadsheet logging
- ✅ No-code form interface

---

### 07 📱 Facebook Automation

**Trigger:** Schedule Trigger  
**Flow:**
```
Schedule → Get Previous Posts (Sheets) → Generate Caption (Custom Code) → 
Unsplash JSON → Download Image → Prepare Post → Post Image → Post Text → Save to Sheet
```

Automatically generates and publishes unique Facebook posts with AI-generated captions, random Unsplash landscape images, and relevant hashtags — while avoiding duplicate content.

**Key Features:**
- ✅ AI-generated captions with random styles
- ✅ Unsplash image integration
- ✅ Duplicate prevention
- ✅ Post logging and tracking

---

### 08 💌 Facebook Messenger Automation

**Trigger:** Webhook  
**Flow:**
```
Webhook → Verify Subscription → AI Agent (OpenAI/LangChain) → 
Memory Buffer → Send Reply (Facebook Graph API)
```

A context-aware Facebook Messenger chatbot that remembers previous interactions and handles live messaging seamlessly via the Facebook Graph API.

**Key Features:**
- ✅ Webhook-based real-time messaging
- ✅ Context memory across sessions
- ✅ Multi-language support (Arabic/English)
- ✅ Automatic verification handling

---

### 09 📰 News Scraping & X Content Creator

**Trigger:** Schedule Trigger  
**Flow:**
```
Schedule → RSS Read (6 sources) → JavaScript Processing → 
Google Sheets Append → Filter Sports → Create Tweet (X API)
```

Aggregates news from multiple RSS feeds (sports, tech, economy, gaming), cleans and deduplicates with JavaScript, archives to Google Sheets, and auto-publishes sports news to X (Twitter).

**Key Features:**
- ✅ Multi-source RSS aggregation
- ✅ Automatic deduplication & categorization
- ✅ Selective content publishing
- ✅ Full archiving system

---

### 10 📝 HR CV Filtration

**Trigger:** Webhook (Form Submission)  
**Flow:**
```
Webhook → CV Upload → ATS Model (Hugging Face) → 
Score Analysis → Accept/Reject → Dashboard Update
```

An HR automation system where candidates upload CVs via a web form, and a trained **Hugging Face ATS model** analyzes and scores each resume, automatically classifying candidates as Accepted or Rejected.

**Key Features:**
- ✅ AI-powered resume screening
- ✅ Automated accept/reject decisions
- ✅ Web-based applicant dashboard
- ✅ Bias reduction in hiring

---

### 11 📸 Instagram Automation

**Trigger:** Telegram Message (with image)  
**Flow:**
```
Telegram Trigger → Get File → JavaScript Processing → 
Facebook Graph API → Post to Instagram
```

Send an image to a Telegram bot, and it automatically posts to Instagram using the Facebook Graph API — complete with caption support and publishing confirmation.

**Key Features:**
- ✅ Telegram-to-Instagram bridge
- ✅ Image validation & processing
- ✅ Automatic caption handling
- ✅ Fast, consistent publishing

---

## 🛠️ **Tech Stack**

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Platform** | n8n | Workflow automation engine |
| **AI Models** | Google Gemini, OpenAI, LangChain | Intelligent responses & processing |
| **Messaging** | Telegram Bot API, WhatsApp API, Facebook Messenger API | Chat interfaces |
| **Social Media** | Facebook Graph API, X (Twitter) API | Posting & publishing |
| **Email/Calendar** | Gmail API, Google Calendar API | CRM & scheduling |
| **Data** | Google Sheets API, Firecrawl API | Storage & scraping |
| **Media** | Pexels API, Unsplash API, VOICERSS | Image, video & audio generation |
| **ML Models** | Hugging Face (ATS) | CV screening & classification |
| **Code** | JavaScript, Python | Custom logic & data processing |

## 📁 **Project Structure**

```bash
n8n-ai-platform/
├── workflows/
│   ├── 01_ai_telegram_bot.json
│   ├── 02_crm_automation.json
│   ├── 03_inventory_management.json
│   ├── 04_web_scraping_agent.json
│   ├── 05_whatsapp_ai_bot.json
│   ├── 06_dynamic_web_scraping.json
│   ├── 07_facebook_automation.json
│   ├── 08_facebook_messenger.json
│   ├── 09_news_scraping_x_creator.json
│   ├── 10_hr_cv_filtration.json
│   └── 11_instagram_automation.json
├── screenshots/
│   ├── CRM Agent.png
│   ├── Inventory Management System.png
│   ├── Telegram Ai Bot.png
│   ├── Web Scraping.png
│   └── ... (workflow diagrams)
├── presentation/
│   └── Ai Platform Final Project.pdf
├── docs/
│   └── Hi.txt (workflow descriptions)
└── README.md
```

## 🖥️ **Installation & Setup**

### Prerequisites
- n8n (Self-hosted or Cloud)
- API keys for integrated services (see below)

### 1. Install n8n
```bash
# Docker (Recommended)
docker run -it --rm   --name n8n   -p 5678:5678   -v ~/.n8n:/home/node/.n8n   n8nio/n8n

# Or npm
npm install n8n -g
n8n
```

### 2. Import Workflows
1. Open n8n at `http://localhost:5678`
2. Go to **Workflows** → **Import from File**
3. Upload each `.json` workflow file

### 3. Configure Credentials

| Service | Required For |
|---------|-------------|
| Telegram Bot API | Workflow 01, 11 |
| Google Gemini API | Workflows 01, 03, 04, 06 |
| Gmail API | Workflows 02, 03 |
| Google Calendar API | Workflow 02 |
| Google Sheets API | Workflows 02, 03, 07, 09 |
| WhatsApp Business API | Workflow 05 |
| Meta/Facebook Graph API | Workflows 07, 08, 11 |
| X (Twitter) API | Workflow 09 |
| Firecrawl API | Workflow 06 |
| Unsplash API | Workflow 07 |
| Pexels API | Workflow 05 |
| Hugging Face API | Workflow 10 |
| OpenAI API | Workflow 08 |

## 🎮 **How to Use**

### Running a Workflow
1. **Activate** the workflow toggle in n8n
2. **Configure** trigger settings (schedule, webhook URL, etc.)
3. **Test** with the "Execute Workflow" button
4. **Monitor** execution logs in real-time

### Example: Telegram Bot
1. Create a Telegram bot via @BotFather
2. Add the bot token to n8n credentials
3. Activate the AI Telegram Bot workflow
4. Send a message to your bot — get an AI response instantly!

### Example: CRM Automation
1. Set up a Google Sheet with customer data
2. Configure Gmail and Calendar credentials
3. Set the schedule trigger (e.g., daily at 9 AM)
4. The workflow runs automatically — no manual intervention!

## 🧠 **Key Concepts Demonstrated**

- **Visual Workflow Design** — Node-based automation without coding
- **AI Agent Orchestration** — Gemini, OpenAI, and LangChain integration
- **API Integration Patterns** — RESTful API consumption and webhook handling
- **Memory & Context Management** — Persistent conversation state
- **Human-in-the-Loop** — Approval workflows for sensitive operations
- **Data Processing Pipelines** — ETL patterns with JavaScript/Python
- **Error Handling & Retry Logic** — Robust production workflows
- **Multi-Platform Publishing** — Cross-platform content distribution
- **Real-time Messaging** — WebSocket and webhook-based communication

## 👥 **Team**

| Name | ID | Role |
|------|-----|------|
| Mohamed Ibrahim Hussein | 2305026 | Team Lead & Workflow Architecture |
| Amal Hussein Ryad | 2305280 | AI Integration & Testing |
| Youssef Midhat Wassfy | 2305314 | API Development & Documentation |
| Rana Walied Bishr | 2305288 | UI/UX & Presentation |
| Jayda Mohamed Abd El-Rehim | 2305284 | Quality Assurance & Deployment |

**Supervisors:**
- Prof. Dr. Hamdi Mahmoud
- Eng. Yahia Ashraf

## 📚 **Course Information**

- **Course:** AI Platform
- **Institution:** Alexandria National University
- **Faculty:** Faculty of Computing and Data Science

## 🤝 **Contributing**

We welcome contributions! Ideas for improvement:

- 🔄 Add more platform integrations (Slack, Discord, LinkedIn)
- 🧠 Implement multi-model AI routing (GPT-4, Claude, Llama)
- 📊 Build a unified dashboard for workflow monitoring
- 🔐 Add OAuth2 authentication flows
- 🧪 Create automated test suites for workflows
- 📱 Develop a mobile companion app
- 🌍 Add multi-language support for all chatbots

## 📜 **License**

This project is licensed under the **MIT License** — free to use for education, research, and commercial purposes.

---

⭐ **Star this repo if these workflows helped you automate your world!**
