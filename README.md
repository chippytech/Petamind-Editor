# 🧠 Petamind Editor

Petamind Editor is the **open-source continuation** of the discontinued Petamind web app — a simple, elegant interface for experimenting with AI-powered text generation.  

This release provides the same user experience as the original Petamind platform, rebuilt for the open web and community-driven innovation.

---

## ✨ Overview

Petamind Editor allows users to interact with modern AI language models through a lightweight, no-login web interface. It is written entirely in **HTML, JavaScript, and Bootstrap**, meaning you can host it anywhere — from GitHub Pages to Vercel — without needing a PHP or backend server.

The open-source version does **not include an active API connection**.  
To use it, you must connect it manually to your preferred model provider (OpenAI, Anthropic, Mistral, OpenRouter, etc.).

---

## ⚙️ Features

- 🪶 **Lightweight & Static** — No dependencies, no build process, and no backend required.  
- 🤖 **Model Selector** — Switch between OpenAI, Claude, Gemini, LLaMA, Mistral, and other compatible models.  
- 🎨 **Adjustable Generation Settings** — Fine-tune temperature, top-p, and token length.  
- 📋 **Inline Editor** — Generate, copy, and clear text directly in a responsive UI.  
- ⚡ **Streaming Support** — Compatible with real-time token streaming APIs.  
- 🧩 **Extensible** — Easy to modify for your own API key and endpoints.

---

## 🔌 Connecting to an API

By default, this version has **no API key or backend configured**.  
To make it functional, you need to connect it to an AI API endpoint.

### Option 1: Use OpenRouter (Recommended)
1. Go to [OpenRouter.ai](https://openrouter.ai/) and create an account.
2. Get your API key.
3. Replace the fetch URL in `index.html`:
   ```js
   fetch('https://openrouter.ai/api/v1/chat/completions', {
     headers: { 'Authorization': 'Bearer YOUR_API_KEY' },
     body: JSON.stringify(body)
   })

Option 2: Use OpenAI Directly

    Sign up at https://platform.openai.com

Replace the fetch URL and headers in your code:

    fetch('https://api.openai.com/v1/chat/completions', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer YOUR_API_KEY'
      },
      body: JSON.stringify(body)
    })

Option 3: Use Your Own Proxy

You can host a proxy or a Cloudflare Worker to handle requests securely without exposing your API key in the browser.
🧱 Project Structure

petamind-editor/
│
├── index.html           # Main web app (static)
├── README.md            # This file
├── LICENSE              # MIT License
└── assets/              # (Optional) Custom CSS or JS

🚀 Quick Start

    Clone this repository:

    git clone https://github.com/yourusername/petamind-editor.git
    cd petamind-editor

    Open index.html in your browser — that’s it!

    (Optional) Configure the API connection as described above.

🧩 Hosting

Because it’s fully static, you can host it anywhere:

    GitHub Pages

    Netlify

    Vercel

    Cloudflare Pages

    Local web server

To deploy on GitHub Pages:

    Push this repo to GitHub.

    Go to Settings → Pages → Branch: main → /root.

    Save, and your app will be live in a minute.

🧑‍💻 Contributing

Contributions are welcome!
If you want to improve UI design, add new features, or integrate more model providers, feel free to fork the repository and open a pull request.
📜 License

This project is licensed under the MIT License

.
You’re free to use, modify, and distribute it — just keep the original credit.
💡 Note from the Author

Petamind Editor is a community-maintained version of a discontinued AI tool.
It’s meant for learning, experimentation, and hobby development, not production deployment out of the box.

Made with ❤️ by open-source contributors.


---

Would you like me to **generate this README.md and attach it to your static HTML app** in a canvas so you can directly publish it to GitHub?
