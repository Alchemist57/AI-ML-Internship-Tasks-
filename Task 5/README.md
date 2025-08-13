# Task 5: Mental Health Support Chatbot (Fine-Tuned)

## 📌 Description
A fine-tuned **Large Language Model (LLM)** designed to provide **empathetic, supportive, and safe** responses for users experiencing stress, anxiety, or emotional distress.  
The chatbot is trained on **EmpatheticDialogues** to maintain a caring and understanding tone in all conversations.

---

## 🎯 Objective
- Fine-tune a small LLM to respond with empathy.
- Use a mental health-focused dataset for training.
- Ensure safe and non-diagnostic communication.
- Deploy the chatbot with an easy-to-use interface.

---

## 📂 Dataset
- **Name:** EmpatheticDialogues
- **Source:** [Facebook AI Research](https://github.com/facebookresearch/EmpatheticDialogues)
- **Size:** ~25,000 conversation pairs
- **Purpose:** Model training for empathetic dialogue responses

---

## ⚙️ Implementation Steps
1. **Dataset Preparation**
   - Downloaded and formatted the EmpatheticDialogues dataset.
   - Tokenized text using Hugging Face `Tokenizer`.

2. **Model Selection**
   - Base model: **DistilGPT2** (lightweight & fast)
   - Alternatives tested: GPT-Neo, Mistral-7B

3. **Fine-Tuning**
   - Used Hugging Face’s Trainer API.
   - Trained for **3 epochs** with gradient accumulation.
   - Saved the fine-tuned model locally.

4. **Interface Development**
   - Built a **Streamlit app** for an interactive web chatbot.
   - Added safety filters to avoid harmful or triggering content.

---

## 🧠 Skills Practiced
- Model fine-tuning with Hugging Face Transformers
- Safe conversational design
- Empathetic tone modeling
- Streamlit app deployment

---

## 📊 Example Interaction
**User:** *I’ve been feeling anxious about work lately.*  
**Bot:** *It sounds like work has been overwhelming for you. That’s completely understandable. Taking small breaks, talking to a trusted friend, or focusing on one task at a time might help ease some of that pressure. How long have you been feeling this way?*

**User:** *I feel like I’m not good enough.*  
**Bot:** *I hear you. Those thoughts can be tough to deal with. Remember that your worth isn’t defined by a single moment or mistake. You have unique strengths and qualities that matter. Would you like to talk about what’s been making you feel this way?*

---

## 📈 Example Results
- Fine-tuned model generates **emotionally supportive responses**.
- Maintains **contextual empathy** over multi-turn conversations.
- Avoids making **medical diagnoses** or unsafe recommendations.

---

## 🚀 How to Run
```bash
# Clone repository
git clone https://github.com/Alchemist57/AI-ML-Internship-Tasks.git
cd AI-ML-Internship-Tasks/Task5_Mental_Health_Chatbot

# Install dependencies
pip install -r requirements.txt

# Run  code
http://localhost:8888/files/Task%205.ipynb?_xsrf=2%7C646ab8e2%7C4c7c46dfb3c0e00255782f50e3e59ff2%7C1754750296
