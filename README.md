# N8N Automation Workflows

A collection of production-ready N8N workflow templates for marketing automation, content generation, and CRM management.

## Workflows

### 1. Automated Google Ads Audit
Comprehensive Google Ads account analysis with automated scoring. Pulls campaign data, evaluates performance metrics, and generates a structured audit report.

- **APIs:** Google Ads API (OAuth 2.0)
- **Output:** Detailed audit report with scoring and recommendations

### 2. Blog Automation (Full Agentic)
AI-powered blog content generation pipeline. Uses an agentic workflow with web research, content planning, and automated writing.

- **APIs:** OpenAI GPT, Brave Search API
- **Features:** Chat interface, research-backed content, automated drafting

### 3. Blog to Social Media Publisher
Scheduled publishing of approved blog posts to social media platforms. Runs daily to check for new approved content and distributes across channels.

- **APIs:** GoHighLevel API, WordPress REST API
- **Features:** Approval workflow, scheduled publishing, multi-platform distribution

### 4. GoHighLevel Contact Management Agent
AI-powered CRM agent for managing contacts, conversations, and opportunities in GoHighLevel. Handles contact lookup, creation, and conversation management via natural language.

- **APIs:** GoHighLevel API (v2)
- **Features:** Contact CRUD, conversation management, opportunity tracking, embedded setup guide

## Tech Stack

- **Platform:** [N8N](https://n8n.io) (workflow automation)
- **AI:** OpenAI GPT
- **Search:** Brave Search API
- **CRM:** GoHighLevel API v2
- **Ads:** Google Ads API
- **CMS:** WordPress REST API

## Installation

1. Import any `.json` file into your N8N instance via **Settings > Import Workflow**
2. Configure the required credentials for each workflow (Google Ads OAuth, OpenAI API key, etc.)
3. Activate the workflow

## Usage

Each workflow is self-contained in a single JSON file. Import only the ones you need:

```
Automated Google Ads audit workflow.json    # Ads performance analysis
Blog Automation - full agentic.json         # AI content generation
Blog to Social Media - Publish Approved.json # Social media scheduling
GoHighLevel Contact Management Agent.json   # CRM automation
```

## License

MIT License
