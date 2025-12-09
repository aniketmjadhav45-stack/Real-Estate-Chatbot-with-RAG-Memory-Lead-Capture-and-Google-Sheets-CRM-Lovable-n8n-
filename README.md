# Real-Estate-Chatbot-with-RAG-Memory-Lead-Capture-and-Google-Sheets-CRM-Lovable-n8n-

📌 Overview

This workflow implements a complete AI-powered real estate assistant using:

Lovable AI → chatbot UI

n8n → automation, memory, RAG, lead routing

Google Sheets → CRM/Lead database

Google Generative AI (Gemini) → embeddings + chat model

The system supports:

Smart conversation flow

RAG-based property knowledge search

Persistent memory for users

Fully automated lead capture

Webhook-driven responses back to Lovable

📁 Workflow Architecture

The workflow contains three main modules:

1. Property Data RAG Pipeline (Top Section)

This module loads property data and prepares it for retrieval.

Nodes:

Load Property Data Trigger
Loads property text/data from any source (Google Docs, CSV, etc.)

Prepare Property Data
Cleans, formats, and structures the dataset.

Property Knowledge Base (Vector Store)
Stores embeddings for fast semantic search.

Document Loader → Text Splitter
Splits long property descriptions into chunks for Gold-quality RAG.

Google Embeddings
Converts text into embeddings using Gemini Embedding Model.

2. Chatbot Logic (Middle Section)

Handles incoming messages, memory, and AI reasoning.

Nodes:

Webhook (Start)
Receives new messages from Lovable Chatbot.

Workflow Configuration
Stores system prompts, agent settings, conversation rules.

Prepare Chat Input
Normalizes incoming text (sender, thread, metadata).

Check Greeting
Detects if message is a greeting → custom welcome message.

Main Chatbot (AI Model)
Powered by Google Gemini with:

Long-term memory

RAG knowledge injection

Lead-capture prompting

Context-aware replies

Google ChatGPT Memory Model
Stores user context for future conversation continuity.

Property Knowledge Base Search
Retrieves relevant property data for user queries.

Show Lead Form / Lead Parser
Detects when user shares:

Name

Phone

Email

Budget

Location

Property type

And formats it for CRM.

Respond to Webhook
Sends the AI reply back to your Lovable chatbot UI.

3. Lead Capture & CRM Automation (Bottom Right)
Nodes:

Append or Update Lead (Google Sheets)
Operation: appendOrUpdate

Checks if lead already exists (Match on: email)

Updates the row if yes

Creates a new row if new lead

Google Sheets → Lead Sheet
Stores structured leads:

name

email

phone

budget

location

requirements

timestamp

🔄 Conversation & Lead Flow Summary

User chats from Lovable → webhook triggers workflow

Workflow prepares prompt + memory

RAG fetches property data

AI replies naturally (greetings, queries, suggestions)

If user shares lead info → Lead Parser extracts data

Lead stored/updated in Google Sheet

Final answer is sent back to Lovable

📌 Key Features

Fully autonomous real estate assistant

RAG-powered property search

Persistent memory for returning users

Smart lead extraction + CRM sync

Webhook-based real-time chat response

No coding required → 100% visual automation
