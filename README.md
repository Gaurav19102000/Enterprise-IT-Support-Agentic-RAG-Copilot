Enterprise IT Support Copilot
An AI-powered IT support assistant that helps employees find answers
from internal company documents. It uses retrieval-augmented generation
(RAG) and an agent workflow to decide when to use the internal knowledge
base, when to search the web, and when there is not enough information
to answer confidently.

The project is built with FastAPI, LangGraph, Groq, Pinecone, Hugging
Face embeddings, and a lightweight HTML/CSS/JavaScript frontend.
Overview
In many organizations, employees need help with common IT issues such as
VPN access, password resets, MFA, software installation, and laptop
troubleshooting. The relevant information is often spread across
multiple documents, making it difficult to find the right instructions
quickly.

This application provides a single place to ask IT-related questions. It
searches the company's internal documents first and uses web search only
when the internal information is not sufficient.

The example knowledge base represents a fictional company, NovaRetail.
Its documents are sample IT policies and support guides, not real
company records.
Features
- Internal knowledge search: Retrieves relevant information from
  documents stored in Pinecone.
- Evidence checking: Evaluates retrieved content before using it
  to generate an answer.
- Web search fallback: Uses Tavily when the internal knowledge
  base does not provide enough information.
- Query refinement: Rewrites a question and retries retrieval when
  the available evidence is weak.
- Direct responses: Handles greetings and simple conversation
  without running the full retrieval workflow.
- Source and workflow trace: Returns information about the source
  used and the steps taken to produce an answer.
- Document ingestion: Allows an authorized user to upload
  supported documents and add their content to the knowledge base.
- REST API: Exposes chat, health-check, and document-ingestion
  endpoints through FastAPI.
How It Works
When a user submits a question, the application follows this general
process:
1. LangGraph determines whether the message needs an IT knowledge
   search or a direct response.
2. For an IT question, the system searches the private Pinecone
   knowledge base.
3. The retrieved content is checked for relevance and usefulness.
4. If the internal evidence is sufficient, the answer is generated
   using that information.
5. If the evidence is insufficient, the system can search the web using
   Tavily and evaluate those results.
6. If the evidence is still weak, the question can be rewritten and
   retrieval retried, subject to the workflow's retry limit.
7. The API returns the answer along with source information and a
   workflow trace.
The aim is to answer from relevant evidence rather than generate a
response from an unsupported guess.
Architecture
User
 |
 v
HTML / CSS / JavaScript frontend
 |
 v
FastAPI
 |
 v
LangGraph workflow
 |                    |
 v                    v
Pinecone            Tavily
(private docs)      (web search)
 |                    |
 +---------+----------+
           |
           v
      Groq LLM
           |
           v
  Answer and workflow trace
Technology Stack
  Component               Technology              Role
  Backend API             FastAPI                 Handles chat, health
checks, and document
uploads

  Agent workflow          LangGraph               Manages routing,
retrieval, evidence
evaluation, and retries

  Language model          Groq                    Supports routing,
grading, query
rewriting, and answer
generation

  Embeddings              Hugging Face            Converts document text
all-MiniLM-L6-v2      and questions into
vectors

  Vector database         Pinecone                Stores and retrieves
document embeddings

  Web search              Tavily                  Provides external
information when
internal evidence is
insufficient

  Frontend                HTML, CSS, JavaScript   Provides the chat
interface

  Audit storage           SQLite                  Stores basic query and
workflow audit
information