# Terna Social Hub: Tools, Connectors and Pricing Options

Prices were checked on **21 December 2026**, in **US dollars**, excluding tax. They change often, so confirm on each vendor's page before paying. Items marked **(unverified)** come from memory or a single secondary source.

## 0. The big picture
| Layer | Job | Main options |
|---|---|---|
| Team workspace | The college team's daily AI help, and building the site | Claude Team |
| Website AI (backend) | Captions, rewriting, quality checks inside the site | Claude API |
| Image/video enhancement | Upscale, clean, resize | Replicate, Cloudinary, Adobe Firefly, Topaz, Canva |
| Social publishing | Post to Instagram, Facebook, LinkedIn, YouTube, X | Native APIs, or one unified API |
| Infrastructure | Hosting, database, storage, email OTP | Free tiers, then paid |

**Key point:** a Claude Team subscription (chat app) and the Claude API (what the website calls) are **separate**. The website needs an API key. Team plans do include some monthly API credits, so check the amount in your organisation settings.

---

## 1. Claude (team workspace and website AI)

### 1.1 Claude Team plan (for the college team)
| Seat | Monthly billing | Annual billing |
|---|---|---|
| Standard | $25 per member | $20 per member per month |
| Premium (5x the usage of Standard) | $125 per member | $100 per member per month |

- Minimum 2 members, maximum 150 seats.
- Includes Claude Code (useful for building this site), Cowork, projects, and connectors for Google Drive, Gmail, Google Calendar, GitHub, Microsoft 365 and Slack.
- Includes monthly API credits (amount depends on seat type; verify in Settings).
- Regional pricing differs. See claude.ai/upgrade for India.

### 1.2 Claude connectors (inside the Claude app, for the team's manual work)
Google Drive, Gmail, Calendar, GitHub, Slack, Microsoft 365, and a Canva MCP server (Canva says it works with its Autofill API). These help the team inside Claude. They do **not** make the website itself post or edit anything. The website must call each service's own API.

### 1.3 Claude API (what the website calls)
| Model | Input / Output per 1M tokens | Good for |
|---|---|---|
| Haiku 5.5 | $0.10 / $0.50 (prompts up to 100k tokens) | Captions, hashtags, tagging, bulk work |
| Sonnet 5.5 | $2 / $10 | Better writing, image-quality review, harder tasks |

Rough estimate: one caption (about 500 tokens in, 300 out) costs about $0.0002 on Haiku and about $0.004 on Sonnet. So 1,000 captions is roughly $0.20 on Haiku or $4 on Sonnet. Claude can read photos and judge quality, but it does **not** upscale or retouch pixels. Use a tool from section 2 for that.

---

## 2. Photo and video enhancement

### 2.1 Image enhancement APIs (the website calls these automatically)
| Option | Price | Notes |
|---|---|---|
| Real-ESRGAN on Replicate | About $0.002 per image | Cheap upscaling and cleanup |
| Topaz Image Upscale on Replicate | $0.05 per unit (12–24 MP) | Higher quality |
| Topaz Image Upscale on fal | About $0.01 per image (1024x1024) | Cheaper than Replicate for small images |
| WaveSpeed API | From $0.02 per image | Batch friendly |
| Cloudinary Free | 25 credits per month | 1 credit = 1,000 transformations or 1 GB; has AI enhancement add-ons |
| Cloudinary Plus | $89 per month annual, $99 monthly (225 credits) | Also stores and delivers images |
| Cloudinary Advanced | $224 annual, $249 monthly (600 credits) | Larger limits |
| Topaz Labs API / Photo AI / Gigapixel | See topazlabs.com/enhance-api | Desktop Gigapixel was listed at $99 one-time |

### 2.2 Adobe
| Plan | Price | Credits per month |
|---|---|---|
| Firefly Standard | $9.99 | 2,000 |
| Firefly Pro | $19.99 | 4,000 |
| Firefly Pro Plus | $49.99 | 10,000 |
| Firefly Premium | $199.99 | 50,000 |

- Credits work across Firefly, Photoshop, Illustrator, Premiere and Express. Credits reset monthly and do not roll over.
- Example costs: Firefly Upscaler 2 in Photoshop is 10 credits per use (up to 25 MP). Generative video is 50–150 credits per second depending on resolution.
- These are **apps for people**. Automatic calls from your website need Adobe's enterprise Firefly/Creative Production APIs, which are priced through Adobe sales **(unverified, ask Adobe)**.
- Good fit: the team enhances manually in Photoshop or Firefly, then uploads the result to the site.

### 2.3 Canva
- The Canva **Connect API is free to call**. The cost is your Canva plan.
- Autofill (fill branded templates automatically) became available on Canva Pro, Business and Enterprise from 23 September 2026.
- A private integration for only your own team needs a Canva Enterprise organisation. A public integration must pass Canva's review.
- Check canva.com/pricing for the plan price in India.
- Good fit: branded templates for event posters and thumbnails.

### 2.4 Video enhancement
No verified prices. Options: **FFmpeg** on your own server (free, for trimming, resizing and captions), Cloudinary video transformations, Premiere Pro with Firefly, Topaz Video AI, Runway. **(unverified)** Video is the biggest cost driver. Start with FFmpeg plus manual editing.

---

## 3. Social media connections (one connection per platform)
Each client authorises their accounts through OAuth, and the site stores the tokens encrypted. The cost and approval work differ by platform.

| Platform | Cost | What you must do |
|---|---|---|
| **Instagram** (Graph API, publishing) | Free | Needs an Instagram professional account and a Meta developer app. If the app only serves accounts you own or manage, Standard Access is enough. If it serves other people's accounts, you need **App Review and Business Verification** for Advanced Access. |
| **Facebook Pages** | Free | Same Meta developer app and review process **(unverified details)** |
| **LinkedIn** | Free | The Community Management API is only for **registered legal organisations with commercial use cases**, after an access request and vetting. Check whether Terna's registered entity can apply. |
| **YouTube** (Data API v3) | Free | Default quota is 10,000 units per day, and an upload costs about 100 units, so roughly 100 uploads per day. More quota needs a compliance audit. Uploads from unverified projects may be forced to private, so check the current rule and plan for the audit. |
| **X** | Pay-per-use credits, no free tier | About $0.015 per post, **$0.20 per post that contains a link**, $0.005 per post read |
| **Websites / portfolios** | Free | WordPress REST API or a webhook, or just store the link |

### Option: one unified posting API instead of five integrations
| Service | Price | Notes |
|---|---|---|
| Ayrshare | Premium $149/mo (1 profile), Launch $299/mo (up to 10), Business $599/mo (30 profiles) | Priced by connected profiles, unlimited posts; yearly billing is about 17% cheaper; a free trial has been reported |
| bundle.social | Free (3 teams, 20 posts/month); paid from $100/mo | Unlimited connected accounts on paid plans |
| Zernio | First 2 accounts free, then per-account pricing | Covers many platforms |
| Postiz | Open source (self-host) or cloud | Self-hosting means more work |
| Buffer API / others | Check each site | |

Trade-off: a unified API saves weeks of platform approvals and avoids X per-post fees on some plans, but it adds a monthly bill. Native APIs are cheaper but need app reviews from Meta, LinkedIn and YouTube.

---

## 4. Infrastructure (all have free tiers; prices unverified)
| Need | Options |
|---|---|
| Frontend hosting | Vercel, Netlify, Cloudflare Pages |
| Backend hosting | Render, Railway, Fly.io, AWS, Google Cloud |
| PostgreSQL | Neon, Supabase, AWS RDS |
| File storage (photos and videos) | Cloudflare R2, AWS S3, Supabase Storage |
| Email OTP and notifications | Resend, SendGrid, AWS SES, Brevo |
| Queue (jobs) | Upstash Redis with BullMQ, AWS SQS |
| Domain | About ₹500–1,000 per year |
| Error tracking | Sentry (free tier) |

Students: check the GitHub Student Pack, AWS Educate, Azure for Students and Google Cloud education credits.

---

## 5. Example setups and monthly cost (verified items only)
| Setup | What you use | Approx. monthly cost |
|---|---|---|
| **A. Lean demo** | Claude Team (2 Standard seats, annual), Claude API on Haiku, Real-ESRGAN, free tiers for hosting, database and email, native APIs for one or two platforms | About $40 plus a few dollars of usage. X only if used. |
| **B. Balanced** | A, plus Adobe Firefly Pro ($19.99), Cloudinary Plus ($89 annual), Canva plan | About $150 plus Canva and usage |
| **C. Full convenience** | B, plus Ayrshare Launch ($299) for all platforms | About $450 plus Canva and usage |

Not included: domain, paid hosting beyond free tiers, X API credits, video tools, and Canva plan price. If you skip Claude Team and use only the API, cost can be near zero for the AI part.

---

## 6. Suggested starting choice
1. Claude Team (2 seats) for the team and for building with Claude Code.
2. Claude API with Haiku for captions; upgrade to Sonnet if quality is not enough.
3. Real-ESRGAN (Replicate) for automatic image cleanup; Photoshop or Canva for manual polish.
4. Native YouTube and Facebook/Instagram first; apply for Meta and LinkedIn reviews early.
5. Add a unified API (such as bundle.social or Ayrshare) only if approvals take too long or you need many platforms fast.

## 7. Things to confirm with the client or college
1. Which platforms are mandatory for version 1?
2. Is Terna (or the client) a registered organisation that can apply for LinkedIn and Meta business access?
3. Will clients add the team as app testers or roles during development, to avoid waiting for reviews?
4. Is there a budget, or college cloud credits?
5. How many photos and videos per month (this drives AI and storage cost)?
