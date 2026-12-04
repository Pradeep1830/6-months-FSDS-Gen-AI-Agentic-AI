# Generative AI Chatbot (LLM + RAG)

A beginner-friendly portfolio project built with **Python, Streamlit, LangChain, OpenAI, and Hugging Face embeddings**.

## Features

- Chat interface built with Streamlit
- OpenAI-powered conversational responses
- Upload PDF and TXT documents
- RAG pipeline: text extraction → chunking → embeddings → FAISS similarity search → LLM response
- Source filename/page labels for retrieved document passages
- Short conversation history
- Adjustable model and response creativity

## Architecture

```text
User question
     |
     v
Streamlit chat UI
     |
     v
Is a document knowledge base available?
     |
  Yes|                         No
     v                          |
Hugging Face embeddings         |
     |                          |
FAISS similarity search         |
     |                          |
Relevant text chunks            |
     |                          |
     +------------+-------------+
                  |
                  v
       System prompt + chat history
                  |
                  v
            OpenAI LLM
                  |
                  v
       Answer shown in Streamlit
```

## 1. Requirements

- Python 3.10 or 3.11 recommended
- VS Code
- Internet connection for installing packages, downloading the embedding model, and calling OpenAI
- OpenAI API key with API access and billing/credits as required by your account

## 2. Setup on Windows (PowerShell)

Open this folder in VS Code, then run:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, use Command Prompt instead:

```bat
.venv\Scripts\activate.bat
```

Or run the environment's Python directly without activation:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 3. Add your API key

Copy `.env.example` to a new file named `.env` and replace the placeholder:

```text
OPENAI_API_KEY=your_actual_key
```

Never upload `.env` to GitHub. The `.gitignore` file excludes it.

You can also paste the key into the password field in the app's sidebar.

## 4. Run the application

```powershell
streamlit run app.py
```

Streamlit will show a local URL, usually `http://localhost:8501`.

## 5. Test the chatbot

1. Ask a general question, such as: `Explain machine learning in simple terms.`
2. Upload a text-based PDF or TXT file in the sidebar.
3. Click **Process documents**.
4. Ask a question whose answer is in the uploaded file.
5. Check the retrieved source labels below the answer.

Scanned/image-only PDFs may not contain extractable text. Run OCR on those files before uploading.

## How the RAG pipeline works

1. **Document loading:** extracts text from PDF/TXT files.
2. **Chunking:** splits long text into overlapping pieces so retrieval can find focused passages.
3. **Embeddings:** Hugging Face's `all-MiniLM-L6-v2` converts each chunk into a numerical vector.
4. **Vector database:** FAISS stores vectors and performs similarity search.
5. **Retrieval:** the app finds the four most relevant chunks for a question.
6. **Generation:** the retrieved context and conversation history are sent to the OpenAI chat model.
7. **Response:** Streamlit displays the generated answer and the retrieved source labels.

## Important limitations

- This is a local learning/demo application, not a production service.
- The vector index is held in session memory and is rebuilt after a new session or app restart.
- The app currently accepts PDF and TXT, not Word documents.
- Similarity search can retrieve imperfect passages; validate answers against the original file.
- OpenAI API usage may incur charges. Check current pricing and usage limits before testing.
- Do not upload confidential or sensitive documents.

## Interview explanation (practice this)

"I built a Generative AI chatbot using Python and Streamlit. I integrated an OpenAI large language model through LangChain to generate responses. I also implemented a basic RAG pipeline for document question answering. First, I extract text from PDF or TXT files and split it into overlapping chunks. Then I generate embeddings using a Hugging Face sentence-transformer model and store them in FAISS. When a user asks a question, the application retrieves the most relevant chunks using similarity search and passes them as context to the LLM. This helps the chatbot answer questions grounded in the uploaded documents rather than relying only on the model's general knowledge."

## Resume accuracy

Only describe features you have personally run and tested. Do not claim a measured engagement increase (such as 30%) unless you have real user-testing data that supports it. You can say that the app was built to provide more context-aware answers, then measure engagement separately if needed.
