# 📧 Smart Email Agent

An AI-powered email classification and auto-reply agent built with Claude API. Automatically analyzes incoming emails, classifies them by category and priority, detects sentiment, and generates professional reply suggestions.

## ✨ Features

- **Smart Classification** — Categorizes emails into: `urgent`, `work`, `newsletter`, `spam`, `personal`, `finance`
- **Priority Scoring** — Assigns 1–5 priority score based on content analysis
- **Sentiment Detection** — Identifies email tone: positive / neutral / negative
- **Auto Reply Generation** — Suggests context-aware professional replies
- **Action Item Extraction** — Pulls out tasks and follow-ups automatically
- **Batch Processing** — Process entire inboxes from JSON input
- **Interactive CLI** — Real-time processing in terminal

## 🚀 Quick Start

### 1. Clone the repo
```bash
git clone https://github.com/yourusername/smart-email-agent.git
cd smart-email-agent
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up API key
```bash
cp .env.example .env
# Edit .env and add your Anthropic API key
```

### 4. Run demo
```bash
python agent.py --demo
```

### 5. Interactive mode
```bash
python agent.py
```

## 📖 Usage

### Interactive CLI
```
agent> process          # Analyze a single email
agent> batch            # Process a JSON file of emails
agent> stats            # Show session statistics
agent> quit             # Exit
```

### Batch Processing

Prepare a JSON file (see `sample_emails.json` for format):
```json
[
  {
    "subject": "Meeting tomorrow",
    "sender": "boss@company.com",
    "body": "Can we move our 3pm to 4pm?"
  }
]
```

Then run:
```
agent> batch
Path: sample_emails.json
```

Results are saved to `batch_results.json`.

### Python API
```python
from agent import EmailAgent

agent = EmailAgent()
result = agent.process_email(
    subject="Project deadline moved",
    sender="pm@company.com",
    body="The client pushed the deadline to next Friday. Please update your tasks."
)

print(result["category"])        # "work"
print(result["priority"])        # 4
print(result["suggested_reply"]) # "Thank you for the update..."
```

## 📊 Output Format
```json
{
  "category": "urgent",
  "sentiment": "negative",
  "priority": 5,
  "summary": "Production server is down and needs immediate attention",
  "needs_reply": true,
  "suggested_reply": "I'm on it. Checking the server logs now and will provide an update within 15 minutes.",
  "action_items": ["Check server logs", "Notify team", "Update status page"]
}
```

## 🛠 Tech Stack

- **Python 3.10+**
- **Anthropic Claude API** (claude-opus-4-5)
- **Multi-turn conversation** for context-aware processing

## 📁 Project Structure
```
smart-email-agent/
├── agent.py              # Main agent logic
├── sample_emails.json    # Sample input for batch mode
├── requirements.txt      # Python dependencies
├── .env.example          # Environment variable template
└── README.md
```

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `ANTHROPIC_API_KEY` | Your Anthropic API key ([get one here](https://console.anthropic.com)) |

## 📄 License

MIT License — feel free to use, modify, and distribute.

---
