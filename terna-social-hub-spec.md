# Terna Social Hub: Technical Specification (v2)

Use this document as the full brief when asking an LLM or a developer to build the system.

## 1. Purpose
A web platform where a **client** (the person who handles a politician's or an organisation's social media) sends event content to a **college team**. The team enhances it with AI and returns it to the same client, who approves it. On approval the platform publishes directly to the client's selected social accounts, all through this website.

## 2. Roles
There are only two kinds of user in the main flow.

| Role | Who | Can do |
|---|---|---|
| **Client** (handler and approver, the same person) | External handler of an organisation or politician's social media | Upload images, videos and text; select target accounts; view enhanced version next to original; **approve (which publishes)** or **request changes with a comment**; view published posts and analytics |
| **College Team** (enhancer) | Terna Engineering College staff or students | See the enhancement queue; run AI enhancement; edit the result; **send back to the client for approval**; handle change requests |
| Admin (optional) | College | Manage users, connected accounts, audit logs |

Important: the client is also the approver. There is no separate approver role, and the college team cannot publish. Only a client's approval triggers publishing.

## 3. Main workflow
```
Client sends content
        │  status: SENT
        ▼
College team enhances with AI (images, video, text)
        │  status: ENHANCED
        ▼
Team sends to client for approval
        │  status: AWAITING_APPROVAL
        ▼
Client reviews original vs enhanced
   ├── Approve  → status: PUBLISHING → PUBLISHED (posted to the selected accounts)
   └── Request changes (comment required) → status: CHANGES_REQUESTED → back to the team
```
Failure state: `FAILED` for a target account when the platform API rejects the post. Retry with backoff, and notify the client.

## 4. Functional requirements
1. **Two-factor login:** email + password, then a 6-digit email OTP (valid 5 minutes, max 5 attempts, single use).
2. **Client content submission:** event title, text description, images, videos. Files upload straight to cloud storage via signed URLs.
3. **Account selector panel:** shows all of the client's connected accounts with a tick box and link. Supported: Instagram, Facebook, LinkedIn, YouTube, X, plus any website or portfolio (webhook, CMS API, or a manual link).
4. **Team enhancement queue:** lists items in `SENT` and `CHANGES_REQUESTED`, with the client's comment shown on returned items.
5. **AI enhancement pipeline** (run by the team, with a human review step):
   - Images: upscale, denoise, colour and contrast correction.
   - Videos: stabilise, trim, resize per platform, generate captions.
   - Text: rewrite description, platform-specific caption and hashtags.
   - Keep both original and enhanced versions.
6. **Client approval screen:** original and enhanced side by side; buttons **Approve and publish** and **Request changes**.
7. **Publishing:** triggered only by the client's approval. Post now or schedule. One job per selected account, with retries.
8. **Notifications (email):** client is told when content is ready for approval; team is told when a change request arrives; client is told when posts are live or failed.
9. **Analytics dashboard:** reach, likes, comments, shares and engagement rate per post, platform and day.
10. **Audit log:** who sent, enhanced, approved and published what, and when.
11. **Cloud connected:** database, storage, queue and AI services all in the cloud.

## 5. Non-functional requirements
- Responsive web app. Pages load in under 3 s on a normal connection.
- HTTPS only; OAuth tokens encrypted at rest; role-based access on every endpoint; a client can only see their own organisation's content.
- Rate limiting on login and OTP. Passwords hashed with Argon2 or bcrypt.
- Daily database backups, uptime monitoring, error tracking.

## 6. Recommended architecture
```
Browser (React / Next.js)
   │ HTTPS
API server (Node.js + Express/NestJS, or Python FastAPI)
   ├── Auth service (password + email OTP, session cookies/JWT)
   ├── Content service (submissions, enhancement, approvals)
   ├── AI worker        ◄── Queue (BullMQ + Redis / SQS)
   ├── Publisher worker ◄── Queue
   └── Analytics sync job (cron)
PostgreSQL | Object storage (S3-compatible) | Email service
Platform APIs: Meta Graph, LinkedIn, YouTube Data, X API
```

## 7. Data model (PostgreSQL)
- `organizations(id, name, theme_json)`
- `users(id, org_id, name, email, password_hash, role ENUM('client','team','admin'), created_at)`
- `otp_codes(id, user_id, code_hash, expires_at, attempts, used_at)`
- `social_accounts(id, org_id, platform, display_name, profile_url, oauth_token_enc, refresh_token_enc, token_expires_at, is_active)`
- `posts(id, org_id, client_id, team_member_id, title, description, enhanced_caption, status, scheduled_at, created_at)`
  - `status` ENUM: `SENT, ENHANCED, AWAITING_APPROVAL, CHANGES_REQUESTED, PUBLISHING, PUBLISHED, FAILED`
- `post_media(id, post_id, type, original_url, enhanced_url, enhancement_status)`
- `post_targets(id, post_id, social_account_id, caption, status, external_post_id, error)`
- `approvals(id, post_id, client_id, decision ENUM('approved','changes_requested'), comment, decided_at)`
- `metrics(id, post_target_id, fetched_at, reach, likes, comments, shares, views)`
- `audit_log(id, user_id, action, entity, entity_id, at)`

## 8. API endpoints (REST)
```
POST /auth/login                 {email, password} → sends OTP
POST /auth/verify-otp            {email, otp} → session

# Client
POST /posts                      create and send to team (status SENT)
POST /posts/:id/media            signed upload URL
GET  /posts?status=AWAITING_APPROVAL
POST /posts/:id/approve          → triggers publishing
POST /posts/:id/request-changes  {comment}

# College team
GET  /team/queue                 SENT + CHANGES_REQUESTED
POST /posts/:id/enhance          queue AI enhancement
PATCH /posts/:id/enhanced        edit enhanced caption/media
POST /posts/:id/send-for-approval   → AWAITING_APPROVAL

# Shared
GET  /accounts                   connected accounts
POST /accounts/connect/:platform start OAuth
GET  /analytics?from&to&platform
```
Authorisation: `approve` and `request-changes` are allowed only for role `client` and only on their own organisation's posts. `enhance` and `send-for-approval` are allowed only for role `team`.

## 9. Platform integration notes
- **Instagram and Facebook:** Meta Graph API. Needs a Meta developer app, a Business account, and app review for publishing permissions.
- **LinkedIn:** Community Management / Share API; needs approval for organisation pages.
- **YouTube:** YouTube Data API v3 (video upload); daily quota applies.
- **X:** X API v2, pay-per-use credits (see section 11).
- **Websites and portfolios:** webhook or CMS REST API (e.g. WordPress), or a manual link.
- Option: a unified posting API service to avoid building five integrations, for a monthly fee.
- Politicians' accounts: the client connects their own accounts via OAuth. The college never stores their passwords.

## 10. Phases and timeline (rough, 1–2 students)
| Phase | Work | Time |
|---|---|---|
| 0 | Frontend demo (done, simulated) | Done |
| 1 | Backend, database, login with email OTP, client and team roles | 2 weeks |
| 2 | Client submission, cloud uploads, account selector | 2 weeks |
| 3 | Team queue, enhancement step, send for approval, client approve or change request, email notifications | 2 weeks |
| 4 | Real AI enhancement (images and text first, video later) | 2 weeks |
| 5 | Real publishing to one platform (YouTube or Facebook first), then the rest | 2–4 weeks |
| 6 | Analytics, audit log, security hardening, deployment | 2 weeks |

Start with one or two platforms. Meta and LinkedIn app reviews can take days or weeks, so apply early.

## 11. Subscriptions and costs (verify current prices before buying)
| Item | Purpose | Cost note |
|---|---|---|
| Domain name | Website address | About ₹500–1,000 per year |
| Frontend hosting (Vercel / Netlify) | Serve the website | Free tier works for a demo |
| Backend hosting (Render / Railway / AWS) | API and workers | Free or low-cost to start; paid for always-on |
| PostgreSQL (Neon / Supabase / RDS) | Database | Free tier available |
| Object storage (S3 / Cloudflare R2 / Supabase Storage) | Images and videos | Small cost, grows with video |
| Email service (Resend / SendGrid / SES / Brevo) | OTP and notifications | Free tier usually enough for a demo |
| Redis (Upstash) | Queue | Free tier available |
| AI text (Claude API or similar) | Captions and rewriting | Pay per use |
| AI image and video enhancement (Replicate, Cloudinary AI, or similar) | Upscale, enhance, video processing | Pay per use; video is the expensive part |
| Meta, LinkedIn, YouTube APIs | Publishing and analytics | Official APIs are generally free, but need developer apps and review |
| X API | Posting to X | Pay-per-use prepaid credits, no free tier. Reported 2026 rates: $0.015 per post, $0.20 per post with a link, $0.005 per post read |
| Optional: unified social API | One integration for many platforms | Monthly fee per account or profile |

A college demo can run mostly on free tiers. The main real costs will be AI video processing, X API usage and storage. Students can also check the GitHub Student Pack and cloud credits (AWS Educate, Azure for Students).

## 12. Open questions for the client
1. Which platforms are mandatory for version 1?
2. Real publishing in the demo, or simulated?
3. How many clients (handlers) and team members? One organisation or many?
4. Should the team review AI output before sending it to the client? (Assumed yes.)
5. Can a client schedule posts, or only publish immediately?
6. Data policy: where may photos and videos be stored, and for how long?
