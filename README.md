# 🤖 Bokskie.AI - Your Personalized Smart AI Companion

**Bokskie.AI** is a feature-rich, personalized Progressive Web App (PWA) chatbot specifically crafted by **JZ** for **Cas**. It combines intelligent conversation capabilities using the Google Gemini API with a suite of interactive tools, games, and a deeply personalized user experience.

![Version](https://img.shields.io/badge/version-1.0.0-purple)
![Platform](https://img.shields.io/badge/platform-Web%20%7C%20PWA-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## ✨ Key Features

### 🧠 Advanced AI Interaction
- **Gemini AI Integration:** Real-time, intelligent conversations powered by Google's Gemini 1.5 Flash model.
- **Context-Aware Persona:** Specifically designed to be supportive, cheerful, and interactive for Cas.
- **Multilingual Support:** Seamlessly switch between **Tagalog**, **English**, and **Cebuano**.

### 🎮 Entertainment & Games
- **Guess the Word:** An interactive word-guessing game with a win-tracking system.
- **Hamon (Challenge) Mode:** A unique reverse-guessing game where the user challenges the AI.
- **Interactive Stories:** Contains the "Bokskie and JZ" story modules.
- **General Knowledge Quiz:** Challenging trivia with multiple-choice questions and score tracking.

### � Emoji Mood Reactions
- **Connected emoji responses:** The bot reacts to happy, sad, love, and angry emojis in chat.
- **Mood-aware chat:** Happy emojis generate cheerful replies, sad emojis trigger supportive messages, and love emojis create extra kilig.

### �🛠️ Smart Utilities
- **Weather Reports:** Real-time weather simulation and temperature checks.
- **Smart Calculator:** Built-in expression evaluator for quick math.
- **Meal Reminders:** Smart notification system to remind the user about breakfast, lunch, and dinner.
- **Relationship Advice & Hugot:** Curated databases of advice, pickup lines, and "kilig" responses.

### 📱 Technical Excellence
- **PWA Ready:** Installable on Android, iOS, and Desktop as a standalone app.
- **Dynamic Theming:** 10+ custom color themes (Ocean, Sunset, Cosmic, etc.) with real-time switching.
- **Offline Support:** Service Worker integration for caching core assets.
- **Interactive UI:** Particle background effects, confetti animations, and custom sound effects.

## 🚀 Tech Stack

- **Frontend:** Vanilla JavaScript (ES6+), HTML5, CSS3 (Modern Flexbox/Grid).
- **AI Engine:** Google Gemini API.
- **PWA:** Service Workers, Web App Manifest.
- **Audio:** Web Audio API for interactive sound effects.
- **Storage:** LocalStorage for persistent chat history and game states.

## 🛠️ Setup and Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/bokskie-ai.git
   ```

2. **API Key Setup:**
   - Obtain a Gemini API Key from [Google AI Studio](https://aistudio.google.com/).
   - Create a file named `config.js` in the root directory (this file is ignored by git for security).
   - Add the following content to `config.js`:
     ```javascript
     const API_CONFIG = {
         KEY: "ILAGAY_DITO_ANG_IYONG_TOTOONG_GEMINI_API_KEY",
         MODEL: "gemini-1.5-flash"
     };
     ```

3. **Run Locally:**
   - Simply open `index.html` in any modern web browser or use a VS Code Live Server.

## 🚀 Deploy to GitHub Pages

1. Create a new GitHub repository and push your local project.
2. In GitHub, go to **Settings > Pages**, choose the `main` branch and `/` root folder.
3. Save and wait a few minutes for the site to publish.
4. Your app will be available at `https://<your-username>.github.io/<repo-name>/`.

> Note: Git is not available in this editing environment, so you may need to push from your local machine.

## 📂 Project Structure

```text
├── index.html          # Main entry point and UI structure
├── style.css           # Modern styling and animations
├── script.js          # Core logic, AI integration, and game engine
├── sw.js               # Service Worker for PWA/Caching
├── manifest.json       # PWA configuration
├── icon-192.png        # PWA Icon
└── icon-512.png        # PWA Splash Screen Icon
```

## 🛡️ Security Note
When deploying or pushing to a public repository, ensure that your **API Key** is not hardcoded. Consider using environment variables or a backend proxy for production environments to keep the key secure.

## 💜 Credits
- **Developer:** JZ
- **Inspiration:** Cas
- **AI Model:** Google Gemini

---
*Made with 💜 for a very special person.*

---

### 📸 Screenshots
*(Add your screenshots here later to make it look even better!)*

| Home Screen | Chat Interface | Game Mode |
| :---: | :---: | :---: |
| [Image Placeholder] | [Image Placeholder] | [Image Placeholder] |