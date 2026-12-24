# Logotam — Calm Web

Independent, zero-bloat web tools built in Kyiv, Ukraine. No ads, no account walls, and no cross-site tracking.

## Live Flagship: [MuteSearch](https://logotam.com/)

A fast, ad-free search and AI launcher built with Astro and delivered on Cloudflare Workers Static Assets (`100 / 100 / 100 / 100` desktop Lighthouse, zero UI frameworks).

- **10 engines in one bar:** Google (`!g`), Bing (`!b`), DuckDuckGo (`!d` / `!ddg`), YouTube (`!yt`), Reddit (`!r`), Amazon (`!a`), Perplexity (`!p`), ChatGPT (`!gpt`), Claude (`!cl`), and Gemini (`!gem` — copies the prompt to clipboard for `Ctrl+V` / `⌘V` since Gemini web ignores `?q=`).
- **Clean Web:** appends Google's `&udm=14` parameter on Google searches to skip AI Overviews and clutter.
- **Humans & No-Spam:** focuses searches on Reddit, Hacker News, Stack Exchange, and Stack Overflow, or mutes domains via `-site:` across Google, Bing, and DuckDuckGo.
- **Optional Local City:** stored client-side (plus anonymous D1 preference sync when settings are saved); applied only to autocomplete suggestions across 9 languages — ignores Amazon, never alters direct `Enter`, and uses no GPS or IP geolocation.
- **Keyboard-first & PWA:** `/` focus, `↑`/`↓` suggestions, `←`/`→` engine cycling on desktop (after `↓`/`↑`), `/?q=` & OpenSearch support, dark theme by default.
- **Privacy:** header-stripping autocomplete proxy (no cookies, referers, or IP headers forwarded upstream; brief ephemeral edge caching with no user IDs; automatic Bing fallback if Google/YouTube throttles) and cookieless Cloudflare Web Analytics. Full code-level breakdown: [logotam.com/privacy/](https://logotam.com/privacy/).

*Application repositories are currently private while the platform stabilizes.*

## Bug Reports & Feedback
- Public docs & issues: [logotam-public/issues](https://github.com/logotam-app/logotam-public/issues)
- Email: support@logotam.com
- X: [@logotam_app](https://x.com/logotam_app)
- Support & feedback: [logotam.com/support/](https://logotam.com/support/)
- Optional Patreon: [patreon.com/cw/logotam](https://www.patreon.com/cw/logotam)

## Regional Directories
[US](https://us.logotam.com/) · [UK](https://uk.logotam.com/) · [CA](https://ca.logotam.com/) · [AU](https://au.logotam.com/) · [DE](https://de.logotam.com/)

## Next Up
- Manifest V3 browser extension (Chrome, Edge, Firefox) with 1-click multi-send
- Optional modular start-page spaces & rebuilt Regional Portals 2.0

Live roadmap: [logotam.com/roadmap/](https://logotam.com/roadmap/)
