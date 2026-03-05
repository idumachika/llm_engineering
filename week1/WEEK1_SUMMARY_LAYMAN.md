# Week 1 Summary — In Plain English

A simple overview of what you did this week, without the technical jargon.

---

## The big idea

You learned how to **talk to AI models from code**: send them text (and instructions), get back text. You used that to build a “smart browser” that summarizes web pages, then a tool that can build a company brochure from a website.

---

## Day 1 — Your first project: “Summarize this website”

**What you did:** You built a small program that takes a **web address**, grabs the page text, sends it to an AI, and gets back a **short summary** — like a “Reader’s Digest” for any webpage.

**In plain terms:**
- You **connect** to an AI service (e.g. OpenRouter) using a secret key from a `.env` file.
- You **fetch** the text from a webpage (no browser, just the text).
- You **ask** the AI: “Here’s this text, give me a short summary” (using a “system” instruction and a “user” message).
- You **show** the summary in the notebook.

You also saw how to do the same thing **for free on your own computer** with Ollama (no API key, data stays local), and a small **email subject-line** example: paste an email body, get a suggested subject line.

---

## Day 2 — How the AI is actually called

**What you did:** You saw that calling the AI is just **sending a request to a web address** (an “endpoint”) with your key and a list of messages. Different companies (OpenAI, Google, etc.) offer the **same style** of interface.

**In plain terms:**
- The AI lives on the internet; your code sends it a **URL**, some **headers** (including your key), and a **body** (model name + messages).
- You did it first with raw **HTTP** (like filling in a form on the web), then with the **OpenAI Python library** — which is just a wrapper that does that HTTP for you and can point to **any** compatible service (OpenRouter, Gemini, Ollama), not only OpenAI.
- So: one way of “calling the AI” that many providers support; you can switch providers by changing the URL and key.

---

## Day 4 — Tokens and “memory”

**What you did:** You used **tiktoken** to see how your sentence is turned into **tokens** (chunks the model actually reads). You also saw that the model has **no memory** between calls.

**In plain terms:**
- **Tokens** are the pieces of text the model works with (often a few characters or a word). Your phrase gets converted to a list of numbers (token IDs); the model only “sees” that.
- **Each request is separate.** The model does not remember your last message. If you want “memory,” you have to send the conversation history yourself in every request (which the course does with the `messages` list).

---

## Day 5 — A real business-style project: Company brochure

**What you did:** You built a **brochure generator**: give it a company name and website; it produces a brochure for clients, investors, or recruits.

**In plain terms:**
1. **Get links** from the main page (you used a scraper).
2. **Ask the AI** which links matter for a brochure (About, Careers, etc.) and get back a **structured list** (JSON).
3. **Fetch** the text from those pages.
4. **Ask the AI again** to turn all that text into a nice brochure.

So you combined: **web scraping** + **multiple AI calls** + **structured output** (JSON) to build one end-to-end product. That’s the same pattern used in real tools (e.g. research assistants, report generators).

---

## One-sentence takeaway

**Week 1:** You connect to an AI over the internet (or locally with Ollama), send it instructions and text in a standard “messages” format, get back text (or JSON); you used that to summarize web pages, suggest email subjects, and generate a company brochure from a website.
