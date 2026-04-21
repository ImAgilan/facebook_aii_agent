# 🤖 Facebook AI Agent

An autonomous AI-powered Facebook page manager. It fetches the latest tech/AI/cybersecurity trends, generates high-quality posts using Gemini AI, scores them for engagement, and auto-publishes to your Facebook page on a schedule.

---

## 🏗️ Architecture

```
facebook-ai-agent/
├── server.js                   # Express server entry point
├── .env.example                # Environment variables template
├── config/
│   └── db.js                   # MongoDB connection
├── models/
│   ├── post.model.js            # Post schema (draft/scheduled/published)
│   ├── trend.model.js           # Trend/news item schema
│   └── settings.model.js        # Page config & API keys
├── services/
│   ├── ai.service.js            # Gemini AI — post generation & scoring
│   ├── facebook.service.js      # Facebook Graph API integration
│   ├── news.service.js          # NewsAPI + GNews trend fetching
│   └── scheduler.service.js     # Post scheduling & auto-generation
├── controllers/                 # Route handlers
├── routes/                      # Express routes
├── jobs/
│   └── cronJobs.js              # 3 cron jobs (publish / trend refresh / weekly gen)
└── frontend/                    # React + Vite dashboard
    └── src/
        ├── pages/               # Dashboard, Posts, Trends, Schedule, Analytics, Settings
        └── components/          # Layout, Sidebar
```

---

## ⚡ Quick Start

### 1. Clone & install

```bash
git clone <your-repo>
cd facebook-ai-agent
npm run setup        # installs both backend and frontend deps
```

### 2. Configure environment

```bash
cp .env.example .env
```

Edit `.env` with your keys (see section below).

### 3. Start development

```bash
# Terminal 1 — backend
npm run dev

# Terminal 2 — frontend
cd frontend && npm run dev
```

Open: http://localhost:5173

### 4. Production build

```bash
npm run build        # builds frontend into frontend/dist
NODE_ENV=production npm start
```

Open: http://localhost:5000

---

## 🔑 Required API Keys

### Facebook / Meta (required for publishing)

1. Go to [developers.facebook.com](https://developers.facebook.com/)
2. Create a new App → select "Business" type
3. Add "Facebook Login" and "Pages API" products
4. Go to **Graph API Explorer**
5. Select your App → select your Page → generate token with these permissions:
   - `pages_manage_posts`
   - `pages_read_engagement`
   - `pages_show_list`
6. Copy the **Page Access Token** and your **Page ID**

> ⚠️ For production auto-posting, your app needs Meta App Review approval.
> For testing, use a personal page and a short-lived token (valid 1hr) or
> generate a long-lived token (valid 60 days).

### Gemini AI (free — required for post generation)

1. Go to [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Click "Create API key"
3. Copy into `GEMINI_API_KEY`

Free tier: 60 requests/minute, no cost.

### NewsAPI (free — required for trend fetching)

1. Go to [newsapi.org](https://newsapi.org/)
2. Register for free
3. Copy your API key into `NEWS_API_KEY`

Free tier: 100 requests/day, 1 month of history.

---

## 🚀 Features

| Feature | Description |
|---|---|
| **Trend Radar** | Fetches AI/cybersecurity/tech news every 6 hours |
| **AI Scoring** | Rates each trend 1–10 for viral potential using Gemini |
| **Post Generation** | Full posts with hook, content, CTA, hashtags, image prompts |
| **Batch Generation** | Generate 3 posts from top trends in one click |
| **Custom Topics** | Enter any topic and generate a post instantly |
| **A/B Variants** | 3 caption variants per post for testing |
| **Scheduling** | Set exact date/time per post |
| **Auto Mode** | Weekly batch generation every Monday 7am |
| **Cron Publisher** | Checks for due posts every 2 minutes and publishes |
| **FB Analytics Sync** | Pulls likes/comments/shares/reach from Graph API |
| **Settings UI** | Full config through the dashboard — no code editing needed |

---

## 📡 API Endpoints

### Posts
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/posts` | List posts (filter: `?status=draft\|scheduled\|published`) |
| POST | `/api/posts/generate` | Generate 1 post from a trend object |
| POST | `/api/posts/generate-batch` | Generate N posts from top trends |
| POST | `/api/posts/:id/publish` | Publish immediately to Facebook |
| POST | `/api/posts/:id/schedule` | Schedule for a future time |
| PUT | `/api/posts/:id` | Update post content |
| DELETE | `/api/posts/:id` | Delete a post |

### Trends
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/trends` | List stored trends |
| POST | `/api/trends/refresh` | Fetch fresh trends from news APIs |

### Schedule
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/schedule/auto-generate` | Auto-generate + schedule a full week |

### Analytics
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/analytics/overview` | Post counts + page insights |
| POST | `/api/analytics/sync/:postId` | Sync FB stats for a post |

### Settings
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/settings` | Get current config |
| PUT | `/api/settings` | Update config |
| POST | `/api/settings/validate-fb` | Test Facebook token |

---

## 🕐 Cron Jobs

| Schedule | Job |
|---|---|
| Every 2 minutes | Check for scheduled posts due and publish them |
| Every 6 hours | Refresh trends from NewsAPI |
| Every Monday 7am | Auto-generate 3 posts for the week (if auto mode enabled) |

---

## 🛠️ Tech Stack

**Backend**
- Node.js + Express
- MongoDB + Mongoose
- node-cron (scheduling)
- Gemini AI API (post generation)
- Facebook Graph API v18 (publishing)
- NewsAPI + GNews (trend data)

**Frontend**
- React 18 + Vite
- React Router v6
- Lucide React (icons)
- Axios

---

## 🌐 Deployment

### Option 1: Railway (recommended — free tier)
```bash
# Install Railway CLI
npm install -g @railway/cli
railway login
railway init
railway up
```
Add environment variables in the Railway dashboard.

### Option 2: Render
1. Connect your GitHub repo
2. Set build command: `npm run build`
3. Set start command: `npm start`
4. Add env variables

### Option 3: VPS (Ubuntu)
```bash
# Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt-get install -y nodejs

# Install MongoDB
sudo apt-get install -y mongodb

# Clone and run
git clone <your-repo>
cd facebook-ai-agent
npm run setup
npm run build

# Use PM2 for production
npm install -g pm2
pm2 start server.js --name fb-agent
pm2 save
pm2 startup
```

---

## 📋 Example Post Output

```json
{
  "title": "GPT-5 launches with real-time reasoning",
  "post": "🔥 GPT-5 is here — and it's not just smarter...\n\nIt reasons. It plans. It executes.\n\n💡 What this means for your workflow:\n→ Automate complex multi-step tasks\n→ Get research-grade answers instantly\n→ Build AI workflows that actually work\n\n👉 Drop a comment: What would you automate first?",
  "image_prompt": "Futuristic AI interface, glowing neural network, clean dark UI, holographic text GPT-5, cinematic blue lighting, abstract digital brain visualization, 4K, photorealistic",
  "hashtags": ["#GPT5","#AITools","#ArtificialIntelligence","#ChatGPT","#AINews","#TechTrends","#MachineLearning","#FutureOfWork","#GenAI","#OpenAI"],
  "cta": "Drop a comment: what would YOU automate first?",
  "best_time": "Tuesday 9:00 AM",
  "engagement_score": 9.2,
  "why_this_matters": "GPT-5 represents a step-change in AI capability. For tech audiences, this drives massive engagement because it directly affects their tools, jobs, and productivity."
}
```

---

## ⚠️ Important Notes

- **Meta Policy**: Facebook requires App Review before auto-posting at scale. For personal/test pages, short-lived tokens work fine.
- **Rate Limits**: NewsAPI free tier = 100 req/day. The agent fetches from 4 queries × 10 articles, so stay within budget.
- **Gemini Free Tier**: 60 requests/minute. Batch generation includes 1.5s delays between posts to avoid hitting limits.
- **MongoDB**: Required for persistence. Without it, the agent runs in stateless mode (generates posts but doesn't store history).

---

## 📄 License

MIT
#   f a c e b o o k _ a i i _ a g e n t  
 