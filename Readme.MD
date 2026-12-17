# 📱 WhatsApp Chat Analysis

A Streamlit-based web application that analyzes exported WhatsApp chat data and generates interactive insights, statistics, and visualizations of communication patterns.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📖 Overview

WhatsApp Chat Analysis is a data analytics application that allows users to upload exported WhatsApp chat files and gain meaningful insights into conversations.

The application preprocesses chat data, extracts useful information, and presents it through interactive dashboards and visualizations.

---

## ✨ Features

- 📊 Overall Chat Statistics
  - Total Messages
  - Total Words
  - Media Shared
  - Links Shared

- 👥 User Analysis (Group Chats)
  - Most Active Users
  - User Contribution Percentage

- 📅 Timeline Analysis
  - Monthly Timeline
  - Daily Timeline

- 📈 Activity Analysis
  - Most Active Day
  - Most Active Month
  - Weekly Activity Heatmap

- ☁️ Text Analysis
  - Word Cloud
  - Most Common Words

- 😀 Emoji Analysis
  - Most Frequently Used Emojis
  - Emoji Distribution

- 🔗 Link Detection
  - Counts shared URLs within the chat

---

## 🛠️ Tech Stack

- Python
- Streamlit
- Pandas
- Matplotlib
- WordCloud
- Emoji
- URLExtract
- Regex

---

## 📂 Project Structure

```
whatsapp-chat-analysis/
│
├── app.py                 # Streamlit application
├── helper.py              # Analytics functions
├── preprocessor.py        # Chat preprocessing
├── requirements.txt
├── stop_hinglish.txt
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/Shubhx449/whatsapp-chat-Analysier.git
```

Move into the project directory

```bash
cd whatsapp-chat-Analysier
```

Create a virtual environment (Optional)

```bash
python -m venv venv
```

Activate the virtual environment

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

---

## 📱 How to Export WhatsApp Chat

1. Open WhatsApp.
2. Open the desired chat.
3. Click **More → Export Chat**.
4. Select **Without Media**.
5. Save the exported `.txt` file.
6. Upload it into the application.


screenshots/
├── home.png
├── statistics.png
├── timeline.png
├── wordcloud.png
└── heatmap.png
```

---

## 📊 Analytics Generated

- Message Statistics
- Word Statistics
- Timeline Analysis
- User Activity
- Emoji Analysis
- Word Cloud
- Common Words
- Weekly Heatmap
- Link Analysis

---

## 🚀 Future Improvements

- Sentiment Analysis
- AI-based Chat Summarization
- Multi-language Support
- Chat Comparison
- PDF Report Export
- Interactive Dashboard Enhancements

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push the branch

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

