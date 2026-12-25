<p align="center">
  <img src="./assets/store-logo-300x300.png" alt="ThreadShelf Logo" width="88" height="88" />
</p>

<h1 align="center">ThreadShelf — Local-First AI Chat Folders, Offline Reader &amp; Clean KaTeX PDF Exporter</h1>

<p align="center">
  <strong>Organize ChatGPT, Claude, and Google Gemini conversations into one 100% local workspace — and export clean Obsidian Markdown &amp; A4 Print-to-PDF research briefs with intact KaTeX math, wrapped code blocks, diagrams, and AI-generated images.</strong>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/ccfdclcpnechkaflcbddpendhjfckcng"><strong>Install on Chrome Web Store</strong></a> ·
  <a href="https://microsoftedge.microsoft.com/addons/detail/alepdangghlfcanogmgdojolaklmlkmc"><strong>Install on Microsoft Edge</strong></a> ·
  <a href="https://addons.mozilla.org/en-US/firefox/addon/threadshelf/"><strong>Install on Mozilla Firefox</strong></a> ·
  <a href="https://threadshelf.pages.dev/"><strong>Website &amp; Guides</strong></a> ·
  <a href="https://youtu.be/kdPkAypVR9U"><strong>Watch 28s Demo</strong></a>
</p>

<p align="center">
  <sub>100% local browser storage (<code>chrome.storage.local</code>) · Zero cloud sync · Zero analytics · Zero <code>&lt;all_urls&gt;</code> · No monthly subscriptions</sub>
</p>

---

## Watch the 28-Second Demo

<p align="center">
  <a href="https://youtu.be/kdPkAypVR9U">
    <img src="./assets/01-capture-obsidian-studio.png" alt="ThreadShelf v1.2 Capture & Export Demo" width="820" />
  </a>
</p>

> **Official documentation, public guides, and issue tracker for ThreadShelf.**  
> Looking to report a DOM break after a ChatGPT, Claude, or Gemini UI update, or suggest a `v1.3` export template? [Open an Issue](../../issues).

---

## Why ThreadShelf?

Most browser extensions for organizing AI conversations either require creating a third-party cloud account, request broad `<all_urls>` host permissions, inject fragile HTML wrappers into ChatGPT's native sidebar (breaking on every redesign), or charge `$8–$15/month` subscriptions.

**ThreadShelf** takes a strictly **local-first, one-time ownership** approach:

| Everyday AI Pain Point | How ThreadShelf (`v1.2.0`) Solves It Locally |
| :--- | :--- |
| **Broken KaTeX copy-paste (`E=mc2E = mc^2`)** | Extracts raw TeX directly from `<annotation encoding="application/x-tex">` into clean inline `$...$` and display `$$...$$` math for Obsidian, Notion & GitHub |
| **Clipped code blocks & dropped AI images in PDFs** | Formats soft-wrapped dark code frames with language tags, sanitized diagrams, and embedded offline-safe WebP AI images onto crisp A4 Print-to-PDF sheets |
| **Noisy 20-turn chats full of draft prompts** | **Selective Turn Picker** & **AI answers only** clean report toggle — export only the answers that matter |
| **Fragmented histories across 3 AI tools** | Unifies **ChatGPT (`chatgpt.com`)**, **Claude (`claude.ai`)**, and **Google Gemini (`gemini.google.com`)** into one local folder shelf with tags, notes, instant offline full-text search & an **Offline Reader** |
| **Fragile sidebar DOM hacks** | Runs from a toolbar Popup + an isolated **Shadow-DOM Floating Quick Shelf** — never mutates native ChatGPT, Claude, or Gemini sidebars |
| **Cloud lock-in & recurring monthly fees** | `100%` local `chrome.storage.local` · Generous Free Forever core + optional **`$9` one-time Lifetime Pro** (3 devices, zero subscription) |

---

## Clean A4 Print-to-PDF & Selective Turn Export

<p align="center">
  <img src="./assets/03-clean-pdf-export.png" alt="ThreadShelf Clean A4 Print-to-PDF Output with Diagrams, Code & KaTeX" width="820" />
</p>

<p align="center">
  <img src="./assets/05-selective-turns-and-reader.png" alt="ThreadShelf Selective Turn Export & Offline Reader" width="820" />
</p>

---

## Transparent Free Forever vs. One-Time Pro Pricing

### Free Forever (`$0`, no account required)
- Unlimited clean **Markdown (`.md`)** exports across ChatGPT, Claude, and Google Gemini (intact KaTeX & fenced code languages)
- Unlimited **A4 Print-to-PDF** Executive Research Brief exports
- Up to **5 local folders** with instant offline full-text search, **Offline Reader**, and offline PDF re-export
- Up to **3 reusable prompts** with 1-click insertion from the Popup or Floating Quick Shelf
- Unlimited saved thread snapshots, custom tags, and quick notes

### ThreadShelf Pro (`$9` Early Bird / `$12` Regular — One-Time Lifetime Payment)
- **Selective Turn Export** (cherry-pick exact messages), **AI-answers-only** clean reports, and **branding-free PDFs**
- **Unlimited nested subfolders** (filtering or exporting a parent folder automatically includes nested children)
- **Obsidian YAML frontmatter** (`title`, `platform`, `conversation_id`, `source_url`, `exported_at`, `folder`, `tags`) for Obsidian Properties & Dataview
- **Bulk Folder `.ZIP` Export** (100% client-side ZIP assembly straight into your Obsidian vault)
- **Unlimited Cross-Platform Prompt Vault** with dynamic `{{variable}}` placeholders across ProseMirror, Lexical, Quill, and textarea composers
- **Full Local JSON Workspace Backup & Restore** across browsers and machines
- Activates on up to **3 devices** via [Polar.sh](https://buy.polar.sh/polar_cl_0X2Ezi8sOa5Py71mwtp9S0jhVgyi2zsoY4KAv0ksBIh) (`TSHF-XXXX-XXXX-XXXX`), self-serve device deactivation, 14-day refund guarantee.

---

## Minimal Manifest V3 Permissions & Privacy

| Permission / Host | Why It Is Requested |
| :--- | :--- |
| `storage` | Saves folders, notes, tags, prompts, and offline snapshots strictly in `chrome.storage.local` |
| `activeTab` & `scripting` | Reads the active AI conversation DOM only when you explicitly click Save or Export |
| `chatgpt.com`, `claude.ai`, `gemini.google.com` | Scoped exclusively to the 3 supported AI chat web apps (never requests `<all_urls>`) |
| `api.polar.sh` | Contacted **only** if you voluntarily enter a Pro license key to activate or validate your key |

Full Privacy Policy: [https://threadshelf.pages.dev/privacy.html](https://threadshelf.pages.dev/privacy.html)

---

## Official Guides & Comparisons

- [Export ChatGPT, Claude & Gemini to Obsidian (YAML & KaTeX Guide)](https://threadshelf.pages.dev/guides/export-ai-chats-to-obsidian.html)
- [Export ChatGPT to Clean A4 PDF & KaTeX Markdown](https://threadshelf.pages.dev/guides/export-chatgpt-pdf-katex.html)
- [Export Claude (`claude.ai`) Conversations to Clean PDF & Markdown](https://threadshelf.pages.dev/guides/export-claude-to-pdf-markdown.html)
- [Export Google Gemini (`gemini.google.com`) Chats to Clean PDF & Markdown](https://threadshelf.pages.dev/guides/export-gemini-to-pdf-markdown.html)
- [Local-First vs. Cloud AI Chat Organizers Comparison](https://threadshelf.pages.dev/compare.html)
- [ThreadShelf vs. Superpower ChatGPT (Local-First Alternative)](https://threadshelf.pages.dev/compare/superpower-chatgpt-alternative.html)
- [ThreadShelf vs. Easy Folders / Sortbase Alternative](https://threadshelf.pages.dev/compare/easy-folders-alternative.html)

---

## Browser Availability

- **Google Chrome, Brave, Arc, Opera, Vivaldi:** [Chrome Web Store (Live · v1.2.0 · 8 Languages)](https://chromewebstore.google.com/detail/ccfdclcpnechkaflcbddpendhjfckcng)
- **Microsoft Edge:** [Edge Add-ons (Live · v1.2.0 · 8 Languages)](https://microsoftedge.microsoft.com/addons/detail/alepdangghlfcanogmgdojolaklmlkmc)
- **Mozilla Firefox:** [Firefox Add-ons (AMO — Live!)](https://addons.mozilla.org/en-US/firefox/addon/threadshelf/)

## Support & Bug Reports

- Open a GitHub Issue in this repository using the **DOM Bug Report** or **Feature Request** template
- Email support: `tandam2k3@gmail.com`
