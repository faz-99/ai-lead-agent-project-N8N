# Setup Guide - AI Lead Qualification Agent

## 🔧 Prerequisites

- n8n instance (cloud or self-hosted)
- OpenAI API key
- Google Sheets access
- Slack workspace (optional)
- SMTP email credentials

## 📋 Step-by-Step Setup

### 1. Import Workflow
```bash
# In n8n interface:
# 1. Go to Workflows
# 2. Click "Import from File"
# 3. Upload: workflows/lead-qualification-workflow.json
```

### 2. Configure Credentials

#### OpenAI API
```
Credential Type: OpenAI
API Key: sk-your-openai-api-key
```

#### Google Sheets
```
Credential Type: Google Sheets OAuth2 API
Follow OAuth flow to connect your Google account
```

#### Slack (Optional)
```
Credential Type: Slack API
Bot Token: xoxb-your-slack-bot-token
```

#### SMTP Email
```
Credential Type: SMTP
Host: smtp.gmail.com (or your provider)
Port: 587
User: your-email@domain.com
Password: your-app-password
```

### 3. Create Google Sheet CRM

1. Create new Google Sheet: "Lead Qualification CRM"
2. Add headers in row 1:
   ```
   Timestamp | Full Name | Email | Company | Budget | Priority | Score | Category | Summary
   ```
3. Copy the Sheet ID from URL
4. Update workflow node "Add to CRM" with your Sheet ID

### 4. Test Webhook

1. Activate workflow in n8n
2. Copy webhook URL from "Lead Webhook" node
3. Test with sample payload (see testing-guide.md)

## 🔐 Security Considerations

- Use environment variables for API keys
- Implement webhook authentication if needed
- Set up proper IAM roles for Google Sheets
- Use app passwords for email authentication

## 📊 Monitoring

- Check n8n execution logs
- Monitor Google Sheets for new entries
- Verify Slack notifications
- Test email delivery