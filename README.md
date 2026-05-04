# ⚡ Claude Automation Studio

A professional automation dashboard for managing, testing, and monitoring Claude AI workflows. Built as a single-file web app — no install, no build step, just open and run.

![Demo](https://img.shields.io/badge/status-live%20demo-brightgreen?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-claude--sonnet--4-orange?style=flat-square)
![Stack](https://img.shields.io/badge/stack-HTML%20%2B%20CSS%20%2B%20JS-blue?style=flat-square)

---

## 🖥️ What It Does

Claude Automation Studio is a dashboard for Claude-powered workflow automation — similar to what you'd build for clients using Claude + n8n + Go High Level.

### Features

| Feature | Description |
|---|---|
| **Dashboard** | Live stats — total runs, success rate, active workflows, avg response time |
| **Workflow Manager** | View, toggle, and manage 6 pre-built automation workflows |
| **Prompt Tester** | Test prompts against Claude in real time with 5 built-in templates |
| **Run Logs** | Full execution history with status, tokens, and duration |
| **Documentation** | API reference and n8n integration guide |
| **Demo Mode** | Works without an API key — great for client demos |

### Built-in Automation Templates

- 📧 **Email Auto-Responder** — Reads emails, drafts intelligent replies
- 🎯 **Lead Qualifier** — Scores CRM leads, returns JSON with score + next action
- 📄 **Document Summarizer** — Extracts key insights and action items
- ✍️ **Content Generator** — Creates social posts and marketing copy
- 🎧 **Support Classifier** — Routes tickets by urgency and category

---

## 🚀 Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/claude-automation-studio.git
cd claude-automation-studio
open index.html
```

No npm, no build process. Just open `index.html` in your browser.

### Using the Prompt Tester

1. Open the **Prompt Tester** panel in the sidebar
2. Load a template from the dropdown (or write your own)
3. Click **Run** — works in demo mode without an API key
4. Add your real API key via **Settings → API Keys** to run live

---

## 🏗️ Architecture

```
User Action
    ↓
Dashboard UI (HTML/CSS/JS)
    ↓
Prompt Tester (system + user prompt)
    ↓
Anthropic API (claude-sonnet-4-20250514)
    ↓
Formatted output → Run log entry → Stats update
```

### How It Integrates With Real Tools

In production, each workflow card represents a real automation:

```
n8n Trigger (Gmail / webhook / schedule)
      ↓
HTTP Request Node → Anthropic API
      ↓
Claude processes input (email, lead data, document)
      ↓
n8n routes output → Slack / GHL / Gmail / Database
```

---

## 📁 Project Structure

```
claude-automation-studio/
├── index.html    # Complete app: HTML + CSS + JavaScript
└── README.md     # This file
```

Single-file architecture for maximum portability.

---

## 🔧 Customization

### Adding a Workflow
In `index.html`, add a new card to the `workflows-grid`:
```html
<div class="workflow-card blue">
  <div class="wf-header">
    <div class="wf-icon blue">🔔</div>
    <span class="wf-badge active">Active</span>
  </div>
  <div class="wf-name">My New Workflow</div>
  <div class="wf-desc">Description of what this workflow does.</div>
  <div class="wf-footer">
    <div class="wf-runs"><strong>0</strong> runs today</div>
    <div class="wf-toggle on"></div>
  </div>
</div>
```

### Adding a Prompt Template
In the `templates` object inside the `<script>` tag:
```javascript
mytemplate: {
  system: `You are an expert at...`,
  user: `Sample input for testing...`
}
```

### Connecting to Real n8n
Replace the demo fetch with a call to your n8n webhook:
```javascript
const response = await fetch('https://your-n8n-instance.com/webhook/claude', {
  method: 'POST',
  body: JSON.stringify({ prompt: userInput })
});
```

---

## 🛡️ API Key Security

- Entered via password input — hidden on screen
- Stored only in a JavaScript variable (memory only)
- Sent exclusively to `api.anthropic.com`
- Never logged, stored, or sent to any third party
- For production: route through a backend to keep the key server-side

---

## 🤝 Real-World Use Cases

This dashboard demonstrates the core patterns used in real Claude automation projects:

1. **Agency client dashboards** — Show clients their automation metrics
2. **Internal ops tools** — Let non-technical teams run Claude workflows
3. **Prompt management** — Test and iterate on prompts before deploying
4. **Workflow monitoring** — Track success rates and catch failures early

---

## 📚 Tech Stack

- **Vanilla JS** — No framework dependencies
- **Fetch API** — Direct Anthropic API calls
- **CSS Custom Properties** — Consistent theming
- **Google Fonts** — Inter + JetBrains Mono

---

## 📄 License

MIT — use freely for personal or commercial projects.
