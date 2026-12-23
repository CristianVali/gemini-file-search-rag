# Mini RAG with Gemini File Search (Google Colab)

A lightweight, serverless Retrieval-Augmented Generation (RAG) notebook built in Python using the official **Google GenAI SDK** and **Gemini File Search API**.

Upload any PDF document directly in Google Colab, index it automatically in the cloud, and chat with your document using conversational memory.

## Features

* **Managed RAG Pipeline:** Automatic document parsing, chunking, and vector embeddings handled via `file_search_stores`.
* **Conversational Memory:** Multi-turn Q&A session (`client.chats.create`) that remembers context from previous questions.
* **Clean Formatting:** Renders structured Markdown responses (lists, bold text, temperatures) directly in Colab.
* **Safe & Self-Cleaning:** Uses Colab Secrets for API key security and deletes the vector store at the end of the session to free up storage.

## Tech Stack

* **Language:** Python 3
* **Environment:** Google Colab
* **AI Model:** `gemini-3.5-flash-lite`
* **SDK:** `google-genai`

## How to Run

1. Click the **"Open in Colab"** badge at the top of `mini_rag_gemini.ipynb`.
2. Get a free API key from **Google AI Studio** (`https://google.com`).
3. In Google Colab, open the **Secrets (🔑)** tab on the left panel and add a new secret named `GEMINI_API_KEY` with your API key.
4. Run the cells in order, upload your PDF when prompted, and start asking questions in the interactive loop (press `Enter` on an empty line to exit).
