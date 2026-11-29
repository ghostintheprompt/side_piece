# side_piece

"Cynthia," a local-first AI executive assistant (React/Vite + Node/Express + Firebase + local Ollama), genuinely useful for Michael's film production — call intake, message triage, logistics. A real, active production tool, not a cyber-portfolio piece.

Moved here 2026-10-11 from the shared root `CLAUDE.md`, which used to carry every workspace's detail in one file. Nothing below changed, just the location.

## Current state

- Ollama installed (0.33.2, native MLX backend on Apple Silicon since 0.19). Local models pulled: `qwen3.5:9b` (the right-sized pick for this Mac's 16GB unified memory, ~6.6GB quantized — replaced the dated `llama3.2:3b` the repo shipped with) and `qwen2.5-coder:7b` (offline coding, his request).
- `ollama/Modelfile` and `package.json`'s `ollama:pull` script updated to the new model. **The `SYSTEM` prompt (Cynthia's 1960s-noir-secretary persona) is untouched and must stay that way** — Michael was explicit: never sanitize the tone, he fine-tunes it himself over time. Don't "clean up" or professionalize it without being asked.
- `npm install` run, a critical `websocket-driver` vuln fixed via `npm audit fix` (no breaking changes); 9 moderate ones remain, left alone.
- Verified end-to-end for real: `ollama run cynthia` holds character correctly; the actual `voice:simulate` → `/api/voice/local-message` pipeline correctly extracted caller name, callback number, urgency, and requested action from a realistic film-production call, with the memo and suggested reply both written in Cynthia's voice.

**Open question, needs Michael's call, not a technical one:** should Cynthia answer *external* callers (real production contacts — crew, vendors, actors) in the same in-character persona, or does the external-facing voice need to be more professional while keeping the brand? This matters once real phone integration is built — the app-interaction persona and the "answers real people's calls" persona don't have to be the same voice.

**Phone/call-answering path — decided direction, not yet built:** the repo's own `CYNTHIA_CALL_ANSWERING_WORKFLOW.md` scopes a Twilio-based path (~$1-10/month, the only paid piece in the whole stack — everything else is already local/free). Michael wants free + no VoIP. Proposed alternative, not yet built: **Google Voice** (free number, free voicemail transcription to Gmail) → a local script watches for new transcripts → feeds them into the same local Ollama Cynthia summarization path → files into Side Piece. Achieves the doc's own recommended "Mode 1" (receptionist takes a message and writes it up) at zero cost. Tradeoff, stated plainly: no live in-character conversation with callers (that needs Twilio Media Streams, which costs money) — callers hear Google Voice's generic greeting, not Cynthia's. If a live demoable conversation matters more than $0 cost, the ~$2/month Twilio path is the honest answer instead.
- [ ] Build the Google Voice → transcript-watcher → Cynthia pipeline (or the Twilio path, if he decides live conversation matters more than free).
- [ ] Resolve the external-caller persona question above before wiring up real incoming calls.
- [ ] Push status unverified as of this file's move — same credential-dependent workflow as everywhere else; check before assuming.
