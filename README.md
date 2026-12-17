# aayushtyagi.dev — portfolio

Static portfolio site. Plain HTML/CSS/JS, no build step, no dependencies.
The "Ask about my work" chat is backed by a small Cloudflare Worker so the
OpenAI API key never reaches the browser.

```
index.html   the whole site — markup, styles and script in one file
desk.jpg     hero photo
worker.js    Cloudflare Worker: holds the API key, talks to OpenAI
.nojekyll    tells GitHub Pages to serve files as-is
```

## 1. Deploy the site

Settings -> Pages -> Build and deployment -> Source: **Deploy from a branch**,
branch `main`, folder `/ (root)`. Save.

First build takes 1-3 minutes; the Actions tab shows it. Live at
`https://aayushtyagi1.github.io/myblog/`. Every push to `main` redeploys.

The site works fully at this point. Only the chat is inert until step 2.

## 2. Deploy the chat backend

1. **Get an API key.** platform.openai.com -> API keys -> Create.
   This is a *separate account from ChatGPT Plus* — a Plus subscription
   includes no API credits. Load $5 under Billing.

2. **Create the Worker.** dash.cloudflare.com -> Workers & Pages ->
   Create -> Worker. Name it e.g. `portfolio-chat`, deploy the hello-world,
   then Edit code, paste all of `worker.js`, Deploy.

3. **Set the variables.** Worker -> Settings -> Variables and Secrets:

   | Name | Type | Value |
   |---|---|---|
   | `OPENAI_API_KEY` | Secret | `sk-...` |
   | `ALLOWED_ORIGIN` | Text | `https://aayushtyagi1.github.io` |
   | `MODEL` | Text | `gpt-6-luna` (optional) |

   `ALLOWED_ORIGIN` is what stops other sites spending your credits.
   Leave it unset only while testing.

4. **Wire the page.** Copy the Worker URL
   (`https://portfolio-chat.<you>.workers.dev`), open `index.html`, and set it
   near the top of the `<script>`:

   ```js
   const API="https://portfolio-chat.<you>.workers.dev";
   ```

   Commit and push. The chat is live.

## Costs

Cloudflare Workers: 100,000 requests/day on the free tier.
OpenAI: roughly $0.0003 per question on `gpt-6-luna` — about 3,000 questions
per dollar. See https://developers.openai.com/api/docs/pricing

## Editing content

Everything is in `index.html`. Projects, experience and research are plain
`<div class="item">` blocks — copy one to add another. The chat's knowledge is
the `BIO` constant in `worker.js`; edit it there and redeploy the Worker.
Nothing else needs to change.

## Custom domain

Pages -> Settings -> Pages -> Custom domain. For an apex domain add four A
records at your registrar pointing at `185.199.108.153`, `185.199.109.153`,
`185.199.110.153`, `185.199.111.153`; for `www`, a CNAME to
`aayushtyagi1.github.io`. Then tick Enforce HTTPS once DNS resolves.
