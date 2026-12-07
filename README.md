# QuizMind – Multilingual AI-Powered Document Quiz Generator

QuizMind is an AI-powered web application that transforms PDF documents into interactive question-and-answer experiences. Upload a PDF in your preferred language, generate relevant questions automatically, and test your understanding through an intelligent question-answering system.

Designed to make document-based learning easier and more accessible, QuizMind combines NLP techniques, transformer-based models, and Google's Gemini AI to deliver an efficient multilingual learning experience.

## ✨ Features

- **Multilingual PDF Support:** Upload PDF documents in different languages and interact with their content.
- **Intelligent Text Extraction:** Extracts document text using PDFPlumber and preprocesses it with regular expressions for better structuring.
- **Adaptive Question Generation:** Dynamically selects between the T5 model and Google Gemini AI based on document size.
- **Context-Aware Answer Retrieval:** Uses TF-IDF vectorization and cosine similarity to identify the most relevant text segments for answering generated questions.
- **Multilingual Interaction:** Includes a translation layer that allows users to interact in their preferred language.
- **Follow-up Questions:** Supports contextual follow-up questions using optimized Gemini prompts to maintain conversation context.
- **Interactive Web Interface:** Provides a simple Streamlit interface for uploading documents, generating questions, and validating answers.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Web-based user interface |
| PDFPlumber | PDF text extraction |
| T5 | Transformer-based question generation |
| Google Gemini AI | AI-powered question generation and follow-up responses |
| TF-IDF | Text vectorization and retrieval |
| Cosine Similarity | Finding relevant document segments |
| Pandas | Data handling and processing |
| Regex | Text preprocessing and structuring |

## 📁 Project Workflow

1. **Upload Document:** The user uploads a PDF document.
2. **Text Extraction:** PDFPlumber extracts the document's textual content.
3. **Preprocessing:** Regex-based preprocessing structures the extracted text.
4. **Question Generation:** The system selects T5 or Gemini AI depending on document size to generate relevant questions.
5. **Answer Retrieval:** TF-IDF vectorization and cosine similarity identify relevant document segments.
6. **Translation:** The translation layer supports interaction in the user's preferred language.
7. **Follow-up Interaction:** Gemini AI handles follow-up questions while maintaining conversational context.

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.9 or higher
- pip (Python package manager)
- Git

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd QuizMind
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Credentials

Configure your Google Gemini API credentials as required by the application.

Keep API keys and other sensitive credentials private. Do not commit them to GitHub.

### 5. Run the Application

```bash
streamlit run app.py
```

Once the application starts, open the local URL displayed in your terminal.

## 💻 Usage

1. Launch QuizMind using Streamlit.
2. Upload a PDF document or provide text directly if supported by the interface.
3. Allow the application to extract and process the content.
4. Generate questions using the available AI models.
5. Answer questions and validate your understanding.
6. Ask follow-up questions to explore the document in greater depth.
7. Interact with the application using your preferred supported language.

## 🔐 API Configuration

QuizMind uses Google's Gemini AI for selected question-generation and follow-up tasks.

You may need a valid Google Gemini API key depending on your application configuration.

Refer to Google's official documentation for API setup:

[Google AI Studio](https://aistudio.google.com/)

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

## 📄 License

Refer to the repository's license file for information about usage, modification, and distribution.

---

**QuizMind – Turn Documents into Knowledge.** 📚
