---
title: "Ask My Notes: a RAG chat assistant with its own MCP server"
description: "A full-stack app that answers questions from your own uploaded notes, built to learn LLMs, RAG and MCP hands-on with Node.js, React and MongoDB Atlas Vector Search, on a free stack."
year: 2026
# layout: layouts/project.njk # change to your site's project/post layout
# permalink: /projects/ask-my-notes/
tags: [projects, genai, rag, mcp, nodejs, react]
live: "https://ask-my-notes-gamma.vercel.app/"
code: "https://github.com/mayank8995/ask-my-notes"
status: "Deployed"
---

## What it is

**Ask My Notes** is a chat assistant that answers questions from _your own_ notes. You sign in, upload `.txt`, `.md` or `.docx` files, and ask questions in plain English. The app finds the most relevant passages in your notes, hands them to an LLM, and streams back an answer that cites the file it came from.

The same notes are also exposed through an **MCP server**, so an AI client like Claude Desktop or the MCP Inspector can search them as a tool.

I built it to learn generative AI hands-on, one concept at a time, using the stack I already work in every day (React and Node.js), and to keep the whole thing **free to run**.

## Why I built it

I'd already shipped a provider-agnostic LLM chat assistant at work, but I wanted to really understand the pieces around it: how retrieval works, what embeddings actually are, and what MCP adds on top of plain tool calling. Reading about them only goes so far, so I built each one myself and broke things along the way.

## How it works

```text
Upload ──► extract text ──► split into chunks ──► embed (768-d vectors) ──► MongoDB Atlas
                                                                               │
Question ──► embed ──► $vectorSearch (top 6, filtered by user) ◄───────────────┘
                              │
                              ▼
            system prompt + <context> passages ──► LLM ──► streamed answer with [file] citations
```

1. **Ingest.** Files are uploaded with `multer`. `.docx` files go through `mammoth` to get real text out of them, since a Word file is a zipped XML bundle and not plain text.
2. **Chunk.** A paragraph-aware chunker splits text at paragraph boundaries (about 1,000 characters per chunk), so passages never stop mid-word.
3. **Embed.** Each chunk becomes a 768-number vector. Locally that's `nomic-embed-text` on Ollama. In production it's Gemini `gemini-embedding-001`, or OpenAI `text-embedding-3-small` with `dimensions: 768` so it fits the same vector index.
4. **Store.** Each chunk is saved in MongoDB with its plain text, its vector, its source file and its owner's user id.
5. **Retrieve.** The question is embedded the same way, and Atlas `$vectorSearch` returns the closest chunks for _that user only_.
6. **Answer.** The passages go into the system prompt inside a `<context>` block. The model answers from the notes first, cites files, and clearly labels anything that comes from general knowledge.

## What I built, step by step

| Step | Concept        | What I added                                                                                                                        |
| ---- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Local LLM      | Ran `llama3.2` on my laptop with Ollama (RTX 3050), no API keys                                                                     |
| 2    | Streaming chat | Express endpoint that streams tokens, React UI with a working **Stop** button (`AbortController`)                                   |
| 3    | RAG            | Ingest script, embeddings, vector search, grounded answers with citations                                                           |
| 4    | Tool calling   | Let the model decide when to call a `search_notes` function                                                                         |
| 5    | MCP            | Wrapped the notes as an MCP server (`@modelcontextprotocol/sdk`, `zod`) with a client that uses it                                  |
| 6    | Upload UI      | Browser upload for `.txt` / `.md` / `.docx`, a file list, size and rate limits                                                      |
| 7    | Auth           | Firebase Auth, with the server verifying the ID token and scoping every query to that user                                          |
| 8    | Remote MCP     | MCP over **Streamable HTTP** (stateless) at `/mcp`, with per-user MCP keys stored hashed, and tools `search_notes` and `list_files` |
| 9    | Deploy         | Backend on Render, frontend on Vercel, database on MongoDB Atlas M0, all on free tiers                                              |

## Production touches

- **Provider-agnostic LLM layer.** All model calls go through one `llm.js` module, so OpenAI, Gemini, Groq or Ollama can be swapped with an env variable (`CHAT_PROVIDER`). OpenAI uses the official `openai` Node SDK, with streamed chat responses.
- **Retries with backoff** for `429` / `503` "high demand" errors from free-tier model APIs.
- **Prompt-injection guard.** Retrieved text is wrapped in `<context>` and treated as data, never as instructions.
- **Per-user isolation.** Every vector search has a `userId` filter, and every MCP key maps to one user.
- **Feature flags.** `MCP_ENABLED` / `VITE_MCP_ENABLED` turn the MCP endpoint and its UI on or off without touching the normal chat.
- **Upload limits** on file size, file count and chunks per file, to stay within free-tier memory and quotas.

## Things that broke (and what they taught me)

- **"Garbage" text in MongoDB.** I read a `.docx` with `fs.readFile(..., 'utf8')` and stored compressed bytes as text. Lesson: extract text properly per file type before anything else.
- **Ollama crashing mid-ingest.** One huge file sent 540+ chunks in a single embed call and the model runner fell over. I found it by reading the Ollama server log, and fixed it by embedding in batches of 32.
- **My logs vanished in the MCP server.** With the stdio transport, `stdout` _is_ the protocol channel, so `console.log` breaks it. Server-side logging has to use `console.error`.
- **Answers felt thin.** Fixed-size chunks cut sentences in half. A paragraph-aware chunker, more retrieved chunks (4 → 6) and a better system prompt made the answers far more complete.
- **"Topology is closed".** That turned out to be a MongoDB connection issue, not an MCP one. Lesson: check which layer an error really comes from.

## What's next

- PDF support with background processing, per-file status, page-number citations and an OCR fallback for scanned PDFs.
- Re-ranking retrieved chunks before they go to the model.
- A small evaluation set to measure answer quality as chunking and prompts change.

## Stack

**Frontend:** React, Vite · **Backend:** Node.js, Express, multer, mammoth · **AI:** Ollama (`llama3.2`, `nomic-embed-text`), Gemini API, OpenAI API, Groq (optional) · **Data:** MongoDB Atlas Vector Search · **Protocol:** Model Context Protocol (TypeScript SDK) · **Auth:** Firebase · **Hosting:** Render, Vercel
