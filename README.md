AI PDF Chatbot & Agent

This project is an AI-powered chatbot that can ingest PDF documents, store embeddings in a vector database, and answer user queries with context-aware responses. It is built using LangChain and LangGraph for orchestration, Supabase for the vector store, and a Next.js frontend for a modern, real-time chat interface.

I built this as a customizable template for anyone who wants to create their own document Q&A assistant powered by LLMs.

Table of Contents

Features

Architecture Overview

Prerequisites

Installation

Environment Variables

Local Development

Usage

Deployment

Customization

Troubleshooting

Future Improvements

Features

📄 PDF Ingestion – Upload and parse PDF files, convert them into Document objects, and store embeddings in Supabase (or another vector store).

🔍 Contextual Retrieval – Retrieve relevant chunks from stored documents when answering user questions.

⚡ Streaming Responses – Get answers streamed in real-time to the chat UI.

🔗 LangGraph Orchestration – Clean state-machine-based workflow for ingestion and retrieval.

Architecture Overview

┌─────────────────────┐    1. Upload PDFs    ┌───────────────────────────┐
│Frontend (Next.js)   │ ────────────────────> │Backend (LangGraph)       │
│ - Chat UI + Upload  │                      │ - Ingestion Graph         │
└─────────────────────┘    2. Confirmation   │ - Vector embeddings       │
                                           (Supabase)

┌─────────────────────┐    3. Ask Questions  ┌───────────────────────────┐
│Frontend (Next.js)   │ ────────────────────> │Backend (LangGraph)       │
│ - Live Chat + SSE   │                      │ - Retrieval Graph         │
│ - Show Sources      │ <────────────────────┤ - LLM (OpenAI, etc.)      │
└─────────────────────┘ 4. Streamed Answers  └───────────────────────────┘


Supabase stores document embeddings for semantic search.

OpenAI (or other LLMs) powers natural language understanding & generation.

LangGraph organizes ingestion & retrieval as modular graphs.

Next.js provides the frontend chat + file upload interface.

Prerequisites

Node.js v18+ (v20 recommended)

Yarn (preferred) or npm

Supabase Project with:

SUPABASE_URL

SUPABASE_SERVICE_ROLE_KEY

documents table and match_documents function for similarity search

OpenAI API Key (or another LLM provider)

(Optional) LangSmith API Key for debugging & tracing

Installation

1. Clone the repository:
git clone https://github.com/<your-username>/ai-pdf-chatbot.git
cd ai-pdf-chatbot

2. Install dependencies:
yarn install

3. Copy .env.example files in both backend and frontend into .env and add your API keys.
cp frontend/.env.example frontend/.env
cp backend/.env.example backend/.env

Fill in your keys (.env files).

Environment Variables
Frontend (frontend/.env)
NEXT_PUBLIC_LANGGRAPH_API_URL=http://localhost:2024
LANGCHAIN_API_KEY=your-langsmith-key   # optional
LANGGRAPH_INGESTION_ASSISTANT_ID=ingestion_graph
LANGGRAPH_RETRIEVAL_ASSISTANT_ID=retrieval_graph

Backend (backend/.env)
OPENAI_API_KEY=your-openai-api-key
SUPABASE_URL=your-supabase-url
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key

Local Development
Start Backend
cd backend
yarn langgraph:dev


Runs LangGraph server on http://localhost:2024
.

Start Frontend
cd frontend
yarn dev


Runs Next.js app on http://localhost:3000
.

Usage

Visit http://localhost:3000
.

Upload PDFs through the chat interface.

Ask questions in natural language.

The chatbot retrieves relevant chunks and streams responses with citations.

Deployment

Backend: Deploy LangGraph on LangGraph Cloud or self-hosted.

Frontend: Deploy on Vercel, Netlify, or any Next.js-supported platform.

Update environment variables in your hosting environment.

Customization

Change prompts in src/retrieval_graph/prompts.ts.

Swap vector store (Supabase → Pinecone, Weaviate, etc.) in src/shared/configuration.ts.

Adjust retrieval depth (k) for precision/recall.

Extend UI to support persistent threads, authentication, or multiple users.

Troubleshooting

.env not loading? → Ensure .env exists in both backend & frontend.

Supabase errors? → Double-check table + function setup.

OpenAI errors? → Verify API key + quota.

Frontend/backend mismatch? → Confirm NEXT_PUBLIC_LANGGRAPH_API_URL points to correct backend.

Future Improvements

Support more file formats (Word, TXT, Markdown).

Add persistent conversation storage with authentication.

Experiment with local/opensource LLMs for offline mode.

Improve citation display in UI.

Acknowledgments

LangChain – for the core language model integration framework.

LangGraph – for the agentic graph orchestration.

Supabase – for providing a scalable vector database backend.

Next.js & React – for powering the modern frontend.

✍️ Prepared by me as part of my exploration into AI-powered document assistants using LangChain, LangGraph, and modern web frameworks.
