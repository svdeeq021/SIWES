# Week 2 
This week has been filled with lots of new stuff. I started learning how to create voice agents 
using n8n and as suprising as it is it is becoming something that actually is intresting. I have covered 30% 
of the course so far and there is more to come. So far i have been learning the basics of n8n and i have been 
building basic and simple automations. I have created a chatbot on both websites and telegram. I have been making 
automations that involve integrations like google sheets, OpenAI, Telegram, MarketStock, Google Gemini, OpenRouter, 
ElevenLabs and many more. Then I shall attach images of ome integrations i have built and elaborations on what it does 
to show how far i have come in this week.
20th July 2026
Multi-Agent Workflow Automation Suite (n8n & LangChain)
A comprehensive collection of production-ready n8n automation workflows leveraging LangChain AI Agents, Large Language Models (LLMs), and third-party APIs. This suite demonstrates automated market tracking, multi-channel messaging integrations (Slack, Telegram), and smart email handling.
Technical Overview
•	Workflow Orchestration Engine: n8n 
•	AI Architecture: LangChain Agents (@n8n/n8n-nodes-langchain.agent) 
•	LLM Providers: OpenAI (gpt-5-mini, gpt-4.1-mini), Google Gemini 
•	Tool Integrations: Google Sheets API, Gmail API, Marketstack API, Slack API, Telegram Bot API 
Workflow Summaries
Workflow Name	Trigger Type	AI Model	Primary Tools & Integrations
FirstIntegration	Chat Trigger 	OpenAI (gpt-5-mini) 	Google Sheets (Read/Update), Marketstack API 
StockAgent	Chat Trigger 	OpenAI (gpt-4.1-mini) 	Marketstack API, Window Buffer Memory 
EmailAssistant	Chat Trigger 	OpenAI (gpt-5-mini) 	Gmail API (Fetch & Drafts), Window Memory 
SlackIntegration	Slack (app_mention) 	Google Gemini 	Date & Time Tool, Slack Channel Bot 
Telegram	Telegram (message) 	OpenAI (gpt-5-mini) 	Date & Time Tool, Telegram Bot API 
Detailed Architecture & Workflows
1. Portfolio & Stock Manager (FirstIntegration)
An autonomous LangChain agent capable of dynamically reading investment portfolio data, looking up real-time stock prices, and writing updated asset valuations back into a database spreadsheet. 
•	Trigger: Native n8n Chat Interface (@n8n/n8n-nodes-langchain.chatTrigger) 
•	Execution Flow:
1.	Receives portfolio queries via chat trigger. 
2.	Queries Google Sheets (Portfolio) to fetch initial position records. 
3.	Uses Marketstack API to fetch end-of-day stock price market data dynamically based on the ticker extracted by the model. 
4.	Updates the target Google Sheets database row matching the stock ticker with current pricing info. 
•	State Management: memoryBufferWindow maintains chat context across execution steps. 
2. Standalone Stock Analyst Agent (StockAgent)
A lightweight, dedicated market intelligence agent built to retrieve price history and stock market metrics fast without persistence constraints. 
•	Trigger: Chat Trigger 
•	Model: OpenAI gpt-4.1-mini
•	Tools:
o	Marketstack API tool configured with parameter overrides ($fromAI('Ticker', ...)). 
o	Memory Buffer Window for conversational continuity. 
3. Smart Inbox Assistant (EmailAssistant)
An AI tool designed to read recent incoming correspondence and automatically generate email responses directly into Gmail draft queues for human approval. 
•	Trigger: Chat Trigger 
•	Capabilities:
o	Email Search: Reads emails received within the last 24 hours ($now.minus(1, 'day')) using the Gmail API tool. 
o	Draft Creation: Formulates responses and builds structured email drafts using dynamic prompt parameters. 
4. Slack Workspace Bot (SlackIntegration)
A channel assistant hooked up to Slack events that dynamically answers team queries, extracts current time metrics, and posts structured output back to the discussion channel. 
•	Trigger: Slack App Mention (app_mention event) 
•	Model: Google Gemini Chat Model (@n8n/n8n-nodes-langchain.lmChatGoogleGemini) 
•	Tools Used:
o	dateTimeTool (for context-aware date/time calculations) 
o	Slack API (Posts response output back into target channel C0BKAJ1H257) 
5. Telegram Automated Assistant (Telegram)
An interactive messaging agent designed to handle inbound messages from Telegram users, parse parameters, and provide contextually accurate assistance. 
•	Trigger: Telegram Bot Trigger (message updates) 
•	Model: OpenAI gpt-5-mini
•	Tools: dateTimeTool, Telegram API (Outbound messaging node configured). 
Setup & Deployment Instructions
Prerequisites
•	Self-hosted or Cloud-hosted n8n instance (v1.x+). 
•	Valid API credentials configured in n8n for:
o	OpenAI API & Google Gemini API
o	Google OAuth2 (Sheets and Gmail access) 
o	Slack Bot Token / App Credentials
o	Telegram Bot Token (via @BotFather) 
o	Marketstack API Key
Installation
1.	Clone this repository:
Bash
git clone https://github.com/your-username/n8n-ai-workflows.git
cd n8n-ai-workflows
2.	Open your n8n dashboard.
3.	Select Workflows > Import from File and select any of the .json files in the repository.
4.	Update the Credentials settings inside each imported node to link your local system keys.
5.	Toggle the workflow state from Inactive to Active.


