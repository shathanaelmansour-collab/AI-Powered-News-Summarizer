# AI-Powered News Summarizer

An agentic news retrieval, summarization, and email automation workflow built with n8n, Google Gemini, NewsAPI, and Gmail.

## Overview

Users can request news in natural language. The AI agent interprets the request, selects relevant search parameters, retrieves articles through NewsAPI, and generates a concise summary. Gmail is available as a tool to deliver the summary to a user-specified recipient.

## Workflow Architecture

![n8n workflow](workflow.webp)

## Features

- Natural language interaction through an n8n Chat Trigger
- AI-driven tool selection using Google Gemini
- Dynamic news category, search keywords, and article count using `$fromAI()`
- News retrieval through an HTTP Request tool connected to NewsAPI
- AI-generated news summaries
- Conversation context using Simple Memory
- Gmail integration for email delivery

## Technologies

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Google Gemini | Language model and reasoning |
| NewsAPI | News retrieval |
| REST API / HTTP | External data integration |
| Simple Memory | Conversation context |
| Gmail | Email delivery |

## Example Requests

- Give me the latest five technology news articles.
- Summarize ten articles about artificial intelligence.
- Email the summary to example@example.com.

These are illustrative requests, not recorded test results.

## Setup

1. Import the exported workflow JSON into n8n.
2. Configure your Google Gemini credentials.
3. Configure your NewsAPI key in the HTTP Request tool.
4. Connect your Gmail account using the appropriate credentials.
5. Verify the dynamic parameters and agent instructions.
6. Open the chat and test news retrieval and summarization.
7. Confirm the recipient and email content before testing email delivery.

Never commit API keys, OAuth tokens, or personal email addresses to a public repository.

## Project Status

The workflow screenshot shows a successful NewsAPI tool execution. Email delivery is configured as a tool but is not demonstrated by the screenshot. End-to-end email delivery should be verified separately.
