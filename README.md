# Ayma Compute

Ayma Compute builds custom AI agents shaped by your data and workflows, for support, sales and operations. Draft your agent blueprint.

## Features
- Responsive single-page site
- Agent Builder: creates a blueprint and starter prompt (it does not train or run an AI agent)
- Contact form that opens WhatsApp or email
- Blogger theme included

## Files
| File | Purpose |
|---|---|
| `index.html` | Website for GitHub Pages |
| `blogger/ayma-compute-blogger-theme.xml` | Blogger theme |
| `.nojekyll` | Serves files without Jekyll processing |

## Publish with GitHub Pages
1. Create a public repository, for example `ayma-compute`.
2. Upload the contents of this folder to the repository root.
3. Open **Settings > Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
5. After a few minutes the site is at `https://YOUR-USERNAME.github.io/ayma-compute/`.

## Contact setup
In `index.html` (and the Blogger theme), edit:

```js
var AYMA = { email: "", whatsapp: "" };
```

These values are publicly visible. Never add API keys or passwords.
