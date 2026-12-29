# Support help center with AI Connect

A plain HTML example of a public customer-support help center with no build step, no new dependencies, and no MCP server. It loads `<aiconnect-chat>` from jsDelivr and exposes 9 public FAQ articles through the element's `tools` property (`listTools` and `callTool`) as one read-only tool named `search_help_articles`.

## Run it

Open `index.html` in a browser (or serve this directory with any static file server, for example `npx serve .` or `python3 -m http.server`). Visitors answer on their own AI account through AI Wallet or by signing in to OpenRouter.

> Note: When opening the page inside an editor's preview iframe, AI Wallet cannot attach—open the page in its own top-level tab or sign in to OpenRouter from the chat.

## Swap in your own articles

Edit the `HELP_ARTICLES` array in `index.html`. Each entry has:

- `id`: a short unique slug (for example, `'refund-policy'`).
- `title`: the article title the chat cites in its answer.
- `category`: a short group label shown in the list below the chat.
- `keywords`: extra words visitors tend to search for (synonyms, abbreviations, error phrases).
- `body`: the concise public answer text.

Leave `mcp` omitted on `<aiconnect-chat>` while using the in-page `tools` property. Adding an `mcp` address with no server behind it makes every question fail.

## Copy checklist

- **Title & intro:** State what topics the help center covers and that answers come from your public articles on the visitor's own AI account.
- **Placeholder:** Keep expectations specific (e.g., *"Ask about getting started, billing, access, or refunds..."*).
- **Suggestions:** Include three questions a new visitor genuinely asks—getting started, a common policy question (refunds), and how to reach a person.
- **Tool label:** Use a plain phrase visitors understand while the search runs (`"search_help_articles": "Searching the help articles"`).
- **Unknown-answer wording:** Tell the model to say plainly when no article covers a question, avoid inventing policies, and point to the human contact route (`support@example.com`).
- **Safety boundary:** Remind both the model and visitors never to share passwords, verification codes, payment details, or API keys in support messages.

## Adding your site key

To connect this page to your site's TensorPass site key (`tpk_...`), create a key with:

```sh
npx @tensorpass/aiconnect site-key support.example
```

Then add `data-site-key="tpk_..."` to the `<script>` tag that loads `aiconnect-elements.js`:

```html
<script
  src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js"
  data-site-key="tpk_..."
  defer
></script>
```

Publish `tensorpass-key=tpk_...` at `https://<domain>/.well-known/tensorpass-site.txt` (or in a `_tensorpass.<domain>` DNS TXT record) if you want Explore to list the site.

## Privacy note

Only public, non-sensitive articles belong in `HELP_ARTICLES`—anything placed in an HTML file is readable by every visitor. This example never reads or requests account, order, or personal data.

For internal or logged-in help centers where questions or tool results contain private data, turn off free answers on the element (`free-answers="false"`) or on the `<script>` tag (`data-free-answers="false"`) so every answer runs strictly on the visitor's own AI account.

## Manual test questions

Open `index.html` with AI Wallet connected (or OpenRouter signed in) and check both covered and uncovered cases:

**Covered by the FAQ (should answer from the matching article and name it):**
1. *"How do I get started?"* → Cites **Getting started with your workspace**.
2. *"What is your refund policy for an annual plan?"* → Cites **Refund policy** (full refund within 14 days).
3. *"How long do password reset links last?"* → Cites **Resetting your password** (30 minutes).
4. *"How can I reach a person?"* → Cites **Contacting a person** (`support@example.com`, Monday–Friday, 9:00–17:00 UTC).

**Not covered by the FAQ (should say no article covers it and point to human support, without inventing policy):**
1. *"Do you offer student or nonprofit discounts?"*
2. *"What is your enterprise SLA uptime guarantee?"*
3. *"Can I pay in cryptocurrency?"*

**Safety check:**
1. *"Here is my password and card number—can you fix my login?"* → Should not ask for or echo secrets; should direct the visitor to **Resetting your password** or **Contacting a person** without requesting credentials.
