# NeuroNex – Banking AI Copilot

### AIHack26 | PS-04 – GenAI Customer-Support Copilot for Banking

**An AI-powered conversational banking assistant using Retrieval-Augmented Generation (RAG), Machine Learning, and Generative AI.**

---

## 🚀 Project Links

| Resource | Link |
|---|---|
| Live Application | [Launch Banking AI Copilot](https://aihack26-ps04-neuronex-zhqkav999betkwhxehdnzf.streamlit.app/) |
| GitHub Repository | [View Source Code](https://github.com/badihehalnikitha1006/AIHack26-PS04-NeuroNex) |
| GitHub Pages | [Open NeuroNex](https://badihehalnikitha1006.github.io/AIHack26-PS04-NeuroNex/) |

---

## 👥 Team Details

**Team Name:** NeuroNex  
**Team Lead:** Nikitha – 24ATA05028  
**College:** G. Pullaiah College of Engineering and Technology (GPCET)

| S.No. | Team Member Name | Roll Number |
|---:|---|---|
| 1 | Nikitha | 24ATA05028 |
| 2 | Thanmayi | 24ATA05041 |
| 3 | P. Samitha | 24ATA05246 |
| 4 | S. Mayuri | 24ATA05282 |
| 5 | N. Bindhu Saritha | 24ATA05241 |
| 6 | B. Sri Nandini | 24ATA05030 |
| 7 | Kummari Jyosthna | 24ATA05178 |
| 8 | Besta Mounika | 24ATA05039 |

**Problem Statement:** PS-04 – GenAI Customer-Support Copilot for Banking

---

## 📌 Problem Statement

Banking customers frequently need information about banking services, account-related procedures, policies, and other common banking queries.

Traditional customer-support systems can involve long waiting times, repetitive manual responses, and difficulty accessing relevant information quickly.

The challenge is to develop an intelligent customer-support solution using Generative AI that can understand customer questions and provide relevant, context-aware responses.

## 💡 Our Solution – NeuroNex

NeuroNex is a Generative AI-powered Banking Customer-Support Copilot designed to simplify access to banking information.

It combines Machine Learning-based intent classification, Retrieval-Augmented Generation (RAG), and a Groq-powered Large Language Model to process customer questions and generate relevant answers using available banking documents.

The application provides a conversational interface where users can ask banking-related questions and receive AI-generated responses.

### Key Features

- **AI-Powered Chat Interface:** Allows users to interact with the banking assistant using natural language.
- **Intent Classification:** Identifies the intent behind customer questions using a trained Machine Learning model.
- **RAG-Based Document Retrieval:** Retrieves relevant information from the available banking knowledge base.
- **Generative AI Responses:** Uses the Groq API to generate contextual responses.
- **Banking Knowledge Base:** Uses banking-related documents as a source of information.
- **Interactive Dashboard:** Provides a user-friendly Streamlit interface.
- **Application Data Storage:** Uses SQLite for application data.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend / UI | Streamlit |
| Generative AI | Groq API |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Database | SQLite |
| Document Processing | PyPDF |
| Model Serialization | Joblib |
| Deployment | Streamlit Community Cloud |
| Version Control | Git, GitHub |

---

## 🏗️ System Architecture

The application follows a workflow that connects customer input, intent classification, document retrieval, and generative AI.

### Architecture Diagram

```mermaid
flowchart TD
    A["Customer / User"] --> B["Streamlit Chat Interface"]
    B --> C["Question Processing"]

    C --> D["Intent Classification Model"]
    C --> E["RAG Engine"]

    E --> F["Banking Knowledge Base"]
    F --> G["Relevant Document Retrieval"]

    D --> H["Query and Retrieved Context"]
    G --> H

    H --> I["Groq API - LLM"]
    I --> J["AI-Generated Response"]
    J --> B
    B --> A

    K[("SQLite Database")] <--> B

    L["Training Data"] --> M["Model Training"]
    M --> D
```

### Working Process

1. **User Input:** The customer enters a banking-related question through the Streamlit interface.
2. **Question Processing:** The application receives and processes the submitted question.
3. **Intent Classification:** The trained Machine Learning model identifies the query intent.
4. **Document Retrieval:** The RAG engine searches the banking knowledge base for relevant information.
5. **Context Preparation:** The question and retrieved information are prepared as context for the language model.
6. **Response Generation:** The Groq-powered LLM generates a response based on the supplied context.
7. **Output:** The generated answer is displayed to the customer through the Streamlit interface.

---

## 📂 Project Structure

```text
AIHack26-PS04-NeuroNex/
│
├── app.py
│
├── rag_engine.py
│
├── train_model.py
│
├── test_model.py
│
├── banking_intent_model.pkl
│
├── requirements.txt
│
├── .env.example
│
├── .gitignore
│
├── README.md
│
├── banking_docs/
│   └── Banking knowledge documents
│
├── data/
│   └── Dataset and supporting data
│
└── docs/
    ├── architecture.md
    └── screenshots/
```

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

- Python 3.12
- Git
- Groq API key
- VS Code or another Python IDE

### Step 1: Clone the Repository

```bash
git clone https://github.com/badihehalnikitha1006/AIHack26-PS04-NeuroNex.git
```

### Step 2: Navigate to the Project Folder

```bash
cd AIHack26-PS04-NeuroNex
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure the Groq API Key

Create a `.env` file using `.env.example` as a reference.

Add your API key:

```env
GROQ_API_KEY=your_groq_api_key
```

For Streamlit Community Cloud, configure the key through the application's **Settings → Secrets** section.

**Important:** Never upload your actual API key or `.env` file to GitHub.

### Step 6: Run the Application

```bash
python -m streamlit run app.py
```

The application will open in your browser.

---

## 🧠 Model Training and Testing

The project includes scripts for training and testing the intent-classification model.

### Train the Model

```bash
python train_model.py
```

The trained model is saved as:

```text
banking_intent_model.pkl
```

### Test the Model

```bash
python test_model.py
```

The test script can be used to check the model's performance against the available test data.

---

## 📚 Dataset and Knowledge Base

The project uses banking-related documents and supporting data for customer-query processing.

| Resource | Location |
|---|---|
| Banking Knowledge Documents | `banking_docs/` |
| Supporting Dataset | `data/` |
| Trained Intent Model | `banking_intent_model.pkl` |



Only include verified dataset sources and licence information.

---

## 🧪 Testing and Evaluation

The application includes a model testing script and can be evaluated using relevant banking customer queries.

Suggested evaluation dimensions:

| Metric | Purpose |
|---|---|
| Accuracy | Measures correct intent predictions |
| Precision | Measures correctness of predicted intents |
| Recall | Measures how many relevant intents are identified |
| F1-score | Balances precision and recall |
| Response Relevance | Checks whether answers address customer questions |
| Retrieval Relevance | Checks whether retrieved documents support the answers |


## 🎥 Project Demo Video

**Demo Video:** [Add YouTube Unlisted or Google Drive link]

The demo should explain:

1. Introduction to the problem statement.
2. Overview of the NeuroNex solution.
3. Main features and technology stack.
4. Live demonstration of the application.
5. System architecture and expected impact.

---

## 🔮 Future Enhancements

- Multilingual banking customer support.
- Improved document retrieval and response accuracy.
- Expanded banking knowledge base.
- More comprehensive query classification.
- Additional testing and performance monitoring.
- Enhanced customer-support workflows.

---

## 🔐 Security Considerations

- API keys are stored in environment variables or Streamlit Secrets.
- Sensitive credentials should never be committed to the public repository.
- Responses should be grounded in relevant banking information.
- The application is a support assistant and should not be treated as a replacement for official banking decisions or verified financial advice.

---

## 🏁 Conclusion

NeuroNex demonstrates how Generative AI, Machine Learning, and Retrieval-Augmented Generation can be combined to build an intelligent banking customer-support assistant.

By providing a conversational interface and retrieving relevant information from banking documents, the project aims to make banking information more accessible and customer support more efficient.

**Built with dedication by Team NeuroNex – GPCET.**

---

### AIHack26 | PS-04

**GenAI Customer-Support Copilot for Banking**

