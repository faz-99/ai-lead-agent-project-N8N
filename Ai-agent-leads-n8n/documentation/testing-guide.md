# Testing Guide - AI Lead Qualification Agent

## 🧪 Test Scenarios

### Test Case 1: High Priority Lead
```json
{
  "fullName": "Sarah Johnson",
  "email": "sarah.j@techstartup.com",
  "company": "TechStartup Inc",
  "budget": 35000,
  "projectDetails": "We need a complete e-commerce platform redesign with custom integrations. Our current Shopify store is underperforming and we want to migrate to a more robust solution with advanced analytics and personalization features."
}
```

**Expected Results:**
- Priority: High
- Added to Google Sheets CRM
- Slack notification sent
- Personalized email with senior partner follow-up

### Test Case 2: Medium Priority Lead
```json
{
  "fullName": "Mike Chen",
  "email": "mike@localrestaurant.com", 
  "company": "Local Restaurant Group",
  "budget": 12000,
  "projectDetails": "We want to update our restaurant website with online ordering capabilities and a fresh modern design that works well on mobile devices."
}
```

**Expected Results:**
- Priority: Medium
- Added to Google Sheets CRM
- Standard follow-up email sent
- No Slack notification

### Test Case 3: Low Priority Lead
```json
{
  "fullName": "John Smith",
  "email": "john@smallbiz.com",
  "company": "Small Local Business",
  "budget": 2500,
  "projectDetails": "Need a simple website, nothing fancy, just basic info about our business."
}
```

**Expected Results:**
- Priority: Low
- NOT added to CRM
- Polite disqualification email with resources
- No Slack notification

## 🔍 Testing Process

### 1. Manual Webhook Testing
```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "fullName": "Test User",
    "email": "test@example.com",
    "company": "Test Company",
    "budget": 25000,
    "projectDetails": "Test project for e-commerce redesign"
  }'
```

### 2. Validation Checklist

#### For Each Test:
- [ ] Webhook receives payload correctly
- [ ] AI analysis returns valid JSON
- [ ] Priority classification is accurate
- [ ] Conditional routing works properly
- [ ] Google Sheets entry created (High/Medium only)
- [ ] Slack notification sent (High only)
- [ ] Email response appropriate for priority level
- [ ] Webhook returns success response

#### AI Analysis Validation:
- [ ] Summary is concise and accurate
- [ ] Service category matches project details
- [ ] Qualification score is reasonable (1-10)
- [ ] Priority follows exact business rules
- [ ] Suggested response is professional and personalized

### 3. Performance Testing
- Test with multiple concurrent requests
- Verify average processing time < 30 seconds
- Check error handling for malformed payloads
- Validate retry logic for failed API calls

## 📈 Success Metrics

- **Processing Time**: < 30 seconds end-to-end
- **AI Accuracy**: > 95% correct priority classification
- **Reliability**: 99.9% successful webhook processing
- **Integration Success**: All downstream actions complete successfully