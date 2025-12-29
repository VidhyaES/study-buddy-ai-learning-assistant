# Study Buddy: AI-Powered Learning Assistant

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat&logo=python)](https://www.python.org/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-LLM-4285F4?style=flat&logo=google)](https://deepmind.google/technologies/gemini/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=flat&logo=streamlit)](https://streamlit.io/)

Full-stack educational web application that transforms user-provided study materials into interactive learning tools:  
practice questions (MCQs & short answers), flashcards, simplified explanations, and concept breakdowns — all powered by Google Gemini LLM.

## 🎯 Project Highlights
- Generates high-quality, concise educational content using prompt engineering
- Supports MCQs, short answers, flashcards, and simplified explanations
- Maintains conversation history with JSON persistence
- User-friendly interface with download options and custom styling
- Focuses on efficient, bite-sized learning

**Great example of LLM integration with practical deployment.**

## 🛠️ Tech Stack
- **Core Language**: Python
- **LLM**: Google Gemini API
- **Frontend & Deployment**: Streamlit (with custom CSS)
- **Data Handling**: JSON for history persistence
- **Others**: Modular Python components for prompt engineering & generation

## ✨ Features
- Upload or paste study material → instant generation of:
  - Multiple-choice questions
  - Short answer questions
  - Flashcards
  - Simplified explanations
- History management (save/load previous sessions)
- Download generated content (questions/flashcards)
- Professional UI with custom styling

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Google Gemini API key (set as environment variable: `GEMINI_API_KEY`)

### Installation
```bash
# Clone the repository
git clone https://github.com/VidhyaES/study-buddy-ai-learning-assistant.git
cd study-buddy-ai-learning-assistant

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
