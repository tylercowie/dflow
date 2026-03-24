# Narrowstack Cloud — White-Label & Launch Plan

This document covers everything needed to rebrand dFlow as **Narrowstack Cloud** and get it launched.

---

## Part 1: White-Label Rebrand

### 1.1 Brand Identity (Pre-Code)

Before touching code, finalize these brand assets:

- [ ] **Logo**: Design Narrowstack Cloud logo in SVG (light + dark variants, plus a favicon/icon-only version)
- [ ] **Color palette**: Choose primary, secondary, accent, and semantic colors (success, warning, error, info)
- [ ] **Typography**: Pick 1-2 Google Fonts or prepare custom font files
- [ ] **Tagline / description**: Write a short product description to replace dFlow's default copy
- [ ] **OG image**: Design a 1200×630 social sharing image for link previews
- [ ] **Favicon**: Prepare favicons (light + dark) in `.ico` / `.png` format

---

### 1.2 Static Brand References (Code Changes)

These are hard-coded "dFlow" references that need to be replaced with "Narrowstack Cloud":

| File | What to change |
|------|----------------|
| `package.json` | `"name": "dflow"` → `"narrowstack-cloud"` |
| `src/payload/globals/Branding/index.ts` | `defaultValue: 'dFlow'` for title and description fields |
| `src/components/Logo.tsx` | Fallback text `"dFlow"` → `"Narrowstack Cloud"` and default image path `/images/dflow-no-bg.png` |
| `src/app/(frontend)/layout.tsx` | Fallback metadata title `"dFlow"` and description string |
| `src/emails/` | `EmailHeader` component: title text `"dFlow"` |
| `README.md` | All product name references, links, badges |
| `INSTALLATION_GUIDE.md` | Product name references |
| `OVERVIEW.md` | Product name references |
| `CONTRIBUTING.md` | Product name references |
| `src/docs/**/*.md` | In-app documentation: product name throughout |
| `docker-compose.yml` | Image references `ghcr.io/dflow-sh/*` → your own registry |
| `Dockerfile` | Any embedded brand references in build args |
| `.github/workflows/docker-publish.yaml` | GHCR image name `ghcr.io/<repo>:latest` |
| `.github/workflows/deploy.yaml` | Dokku app name references |

#### Logo / Image Files to Replace

| Current file | Replace with |
|--------------|-------------|
| `public/images/dflow-no-bg.png` | Narrowstack Cloud logo (no background) |
| `public/images/dflow-logo-wordmark-dark.svg` | Narrowstack wordmark (dark mode) |
| `public/images/dflow-logo-wordmark-light.svg` | Narrowstack wordmark (light mode) |
| `public/dFlow-architecture.png` | Updated architecture diagram (optional, can keep or restyle) |

---

### 1.3 CMS-Driven Branding (Runtime Config)

The app already has a powerful white-label system via Payload CMS globals. After deploying, configure these through the admin panel:

**Branding Global** (`/payload-admin` → Globals → Branding):
- Site title → "Narrowstack Cloud"
- Site description → your tagline
- Keywords → your SEO keywords
- Favicon (light + dark) → upload
- Logo (light + dark) → upload
- OG image → upload

**Theme Global** (`/payload-admin` → Globals → Theme):
- Primary color, background, foreground, sidebar colors, etc.
- Font family (Google Fonts name or upload custom)
- Border radius

> **Note**: There is a potential access control issue — `getBranding` and `getTheme` actions call `findGlobal` without `overrideAccess: true`, but the globals have `read: isAdmin`. This means unauthenticated visitors may fall back to hard-coded dFlow defaults. **Fix**: Either set `overrideAccess: true` in the server actions that fetch branding/theme for the frontend layout, or change the `read` access on both globals to `() => true`.

---

### 1.4 Third-Party Service Rebranding

| Service | Action needed |
|---------|--------------|
| **PostHog** | The project key in `src/lib/constants.ts` points to dFlow's PostHog project. Create your own PostHog project and update the key, or disable telemetry via `NEXT_PUBLIC_DFLOW_TELEMETRY_DISABLED=true` |
| **GitHub App** | Create a new GitHub App under the Narrowstack org for Git-based deploys. Update OAuth credentials in env vars |
| **Resend** | Set up a Resend account with your own sending domain (e.g., `noreply@narrowstack.com`) |
| **Better Stack / Logtail** | Create your own project and update `NEXT_PUBLIC_BETTERSTACK_SOURCE_TOKEN` |
| **Discord** | Create a Narrowstack community Discord and update invite URL + webhook secrets |
| **Domain** | Point your domain (e.g., `cloud.narrowstack.com`) to the deployment |

---

### 1.5 Email Templates

Files in `src/emails/` contain dFlow styling:
- `EmailHeader` — update title, logo URL, and color scheme (`#0f172a` background, `#f1f5f9` text)
- `ResetPassword` template — review copy for any dFlow mentions
- Magic link email — review for brand references

---

## Part 2: Infrastructure & Deployment Setup

### 2.1 Required Infrastructure

| Component | Purpose | Minimum spec |
|-----------|---------|-------------|
| **VPS / Server** | Hosts the app | 2 vCPU, 4 GB RAM minimum |
| **MongoDB** | Primary database | Managed (Atlas) or self-hosted |
| **Redis** | BullMQ job queues, caching | Managed or self-hosted |
| **Domain + DNS** | Public access | e.g., `cloud.narrowstack.com` |
| **SSL certificate** | HTTPS | Traefik handles via Let's Encrypt (needs email in config) |
| **Container registry** | Store Docker images | GHCR, Docker Hub, or private registry |
| **S3-compatible storage** (optional) | File uploads, backups | AWS S3, Cloudflare R2, MinIO, etc. |

### 2.2 Environment Variables to Configure

Based on `env.ts` and `.env.example`, these must be set:

**Required:**
- `DATABASE_URI` — MongoDB connection string
- `PAYLOAD_SECRET` — Random secret for Payload CMS
- `NEXT_PRIVATE_PAYLOAD_API_KEY` — API key for internal calls
- `NEXT_PUBLIC_WEBSITE_URL` — e.g., `https://cloud.narrowstack.com`
- `RESEND_API_KEY` — For transactional emails
- `JWT_SECRET` — For auth tokens
- `REDIS_URL` — Redis connection string

**Recommended:**
- `NEXT_PUBLIC_BETTERSTACK_SOURCE_TOKEN` — Logging/monitoring
- `TAILSCALE_AUTHKEY` — If using Tailscale for private networking
- `CF_DNS_API_TOKEN` — If using Cloudflare for DNS
- `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_REGION`, `S3_ENDPOINT` — If using S3 storage
- `BESZEL_HUB_URL`, `BESZEL_SUPERUSER_EMAIL`, `BESZEL_SUPERUSER_PASSWORD` — Server monitoring
- `NEXT_PUBLIC_DFLOW_TELEMETRY_DISABLED=true` — Disable upstream telemetry

---

## Part 3: Launch Checklist

### Phase 1: Prepare (Before Any Deployment)

- [ ] Finalize brand assets (logo, colors, fonts, favicon, OG image)
- [ ] Register domain (e.g., `narrowstack.com` or `cloud.narrowstack.com`)
- [ ] Create accounts for third-party services:
  - [ ] Resend (email)
  - [ ] PostHog or disable telemetry
  - [ ] Better Stack / Logtail (logging) — optional
  - [ ] GitHub App (for Git-based deployments)
  - [ ] Cloudflare (DNS) — optional but recommended
  - [ ] MongoDB Atlas or plan self-hosted MongoDB
  - [ ] Redis provider or plan self-hosted Redis
- [ ] Provision server infrastructure (VPS, managed DB, etc.)

### Phase 2: Rebrand (Code Changes)

- [ ] Replace all hard-coded "dFlow" references (see Section 1.2)
- [ ] Replace logo/image files (see Section 1.2)
- [ ] Update email templates (see Section 1.5)
- [ ] Update PostHog key or disable telemetry
- [ ] Fix branding global access control (see Note in Section 1.3)
- [ ] Update Docker image names in compose and CI workflows
- [ ] Update CI/CD workflows for your registry and deployment target
- [ ] Remove or update README links (dflow.sh → narrowstack.com)
- [ ] Remove upstream community links (dFlow Discord, GitHub, Twitter)

### Phase 3: Deploy (Staging)

- [ ] Set up DNS records pointing to your server
- [ ] Create `.env` with all required environment variables
- [ ] Build and push Docker image to your registry
- [ ] Deploy using `docker-compose.yml` (Traefik + MongoDB + Redis + App)
- [ ] Verify Traefik obtains SSL certificate via Let's Encrypt
- [ ] Access the app at your domain, go through initial setup
- [ ] Create first admin user via `/sign-up`
- [ ] Configure Branding + Theme globals via Payload admin
- [ ] Test core flows:
  - [ ] Sign up / sign in (email + password, magic link)
  - [ ] Connect a server
  - [ ] Deploy a test application
  - [ ] Database provisioning
  - [ ] GitHub integration (if using)
  - [ ] Email delivery (reset password, magic link)
  - [ ] Monitoring (Beszel dashboard)

### Phase 4: Harden (Pre-Production)

- [ ] Enable `NEXT_PUBLIC_DFLOW_TELEMETRY_DISABLED=true`
- [ ] Set up automated backups for MongoDB
- [ ] Set up monitoring/alerting (Better Stack, Beszel, or your preferred tool)
- [ ] Review and tighten Payload access control for multi-tenant security
- [ ] Test rate limiting / abuse prevention
- [ ] Set up log aggregation
- [ ] Load test critical paths (deploy, server connect)
- [ ] Review Docker security (non-root user, secrets management)

### Phase 5: Go Live

- [ ] Switch DNS from staging to production (or promote staging)
- [ ] Verify SSL is working on production domain
- [ ] Smoke test all critical flows on production
- [ ] Set up uptime monitoring (e.g., Better Stack, UptimeRobot)
- [ ] Announce launch
- [ ] Monitor logs and error rates closely for the first 48 hours

---

## Part 4: Ongoing Operations

### Staying in Sync with Upstream (dFlow)

If you want to pull future dFlow updates:
- Keep `main` tracking the upstream `dflow-sh/dflow` repo as a remote
- Periodically merge or rebase upstream changes
- Resolve brand conflicts (they'll mostly be in the files listed in Section 1.2)
- Test thoroughly after each upstream merge

### Key Operational Tasks

- **User management**: via Payload admin panel — users, roles, tenant/org management
- **Monitoring**: Beszel integration for server metrics; Better Stack for app logs
- **Updates**: Rebuild Docker image and redeploy; use CI/CD pipeline for automation
- **Backups**: MongoDB snapshots on schedule; S3 for file storage if configured

---

## Summary of Effort by Area

| Area | Scope |
|------|-------|
| **Brand string replacement** | ~15 files, straightforward find-and-replace |
| **Asset replacement** | 3-4 image files + new designs needed |
| **Email templates** | 2-3 files, minor edits |
| **CI/CD updates** | 3 workflow files, registry + deploy target changes |
| **Environment setup** | ~10-15 env vars to configure |
| **Infrastructure** | Server + MongoDB + Redis + DNS + SSL |
| **Access control fix** | 1-2 lines in branding/theme fetch actions |
| **Third-party accounts** | 4-6 services to set up |
| **Testing** | Full flow testing across auth, deploy, monitoring |

The largest effort is **infrastructure provisioning and testing**. The code changes for white-labeling are relatively contained thanks to the existing CMS-driven branding system — most visual customization can be done through the admin panel after deploying.
