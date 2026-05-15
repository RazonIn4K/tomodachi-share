# tomodachi-share

**Privacy-First Mii Sharing Platform for Tomodachi Life**

A modern, secure, and AI-enhanced alternative to TomodachiShare.com, built in response to the recent data breach that exposed user emails.

- **Live Demo**: Deploy to GitHub Pages or point your domains `tomodachi.pw` and `tomodachi.brave` to it.
- **GitHub**: https://github.com/RazonIn4K/tomodachi-share
- **Philosophy**: Privacy by design. Client-side everything possible. No emails. No tracking. Community-owned.

## Why This Exists

TomodachiShare.com suffered a data breach around May 13, 2026, leaking approximately 145,000 user records including email addresses. The community deserves better.

We built **tomodachi.pw** / **tomodachi.brave** as:
- A safe haven for Mii creators
- A showcase of what modern browser tech + privacy focus can deliver
- An open-source foundation the community can own and improve

## Key Features

- **Privacy First**: No account required for core features. No email collection. Data stays in your browser (localStorage) or user-controlled.
- **Beautiful Gallery**: Browse, search, filter, and like Miis. Fully interactive demo with persistent likes/uploads.
- **Easy Uploads**: Drag & drop or select screenshots of your Mii creation screen. Preview instantly.
- **Browser AI Tools**:
  - AI-powered tag suggestions (client-side color analysis + heuristics)
  - Random Mii concept generator for inspiration
  - Extensible for full on-device LLMs (WebLLM / Transformers.js) in future
- **Modern UX**: Responsive, dark mode friendly, fast, PWA-ready foundation.
- **Monetization Ready**: Designed for ethical ads, premium tiers, crypto tips, and creator support without compromising privacy.

## Tech Stack

- Single-file `index.html` (for simplicity & instant deploy)
- Tailwind CSS (via CDN)
- Vanilla JavaScript (no build step needed)
- Fully client-side for maximum privacy & low hosting cost
- Ready for GitHub Pages, Cloudflare Pages, or Vercel

## Quick Start / Deploy

1. **GitHub Pages** (easiest):
   - Go to repo Settings → Pages
   - Source: Deploy from branch `main` /root
   - Your site will be at `https://razonin4k.github.io/tomodachi-share/`

2. **Custom Domains**:
   - **tomodachi.pw**: In your domain registrar, set CNAME `www` or apex to `razonin4k.github.io` (or use Cloudflare for proxy). Follow GitHub's custom domain guide.
   - **tomodachi.brave**: Configure according to the provider (likely Web3/unstoppable domains or similar — point to GitHub Pages or IPFS gateway). Great for Brave browser users!

## Monetization Strategies (How to Earn Money)

Here are practical ways to monetize while staying true to privacy and community values:

### 1. Ethical & Non-Intrusive Advertising (Recommended starting point)
- Integrate **EthicalAds** (https://ethicalads.io/) — privacy-respecting, no tracking, content-focused ads for devs/creators.
- Or **Carbon Ads** for tech/gaming audience.
- Place in sidebar or between gallery sections. Users who hate ads can upgrade.
- **Brave Browser synergy**: Promote Brave (your `.brave` domain) and potentially tap into Brave's ad ecosystem or BAT rewards for users who opt-in.

### 2. Premium / Pro Tier ("Tomodachi Pro")
- **What users pay for**:
  - Ad-free experience
  - Advanced browser AI (deeper analysis, Mii recreation guides generated locally)
  - Unlimited uploads + private collections
  - Custom themes, export tools (QR/PDF guides), priority gallery placement
  - Early access to new AI features
- **Implementation path**:
  - Start with Stripe + Supabase (or Firebase) for accounts/subscriptions (keep data minimal).
  - Or crypto payments (Lightning, ETH) for true privacy lovers.
  - Price idea: $4.99/month or $39/year. Or lifetime $99.
- Market it as: "Support the project + unlock power tools while keeping your data private."

### 3. Crypto Tipping & Creator Economy
- Allow visitors to tip Mii creators directly with crypto (ETH, SOL, or BAT via Brave).
- Use simple wallet connect (Wagmi or ethers.js) or just QR codes / addresses per creator.
- Take a small platform fee (5-10%) or keep 100% to creators initially to grow community.
- Perfect for `tomodachi.brave` Web3 positioning.

### 4. Sponsored / Featured Miis
- Let popular creators or brands pay for "Featured" slots in the gallery.
- Transparent labeling. Great for Nintendo-adjacent or gaming merch sponsors.

### 5. Donations & Open Source Funding
- Ko-fi, GitHub Sponsors, or crypto donation addresses.
- "Built by the community, for the community" — many will support after the breach.

### 6. Future / Advanced
- Sell digital Mii packs or templates.
- Affiliate links to Tomodachi Life accessories or Nintendo eShop (disclose).
- White-label or API for other fan sites (paid).

**Important**: Never sell user data. That would betray the entire reason for this project. Privacy = long-term trust = sustainable revenue.

## Roadmap & Cool Browser Features to Add

- [ ] Full PWA (offline gallery, installable)
- [ ] Real persistence: Optional anonymous accounts + encrypted storage (e.g. via Web Crypto + IPFS or Supabase with RLS)
- [ ] On-device LLM integration:
  - WebLLM or @xenova/transformers.js for:
    - Generating detailed "how to recreate this Mii" guides from screenshots
    - Smart semantic search across the gallery
    - Personalized "Miis you might love" recommendations
    - Auto-moderation / NSFW filter
- [ ] Canvas-based simple Mii editor / face customizer
- [ ] Web Share API + native share
- [ ] Dark/light theme + high contrast
- [ ] Multi-language (start with English + Japanese)
- [ ] Report system + community moderation
- [ ] Integration with Tomodachi Life community (Discord, Reddit)

## Contributing

This is open source! PRs welcome. Especially:
- Better AI integrations
- Accessibility improvements
- New demo Miis / themes
- Backend options that respect privacy

## Legal / Disclaimer

- Not affiliated with Nintendo, Tomodachi Life, or the original TomodachiShare.
- This is a fan community project.
- All demo content is placeholder. Real uploads would be user-generated.
- Respect Nintendo's IP when sharing actual game assets.

## Let's Build the Future of Mii Sharing Together

The breach was a wake-up call. Now we have a chance to build something **better**, **faster**, and **safer** — with AI that runs in the user's browser and data that never leaves their control.

Deploy it, point your domains, spread the word in r/tomodachilife and on X, and let's give the community the home they deserve.

Questions? Open an issue or reach out.

**Made with ❤️ for every Mii creator who just wants to share safely.**

---

*Initial version created with Grok assistance on May 14, 2026.*