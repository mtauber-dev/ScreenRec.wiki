# Claude and Local Model

ScreenRec uses an AI model for two pieces of writing:

- the **WhatsApp message** in [[Video Mode]]: always the local model (Ollama) if it's running;
- the **instructions in a guide** in [[Document Mode]]: Claude or the local model, your choice.

Everything else (transcription, cutting, zooming, screenshots) runs on your PC without any model
service.

## Choosing

Review window → **⚙ Settings** → **Who writes the documents**:

- **Claude**: best results. It opens each screenshot and names the exact button, link or field you
  clicked. **The transcript and the screenshots are sent to Anthropic.**
- **Local model (Ollama)**: everything stays on your PC. Simpler wording, and slower on most PCs.

The choice is saved as `guide_writer` in [[Settings Reference]].

If the chosen writer isn't available, ScreenRec falls back: Claude → local model → your own
narration.

## Setting up Claude

ScreenRec uses Claude through **Claude Code**, with your own Claude sign-in:

1. Install Claude Code: <https://claude.com/claude-code>.
2. Open a terminal, run `claude` once, and sign in.
3. Restart ScreenRec.

**⚙ Settings** shows "✓ Claude Code is installed" when it's found.

ScreenRec runs Claude Code in the background, allowed only to **read** files (the screenshots). It
can't edit files, run commands or browse the web. Usage counts against your Claude plan.

## Setting up the local model

1. Install Ollama: <https://ollama.com>.
2. In a terminal: `ollama pull qwen2.5:3b` (about 2 GB).

ScreenRec starts Ollama by itself when it needs it. To use a different model, change `ollama_model`
(and `ollama_url` if Ollama runs elsewhere) in [[Settings Reference]].
