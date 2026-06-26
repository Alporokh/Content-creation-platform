# Content Desk

Turn one structured content brief into a full content suite — blog post, social posts, a video kit, **real images**, and emails — using **Claude, ChatGPT, or Gemini**. Zero dependencies, one `index.html`, deployable to GitHub Pages.

---

## What it does

1. **Fill the brief** — a 10-section questionnaire (Module 01) based on the Master Content Brief: project basics, business goal, audience, SEO inputs, search intent, content requirements, brand voice, language rules, must-include, must-avoid. Autosaves to your browser.
2. **Pick your assistants** — choose who **writes**, who **checks**, and who makes **images**.
3. **Generate the suite** — select deliverables and generate them all from the one brief. Each result can be copied, downloaded as `.md`, regenerated, or run through a 3-expert **Check**.

The whole brief drives every prompt, so all outputs stay on-topic, on-audience, and in the right language variant (Ukrainian, Polish, English US/UK).

## Deliverables

| Deliverable | Type | Notes |
|---|---|---|
| **Blog post** | text | **Module 02** — the full 10-phase SEO writing system + 3-expert self-critique, returned in the exact 15-part order (intent -> outline -> meta -> article -> FAQ -> CTA -> schema -> self-review). |
| LinkedIn / X / Instagram / Facebook | text | Channel-native posts and threads. |
| **Video kit** | text | Timed vertical script + caption + a **Veo/Sora-ready text-to-video prompt** to paste into your video tool. |
| Visual prompts & alt text | text | Production-ready image prompts + alt text. |
| **AI images** | image | Generates **real images** from the brief via your image model. |
| Email sequence | text | Announcement + nurture emails. |

## Assistants (Claude / ChatGPT / Gemini)

Open **Assistants** in the sidebar to set three roles:

- **Writer** — Claude, ChatGPT, or Gemini. Drafts every text deliverable.
- **Reviewer** — Claude, ChatGPT, or Gemini. Powers the **Check** button, which critiques each draft as an SEO Manager, an Editor, and the Client, then gives a ship/revise verdict.
- **Images** — Gemini or ChatGPT. Generates the actual images.

Mix freely — e.g. **write with Claude, check with Gemini, render images with ChatGPT**.

### Keys & how calls are made
Bring your own API key per provider. Keys live in **your browser only** (localStorage) and go straight to each provider — there is no backend.

- **Claude (Anthropic)** and **Gemini (Google)** run **directly in the browser** reliably.
- **ChatGPT (OpenAI)** often **blocks direct browser calls (CORS)**. It's included anyway, and when a call is blocked the result falls back to **Copy prompt** so you can paste it into ChatGPT — or route OpenAI through a small proxy.

### Model names
Every model name is editable under **Assistants -> Advanced**. Defaults are current as of mid-2026:

| Provider | Text default | Image default |
|---|---|---|
| Claude | `claude-sonnet-4-6` | — |
| ChatGPT | `gpt-5.5` | `gpt-image-2` |
| Gemini | `gemini-2.5-flash` | `gemini-2.5-flash-image` |

Model names change often — if a call 404s on the model, update it here to whatever your account supports.

> **Video:** live video rendering (Veo/Sora) is async, access-gated, and costly, so it isn't run in-browser. The **Video kit** instead gives you a ready-to-paste generation prompt for your video tool. Ask if you want a dedicated live-Veo module later.

## Run it

**Locally:** open `index.html` in a browser. That's it.

**GitHub Pages:**
1. Create a repo and add these files.
2. Settings -> Pages -> deploy from `main`, root.
3. Visit `https://<you>.github.io/<repo>/`.

No build step, no dependencies, no server.

## Privacy
Your brief and keys never leave your browser except as direct API calls to the provider you chose. Clearing site data wipes everything.

## Extending it
Add a new deliverable by pushing one object to the `GENERATORS` array in `index.html`:

```js
{ id:"newsletter", group:"Email", icon:"*", label:"Newsletter", kind:"text",
  desc:"Weekly roundup.",
  build(b){ return { max:2000, system:"You are...", user: briefContext(b) + "\n\n---\nTASK - ..." }; } }
```

Set `kind:"image"` to have the writer return a JSON image plan that the image provider renders. `briefContext(b)` injects the full brief into any prompt.

## License
MIT — see `LICENSE`.
