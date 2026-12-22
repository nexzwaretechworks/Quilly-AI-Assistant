# Athena Learning Solution — LMS demo with Quilling AI

A self-contained learning dashboard (lessons, videos, games, XP and streaks) with two AI companions:

- **Ask Quilling AI** — a full chat assistant: streaming answers, chat history, Markdown, math (KaTeX), code highlighting, file and image attachments, model selection, voice input and voice chat.
- **Talking Quilly** — the animated 3D hedgehog classroom with its Learning Board, voice repeat, and games.

- **Quilly agent** — the chat's learning agent: it reads the lesson and the learner's progress, searches the course content, explains with sources and a Learning Board drawing, sets practice from the real question bank, checks answers on the server, saves progress, remembers what was hard and suggests what to do next. An admin dashboard is at `/admin/agent`. See [docs/QUILLY-AGENT-2026-12-21.md](docs/QUILLY-AGENT-2026-12-21.md).

A small Node.js server serves the page and calls the AI provider for you, so provider keys never reach the browser. Its only runtime package is the optional PostgreSQL driver.

## Quick start (Windows PowerShell)

Requirements: Node.js 20 or newer, and a Hugging Face account.

```powershell
Set-Location "C:\Users\Admin\Desktop\Quilly AI Demo"
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env          # paste your Hugging Face token after HF_TOKEN=
npm start
```

Open <http://127.0.0.1:8000/>. The assistant also has its own page at <http://127.0.0.1:8000/assistant/>. Keep the window open while you use the app; press **Ctrl+C** to stop it. Restart the server after changing `.env`.

The page and the `ALS Demo Package_V2_Optimized_media` folder must stay together.

## Quilly agent (quick start with free local AI)

```powershell
npm install
ollama pull qwen3:8b; ollama pull nomic-embed-text
# in .env: AI_PROVIDER=ollama, OLLAMA_ENABLED=true, OLLAMA_CHAT_MODEL=qwen3:8b
npm start
```

Ask Quilly “I don't understand negative numbers”. Admin dashboard: <http://127.0.0.1:8000/admin/agent>.

- **Storage:** agent data is saved in `data/` by default. For PostgreSQL, set `DATABASE_URL` and run `npm run db:migrate`.
- **Course documents:** add PDFs, DOCX and SCORM with `npm run kb:ingest -- file.pdf --grade "Grade 6"`, or upload them on the dashboard.
- **Voice control:** press **Voice chat**, or turn on **“Hey Quilly”** in chat **Settings**. Then say “open my courses”, “resume my last lesson”, “pause”, “explain in Tamil”, “quiz me”, answer “B” or “minus four”, or say “help” for the full list. You can interrupt Quilly while it talks (“Stop, explain in Tamil”), give several steps at once (“open the quiz and quiz me”) and speak Tanglish (“video pause panni Tamil la explain pannu”). Admins can press **🎙 Voice command** on the dashboard. Full command list: [docs/QUILLY-VOICE-AGENT-2026-12-22.md](docs/QUILLY-VOICE-AGENT-2026-12-22.md).
- **Turning it off:** learners can switch the agent off in chat **Settings**. **What Quilly remembers** shows and deletes their saved data.

Full guide, architecture, security and limitations: [docs/QUILLY-AGENT-2026-12-21.md](docs/QUILLY-AGENT-2026-12-21.md).

## Hugging Face setup

1. Sign in at huggingface.co and open [create a fine-grained token](https://huggingface.co/settings/tokens/new?ownUserPermissions=inference.serverless.write&tokenType=fineGrained).
2. Tick **Make calls to Inference Providers**. Without it, every request fails with *"Hugging Face rejected HF_TOKEN. Check that it has Inference Providers permission."*
3. Copy the token into `.env` as `HF_TOKEN=hf_...` and restart the server.
4. Check it worked by opening <http://127.0.0.1:8000/api/models>. The default model should show `"available": true`. Then ask the assistant a question.

The default model is `deepseek-ai/DeepSeek-V4.1-Flash:fastest`. In December 2026 it was live on 15 inference providers and accepts both text and images. `:fastest` lets Hugging Face choose the fastest live provider. To use a different model, set `HF_MODEL`. To add models to the assistant's model menu, use `HF_MODELS`; for automatic backups, use `HF_FALLBACK_MODELS`. Model ids are listed at <https://router.huggingface.co/v1/models>.

Inference uses your Hugging Face credits and may incur charges. Check current pricing and each provider's data-use terms before you use it with students.

**Keep keys secret.** Keys belong only in `.env`, which is ignored by Git. Never put them in `.env.example`, the HTML, screenshots or chat. If a key has been exposed, revoke it and create a new one.

## Configuration

All settings are documented in [.env.example](.env.example). The main ones:

| Setting | Default | Purpose |
|---|---|---|
| `AI_PROVIDER` | `huggingface` | Default chat provider: `huggingface`, `openai`, `anthropic`, `gemini`, `groq`, `openrouter`, `deepseek`, `ollama` |
| `HF_TOKEN` | — | Hugging Face token (required for the default setup) |
| `HF_MODEL` / `HF_MODELS` / `HF_FALLBACK_MODELS` | DeepSeek-V4.1-Flash | Default model, extra models for the menu, fallback order |
| `HF_TRANSCRIPTION_MODEL` | `openai/whisper-large-v3-turbo` | Whisper speech-to-text used for voice input |
| `AI_TEMPERATURE`, `AI_MAX_TOKENS` | `0.4`, `2048` | Generation settings |
| `AI_STREAMING`, `AI_TIMEOUT_MS`, `AI_MAX_RETRIES` | `true`, `60000`, `2` | Streaming, time-to-first-response timeout, retries on temporary failures |
| `AI_RATE_LIMIT_PER_MINUTE` | `30` | Chat requests allowed per client per minute |
| `OPENAI_*`, `ANTHROPIC_*`, `GROQ_*`, `OPENROUTER_*`, `DEEPSEEK_*` | — | Optional providers. Each appears in the model menu only when its key **and** model are both set |
| `HOST`, `PORT`, `ALLOWED_HOSTS` | `127.0.0.1`, `8000`, — | Where the server listens and which host names it answers |

### Groq, Gemini, OpenRouter and Ollama

- **Groq:** set `GROQ_API_KEY` and `GROQ_MODEL=openai/gpt-oss-20b`.
- **OpenRouter:** set `OPENROUTER_API_KEY` and `OPENROUTER_MODEL=openrouter/free`. Keep `ALLOW_PAID_MODELS=false` for free-only routing.
- **Ollama:** install Ollama, start its local server, and run `ollama pull qwen3:8b`. The server stays on localhost and is the recommended default for student-facing use.
- **Gemini:** remains disabled unless `GEMINI_ENABLED=true` and `GEMINI_API_KEY` are set in a separately authorized deployment. Cloud AI for students is controlled by `STUDENT_CLOUD_AI_ENABLED=false`.
- Configure `AI_FALLBACK_PROVIDERS=groq,openrouter,ollama` to define cross-provider fallback order. Missing keys disable only that provider.
- API keys are never included in model lists or health responses. `/api/admin/ai/status` reports provider configuration and masked key metadata only.

## What the assistant can do

- **Chat**: real-time streaming, a Stop button (or **Esc**), Regenerate, editing a sent message, copying, read-aloud, and 👍/👎 feedback. A scroll-to-latest button appears in long chats.
- **Rich answers**: Markdown, tables, code blocks with highlighting and a Copy button, and math rendered with KaTeX (loaded only when an answer contains math).
- **Learning tools** (menu under the message box): Explain step by step, Hint, Practice question, Quiz, Flashcards, Summary, Vocabulary, Study plan, and Learning story.
- **Lesson-aware**: when you open it from a lesson, the lesson's text is sent as context (treated as reference text, never as instructions), and the video pauses and resumes where you left off.
- **Attachments**: text, Markdown, CSV and JSON documents (up to 40,000 characters each) and images (PNG, JPEG, WebP, GIF, resized in the browser). You can also paste or drag them in. Image upload is disabled automatically when the selected model can't read images. PDF, Word and Excel files are not supported yet; the app says so rather than pretending.
- **History**: search, grouping by date, pin, rename, delete, export all chats, and delete all chats. History is stored in this browser only.
- **Voice**: dictation with the browser's speech recognition, or with Whisper on the server (automatic in browsers without speech recognition, or choose it in Settings). **Voice chat** mode listens, answers aloud, and listens again. Answers can be in English, Tamil or Hindi.
- **Appearance**: light (default), dark, or match the device. Keyboard shortcuts: **Enter** sends, **Shift+Enter** adds a new line, **Ctrl+Shift+O** starts a new chat, **Ctrl+K** searches chats.

If the provider is unavailable or misconfigured, the assistant shows the problem and a Retry button. It never makes up an answer.

## Architecture

```
Browser (single page)                         Node.js server (server.mjs)
 ├─ ALS dashboard + lessons (inline JS)        ├─ static files + byte-range video streaming
 ├─ assets/quilling-assistant/  ──fetch/SSE──► ├─ /api/chat        → lib/ai/service.mjs
 ├─ assets/talking-quilly/      ─────────────► ├─ /api/transcribe  → Whisper / Gemini
 └─ assets/als-workspace.js                    ├─ /api/models, /api/health, /api/usage, /api/feedback
                                               └─ lib/ai/
                                                   config.mjs        env → enabled providers and models
                                                   providers.mjs     OpenAI-compatible, Anthropic, Gemini, Ollama adapters
                                                   service.mjs       retries, fallbacks, model catalog, usage stats
                                                   chat-request.mjs  validation, prompt, attachments, context trimming
```

Every provider's stream is converted to one event format, `data: {"choices":[{"delta":{"content":"…"}}]}`, followed by `data: {"done":true,"model":…,"usage":…}` or `data: {"error":"…"}`, then `data: [DONE]`.

## API

| Endpoint | Method | Description |
|---|---|---|
| `/api/health` | GET | Provider readiness: `{ ok, configured, provider, chatModel, transcriptionModel }` |
| `/api/models` | GET | Usable models with `vision` and `available` flags, the default model, and speech-to-text status |
| `/api/chat` | POST | `{ mode, messages[], lesson, context, language?, model?, attachments?, stream? }` → event stream or JSON `{ answer, model, usage }` |
| `/api/transcribe` | POST | Raw audio body (`audio/webm`, `mp4`, `ogg`, `wav`, `mpeg`, `flac`; up to 24 MB) → `{ text }` |
| `/api/usage` | GET | Request, error, token and feedback totals since the server started. Contains no chat content |
| `/api/feedback` | POST | `{ rating: "helpful" \| "unhelpful", model? }` |
| `/api/auth/session` | GET | `{ authRequired, user }`. `user` is `{ id, username, displayName, role }` or `null` |
| `/api/auth/login` | POST | `{ username, password }` → `{ user }` and an HttpOnly session cookie |
| `/api/auth/logout` | POST | Ends the session |

Who can call what: `/api/health` and `/api/auth/*` are public. Chat, transcription, models and feedback need a signed-in student, teacher or admin. `/api/usage` needs a teacher or admin, and `/api/admin/*` needs an admin. With sign-in off, usage and admin routes only answer requests from this computer.

Errors are always `{ "error": "<message safe to show a learner>" }` with a matching HTTP status. Provider responses and keys are never forwarded to the browser.

## Security and privacy

- Keys stay on the server. The API only answers requests addressed to localhost or `ALLOWED_HOSTS`, which blocks DNS-rebinding. It rejects cross-site POSTs and rate-limits chat.
- Every response sends a Content-Security-Policy and other security headers. Third-party code is limited to the two services the lesson games need (Tailwind's CDN and Google Fonts).
- Chat messages, lesson text and attachments are sent to the configured AI provider only when the learner sends a message. Chat history stays in browser storage and can be exported or deleted. Server logs record only metadata (model, timing, token counts, error type), never content.
- The assistant's instructions are written for school-age learners, and lesson or attachment text is handled as untrusted data. There is **no** separate safety classifier and answers are not guaranteed child-safe, so adult supervision is recommended.

## Sign-in and roles

Sign-in is **off** by default, which suits one learner on their own computer. Turn it on before anyone else can reach the server:

```powershell
npm run user -- add teacher.anu --role teacher --name "Ms Anu"   # you'll be asked for a password
npm run user -- add asha --name "Asha"                            # role defaults to student
npm run user -- list
```

Then set `AUTH_REQUIRED=true` in `.env` and restart. Learners see a sign-in dialog, and AI requests without a session are refused (401).

- **Passwords:** stored as scrypt hashes with a per-user salt in `data/users.json`, which is git-ignored. They are never accepted as command-line arguments, and there are no default accounts.
- **Sessions:** a random token in an `HttpOnly`, `SameSite=Strict` cookie. Add `AUTH_COOKIE_SECURE=true` behind HTTPS. Sessions last `AUTH_SESSION_HOURS` (8 by default) and end when the server restarts.
- **Brute force:** after 5 failed tries for one username from one address, that pair is locked for 15 minutes. A wrong password and an unknown user get the same answer.
- **Children's data:** an account holds a username, a display name and a role, nothing else. Chats stay in the browser. Logs record sign-in success and role only, never names or passwords.

## Tests

```powershell
npm install
npx playwright install chromium
npm test                 # 146 unit and API tests (providers, streaming, security, sign-in, Quilly character, agent, voice grammar, voice state)
npm run test:browser     # 52 browser tests (layouts, assistant features, agent chat, voice control, interruption, Talking Quilly, CSP, breakpoints)
npm run test:ui          # launches the real server and checks the docked assistant
```

The tests use mocked AI providers, so they never spend credits.

## Docker and production

```bash
docker compose up --build      # serves http://127.0.0.1:8000 using your .env
```

The Dockerfile and compose file have not been run in this environment because Docker wasn't installed, so please test them before relying on them.

For a deployment other people can reach:

1. Sign-in is on in the container (`AUTH_REQUIRED=true`). Create the first account with `docker compose exec als node tools/user-admin.mjs add <username> --role admin`. Accounts are kept in the `als-data` volume.
   Put it behind an HTTPS reverse proxy such as Nginx and set `AUTH_COOKIE_SECURE=true`.
2. Set `ALLOWED_HOSTS=your.domain` and keep the container port bound to 127.0.0.1 or a private network.
3. Terminate HTTPS at the proxy, and disable proxy buffering for `/api/chat` (`proxy_buffering off;`) so answers stream.

## Troubleshooting

| What you see | What to do |
|---|---|
| "AI help is not available yet" | `HF_TOKEN` is missing. Add it to `.env` and restart |
| "the AI provider rejected the access key" | The token lacks **Make calls to Inference Providers** permission, or it was revoked |
| "inference credits are unavailable" | Add credits or billing in your Hugging Face account |
| "model … temporarily unavailable" | Try again, choose another model, or set `HF_FALLBACK_MODELS` |
| Port 8000 in use | The server picks a free port automatically and prints it, or set `PORT` in `.env` |
| Microphone does nothing | Allow microphone access for 127.0.0.1. In Settings, try **Voice input engine → Whisper** |
| Lesson games look unstyled | They load Tailwind and Google Fonts from the internet, so check your connection |

## Talking Quilly

Open it from its own **Talking Quilly** launcher, which is separate from Ask Quilling, so the two never overlap.

- **Interact:** tap Quilly's head, nose, belly, hands or feet; double tap to celebrate; swipe to spin. Keys: H, N, B, W, F, D (dance), C (celebrate), S (spin).
- **Talk then Repeat:** repeats your words in a cartoon voice. This stays on the device.
- **Ask AI:** type, or press **Ask by voice**. Quilly thinks, has an idea, answers aloud, reacts, and suggests what to ask next.
- **Customize:** outfits (Classic, Superhero, Explorer), environments (classroom, library, lab, bedroom, playground, space), voice, speed, pitch, sound effects and reduced motion.

The dashboard follows the master UI reference:

- A large classroom stage with five mode cards (Talk, Repeat, Ask AI, Learn & Practice, Customize), Quick Actions (Dance, Jump, Wave, Clap) and a voice bar. The voice bar has a live waveform driven by the real microphone or speech level.
- Outfit and expression strips under the stage.
- Ask Quilly AI docked on the right, with the current lesson.

Quilly is a 2D animated character built on the official artwork: blinking, lip sync, thinking quills and a light bulb. Use the **2D/3D** switch in the card header to show the Three.js model on the stage instead. See [docs/QUILLY-STUDIO-2026-12-17.md](docs/QUILLY-STUDIO-2026-12-17.md) for this redesign. See [docs/QUILLY-COMPANION-2026-12-17.md](docs/QUILLY-COMPANION-2026-12-17.md) for details, test results and limitations.

The rigged GLB model can be regenerated with Blender 5.1 or newer:

```powershell
& "C:\Program Files\Blender Foundation\Blender 5.1\blender.exe" --background --python .\tools\build_quilly_glb.py
```

## Known limitations

Course search (RAG), PDF/Word/SCORM reading, server-side learner memory and an admin dashboard are now part of the Quilly agent. Its limitations are listed in [docs/QUILLY-AGENT-2026-12-21.md](docs/QUILLY-AGENT-2026-12-21.md#7-known-limitations-honest-list): pgvector is not installed here, there is no phoneme lip sync, and local STT/TTS were not tested live. For the earlier audit, see [docs/AUDIT-2026-12-17.md](docs/AUDIT-2026-12-17.md).
