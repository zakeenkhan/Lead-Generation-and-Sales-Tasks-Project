# Lead Generation and Sales Tasks Automation N8N

![Main Workflow](Sale.JPG)

An intelligent N8N workflow automation system designed to streamline lead generation, qualification, and sales processes for Pakistani B2B software companies.

## 🎯 What This Project Does

This automated system finds potential business customers in Pakistan, scores how good they are, and handles the entire sales process automatically - from first email to meeting booking.

## 🚀 Main Features

- **Finds Companies Automatically**: Searches for B2B software companies in Pakistan
- **Smart Lead Scoring**: Rates leads from 0.0 to 1.0 based on quality
- **Personalized Emails**: Creates custom emails for each company using AI
- **Email Follow-up**: Tracks replies and sends follow-ups automatically
- **Meeting Booking**: Schedules calls in Google Calendar
- **Sales Intelligence**: Researches companies and creates meeting briefs
- **Team Notifications**: Sends updates via Slack and email
- **Data Storage**: Saves all information in Airtable

## 🔄 The Three Main Workflows

### 1. Finding & Scoring Leads

**What it does**: Automatically finds and scores potential customers

**How it works**:
1. **Schedule Trigger** → Starts every 20 seconds
2. **Find Company** → Searches for "B2B Software companies in pakistan contact and emails"
3. **Find Contact** → Extracts emails, phones, and company info
4. **Edit Contacts** → Organizes the data
5. **Lead Scoring AI** → Uses Google Gemini to score leads:
   - Has email: +0.3 points
   - Has phone: +0.2 points
   - Is CEO/decision maker: +0.2 points
   - Located in Pakistan: +0.4 points
   - B2B potential: +0.1 points
   - Complete data: +0.1 points
6. **Convert to JSON** → Organizes AI response
7. **Quality Check** → Only keeps leads with score 0.5 or higher
8. **Save to Airtable** → Stores good leads in database

**Lead Grades**:
- **Grade A** (0.80-1.0): HIGH priority
- **Grade B** (0.60-0.79): MEDIUM priority  
- **Grade C** (0.40-0.59): LOW priority
- **Grade D** (<0.40): DISCARD

### 2. Email & Follow-up System

**What it does**: Sends personalized emails and handles responses

**How it works**:
1. **Email AI Agent** → Creates custom emails using OpenAI GPT-4o-mini

![Email Generation](Email.JPG)

2. **Send Email** → Sends via Gmail

![Email Sending](Email_confirmation.JPG)

3. **Log Email** → Records sent emails in Airtable
4. **Wait 3 Seconds** → Brief pause
5. **Check Replies** → Looks for responses from last 3 days
6. **Handle Response**:
   - If reply → Book meeting in Google Calendar
   - No reply → Send follow-up email

**Email Features**:
- Custom content for each company
- Maximum 100 words
- Professional tone
- Simple call-to-action
- No generic templates

### 3. Meeting & Sales Intelligence

**What it does**: Manages meetings and provides sales research

**How it works**:
1. **Calendar Trigger** → Detects new meetings

![Google Calendar Integration](GoogleCalander.JPG)

2. **Get Meeting Details** → Extracts attendee info, time, description
3. **Research Company** → Uses Tavily to find company size, revenue, tech stack
4. **Create Meeting Brief** → AI generates 1-page summary:
   - Company overview
   - Technology they use
   - Key decision makers
   - Possible problems they face
   - Talking points
   - Questions to ask
5. **Update Calendar** → Adds brief to meeting description
6. **Slack Notification** → Alerts sales team

![Slack Notifications](slack.JPG)

7. **Send Confirmation** → Emails meeting details to prospect
8. **Wait for Meeting** → Pauses until meeting time
9. **Follow-up Email** → Sends thank-you email with next steps

## 🛠️ Technology Stack

### Core Platforms
- **N8N**: Workflow automation platform
- **Airtable**: Lead database and email tracking
- **Google Calendar**: Meeting scheduling
- **Gmail**: Email communication
- **Slack**: Team notifications

### AI Services
- **OpenAI GPT-4o-mini**: Email content generation
- **Google Gemini**: Lead qualification and briefing
- **Tavily API**: Web search and data enrichment

### Data Sources
- **Web Scraping**: Company information extraction
- **Email Parsing**: Response monitoring
- **Calendar Events**: Meeting scheduling

## 📊 Workflow Screenshots

### Lead Generation Interface
![Company Data](CompanyData.JPG)

### Email Automation
![Email Sending](Email.JPG)
![Email Confirmation](Email_confirmation.JPG)
![Email Data Storage](SaveEmaildata.JPG)

### Meeting Management
![Google Calendar Integration](GoogleCalander.JPG)

### Sales Notifications
![Slack Integration](slack.JPG)
![Sales Pipeline](Sale.JPG)

## 🎯 Business Impact

### Automation Benefits
- **Time Savings**: Reduces manual lead research by 90%
- **Scalability**: Processes hundreds of leads automatically
- **Consistency**: Standardized qualification criteria
- **Personalization**: AI-generated custom messaging
- **Response Time**: Instant follow-up and meeting scheduling

### Lead Quality Improvement
- **Targeted Focus**: Pakistan-specific B2B software companies
- **Intelligent Scoring**: Data-driven lead prioritization
- **Decision Maker Identification**: CEO/founder targeting
- **Pre-Call Intelligence**: Comprehensive prospect research

## 🔧 Setup Requirements

### API Credentials Needed
- Airtable Personal Access Token
- Google Calendar OAuth2
- Gmail OAuth2
- Slack OAuth2 API
- OpenAI API Key
- Google Gemini (PaLM) API
- Tavily API Key

### Airtable Tables
- **Table 3**: Lead storage (Company, Email, Phone, Score, Country, Grade, Action, Priority, qualified)
- **Table 4**: Email tracking (Email Sent, Email Subject, Email Body)

### Configuration Steps
1. Import the N8N workflow JSON file
2. Configure all API credentials
3. Set up Airtable bases and tables
4. Configure Gmail and Google Calendar
5. Set up Slack channel notifications
6. Test each workflow section
7. Activate the schedule trigger

## 📈 Performance Metrics

### Lead Processing
- **Frequency**: Every 20 seconds
- **Search Depth**: Advanced with 10 max results
- **Data Sources**: Excludes social media platforms
- **Quality Threshold**: 0.5 minimum score

### Email Campaigns
- **Personalization**: Company-specific content
- **Follow-up**: Automatic 3-day wait period
- **Tracking**: Complete email logging
- **Response Rate**: Monitored via Gmail

### Meeting Intelligence
- **Research Depth**: 5 results per company
- **Brief Length**: Maximum 500 words
- **Enrichment**: Company size, revenue, tech stack
- **Notification**: Real-time Slack alerts

## 🔍 Advanced Features

### AI-Powered Decision Making
- Lead qualification with reasoning
- Email content personalization
- Pre-call intelligence generation
- Follow-up strategy determination

### Multi-Channel Integration
- Email outreach and tracking
- Calendar management
- Team collaboration via Slack
- Centralized data storage

### Error Handling
- JSON parsing fallbacks
- Email validation
- Duplicate prevention
- Response timeout handling

## 🚀 Future Enhancements

- **CRM Integration**: Connect to Salesforce/HubSpot
- **Advanced Analytics**: Lead conversion tracking
- **A/B Testing**: Email performance optimization
- **Multi-Language Support**: Expand beyond English
- **Social Media Integration**: LinkedIn outreach automation

## 📞 Support

For questions about this automation workflow:
- Review the workflow connections in N8N
- Check Airtable table configurations
- Verify API credential setup
- Monitor execution logs for troubleshooting

---

**Created by**: Invogue Solution  
**Purpose**: Automated Lead Generation and Sales Pipeline Management  
**Target Market**: Pakistani B2B Software Companies  
**Last Updated**: 2026

