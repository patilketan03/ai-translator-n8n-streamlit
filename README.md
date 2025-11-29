
# 💡 AI Translator Using n8n + Streamlit

A simple and powerful AI-based translator built with treamlit and n8n.  
English text is processed by a Gemini AI Agent and translated into Marathi or Hindi instantly.  
A perfect blend of clean UI, real-time responses, and AI-powered automation.

---

## 📸 Snapshots

### 🖥️ App Interface  
<img width="750" alt="app_ui_snapshot" src="https://github.com/user-attachments/assets/454a25c6-a848-4b1f-af69-319ec5edbc6e" />

### ⚙️ n8n Automation Flow  
<img width="750" alt="n8n_translation_workflow" src="https://github.com/user-attachments/assets/b13ee171-b4c1-45b5-9684-1f511c4a82d2" />

---

## 🚀 Features

- Translate English text into Marathi or Hindi 
- Clean and minimal two-button UI  
- Gradient Streamlit UI header for a modern look  
- Backend powered by n8n Webhook + Gemini AI Agent 
- Uses Google Gemini Chat Model for accurate translations  
- Fast, lightweight, and easy to customize  

---

## 🧩 How It Works

1. User enters English text in the Streamlit app  
2. User selects Marathi or Hindi
3. Streamlit sends text + language to n8n Webhook 
4. n8n triggers the Gemini AI Agent 
5. AI generates the translation  
6. Streamlit displays the translated output instantly  

---

## 📁 Project Structure

```
.
├── translator_app.py                 # Streamlit frontend
├── requirements.txt                  # Python dependencies
├── n8n_translation_workflow.json     # n8n workflow export
└── app_ui_snapshot.png               # App screenshot
```

---

## ⚙️ Installation

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the Streamlit App

```bash
streamlit run translator_app.py
```

### 3. Configure n8n

1. Import the provided n8n workflow
2. Set up your Webhook Trigger (production URL recommended)  
3. Add your Gemini API Key inside the workflow  
4. Copy the Webhook URL and paste it into `translator_app.py`  

---

## 🛠️ Technologies Used

- Streamlit 
- n8n Automation Tool
- Webhook Trigger  
- Gemini AI Agent (Chat Model) 
- Python Requests

---

## ▶️ Demo Video

📽️ **[Watch Here](https://github.com/patilketan03/ai-translator-n8n-streamlit/blob/main/AI_Translator_Flow.mp4)**

---



