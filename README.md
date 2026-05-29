# 💬 SupportBot AI — AI Customer Support Demo

> NLP-powered chatbot with **70% query auto-resolution**, RAG architecture, and streaming responses. Built by [Harmanpreet Singh](https://github.com/harmanhanjra).

![Status](https://img.shields.io/badge/status-live-22D39A?style=for-the-badge)
![Auto-Resolved](https://img.shields.io/badge/auto--resolved-70%25-7C5CFF?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-00D4FF?style=for-the-badge)

**🌐 [Live Demo](https://harmanhanjra.github.io/ai-chatbot/)** · **[Portfolio](https://harmanhanjra.github.io/portfolio/)**

## ✨ Features

- 💬 **Real-time streaming responses** (token-by-token, like ChatGPT)
- 🧠 **RAG (Retrieval-Augmented Generation)** with knowledge base citations
- ⚡ **Quick question shortcuts** for common queries
- 📚 **Source citations** displayed with each response
- 👍 **Feedback collection** (thumbs up/down + copy)
- 🤖 **Human handoff** when AI confidence is low
- ✍️ **Thinking indicator** + typing animation
- 📱 **Mobile-responsive** with collapsible sidebar
- 💾 **Conversation history** (multi-chat support)
- 🎨 **Premium dark UI** with glassmorphism

## 🛠 Production Stack

This demo mimics the UX of a production AI support system:
- **LLM:** OpenAI GPT-4 / Anthropic Claude (with smart routing)
- **RAG:** LangChain + Pinecone (vector DB)
- **Backend:** Node.js 22 + Express
- **WebSocket:** Socket.io for real-time streaming
- **Embeddings:** OpenAI text-embedding-3-large
- **Frontend:** React 19 + TypeScript

## 📊 Results Achieved (Real Project)

| Metric | Value |
|---|---|
| **Auto-resolution rate** | 70% |
| **Avg response time** | 1.2s |
| **Customer satisfaction** | 4.7/5 ⭐ |
| **Cost reduction** | 60% vs human-only |
| **Daily conversations** | 1000+ |

## 🚀 Local Development

```bash
git clone https://github.com/harmanhanjra/ai-chatbot.git
cd ai-chatbot
python3 -m http.server 8000
# Open http://localhost:8000
```

## 👤 Author

**Harmanpreet Singh** — Full-Stack Developer & AI Engineer · Berlin
- 🌐 [Portfolio](https://harmanhanjra.github.io/portfolio/)
- 💼 [LinkedIn](https://linkedin.com/in/harman-hanjra-93b3451a6)
- 📧 [2000sharmanpreet@gmail.com](mailto:2000sharmanpreet@gmail.com)

## 🪪 License

[MIT](LICENSE) © 2026 Harmanpreet Singh
