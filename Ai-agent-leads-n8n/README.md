# AI Lead Qualification Agent

An intelligent automation system that processes, qualifies, and routes sales leads using n8n and AI.

## 🎯 Project Overview

This agent operates in three phases:
- **Perceive**: Webhook receives lead data
- **Reason**: AI analyzes and scores leads
- **Act**: Automated routing based on priority

## 🏗️ Architecture

```
Webhook → AI Analysis → Conditional Routing → Actions
   ↓           ↓              ↓              ↓
Lead Data → Scoring → High/Med/Low → CRM/Slack/Email
```

## 📁 Project Structure

```
├── workflows/
│   └── lead-qualification-workflow.json
├── prompts/
│   └── ai-analysis-prompt.txt
├── documentation/
│   ├── setup-guide.md
│   └── testing-guide.md
├── assets/
│   └── workflow-screenshots/
└── deliverables/
    ├── video-walkthrough.md
    └── google-sheets-link.txt
```

## 🚀 Quick Start

1. Import workflow into n8n
2. Configure API credentials
3. Test with sample payload
4. Monitor results in Google Sheets and Slack

## 📊 Success Metrics

- Lead processing time: < 30 seconds
- AI accuracy: > 95% correct classifications
- Zero manual intervention required