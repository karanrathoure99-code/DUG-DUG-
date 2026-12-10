# 🤖 Multi-AI Chat & Debate Arena

Ek hi screen par **2 ya usse zyada AI models** (jaise Gemini, Llama, GPT, DeepSeek) ke saath baat karne aur unhe **aapas mein debate/baat** karwane wala web application.

---

## ✨ Features

- **Multi-AI Parallel Chat:** Ek saath multiple AI models ko ek hi prompt bhejein aur unke jawab side-by-side compare karein.
- **AI-to-AI Conversation (Debate Mode):** Ek topic dein aur dekhein ki AI-1 aur AI-2 ek-dusre ke jawab ko padhkar aapas mein kaise baat ya behas (debate) karte hain.
- **Single API Key Support:** OpenRouter API ki madad se sirf ek hi API key se saare free aur paid models access karein.
- **Secure Key Storage:** Aapki API key browser ke `localStorage` mein safe rehti hai, GitHub par expose nahi hoti.

---

## 🧠 AI Aapas Mein Kaise Baat Karenge? (Logic)

Is app mein AI-to-AI conversation ko ek **Turn-Based Loop** ke zariye banaya gaya hai:

1. **User Topic Deta Hai:** Jaise *"Kya AI insaanon ki naukri khatam kar dega?"*
2. **AI-1 (e.g., Gemini) Bolta Hai:** User ke topic par apna pehla jawab deta hai.
3. **AI-2 (e.g., Llama) Sunta & Jawab Deta Hai:** App automatic AI-1 ke jawab ko AI-2 ke paas bhejta hai is instruction ke saath — *"AI-1 ne yeh kaha hai, ab tum is par apna jawab ya counter-argument do."*
4. **Loop Chalta Rehta Hai:** Yeh process 3 se 5 rounds (turns) tak chalti rehti hai jab tak user **Stop** na kar de.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **API Provider:** [OpenRouter API](https://openrouter.ai/) (Free & Paid LLMs)
- **Hosting:** GitHub Pages / Vercel

---

## 🚀 Setup aur Run Kaise Karein?

### Step 1: Repository Clone Karein
```bash
git clone [https://github.com/YOUR-USERNAME/multi-ai-chat.git](https://github.com/YOUR-USERNAME/multi-ai-chat.git)
cd multi-ai-chat
