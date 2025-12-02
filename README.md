# 🚀 CareerPath AI
**Powered by LangGraph + OpenAI**


🌐 **[View Live Application](https://ai-lg-career-path.vercel.app)**

> **Transform your career trajectory with AI. Paste your resume, choose your target role, and get a personalized skills analysis with an actionable learning roadmap—in seconds.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)
[![LangGraph](https://img.shields.io/badge/LangGraph-AI_Agents-purple.svg)](https://langchain-ai.github.io/langgraph/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ What It Does

CareerPath AI is an intelligent career analysis platform that uses a **multi-agent LangGraph workflow** to:

1. **Parse Your Resume** — Extract skills, experience, and strengths using GPT-4.1
2. **Fetch Live Jobs** — Pull real job listings via SerpAPI Google Jobs
3. **Compare Skills** — Build a detailed skills matrix (your level vs. role requirements)
4. **Generate Roadmap** — Create personalized 30/60/90-day plans and 6-month milestones

All in a single, beautiful interface with no page reloads.

---

## 🎯 Core Features

### 🤖 **AI-Powered Analysis**
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, personalized analysis
- **Multi-Agent Workflow** — LangGraph orchestrates 4 specialized agents
- **Live Job Data** — SerpAPI integration for real market insights
- **Match Score** — Quantified fit percentage with visual indicator

### 📊 **Rich Visualizations**
- **Skills Matrix** — Side-by-side comparison (You vs. Role requirements)
- **Interactive Charts** — Animated skill level bars
- **Gap Analysis** — Prioritized skill gaps with impact ratings
- **Progress Tracking** — Mark learning items as complete

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions
- **Dark/Light Mode** — Beautiful theme with system preference support
- **Mobile-First** — Responsive design with 44px+ touch targets
- **Micro-Animations** — Framer Motion for delightful interactions

### 📱 **Full Feature Set**
| Feature | Description |
|---------|-------------|
| 🎯 **Match Score** | Visual percentage showing role fit |
| 📈 **Skills Matrix** | Your skills vs. role requirements |
| 🔍 **Gap Analysis** | Prioritized areas to improve |
| 📅 **30/60/90-Day Plans** | Actionable learning roadmap |
| 🗺️ **6-Month Roadmap** | Career progression milestones |
| 📄 **PDF Export** | Professional report download |
| 📋 **Copy to Clipboard** | Quick sharing of results |
| 🎉 **Confetti Celebration** | Delightful completion animation |
| 💬 **AI Chat Assistant** | Ask follow-up questions |
| 📚 **Learning Resources** | Curated courses and tutorials |
| 👥 **Team Mode** | Analyze team skill composition |
| 🔗 **Share Links** | Social sharing integration |
| 📧 **Email Results** | Send analysis to inbox |
| 📜 **Analysis History** | View and compare past analyses |
| 🔄 **Role Comparison** | Compare different target roles |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 15** | React 19 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Beautiful component library |
| **Framer Motion** | Smooth animations |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **LangGraph** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1** | Intelligent analysis |
| **Pydantic v2** | Data validation |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence |
| **Upstash Redis** | Job queue & caching |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **SerpAPI** | Google Jobs integration |
| **OpenAI** | GPT-4.1-mini for analysis |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INPUT                               │
│         Resume + Target Role + Notes (optional)             │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                 LANGGRAPH WORKFLOW                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Resume     │  │    Job       │  │    Skill     │      │
│  │   Parser     │──│   Fetcher    │──│   Comparer   │      │
│  │  (OpenAI)    │  │  (SerpAPI)   │  │  (OpenAI)    │      │
│  └──────────────┘  └──────────────┘  └──────┬───────┘      │
│                                             │               │
│                                    ┌────────▼────────┐      │
│                                    │    Planner      │      │
│                                    │   (OpenAI)      │      │
│                                    └────────┬────────┘      │
└─────────────────────────────────────────────┼───────────────┘
                                              │
                                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       OUTPUT                                │
│  • Match Score (0-100%)                                     │
│  • Skills Matrix (8-12 skills)                              │
│  • Gap Analysis (3-5 gaps with impact)                      │
│  • 30/60/90-Day Learning Plans                              │
│  • 6-Month Career Roadmap                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Enter Your Resume** — Paste your resume text or upload a .txt file
2. **Choose Target Role** — e.g., "Senior Frontend Engineer", "Staff AI Engineer"
3. **Add Notes (Optional)** — Focus areas like "emphasize AI skills"
4. **Run Analysis** — Watch the agents work their magic
5. **Explore Results** — Skills matrix, gaps, and personalized roadmap

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Match Score** | How well your profile fits the target role (0-100%) |
| **Skills Matrix** | Your level vs. required level for key skills |
| **Gap Analysis** | Prioritized areas to improve with action plans |
| **30-Day Plan** | Immediate actions to start closing gaps |
| **60-Day Plan** | Building on foundations with projects |
| **90-Day Plan** | Demonstrating expertise and certifications |
| **6-Month Roadmap** | Career milestones and progression goals |

### Pro Tips

- **Be specific** with your target role for better analysis
- **Include all skills** in your resume, even soft skills
- **Use notes** to focus on specific areas (e.g., "focus on backend")
- **Compare roles** to see how different paths match your skills
- **Track progress** by marking completed learning items

---

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes
- 🖥️ **System** — Follows OS preference

### Analysis Options
- **Target Role** — Any job title you're targeting
- **Notes** — Custom focus areas for the analysis

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Analysis Time | ~20-30 seconds |
| Frontend Bundle | 69.9 kB |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Yes |

---

## 🛡️ Security

- ✅ No resume data stored permanently (ephemeral processing)
- ✅ API rate limiting (20 requests/minute)
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Input sanitization and validation

---

## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates proficiency in:
- 🤖 **AI/ML Integration** — LangGraph multi-agent workflows, OpenAI GPT-4
- ⚛️ **Modern React** — Next.js 15, React 19, Server Components
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel
- 🔧 **DevOps** — CI/CD, environment management, monitoring

---

## 🙏 Acknowledgments

- **[LangGraph](https://langchain-ai.github.io/langgraph/)** — Multi-agent orchestration
- **[OpenAI](https://openai.com/)** — GPT-4.1 API
- **[SerpAPI](https://serpapi.com/)** — Google Jobs integration
- **[Supabase](https://supabase.com/)** — Database & auth
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful components

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">


[Live Demo](https://ai-lg-career-path.vercel.app) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
