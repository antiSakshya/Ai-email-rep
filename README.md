# ✉️ Email Writer — your inbox's new AI bestie

> Gmail replies, but make it *zero effort*. One click, one banger reply, no cap.

Tired of staring at an email for 10 minutes trying to sound "professional"? Same. So this extension does it for you — straight from Gmail's compose window, powered by AI, no copy-pasting into ChatGPT like it's 2023.

---

## 🎬 What it actually does

You open an email in Gmail → hit reply → see a shiny new **"AI Reply"** button sitting in your toolbar → click it → boom, a context-aware reply gets typed straight into your compose box.

That's it. That's the whole vibe.

---

## 🧠 How it's built (the actual smart part)

This isn't just a wrapper — it's a full two-piece system:

```
📦 email-writer
 ┣ 🧩 email-writer-exe   → Chrome Extension (Manifest V3)
 ┗ ⚙️ email-writer-sb    → Spring Boot backend
```

**Frontend (Chrome Extension)**
- Injects a custom "AI Reply" button directly into Gmail's UI using a `MutationObserver` (so it survives Gmail's SPA re-renders — Gmail doesn't play nice, we made it work anyway)
- Scrapes the current email thread content client-side
- Fires a request off to the backend and injects the response back into the compose box using `execCommand`

**Backend (Spring Boot + WebFlux)**
- REST API (`POST /api/email/generate`) that takes the email content + a desired tone
- Builds a prompt and calls the **Gemini API** using a fully reactive, non-blocking `WebClient`
- Auto-retries on transient failures (503s) with exponential backoff — because APIs flake and your app shouldn't
- Clean separation: Controller → Service → DTO, textbook layered architecture
- CORS-enabled so the extension can talk to it from `mail.google.com`

---

## 🛠️ Tech Stack

| Layer | Tech |
|---|---|
| Extension | JavaScript, Chrome Manifest V3, DOM APIs |
| Backend | Java, Spring Boot, Spring WebFlux |
| AI | Google Gemini API |
| Build | Maven |

---

## 🚀 Running it locally

**1. Backend**
```bash
cd email-writer-sb
./mvnw spring-boot:run
```
Add your Gemini API key + endpoint in `application.properties`:
```properties
gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent
gemini.api.Key=YOUR_API_KEY
```

**2. Extension**
- Go to `chrome://extensions`
- Enable **Developer mode**
- Click **Load unpacked** → select the `email-writer-exe` folder
- Open Gmail, hit reply, and watch the magic happen ✨

---

## 🗺️ Roadmap (a.k.a. glow-up ideas)

- [ ] Tone selector dropdown (professional / casual / savage 💀)
- [ ] Streaming responses instead of one big blob
- [ ] Dockerize the backend
- [ ] Deploy backend + swap `localhost` for a real hosted URL
- [ ] Support "New Compose" not just replies

---

## 🤝 Contributing

Found a bug or have an idea? Open an issue or PR — collabs welcome, no gatekeeping here.

---

## 📄 License

MIT — do whatever, just don't be weird about it.
