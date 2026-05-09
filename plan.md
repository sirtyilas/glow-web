# Salon Booking System — Implementation Plan

## Problem Statement

Build a **multi-tenant SaaS salon booking system** deployed on AWS using CDK (TypeScript). The system allows salons to register as tenants (with branches), manage staff/services/schedules, and let clients book appointments online. Payment is handled offline via a generated reference; the salon confirms payment in-app before the booking is finalised. The platform owner (superuser) manages all tenant accounts and billing.

## Key Decisions

| Decision | Choice |
|----------|--------|
| **Infrastructure** | AWS CDK v2 (TypeScript) |
| **Database** | DynamoDB (single-table design, PAY_PER_REQUEST) |
| **Auth** | Cognito — User Pool for salon owners/staff, OIDC social sign-in for clients |
| **API** | HTTP API v2 (API Gateway) + Lambda (NodejsFunction, ARM64, Node 22) |
| **Frontend** | Next.js (App Router) + ShadCN/UI + Tailwind + date-fns |
| **Frontend hosting** | S3 (private) + CloudFront (OAC) — exported as static site |
| **Notifications** | SES (email) + SNS (SMS) — event-driven via EventBridge + SQS + Lambda |
| **App name** | Glow |
| **Repo structure** | Two separate repos: `glow-api` (backend + CDK) and `glow-web` (frontend) |
| **CI/CD** | GitHub Actions workflows (separate per repo) |
| **Region** | af-south-1 (Cape Town) — South Africa only, SAST timezone hardcoded |
| **Multi-tenancy** | Tenant ID (salon) as DynamoDB partition key prefix, branch-scoped queries |
| **Payments** | Offline — generate reference, salon confirms in-app, no Stripe/payment gateway |
| **Domain** | `ivali.click` — Route 53 hosted zone, ACM certificate, CloudFront + API Gateway custom domains |

## Domain & DNS Setup

| Subdomain | Target | Purpose |
|-----------|--------|---------|
| `glow.ivali.click` | CloudFront (frontend) | Main SPA — public salon pages + admin |
| `glow-api.ivali.click` | HTTP API v2 custom domain | Backend API |
| `auth-glow.ivali.click` | Cognito custom domain | Hosted UI login/signup |

- Route 53 hosted zone for `ivali.click`
- ACM certificate (us-east-1 for CloudFront, af-south-1 for API Gateway)
- CDK manages DNS records, certificates, and custom domain mappings

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                          AWS Cloud (af-south-1)                      │
│                                                                      │
│  ┌─ DNS Stack ──────────────────┐                                    │
│  │ Route 53: ivali.click        │                                    │
│  │ ACM cert (us-east-1 + local) │                                    │
│  └──────────────────────────────┘                                    │
│                                                                      │
│  ┌─ Frontend Stack ─────────────┐  ┌─ Auth Stack ──────────────────┐│
│  │ CloudFront → S3 (Next.js)    │  │ Cognito User Pool             ││
│  │ Custom domain: glow.ivali.click│ │  ├─ Staff/Owner pool          ││
│  │ CloudFront Function (SPA)    │  │  ├─ auth-glow.ivali.click     ││
│  └──────────────────────────────┘  │  └─ OIDC (Google) for clients ││
│                                     └────────────────────────────────┘│
│  ┌─ API Stack ──────────────────┐                                    │
│  │ HTTP API v2 (API Gateway)    │                                    │
│  │ Custom domain: glow-api.ivali.click│ ┌─ Notification Stack ──────────┐│
│  │  ├─ /services/* → Lambda     │  │ EventBridge                   ││
│  │  ├─ /staff/* → Lambda        │  │  → SQS → Lambda              ││
│  │  ├─ /bookings/* → Lambda     │  │    ├─ SES (email)             ││
│  │  ├─ /availability/* → Lambda │  │    └─ SNS (SMS)               ││
│  │  ├─ /admin/* → Lambda        │  │ EventBridge Scheduler (cron)  ││
│  │  └─ /superuser/* → Lambda    │  │  → 24h/1h reminders           ││
│  └──────────────────────────────┘  └────────────────────────────────┘│
│                                                                      │
│  ┌─ Data Stack (Stateful) ──────┐                                    │
│  │ DynamoDB (single-table)      │                                    │
│  │  ├─ PITR enabled             │                                    │
│  │  ├─ GSI1 (tenant queries)    │                                    │
│  │  ├─ GSI2 (date queries)      │                                    │
│  │  └─ DynamoDB Streams         │                                    │
│  │     → EventBridge Pipes      │                                    │
│  └──────────────────────────────┘                                    │
└──────────────────────────────────────────────────────────────────────┘
```

## DynamoDB Single-Table Design

```
PK                              SK                              Entity      GSI1PK              GSI1SK                  GSI2PK                  GSI2SK
TENANT#<tenantId>               METADATA                        Tenant      -                   -                       -                       -
TENANT#<tenantId>               BRANCH#<branchId>               Branch      BRANCH#<branchId>   TENANT#<tenantId>       -                       -
TENANT#<tenantId>               CATEGORY#<categoryId>           Category    -                   -                       -                       -
TENANT#<tenantId>               SERVICE#<serviceId>             Service     SERVICE#<serviceId> TENANT#<tenantId>       CAT#<categoryId>        SERVICE#<serviceId>
TENANT#<tenantId>               STAFF#<staffId>                 Staff       STAFF#<staffId>     BRANCH#<branchId>       -                       -
STAFF#<staffId>                 SCHEDULE#<day>                  WorkHours   -                   -                       -                       -
STAFF#<staffId>                 BLOCKED#<date>#<id>             BlockedTime -                   -                       -                       -
STAFF#<staffId>                 STAFFSVC#<serviceId>            StaffSvc    -                   -                       -                       -
BOOKING#<bookingId>             METADATA                        Booking     TENANT#<tenantId>   DATE#<date>#<startTime> STAFF#<staffId>         DATE#<date>#<startTime>
BOOKING#<bookingId>             SVC#<serviceId>                 BookingSvc  -                   -                       -                       -
CLIENT#<clientId>               METADATA                        Client      TENANT#<tenantId>   CLIENT#<clientId>       EMAIL#<email>           CLIENT#<clientId>
CLIENT#<clientId>               BOOKING#<bookingId>             ClientBook  -                   -                       -                       -
WAITLIST#<waitlistId>           METADATA                        Waitlist    TENANT#<tenantId>   STAFF#<staffId>         -                       -
SUPERUSER#<userId>              METADATA                        SuperUser   -                   -                       -                       -
PAYMENT_REF#<ref>               METADATA                        PaymentRef  BOOKING#<bookingId> PAYMENT_REF#<ref>       TENANT#<tenantId>       STATUS#<status>
```

**Access Patterns:**
- Get salon by tenant → PK=TENANT#x, SK=METADATA
- List branches for tenant → PK=TENANT#x, SK begins_with BRANCH#
- List services for tenant → PK=TENANT#x, SK begins_with SERVICE#
- List staff for branch → GSI1PK=STAFF#x, filter by branchId
- Get staff schedule → PK=STAFF#x, SK begins_with SCHEDULE#
- Get staff bookings for date → GSI2PK=STAFF#x, GSI2SK begins_with DATE#<date>
- Get tenant bookings for date → GSI1PK=TENANT#x, GSI1SK begins_with DATE#<date>
- Find client by email → GSI2PK=EMAIL#x
- Get booking details → PK=BOOKING#x, SK=METADATA
- Get client booking history → PK=CLIENT#x, SK begins_with BOOKING#
- Check payment ref → PK=PAYMENT_REF#x

---

## Brand & Design System

### Brand Positioning

> **"Modern, premium, mobile-first beauty infrastructure for South African salons."**

Glow is not "a booking app" or "a salon management system." It is **professional beauty business identity** — software that makes salon owners feel modern, trusted, successful, and stress-free. Salon owners buy with emotion first, then justify with features.

### Core Vibe

| Trait | Why |
|-------|-----|
| Elegant | Beauty industry demands it |
| Calm | Salon environments are serene |
| Confident | Business owners want authority |
| Modern | Digital-first generation |
| Friendly | Not enterprise-cold |
| Aspirational | Helps salons feel elevated |

Users should feel: *"This feels expensive and professional."*

### Design Direction — "Apple meets beauty studio"

**Do:**
- Lots of whitespace (Notion-inspired spacing)
- Soft shadows, rounded cards (12–16px radius)
- Elegant typography with smooth animations (Framer Motion)
- Visual schedules, profile photos, client avatars
- Instagram-friendly UI — polished cards, modern calendar

**Don't:**
- Corporate SaaS dashboards
- Crowded data tables everywhere
- Old-school admin panels
- Overly pink/feminine
- Developer dashboard aesthetic

### Color Palette — Charcoal + Cream + Rose Gold

```
// Tailwind CSS custom theme tokens

// Backgrounds
--glow-bg-primary:     #FDFAF6    // Warm cream — main background
--glow-bg-secondary:   #F5F0EA    // Slightly darker cream — cards/sections
--glow-bg-dark:        #1C1917    // Charcoal — dark mode / contrast areas

// Text
--glow-text-primary:   #1C1917    // Charcoal — headings
--glow-text-secondary: #57534E    // Warm grey — body text
--glow-text-muted:     #A8A29E    // Stone — captions, hints

// Accent — Rose Gold
--glow-accent:         #B76E79    // Rose gold — primary CTA, highlights
--glow-accent-light:   #D4A0A7    // Rose gold light — hover states
--glow-accent-subtle:  #F2E4E6    // Rose gold wash — tag backgrounds

// Status (muted, elegant — not traffic-light harsh)
--glow-status-confirmed:   #6B8E6B  // Sage green
--glow-status-pending:     #C9A84C  // Warm gold
--glow-status-cancelled:   #C26B6B  // Dusty rose
--glow-status-completed:   #7B9EBC  // Steel blue
--glow-status-no-show:     #A8A29E  // Stone grey

// Shadows
--glow-shadow-sm:  0 1px 3px rgba(28, 25, 23, 0.06)
--glow-shadow-md:  0 4px 12px rgba(28, 25, 23, 0.08)
--glow-shadow-lg:  0 8px 24px rgba(28, 25, 23, 0.10)
```

Inspiration references: Sephora, Treatwell, Fresha, GlossGenius, high-end salon Instagram pages.

### Typography

| Use | Font | Weight | Fallback |
|-----|------|--------|----------|
| **Headlines** | Manrope | 600–700 (semibold/bold) | system-ui |
| **Body** | Inter | 400–500 (regular/medium) | system-ui |
| **Accent/Hero** | Manrope | 800 (extrabold) | system-ui |

Both fonts are Google Fonts, free, variable-weight, and excellent on mobile. Manrope gives elegant modernity; Inter gives clarity at small sizes.

### UX Principles

#### 1. Mobile-first, not mobile-responsive
In SA, many salon owners operate **primarily from phones** on mobile data with mid-range Android devices. Design mobile as the primary experience, desktop as the enhancement.

- **Tap-first** — large touch targets (min 44px), bottom-sheet modals, swipe gestures
- **Fast** — target <2s first paint, optimise images (WebP/AVIF), minimal JS bundle
- **Low data** — static export, aggressive caching, lazy-load below-fold content

#### 2. Extremely low cognitive load — "Designed for someone standing all day"
Salon owners are busy. They multitask, answer WhatsApps, and don't want training manuals.

- One action at a time — no multi-step forms on one screen
- Clear CTAs: "Add stylist", "Book appointment", "Today's schedule"
- Avoid: huge forms, complex settings, too many menu items
- Progressive disclosure — show advanced options only when needed

#### 3. Dashboard = emotionally rewarding
When salon owners log in, they should instantly see:

- Today's bookings (visual timeline, not a table)
- Revenue snapshot (big number, trend arrow)
- Busy stylists (avatars with appointment count)
- Next upcoming client

The feeling: *"My business is active and growing."* Not: *"Here's 40 menu items."*

#### 4. Visual > tabular
Beauty industry users love visual software. Prefer:

- Calendar views over booking tables
- Staff cards with photos over text lists
- Service cards with icons over spreadsheet rows
- Status pills/badges over text labels
- Progress indicators over raw numbers

### Component Style Guide

| Component | Style |
|-----------|-------|
| **Cards** | Cream bg, soft shadow, 16px radius, generous padding (24px) |
| **Buttons (primary)** | Rose gold bg, charcoal text, 12px radius, 48px height mobile |
| **Buttons (secondary)** | Charcoal outline, cream bg, 12px radius |
| **Inputs** | Cream bg, stone border, 12px radius, 48px height for tap-friendliness |
| **Modals** | Bottom-sheet on mobile (slide up), centered on desktop, frosted-glass overlay |
| **Navigation** | Bottom tab bar on mobile (4–5 items max), sidebar on desktop (collapsed by default) |
| **Calendar** | Custom-styled — not default browser. Elegant date picker, visual time-slot grid |
| **Status badges** | Rounded pill, muted colour + subtle text — not harsh red/green/yellow |
| **Avatars** | Rounded, 48px, soft shadow, placeholder = initials on rose-gold gradient |
| **Empty states** | Elegant illustration + encouraging message ("No bookings yet — share your link!") |
| **Animations** | Framer Motion — subtle scale (0.98→1), fade-in (200ms), slide-up modals |

### Feature Positioning (Marketing Language)

| Technical Feature | User-Facing Language |
|-------------------|---------------------|
| Double-booking prevention | "No more double bookings" |
| Online booking flow | "Clients book while you sleep" |
| Automated notifications | "Automatic reminders" |
| Payment reference system | "Get paid faster" |
| Analytics dashboard | "Know your busiest days" |
| Multi-tenant | "Your own branded salon page" |
| Staff scheduling | "Your team's time, organised" |
| Waitlist | "Never lose a client" |

### SA-Specific Considerations

1. **WhatsApp-first** (future milestone) — booking confirmations, reminders, "running late" messaging. WhatsApp is infrastructure in SA.
2. **Low-data optimised** — fast pages, optimised images, lightweight frontend. Many users on mobile data with mid-range Android phones.
3. **Mixed payment methods** — EFT, card, cash, deposits. Not Stripe-only card culture.
4. **Multilingual readiness** — English first, but structure for isiZulu/Afrikaans in future.

### Public Landing Page Design

**Hero section:**
- Big statement: *"Salon bookings made beautiful"* or *"Run your salon from anywhere"*
- Phone mockup showing the elegant booking flow
- Elegant salon imagery (diverse SA representation)
- Simple CTA: **"Start Free"** (rose gold button) | "Book a Demo" (outline)

**Product screenshots:** Show the premium UI — calendar view, booking wizard, dashboard — not feature lists.

**Social proof:** Designed for SA salons. Trust badges. Testimonials.

---

## Milestones & Stories

Each milestone ends with a clear **E2E integration checkpoint** — a testable scenario that proves the vertical slice works end-to-end (frontend → API → DynamoDB → response).

---

### Milestone 1: Foundation — "Deploy Empty Infra & Login" 🏗️

**Goal:** Both repos scaffolded, all CDK stacks deployed (empty but functional), auth works, frontend loads at `glow.ivali.click`.

#### Backend Stories (glow-api)

| ID | Title | Description |
|----|-------|-------------|
| BE-001 | Initialise backend CDK project | `cdk init app --language typescript` in `glow-api`. Configure tsconfig, ESLint, esbuild. Set up `bin/app.ts`, `lib/stacks/`, `lib/constructs/`, `src/functions/`. Configure `cdk.json` with af-south-1 context. |
| BE-002 | Create Data Stack (DynamoDB) | Single DynamoDB table with PK/SK, GSI1 (GSI1PK/GSI1SK), GSI2 (GSI2PK/GSI2SK). PAY_PER_REQUEST billing, PITR enabled, encryption at rest, DynamoDB Streams (NEW_AND_OLD_IMAGES). RemovalPolicy.RETAIN for prod, DESTROY for dev. |
| BE-003 | Create Auth Stack (Cognito) | User Pool with email sign-in for staff/owners. Cognito groups: `superuser`, `tenant-admin`, `staff`. OIDC identity provider for client social login (Google). App client with SRP auth + authorization code grant. Custom domain: `auth-glow.ivali.click`. |
| BE-004 | Create API Stack (HTTP API v2) | HTTP API v2 with CORS config (allow `glow.ivali.click`), HttpUserPoolAuthorizer. Custom domain: `glow-api.ivali.click` with Route 53 A-record. CfnOutputs for API URL. |
| BE-005 | Create Notification Stack | EventBridge custom event bus. SQS queues (booking-events, reminder-events) with DLQs. Lambda consumers for SES email and SNS SMS. SES domain identity for `ivali.click`. EventBridge Scheduler for reminders. |
| BE-006 | Create DNS & Certificate Stack | Route 53 hosted zone for `ivali.click` (or import existing). ACM certificate in us-east-1 (for CloudFront) and af-south-1 (for API Gateway). Wildcard cert `*.ivali.click` + apex. |
| BE-007 | Create Frontend Hosting Stack | S3 bucket (private), CloudFront distribution with OAC, custom domain `glow.ivali.click`. CloudFront Function for SPA routing. Route 53 A/AAAA alias records. |
| BE-008 | Create App Stage | AppStage construct grouping all stacks (DNS → Data → Auth → API → Notification → Frontend). Cross-stack references via props. Dev/prod stage configs. |
| BE-009 | Shared Lambda utilities | DynamoDB DocumentClient singleton, response helpers, error handler middleware, input validation (zod), logging (structured JSON for CloudWatch), tenant context extractor from JWT claims. |
| BE-010 | Health check Lambda | GET `/health` — returns 200 + region + stage. Used for E2E smoke test after deploy. |

#### Frontend Stories (glow-web)

| ID | Title | Description |
|----|-------|-------------|
| FE-001 | Initialise Next.js project + Design System | `npx create-next-app@latest` with App Router, TypeScript, Tailwind, ESLint. Install ShadCN/UI (Zinc base → customise to Glow palette), Framer Motion, date-fns, react-hook-form, zod. Configure for static export (`output: 'export'`). Set up Glow design tokens in `tailwind.config.ts`: charcoal/cream/rose-gold palette, Manrope+Inter fonts (Google Fonts), custom shadows, 12–16px radius defaults. Create `globals.css` with CSS custom properties. Set up ShadCN theme overrides for Glow aesthetic. |
| FE-002 | Configure auth (Cognito) | AWS Amplify Auth or `amazon-cognito-identity-js`. Elegant login/register pages matching Glow brand (cream bg, centred card, Manrope heading, rose-gold CTA). Social login (Google OIDC). Token management. Auth context provider. Role-based route guards. Cognito hosted UI custom CSS (charcoal+cream+rose-gold). |
| FE-003 | API client setup | Fetch wrapper with auth token injection, error handling, retry logic. Type-safe API client. Base URL: `glow-api.ivali.click`. Config loading from `/config.json`. Elegant loading states (skeleton loaders on cream bg, subtle pulse animation). Toast notifications (ShadCN Sonner, styled to Glow palette). |
| FE-004 | App shell & navigation | **Mobile-first:** bottom tab bar (4 icons: Home/Calendar/Bookings/Profile), slide-up action sheets. **Desktop:** collapsible sidebar with Glow logo, role-based nav items. Cream background, charcoal nav, rose-gold active indicators. Smooth page transitions (Framer Motion fade/slide). Tenant branding zone (logo, salon name). Emotionally rewarding dashboard skeleton: today's bookings, revenue, next client. |

#### ✅ E2E Integration Checkpoint — Milestone 1
> **Test:** Deploy both repos to dev. Browse to `https://glow.ivali.click` → Next.js app loads. Click "Login" → Cognito hosted UI at `auth-glow.ivali.click` → sign up as superuser → redirect back. Call `https://glow-api.ivali.click/health` → returns 200 with `{ region: "af-south-1", stage: "dev" }`. Auth token is attached to API calls. Everything wired end-to-end.

---

### Milestone 2: Tenant Setup — "Create a Salon & Configure It" 🏪

**Goal:** Superuser can create a tenant (salon). Tenant admin can set up branches, categories, services, and staff. Full CRUD flows testable through the UI hitting real APIs.

#### Backend Stories

| ID | Title | Description |
|----|-------|-------------|
| BE-100 | Superuser: create/list/suspend tenants | POST/GET/PATCH `/superuser/tenants`. Create tenant record in DynamoDB. Set active/suspended status. Superuser-only via Cognito group authorisation. |
| BE-101 | Tenant admin: manage branches | POST/GET/PUT/DELETE `/admin/branches`. CRUD for branches under tenant. Each branch has name, address, phone, operating hours. Tenant-scoped via JWT `custom:tenantId`. |
| BE-102 | Tenant admin: manage categories | POST/GET/PUT/DELETE `/admin/categories`. Service categories (Hair, Nails, Skincare, etc.) scoped to tenant. |
| BE-103 | Tenant admin: manage services | POST/GET/PUT/DELETE `/admin/services`. Full service entity: title, category, price, duration, buffer_before, buffer_after, allergens, aftercare_tips, active flag. Tenant-scoped. |
| BE-104 | Tenant admin: manage staff | POST/GET/PUT/DELETE `/admin/staff`. Create staff user in Cognito (add to `staff` group), create staff record in DynamoDB linked to branch. Bio, slot_duration, break_duration, services they provide (M:N). |

#### Frontend Stories

| ID | Title | Description |
|----|-------|-------------|
| FE-100 | Superuser dashboard | Clean card grid of tenants — salon name, status badge (sage/gold/rose pill), member-since date. Create tenant: elegant slide-up form. Suspend/activate toggle with confirmation bottom-sheet. Search with cream input field. Emotionally rewarding: total active tenants count, growth trend. |
| FE-101 | Tenant admin: branch management | Branch cards with address, phone, hours displayed elegantly. Add/edit via slide-up form (mobile) or modal (desktop). Delete with soft confirmation dialog. Map preview placeholder. |
| FE-102 | Tenant admin: service catalogue | Category tabs (horizontal scroll on mobile). Service cards: name, price (R-formatted), duration, rose-gold "Edit" button. Add/edit form with visual duration picker. Active/inactive toggle (elegant switch). Clean empty state: "Add your first service" with illustration. |
| FE-103 | Tenant admin: staff management | Staff cards with avatar (photo or initials on rose-gold gradient), name, branch, services as pills. Add staff: elegant multi-step form (details → services → schedule). Photo upload with preview. Visual staff grid, not a table. |

#### ✅ E2E Integration Checkpoint — Milestone 2
> **Test:** Login as superuser → create a tenant "Glamour Studio" → tenant appears in list. Switch to tenant-admin role → create branch "Sandton" with address & hours. Add category "Hair". Add service "Balayage" (R850, 120min, 15min buffer). Add staff member "Thandi" assigned to Sandton branch with "Balayage" service. Verify all data persists across page refreshes. Verify tenant isolation: a second tenant cannot see Glamour Studio's data.

---

### Milestone 3: Scheduling — "Staff Sets Availability & Slots Show Up" 📅

**Goal:** Staff can set their working hours and blocked times. The slot generation API correctly computes available appointment slots. Admin can see the daily schedule.

#### Backend Stories

| ID | Title | Description |
|----|-------|-------------|
| BE-200 | Staff: set working hours | PUT `/staff/{staffId}/schedule`. Set per-day-of-week start/end times. is_active toggle per day. Stored as individual items: PK=STAFF#x, SK=SCHEDULE#mon. |
| BE-201 | Staff: manage blocked times | POST/GET/DELETE `/staff/{staffId}/blocked-times`. Vacations, sick days, training. Start/end date, reason, recurring flag (annual holidays). |
| BE-202 | Availability: slot generation API | GET `/availability?staffId=x&date=YYYY-MM-DD&serviceId=y`. Generate available slots using the canonical algorithm: load working hours → load blocked times → load existing bookings → compute slots with break/buffer times → filter past → return all slots with isAvailable flag. |
| BE-203 | Availability: staff by service+branch | GET `/availability/staff?serviceId=x&branchId=y&date=YYYY-MM-DD`. Return list of staff who provide the service at the branch, with availability indicator (any slots open on the given date). |

#### Frontend Stories

| ID | Title | Description |
|----|-------|-------------|
| FE-200 | Staff: schedule editor | Visual weekly grid (Mon–Sun) with elegant time range selectors. Toggle days on/off with smooth switch animation. Cream bg, soft shadow cards per day. Save with rose-gold button + success toast. Mobile: vertical day-by-day accordion. |
| FE-201 | Staff: blocked time manager | Visual calendar (month view) with blocked dates highlighted in dusty-rose. Add block: slide-up date range picker + reason + recurring toggle. Clean list of upcoming blocks below calendar. Swipe-to-delete on mobile. |
| FE-202 | Admin: daily schedule view | Beautiful timeline — staff as columns (with avatar), hours as rows. Booked appointments as elegant rounded blocks (colour-coded by status using Glow status palette). Tap block → slide-up appointment details. Filter by branch (horizontal pills). Current-time indicator line. |

#### ✅ E2E Integration Checkpoint — Milestone 3
> **Test:** Login as staff "Thandi" → set working hours Mon–Fri 08:00–17:00, off on weekends. Add blocked time for next Monday (training day). Save. Switch to client view → call availability API for Thandi + Balayage (120min) for next Tuesday → returns 08:00, 10:15, 12:30, 14:45 slots (accounting for 15min buffers). Call for Monday → returns empty (blocked). Call for Saturday → returns empty (day off). Admin daily schedule view shows Thandi's hours correctly.

---

### Milestone 4: Core Booking — "Client Books & Pays" 💳

**Goal:** Complete booking flow works: client browses services → selects staff/date/time → creates booking → receives payment reference → salon confirms payment → booking confirmed. Cancel and reschedule also work.

#### Backend Stories

| ID | Title | Description |
|----|-------|-------------|
| BE-300 | Public: list services for tenant | GET `/public/{tenantSlug}/services`. No auth required. Returns active services grouped by category with price + duration. |
| BE-301 | Create booking + payment ref | POST `/bookings`. Validate slot availability (double-booking prevention via conditional DynamoDB write). Generate booking_id (BK-XXXXXX), payment reference (PAY-XXXXX), management_token. Status: `pending`. Store PAYMENT_REF item. Emit `booking.created` event. |
| BE-302 | Admin: confirm payment | PATCH `/admin/bookings/{bookingId}/confirm-payment`. Salon staff marks payment received. Status: `pending` → `confirmed`. Emits `booking.confirmed` event. |
| BE-303 | Client: cancel booking | POST `/bookings/{bookingId}/cancel`. Via management_token (no auth) or authenticated. Status → `cancelled`. Releases slot. Emits `booking.cancelled` event. |
| BE-304 | Client: reschedule booking | POST `/bookings/{bookingId}/reschedule`. Validates new slot. Creates new booking, cancels old. Emits `booking.rescheduled` event. |
| BE-305 | Admin: mark completed/no-show | PATCH `/admin/bookings/{bookingId}/status`. Status transitions: confirmed→completed, confirmed→no_show. Enforces state machine. |
| BE-306 | Booking: get by management token | GET `/bookings/manage?token=<uuid>`. Returns booking details without auth. Used in email/SMS links. |
| BE-307 | Double-booking prevention | DynamoDB conditional put on slot-lock item. TTL-based slot holds. Optimistic concurrency with version counter. |

#### Frontend Stories

| ID | Title | Description |
|----|-------|-------------|
| FE-300 | Public: tenant landing page | Premium salon page at `glow.ivali.click/{tenantSlug}`. Hero with salon photo/logo, name, tagline. Service catalogue as elegant cards with price + duration. Staff section with avatar cards + "Book with [name]" CTA. Rose-gold "Book Now" floating action button on mobile. Clean, fast, Instagram-worthy aesthetic. No login required. |
| FE-301 | Booking wizard (5-step) | Premium step-by-step flow with progress indicator (rose-gold dots). Step 1: Service cards (tap to select, subtle scale animation). Step 2: Staff cards with photo, name, bio excerpt, availability dot. Step 3: Elegant calendar with disabled days greyed out. Step 4: Time slot grid (available = cream+charcoal, selected = rose-gold). Step 5: Confirmation card with summary + simple contact form (name, email, phone, notes). Each step animates in with Framer Motion slide. Mobile-optimised: full-screen steps. |
| FE-302 | Payment reference display | Elegant confirmation card: "Booking confirmed! 🎉" + large PAY-XXXXX reference + "Pay R850 via EFT" with bank details. Copy-to-clipboard (rose-gold button, success animation). Share via WhatsApp button. Clean, printable layout. |
| FE-303 | Booking management page | Via management_token link — elegant single-page view. Appointment details card (service, stylist with avatar, date/time, price). Status badge. Cancel button (with confirmation bottom-sheet). Reschedule button → re-enters wizard at date/time step. Clean, calm, no clutter. |
| FE-304 | Admin: booking dashboard | Visual-first: today's bookings as timeline cards (not a data table). Filter pills (date, branch, staff, status). Each booking card: client name, service, staff avatar, time, status pill. Tap → slide-up detail panel with "Confirm Payment" / "Mark Complete" / "No-Show" actions. Search bar (cream input). Revenue summary card at top. |
| FE-305 | Admin: calendar view | Beautiful weekly/daily calendar. Staff as columns, time as rows. Appointments as rounded blocks colour-coded with Glow status palette. Tap to view/manage. Swipe to change days on mobile. Branch filter pills. Current-time red line indicator. Smooth transitions between day/week views. |

#### ✅ E2E Integration Checkpoint — Milestone 4
> **Test:** Browse to `glow.ivali.click/glamour-studio` (no login) → see Balayage service listed. Click "Book Now" → wizard: select Balayage → select Thandi → select next Tuesday → select 10:15 slot → enter name/email/phone → submit. See payment reference PAY-XXXXX with "Pay R850 via EFT" instructions. Login as salon admin → booking dashboard shows pending booking. Click "Confirm Payment" → status changes to confirmed. Try to book the same 10:15 slot again → rejected (double-booking prevention). Use management token link to cancel → status becomes cancelled → 10:15 slot becomes available again. Test reschedule flow.

---

### Milestone 5: Notifications — "Automated Emails & SMS" 📧

**Goal:** All booking lifecycle events trigger email (SES) and SMS (SNS) notifications. Reminders fire automatically before appointments.

#### Backend Stories

| ID | Title | Description |
|----|-------|-------------|
| BE-400 | Notification: booking created | EventBridge rule → SQS → Lambda. Email + SMS to client: booking confirmation with payment reference + management link. Notify salon admin/staff. |
| BE-401 | Notification: payment confirmed | Email/SMS to client: "Payment received, booking confirmed" with appointment details + management link. |
| BE-402 | Notification: booking cancelled | Email/SMS to client + admin: cancellation confirmation. |
| BE-403 | Notification: 24h reminder | EventBridge Scheduler cron. Query bookings 24h away, status=confirmed. Send reminder. Set `reminded_24h` flag. |
| BE-404 | Notification: 1h reminder | Same pattern, 1h window. Set `reminded_1h` flag. |
| BE-405 | Notification: reschedule | Email/SMS with old vs new appointment details. |
| BE-406 | Notification: post-appointment review | Scheduler, query completed bookings 2h ago, send review request email. |
| BE-407 | Notification templates | SES HTML email templates (tenant-branded with logo/colours). SMS text templates. All use `@ivali.click` sender domain. |

#### Frontend Stories

| ID | Title | Description |
|----|-------|-------------|
| FE-400 | Admin: notification preferences | Elegant settings card. Toggle switches (styled to Glow palette) for email/SMS per notification type. Custom reminder timings via dropdown. Preview email template button. Clean, minimal — one card per notification type. |
| FE-401 | Client: notification preferences | Simple preferences page (accessible from booking management link). Toggle SMS reminders, email preferences. Rose-gold save button. Reassuring copy: "We'll only send what matters." |

#### ✅ E2E Integration Checkpoint — Milestone 5
> **Test:** Create a booking → receive confirmation email from `noreply@ivali.click` with payment ref + management link + SMS. Confirm payment → receive "booking confirmed" email + SMS. Cancel a booking → cancellation emails sent to client + admin. Create a confirmed booking for tomorrow → 24h reminder email fires. Verify SES delivery metrics in CloudWatch. Click management link in email → opens booking management page at `glow.ivali.click`.

---

### Milestone 6: Advanced Booking — "Waitlist, Recurring & Walk-ins" 🔄

**Goal:** Clients can join waitlists for fully-booked slots. Salons can create recurring appointment series and process walk-in clients.

#### Backend Stories

| ID | Title | Description |
|----|-------|-------------|
| BE-500 | Waitlist: add entry | POST `/waitlist`. Service, optional staff, preferred dates/times. |
| BE-501 | Waitlist: check on cancellation | On cancellation, query waitlist matches. Emit `waitlist.slot_available` event. Notify waitlisted clients. |
| BE-502 | Waitlist: remove entry | DELETE `/waitlist/{id}`. Auto-remove after notification + booking. |
| BE-503 | Recurring: create series | POST `/bookings/recurring`. Recurrence rule (weekly/monthly) + count. Parent + child bookings. Validate all slots. |
| BE-504 | Recurring: cancel series | DELETE `/bookings/recurring/{parentId}`. Cascade cancel futures. Single-occurrence cancel option. |
| BE-505 | Walk-in: create | POST `/bookings/walk-in`. Staff-only. Status=`walk_in`, start_time=now. Bypasses advance validation. |

#### Frontend Stories

| ID | Title | Description |
|----|-------|-------------|
| FE-500 | Client: join waitlist | Elegant "Notify me when available" button (rose-gold outline) on fully-booked slots. Bottom-sheet: preferred dates/times. Manage entries in profile as waitlist cards. Encouraging empty state. |
| FE-501 | Admin: waitlist view | Waitlisted clients per service/staff — card layout with client avatar, preferred times, "Assign slot" rose-gold button. Visual count badge on nav. |
| FE-502 | Admin: create recurring booking | Elegant recurrence form: frequency pills (Weekly/Monthly), count stepper, visual preview calendar with rose-gold date highlights. Conflict warnings as gentle amber banners. |
| FE-503 | Admin: walk-in booking | Quick-add floating action button → bottom-sheet: select service + staff → "Book now" rose-gold CTA. Minimal form, tap-tap-done. |

#### ✅ E2E Integration Checkpoint — Milestone 6
> **Test:** All of Thandi's Tuesday slots are booked. Client clicks "Notify me" on Balayage → joins waitlist. Another client cancels their 10:15 slot → waitlisted client receives email/SMS notification that a slot opened. Admin creates recurring weekly booking for client (4 weeks of Balayage, Tuesdays 14:45) → 4 bookings appear on calendar. Cancel the series → all 4 cancelled. Staff creates walk-in booking → appears immediately on dashboard with `walk_in` status.

---

### Milestone 7: Analytics & CRM — "Business Insights" 📊

**Goal:** Salon admins see booking analytics, revenue, and client history. Superuser sees platform-wide metrics.

#### Backend Stories

| ID | Title | Description |
|----|-------|-------------|
| BE-600 | Admin: booking analytics | GET `/admin/analytics`. Bookings/day/week/month, revenue, no-show rate, popular services, staff utilisation. |
| BE-601 | Admin: client history | GET `/admin/clients/{clientId}/history`. All bookings, total spend, last visit, favourite services/staff. |
| BE-602 | Superuser: platform analytics | GET `/superuser/analytics`. Active tenants, total bookings, revenue per tenant. |

#### Frontend Stories

| ID | Title | Description |
|----|-------|-------------|
| FE-600 | Admin: analytics dashboard | Emotionally rewarding insights. Big number cards (revenue, bookings, no-show %) with trend arrows on cream cards. Elegant charts (Recharts styled to Glow palette — rose-gold lines, charcoal axes). Popular services ranked visually. Staff utilisation bars. Date range + branch filter pills. Mobile: stacked cards, swipe between metrics. |
| FE-601 | Admin: client CRM view | Client grid with avatars (photo or initials on rose-gold gradient). Search (cream input). Tap client → profile card: contact info, booking timeline (visual, not table), total spend, favourite service, notes. "Book for client" rose-gold CTA. Feels like a premium address book. |
| FE-602 | Superuser: platform dashboard | Platform overview — tenant cards with logo, name, KPI badges (bookings, revenue, status). Growth chart. Active vs suspended visual split. Big headline numbers. Clean, executive feel. |

#### ✅ E2E Integration Checkpoint — Milestone 7
> **Test:** After running milestones 2–6 with test data: Login as tenant admin → analytics dashboard shows charts with real booking data. Bookings-per-week chart renders. Revenue shows R850 × confirmed bookings. Client CRM shows Thandi's client with booking history and total spend. Login as superuser → platform dashboard shows "Glamour Studio" tenant with its KPIs.

---

### Milestone 8: CI/CD — "Automated Pipelines" 🚀

**Goal:** Both repos have GitHub Actions workflows: PR checks (lint/test/synth), auto-deploy to dev on merge, manual approval for prod. OIDC auth (no stored AWS keys).

#### Backend Workflow Stories

| ID | Title | Description |
|----|-------|-------------|
| CI-001 | Backend: PR workflow | On PR to main: lint (ESLint), type-check (tsc), unit tests (Jest), `cdk synth`. Pin actions by SHA. OIDC for AWS creds. |
| CI-002 | Backend: deploy to dev | On merge to main: `cdk deploy --all` to dev. OIDC assume role. Integration tests post-deploy. |
| CI-003 | Backend: deploy to prod | Manual approval. Tag-based release. `cdk deploy --all` to prod. CloudFront invalidation. |

#### Frontend Workflow Stories

| ID | Title | Description |
|----|-------|-------------|
| CI-004 | Frontend: PR workflow | On PR to main: lint, type-check, build (`next build`). Optional Lighthouse CI. |
| CI-005 | Frontend: deploy to dev | On merge to main: build → S3 upload → CloudFront invalidation. OIDC. Env-specific config.json. |
| CI-006 | Frontend: deploy to prod | Manual approval. Tag-based release. Prod config → S3 → CloudFront invalidation. |

#### ✅ E2E Integration Checkpoint — Milestone 8
> **Test:** Push a backend PR → GitHub Actions runs lint + test + cdk synth → all pass. Merge to main → auto-deploys to dev environment. Visit `https://dev-glow.ivali.click` → app works. Push a frontend PR → lint + build passes. Tag a release `v1.0.0` → manual approval → deploys to prod at `https://glow.ivali.click`.

---

## Technology Stack Summary

### Backend (glow-api)
- **Language**: TypeScript (Node 22)
- **IaC**: AWS CDK v2
- **API**: HTTP API v2 (API Gateway) — custom domain: `glow-api.ivali.click`
- **Compute**: Lambda (NodejsFunction, ARM64, Graviton2)
- **Database**: DynamoDB (single-table, on-demand)
- **Auth**: Cognito (User Pool + OIDC) — custom domain: `auth-glow.ivali.click`
- **Events**: EventBridge + SQS + DynamoDB Streams
- **Email**: SES (domain: `ivali.click`)
- **SMS**: SNS
- **DNS**: Route 53 (`ivali.click`)
- **CDN**: CloudFront (custom domain: `glow.ivali.click`)
- **Certificates**: ACM (us-east-1 for CloudFront, af-south-1 for API Gateway)
- **Observability**: CloudWatch Logs/Metrics/Alarms, X-Ray tracing

### Frontend (glow-web)
- **Framework**: Next.js (App Router, static export)
- **UI**: ShadCN/UI + Tailwind CSS (custom Glow theme: charcoal + cream + rose-gold)
- **Typography**: Manrope (headlines) + Inter (body) — Google Fonts, variable-weight
- **Animations**: Framer Motion (subtle scale, fade, slide-up transitions)
- **Charts**: Recharts (styled to Glow palette)
- **Forms**: react-hook-form + zod
- **Dates**: date-fns
- **Auth**: amazon-cognito-identity-js or AWS Amplify Auth
- **State**: React Context + SWR or TanStack Query
- **Hosting**: S3 + CloudFront (OAC) at `glow.ivali.click`
- **Design**: Mobile-first, tap-first, low cognitive load, visual > tabular

### CI/CD
- **Platform**: GitHub Actions
- **Auth**: OIDC (no long-lived AWS keys)
- **Environments**: dev (`dev-glow.ivali.click`, auto-deploy) → prod (`glow.ivali.click`, manual approval, tag-based)

## Notes & Considerations

- **Domain**: `ivali.click` is already owned. Route 53 hosted zone will be created (or imported if already exists). NS records must point to Route 53 if domain is registered elsewhere.
- **af-south-1 service availability**: Verify EventBridge Scheduler, SES, Cognito custom domains are available in Cape Town region. Fallback: use eu-west-1 for SES if needed, cross-region ACM cert for CloudFront always in us-east-1.
- **DynamoDB single-table design**: All entities in one table. Use PK/SK prefixes for entity separation. GSIs for cross-entity queries. Keep items under 400KB.
- **Tenant isolation**: All API operations extract `tenantId` from JWT claims and scope all DynamoDB queries accordingly. No cross-tenant data leakage.
- **SAST timezone**: Hardcode `Africa/Johannesburg`. No UTC conversion. All times stored and displayed in SAST.
- **Soft deletes**: Use `deletedAt` attribute + filter in queries. Never hard-delete bookings.
- **Payment flow**: Generate reference → client pays offline (EFT/deposit) → salon confirms in-app → booking confirmed. No payment gateway integration.
- **Environment separation**: dev and prod use separate DynamoDB tables, Cognito pools, API Gateway stages. Same CDK code, different context values.
