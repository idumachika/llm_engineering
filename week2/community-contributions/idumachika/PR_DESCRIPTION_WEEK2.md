## Week 2 exercise: Technical Tutor (full prototype)

### Summary
Full prototype of the Week 1 technical Q&A: Gradio UI, streaming, system prompt for expertise, model switching, and one tool (current time).

### What's included
- **Gradio ChatInterface** with model dropdown (OpenRouter: gpt-4o-mini, claude-3-haiku; Ollama: llama3.2).
- **Streaming** responses (streaming path in notebook; UI uses full response for compatibility).
- **System prompt** for technical tutor (Python, software engineering, data science, LLMs).
- **Tool**: `get_current_time` — ask "What time is it?" to see tool use.
- Uses **OpenRouter** for cloud models; optional **Ollama** for local.

### Checklist
- [x] Only changes under community-contributions
- [x] Gradio UI, streaming, system prompt, model switch, tool
- [ ] Notebook outputs cleared or minimal (please check before merge)
