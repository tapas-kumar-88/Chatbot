# 🤖 AI Mood Chatbot

This is a mood-based AI chatbot built with Streamlit and LangChain. It allows users to interact with an AI agent in three different emotional modes (angry, funny, sad). The chatbot uses the **Mistral AI API** to generate personalized responses based on the selected personality.

## ✨ Features

- **Three Emotional Modes**: Choose between Angry 😡, Funny 😂, or Sad 😢.
- **Persistent Persona**: The chatbot maintains its personality throughout the conversation.
- **Session Memory**: Conversation history is preserved during your chat session.
- **Reset Chat**: Easily clear the conversation and start over.

## Image

<img width="1682" height="859" alt="Image" src="https://github.com/user-attachments/assets/f7acff46-49f5-40e9-ba10-aefbe4b0e86a" />

## 🛠️ Setup Instructions

**1. Create and activate a Virtual Environment:**
```bash
# Create virtual environment
python -m venv venv

# Activate on Windows (PowerShell)
.\venv\Scripts\Activate.ps1
```

**2. Install required dependencies:**
```bash
pip install -r requirements.txt
```

**3. Configure Environment Variables:**
Ensure you have a `.env` file in the root directory with your Mistral API key:
```env
MISTRAL_API_KEY=your_mistral_api_key_here
```

## 🚀 Usage

Start the Streamlit app by running:
```bash
streamlit run chatbot.py
```
This will open up a new tab in your web browser. Select an emotional mode, type your message, and interact with the AI! 

Type `0` in the chat to gracefully end the conversation.
