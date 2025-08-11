# LLaMA Text Summarizer

A simple AI project that uses the **LLaMA model** (via [Ollama](https://ollama.com)) to summarize text locally.  
It features:

- **FastAPI** backend for model interaction  
- **Streamlit** frontend for user interaction  
- **Local LLaMA model via Ollama** (privacy-friendly, runs offline)  
- **Git/GitHub** for version control and publishing  

##  Features

- Summarize text using a locally hosted LLaMA model  
- User-friendly web interface built with Streamlit  
- REST API backend for easy extension to other clients  
- Works entirely offline (after downloading the Ollama model)  

---

## Project Structure

text-summarizer-llama/
│
├── backend/
│ └── main.py # FastAPI backend
│
├── frontend/
│ └── app.py # Streamlit frontend
│
├── venv/ # Virtual environment (optional in repo)
│
├── requirements.txt # Python dependencies
└── README.md # Project documentation


---

## Setup Instructions

### 1 Clone the Repository


### 2 Create & Activate Virtual Environment

python -m venv venv

macOS/Linux:
source venv/bin/activate

Windows:
venv\Scripts\activate


### 3 Install Dependencies

pip install -r requirements.txt

Or if starting fresh:

pip install fastapi uvicorn streamlit requests python-multipart

### 4 Install & Run Ollama

1. **Download Ollama** → [https://ollama.com](https://ollama.com)  
2. Start Ollama service in the background:

ollama serve
3. Pull the **LLaMA 2** model:


---

## Running the App

### Start FastAPI Backend
uvicorn backend.main:app --reload

- API will run at: [**http://127.0.0.1:8000/**](http://127.0.0.1:8000/)
- Docs available at: [**http://127.0.0.1:8000/docs**](http://127.0.0.1:8000/docs)

### Start Streamlit Frontend
In a new terminal:
streamlit run frontend/app.py

- App will open at: [**http://localhost:8501/**](http://localhost:8501/)

---

## API Endpoint

**POST** `/summarize/`

**Request Body (Form Data):**

- You can add a simple root endpoint for health checks:
@app.get("/")
def root():
return {"status": "API running"}