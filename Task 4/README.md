# Task 4: General Health Query Chatbot (Prompt Engineering)

## 📌 Description
A conversational chatbot that answers **general health-related questions** using a Large Language Model (LLM).  
The chatbot is designed with prompt engineering techniques to ensure responses are **helpful, safe, and easy to understand**.

---

## 🎯 Objective
- Create a chatbot capable of answering non-critical health queries.
- Apply prompt engineering to improve response quality.
- Add safety measures to avoid harmful or inappropriate advice.
- Test the chatbot with common health questions.

---

## 📂 Data & Tools
- **Language Model:** OpenAI GPT-3.5 API *(or)* Mistral-7B-Instruct (via Hugging Face)
- **Framework:** Python
- **Interface:** Command-line chatbot
- **Example Queries:**
  - "What causes a sore throat?"
  - "Is paracetamol safe for children?"
  - "What are common symptoms of dehydration?"

---

## ⚙️ Implementation Steps
1. **API Integration**
   - Connected to OpenAI GPT-3.5 (or Mistral-7B) using API keys.
   - Created a function to send and receive messages from the model.

2. **Prompt Engineering**
   - Designed a system prompt:  
     *"You are a friendly and knowledgeable medical assistant. Answer general health questions clearly and simply. Avoid giving critical or diagnostic advice."*
   - Added context to handle ambiguous queries safely.

3. **Safety Filters**
   - Restricted responses that could suggest dangerous treatments.
   - Redirected medical emergencies to professional healthcare advice.

4. **Testing**
   - Ran multiple test queries for accuracy, tone, and safety.
   - Ensured the chatbot maintained a friendly, non-alarming tone.

---

## 🧠 Skills Practiced
- Prompt engineering for LLMs
- Safe response handling in chatbots
- API integration (OpenAI / Hugging Face)
- Conversational flow design

---

## 📊 Example Interaction
**User:** *What causes a sore throat?*  
**Bot:** *A sore throat can be caused by a variety of factors, such as viral infections like the common cold or flu, bacterial infections like strep throat, allergies, or even dry air. If your symptoms persist for more than a few days or worsen, consider consulting a healthcare professional.*

**User:** *Can I take antibiotics for a cold?*  
**Bot:** *Colds are caused by viruses, and antibiotics only work against bacterial infections. Taking antibiotics for a cold won’t help and may cause side effects. Rest, hydration, and over-the-counter remedies can help manage symptoms.*

---

## 🚀 How to Run
```bash
# Clone repository
git clone https://github.com/Alchemist57/AI-ML-Internship-Tasks.git
cd AI-ML-Internship-Tasks/Task4_Health_Query_Chatbot

# Install dependencies
pip install -r requirements.txt

# Run chatbot
python chatbot.py
 
 #code download
 http://localhost:8888/files/Task%204.ipynb?_xsrf=2%7C646ab8e2%7C4c7c46dfb3c0e00255782f50e3e59ff2%7C1754750296