# Ask about Garrett: chat worker

A Cloudflare Worker that powers the "Ask about me" chat on the portfolio. It keeps the DeepSeek API key secret, adds Garrett's profile as the system prompt, and streams the answer back as plain text.

## Deploy

```bash
cd chat-worker
npx wrangler login                        # skip if already logged in
npx wrangler secret put DEEPSEEK_API_KEY  # paste the key when asked
npx wrangler deploy
```

Wrangler prints the worker URL, for example `https://ask-garrett.<your-subdomain>.workers.dev`. Put that URL in `CHAT_ENDPOINT` near the bottom of `index.html`. The chat button stays hidden until it is set.

## Edit what the bot knows

Everything is in `src/profile.js`. Edit it, then run `npx wrangler deploy` again. Treat it as public: the repo is public, and visitors can ask the bot to repeat it.

## Guard rails

- Only requests from `ALLOWED_ORIGINS` in `wrangler.toml` are accepted. Add `http://localhost:8000` there to test locally.
- 10 questions per minute per visitor IP (Cloudflare rate limiting binding).
- At most 12 messages of 1,000 characters each per request, and 400 tokens per answer.
- Set a monthly spending limit in the DeepSeek dashboard as a backstop.
