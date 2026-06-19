# 🎓 ScholarHub — AI-Powered Scholarship Tracker

A privacy-first, single-page scholarship tracking app with multi-provider AI features. Track scholarships, chat with an AI advisor, get essay reviews, AI-powered scholarship matching, and personalized application plans — all from a single HTML file that runs in any modern browser.

![No backend](https://img.shields.io/badge/backend-none-success) ![Static](https://img.shields.io/badge/deploy-static%20HTML-blue) ![AI](https://img.shields.io/badge/AI-multi--provider-purple)

## ✨ Features

### Core Tracker
- **Scholarship CRUD** — Add, edit, delete scholarship entries with name, country, deadline, funding type, status, link, and notes.
- **Status history** — Every status change is logged with optional notes and a timestamp. View the full timeline per scholarship.
- **Smart filtering** — Filter by status, funding type, country; full-text search across name, country, description.
- **Deadlines dashboard** — Visual countdown with progress bars and urgency colors.
- **Persistent storage** — All data is stored in your browser's `localStorage`. No account, no server.
- **Backup & restore** — One-click JSON export/import. Merge or replace existing data on import.
- **AI auto-fill from URL** — Paste a scholarship URL in the form and let the AI extract name, country, deadline, funding type, and description automatically.
- **Browser notifications** — Optional reminders at 30, 14, 7, 3, and 1 day(s) before each deadline.

### 🤖 AI Features (multi-provider)
ScholarHub supports four AI providers — pick one or use them all:

| Provider | Models | Get API Key |
|----------|--------|-------------|
| **Anthropic Claude** | claude-3-5-sonnet, claude-3-5-haiku, claude-sonnet-4 | [console.anthropic.com](https://console.anthropic.com) |
| **OpenAI GPT** | gpt-4o, gpt-4o-mini, gpt-4-turbo, gpt-3.5-turbo | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| **Google Gemini** | gemini-1.5-pro, gemini-1.5-flash, gemini-2.0-flash-exp | [aistudio.google.com](https://aistudio.google.com/app/apikey) |
| **Z.AI GLM** | glm-4-plus, glm-4-air, glm-4-flash, glm-4.5 | [open.bigmodel.cn](https://open.bigmodel.cn/usercenter/apikeys) |

#### 1. 💬 AI Advisor (Chat)
Conversational scholarship advisor that knows about your tracked scholarships. Ask about:
- Finding scholarships for your field/country
- Writing motivation letters
- Improving application essays
- Interview prep
- Recommendation letter strategy

#### 2. ✍️ AI Essay Reviewer
Paste your motivation letter or application essay and get:
- **Score: X/10** with justification
- **Strengths** — 3-5 specific highlights quoting your essay
- **Weaknesses** — 3-5 issues with concrete improvement suggestions
- **Structural feedback** on flow, opening, conclusion
- **Suggested rewrites** of weak passages
- **Final tips** — 3 actionable polishing steps

Optionally select a target scholarship for context-aware feedback.

#### 3. 🎯 AI Scholarship Matcher
Fill in your profile (field, degree, country, GPA, experience, highlights) and the AI will:
- Score each tracked scholarship 0-100 for fit
- Explain the reasoning for each score
- Provide one strengthening tip per match
- Sort matches by best fit first

#### 4. 📅 AI Application Planner
Pick any tracked scholarship and the AI generates a personalized week-by-week plan:
- Works backward from the deadline
- 2-4 concrete tasks per week (documents, drafts, requests, reviews)
- Matches your available hours per week
- Includes buffer for recommendation letters and revisions
- Ends with a final checklist

### 🔒 Privacy & Security
- **No backend.** This is a single static HTML file. There is no server.
- **API keys are stored only in your browser's localStorage** — never sent to any server except the AI provider's official API endpoint.
- **No telemetry, no analytics, no tracking.**
- Your scholarship data and chat history never leave your browser.

## 🚀 Quick Start

### Option 1: Use the live site
👉 **[https://subarnazen.github.io/funded/](https://subarnazen.github.io/funded/)** — hosted on GitHub Pages, free to use.

### Option 2: Download and open
1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. Done!

### Option 3: Host on GitHub Pages
1. Fork this repo
2. Go to **Settings → Pages**
3. Source: **Deploy from a branch**, Branch: **main**, Folder: **/ (root)**
4. Save. Your site will be live at `https://<your-username>.github.io/funded/`

### Option 4: Any static host
Deploy `index.html` to Netlify, Vercel, Cloudflare Pages, Surge, or any static hosting service. No build step required.

## 📖 Usage Guide

### Adding your first scholarship
1. Click **"+ Add Scholarship"** in the top bar
2. Fill in name, country, deadline, funding type, and status
3. Optionally add an application link and notes
4. Save

Or click **"Sample Data"** in the top bar to load 12 real-world scholarships (Chevening, Fulbright, DAAD, etc.) for testing.

### Setting up AI features
1. Go to **AI Settings** in the sidebar
2. Pick one or more providers (Anthropic, OpenAI, Gemini, or Z.AI)
3. Paste your API key(s) — they're stored locally in your browser only
4. Set a default provider
5. Use any AI feature — switch providers on-the-fly with the chip selectors

### Switching providers
Every AI page has provider chips at the top. Click any chip to switch providers instantly. A green ✓ indicates a key is set; a grey ○ means no key (visit AI Settings to add one).

## 🛠️ Technical Details

- **Single HTML file** — no dependencies, no build step, no framework
- **Vanilla JS** — uses native `fetch`, `localStorage`, and modern DOM APIs
- **CSS variables** for theming — easy to customize colors
- **Responsive** — works on mobile, tablet, desktop
- **Self-contained AI calls** — direct browser-to-provider API calls, no proxy

### Browser compatibility
- Chrome / Edge 90+
- Firefox 90+
- Safari 15+
- Requires `localStorage` and `fetch` (universal in modern browsers)

### File structure
```
funded/
├── index.html          # The entire app — open this in a browser
├── README.md           # This file
├── LICENSE             # MIT License
└── docs/
    ├── CHANGELOG.md    # Version history
    └── PRIVACY.md      # Privacy policy
```

## 🔧 Customization

### Adding a new AI provider
Edit the `PROVIDERS` object in `index.html`:

```js
const PROVIDERS = {
  // ...existing providers...
  yourProvider: {
    id: 'yourProvider',
    name: 'Your Provider',
    color: '#hexcode',
    models: ['model-1', 'model-2'],
    defaultModel: 'model-1',
    keyPrefix: 'sk-',
    keyHint: 'Get your key at provider.example.com',
    keyUrl: 'https://provider.example.com/api-keys',
    call: async function({ apiKey, model, system, messages, maxTokens }) {
      // Implement the API call
      // Return the assistant's text reply
    },
  },
};
```

The rest of the UI auto-adapts.

### Theming
Edit the `:root` CSS variables in the `<style>` block:

```css
:root {
  --bg: #0f1117;        /* Page background */
  --surface: #181c27;   /* Card background */
  --accent: #6c8cff;    /* Primary accent */
  --accent2: #a78bfa;   /* Secondary accent */
  /* ...etc */
}
```

## 📝 License

MIT — see [LICENSE](LICENSE).

## 🤝 Contributing

PRs welcome! This is intentionally kept as a single HTML file for portability. If you add a feature, please:
1. Keep it self-contained in `index.html`
2. No external dependencies (no CDNs except Google Fonts)
3. Test in Chrome + Firefox
4. Update this README if you add user-facing features

## 🙏 Acknowledgements

Built on top of an original Scholarship Hub design. AI features powered by the official APIs from Anthropic, OpenAI, Google, and Z.AI.

---

⭐ If this helped you, please star the repo!
