# AIHack26 | PS-04 | NeuroNex

## GenAI Customer-Support Copilot for Banking

**Problem ID:** PS-04  
**Team:** NeuroNex  
**College:** G. Pullaiah College of Engineering and Technology  
**Team lead:** [ADD NAME]  
**Team members:** [ADD NAME, ROLL NUMBER, COLLEGE FOR EACH MEMBER]

> Submission starter prepared from the team's Banking AI Copilot project. Replace every `[ADD ...]` placeholder and verify all results before final submission.

## Solution overview
The application is a Streamlit banking customer-support interface. The current code provides customer and employee workflows, support tickets, chat history, analytics, an intent-classification pipeline, and retrieval-augmented answer generation over banking knowledge content. The intent model is a scikit-learn pipeline saved as `banking_intent_model.pkl`; the RAG component is implemented in `rag_engine.py` and uses TF-IDF/cosine similarity to retrieve relevant text before calling the Groq-hosted language model.

## Features present in the supplied code
- Customer registration/login and employee/admin login
- Banking query interface and conversation history
- Intent classification using a trained model
- Retrieval of relevant banking FAQ/knowledge snippets
- Support ticket creation, employee replies and status updates
- Basic interaction analytics

## Architecture
See [architecture diagram](docs/architecture.png) and editable [Mermaid source](docs/architecture.mmd).

## Tech stack
Python, Streamlit, pandas, Plotly, scikit-learn, joblib, Hugging Face `datasets`, TF-IDF retrieval, Groq API, SQLite.

## Dataset
**BANKING77** by PolyAI: https://huggingface.co/datasets/PolyAI/banking77  
License: Creative Commons Attribution 4.0 International (CC BY 4.0). It contains 13,083 English banking customer-service queries across 77 intent classes (10,003 train / 3,080 test). Cite the dataset and paper when using it. The supplied `data/` folder contains the dataset parquet files from the provided project archive.

Citation: Casanueva et al., “Efficient Intent Detection with Dual Sentence Encoders,” 2020. https://arxiv.org/abs/2003.04807

## Setup and run (CPU laptop)
1. Install Python 3.11.
2. Clone this repository and open its folder.
3. Create and activate a virtual environment:
   ```powershell
   py -3.11 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
4. Install dependencies:
   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```
5. Create `.streamlit/secrets.toml` locally (do not commit it) or set environment variables. Example:
   ```toml
   GROQ_API_KEY = \"your_key_here\"
   ADMIN_USERNAME = \"bankadmin\"
   ADMIN_PASSWORD = \"change_this_password\"
   ```
   Alternatively copy `.env.example` to `.env`; ensure your app's environment loader/configuration is set up to read it. The current code reads Streamlit secrets or process environment variables; it does not itself load `.env`.
6. Start the app from the repository root:
   ```powershell
   python -m streamlit run app.py
   ```
7. Open http://localhost:8501.

**Note:** Intent-label names are loaded by `app.py` from Hugging Face `datasets` at runtime. Internet access may be needed on first run. Groq-generated answers require a valid API key and internet access. Intent classification and local retrieval are CPU-compatible.

## Model training and evaluation
- Training script: `train_model.py`
- Interactive/manual test script: `test_model.py`
- Model artifact: `banking_intent_model.pkl` (~15.5 MB, below the 100 MB limit).
- Run `python train_model.py` to retrain, then run `python test_model.py` for sample predictions.
- **Do not claim metrics until you run evaluation on the held-out test split.** Fill `docs/test_report.md` with measured accuracy, macro-F1, weighted-F1, and baseline results.

## Test report and screenshots
- Test report template: `docs/test_report.md`
- Add genuine application screenshots to `screenshots/` and link them here.

## Demo and pitch deck
- Demo video: [ADD UNLISTED YOUTUBE OR DRIVE LINK]
- Five-slide pitch deck: `docs/pitch_deck.pdf` (starter template; update team details and measured results).

## Team details to complete
| Role | Name | Roll number | College |
|---|---|---|---|
| Team lead | [ADD] | [ADD] | GPCET |
| Member 2 | [ADD] | [ADD] | GPCET |
| Member 3 | [ADD] | [ADD] | GPCET |

## Safety and limitations
This is a hackathon prototype, not a production banking system. Do not enter real account numbers, passwords, card details, OTPs, or personal banking data. Responses must be verified by a human; the copilot must not authorize transactions or make financial decisions.
