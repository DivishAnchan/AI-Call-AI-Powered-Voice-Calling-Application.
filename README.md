# AI-Call 🔊🤖 — AI-Powered Calling Application

AI-Call is an AI-powered calling application that enables real-time intelligent phone conversations using voice synthesis and natural language processing. Built to automate and personalize phone-based interactions, it's ideal for developers and businesses looking to integrate conversational AI into their communication workflows.

---

## 🚀 Features

- 🔊 **AI-Powered Voice Calling** — Real-time phone calls powered by AI-generated speech
- 🧠 **Natural Language Processing** — Understands and generates human-like responses
- 🕹️ **Real-Time Communication** — WebSocket-based audio streaming with Twilio
- 💬 **SMS Notifications** — Sends booking confirmations via SMS after interactions
- 💡 **Fully Customizable** — Easily adapt the AI persona and conversation flow for your use case

---

## 🛠️ Tech Stack

- **Backend:** Python, FastAPI, Uvicorn
- **AI & Voice:** OpenAI GPT-4o Realtime API
- **Telephony:** Twilio Programmable Voice
- **SMS:** Fast2SMS
- **Tunnel (local dev):** ngrok

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ai-call.git
cd ai-call
```

### 2. Install dependencies

```bash
pip install fastapi uvicorn websockets python-dotenv twilio requests
```

### 3. Set up environment variables

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_api_key
SMS_KEY=your_fast2sms_api_key
PORT=8010
```

---

## 🔑 API Keys Required

| Key | Where to Get |
|---|---|
| `OPENAI_API_KEY` | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| `SMS_KEY` | [fast2sms.com](https://www.fast2sms.com) |

You will also need a **Twilio account** with a phone number to route incoming calls:
- Sign up at [twilio.com](https://www.twilio.com)
- Get a phone number from the Twilio Console

---

## 🚴 Getting Started

### 1. Start the server

```bash
python main.py
```

Server runs at `http://127.0.0.1:8010`

### 2. Expose your server with ngrok

```bash
ngrok http 8010
```

Copy the generated `https://xxxx.ngrok-free.app` URL.

### 3. Configure Twilio Webhook

In your Twilio Console:
- Go to **Phone Numbers → Manage → Active Numbers**
- Click your number
- Under **Voice Configuration → A call comes in**, set:
  - **Webhook URL:** `https://xxxx.ngrok-free.app/incoming-call`
  - **Method:** `HTTP POST`
- Save configuration

### 4. Make a call

Call your Twilio phone number — the AI will answer and start the conversation.

---

## 🔧 How It Works

```
Incoming Call
     ↓
Twilio receives it
     ↓
Twilio hits your webhook → /incoming-call
     ↓
FastAPI server responds with TwiML
     ↓
Audio streamed via WebSocket → /media-stream
     ↓
OpenAI GPT-4o Realtime processes voice
     ↓
AI voice response sent back to caller
```

---

## 🎯 Use Cases

- 📞 AI Virtual Agents for customer support
- 🗓️ Automated appointment and test booking
- 🧪 Conversational AI experiments
- 💬 Voice-enabled chatbots

---

## 📜 License

This project is licensed under the MIT License.
