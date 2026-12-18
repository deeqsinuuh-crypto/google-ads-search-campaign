## Google Ads Search Campaign Strategy (Google Merchandise Store)

### Problem Statement
Broad, unstructured search campaigns waste budget on irrelevant queries (such as *"free google merch"*, *"google careers"*, or *"google merch support"*). Without tight ad group themes, negative keyword lists, and conversion-focused ad copy, Cost Per Acquisition (CPA) rises while Return on Ad Spend (ROAS) drops.

### Business Objective
- Build a clean, scalable Google Search campaign structure separated by user intent.
- Protect ad spend using strict match types and proactive negative keyword lists.
- Improve Quality Score through high relevance between keywords, ad copy, and landing pages.
- Prepare a clear budget allocation and KPI framework tied to real e-commerce revenue.

### User Persona
**High-Intent Searcher**
- Actively searching to buy branded apparel, mugs, bags, or tech gifts.
- Expects the ad headline to match the exact product and link directly to the right category or product page.

--- 

### AS-IS vs. TO-BE (Campaign Architecture)
Instead of grouping unrelated terms together, the account is separated by buyer intent and margin:

#### Recommended Campaign Structure
1. **Campaign 1: `SE | Brand | Exact` (High Intent / Core Revenue)**
   - Ad Group: *Brand General* (`[google merch store]`, `[google merchandise store]`, `[official google shop]`)
   - Ad Group: *Brand Apparel* (`[google hoodie]`, `[google t-shirt]`, `"google apparel"`)
2. **Campaign 2: `SE | Category | Non-Brand & Gift` (Growth / Acquisition)**
   - Ad Group: *Drinkware & Bottles* (`"google water bottle"`, `"android mug"`)
   - Ad Group: *Bags & Backpacks* (`"google backpack"`, `"tech laptop bag"`)
   - Ad Group: *Gift Intent* (`"tech gifts for developers"`, `"developer hoodie gift"`)

#### Match Types & Negative Keyword Governance
- **Match Types:** Start with **Exact** `[keyword]` and **Phrase** `"keyword"` to keep tight query control. Expand to Broad Match only after reliable purchase conversion data is collected.
- **Account-Level Negative Keywords (Prevent Wasted Spend):**
  - `free`, `cheap`, `discount code`, `promo code` (low margin / coupon hunters)
  - `jobs`, `careers`, `salary`, `internship` (non-buyers)
  - `login`, `customer service`, `return address`, `support` (existing customers)
  - `png`, `logo download`, `vector`, `wallpaper` (image searchers)

---

### Responsive Search Ad (RSA) Blueprint
**Ad Group Example:** `Brand Apparel – Hoodies`  
**Final URL:** Category or product page for Hoodies (never the generic homepage).

- **Headlines:**
  - `Official Google Hoodies`
  - `Shop Google Merchandise Store`
  - `Premium Tech Apparel & Gear`
  - `Fast Shipping & Easy Returns`
  - `Discover New Season Arrivals`
  - `Browse Hoodies & Jackets`
- **Descriptions:**
  - `Explore official Google hoodies, tees, and outerwear. High quality comfort delivered straight to your door.`
  - `Looking for authentic Google swag? Shop our latest apparel collection online with secure checkout.`
- **Ad Assets:**
  - **Sitelinks:** *Hoodies & Jackets*, *Drinkware*, *Accessories*, *Best Sellers*
  - **Callouts:** *Official Merchandise*, *Secure Checkout*, *Easy Returns*, *New Arrivals*
  - **Structured Snippets (Types):** *Hoodies, T-Shirts, Backpacks, Water Bottles, Hats*

---

### Budget Allocation & Bidding Strategy
| Campaign | Budget Share | Initial Bidding Strategy | Target Transition |
| :--- | :---: | :--- | :--- |
| **Brand Exact** | 40% | Maximize Clicks (with Max CPC cap) or Manual CPC | Target Impression Share / Target ROAS |
| **Category / Gift** | 60% | Maximize Conversions (after tracking QA) | Target ROAS (once 30+ purchases/month) |

### Key Metrics to Track
- **Primary KPIs:** Conversion Value / Cost (**ROAS**), Cost Per Purchase (**CPA**), Purchases (`purchase`).
- **Diagnostic KPIs:** Search Impression Share (IS), Lost IS (Budget vs. Rank), CTR, Quality Score (Expected CTR, Ad Relevance, Landing Page Experience).
- **Hygiene:** Weekly Search Terms Report review to add negatives and harvest winning exact-match queries.

### Tools & Concepts Used
- Google Ads Search Architecture
- Keyword Research & Match Type Strategy
- Negative Keyword Filtering
- Responsive Search Ads (RSA) & Ad Assets
- Conversion Tracking & Bidding Roadmap
