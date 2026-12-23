# Customer Service AI Agent

A chat agent built in n8n that looks up customer and order
information to answer questions.

Started from an n8n course exercise; the order data comes from
the course API.

## How it works
1. The user asks a question in the chat
2. The AI Agent decides which tool it needs
3. GetCustomers reads the customer data table
4. GetOrderData fetches order data from an API
5. The agent replies, using memory for follow-up questions

## Tools
n8n, Groq (openai/gpt-oss-20b), Data Tables, HTTP Request

## Setup
1. Import `customer-service-agent.json` into n8n
2. Add your Groq credential
3. Create a `customers` data table and select it in GetCustomers
4. Configure the order API URL and its authentication
   (the course API needs your own access details)

## Screenshot
![Workflow](workflow.png)

## Limitations
- Depends on a course API that others may not be able to access
- No user verification, so use sample data only
- Answers can be wrong