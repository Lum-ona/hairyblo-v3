# Hairyblo V3 — Complete Platform and Customer Journey Documentation

**Document version:** 1.0  
**Prepared:** 30 November 2026  
**Scope:** Customer-facing product, offerings, pages and journeys  
**Sources:** The live website at <https://hairyblo-v3.vercel.app/>, inspected on 30 November 2026, and the project's own content snapshot at commit `7a1aaf0`.

> This is a product and customer-experience document, not a technical audit. It deliberately leaves out source code, programming languages, frameworks, endpoints, database structures, component implementation, architecture, file structure and developer setup.

---

## How to read this document

### Status labels used throughout

| Label | Meaning |
|---|---|
| **Live and working** | Verified on the live website and usable by a customer. |
| **Live but blocked** | The page opens, but the customer cannot complete the intended task. |
| **Implemented, not reachable** | The experience exists in the platform's content or design, but no customer path currently leads to it. |
| **Not present** | No customer-facing feature or content exists. |
| **Not disclosed** | The platform does not state the information. |

### Evidence basis

1. **Live observation** — what a visitor actually sees and can do on the live website.
2. **Catalogue snapshot** — the platform's own structured content for categories, activities, places, prices, tips and hacks. It is part of the product, but it is not currently displayed on the live site.
3. **Project content** — customer-facing wording and labels that exist in the project but are not rendered on any live page.

### The single most important finding

Hairyblo is a visually strong, Kenya-focused travel discovery website. It presents four experience categories, ten activity types and thirty-three place entries, including practical advice and attraction entry prices. However, **it is not currently possible for any customer to obtain a package**. There is no package purchase, no booking, no cart, no checkout, no payment, no account and no confirmation. The catalogue pages that would lead a customer towards a package never finish loading: they display **“Loading...”** indefinitely. The customer journey therefore ends at the category page.

---

## Contents

1. [Executive overview](#1-executive-overview)
2. [Hairyblo business and platform overview](#2-hairyblo-business-and-platform-overview)
3. [Complete page inventory](#3-complete-page-inventory)
4. [Detailed page-by-page documentation](#4-detailed-page-by-page-documentation)
5. [Complete package and service catalogue](#5-complete-package-and-service-catalogue)
6. [Package comparison](#6-package-comparison)
7. [Complete first-time customer journey](#7-complete-first-time-customer-journey)
8. [Complete returning customer journey](#8-complete-returning-customer-journey)
9. [Package acquisition: step-by-step guide](#9-package-acquisition-step-by-step-guide)
10. [Registration and authentication journey](#10-registration-and-authentication-journey)
11. [Checkout and payment journey](#11-checkout-and-payment-journey)
12. [Order confirmation and fulfilment](#12-order-confirmation-and-fulfilment)
13. [Customer dashboard and account functionality](#13-customer-dashboard-and-account-functionality)
14. [Other platform features](#14-other-platform-features)
15. [User types and their experiences](#15-user-types-and-their-experiences)
16. [Customer-facing policies and information](#16-customer-facing-policies-and-information)
17. [Customer journey flowcharts](#17-customer-journey-flowcharts)
18. [Platform gaps and observations](#18-platform-gaps-and-observations)
19. [Glossary of Hairyblo-specific terms](#19-glossary-of-hairyblo-specific-terms)
20. [Final consolidated summary](#20-final-consolidated-summary)
- [Appendix A — Verification log](#appendix-a--verification-log)
- [Appendix B — Catalogue completeness](#appendix-b--catalogue-completeness)
- [Appendix C — Limitations of this investigation](#appendix-c--limitations-of-this-investigation)

---

## 1. Executive overview

Hairyblo is a travel discovery and inspiration platform focused on Kenya. Its promise is captured in the line **“Travel Smarter, Experience Deeper!”** It sets out to help people find interesting places and experiences through curated lists, destination guides, videos, practical advice and, according to its own wording, “honest reviews” and links to useful websites.

The product is organised around four top-level categories: **Culture and Heritage**, **Nature and Adventure**, **Urban Exploration** and **Relaxation and Wellness**.

Inside those categories are ten activity types: **Hiking**, **Museums and Galleries**, **Cultural Festival**, **Adrenalin Activities**, **Nature activities**, **Hotels And Restaurants**, **Nightlife**, **Health Exercises**, **Nature Walks** and **Relaxation Activities**. Inside those activities are thirty-three place entries, of which thirty-two are unique. Seven unique places carry practical detail: opening and closing times, entry prices, reasons to visit, tips, hacks and a direction note.

The platform looks and feels like a content-led travel brand. It is not, however, a functioning travel shop. The following capabilities are absent from every page:

- No package can be selected, added to a basket or booked.
- No price is attached to a Hairyblo service.
- No customer account can be created.
- No checkout, payment method or receipt exists.
- No confirmation, order reference, ticket or voucher exists.
- No order history, booking management, cancellation or support channel exists.
- No terms, privacy notice, refund policy or cancellation policy exists.

The live catalogue does not currently load. Clicking any of the four category tiles, or any item in the **DESTINATIONS** menu, opens a category page whose only content below the description is the word **“Loading...”**. It remains there indefinitely. Because activity cards never appear, the deeper activity and place pages cannot be reached through the interface at all.

### Key facts at a glance

| Item | Finding |
|---|---|
| Platform type | Travel discovery and inspiration website |
| Geographic focus | Kenya, with one Tanzania entry, **My Kilimanjaro** |
| Main tagline | **“Travel Smarter, Experience Deeper!”** |
| Top-level categories | 4 |
| Activity types | 10 |
| Place entries | 33 entries, 32 unique |
| Places with practical detail | 8 entries, 7 unique |
| Places with prices | 5 paid places, plus 2 free galleries |
| Named multi-day packages | 4 **Mt Kenya** tiers: 3, 4, 5 and 6 Day Package |
| Third-party package mentions | 4 **Outdoorer** offers, mentioned inside advice text only |
| Accounts | None |
| Booking | None |
| Checkout and payment | None |
| Order confirmation | None |
| Contact form | Present, but does not deliver a message |
| Customer-facing policies | None |
| Live catalogue status | **Blocked — “Loading...” indefinitely** |
| Can a customer obtain a package today? | **No** |

### What works

- The homepage loads and presents a clear visual identity.
- The fixed navigation scrolls smoothly to **About**, **What We Do**, **Destinations**, **Stats** and **Get In Touch**.
- The **DESTINATIONS** menu opens on hover and lists all four categories.
- The four category tiles are clickable across their full area.
- Two background videos play automatically, muted and on a loop.
- The animated statistics counters run when the section is reached.
- The contact form displays **Name**, **Subject**, **Message** and a yellow **Submit** button.
- The mobile hamburger menu opens and closes.
- The catalogue content is detailed and well structured for the seven places that have full records.

### What does not work

- The catalogue never leaves **“Loading...”**.
- No package can be obtained.
- The contact form discards the message and reloads the page.
- The logo in the contact panel is broken.
- Social icons are invisible.
- There is no footer.
- Direct links to activity pages produce a blank page.
- Direct links to place pages show only **“Location:”**.
- Unknown addresses show only the header, with no explanation.
- On mobile, the **Culture and Heritage** and **Nature and Adventure** tiles occupy the same space, hiding the first tile.
- On desktop, category headings are clipped and the **What We Do** text is cut off at the right edge.

---

## 2. Hairyblo business and platform overview

### 2.1 What Hairyblo is

Hairyblo is a Kenya-focused travel discovery platform. It curates places and experiences into four broad themes and presents them through a dark, video-led, editorial-style website. The visible promise is inspiration plus practical intelligence: where to go, why it is worth visiting, when it is open, what it costs, what to pack and how to get there.

The platform describes its own role in three places on the homepage:

- **About:** “Explore the world like never before, discovering hidden gems and iconic landmarks with unparalleled insights.”
- **What We Do:** “At Hairyblo, we transform the way you experience travel by providing expertly curated lists of the coolest spots around the globe, in-depth destination guides, and engaging videos.”
- **What We Do:** “Make informed decisions with our honest traveler reviews and easily access essential resources through our convenient links to relevant websites.”

Those statements position Hairyblo as a discovery and decision-support service rather than a booking agency. Nothing on the site contradicts that positioning by offering a transaction.

### 2.2 The problem it aims to solve

Taken from the platform's own wording, the problem is fragmented and shallow travel research. A traveller who wants to understand a place often has to piece together inspiration, practical details, prices and advice from scattered sources. Hairyblo proposes to solve that by putting curated lists, guides, videos, reviews and useful links in one place.

The site also implies a second problem: discovery of less obvious places. The phrase **“discovering hidden gems and iconic landmarks”** and the repeated promise of **“the coolest spots”** suggest an ambition to surface places that a generic guidebook might miss.

These are the platform's stated aims. The investigation did not find independent evidence that the promised reviews or external links exist.

### 2.3 Purpose and overall value proposition

The value proposition is simple: **spend less effort deciding where to go and what to do in Kenya, and get a deeper experience when you go.**

The proposition has four parts:

1. **Curation** — a short, edited set of categories and places rather than an exhaustive directory.
2. **Context** — descriptions, reasons to visit and cultural background.
3. **Practicality** — opening times, entry fees, tips, hacks and directions for the places that have full records.
4. **Inspiration** — full-screen video, photography and an editorial tone.

The intended outcome for the customer is confidence: “I know where I want to go, why it is worth it, what it costs and what I should know before I arrive.”

### 2.4 Who the intended customers are

| Evidence | Implied audience |
|---|---|
| “Perfect for **Kenyan explorers** looking to experience culture in a fun and engaging way.” | Domestic Kenyan travellers interested in culture. |
| “Perfect for **Kenyan Gen Z explorers** ready to uncover the excitement of city living.” | Young urban Kenyan adults. |
| “Perfect for those who crave excitement and tranquility alike.” | Adventure and wellness travellers. |
| “Designed for **thrill-seekers** looking to test their limits and feel the rush.” | Adventure-seekers. |
| “A sanctuary for **peace-seekers** looking to recharge.” | Wellness-focused travellers. |
| Citizen, East African and non-citizen price tiers | Both domestic and international visitors. |
| Child and adult price tiers | Families with children. |
| Content covering Lamu, Mombasa, Nairobi, Mount Kenya, Lake Victoria and the Rift Valley | Visitors exploring multiple regions of Kenya. |

The catalogue also includes **My Kilimanjaro**, which is in Tanzania, so the practical audience extends to Kenyans and international visitors taking regional East African trips.

The platform does not define age ranges, income levels, group types or accessibility needs. Those segments should not be assumed.

### 2.5 What products, services or experiences it offers

Hairyblo's offering is best understood as a three-level content catalogue, with a fourth level of practical detail:

| Level | What it is | Example |
|---|---|---|
| Category | A broad travel theme | **Culture and Heritage** |
| Activity | A type of thing to do inside that theme | **Hiking** |
| Place entry | A specific place or experience | **Longonot** |
| Practical record | Fees, timings, reasons to visit, tips, hacks and direction | The **Longonot** record |

The catalogue currently contains:

- **4 categories**
- **10 activities**
- **33 place entries** (32 unique; **Ardhi gallery** appears twice)
- **8 entries with practical records** (7 unique)
- **25 entries with only a name and an image**

The platform does not sell the experiences. It describes them. The closest thing to a purchasable product is an attraction entry fee or a named multi-day trekking tier, but neither can be bought through Hairyblo.

### 2.6 How customers benefit from using it

If the catalogue were available, a customer would benefit by:

- Discovering places grouped by mood and interest rather than by geography.
- Reading a short, opinionated description before committing time.
- Seeing entry prices separated by citizen, East African and non-citizen categories.
- Checking opening and closing times.
- Reading “why visit” reasons that help justify a trip.
- Reading practical tips about timing, packing, fitness and hydration.
- Reading money-saving or experience-improving “hacks”, including mentions of third-party package operators.
- Getting a short direction note for how to reach the place.

In the current live experience, none of those benefits can be reached through the interface. The benefit is therefore potential rather than delivered.

### 2.7 How the platform appears to generate business or deliver value

No revenue mechanism is visible to a customer. There is no price for using Hairyblo, no subscription, no commission disclosure, no advertising, no affiliate link, no sponsored label and no booking fee. The homepage makes no commercial claim.

The only signals about the business model are indirect:

- The **STATS** section reports **33,000 Followers**, **100 Product Design**, **50 Job Event** and **10 Brand Deals**.
- The **Brand Deals** figure suggests a media or influencer-style commercial model.
- The social links in the contact panel point to **Wildnow Foundation** accounts, which may indicate a parent or partner organisation.
- The place advice mentions **Outdoorer** packages, which suggests awareness of third-party operators, but there is no disclosed commercial relationship.

It is not possible to confirm from the platform how Hairyblo earns money. Any statement beyond “no revenue mechanism is visible” would be speculation.

### 2.8 What makes the offering distinctive

1. **A Kenya-only focus** rather than a global directory.
2. **An unusual four-way taxonomy** that puts culture, nature, city life and wellness on the same level.
3. **A tone aimed at younger Kenyan explorers**, especially in **Urban Exploration**.
4. **Practical local detail** such as citizen versus non-citizen pricing and specific road directions.
5. **A dark, cinematic visual style** built around full-screen video and large photographic tiles.
6. **“Hacks” as a content format** — short, informal advice rather than formal guidance.
7. **A blend of iconic and lesser-known places** — from **Fort Jesus** and **Mount Kenya** to **Chyulu caves** and **Ayiras paint and sip**.

The distinctiveness is real in the content. It is not yet matched by a distinctive customer experience, because the content cannot be reached.

### 2.9 The overall experience a customer should expect

Based on the live site, a first-time customer should expect:

- A dramatic black homepage with a full-screen video of the Hairyblo name carved in stone.
- A short brand promise.
- An editorial “About” section over a travel collage.
- A “What We Do” section with a second video.
- A four-tile destination picker.
- A social-proof statistics band.
- A contact panel with a simple form.

The experience feels like a brand showcase. It does not feel like a shop, a booking engine or a customer portal. A customer looking for a package will find inspiration and then a dead end.

### 2.10 What Hairyblo is not

- It is **not** an online travel agency: there is no booking, payment or confirmation.
- It is **not** a marketplace: there are no sellers, listings with availability, or transactions.
- It is **not** a customer account service: there is no registration or login.
- It is **not** a review platform: reviews are claimed in the copy but no review feature exists.
- It is **not** a price comparison service: prices appear only for some places and are not comparable across a standard basis.
- It is **not** a support service: there is no contact email, phone number, chat or ticket system.
- It is **not** a policy-driven service: there are no terms, privacy or refund policies.

---

## 3. Complete page inventory

### 3.1 Page families

| # | Page family | Web address | How a customer reaches it | Live status | Customer purpose |
|---|---|---|---|---|---|
| 1 | **Home** | `/` | Direct visit, search result, social link, header **HOME** | **Live and working** | Understand the brand and choose a category. |
| 2 | **Category page** | `/activities/culture-and-heritage`, `/activities/nature-and-adventure`, `/activities/urban-exploration`, `/activities/relaxation-and-wellness` | Category tile; **DESTINATIONS** dropdown | **Live but blocked** | Browse activity cards inside a theme. |
| 3 | **Activity page** | `/activities/{category}/{activity}` | Activity card on a category page | **Implemented, not reachable**; direct visits show a blank page | Read about an activity and see its places. |
| 4 | **Location page** | `/activities/{category}/{activity}/{location}` | Highlight card or location name on an activity page | **Implemented, not reachable**; direct visits show only **“Location:”** | Read fees, timings, tips, hacks and reasons to visit. |
| 5 | **Unknown address** | Any other address | Mistyped or shared link | **No 404 page**; header only | Nothing; no explanation is given. |
| 6 | **Contact section** | Section of `/`, not a separate page | **GET IN TOUCH** | **Live but non-functional** | Send a message to Hairyblo. |
| 7 | **Account pages** | None | None | **Not present** | Would manage profile, orders and bookings. |
| 8 | **Checkout and payment pages** | None | None | **Not present** | Would pay for a package. |
| 9 | **Confirmation pages** | None | None | **Not present** | Would confirm an order or booking. |
| 10 | **Policy pages** | None | None | **Not present** | Would explain terms, privacy, refunds and cancellations. |

### 3.2 The ten activity pages

Each activity belongs to one category. The address slug is created from the activity name, but the links that would produce these addresses never appear because the category pages do not load.

| # | Activity name | Parent category | Intended address | Status |
|---|---|---|---|---|
| 1 | **Hiking** | Culture and Heritage | `/activities/culture-and-heritage/hiking` | Implemented, not reachable |
| 2 | **Museums and Galleries** | Culture and Heritage | `/activities/culture-and-heritage/museums-and-galleries` | Implemented, not reachable |
| 3 | **Cultural Festival** | Culture and Heritage | `/activities/culture-and-heritage/cultural-festival` | Implemented, not reachable |
| 4 | **Adrenalin Activities** | Nature and Adventure | `/activities/nature-and-adventure/adrenalin-activities` | Implemented, not reachable |
| 5 | **Nature activities** | Nature and Adventure | `/activities/nature-and-adventure/nature-activities` | Implemented, not reachable |
| 6 | **Hotels And Restaurants** | Urban Exploration | `/activities/urban-exploration/hotels-and-restaurants` | Implemented, not reachable |
| 7 | **Nightlife** | Urban Exploration | `/activities/urban-exploration/nightlife` | Implemented, not reachable |
| 8 | **Health Exercises** | Relaxation and Wellness | `/activities/relaxation-and-wellness/health-exercises` | Implemented, not reachable |
| 9 | **Nature Walks** | Relaxation and Wellness | `/activities/relaxation-and-wellness/nature-walks` | Implemented, not reachable |
| 10 | **Relaxation Activities** | Relaxation and Wellness | `/activities/relaxation-and-wellness/relaxation-activities` | Implemented, not reachable |

### 3.3 Sections of the home page

These are not separate pages. They are vertical sections on `/`.

| # | Section | Exact heading or label | Navigation route | Status |
|---|---|---|---|---|
| 1 | **Header** | **HOME**, **DESTINATIONS**, **ABOUT US**, **WHAT WE DO**, **STATS**, **GET IN TOUCH** | Fixed at the top of every page | Live and working |
| 2 | **Hero** | **“Travel Smarter, Experience Deeper!”** | Top of `/` | Live and working |
| 3 | **About** | **About** | **ABOUT US** | Live and working |
| 4 | **What We Do** | **Unveiling Travel Secrets** | **WHAT WE DO** | Live and working |
| 5 | **Destinations** | **Culture and Heritage**, **Nature and Adventure**, **Urban Exploration**, **Relaxation and Wellness** | **DESTINATIONS** | Live as a picker; destinations themselves are blocked |
| 6 | **Stats** | **We are blowing up the medias** | **STATS** | Live and working |
| 7 | **Contact** | **Hairyblo** | **GET IN TOUCH** | Live but non-functional |
| 8 | **Footer** | None | None | **Not displayed** |

### 3.4 Page families that do not exist

The following page families are commonly expected on a platform that offers packages. None of them exists:

- Registration
- Login
- Password recovery
- Customer dashboard
- Profile
- Address book
- Order history
- Booking management
- Payment history
- Notifications
- Support or help centre
- Frequently asked questions
- Terms and conditions
- Privacy policy
- Refund and cancellation policy
- Delivery or fulfilment information
- Search results
- Category filtering
- Package detail and purchase
- Checkout
- Payment
- Order confirmation
- 404 / page not found

### 3.5 How the pages connect

The intended relationship between pages is linear:

```text
Home
  → Category page
      → Activity page
          → Location page
```

The actual relationship is broken at the second step:

```text
Home
  → Category page
      → "Loading..." (no onward link)
```

The only other live paths from the home page are:

- **Header navigation** → scrolls to a home-page section.
- **DESTINATIONS dropdown** → category page → **“Loading...”**.
- **Contact form** → page reload, message lost.
- **Social icons** → invisible or non-working.
- **Unknown address** → header only.

There is no breadcrumb, no back button and no “return to results” control on any inner page. A customer who reaches an inner page must use the header or the browser back button.

<!-- APPEND -->
