# LexiMate-Dyslexia-Helper
An AI-powered study companion for dyslexic students using Gemini Flash &amp; Text-to-Speech.
# 🦉 LexiMate - AI Study Companion

> **Winner/Project for [TECHSPRINT 2026]** > *Making education accessible for dyslexic students through AI.*

LexiMate is an intelligent mobile application designed to bridge the learning gap for students with dyslexia. By leveraging **Google Gemini 1.5 Flash**, it transforms complex text and images into simple, audio-visual summaries in multiple languages.

## ✨ Key Features

* **📷 Smart Vision:** Snap a photo of any textbook, worksheet, or diagram. LexiMate extracts the text and simplifies the concepts instantly.
* **🧠 Cognitive Simplification:** Uses Generative AI to rewrite complex paragraphs into dyslexia-friendly formats (bullet points, simple vocabulary).
* **🗣️ Multi-Lingual Text-to-Speech:** * Reads answers out loud in **English, Hindi, Spanish, French, and German**.
    * Features **Play/Pause/Resume** controls for paced learning.
* **🎨 Dyslexia-Friendly UI:** Designed with "Neumorphic" soft-UI, high-contrast text, and calming colors to reduce visual stress.

## 🛠️ Tech Stack

* **Frontend:** Flutter (Dart)
* **AI Backend:** Google Gemini API (gemini-1.5-flash)
* **Text-to-Speech:** flutter_tts
* **State Management:** Native State
* **Design:** Custom Neumorphic UI

## 🚀 How to Run

1.  **Clone the repo:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/LexiMate-Dyslexia-Helper.git](https://github.com/YOUR_USERNAME/LexiMate-Dyslexia-Helper.git)
    ```
2.  **Install Dependencies:**
    ```bash
    flutter pub get
    ```
3.  **Add API Key:**
    * Open `lib/services/gemini_service.dart`.
    * Replace `PASTE_YOUR_API_KEY_2_HERE` with your Google AI Studio Key.
4.  **Run:**
    ```bash
    flutter run
    ```

---
*Created by [Aditya Upadhyay,Suryansh Dwivedi & Akhil Kumar]*
