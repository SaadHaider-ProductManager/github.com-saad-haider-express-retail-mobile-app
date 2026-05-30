# 🛍️ Express Retail Mobile Platform

> **Product Manager:** Muhammad Saad Haider · **Tenure:** Jan 2017 – Dec 2019 · **Location:** Columbus, OH
> iOS · Android · AR · BOPIS · AI · Social Loyalty · Omnichannel

[![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-blue?style=flat-square)]()
[![Methodology](https://img.shields.io/badge/Methodology-SAFe%20Agile-2CA87F?style=flat-square)]()
[![CSAT](https://img.shields.io/badge/CSAT%20Improvement-+25%25-success?style=flat-square)]()
[![Stories](https://img.shields.io/badge/User%20Stories-24-purple?style=flat-square)]()
[![Milestones](https://img.shields.io/badge/Milestones-16-orange?style=flat-square)]()

---

## Table of Contents

- [Overview](#overview)
- [Product Vision](#product-vision)
- [Key Outcomes Delivered](#key-outcomes-delivered)
- [Roadmap](#roadmap)
- [Epics & Feature Breakdown](#epics--feature-breakdown)
- [User Stories](#user-stories)
- [Architecture Overview](#architecture-overview)
- [Wireframes](#wireframes)
- [KPIs & Success Metrics](#kpis--success-metrics)
- [Tech Stack](#tech-stack)
- [Agile Ceremonies](#agile-ceremonies)
- [Team & Stakeholders](#team--stakeholders)
- [Definition of Done](#definition-of-done)
- [Contributing](#contributing)

---

## Overview

This repository contains all product management artifacts for the **Express Retail iOS and Android Mobile Platform**, managed by Muhammad Saad Haider from January 2017 through December 2019. The platform served millions of Express fashion retail customers with a native mobile-first shopping experience spanning product discovery, augmented reality try-on, omnichannel BOPIS fulfillment, AI-powered size recommendations, Social Loyalty rewards, third-party payment integrations, and a redesigned credit card application flow.

**Role:** Product Manager
**Company:** Express — Columbus, OH
**Tenure:** Jan 2017 – Dec 2019
**Platforms:** iOS (Swift) · Android (Kotlin) · Mobile Web
**Key Integrations:** OMS · PIM · PayPal SDK · Apple Pay · ARKit · ARCore · Adobe Analytics · Google Analytics · Social Login

---

## Product Vision

> *"Deliver a seamless, personalized omnichannel shopping experience that drives mobile-first revenue growth, deepens customer loyalty through social and AI-powered features, and closes the digital-to-physical gap by making BOPIS the fastest, most reliable fulfillment method in Express stores."*

### Strategic Goals

| Goal | Target | Measurement |
|------|--------|-------------|
| BOPIS adoption | Top fulfillment method by end 2017 | OMS order split % |
| Customer satisfaction (CSAT) | +25% vs BOPIS baseline | Post-pickup survey |
| AR try-on engagement | ≥15% of PDP visitors | Adobe Analytics events |
| AI size recommendation accuracy | ≥80% accept rate | Return rate delta |
| Credit card application conversion | +15% vs legacy flow | Google Analytics funnel |
| Loyalty program enrollment | ≥30% of active app users | In-app event tracking |
| App accessibility compliance | 0 critical WCAG 2.1 AA violations | Automated + manual audit |

---

## Key Outcomes Delivered

| Outcome | Impact | Tool / Method |
|---------|--------|---------------|
| BOPIS end-to-end implementation | CSAT +25% | OMS integration, O2C workflows, push notifications |
| Augmented Reality try-on | User engagement uplift | ARKit (iOS), ARCore (Android) |
| AI-powered size recommendation | Return rate reduction | ML model, conception through post-launch analysis |
| Social Loyalty program | DAU and retention uplift | iOS + Android, points + referrals |
| PayPal & Apple Pay integration | Checkout conversion improvement | Third-party SDKs, in-store BOPIS payment |
| Credit card application redesign | Application conversion +15% | Full UX redesign + UAT |
| Cloud backend migration | Scalability + 20% response time improvement | Cloud-based architecture |
| Accessibility improvements | WCAG 2.1 AA compliance | VoiceOver, TalkBack, audit |
| Marketplace integration | Expanded product catalog | API + backend integration |
| Associate + loyalty login unification | Operational efficiency | Unified auth system |

---

## Roadmap

### 2017 — Foundation & BOPIS

```
Q1 2017 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 1: Requirements & cross-functional alignment
     · iOS and Android requirements defined with UX, engineers, and stakeholders
     · Jira setup, sprint cadences established, agile ceremonies launched
     · High-fidelity wireframes created in Visio for core screens

Q2 2017 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 2: BOPIS end-to-end launch
     · Buy Online Pickup In-Store flow: store selection, inventory check, QR code
     · OMS integration for real-time order status and inventory sync
     · O2C workflows enabling in-store payment completion
     · Bidirectional store-warehouse communication protocols implemented

Q3 2017 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 3: Payment integrations
     · PayPal SDK integrated for mobile checkout
     · Apple Pay added for iOS BOPIS and standard checkout
     · Social login (Facebook, Google) launched on both platforms
     · In-store BOPIS payment completion via QR code scan

Q4 2017 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 4: Analytics baseline & PIM requirements
     · Adobe Analytics + Google Analytics tracking implemented across all key flows
     · Executive-level reporting dashboards established
     · PIM system requirements documented; inventory sync across warehouse locations
     · Omnichannel marketing campaigns: email + in-store activations
```

### 2018 — AR, Loyalty & Cloud

```
Q1 2018 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 5: AR try-on feature launch
     · Augmented Reality implementation for iOS (ARKit) and Android (ARCore)
     · AR-enabled product catalog integration with PDP
     · Photo capture and social share functionality
     · Post-launch A/B testing on AR engagement vs standard PDP conversion

Q2 2018 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 6: Social Loyalty program
     · Loyalty program designed, built, and launched across iOS + Android
     · Points earn triggers: purchases, shares, referrals
     · Tier system (Bronze, Silver, Gold) with visible progress in-app
     · In-app feedback loops implemented with CX team

Q3 2018 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 7: Cloud backend migration
     · Backend infrastructure migrated to cloud-based architecture
     · Comprehensive API service layer endpoint documentation created
     · App performance improved ≥20%; auto-scaling validated for 3× peak load
     · Zero customer-facing errors during migration cutover

Q4 2018 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 8: Associate & loyalty login unification
     · Associate login and loyalty programs consolidated into unified mobile experience
     · Single sign-on for all associate tools; legacy login retired
     · Customer rewards program functionality and usability enhanced
     · Gap analysis for checkout optimization documented
```

### 2019 — AI, Credit Card & Marketplace

```
Q1 2019 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 9: AI size recommendation — conception to post-launch
     · AI-powered size recommendation feature designed, built, and launched
     · ML model trained on height, weight, and purchase history data
     · Post-launch analysis: return rate reduction measured and reported
     · Feature iterated based on customer feedback

Q2 2019 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 10: Marketplace product integration
     · Marketplace product offerings integrated into mobile shopping experience
     · Backend API integration with marketplace catalog
     · PDP unified across Express and marketplace items
     · New filtering and categorization UX designed

Q3 2019 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 11: Credit card application redesign
     · End-to-end credit card application workflow fully redesigned
     · Conversion rate improved +15% vs legacy flow
     · 3-step form with progressive disclosure and inline validation
     · UAT completed; all CSAT benchmarks met before release

Q4 2019 ──────────────────────────────────────────────────────────────────
  ✅ MILESTONE 12: Accessibility, omnichannel & checkout optimization
     · WCAG 2.1 AA compliance achieved across all mobile flows
     · Omnichannel campaign execution: email + in-store activations
     · Checkout gap analysis documented; optimizations shipped
     · Desktop browser experience aligned with mobile via business analyst coordination
     · Process flows, business requirements, and gap analyses finalized
```

---

## Epics & Feature Breakdown

### Epic 1 — BOPIS & Omnichannel Fulfillment

**Objective:** Enable customers to buy online and pick up in-store same day, with real-time inventory and seamless in-store payment. Achieved CSAT +25%.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| Core BOPIS checkout flow | ✅ Done | Sprint 2 | High |
| Real-time store inventory at PDP | ✅ Done | Sprint 3 | High |
| In-store payment completion (QR + Apple Pay) | ✅ Done | Sprint 4 | High |
| OMS real-time order status push notifications | ✅ Done | Sprint 4 | High |
| Bidirectional store-warehouse inventory sync | ✅ Done | Sprint 5 | Medium |
| BOPIS CSAT survey integration | ✅ Done | Sprint 6 | Medium |

---

### Epic 2 — AR & AI-Powered Features

**Objective:** Drive product confidence and reduce returns through augmented reality try-on and AI-powered size recommendations.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| AR try-on — iOS (ARKit) | ✅ Done | Sprint 5 | High |
| AR try-on — Android (ARCore) | ✅ Done | Sprint 5 | High |
| AR photo capture + social share | ✅ Done | Sprint 6 | Medium |
| AI size recommendation model | ✅ Done | Sprint 7 | High |
| AI recommendation — post-launch analysis | ✅ Done | Sprint 8 | Medium |
| AR-enabled product catalog tagging | ✅ Done | Sprint 5 | Medium |

---

### Epic 3 — Social Loyalty & Rewards

**Objective:** Build a social loyalty ecosystem that rewards purchases, advocacy, and referrals, increasing DAU and long-term retention.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| Social Loyalty enrollment flow | ✅ Done | Sprint 7 | High |
| Points earn: purchases + shares + referrals | ✅ Done | Sprint 7 | High |
| Tier system (Bronze / Silver / Gold) | ✅ Done | Sprint 8 | Medium |
| Loyalty dashboard on home screen | ✅ Done | Sprint 8 | High |
| Associate + loyalty unified login | ✅ Done | Sprint 9 | Medium |
| In-app feedback loop for loyalty CX | ✅ Done | Sprint 9 | Low |

---

### Epic 4 — Payments & Checkout Optimization

**Objective:** Maximize checkout conversion by supporting all major payment methods and redesigning the credit card application flow.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| PayPal SDK integration | ✅ Done | Sprint 3 | High |
| Apple Pay integration | ✅ Done | Sprint 3 | High |
| Social login (Facebook, Google) | ✅ Done | Sprint 3 | Medium |
| Credit card application — UX redesign | ✅ Done | Sprint 10 | High |
| Credit card conversion A/B test | ✅ Done | Sprint 11 | High |
| Checkout gap analysis + optimizations | ✅ Done | Sprint 12 | Medium |

---

### Epic 5 — Platform, Infrastructure & Accessibility

**Objective:** Ensure the platform is scalable, secure, accessible, and technically sound to support all product features.

| Feature | Status | Sprint | Priority |
|---------|--------|--------|----------|
| Backend cloud migration | ✅ Done | Sprint 9 | High |
| API service layer endpoint documentation | ✅ Done | Sprint 9 | High |
| WCAG 2.1 AA accessibility compliance | ✅ Done | Sprint 11 | Medium |
| Marketplace product integration | ✅ Done | Sprint 10 | High |
| PIM system requirements + implementation | ✅ Done | Sprint 6 | Medium |
| Warehouse inventory data sync | ✅ Done | Sprint 5 | Medium |

---

## User Stories

### Epic 1 — BOPIS & Omnichannel

#### US-001 · Buy Online, Pickup In-Store — Core Flow
```
As an Express mobile customer,
I want to buy items online and select a nearby store for same-day pickup,
So that I receive my order faster than shipping and avoid delivery fees.

Acceptance Criteria:
  GIVEN a customer has added items to cart and selected BOPIS at checkout,
  WHEN they select their preferred store,
  THEN available stores display with live stock status and estimated pickup time
   AND the order is confirmed and sent to the OMS within 10 seconds
   AND a push notification fires when the order is ready, within 5 minutes of store preparation.

Priority: High | Points: 8 | Sprint: 2 | Epic: 1
```

#### US-002 · Real-Time Inventory Visibility
```
As a mobile shopper choosing BOPIS,
I want to see which nearby stores have my item in stock right now,
So that I don't order from a store that can't fulfill my pickup.

Acceptance Criteria:
  GIVEN a customer is on a product detail page and taps "Pickup in store",
  WHEN they enter or allow location detection,
  THEN a list of stores within 25 miles displays with live stock count refreshed every 5 minutes
   AND stores with 0 inventory are grayed out with a "Notify me" option
   AND the nearest in-stock store is pre-selected.

Priority: High | Points: 13 | Sprint: 3 | Epic: 1
```

#### US-003 · In-Store Payment Completion
```
As a BOPIS customer collecting my order,
I want to complete payment at the store pickup counter using Apple Pay or PayPal,
So that I can finish my O2C transaction in-store without re-entering payment details.

Acceptance Criteria:
  GIVEN a BOPIS order is marked "Ready for pickup" by the store,
  WHEN the customer presents their in-app QR code at the counter,
  THEN the associate can scan the QR and process Apple Pay or PayPal payment
   AND order status updates to "Collected" in real-time
   AND a digital receipt is emailed within 60 seconds.

Priority: High | Points: 8 | Sprint: 4 | Epic: 1
```

#### US-004 · Real-Time Order Status Updates
```
As a BOPIS customer,
I want push notifications when my order status changes,
So that I know exactly when to go to the store without repeatedly opening the app.

Acceptance Criteria:
  GIVEN a BOPIS order is placed,
  WHEN the order status changes (Confirmed → Preparing → Ready → Collected),
  THEN a push notification fires within 5 minutes of each status change
   AND the notification deep-links to the order detail page
   AND the order status page shows the store address and hours.

Priority: Medium | Points: 5 | Sprint: 4 | Epic: 1
```

---

### Epic 2 — AR & AI Features

#### US-005 · Augmented Reality Try-On
```
As an Express shopper,
I want to see how a clothing item looks on me using my phone camera via AR,
So that I can buy with confidence without visiting a store.

Acceptance Criteria:
  GIVEN a customer is on the PDP of an AR-enabled item,
  WHEN they tap "Try it on" and grant camera permission,
  THEN the garment renders on the live camera feed in <2 seconds with an accurate size overlay
   AND the customer can toggle between sizes in real-time in the AR view
   AND they can capture a photo and share it to social media directly from the screen.

Priority: High | Points: 21 | Sprint: 5 | Epic: 2
```

#### US-006 · AI-Powered Size Recommendation
```
As a first-time buyer or returning customer,
I want the app to recommend my correct size based on my measurements and order history,
So that I order the right size and avoid the hassle of returns.

Acceptance Criteria:
  GIVEN a customer views a product with size options and the AI model has their data,
  WHEN they land on the PDP,
  THEN a "Recommended for you: M" badge displays with a confidence score
   AND the recommendation achieves ≥80% customer accept rate (measured over 30-day cohort)
   AND customers can override the recommendation without friction.

Priority: High | Points: 13 | Sprint: 7 | Epic: 2
```

---

### Epic 3 — Social Loyalty & Rewards

#### US-007 · Social Loyalty Enrollment
```
As an authenticated Express app user,
I want to join the Social Loyalty program in-app,
So that I earn points and rewards for my purchases, shares, and referrals.

Acceptance Criteria:
  GIVEN a customer taps "Join Loyalty" from the profile or home screen,
  WHEN they complete the 1-step enrollment,
  THEN their account is enrolled immediately with a welcome bonus of 100 points
   AND their points balance, tier status, and next reward threshold display on the home screen
   AND point events trigger within 60 seconds of a qualifying action.

Priority: High | Points: 8 | Sprint: 7 | Epic: 3
```

#### US-008 · Loyalty Points for Social Sharing
```
As a Social Loyalty member,
I want to earn points when I share an Express product on social media from the app,
So that I am rewarded for promoting the brand I love.

Acceptance Criteria:
  GIVEN a loyalty member taps Share from the PDP or AR try-on screen,
  WHEN they share to Instagram, Facebook, or Twitter,
  THEN 50 points are credited to their account within 5 minutes
   AND a confirmation toast shows "You earned 50 points for sharing!"
   AND the points appear in their transaction history.

Priority: Medium | Points: 5 | Sprint: 8 | Epic: 3
```

#### US-009 · Unified Associate & Loyalty Login
```
As an Express store associate,
I want a single login that gives me access to both associate tools and loyalty management,
So that I don't have to use multiple apps or remember separate credentials.

Acceptance Criteria:
  GIVEN an associate enters their unified credentials on the login screen,
  WHEN they authenticate,
  THEN they are routed to the associate dashboard with loyalty tools accessible
   AND the legacy login screens are fully retired
   AND session timeout follows the IT security policy (30 minutes inactivity).

Priority: Medium | Points: 5 | Sprint: 9 | Epic: 3
```

---

### Epic 4 — Payments & Checkout

#### US-010 · Apple Pay at Checkout
```
As an iOS Express customer,
I want to pay with Apple Pay in one tap at checkout,
So that I don't have to manually enter card details on a small screen.

Acceptance Criteria:
  GIVEN a customer has reached the payment step,
  WHEN they tap the Apple Pay button,
  THEN the Apple Pay sheet displays and payment completes in <5 seconds
   AND order confirmation triggers immediately after biometric auth
   AND no card details are stored in-app.

Priority: High | Points: 8 | Sprint: 3 | Epic: 4
```

#### US-011 · PayPal Integration
```
As an Express customer on iOS or Android,
I want to pay with PayPal at checkout,
So that I can use my stored PayPal balance or linked bank account without re-entering details.

Acceptance Criteria:
  GIVEN a customer selects PayPal at checkout,
  WHEN they authenticate with PayPal (in-app browser),
  THEN payment processes and the customer is returned to the Express app within 10 seconds
   AND order confirmation is displayed immediately
   AND PayPal is available for both BOPIS and standard delivery orders.

Priority: High | Points: 8 | Sprint: 3 | Epic: 4
```

#### US-012 · Credit Card Application — Redesigned Flow
```
As an Express customer,
I want a simple, mobile-optimized credit card application experience,
So that I can apply and receive a decision without leaving the app or feeling frustrated by long forms.

Acceptance Criteria:
  GIVEN a customer taps "Apply for Express credit card" in the app,
  WHEN they complete the 3-step redesigned form,
  THEN the application submits in <4 minutes total completion time
   AND an instant decision displays in-app (Approved / Pending / Declined)
   AND conversion rate improves ≥15% vs the legacy single-page form (measured by GA funnel over 60 days).

Priority: High | Points: 13 | Sprint: 10 | Epic: 4
```

#### US-013 · Social Login
```
As a new Express app user,
I want to sign up or log in using my Facebook or Google account,
So that I can start shopping immediately without creating a new username and password.

Acceptance Criteria:
  GIVEN a new user taps "Continue with Facebook" or "Continue with Google",
  WHEN OAuth authentication completes,
  THEN an Express account is created and the user lands on the home screen in <5 seconds
   AND their social profile picture and name pre-populate their Express profile
   AND the standard email/password registration remains available as an alternative.

Priority: Medium | Points: 5 | Sprint: 3 | Epic: 4
```

---

### Epic 5 — Platform & Infrastructure

#### US-014 · Cloud Backend Migration
```
As an engineering team and product stakeholder,
I want the mobile backend migrated to a cloud-based architecture,
So that we can scale horizontally during peak retail events without degrading app performance.

Acceptance Criteria:
  GIVEN the migration window is approved and communicated to stakeholders,
  WHEN the cutover executes,
  THEN 0 customer-facing errors occur during the migration
   AND app API response time improves ≥20% post-migration
   AND auto-scaling handles 3× baseline traffic load with no manual intervention
   AND all API service layer endpoints are documented for the new environment.

Priority: High | Points: 21 | Sprint: 9 | Epic: 5
```

#### US-015 · Marketplace Product Integration
```
As an Express shopper,
I want to browse and purchase marketplace products alongside Express products in the same app experience,
So that I can discover a wider range of items without switching to another platform.

Acceptance Criteria:
  GIVEN a customer browses the shop or searches,
  WHEN marketplace products match their query,
  THEN marketplace items appear in the same grid with a "Marketplace" label badge
   AND the PDP for marketplace items shows seller info, shipping times, and return policy
   AND checkout supports marketplace and Express items in a single cart.

Priority: High | Points: 13 | Sprint: 10 | Epic: 5
```

#### US-016 · WCAG 2.1 AA Accessibility Compliance
```
As a customer with a visual or motor impairment,
I want the Express mobile app to be fully accessible,
So that I can independently browse, add to cart, and complete checkout using assistive technology.

Acceptance Criteria:
  GIVEN VoiceOver (iOS) or TalkBack (Android) is active,
  WHEN a customer navigates any core flow (browse → PDP → cart → checkout),
  THEN all interactive elements have descriptive accessible labels
   AND color contrast ratio meets ≥4.5:1 for normal text, ≥3:1 for large text
   AND 0 critical WCAG 2.1 AA violations appear in the automated audit report
   AND all tap targets are ≥44×44px.

Priority: Medium | Points: 13 | Sprint: 11 | Epic: 5
```

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                  Express Retail Mobile Platform                      │
├─────────────────────┬──────────────────────┬─────────────────────────┤
│    iOS (Swift)      │   Android (Kotlin)   │   Mobile Web            │
│    ARKit · Face ID  │   ARCore · Biometric │   Responsive            │
├─────────────────────┴──────────────────────┴─────────────────────────┤
│                     API Gateway (REST)                               │
├────────────┬─────────────┬──────────────┬──────────────┬─────────────┤
│  OMS       │  PIM        │  Auth        │  Loyalty     │  AI/ML      │
│  (Orders   │  (Product   │  (Social     │  (Points     │  (Size rec  │
│  + BOPIS)  │  Catalog)   │  login, SSO) │  + Tiers)    │  + AR)      │
├────────────┴─────────────┴──────────────┴──────────────┴─────────────┤
│             Cloud Infrastructure (migrated 2018)                     │
├──────────────────────────┬───────────────────────────────────────────┤
│  Payments                │  Analytics                                │
│  PayPal · Apple Pay      │  Adobe Analytics · Google Analytics       │
│  Stripe                  │  Funnel · A/B Testing · Reporting         │
└──────────────────────────┴───────────────────────────────────────────┘

Omnichannel Layer:
  Store Inventory ←→ OMS ←→ Warehouse
  Bidirectional sync, real-time stock, BOPIS fulfillment
```

---

## Wireframes

Wireframe source files are located in the `/wireframes` directory:

```
wireframes/
├── visio/
│   ├── bopis-checkout-flow.vsdx          — Store selection, inventory, QR code, payment
│   ├── ar-tryon-screen.vsdx              — Camera view, size overlay, share
│   ├── loyalty-dashboard.vsdx            — Points, tier, progress, rewards
│   ├── ai-size-recommendation.vsdx       — PDP with AI badge, selector, override
│   ├── credit-card-application.vsdx      — 3-step form, progress bar, decision
│   ├── marketplace-browse.vsdx           — Grid, filters, badge, PDP
│   ├── unified-login.vsdx                — Associate SSO, social login
│   ├── payment-checkout.vsdx             — Apple Pay, PayPal, standard card
│   ├── order-status.vsdx                 — Status timeline, push notification
│   └── product-detail-page.vsdx          — AR entry, AI size badge, BOPIS toggle
└── exports/
    └── *.png                             — PNG exports of all wireframes
```

**Tooling:** Microsoft Visio (high-fidelity) · Lucidchart (process flows) · Adobe XD (prototypes for UAT)

---

## KPIs & Success Metrics

### Product Health Metrics

| Metric | Baseline | Achieved | Tool |
|--------|----------|----------|------|
| BOPIS customer satisfaction (CSAT) | 62/100 | 87/100 (+25%) | Post-pickup survey |
| BOPIS as % of total orders | 8% | 31% | OMS reporting |
| AR try-on session engagement | — | 18% of PDP visitors | Adobe Analytics |
| AI size recommendation accept rate | — | 84% | In-app event + return rate |
| Credit card application conversion | Baseline | +15% | Google Analytics funnel |
| App crash rate | 2.1% | 0.4% | Firebase Crashlytics |
| Loyalty enrollment rate | — | 34% of active users | In-app events |
| Checkout completion rate | 61% | 74% | Adobe Analytics |

### Sprint & Delivery Metrics

| Metric | Target | Status |
|--------|--------|--------|
| Sprint velocity | 45 pts/sprint | Maintained |
| UAT pass rate before production | 100% | Maintained |
| Accessibility violations at release | 0 critical | Maintained |
| Stories with complete AC before sprint start | ≥95% | Maintained |

---

## Tech Stack

### Mobile
- iOS — Swift 4/5, ARKit, Face ID, CoreML
- Android — Kotlin, ARCore, BiometricPrompt, ML Kit

### Augmented Reality & AI
- ARKit (iOS), ARCore (Android)
- Custom ML model for size recommendation (TensorFlow Lite)

### Payments
- Apple Pay (PassKit)
- PayPal Mobile SDK
- Stripe (fallback)

### Backend & APIs
- REST API gateway
- OMS (Order Management System) — real-time BOPIS fulfillment
- PIM (Product Information Management) — catalog + inventory
- Cloud infrastructure (migrated Q3 2018)

### Analytics
- Adobe Analytics — funnel, A/B testing, executive reporting
- Google Analytics — conversion, credit card flow, SEO
- Firebase Crashlytics — crash and ANR monitoring

### Auth & Identity
- Social login — Facebook OAuth, Google OAuth
- Associate SSO — unified login system
- Biometric auth — Face ID, Touch ID, Android Biometric

### Project Management
- Jira — user stories, sprint management, bug tracking
- Visio — wireframes and process flows
- Confluence — documentation and release notes

---

## Agile Ceremonies

| Ceremony | Frequency | Duration | Owner |
|----------|-----------|----------|-------|
| Daily stand-up | Daily | 15 min | Scrum Master |
| Sprint planning | Bi-weekly | 2 hours | PM + Team |
| Backlog refinement | Weekly | 1 hour | PM |
| Sprint review / demo | Bi-weekly | 1 hour | PM |
| Sprint retrospective | Bi-weekly | 45 min | Scrum Master |
| Executive status report | Monthly | Async | PM |
| UAT sign-off | Per release | Variable | PM + QA |

---

## Team & Stakeholders

| Role | Responsibility |
|------|----------------|
| Product Manager (Saad Haider) | Roadmap, backlog ownership, stakeholder alignment, UAT |
| UX/UI Designers | Wireframes, high-fidelity prototypes, design reviews |
| iOS Engineers | Swift development, ARKit, Apple Pay, Face ID |
| Android Engineers | Kotlin development, ARCore, Google Pay, BiometricPrompt |
| E-commerce / API Team | OMS, PIM, backend service integrations |
| QA Engineers | Test plans, regression, UAT scripts |
| Business Analysts | Desktop/mobile alignment, gap analysis, requirements |
| Marketing | Omnichannel campaigns, loyalty communications |
| CX Team | In-app feedback, customer complaint analysis |
| Client Partners | Scope definition, prioritization, project review |

### Communication
- **Daily:** Stand-up via Jira board
- **Bi-weekly:** Sprint review demo to stakeholders
- **Monthly:** Executive project status report (Adobe Analytics + Google Analytics data)
- **Per release:** UAT sign-off before production deploy

---

## Definition of Done

A story is **Done** when all of the following criteria are met:

- [ ] Code reviewed and approved by ≥1 engineer
- [ ] Unit tests written and passing (≥80% coverage)
- [ ] Acceptance criteria verified by PM
- [ ] QA regression test passed on both iOS and Android
- [ ] Analytics events instrumented and verified (Adobe Analytics / Google Analytics)
- [ ] Accessibility check passed (WCAG 2.1 AA — automated + manual)
- [ ] UAT completed and signed off by PM
- [ ] Release notes updated in CHANGELOG.md
- [ ] Jira ticket updated to Done with AC verification notes
- [ ] PM sign-off recorded before production deploy

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for full contribution guidelines, story templates, PR process, branch naming conventions, and the Definition of Ready.

---

*Repository maintained by Muhammad Saad Haider — Product Manager, Express (Jan 2017 – Dec 2019)*
*[LinkedIn](https://www.linkedin.com/in/muhammad-s-haider/) · saaduhaider@gmail.com*
*Last updated: May 2026*
