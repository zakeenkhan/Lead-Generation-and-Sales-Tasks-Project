# Lead Generation and Sales Tasks Automation N8N

![Main Workflow](Sale.JPG)

An intelligent N8N workflow automation system designed to streamline lead generation, qualification, and sales processes for Pakistani B2B software companies.

## 🎯 Project Overview

This automation system uses AI-powered lead generation and qualification to identify potential B2B software companies in Pakistan, score their quality, and automate the entire sales outreach process from initial contact to meeting scheduling and follow-up.

## 🚀 Key Features

- **Automated Lead Discovery**: Searches for B2B software companies in Pakistan using advanced web scraping
- **AI-Powered Lead Scoring**: Qualifies leads using intelligent scoring algorithms (0.0-1.0 scale)
- **Personalized Cold Email Outreach**: Generates customized emails using AI
- **Email Reply Tracking**: Monitors responses and handles follow-ups automatically
- **Meeting Scheduling**: Books calls directly in Google Calendar
- **Pre-Call Intelligence**: Enriches lead data and creates briefing documents
- **Multi-Channel Notifications**: Sends updates via Slack and email
- **Data Management**: Stores all lead information in Airtable

## 🔄 The Three Main Workflows

### 1. Lead Generation & Qualification Workflow

**Purpose**: Automatically discover and qualify potential leads

**Process Flow**:
1. **Schedule Trigger** → Runs every 20 seconds
2. **Find Company** → Uses Tavily API to search for "B2B Software companies in pakistan contact and emails"
3. **Find Contact** → Extracts emails, phone numbers, and company information using regex patterns
4. **Edit Contacts** → Structures the extracted data

![Lead Generation Process](CompanyData.JPG)

5. **Lead Scripting Agent** → Uses Google Gemini AI to score leads based on:
   - Email availability (+0.3 points)
   - Phone number (+0.2 points)
   - CEO/decision maker status (+0.2 points)
   - Pakistan location (+0.4 points)
   - B2B potential (+0.1 points)
   - Data completeness (+0.1 points)
6. **Convert into JSON** → Parses AI response into structured data
7. **Quality Check** → Filters leads with score ≥ 0.5
8. **Airtable Storage** → Saves qualified leads to database

![Lead Data Storage](SaveEmaildata.JPG)

**Lead Scoring System**:
- **Grade A** (0.80-1.0): HIGH priority, qualified
- **Grade B** (0.60-0.79): MEDIUM priority, qualified  
- **Grade C** (0.40-0.59): LOW priority, not qualified
- **Grade D** (<0.40): DISCARD priority

### 2. Email Outreach & Follow-up Workflow

**Purpose**: Automate personalized email campaigns and response handling

**Process Flow**:
1. **Cold Email AI Agent** → Creates personalized cold emails using OpenAI GPT-4o-mini

![Email Generation](Email.JPG)

2. **Send Email** → Delivers via Gmail

![Email Sending](Email_confirmation.JPG)

3. **Log Email** → Records sent emails in Airtable
4. **Wait Period** → Pauses for 3 seconds
5. **Check Replies** → Monitors Gmail for responses from last 3 days
6. **Response Analysis**:
   - If reply received → Book call in Google Calendar
   - No reply → Send follow-up email

**Email Personalization Features**:
- Company-specific messaging
- Maximum 100 words in body
- Professional formal tone
- Single soft call-to-action
- No generic templates

### 3. Meeting Management & Intelligence Workflow

**Purpose**: Handle scheduled meetings and provide sales intelligence

**Process Flow**:
1. **Google Calendar Trigger** → Detects new meeting events

![Google Calendar Integration](GoogleCalander.JPG)

2. **Extract Meeting Data** → Parses meeting details (attendees, time, description)
3. **Lead Enrichment** → Uses Tavily to research prospect's company size, revenue, tech stack
4. **Pre-Call Brief Generation** → AI creates 1-page briefing document including:
   - Company overview
   - Tech stack analysis
   - Key decision makers
   - Potential pain points
   - Recommended talking points
   - Questions to ask
5. **Update Calendar** → Adds brief to meeting description
6. **Slack Notification** → Alerts sales team with meeting details

![Slack Notifications](slack.JPG)

![Sales Pipeline](Sale.JPG)

7. **Confirmation Email** → Sends meeting confirmation to prospect
8. **Wait for Meeting** → Pauses until scheduled time
9. **Post-Call Follow-up** → Sends thank-you email with next steps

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

