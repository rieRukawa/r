# Algerian Hybrid Commerce Platform Blueprint

## Vision
Build Algeria’s largest proximity-first commerce ecosystem that combines:
- **Shopify-like merchant empowerment** (easy store creation and management).
- **Amazon-like unified marketplace** (single destination for discovery and checkout).
- **Airbnb-like UX** (minimal, visual, map-centered exploration).

The platform’s core differentiation is **interactive map-led discovery** that dynamically surfaces nearby merchants and products as users pan and zoom.

---

## 1) Product Strategy

### 1.1 North Star
**Enable any Algerian merchant to go online in minutes and be discovered locally through an intuitive visual map.**

### 1.2 Core User Segments
1. **Consumers**
   - Discover stores/products near them.
   - Compare options visually.
   - Order quickly with trusted local delivery.
2. **SME Merchants**
   - Build branded storefronts and subdomains.
   - Manage catalog, inventory, promotions, and orders.
   - Leverage AI to improve product presentation and copy.
3. **Large Retailers / Chains**
   - Multi-branch management.
   - Bulk catalog operations.
   - Enterprise analytics and APIs.
4. **Operations/Admin Teams**
   - Trust & safety, moderation, compliance, fraud controls.

### 1.3 Business Model
- Subscription tiers for merchants (Starter, Growth, Pro).
- Transaction commission for marketplace sales.
- Add-on monetization:
  - Sponsored map placement / promoted listings.
  - Premium AI processing credits.
  - Logistics integrations and fulfillment services.

---

## 2) Experience Design (Airbnb-inspired)

### 2.1 Design Principles
- **Map-first default**: map is primary; list/grid is secondary.
- **Clean, calm interface**: whitespace, high-quality imagery, strong typography.
- **Progressive disclosure**: show essential info first, deeper details on demand.
- **Fast interactions**: low-latency updates as users pan/zoom.

### 2.2 Key Consumer Journeys
1. Open homepage → immediate map with nearby stores.
2. Drag/zoom map → auto-refresh visible merchants/products.
3. Click map pin/card → quick profile overlay.
4. Enter store page → browse products, filters, reviews, policies.
5. Add to cart → unified checkout.

### 2.3 Merchant Journeys
1. Sign up → choose subdomain → complete store profile.
2. Upload product images → run AI enhancements (quality/background removal).
3. Auto-generate product descriptions (Arabic/French/English).
4. Publish catalog → appear on map and marketplace feed.

---

## 3) Functional Scope

### 3.1 Marketplace Core
- Unified consumer app (web + mobile responsive).
- Product/store search with geospatial filtering.
- Ranking engine combining distance, relevance, popularity, and merchant quality.
- Cart, checkout, payments, order tracking.

### 3.2 Merchant Platform (Shopify-like)
- Store onboarding wizard.
- Subdomain provisioning (`store.platform.dz` + optional custom domain).
- Store profile builder (logo, cover, location, hours, contact, policies).
- Catalog management (products, variants, prices, stock, attributes).
- Orders, discounts, coupons, and customer management.
- Analytics dashboard.

### 3.3 AI Studio for Merchants
- **Image Enhancement API**
  - Upscale, denoise, lighting correction, color balancing.
- **Background Removal API**
  - Object segmentation with transparent/white background outputs.
- **Copywriting Assistant**
  - Generates SEO-friendly product titles/descriptions.
  - Supports Arabic, French, English with tone controls.
- **Guardrails**
  - Content moderation, prohibited items checks, PII redaction.

### 3.4 Trust, Safety, and Quality
- Merchant verification (KYC-lite and business proof).
- Product compliance rules and moderation queues.
- Fraud/risk scoring for transactions.
- Review authenticity checks.

---

## 4) Technical Architecture

### 4.1 High-Level Components
1. **Frontend**
   - Next.js/React for web.
   - Map rendering layer (Mapbox GL / Leaflet).
2. **API Gateway + BFF**
   - Auth, rate limiting, request orchestration.
3. **Core Microservices**
   - Identity & auth.
   - Merchant service.
   - Catalog service.
   - Search service (geospatial + text).
   - Cart/checkout service.
   - Order/payment service.
   - Reviews service.
4. **AI Services**
   - Media processing pipeline.
   - LLM copy generation service.
5. **Data Layer**
   - PostgreSQL (transactional domain data).
   - Elasticsearch / OpenSearch (search indexing).
   - Redis (cache/session).
   - Object storage for media (S3-compatible).
6. **Async Infrastructure**
   - Kafka / RabbitMQ for events.
   - Worker pool for image/AI jobs.

### 4.2 Geospatial Search Design
- Store and inventory documents include latitude/longitude.
- Bounding-box query on map viewport for initial retrieval.
- Ranking blend:
  - proximity score,
  - textual relevance,
  - merchant reliability,
  - fulfillment speed,
  - user behavior signals.
- Client-side clustering at low zoom; pin expansion at high zoom.

### 4.3 Multi-Tenant Model
- Tenant = Merchant store.
- Shared infra with strict row-level tenant isolation.
- Namespace-aware asset storage.
- Tenant-configurable branding and theme tokens.

### 4.4 Scalability Targets
- 99.9% uptime SLA baseline.
- P95 map update latency < 300 ms in major cities.
- Horizontal scale for search and media workers.
- CDN-backed edge caching for static assets and store pages.

---

## 5) Algeria Localization Requirements

- Language support: **Arabic (RTL), French, English**.
- Regional addressing model tuned to Algerian wilayas/communes.
- Local payment options (cards, wallet, COD depending on partner support).
- Delivery partner integrations with city-level ETA logic.
- Tax/invoicing rules aligned with local compliance requirements.

---

## 6) Security, Privacy, and Compliance

- OAuth2/OIDC authentication.
- RBAC roles (consumer, merchant staff, admin).
- Encryption at rest and in transit.
- Audit logs for sensitive actions.
- Data residency strategy and retention policies.
- Abuse prevention: bot detection, velocity checks, device fingerprinting.

---

## 7) Analytics and Intelligence

### 7.1 Product Analytics
- Consumer funnel: map interaction → store visit → product view → checkout.
- Merchant funnel: onboarding completion → first product published → first sale.

### 7.2 Merchant Insights
- Heatmaps of where customers discover stores.
- Product conversion analytics.
- AI content effectiveness metrics.

### 7.3 Experimentation
- A/B testing for pin styles, card layouts, ranking strategies.
- Search quality eval framework (offline + online).

---

## 8) Execution Roadmap

### Phase 1 (0-4 months): MVP Foundation
- Merchant onboarding + store profiles + subdomains.
- Basic catalog/order flow.
- Map-first discovery with viewport filtering.
- Initial AI tools (image enhancement + background removal + copy draft).

### Phase 2 (4-8 months): Scale and Trust
- Advanced ranking and personalization.
- Merchant analytics suite.
- Strong moderation and anti-fraud workflows.
- Mobile performance optimization.

### Phase 3 (8-14 months): Category Expansion
- Multi-location retailers and branch inventory.
- Ads/promoted placements.
- Loyalty programs and subscription offerings.

### Phase 4 (14+ months): Ecosystem Leadership
- Developer APIs and partner marketplace.
- Embedded finance / merchant capital products (if legally feasible).
- Advanced logistics orchestration.

---

## 9) Recommended Team Structure

- Product: 1 Director + 3 PMs (Consumer, Merchant, Platform).
- Engineering: 6 squads
  - Discovery & map UX
  - Merchant tools
  - Checkout/payments
  - Search/relevance
  - AI media/content
  - Trust/platform
- Design: 1 Head of Design + 4 Product Designers + 2 UX Researchers.
- Data/ML: 1 Lead + 4 engineers/scientists.
- Operations: merchant success, moderation, QA, compliance.

---

## 10) Success Metrics

- Monthly active consumers.
- Active merchants with published catalogs.
- GMV and take rate.
- Map interaction-to-purchase conversion.
- Time-to-first-sale for new merchants.
- AI tool adoption rate and uplift in product conversion.

---

## 11) Immediate Next Steps (Practical)

1. Validate assumptions with 30+ Algerian merchants across 4 major cities.
2. Build clickable prototype of map-first UX and test with consumers.
3. Finalize architecture and choose core stack.
4. Launch MVP in a focused city cluster before national rollout.
5. Create merchant acquisition program with onboarding concierge.

