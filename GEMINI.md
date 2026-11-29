# side_piece

"Cynthia," a local-first AI executive assistant (React/Vite + Node/Express + Firebase + local Ollama), built for Michael's film production — call intake, message triage, logistics. A real production tool, not a cyber-portfolio piece.

Moved here 2026-10-11 from the shared root `GEMINI.md` (formerly `CLAUDE.md`).

## Current state

- Ollama installed (native MLX backend on Apple Silicon). Local models pulled: `qwen3.5:9b` (sized for 16GB unified memory, ~6.6GB quantized — replaced `llama3.2:3b`) and `qwen2.5-coder:7b`.
- `ollama/Modelfile` and `package.json`'s `ollama:pull` script updated to the new model. **The `SYSTEM` prompt (Cynthia's 1960s-noir-secretary persona) is untouched and must stay that way** — never sanitize, professionalize, or rewrite the persona tone unless explicitly asked by Michael.
- `npm install` run, critical `websocket-driver` vulnerability fixed via `npm audit fix`.
- Verified end-to-end: `ollama run cynthia` holds character; `voice:simulate` -> `/api/voice/local-message` extracts caller name, callback number, urgency, and requested action from a film-production call, producing both memo and suggested reply in Cynthia's voice.

**Open product decision (Michael's call, not a technical one):** whether Cynthia should answer *external* callers (crew, vendors, actors) in full in-character persona or use a straighter external voice while keeping the internal persona.

**Phone/call-answering path:** `CYNTHIA_CALL_ANSWERING_WORKFLOW.md` scopes a Twilio Media Streams path (~$1-10/month for live voice) alongside a $0 no-VoIP alternative (Google Voice voicemail transcription to Gmail -> local transcript watcher -> local Ollama Cynthia summarization -> Side Piece intake).
- [ ] Build the Google Voice -> transcript-watcher -> Cynthia pipeline (or Twilio path if live conversation outweighs $0 cost).
- [ ] Resolve external-caller persona before wiring live incoming calls.
