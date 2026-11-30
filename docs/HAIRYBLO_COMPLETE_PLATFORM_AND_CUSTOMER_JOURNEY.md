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

---

## 4. Detailed page-by-page documentation

### 4.1 Home page

#### A. Page identity

| Item | Detail |
|---|---|
| **Page name** | Home |
| **Web address** | `/` |
| **What the page is about** | The Hairyblo brand, its travel philosophy and its four experience categories. |
| **Purpose** | Introduce Hairyblo, establish its point of view, and route visitors into a category or the contact form. |
| **Expected users** | First-time visitors, returning visitors, social-media followers and anyone evaluating whether Hairyblo is relevant to their trip. |
| **How a customer reaches it** | Direct visit, search result, shared link, social-media link, or the **HOME** item in the header. |
| **Live status** | **Live and working**, with several visual and functional defects. |

#### B. Page contents

The home page is a single vertical scroll with seven visible areas. A footer is not displayed.

**1. Preloader**

Before the page appears, a black screen shows a thin vertical yellow line that animates for roughly two seconds. The line grows and a grey line moves down. The screen then disappears. The effect is purely atmospheric; it does not report progress or loading status.

**2. Header and navigation**

The header is fixed to the top of the viewport, black, full width and approximately 8% of the viewport height. It contains no logo and no brand mark. The navigation is uppercase, small and evenly spaced:

- **HOME** — shown as the active item with a yellow label and a subtle outline.
- **DESTINATIONS** — opens a dropdown on hover and scrolls to the destinations section when clicked.
- **ABOUT US** — scrolls to the About section.
- **WHAT WE DO** — scrolls to the What We Do section.
- **STATS** — scrolls to the statistics section.
- **GET IN TOUCH** — scrolls to the contact section.

The **DESTINATIONS** dropdown contains four items: **Culture and Heritage**, **Nature and Adventure**, **Urban Exploration** and **Relaxation and Wellness**.

The header has no search, no account link, no basket, no language selector and no currency selector. On mobile, the navigation collapses behind a hamburger icon made of three yellow lines.

**3. Hero**

The hero is a full-screen background video. The video shows the word **HAIRYBLO** carved in large weathered stone letters, with grass growing from the letters and rain or particles falling. The video is approximately thirty seconds long, plays automatically, is muted and loops.

At the bottom centre of the hero is the tagline:

> **“Travel Smarter, Experience Deeper!”**

Four social icons are intended to sit below the tagline — Facebook, Twitter/X, Instagram and YouTube. They are not visible on the live site. The clickable areas have no visible icon or text and effectively zero size. Their destinations are either blank, a single space, or the home page itself.

There is no call to action in the hero. No button says “Explore packages”, “Book now”, “Find a trip” or “Get started”. The only way forward is to scroll or use the header.

**4. About**

The About section has a yellow label **About** and a large serif heading:

> **“Explore the world like never before, discovering hidden gems and iconic landmarks with unparalleled insights.”**

Below the heading are two paragraphs:

> “Dive into a treasure trove of relevant information about each destination, complete with engaging videos and honest reviews to give you a deep, authentic understanding. Our comprehensive guides include links to relevant websites, ensuring you have everything you need at your fingertips.”

> “Start your journey today and see where Hairyblo takes you!”

The section sits over a background collage of travel photographs — maps, city scenes, landscapes, stamps and postcards — darkened so that the text remains readable. The text occupies the left side; the collage is more visible on the right.

The paragraph promises three things that are not present elsewhere on the platform: **honest reviews**, **links to relevant websites**, and **comprehensive guides**. The guides exist in partial form for seven places. Reviews and external links do not exist as customer-facing features.

**5. What We Do**

The section heading is a yellow line:

> **“Unveiling Travel Secrets”**

Below it are two paragraphs:

> “At Hairyblo, we transform the way you experience travel by providing expertly curated lists of the coolest spots around the globe, in-depth destination guides, and engaging videos.”

> “Make informed decisions with our honest traveler reviews and easily access essential resources through our convenient links to relevant websites.”

A video sits on the left. It is approximately twenty-four seconds long, plays automatically, is muted and loops. The video shows postcard-style travel imagery, including landscapes and city scenes, arranged like a scrapbook.

At a desktop width of 1440 pixels, the text on the right is clipped at the right edge of the viewport. Words at the end of lines are cut off. The section therefore does not present its full message on a common laptop screen.

**6. Destinations**

This is the main browsing area. It is a collage of four large image tiles, each representing a category:

| Tile | Visible heading | Image content | Position |
|---|---|---|---|
| 1 | **Culture and Heritage** | A woman in traditional dress standing in grassland | Tall tile on the left |
| 2 | **Nature and Adventure** | A motocross rider on a dirt track | Narrow tile in the centre |
| 3 | **Urban Exploration** | A city skyline at dusk | Wide tile at the top right |
| 4 | **Relaxation and Wellness** | Two people painting outdoors | Wide tile at the bottom right |

Each tile is a link covering the whole image. The heading is displayed as separate text over the image, not inside the link. There is no description, no price, no location count and no “View” button on the tile.

At 1440 pixels wide, the **Culture and Heritage** heading is pushed off the left edge of the screen, and the **Urban Exploration** heading sits above the visible area of its tile. The images remain visible, but the labels are partly or wholly missing.

At a mobile width of 390 pixels, the **Culture and Heritage** and **Nature and Adventure** tiles occupy exactly the same position. The Nature tile covers the Culture tile. The **Urban Exploration** and **Relaxation and Wellness** tiles stack below. As a result, the **Culture and Heritage** tile cannot be seen or clicked on mobile.

**7. Stats**

The section heading is:

> **“We are blowing up the medias”**

Four animated counters sit in outlined boxes:

| Counter | Label |
|---|---|
| 33000 | **Followers** |
| 100 | **Product Design** |
| 50 | **Job Event** |
| 10 | **Brand Deals** |

The numbers count up from zero when the section is reached. The labels are not explained. Three of the four — **Product Design**, **Job Event** and **Brand Deals** — do not describe travel content or customer value. The phrase **“medias”** is not standard English.

**8. Contact**

The contact section sits over a dark, repeating image of a city skyline at sunset. It has two panels.

The left panel contains:

- The heading **Hairyblo**
- A logo image that does not display (the image is broken)
- The tagline **“Travel Smarter, Experience Deeper!”**
- Four social icons that are not visible

The right panel contains a form:

| Field | Type | Visible label | Placeholder |
|---|---|---|---|
| 1 | Text input | **Name** | **Name** |
| 2 | Text input | **Subject** | **Subject** |
| 3 | Text area | **Message** | None |
| 4 | Submit button | None | **Submit** |

The **Submit** button is bright yellow and spans the form width.

The form asks for no email address and no phone number. It has no required-field markers, no validation messages, no privacy notice and no consent checkbox. It does not display a success message or an error message. When **Submit** is pressed, the page reloads to the same address with a question mark appended, the fields are cleared, and the message is not delivered anywhere the customer can see.

**9. Footer**

No footer is displayed on the home page or on any inner page. There is no copyright line, no social links, no policy links, no contact details and no site map at the bottom of the page.

#### C. Available interactions

| Element | Location | What the customer sees | What happens when used | Where it leads | Status |
|---|---|---|---|---|---|
| **HOME** | Header | Yellow active label | Returns to `/` and the top of the page | Home | Live and working |
| **DESTINATIONS** | Header | Text label | On hover, opens the four-category dropdown; on click, returns to home and scrolls to the destinations tiles | Destinations section | Live and working |
| **Culture and Heritage** | Dropdown | Text item | Opens the Culture and Heritage category page | `/activities/culture-and-heritage` | Opens, then **“Loading...”** |
| **Nature and Adventure** | Dropdown | Text item | Opens the Nature and Adventure category page | `/activities/nature-and-adventure` | Opens, then **“Loading...”** |
| **Urban Exploration** | Dropdown | Text item | Opens the Urban Exploration category page | `/activities/urban-exploration` | Opens, then **“Loading...”** |
| **Relaxation and Wellness** | Dropdown | Text item | Opens the Relaxation and Wellness category page | `/activities/relaxation-and-wellness` | Opens, then **“Loading...”** |
| **ABOUT US** | Header | Text label | Scrolls to the About section; from an inner page, returns home first and then scrolls | About section | Live and working |
| **WHAT WE DO** | Header | Text label | Scrolls to the What We Do section | What We Do section | Live and working |
| **STATS** | Header | Text label | Scrolls to the Stats section | Stats section | Live and working |
| **GET IN TOUCH** | Header | Text label | Scrolls to the contact section; this item is a plain text block, not a link, and cannot be reached with the keyboard | Contact section | Live, but not keyboard accessible |
| **Culture and Heritage** tile | Destinations | Full-bleed image with heading | Opens the Culture and Heritage category page | Category page | Opens, then **“Loading...”**; heading clipped on desktop and tile hidden on mobile |
| **Nature and Adventure** tile | Destinations | Full-bleed image with heading | Opens the Nature and Adventure category page | Category page | Opens, then **“Loading...”** |
| **Urban Exploration** tile | Destinations | Full-bleed image with heading | Opens the Urban Exploration category page | Category page | Opens, then **“Loading...”**; heading clipped on desktop |
| **Relaxation and Wellness** tile | Destinations | Full-bleed image with heading | Opens the Relaxation and Wellness category page | Category page | Opens, then **“Loading...”** |
| Hero social icons | Hero | Nothing visible | Clickable areas are empty; destinations are a space, blank, the home page, or blank | Effectively nowhere | Not visible, not functional |
| Contact social icons | Contact | Nothing visible | Would open Wildnow Foundation profiles on Facebook, Twitter/X, Instagram and YouTube | External | Links exist, icons invisible |
| **Name** | Contact form | White text field labelled **Name** | Accepts text; no validation | Stays on the page | Live but not submitted |
| **Subject** | Contact form | White text field labelled **Subject** | Accepts text; no validation | Stays on the page | Live but not submitted |
| **Message** | Contact form | White text area labelled **Message** | Accepts multi-line text; no validation | Stays on the page | Live but not submitted |
| **Submit** | Contact form | Yellow button | Reloads the page, clears the fields and discards the message | Same page with `?` | **Non-functional** |
| Hamburger icon | Mobile header | Three yellow lines | Opens or closes the white navigation panel | Navigation panel | Live; remains open after a section is chosen |
| Hero video | Hero | Stone **HAIRYBLO** letters, rain and grass | Plays automatically, muted, on a loop | None | Live; no visible controls |
| What We Do video | What We Do | Postcard-style travel imagery | Plays automatically, muted, on a loop | None | Live; no visible controls |
| Statistic counters | Stats | Yellow numbers counting up | Animate when the section is reached | None | Live |
| Section reveal effects | Whole page | Sections fade and slide into view | Triggered on scroll | None | Live |

#### D. Customer purpose

The home page is designed to make a visitor feel the brand and choose a direction. A customer is expected to:

1. Understand that Hairyblo is about deeper travel experiences in Kenya.
2. Recognise the four categories as the main way to explore.
3. Pick the category that matches their mood or interest.
4. Optionally read the brand story or send a message.

The page succeeds at step 1 and step 2. It fails at step 3, because every category leads to a loading screen. It also fails at step 4, because the contact form does not deliver a message.

### 4.2 Category pages

There are four category pages. They share one layout and differ only in title, description and the activities they would contain.

#### A. Page identity

| Item | Detail |
|---|---|
| **Page name** | The category title: **Culture and Heritage in Kenya**, **Nature and Adventure in Kenya**, **Urban Exploration**, or **Relaxation and Wellness** |
| **Web addresses** | `/activities/culture-and-heritage`, `/activities/nature-and-adventure`, `/activities/urban-exploration`, `/activities/relaxation-and-wellness` |
| **What the page is about** | A themed collection of activities. |
| **Purpose** | Help the customer browse activity types inside a theme and open an activity. |
| **Expected users** | Visitors who have chosen a theme from the homepage or the **DESTINATIONS** menu. |
| **How a customer reaches it** | By clicking a category tile or a **DESTINATIONS** dropdown item. Direct links also open the page. |
| **Live status** | **Live but blocked.** The page frame and description appear; the activity cards never load. |

#### B. Page contents

The page contains:

1. **The global header**, identical to the home page.
2. **The category title**, for example **Culture and Heritage in Kenya**.
3. **A main description**, written specifically for the category.
4. **An activity list area**, intended to show activity cards in rows of up to three.
5. **The word “Loading...”** in place of the activity cards.

There are no filters, no search box, no sort control, no result count, no breadcrumb, no back button, no map and no price summary.

| Category | Exact title | Exact description |
|---|---|---|
| Culture and Heritage | **Culture and Heritage in Kenya** | “Kenya is a country rich in culture and heritage, offering numerous destinations that showcase its diverse traditions, history, and cultural landmarks. Here are some top activities in Kenya that highlight culture and heritage” |
| Nature and Adventure | **Nature and Adventure in Kenya** | “Get ready to explore the great outdoors with our Nature and Adventure category. This section is all about experiencing Kenya's natural beauty through thrilling adrenaline activities and serene nature experiences. Perfect for those who crave excitement and tranquility alike, these adventures promise to leave you with unforgettable memories.” |
| Urban Exploration | **Urban Exploration** | “Dive into the vibrant urban life of Kenya with our Urban Exploration category. Explore bustling city activities, indulge in the best hotels and restaurants, enjoy various events, and experience the dynamic nightlife. Perfect for Kenyan Gen Z explorers ready to uncover the excitement of city living.” |
| Relaxation and Wellness | **Relaxation and Wellness** | “Indulge in relaxation and wellness activities to unwind and rejuvenate in Kenya. This category offers a sanctuary for peace-seekers looking to recharge amidst tranquil settings and soothing treatments.” |

The intended activity card shows:

- A background image or animated preview.
- The activity title.
- A short description.
- The words **View More**.

The whole card is clickable and would open the activity page.

#### C. Available interactions

| Element | What the customer sees | What happens when used | Where it leads | Status |
|---|---|---|---|---|
| Header **HOME** | Yellow active label | Returns to the home page | Home | Live |
| Header **DESTINATIONS** | Text label | Opens the category dropdown on hover | Dropdown | Live |
| Header **ABOUT US** | Text label | Returns home and scrolls to About | About | Live |
| Header **WHAT WE DO** | Text label | Returns home and scrolls to What We Do | What We Do | Live |
| Header **STATS** | Text label | Returns home and scrolls to Stats | Stats | Live |
| Header **GET IN TOUCH** | Text label | Returns home and scrolls to Contact | Contact | Live, not keyboard accessible |
| Activity card | Would show image, title, description and **View More** | Would open the activity page | Activity page | **Never appears** |
| **Loading...** | Grey text below the description | Nothing; there is no spinner, retry button or explanation | None | **Permanent** |

The **HOME** item remains highlighted on all four category pages, even though the customer is no longer on the home page. This gives the impression that the category page is part of the home page rather than a separate destination.

#### D. Customer purpose

A customer arrives expecting to see the activities inside the chosen theme — for example, **Hiking**, **Museums and Galleries** and **Cultural Festival** inside **Culture and Heritage**. They expect to compare those activities and open one.

What actually happens is that they see the theme's description and then **“Loading...”**. There is no way to continue, no indication of how long the wait will be, and no alternative route to the activities. The page's purpose is not fulfilled.

---

### 4.3 Activity pages

There are ten activity pages. They share one layout and differ in title, description, background image and the places they would list.

#### A. Page identity

| Item | Detail |
|---|---|
| **Page name** | The activity title, for example **Hiking** or **Nightlife** |
| **Web addresses** | `/activities/{category}/{activity}` — for example `/activities/culture-and-heritage/hiking` |
| **What the page is about** | A specific type of experience inside a category. |
| **Purpose** | Explain the activity and present the specific places where it can be done. |
| **Expected users** | Visitors who have chosen an activity from a category page. |
| **How a customer reaches it** | By clicking an activity card on a category page. |
| **Live status** | **Implemented, not reachable.** No activity card ever appears, so no customer can reach this page through the interface. A direct visit produces a blank page. |

#### B. Page contents

The intended layout is a full-screen visual experience:

1. **A background image** — the activity's banner image, or black if no banner exists.
2. **The activity title**, for example **Hiking**.
3. **The activity description.**
4. **A button labelled “See locations”.**
5. **A horizontal strip of highlight cards**, each showing a place image and place name.
6. **Left and right arrow icons** and a horizontal line as a scroll indicator.
7. **A locations panel**, shown after **See locations** is pressed. It contains the heading **LOCATIONS**, a vertically scrolling list of place names, and a button labelled **“Start your adventure”**.

Hovering a highlight card or a location name changes the background image to that place and scrolls the highlight strip. Clicking a highlight card or a location name would open the place's location page.

The arrow icons are decorative. They do not respond to clicks and do not move the strip. The strip moves only when a card is hovered.

**The ten activities and their exact descriptions are:**

| # | Activity | Exact description |
|---|---|---|
| 1 | **Hiking** | “Discover hiking like never before! Explore trails rich in culture and heritage, from ancient ruins to historic landmarks. Trek through stunning landscapes while uncovering the stories of the past. Whether you're hiking the lush forests of the Aberdares or the scenic trails of Mount Longonot, every step promises an adventure. Lace up their boots and dive into history. Let's make every hike an epic journey!” |
| 2 | **Museums and Galleries** | “Immerse yourself in Kenya's rich culture and heritage by exploring its museums and galleries. From ancient artifacts to contemporary art, these cultural hubs offer a deep dive into the country's history and artistic expression. Perfect for  explorers eager to experience culture in a fun and engaging way. Let's make every visit an inspiring adventure!” |
| 3 | **Cultural Festival** | “Dive into Kenya's vibrant heritage by attending its lively cultural festivals. These events showcase traditional music, dance, food, and art, offering a unique glimpse into the country's rich traditions. Perfect for Kenyan explorers looking to experience culture in a fun and engaging way. Let's make every festival an unforgettable adventure!” |
| 4 | **Adrenalin Activities** | “Pump up your excitement with high-energy activities. These adventures are designed for thrill-seekers looking to test their limits and feel the rush.” |
| 5 | **Nature activities** | “Immerse yourself in the tranquility of nature with activities like. These experiences allow you to connect with nature and enjoy the serene beauty of Kenya's landscapes.” |
| 6 | **Hotels And Restaurants** | “Discover the best places to stay and dine in the city, from luxury hotels to trendy eateries. These spots provide comfort, style, and delicious cuisine for every taste.” |
| 7 | **Nightlife** | “Experience the dynamic nightlife with activities like clubbing, live music, and rooftop bars. The city's nightlife offers endless fun and excitement after dark.” |
| 8 | **Health Exercises** | “Boost your well-being with healthy exercises like yoga, pilates, and tai chi. These activities promote flexibility, strength, and mental clarity, helping you maintain a balanced lifestyle.” |
| 9 | **Nature Walks** | “Immerse yourself in the tranquility of nature with leisurely walks through parks, forests, and nature reserves. These walks help reduce stress and connect you with the natural world.” |
| 10 | **Relaxation Activities** | “Treat yourself to relaxation activities such as spa visits, boat rides, and aromatherapy. These experiences help reduce stress and promote overall wellness.” |

The places listed inside each activity are documented in full in [Section 5](#5-complete-package-and-service-catalogue).

#### C. Available interactions

| Element | What the customer would see | What happens when used | Where it leads | Status |
|---|---|---|---|---|
| **See locations** | Text button in the left panel | Replaces the description with the **LOCATIONS** panel | Locations panel | Implemented, not reachable |
| **Start your adventure** | Text button under the location list | Returns to the description panel; it does not start a booking, payment or enquiry | Description panel | Implemented, not reachable; the label is misleading |
| Highlight card | Image and place name | Changes the background image; clicking would open the place page | Location page | Implemented, not reachable |
| Location name | Text inside **LOCATIONS** | Changes the background image; clicking would open the place page | Location page | Implemented, not reachable |
| Left arrow | Decorative arrow | Nothing | None | Non-functional |
| Right arrow | Decorative arrow | Nothing | None | Non-functional |
| Header items | Same global navigation | Same as on other pages | Home sections or categories | Live |

A direct visit to an activity address produces a **blank page** with no header and no message. A refresh on a page that had been reached through the interface would produce the same result.

#### D. Customer purpose

A customer arrives expecting to understand the activity and see the specific places where it can be done. They expect to choose a place and then see its details or a way to book it.

The page design supports the first half of that purpose: it explains the activity and presents places. It does not support the second half: **“Start your adventure”** does not start anything, and there is no booking or purchase control. Because the page cannot be reached in the live site, none of this is available to a customer.

---

### 4.4 Location pages

There are thirty-three place entries, of which thirty-two are unique. Each has an intended location page.

#### A. Page identity

| Item | Detail |
|---|---|
| **Page name** | The place title, for example **Longonot**, **Fort Jesus** or **Karura** |
| **Web addresses** | `/activities/{category}/{activity}/{location}` — for example `/activities/culture-and-heritage/hiking/longonot` |
| **What the page is about** | One specific place. |
| **Purpose** | Give the customer the practical information needed to decide whether to visit. |
| **Expected users** | Visitors who have chosen a place from an activity page. |
| **How a customer reaches it** | By clicking a highlight card or a location name on an activity page. |
| **Live status** | **Implemented, not reachable.** Direct visits show only the header and the word **“Location:”**. |

#### B. Page contents

The intended page is a full-screen background image of the place with a content panel over it. The panel displays, in order:

1. **The place title.**
2. **“Location:”** followed by the place's location description.
3. **“Timings:”** with **“Opening:”** and **“Closing:”** times, when timings exist.
4. **“Pricings”**, when entry fees exist. The fees are grouped by visitor category, and each group lists each ticket type and amount.
5. **“Hacks”**, when hacks exist, as a bulleted list.
6. **“Tips”**, when tips exist, as a bulleted list.
7. **“Why visit”**, when reasons exist, as a bulleted list of a heading and an explanation.

The page does **not** display:

- The activity name or category.
- A breadcrumb or back link.
- The **direction** note, even though a direction is recorded for the seven fully detailed places.
- A photo gallery, map, address pin or contact details.
- Opening days, holiday closures or seasonal variations.
- A booking button, price calculator, enquiry form or payment control.
- Reviews, ratings or user comments.
- Nearby places or related experiences.
- A share button or save-to-wishlist control.

A direct visit to a location address shows the header, a black background and the text **“Location:”** with nothing after it. Refreshing a page that had been reached through the interface produces the same empty state.

#### C. Available interactions

| Element | What the customer would see | What happens when used | Status |
|---|---|---|---|
| Header items | Global navigation | Same as on other pages | Live |
| Place content | Read-only text | Nothing | Implemented, not reachable |
| **Hacks** list | Bulleted advice | Read-only | Implemented, not reachable |
| **Tips** list | Bulleted advice | Read-only | Implemented, not reachable |
| **Why visit** list | Headed reasons | Read-only | Implemented, not reachable |
| **Pricings** | Grouped fees | Read-only | Implemented, not reachable |

There is no interactive element on the location page other than the global header. The page is purely informational.

#### D. Customer purpose

A customer arrives expecting to answer practical questions: Where is it? When is it open? How much does it cost? Why should I go? What should I know? What should I avoid?

The design answers most of those questions for seven places. It does not answer “How do I book or buy this?” because no such step exists. And in the live site, the customer cannot reach the page at all.

---

### 4.5 Unknown addresses

| Item | Detail |
|---|---|
| **Page name** | None |
| **Web address** | Any address that does not match a known page |
| **What the customer sees** | The black header with its six navigation items, and nothing below it. |
| **Message** | None. There is no “page not found” message, no explanation, no search box and no link back to the homepage. |
| **Status** | **No 404 experience** |

A customer who follows a broken or outdated link is left on an empty black page with only the header. The only recovery is to press **HOME** or use the browser's back button.

---

### 4.6 The contact section in detail

The contact section is part of the home page, not a separate page. It is reached by **GET IN TOUCH** or by scrolling to the bottom of the home page.

| Item | Detail |
|---|---|
| **Heading** | **Hairyblo** |
| **Logo** | A logo image is requested but does not display; the image area is empty. |
| **Tagline** | **“Travel Smarter, Experience Deeper!”** |
| **Social links** | Facebook, Twitter/X, Instagram and YouTube links exist, but the icons are invisible. |
| **Form fields** | **Name**, **Subject**, **Message** |
| **Submit control** | Yellow **Submit** button |
| **Validation** | None |
| **Required fields** | None marked |
| **Email address field** | None |
| **Phone number field** | None |
| **Privacy notice** | None |
| **Consent checkbox** | None |
| **Success message** | None |
| **Error message** | None |
| **What happens on submit** | The page reloads to the same address with `?`, the fields are cleared, and no message is shown. |
| **Contact email** | Not displayed |
| **Contact phone** | Not displayed |
| **Postal address** | Not displayed |
| **Opening hours** | Not displayed |

The social links point to:

- `https://www.facebook.com/wildnowfoundation`
- `https://twitter.com/WildnowF`
- `https://www.instagram.com/wildnowfoundation/`
- `https://www.youtube.com/channel/UCOwyOyK5LqLbR9byJWxzT1w`

These are **Wildnow Foundation** accounts, not accounts named Hairyblo. The relationship between the two names is not explained anywhere on the site.

Because the icons are invisible and the link areas have no size, a customer cannot see or click them in the normal interface. Even if they could, the destination is a different organisation's social profile.

---

### 4.7 Desktop and mobile experiences

The site is responsive in layout but not consistently usable at either size tested.

#### Desktop at 1440 × 900

| Area | What happens |
|---|---|
| Header | Full navigation is visible; no logo; **HOME** is highlighted. |
| Hero | Full-screen video fills the viewport; tagline at the bottom. |
| About | Text on the left, collage on the right; readable. |
| What We Do | Video on the left, text on the right; the text is clipped at the right edge. |
| Destinations | Four tiles visible; **Culture and Heritage** heading is pushed off the left edge; **Urban Exploration** heading sits above its tile. |
| Stats | Four counters in a row. |
| Contact | Two panels side by side; broken logo; invisible social icons; form visible. |
| Footer | Absent. |

#### Mobile at 390 × 844

| Area | What happens |
|---|---|
| Header | Only a yellow hamburger icon is visible; the menu opens as a white panel with the five navigation items. |
| Hero | Video is letterboxed; tagline at the bottom. |
| About | Text stacks; collage remains behind. |
| What We Do | Video and text stack; text remains clipped in places. |
| Destinations | **Culture and Heritage** and **Nature and Adventure** occupy the same position; the Nature tile covers the Culture tile. **Urban Exploration** and **Relaxation and Wellness** stack below. |
| Stats | Counters stack vertically. |
| Contact | Form stacks below the brand panel; broken logo and invisible social icons remain. |
| Footer | Absent. |
| Mobile menu | Remains open after a navigation item is chosen, covering the section the customer selected. |

#### Tablet and other widths

No tablet-specific verification was performed. The observations above apply to the two tested widths. Other widths may show different clipping or overlap.

---

### 4.8 Pages and experiences that do not exist

For completeness, the following customer-facing pages do not exist anywhere in the platform:

- **About us** as a page — the About content is only a section on the home page.
- **Contact us** as a page — the contact content is only a section on the home page.
- **Destinations** as a directory — there is no list of all places, only four category tiles.
- **Search results** — no search exists.
- **Filtered results** — no filters exist.
- **Package detail** — no package product page exists.
- **Booking form** — no booking form exists.
- **Basket or cart** — no basket exists.
- **Checkout** — no checkout exists.
- **Payment** — no payment page exists.
- **Order confirmation** — no confirmation page exists.
- **Customer account** — no account area exists.
- **Order history** — no order history exists.
- **Support** — no support page, chat or ticket form exists.
- **FAQ** — no FAQ exists.
- **Terms and conditions** — none exists.
- **Privacy policy** — none exists.
- **Refund and cancellation policy** — none exists.
- **Delivery and fulfilment information** — none exists.
- **404 page** — none exists.

---

## 5. Complete package and service catalogue

### 5.1 What “package” means in Hairyblo

The word **package** is used in three different ways in the platform's content, and none of them describes a product that a customer can buy from Hairyblo:

1. **A content bundle** — a category, an activity, or a place entry. For example, **Hiking** is an activity “package” containing four places.
2. **An entry fee** — the price a visitor pays at an attraction. For example, **Longonot** charges citizens KES 300 for an adult.
3. **A named multi-day or third-party offer** — for example, the **3 Day Package**, **4 Day Package**, **5 Day Package** and **6 Day Package** for **Mt Kenya**, or the **Outdoorer** offers mentioned inside the **Hacks** advice.

There is no Hairyblo package product, no package page, no package price for Hairyblo's own service, no basket, no booking and no payment. A customer cannot obtain any of the offerings through the platform.

This section documents every offering that exists in the catalogue, whether or not it is currently reachable.

### 5.2 Category catalogue

| # | Category | Exact title | Exact description | Activities | Place entries | Entries with practical detail |
|---|---|---|---|---|---|---|
| 1 | Culture and Heritage | **Culture and Heritage in Kenya** | “Kenya is a country rich in culture and heritage, offering numerous destinations that showcase its diverse traditions, history, and cultural landmarks. Here are some top activities in Kenya that highlight culture and heritage” | 3 | 11 | 8 entries, 7 unique |
| 2 | Nature and Adventure | **Nature and Adventure in Kenya** | “Get ready to explore the great outdoors with our Nature and Adventure category. This section is all about experiencing Kenya's natural beauty through thrilling adrenaline activities and serene nature experiences. Perfect for those who crave excitement and tranquility alike, these adventures promise to leave you with unforgettable memories.” | 2 | 6 | 0 |
| 3 | Urban Exploration | **Urban Exploration** | “Dive into the vibrant urban life of Kenya with our Urban Exploration category. Explore bustling city activities, indulge in the best hotels and restaurants, enjoy various events, and experience the dynamic nightlife. Perfect for Kenyan Gen Z explorers ready to uncover the excitement of city living.” | 2 | 6 | 0 |
| 4 | Relaxation and Wellness | **Relaxation and Wellness** | “Indulge in relaxation and wellness activities to unwind and rejuvenate in Kenya. This category offers a sanctuary for peace-seekers looking to recharge amidst tranquil settings and soothing treatments.” | 3 | 10 | 0 |

**Category totals:** 4 categories, 10 activities, 33 place entries, 8 detailed entries (7 unique).

### 5.3 Activity catalogue

| # | Activity | Parent category | Exact description | Place entries | Detail records |
|---|---|---|---|---|---|
| 1 | **Hiking** | Culture and Heritage | “Discover hiking like never before! Explore trails rich in culture and heritage, from ancient ruins to historic landmarks. Trek through stunning landscapes while uncovering the stories of the past. Whether you're hiking the lush forests of the Aberdares or the scenic trails of Mount Longonot, every step promises an adventure. Lace up their boots and dive into history. Let's make every hike an epic journey!” | 4 | 4 |
| 2 | **Museums and Galleries** | Culture and Heritage | “Immerse yourself in Kenya's rich culture and heritage by exploring its museums and galleries. From ancient artifacts to contemporary art, these cultural hubs offer a deep dive into the country's history and artistic expression. Perfect for  explorers eager to experience culture in a fun and engaging way. Let's make every visit an inspiring adventure!” | 4 | 4 |
| 3 | **Cultural Festival** | Culture and Heritage | “Dive into Kenya's vibrant heritage by attending its lively cultural festivals. These events showcase traditional music, dance, food, and art, offering a unique glimpse into the country's rich traditions. Perfect for Kenyan explorers looking to experience culture in a fun and engaging way. Let's make every festival an unforgettable adventure!” | 3 | 0 |
| 4 | **Adrenalin Activities** | Nature and Adventure | “Pump up your excitement with high-energy activities. These adventures are designed for thrill-seekers looking to test their limits and feel the rush.” | 3 | 0 |
| 5 | **Nature activities** | Nature and Adventure | “Immerse yourself in the tranquility of nature with activities like. These experiences allow you to connect with nature and enjoy the serene beauty of Kenya's landscapes.” | 3 | 0 |
| 6 | **Hotels And Restaurants** | Urban Exploration | “Discover the best places to stay and dine in the city, from luxury hotels to trendy eateries. These spots provide comfort, style, and delicious cuisine for every taste.” | 3 | 0 |
| 7 | **Nightlife** | Urban Exploration | “Experience the dynamic nightlife with activities like clubbing, live music, and rooftop bars. The city's nightlife offers endless fun and excitement after dark.” | 3 | 0 |
| 8 | **Health Exercises** | Relaxation and Wellness | “Boost your well-being with healthy exercises like yoga, pilates, and tai chi. These activities promote flexibility, strength, and mental clarity, helping you maintain a balanced lifestyle.” | 3 | 0 |
| 9 | **Nature Walks** | Relaxation and Wellness | “Immerse yourself in the tranquility of nature with leisurely walks through parks, forests, and nature reserves. These walks help reduce stress and connect you with the natural world.” | 3 | 0 |
| 10 | **Relaxation Activities** | Relaxation and Wellness | “Treat yourself to relaxation activities such as spa visits, boat rides, and aromatherapy. These experiences help reduce stress and promote overall wellness.” | 4 | 0 |

### 5.4 Place catalogue with full practical records

Seven unique places have full records. One of them, **Ardhi gallery**, appears twice in the catalogue, so there are eight full records in total. The eight records are documented below in catalogue order.

Each record includes:

- **Identity** — category, activity, location and timings.
- **Prices** — as recorded, grouped by visitor category.
- **Why visit** — the platform's reasons.
- **Tips** — the platform's practical advice.
- **Hacks** — the platform's informal shortcuts.
- **Direction** — the recorded route note. This is **not displayed** on the location page.
- **What is included** — only what the platform states.
- **How it is obtained** — whether Hairyblo sells or books it.
- **Conditions** — eligibility or requirements stated by the platform.

#### 5.4.1 Longonot

| Item | Detail |
|---|---|
| **Place name** | **Longonot** |
| **Category** | **Culture and Heritage** |
| **Activity** | **Hiking** |
| **Location label** | **Mount Longonot national park** |
| **Opening time** | **6:00am** |
| **Closing time** | **6:00pm** |
| **Practical detail** | Full record |
| **Live reachability** | Not reachable; category page is stuck on **“Loading...”** |

**Prices**

| Visitor category | Currency | Adult | Child |
|---|---|---|---|
| Citizens | KES | 300 | 215 |
| Non-citizens | USD | 26 | 17 |

**Why visit**

- **Epic Views:** “Climb to the top for jaw-dropping panoramic views of the Great Rift Valley and the crater. Perfect for those Insta-worthy shots!”
- **Adventure Awaits:** “Get your adrenaline pumping with a challenging hike up an active stratovolcano. It's a workout and an adventure rolled into one!”
- **Nature's Playground:** “Encounter diverse wildlife, lush vegetation, and unique volcanic terrain. Nature lovers, this is your paradise.”
- **Escape the City:** “Only a short drive from Nairobi, it's the ideal getaway from the hustle and bustle. Perfect for a day trip or weekend escape.”
- **Unforgettable Experiences:** “Create lasting memories with friends or solo. Whether you're hiking, camping, or just soaking in the views, Mt. Longonot offers something for everyone.”

**Tips**

- **Best Time to Visit:** Early morning to beat the heat and crowds.
- **What to Pack:** Water, snacks, sturdy hiking boots, sunscreen, and a camera.
- **Fitness Level:** Moderate. Be prepared for a steep but rewarding climb.
- **Travel Light:** Keep your pack light and essentials-only for an easier hike.
- **Stay Hydrated:** Bring plenty of water – at least 2-3 liters per person.

**Hacks**

- **Start Early:** Arrive by 6 AM to catch the sunrise and enjoy cooler temperatures.
- **Guided Tours:** Enhance your experience with a local guide who knows all the best spots.
- **Affordable Packages:** Outdoorer offers a Ksh 4,000 day trip package, including a ride to/from Mt. Longonot and a guided hike.

**Direction (recorded but not displayed)**

> “Located just 60 km northwest of Nairobi, the park is easily accessible via the Maai Mahiu-Narok road. Plan your trip and enjoy a smooth journey.”

**What is included:** The platform does not state what the entry fee covers. It does not mention guiding, transport, parking, camping or any other inclusion.

**How it is obtained:** Not through Hairyblo. There is no booking control. The **Hacks** text mentions an **Outdoorer** day trip but gives no link, contact detail or purchase route.

**Conditions:** Citizen and non-citizen prices are shown. Adult and child prices are shown. The platform does not define the age of a child, nor does it state what proof of citizenship is required.

#### 5.4.2 Sleeping Warrior

| Item | Detail |
|---|---|
| **Place name** | **Sleeping Warrior** |
| **Category** | **Culture and Heritage** |
| **Activity** | **Hiking** |
| **Location label** | **SLEEPING WARRIOR NATIONAL PARK** |
| **Opening time** | **6:00am** |
| **Closing time** | **6:00pm** |
| **Practical detail** | Full record |
| **Live reachability** | Not reachable |

**Prices**

| Visitor category | Currency | Adult | Child |
|---|---|---|---|
| Citizens | KES | 1,200 | 600 |

No non-citizen price is recorded for this place.

**Why visit**

- **Breathtaking Views:** “Marvel at the stunning landscapes of Lake Elementaita and the Great Rift Valley from the top of this unique rock formation. Get those perfect Insta shots!”
- **Unique Experience:** “Hike up the 'Sleeping Warrior,' a formation that looks like a warrior lying down. It's a one-of-a-kind adventure you won't find anywhere else.”
- **Wildlife Encounters:** “Spot a variety of wildlife, including zebras, giraffes, and numerous bird species. Perfect for nature enthusiasts and photographers.”
- **Tranquil Escape:** “Enjoy a peaceful and less crowded hike compared to more popular spots. Ideal for a serene getaway from the city's hustle.”
- **Memorable Adventure:** “Whether you're hiking with friends or solo, the Sleeping Warrior offers an unforgettable experience and a sense of accomplishment.”

**Tips**

- **Best Time to Visit:** Early morning or late afternoon to avoid the midday heat.
- **What to Pack:** Water, snacks, sturdy hiking boots, sunscreen, and a camera.
- **Fitness Level:** Moderate. Be ready for some steep and rocky sections.
- **Travel Light:** Carry only essentials for a more enjoyable hike.
- **Stay Hydrated:** Ensure you bring at least 2-3 liters of water per person.

**Hacks**

- **Start Early:** Arrive by 6 AM to catch the sunrise and enjoy cooler temperatures.
- **Guided Tours:** Enhance your experience with a local guide who can share the area's history and best viewpoints.
- **Affordable Packages:** Outdoorer offers a Ksh 4,000 day trip package, including transportation and a guided hike.

**Direction (recorded but not displayed)**

> “Located near Lake Elementaita, the Sleeping Warrior is accessible from Nairobi via the Nakuru Highway. Plan your route for a smooth and scenic journey.”

**What is included:** Not stated.

**How it is obtained:** Not through Hairyblo. The **Outdoorer** day trip is mentioned without a link or contact route.

**Conditions:** Citizen prices only. No non-citizen price, no child age definition, no booking conditions.

#### 5.4.3 Mt Kenya

| Item | Detail |
|---|---|
| **Place name** | **Mt Kenya** |
| **Category** | **Culture and Heritage** |
| **Activity** | **Hiking** |
| **Location label** | **MOUNT KENYA NATIONAL PARK** |
| **Opening time** | **6:00am** |
| **Closing time** | **6:00pm** |
| **Practical detail** | Full record, including four named packages |
| **Live reachability** | Not reachable |

**Prices**

| Visitor category | Currency | 3 Day Package | 4 Day Package | 5 Day Package | 6 Day Package |
|---|---|---|---|---|---|
| Citizens | KES | 1,290 | 1,720 | 2,150 | 2,580 |
| Non-citizens | USD | 156 | 208 | 260 | 312 |

These are the only named multi-day packages in the catalogue. The platform does not state what each package includes, what standard of accommodation is used, whether guides or porters are included, or whether park fees are separate.

**Why visit**

- **Stunning Summit:** “Reach the second highest peak in Africa and enjoy breathtaking views of glaciers, valleys, and peaks. Perfect for those epic summit selfies!”
- **Thrilling Trek:** “Challenge yourself with a multi-day trek through diverse landscapes, from bamboo forests to alpine meadows. An adventure like no other!”
- **Unique Wildlife:** “Spot unique wildlife, including elephants, buffaloes, and various bird species. Nature lovers will be in heaven!”
- **Cultural Experience:** “Immerse yourself in local culture with guided tours by experienced local guides. Learn about the traditions and legends of Mt. Kenya.”
- **Adventure for All:** “Whether you're a seasoned mountaineer or a beginner, Mt. Kenya offers routes and experiences for every level of adventurer.”

**Tips**

- **Best Time to Visit:** January to February and June to September for the best weather conditions.
- **What to Pack:** Warm clothing, waterproof gear, sturdy hiking boots, trekking poles, and a camera.
- **Fitness Level:** Moderate to high. Be prepared for altitude and challenging terrain.
- **Travel Light:** Carry only essential gear to make your trek easier.
- **Stay Hydrated:** Drink plenty of water and consider carrying a water purification system.

**Hacks**

- **Acclimatize Properly:** Spend a few days at higher altitudes before the trek to reduce the risk of altitude sickness.
- **Hire Porters and Guides:** Enhance your experience with local guides who know the best routes and porters to help carry your gear.
- **Affordable Packages:** Outdoorer offers a Ksh 15,000 day trip package, including transportation, a guided hike, and meals.

**Direction (recorded but not displayed)**

> “Located about 175 kilometers northeast of Nairobi, Mt. Kenya is accessible via the Nanyuki-Isiolo road. Plan your trip and enjoy a smooth journey to the base of the mountain.”

**What is included:** Not stated for the 3, 4, 5 or 6 Day Packages. The **Outdoorer** mention says its Ksh 15,000 offer includes transportation, a guided hike and meals, but calls it a “day trip” while the Hairyblo packages run for three to six days.

**How it is obtained:** Not through Hairyblo. No package can be selected or booked.

**Conditions:** Citizen and non-citizen prices. No age, fitness, medical or experience requirements are stated as conditions, although the tips describe the trek as moderate to high fitness.

#### 5.4.4 My Kilimanjaro

| Item | Detail |
|---|---|
| **Place name** | **My Kilimanjaro** |
| **Category** | **Culture and Heritage** |
| **Activity** | **Hiking** |
| **Location label** | **MT KILIMANJARO** |
| **Opening time** | **6:00am** |
| **Closing time** | **6:00pm** |
| **Practical detail** | Full record |
| **Live reachability** | Not reachable |

**Prices**

| Visitor category | Currency | Adult | Child |
|---|---|---|---|
| Citizens | KES | 9,065 | 2,590 |
| Non-citizens | USD | 70 | 20 |

**Why visit**

- **Iconic Summit:** “Reach the highest peak in Africa and enjoy breathtaking 360-degree views from Uhuru Peak. Capture those once-in-a-lifetime summit photos!”
- **Thrilling Trek:** “Challenge yourself with a multi-day trek through diverse ecosystems, from rainforests to alpine deserts. An adventure of epic proportions!”
- **Unique Wildlife:** “Encounter a variety of wildlife, including monkeys, antelopes, and exotic birds. A paradise for nature enthusiasts!”
- **Cultural Experience:** “Immerse yourself in the local culture with knowledgeable guides sharing the history and traditions of Kilimanjaro and the Chagga people..”
- **Personal Achievements:** “Experience the ultimate sense of accomplishment by conquering one of the world's Seven Summits. Perfect for your bucket list!”

**Tips**

- **Best Time to Visit:** January to March and June to October for the best weather conditions.
- **What to Pack:** Warm clothing, waterproof gear, sturdy hiking boots, trekking poles, a camera, and a headlamp.
- **Fitness Level:** Moderate to high. Be prepared for altitude and challenging terrain.
- **Travel Light:** Carry only essential gear to make your trek easier.
- **Stay Hydrated:** Drink plenty of water and consider carrying a water purification system.

**Hacks**

- **Acclimatize Properly:** Spend a few days at higher altitudes before the trek to reduce the risk of altitude sickness.
- **Hire Porters and Guides:** Enhance your experience with local guides who know the best routes and porters to help carry your gear.
- **Affordable Packages:** Outdoorer offers a Ksh 200,000 package, including transportation, guided trek, meals, and accommodation.

**Direction (recorded but not displayed)**

> “Located in Tanzania, Mt. Kilimanjaro is accessible via Kilimanjaro International Airport (JRO), which is well-connected to major cities. Plan your trip for a smooth journey to the base of the mountain”

**What is included:** Not stated for the entry fee. The **Outdoorer** mention says its Ksh 200,000 package includes transportation, a guided trek, meals and accommodation.

**How it is obtained:** Not through Hairyblo.

**Conditions:** Citizen and non-citizen prices. No age, fitness or medical conditions are stated, although the tips warn about altitude.

**Note:** The place is in Tanzania but sits inside the **Culture and Heritage in Kenya** category. This is a catalogue inconsistency, documented in [Section 18](#18-platform-gaps-and-observations).

#### 5.4.5 Nairobi contemporary art gallery

| Item | Detail |
|---|---|
| **Place name** | **Nairobi contemporary art gallery** |
| **Category** | **Culture and Heritage** |
| **Activity** | **Museums and Galleries** |
| **Location label** | **ROSSLYN RIVIERA MALL** |
| **Opening time** | **10:00am** |
| **Closing time** | **6:00pm** |
| **Practical detail** | Full record |
| **Live reachability** | Not reachable |

**Prices**

| Visitor category | Currency | Adult | Child |
|---|---|---|---|
| Citizens | KES | 0 | 0 |
| Non-citizens | USD | 0 | 0 |

A price of **0** appears to mean free entry. The platform does not use the word **Free**; it displays zero amounts. The tips say that some events and exhibitions are free or have a minimal fee.

**Why visit**

- **Vibrant Art Scene:** “Immerse yourself in the dynamic world of contemporary African art. Discover works by emerging and established artists that reflect the vibrant culture and creativity of Nairobi.”
- **Inspiring Exhibitions:** “Experience rotating exhibitions showcasing a diverse range of mediums, including painting, sculpture, photography, and digital art. Each visit offers something new and exciting!”
- **Cultural Hub:** “Engage with Nairobi’s art community through artist talks, workshops, and events. It's a fantastic opportunity to learn, network, and be inspired by local talent.”
- **Unique Space:** “Located in the Rosslyn Riviera Mall, the gallery offers a modern, welcoming space perfect for a leisurely day of art appreciation. Enjoy the blend of art and architecture!”
- **Educational Opportunities:** “Participate in educational programs and guided tours designed to deepen your understanding of contemporary art. Perfect for students, art enthusiasts, and curious minds.”

**Tips**

- **Timings:** On Saturdays it's opened from 11am, and on Sunday its only opened The First sundays of every month
- **Best Time to Visit:** Weekdays or early weekends to avoid crowds and have a more intimate experience.
- **What to Pack:** A notebook for jotting down thoughts, a camera for capturing your favorite pieces, and an open mind.
- **Duration:** Plan to spend 1-2 hours to fully appreciate the exhibits and participate in any available activities.
- **Stay Updated:** Check the gallery’s website or social media for current exhibitions and event schedules.

**Hacks**

- **Join a Tour:** Enhance your visit with a guided tour to gain deeper insights into the art and artists.
- **Attend Events:** Look out for special events like artist talks and workshops to engage more with the art community.
- **Affordable Packages:** Many events and exhibitions are free or have a minimal entry fee, making it an accessible cultural experience.

**Direction (recorded but not displayed)**

> “Located in the Rosslyn Riviera Mall, the Nairobi Contemporary Art Institute is easily accessible from Nairobi’s city center. Use public transportation or ride-sharing services for convenience.”

**What is included:** Entry only, apparently free. The platform does not state whether guided tours or events cost extra.

**How it is obtained:** Not through Hairyblo. No booking is required or offered.

**Conditions:** None stated. The Saturday and first-Sunday timing notes are in the tips, not in the main timings field.

#### 5.4.6 Ardhi gallery

| Item | Detail |
|---|---|
| **Place name** | **Ardhi gallery** |
| **Category** | **Culture and Heritage** |
| **Activity** | **Museums and Galleries** |
| **Location label** | **Ole-Sangale Link Rd, Nairobi** |
| **Opening time** | **10:00am** |
| **Closing time** | **8:00pm** |
| **Practical detail** | Full record |
| **Live reachability** | Not reachable |

**Prices**

| Visitor category | Currency | Adult | Child |
|---|---|---|---|
| Citizens | KES | 0 | 0 |
| Non-citizens | USD | 0 | 0 |

A price of **0** appears to mean free entry. The platform does not use the word **Free**.

**Why visit**

- **Diverse Art Collections:** “Explore a wide range of artworks from both emerging and established artists. From traditional African art to modern contemporary pieces, there’s something for everyone.”
- **Engaging Exhibitions:** “Experience rotating exhibitions that showcase the rich cultural heritage and contemporary creativity of Nairobi. Every visit promises new and inspiring works.”
- **Cultural Experience:** “Connect with Nairobi’s vibrant art community through artist talks, workshops, and special events. Gain insights into the stories and inspirations behind the art.”
- **Unique Venue:** “Situated in a charming and accessible location, Ardhi Gallery offers a welcoming space where art and culture come together. It’s perfect for a relaxed and enriching outing.”
- **Educational Programs:** “Participate in guided tours and educational programs designed to enhance your understanding and appreciation of art. Ideal for students, art enthusiasts, and curious visitors.”

**Tips**

- **Best Time to Visit:** Weekdays or early weekends for a quieter experience.
- **What to Pack:** A notebook for your thoughts, a camera to capture favorite pieces, and an open mind to fully enjoy the art.
- **Duration:** Plan to spend 1-2 hours to explore the exhibits and engage in any available activities.
- **Stay Updated:** Follow Ardhi Gallery’s website or social media for current exhibitions and event schedules.

**Hacks**

- **Join a Tour:** Enhance your visit with a guided tour to gain deeper insights into the artworks and artists.
- **Attend Events:** Look out for special events such as artist talks and workshops to immerse yourself in the art community.
- **Affordable Packages:** Many exhibitions and events are free or have a minimal entry fee, making it an accessible cultural experience.

**Direction (recorded but not displayed)**

> “Conveniently located in Nairobi, Ardhi Gallery is easily accessible by public transportation or ride-sharing services. Plan your route for a smooth and hassle-free visit.”

**What is included:** Entry only, apparently free. No details on paid events or tours.

**How it is obtained:** Not through Hairyblo.

**Conditions:** None stated.

**Duplicate entry:** The same **Ardhi gallery** record appears a second time in the **Museums and Galleries** list. The duplicate repeats the same title, location, image, fees, timings, reasons, tips and hacks.

#### 5.4.7 Fort Jesus

| Item | Detail |
|---|---|
| **Place name** | **Fort Jesus** |
| **Category** | **Culture and Heritage** |
| **Activity** | **Museums and Galleries** |
| **Location label** | **Mombasa City on the coast of Kenya** |
| **Opening time** | **8:00am** |
| **Closing time** | **5:30pm** |
| **Practical detail** | Full record |
| **Live reachability** | Not reachable |

**Prices**

| Visitor category | Currency | Adult | Child |
|---|---|---|---|
| Citizens | KES | 200 | 100 |
| East Africans | KES | 400 | 200 |
| Non-citizens | KES | 1,200 | 600 |

This is the only place in the catalogue with an **East Africans** price tier. All three tiers are shown in **KES**, unlike the other parks, which use **USD** for non-citizens.

**Why visit**

- **Rich History:** “Step back in time and discover the fascinating history of Fort Jesus, a UNESCO World Heritage Site. Learn about its role in the defense of Mombasa and its significance during the colonial era.”
- **Architectural Masterpiece:** “Marvel at the impressive 16th-century Portuguese architecture. The fort’s design, with its star-shaped layout and sturdy walls, is a testament to historical military engineering.”
- **Cultural Insights:** “Dive into the diverse cultural influences that have shaped Mombasa. From Portuguese to Omani and British rule, Fort Jesus offers a window into the city’s multicultural past.”
- **Museum Collections:** “Explore the museum housed within the fort, featuring artifacts, pottery, and exhibits that chronicle the region’s history. A must-see for history buffs and curious minds alike.”
- **Stunning Views:** “Enjoy breathtaking views of the Indian Ocean from the fort’s vantage points. It’s a perfect spot for photography and soaking in the scenic beauty of Mombasa.”

**Tips**

- **Best Time to Visit:** Early morning or late afternoon to avoid the heat and enjoy a more pleasant experience.
- **What to Pack:** Comfortable walking shoes, a hat, sunscreen, water, and a camera to capture the stunning views and historical details.
- **Duration:** Plan to spend 2-3 hours to fully explore the fort and museum exhibits.
- **Stay Updated:** Check the Fort Jesus website or local listings for any special events or guided tours available during your visit.

**Hacks**

- **Join a Tour:** Enhance your visit with a guided tour to gain deeper insights into the fort’s history and significance.
- **Attend Events:** Look out for cultural events, reenactments, and exhibitions held at the fort for an enriched experience.
- **Affordable Entry:** Entry fees are reasonable, and discounts may be available for students and groups.

**Direction (recorded but not displayed)**

> “Located in the heart of Mombasa, Fort Jesus is easily accessible by public transportation, taxis, or ride-sharing services. Plan your route for a smooth and enjoyable visit.”

**What is included:** The platform does not state what the entry fee covers. It mentions a museum inside the fort but does not say whether the museum is included.

**How it is obtained:** Not through Hairyblo.

**Conditions:** Citizen, East African and non-citizen prices. No definitions of residency or proof are given. Student and group discounts are mentioned in the hacks but not quantified.

#### 5.4.8 Ardhi gallery — second listing

The **Ardhi gallery** record appears twice inside **Museums and Galleries**. The second listing is identical to the first:

- Same title: **Ardhi gallery**
- Same location: **Ole-Sangale Link Rd, Nairobi**
- Same image
- Same prices: 0 for citizens and non-citizens
- Same timings: **10:00am** to **8:00pm**
- Same reasons, tips and hacks

This is treated as a duplicate rather than a separate offering.

### 5.5 Places with no practical record

Twenty-five place entries have only a name and an image. They have no location label, no opening or closing time, no price, no reasons to visit, no tips, no hacks and no direction. A customer who reached one of their pages would see the place name over an image and nothing else.

| # | Place | Activity | Category | Location recorded | Price | What the customer can learn |
|---|---|---|---|---|---|---|
| 1 | **Lamu Festival** | Cultural Festival | Culture and Heritage | No | Not disclosed | Name and image only |
| 2 | **Summertides** | Cultural Festival | Culture and Heritage | No | Not disclosed | Name and image only |
| 3 | **Turkana Festival** | Cultural Festival | Culture and Heritage | No | Not disclosed | Name and image only |
| 4 | **Motorcross** | Adrenalin Activities | Nature and Adventure | No | Not disclosed | Name and image only |
| 5 | **Paragliding** | Adrenalin Activities | Nature and Adventure | No | Not disclosed | Name and image only |
| 6 | **Skateboarding** | Adrenalin Activities | Nature and Adventure | No | Not disclosed | Name and image only |
| 7 | **Ngare ndare canopy walk** | Nature activities | Nature and Adventure | No | Not disclosed | Name and image only |
| 8 | **Tree planting** | Nature activities | Nature and Adventure | No | Not disclosed | Name and image only |
| 9 | **Botanical gardens** | Nature activities | Nature and Adventure | No | Not disclosed | Name and image only |
| 10 | **IBIS-STYLES** | Hotels And Restaurants | Urban Exploration | No | Not disclosed | Name and image only |
| 11 | **Kempinski** | Hotels And Restaurants | Urban Exploration | No | Not disclosed | Name and image only |
| 12 | **Alloy bar and restaurant** | Hotels And Restaurants | Urban Exploration | No | Not disclosed | Name and image only |
| 13 | **ALCHEMIST** | Nightlife | Urban Exploration | No | Not disclosed | Name and image only |
| 14 | **THE MIST** | Nightlife | Urban Exploration | No | Not disclosed | Name and image only |
| 15 | **UNSEEN NAIROBI** | Nightlife | Urban Exploration | No | Not disclosed | Name and image only |
| 16 | **Dance** | Health Exercises | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 17 | **Meditation** | Health Exercises | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 18 | **WINGTSUN KUNG FU** | Health Exercises | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 19 | **Karura** | Nature Walks | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 20 | **Chyulu caves** | Nature Walks | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 21 | **Oloolua nature trail** | Nature Walks | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 22 | **Ayiras paint and sip** | Relaxation Activities | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 23 | **Spa** | Relaxation Activities | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 24 | **L.victoria boat rides** | Relaxation Activities | Relaxation and Wellness | No | Not disclosed | Name and image only |
| 25 | **Lamu boat rides** | Relaxation Activities | Relaxation and Wellness | No | Not disclosed | Name and image only |

For these entries, the platform does not disclose where the place is, when it is open, what it costs, whether it is free, whether it needs to be booked, who operates it, what the experience includes, or any suitability or safety information.

### 5.6 Named packages and third-party offers

The catalogue contains four **Mt Kenya** package tiers and four **Outdoorer** offers mentioned in advice text. None of them can be bought through Hairyblo.

| Offering | Exact name as written | Where it appears | Price | Currency | Duration | Stated inclusions | How a customer obtains it |
|---|---|---|---|---|---|---|---|
| 1 | **3 Day Package** | **Mt Kenya** place record | 1,290 citizen / 156 non-citizen | KES / USD | 3 days | Not stated | Not through Hairyblo |
| 2 | **4 Day Package** | **Mt Kenya** place record | 1,720 citizen / 208 non-citizen | KES / USD | 4 days | Not stated | Not through Hairyblo |
| 3 | **5 Day Package** | **Mt Kenya** place record | 2,150 citizen / 260 non-citizen | KES / USD | 5 days | Not stated | Not through Hairyblo |
| 4 | **6 Day Package** | **Mt Kenya** place record | 2,580 citizen / 312 non-citizen | KES / USD | 6 days | Not stated | Not through Hairyblo |
| 5 | **Outdoorer day trip package** | **Longonot** hacks | 4,000 | Ksh | Day trip | “a ride to/from Mt. Longonot and a guided hike” | Direct with Outdoorer; no link or contact given |
| 6 | **Outdoorer day trip package** | **Sleeping Warrior** hacks | 4,000 | Ksh | Day trip | “transportation and a guided hike” | Direct with Outdoorer; no link or contact given |
| 7 | **Outdoorer day trip package** | **Mt Kenya** hacks | 15,000 | Ksh | Described as a “day trip” | “transportation, a guided hike, and meals” | Direct with Outdoorer; no link or contact given |
| 8 | **Outdoorer package** | **My Kilimanjaro** hacks | 200,000 | Ksh | Not stated | “transportation, guided trek, meals, and accommodation” | Direct with Outdoorer; no link or contact given |

**Important observations**

- The **Mt Kenya** tiers are the only offerings that look like a conventional package with a duration and a price.
- Their inclusions are not described. A customer cannot tell whether park fees, guides, porters, food, accommodation, transport or equipment are included.
- The **Outdoorer** offers are not products on Hairyblo. They are sentences inside **Hacks**. There is no link, no contact detail, no availability, no booking control and no disclosure of Hairyblo's relationship with Outdoorer.
- The **Mt Kenya** “day trip” at Ksh 15,000 conflicts with the multi-day framing of the **Mt Kenya** packages. It may refer to a different product, but the platform does not explain the difference.
- No other place has a named package. The 25 places without records have no offers at all.

### 5.7 Free experiences

| Place | Citizen price | Non-citizen price | How it is displayed |
|---|---|---|---|
| **Nairobi contemporary art gallery** | KES 0 adult, KES 0 child | USD 0 adult, USD 0 child | Zero amounts under **Pricings** |
| **Ardhi gallery** | KES 0 adult, KES 0 child | USD 0 adult, USD 0 child | Zero amounts under **Pricings** |

The platform never uses the word **Free** for these places. It shows **0**. A customer could reasonably read that as missing data rather than free entry.

The **Hacks** for both galleries add that “many events and exhibitions are free or have a minimal entry fee”. This is a general statement, not a list of specific free events.

No other free experience is documented. There is no free package, free trial, free guide download, newsletter incentive or loyalty benefit.

### 5.8 Eligibility and requirements

The only eligibility structure in the catalogue is price categories:

| Visitor category | Where it appears | What it means | What is not stated |
|---|---|---|---|
| **Citizens** | All seven detailed places | A lower price tier, presumably for Kenyan citizens | What proof is required; whether residency is enough |
| **East Africans** | **Fort Jesus** only | A middle price tier | Which countries qualify; what proof is required |
| **Non-citizens** | **Longonot**, **Mt Kenya**, **My Kilimanjaro**, the two galleries and **Fort Jesus** | A higher price tier, usually in USD | Whether foreign residents qualify; what proof is required |
| **Adult** | All priced places | Standard ticket | Age threshold |
| **Child** | All priced places | Reduced ticket | Age range; height or student conditions |

No place states a minimum age, a maximum age, a fitness requirement that must be met, a medical certificate requirement, a guided-tour requirement, a group-size requirement, a dress code, a permit or visa requirement, a booking lead time or a cancellation window.

The tips describe fitness levels for the hikes as “moderate” or “moderate to high”, but these are advice, not conditions of entry.

### 5.9 Customisation, add-ons and upgrades

There is no customisation, add-on or upgrade mechanism anywhere in Hairyblo.

| Possible customisation | Available? | Evidence |
|---|---|---|
| Choose a date | No | No date selector or availability calendar |
| Choose a time | No | Only opening and closing times are shown |
| Choose a group size | No | No group-size control |
| Add a guide | No | Guides are mentioned in advice, not offered as an option |
| Add transport | No | Transport is mentioned only inside Outdoorer offers |
| Add accommodation | No | Accommodation is mentioned only inside the Kilimanjaro Outdoorer offer |
| Add meals | No | Meals are mentioned only inside Outdoorer offers |
| Choose a route | No | Routes are mentioned in tips but not selectable |
| Choose a room type | No | No accommodation product exists |
| Add insurance | No | Not mentioned |
| Add equipment rental | No | Not mentioned |
| Upgrade a ticket | No | No ticket types beyond adult and child |
| Buy a gift card | No | Not present |
| Apply a promo code | No | No checkout or promo field |

The only variation in the catalogue is the **Mt Kenya** 3, 4, 5 and 6 Day Package tiers. They differ by duration and price. The platform does not say what changes between them beyond the number of days.

### 5.10 Restrictions and exclusions

| Topic | What the platform states | What is missing |
|---|---|---|
| Age | Adult and child prices | Age ranges |
| Residency | Citizen, East African and non-citizen prices | Proof requirements |
| Fitness | Tips describe moderate or moderate-to-high difficulty | Minimum fitness or health declaration |
| Weather | Tips give best months and times of day | Closure or cancellation rules for bad weather |
| Equipment | Tips list what to pack | Rental or mandatory equipment rules |
| Guides | Hacks recommend guides | Whether guides are mandatory or included |
| Transport | Direction notes explain how to reach places | Whether transport is provided |
| Accommodation | Only the Kilimanjaro Outdoorer mention includes accommodation | Standards, room types, included nights |
| Meals | Only Outdoorer mentions include meals | Dietary options, number of meals |
| Park rules | None | Rules on litter, drones, fires, wildlife, photography |
| Safety | Tips mention hydration and altitude | Emergency contacts, evacuation, insurance |
| Cancellation | None | Any cancellation or refund rights |
| Liability | None | Responsibility for injury, loss or delay |

### 5.11 How customers obtain a package

**A customer cannot obtain a package through Hairyblo.** The platform provides no mechanism.

| Attempted path | What happens |
|---|---|
| Browse to a category and choose an activity | The category page shows **“Loading...”** forever. |
| Open a place record | Not possible through the interface. |
| Press **Start your adventure** | Returns to the activity description; does not start a booking. |
| Look for a **Book**, **Buy**, **Reserve**, **Add to cart** or **Checkout** button | No such button exists on any page. |
| Look for a price for a Hairyblo service | No price exists. |
| Look for a contact email or phone number | None is displayed. |
| Use the contact form | The message is discarded and the page reloads. |
| Follow a social link | The icons are invisible; the links point to Wildnow Foundation. |
| Contact the venue directly | The platform provides no venue contact details, only a location description and, for seven places, a direction note that is not displayed. |

The only practical way to act on the catalogue would be for a customer to identify a place, search for it independently, and contact the venue or a third-party operator such as **Outdoorer** outside Hairyblo. Hairyblo does not support, track or confirm that transaction.

### 5.12 Currency and price presentation

| Topic | Finding |
|---|---|
| Currencies used | **KES** and **USD** in price tables; **Ksh** in hack text |
| Currency selector | None |
| Exchange rate | Not stated |
| Tax or VAT | Not stated |
| Service fee | Not stated |
| Booking fee | Not stated |
| Date of prices | Not stated |
| Validity period | Not stated |
| Price per person or per group | Not stated |
| Child definition | Not stated |
| Discounts | Only a general mention of possible student and group discounts at **Fort Jesus** |
| Promo codes | None |
| Free label | Not used; zero amounts are shown instead |

**Currency inconsistencies**

- **Longonot**, **Mt Kenya** and **My Kilimanjaro** use **KES** for citizens and **USD** for non-citizens.
- **Fort Jesus** uses **KES** for citizens, East Africans and non-citizens.
- The galleries use **KES** and **USD**, both at zero.
- The hacks use **Ksh** rather than **KES**.
- The **My Kilimanjaro** citizen adult price is **KES 9,065**, while the non-citizen adult price is **USD 70**. The two are not presented with an exchange rate, so they cannot be compared directly.

---

## 6. Package comparison

### 6.1 Category comparison

| Category | Focus | Audience named in the copy | Activities | Place entries | Detailed records | Priced places | Bookable through Hairyblo |
|---|---|---|---|---|---|---|---|
| **Culture and Heritage** | History, museums, festivals, hiking, heritage sites | “Kenyan explorers” | 3 | 11 | 8 entries, 7 unique | 5 paid places and 2 free galleries | No |
| **Nature and Adventure** | Adrenaline sports and nature experiences | “Thrill-seekers”, “nature lovers” | 2 | 6 | 0 | 0 | No |
| **Urban Exploration** | City life, hotels, restaurants, nightlife | “Kenyan Gen Z explorers” | 2 | 6 | 0 | 0 | No |
| **Relaxation and Wellness** | Exercise, nature walks, spa, boat rides | “Peace-seekers” | 3 | 10 | 0 | 0 | No |

**What the comparison shows**

- **Culture and Heritage** is the only category with practical records, prices and packages.
- **Nature and Adventure**, **Urban Exploration** and **Relaxation and Wellness** are names and images only.
- The four categories are not balanced: one is deep, three are thin.
- No category is bookable.

### 6.2 Priced offering comparison

| Place | Price basis | Lowest adult price | Highest adult price | Currency | Duration | Inclusions stated | Bookable |
|---|---|---|---|---|---|---|---|
| **Longonot** | Citizen and non-citizen | 300 | 26 (non-citizen) | KES / USD | Not stated; tips suggest a day trip | No | No |
| **Sleeping Warrior** | Citizen only | 1,200 | 1,200 | KES | Not stated; tips suggest a day hike | No | No |
| **Mt Kenya** | Citizen and non-citizen, four tiers | 1,290 | 2,580 (citizen) / 312 (non-citizen) | KES / USD | 3 to 6 days | No | No |
| **My Kilimanjaro** | Citizen and non-citizen | 9,065 | 70 (non-citizen) | KES / USD | Not stated; multi-day implied | No | No |
| **Nairobi contemporary art gallery** | Citizen and non-citizen | 0 | 0 | KES / USD | Tips suggest 1-2 hours | Free entry implied | No |
| **Ardhi gallery** | Citizen and non-citizen | 0 | 0 | KES / USD | Tips suggest 1-2 hours | Free entry implied | No |
| **Fort Jesus** | Citizen, East African and non-citizen | 200 | 1,200 | KES | Tips suggest 2-3 hours | No | No |

The lowest and highest figures are not like-for-like: some are adult day-entry prices, some are multi-day package prices, and two are zero. The table is a map of what is disclosed, not a ranking.

### 6.3 Mt Kenya tier comparison

| Tier | Citizen price (KES) | Non-citizen price (USD) | Difference from previous tier | Duration | Inclusions |
|---|---|---|---|---|---|
| **3 Day Package** | 1,290 | 156 | — | 3 days | Not stated |
| **4 Day Package** | 1,720 | 208 | +430 KES / +52 USD | 4 days | Not stated |
| **5 Day Package** | 2,150 | 260 | +430 KES / +52 USD | 5 days | Not stated |
| **6 Day Package** | 2,580 | 312 | +430 KES / +52 USD | 6 days | Not stated |

Each additional day adds exactly **KES 430** or **USD 52** to the recorded price. The platform does not explain what the extra day buys, whether it is a rest day, an acclimatisation day or a different route.

### 6.4 Free versus paid

| Group | Places | What the customer sees | What is missing |
|---|---|---|---|
| Free | **Nairobi contemporary art gallery**, **Ardhi gallery** | Zero prices for adult and child | The word **Free**; what is included; event prices |
| Paid | **Longonot**, **Sleeping Warrior**, **Mt Kenya**, **My Kilimanjaro**, **Fort Jesus** | Entry fees or package tiers | Inclusions, duration, availability, booking |
| Unknown | 25 places without records | Name and image only | Everything practical |

### 6.5 What cannot be compared

A customer cannot make a reliable like-for-like comparison because the platform does not disclose what each price includes, whether prices are per person or per group, whether taxes are included, whether prices are current, whether a place is available on a chosen date, whether a guide or transport is included, how long a ticket is valid, what the cancellation terms are, what other customers thought, how the place is rated, whether the operator is licensed or insured, or whether Hairyblo earns a commission.

### 6.6 How the offerings relate to one another

```text
Category
  └── Activity
        └── Place entry
              ├── Prices (entry fee or package tiers)
              ├── Timings
              ├── Why visit
              ├── Tips
              ├── Hacks (may mention third-party packages)
              └── Direction (recorded, not displayed)
```

Examples:

- **Culture and Heritage** contains **Hiking**, which contains **Longonot**, **Sleeping Warrior**, **Mt Kenya** and **My Kilimanjaro**.
- **Culture and Heritage** also contains **Museums and Galleries**, which contains **Nairobi contemporary art gallery**, **Ardhi gallery**, **Fort Jesus** and a duplicate **Ardhi gallery**.
- **Culture and Heritage** also contains **Cultural Festival**, which contains **Lamu Festival**, **Summertides** and **Turkana Festival**, all without practical records.
- **Nature and Adventure** contains **Adrenalin Activities** and **Nature activities**, with three places each and no records.
- **Urban Exploration** contains **Hotels And Restaurants** and **Nightlife**, with three places each and no records.
- **Relaxation and Wellness** contains **Health Exercises**, **Nature Walks** and **Relaxation Activities**, with ten places in total and no records.

A place belongs to exactly one activity and one category in the catalogue. There is no cross-listing, no tagging, no related-place link and no way to combine places into a custom itinerary or package.

---

## 7. Complete first-time customer journey

This section follows a customer who has never visited Hairyblo. It documents the journey as it actually happens, not as it might be designed.

### Stage 1: Discovering Hairyblo

| Question | Answer |
|---|---|
| **What the customer sees** | A black page with a brief yellow-line preloader, then a full-screen video of the word **HAIRYBLO** carved in stone, the tagline **“Travel Smarter, Experience Deeper!”**, and a fixed header with six items. |
| **What the customer needs to do** | Nothing is mandatory. They can scroll, use the header, or leave. |
| **Information they must provide** | None. |
| **Choices they must make** | Whether to scroll, open **DESTINATIONS**, read **ABOUT US**, read **WHAT WE DO**, or go to **GET IN TOUCH**. |
| **What happens after each action** | The page scrolls smoothly to the chosen section; the two videos loop; the statistic counters animate when reached. |
| **Next page or step** | The **Destinations** section, or a category through the **DESTINATIONS** dropdown. |
| **What could prevent them from proceeding** | There is no call to action in the hero. The site does not say whether it sells trips, guides or nothing at all. The preloader delays the content by about two seconds. On mobile, the **Culture and Heritage** tile is hidden behind the **Nature and Adventure** tile. On desktop, two category headings are clipped. |

**What the homepage communicates:** a first-time visitor learns that Hairyblo is about deeper travel experiences, that it curates “the coolest spots”, that it values culture, nature, city life and wellness, and that it has a social following. They do not learn what they can buy, what it costs, or how to get a package.

### Stage 2: Exploring offerings

| Question | Answer |
|---|---|
| **What the customer sees** | Four large photographic tiles: **Culture and Heritage**, **Nature and Adventure**, **Urban Exploration** and **Relaxation and Wellness**. The **DESTINATIONS** dropdown lists the same four names. |
| **What the customer needs to do** | Choose a category by clicking a tile or a dropdown item. |
| **Information they must provide** | None. |
| **Choices they must make** | One of four categories. |
| **What happens after each action** | The dropdown opens on hover; clicking a category opens its page. |
| **Next page or step** | The category page. |
| **What could prevent them from proceeding** | The tiles carry no descriptions, no place counts, no prices and no indication of what is inside. There is no search and no filter. The **Culture and Heritage** heading is off-screen on desktop and its tile is hidden on mobile. The **Urban Exploration** heading is above the visible tile on desktop. A customer cannot compare categories on this page. |

**How pricing and benefits are discovered:** they are not discovered at this stage. No price appears on the homepage. The only pricing information in the whole platform sits inside seven place records, which are not reachable.

**How a customer decides which category suits them:** from the four names and the four images. There is no supporting information — no sample places, no duration, no cost, no difficulty, no audience note. The category descriptions appear only after the click, on the category page.

### Stage 3: Selecting a package

| Question | Answer |
|---|---|
| **What the customer sees** | The category title, for example **Culture and Heritage in Kenya**, its description, and then the word **“Loading...”**. |
| **What the customer needs to do** | Wait for activity cards to appear. |
| **Information they must provide** | None. |
| **Choices they must make** | None; no activity, place, tier, size, quantity or variation is offered. |
| **What happens after each action** | Nothing. The page remains on **“Loading...”** indefinitely. There is no spinner, progress indicator, retry button or error message. |
| **Next page or step** | None. The journey stops here. |
| **What could prevent them from proceeding** | The catalogue never loads. There is no fallback, no alternative list, no contact prompt and no explanation. The **HOME** item remains highlighted, which may make the customer think they are still on the homepage. |

**What selection would look like if the catalogue loaded:** choose a category → see activity cards such as **Hiking** or **Museums and Galleries** → click **View More** → see the activity page with its places → press **See locations** → choose a place → read its fees, timings, tips and hacks. Even in that sequence, there is no step where the customer selects a package. The place page is read-only. **“Start your adventure”** only returns to the description. There is no **Book**, **Buy** or **Reserve** control.

### Stage 4: Registration and authentication

| Question | Answer |
|---|---|
| **What the customer sees** | No registration prompt, no login link, no account menu and no guest-checkout option. |
| **What the customer needs to do** | Nothing, because no account is required or possible. |
| **Information they must provide** | None. |
| **Choices they must make** | None. |
| **What happens after each action** | Nothing. There is no registration page, no login page and no password recovery. |
| **Next page or step** | None. |
| **What could prevent them from proceeding** | There is no account system at all. The absence does not block browsing, but it also provides no saved details, no order history and no way to return to a selection. |

Authentication does not interrupt the journey because authentication does not exist. A customer can browse anonymously, but there is nothing to authenticate for.

### Stage 5: Package configuration and order details

| Question | Answer |
|---|---|
| **What the customer sees** | No configuration form, no booking form and no order-details form. |
| **What the customer needs to do** | Nothing, because no package can be selected. |
| **Information they must provide** | None. |
| **Choices they must make** | None. |
| **What happens after each action** | Nothing. |
| **Next page or step** | None. |
| **What could prevent them from proceeding** | There is no package to configure. There is no field for name, email, phone, date, group size, pickup point, dietary needs, fitness level, measurements or special instructions. |

The platform never asks a customer for full name, email address, phone number, travel date, number of travellers, adult or child breakdown, pickup or meeting point, dietary requirements, medical or accessibility needs, emergency contact, billing address or any other order detail.

### Stage 6: Checkout and payment

| Question | Answer |
|---|---|
| **What the customer sees** | No checkout page, no order summary, no price total, no payment method and no payment instructions. |
| **What the customer needs to do** | Nothing, because there is no checkout. |
| **Information they must provide** | None. |
| **Choices they must make** | None. |
| **What happens after each action** | Nothing. |
| **Next page or step** | None. |
| **What could prevent them from proceeding** | There is no transaction capability. No payment can succeed or fail because no payment can be started. |

The only money references in the platform are informational entry fees and package tiers. They are not connected to any payment process.

### Stage 7: Confirmation

| Question | Answer |
|---|---|
| **What the customer sees** | No confirmation page, no order reference, no booking status and no “thank you” message. |
| **What the customer needs to do** | Nothing. |
| **Information they must provide** | None. |
| **Choices they must make** | None. |
| **What happens after each action** | Nothing. |
| **Next page or step** | None. |
| **What could prevent them from proceeding** | No purchase or booking can be completed, so there is nothing to confirm. |

The contact form does not confirm either. When **Submit** is pressed, the page reloads with no success message and the fields are cleared.

### Stage 8: After obtaining the package

| Question | Answer |
|---|---|
| **What the customer sees** | Nothing, because no package can be obtained. |
| **What the customer needs to do** | Nothing. |
| **Information they must provide** | None. |
| **Choices they must make** | None. |
| **What happens after each action** | Nothing. |
| **Next page or step** | None. |
| **What could prevent them from proceeding** | There is no order to track, no booking to manage, no ticket to download, no confirmation to show and no support channel to use. |

There is no order history, booking management, cancellation or modification, refund request, support ticket, live chat, email confirmation, SMS confirmation, calendar invitation, digital ticket or voucher, check-in process, or post-trip feedback.

### Alternative paths for a first-time customer

| Path | What happens |
|---|---|
| Header **DESTINATIONS** → dropdown item | Category page → **“Loading...”** |
| Header **DESTINATIONS** → click the label | Scrolls to the four tiles on the homepage |
| Category tile | Category page → **“Loading...”** |
| Direct link to a category | Category page → **“Loading...”** |
| Direct link to an activity | Blank page with no header and no message |
| Direct link to a place | Header and **“Location:”** only |
| Unknown address | Header only; no 404 message |
| **GET IN TOUCH** → form → **Submit** | Page reloads; message is lost |
| Hero social icon | Invisible; no usable destination |
| Contact social icon | Invisible; would open a Wildnow Foundation profile |
| Mobile hamburger | Opens the menu; selecting a section leaves the menu open |
| Browser back button | Returns to the previous page |
| Refresh on an inner page | Loses the page content; blank or empty state |

### Illustrative example: Amina's first visit

Amina sees a link to Hairyblo in a friend's message. She has never heard of it.

1. She opens the site. A black screen with a yellow line appears for about two seconds.
2. The homepage appears with a video of the Hairyblo name in stone and the line **“Travel Smarter, Experience Deeper!”**
3. She scrolls. She reads **About** and **What We Do**, which promise curated lists, guides, videos, reviews and useful links.
4. She reaches the four category tiles. She likes culture, so she clicks **Culture and Heritage**.
5. The page shows **Culture and Heritage in Kenya** and a paragraph about Kenya's traditions, history and cultural landmarks.
6. Below the paragraph, she sees **“Loading...”**.
7. She waits. Nothing changes.
8. She scrolls. There is nothing else.
9. She tries the **DESTINATIONS** menu and chooses **Nature and Adventure**. The same thing happens: description, then **“Loading...”**.
10. She goes back to the homepage and tries **GET IN TOUCH**.
11. She fills in **Name**, **Subject** and **Message**, asking how to book the Longonot hike.
12. She presses **Submit**. The page reloads. The fields are empty. No message appears.
13. She looks for an email address or phone number. There is none.
14. She leaves the site without obtaining a package.

This is the complete first-time journey as the platform currently implements it.

---

## 8. Complete returning customer journey

### 8.1 What “returning” means on Hairyblo

A returning customer is someone who has visited before. Hairyblo does not recognise them. There is no account, no saved session, no “welcome back” message, no recently viewed list, no saved category, no saved place and no order history. The returning experience is identical to the first-time experience.

### 8.2 Entry points for a returning customer

| Entry point | What the customer sees | What they can do |
|---|---|---|
| Home page | The same homepage | Repeat the first-time journey |
| Bookmark to a category | Category title and description, then **“Loading...”** | Nothing further |
| Bookmark to an activity | Blank page | Nothing |
| Bookmark to a place | Header and **“Location:”** | Nothing |
| Search result to the homepage | The same homepage | Repeat the first-time journey |
| Search result to a category | Category page → **“Loading...”** | Nothing further |
| Shared social link | The homepage or a category page | Same limits |
| Browser history | The last page visited | Same limits |

### 8.3 First-time versus returning experience

| Aspect | First-time visitor | Returning customer |
|---|---|---|
| Recognition | None | None |
| Welcome message | None | None |
| Saved category | None | None |
| Saved places | None | None |
| Recently viewed | None | None |
| Account | None | None |
| Order history | None | None |
| Booking management | None | None |
| Personalised content | None | None |
| Faster checkout | No checkout | No checkout |
| Loyalty or rewards | None | None |
| Notifications | None | None |
| Support history | None | None |

There is no difference between the two journeys because the platform has only one state: anonymous visitor.

### 8.4 Illustrative example: Daniel returns

Daniel visited Hairyblo last week and bookmarked the **Culture and Heritage** page, intending to come back and book the **Longonot** hike.

1. He opens the bookmark. The page shows **Culture and Heritage in Kenya** and **“Loading...”**.
2. He waits. Nothing changes.
3. He goes to the homepage and opens **DESTINATIONS** → **Culture and Heritage**. The same **“Loading...”** appears.
4. He tries to find a login or account link, in case his previous visit was saved. There is none.
5. He tries **GET IN TOUCH**. The form reloads without sending.
6. He leaves and searches for Longonot independently.

Daniel's return adds no value because the platform did not retain anything from his first visit and cannot complete the task he came back for.

### 8.5 What would make the returning journey different

Nothing on the current platform. A different returning journey would require, at minimum, a way to recognise the customer, a saved selection or account, a working catalogue, a booking or purchase record, and a confirmation or order history. None of these exists.

---

## 9. Package acquisition: step-by-step guide

### 9.1 The actual step-by-step path

This is the real path a customer takes today. It stops at step 5.

| Step | Customer action | What should happen | What actually happens | Can the customer proceed? |
|---|---|---|---|---|
| 1 | Discover Hairyblo through a link, search result or social post | Understand what Hairyblo offers | Homepage loads with a brand video and tagline | Yes |
| 2 | Read the homepage | See a clear route to packages | No package call to action; four category tiles are the only route | Yes, but without guidance |
| 3 | Open **DESTINATIONS** | See categories or a destination list | Four category tiles or a four-item dropdown | Yes |
| 4 | Choose a category | See activities and places | Category page opens with title and description | Yes |
| 5 | Wait for the activity list | See activity cards with **View More** | **“Loading...”** appears and never resolves | **No** |
| 6 | Open an activity | See the activity page | No activity card exists to click | **No** |
| 7 | Choose a place | See the place page | No place link exists | **No** |
| 8 | Read the package or fee | See price, inclusions and conditions | No place page is reachable | **No** |
| 9 | Select a package | Add it to a basket or start a booking | No selection control exists | **No** |
| 10 | Provide customer details | Complete a booking form | No form exists | **No** |
| 11 | Pay | Choose a payment method and pay | No checkout or payment exists | **No** |
| 12 | Receive confirmation | Get a reference, email or ticket | No confirmation exists | **No** |
| 13 | Manage the booking | Change, cancel or contact support | No account or support exists | **No** |

### 9.2 The shortest possible path today

1. Open the homepage.
2. Open **DESTINATIONS**.
3. Choose any category.
4. See **“Loading...”**.
5. Leave, or try the contact form, which does not deliver a message.

That is the entire acquisition path. There is no package at the end.

### 9.3 The intended path if the catalogue were available

This path is reconstructed from the platform's design and content. **It is not currently possible.** It is included so that the intended product shape is documented.

1. Open the homepage.
2. Choose a category from the four tiles or the **DESTINATIONS** menu.
3. Browse activity cards such as **Hiking** or **Museums and Galleries**.
4. Click **View More** on an activity.
5. Read the activity description.
6. Press **See locations**.
7. Choose a place from the **LOCATIONS** list or the highlight strip.
8. Read the place's **Location**, **Timings**, **Pricings**, **Hacks**, **Tips** and **Why visit**.
9. Decide whether to visit.
10. Look for a way to book or buy.

At step 10, the path stops again. There is no booking or purchase control. The customer would have to find the venue or the third-party operator independently.

### 9.4 What is missing at each step of the intended path

| Step | Missing element |
|---|---|
| Category selection | No description, price or place count on the tile |
| Activity browsing | No search, filter or sort |
| Activity page | No booking control |
| Place page | No inclusions, availability, contact details or map |
| Decision | No comparison tool, reviews or ratings |
| Booking | No form, date picker, group size or customer details |
| Payment | No checkout, payment method or receipt |
| Confirmation | No reference, email, ticket or voucher |
| Aftercare | No account, cancellation, refund or support |

### 9.5 What a customer would need to do to obtain a similar experience outside Hairyblo

1. Identify a place from the catalogue.
2. Note its name and location.
3. Search for the place or operator independently.
4. Contact the venue or operator directly.
5. Arrange transport, payment and confirmation outside Hairyblo.

Hairyblo does not provide the venue's phone number, email address, website link or booking link. For seven places it provides a direction note, but that note is not displayed on the page. The customer is therefore dependent on external search even for the information Hairyblo has recorded.

---

## 10. Registration and authentication journey

### 10.1 Summary

Hairyblo has no registration, login, password recovery, social login or account area. A customer cannot create an identity on the platform. Browsing is entirely anonymous, and there is no guest checkout because there is no checkout.

### 10.2 Account features and their status

| Feature | Present? | Where | What the customer experiences |
|---|---|---|---|
| Registration page | **No** | None | No way to create an account |
| Registration form | **No** | None | No name, email or password fields |
| Login page | **No** | None | No way to sign in |
| Login form | **No** | None | No email or password fields |
| Password recovery | **No** | None | No “forgot password” link |
| Social login | **No** | None | No Google, Facebook or Apple sign-in |
| Email verification | **No** | None | No verification message |
| Guest checkout | **No** | None | No checkout of any kind |
| Account menu | **No** | Header | No account icon or name |
| Profile page | **No** | None | No place to view or edit details |
| Saved details | **No** | None | No saved name, email, phone or address |
| Saved payment methods | **No** | None | No payment methods |
| Logout | **No** | None | No session to end |
| Account deletion | **No** | None | No account to delete |

### 10.3 What information is requested from a customer

| Situation | Information requested | Is it stored or sent? |
|---|---|---|
| Browsing any page | None | Not applicable |
| Contact form | **Name**, **Subject**, **Message** | No; the form reloads and the message is lost |
| Newsletter sign-up | None, because no newsletter exists | Not applicable |
| Account creation | None, because no account exists | Not applicable |
| Booking | None, because no booking exists | Not applicable |
| Payment | None, because no payment exists | Not applicable |

The contact form does not ask for an email address, so even if the message were delivered, Hairyblo would have no way to reply.

### 10.4 Does authentication interrupt the purchasing journey?

No. There is no authentication step to interrupt the journey. A customer is never asked to sign in, create an account or verify an email address.

This is not a convenience feature. It is a consequence of there being no purchasing journey and no account system.

### 10.5 Does a customer return to their original selection after logging in?

No. There is no login and no selection to return to. A customer cannot save a category, activity or place before leaving the site.

### 10.6 What restrictions exist for anonymous customers?

None are stated. Anonymous customers can see everything that any customer can see. There is no members-only content, no gated guide, no account-only price and no loyalty tier.

The absence of accounts means anonymous customers also cannot save a place for later, receive a confirmation, view an order, manage a booking, contact support through an account, or receive personalised recommendations.

### 10.7 What a customer might expect versus what exists

| Customer expectation | Reality |
|---|---|
| “I can create an account to save my trip.” | No account exists. |
| “I can sign in with Google.” | No social login exists. |
| “I can reset my password.” | No password system exists. |
| “I can see my orders.” | No orders exist. |
| “I can save my details for next time.” | Nothing is saved. |
| “I can log out.” | No session exists. |
| “I can delete my data.” | No account or data area exists. |

---

## 11. Checkout and payment journey

### 11.1 Summary

There is no checkout and no payment. No customer can pay Hairyblo for anything. The only prices on the platform are informational attraction fees and package tiers.

### 11.2 Checkout elements and their status

| Element | Present? | Where | What the customer experiences |
|---|---|---|---|
| Basket or cart icon | **No** | Header | No way to collect items |
| Add to cart | **No** | Any page | No control to add a package |
| Buy now | **No** | Any page | No purchase control |
| Book now | **No** | Any page | No booking control |
| Reserve | **No** | Any page | No reservation control |
| Order summary | **No** | None | No summary of selections |
| Quantity selector | **No** | None | No number of travellers |
| Date selector | **No** | None | No travel date |
| Time selector | **No** | None | No time slot |
| Customer details form | **No** | None | No name, email or phone collection |
| Billing address | **No** | None | No billing details |
| Delivery or pickup | **No** | None | No fulfilment choice |
| Promo code | **No** | None | No discount field |
| Gift card | **No** | None | No gift card field |
| Taxes and fees | **No** | None | No tax or fee disclosure |
| Payment method selection | **No** | None | No card, mobile money, bank or wallet option |
| Card form | **No** | None | No card fields |
| Payment instructions | **No** | None | No instructions |
| Payment confirmation | **No** | None | No confirmation |
| Receipt | **No** | None | No receipt |
| Order reference | **No** | None | No reference |
| Failure message | **No** | None | No failure handling |
| Retry payment | **No** | None | No retry path |

### 11.3 Order summary

No order summary exists because no order can be created. A customer cannot see what they selected, the number of travellers, the date or time, the subtotal, any discount, any tax, any service fee, the total, or the currency of the total.

### 11.4 Package pricing

The only prices are the attraction fees and **Mt Kenya** tiers documented in [Section 5](#5-complete-package-and-service-catalogue). They are displayed as text inside place records. They are not connected to a basket, a checkout or a payment.

### 11.5 Additional charges

The platform does not disclose any additional charges. It also does not state that there are none. A customer cannot tell whether the displayed price is final.

Possible charges that are not addressed: booking fee, service fee, payment processing fee, tax or VAT, park entry fee on top of a package, guide fee, porter fee, transport, accommodation, meals, equipment rental, insurance and cancellation fee.

### 11.6 Discounts and promotional codes

There is no discount mechanism and no promotional code field. The only discount reference is a general line in the **Fort Jesus** hacks: “discounts may be available for students and groups”. The amount, eligibility and how to claim are not stated.

### 11.7 Taxes and other fees

No tax, VAT, service charge or government levy is disclosed. The platform does not say whether the displayed prices include tax.

### 11.8 Available payment methods

None. The platform does not list or support credit or debit card, mobile money, bank transfer, PayPal or another wallet, cash on arrival, invoice or instalments.

### 11.9 Payment instructions

None. There is no “pay here”, “send to this number”, “pay on arrival” or “contact us to pay” instruction.

### 11.10 Payment confirmation

None. There is no confirmation screen, receipt, email, SMS or downloadable proof of payment.

### 11.11 What happens when payment succeeds

Nothing, because no payment can be initiated. There is no success path.

### 11.12 What happens when payment fails

Nothing, because no payment can be initiated. There is no failure path, no error message and no retry.

### 11.13 What happens if a customer tries to pay

There is no control to press. The customer cannot reach a payment page from any link, button or menu item. The closest control is **Start your adventure**, which returns to the activity description and does not start a payment.

---

## 12. Order confirmation and fulfilment

### 12.1 Summary

There is no order, so there is no confirmation and no fulfilment. A customer who obtains a travel experience based on Hairyblo's content does so entirely outside the platform.

### 12.2 Confirmation elements and their status

| Element | Present? | What the customer experiences |
|---|---|---|
| Confirmation page | **No** | No “thank you” or “booking confirmed” page |
| Order reference | **No** | No reference number |
| Booking reference | **No** | No booking number |
| Confirmation message | **No** | No on-screen confirmation |
| Confirmation email | **No** | No email is sent |
| Confirmation SMS | **No** | No SMS is sent |
| Confirmation WhatsApp | **No** | No messaging confirmation |
| Booking status | **No** | No status such as pending, confirmed or cancelled |
| Next instructions | **No** | No “what happens next” guidance |
| Ticket | **No** | No downloadable or printable ticket |
| Voucher | **No** | No voucher code |
| QR code | **No** | No scannable code |
| Calendar invitation | **No** | No calendar file |
| Receipt | **No** | No payment receipt |
| Cancellation link | **No** | No way to cancel |
| Modification link | **No** | No way to change details |
| Support contact | **No** | No support channel |

### 12.3 Delivery and collection

The platform does not offer delivery or collection because it does not sell a physical product. It also does not explain how a travel experience would be delivered. There is no meeting point, pickup time, pickup location, ticket collection point, check-in instruction, arrival instruction or emergency contact.

The seven detailed places include a **direction** note, but it is not displayed on the location page. The customer cannot see even the route guidance that Hairyblo has recorded.

### 12.4 Fulfilment

There is no fulfilment process. Hairyblo does not confirm a place, reserve a slot, issue a ticket, notify a venue, notify an operator, arrange transport, arrange accommodation, provide a guide, provide insurance, track a trip or follow up after a trip.

### 12.5 What the customer receives after a successful purchase or booking

Nothing. No purchase or booking can be completed. If a customer arranges an experience directly with a venue or operator, Hairyblo is not involved and provides no confirmation, record or support.

### 12.6 What happens after the contact form

The customer fills in **Name**, **Subject** and **Message**, presses **Submit**, and the page reloads. The fields are cleared. No success message appears. No error message appears. No email is sent to the customer. The message is not delivered to a visible inbox or confirmation screen.

A customer may believe they have contacted Hairyblo. In practice, the message is lost.

### 12.7 What a customer should do instead

1. Note the place name and location.
2. Search for the place independently.
3. Find the venue's or operator's contact details.
4. Contact them directly.
5. Arrange payment and confirmation outside Hairyblo.
6. Make their own travel arrangements.

Hairyblo provides no shortlist, no booking support and no after-sales support for this process.

---

## 13. Customer dashboard and account functionality

### 13.1 Summary

There is no customer dashboard. There is no account area, no profile, no order list, no booking list, no payment history and no support centre.

### 13.2 Account features and their status

| Feature | Present? | What the customer can do |
|---|---|---|
| Registration | **No** | Cannot create an account |
| Login | **No** | Cannot sign in |
| Password recovery | **No** | Cannot reset a password |
| Profile management | **No** | Cannot view or edit a profile |
| Personal information | **No** | Cannot store a name, email or phone |
| Addresses | **No** | Cannot store an address |
| Orders | **No** | Cannot view orders |
| Purchases | **No** | Cannot view purchases |
| Packages | **No** | Cannot view owned or booked packages |
| Bookings | **No** | Cannot view bookings |
| Appointments | **No** | Cannot view appointments |
| Payment history | **No** | Cannot view payments |
| Notifications | **No** | Cannot view notifications |
| Preferences | **No** | Cannot set preferences |
| Support | **No** | Cannot open a support request |
| Logout | **No** | No session to end |
| Account deletion | **No** | No account to delete |

### 13.3 Logged-out versus logged-in experience

There is only one experience: logged out. A customer cannot log in, so there is no logged-in view to compare.

| Aspect | Logged-out customer | Logged-in customer |
|---|---|---|
| Exists? | Yes | **No such state** |
| Home page | Full access | Not applicable |
| Category pages | **“Loading...”** | Not applicable |
| Place pages | Not reachable | Not applicable |
| Saved places | None | Not applicable |
| Orders | None | Not applicable |
| Bookings | None | Not applicable |
| Support | None | Not applicable |

### 13.4 What customer data is held

No customer account exists, so no profile data is held. The contact form collects **Name**, **Subject** and **Message**, but the form does not deliver the message and there is no privacy notice explaining what would happen to it.

There is no visible privacy policy, data retention statement, cookie notice, consent record, marketing preference, right-to-delete process or data access request process.

### 13.5 Customer service and administration

There is no customer-facing support interface and no visible administration interface. A customer cannot open a ticket, start a chat, request a callback, report a problem, dispute a charge, request a refund or ask a question through a working channel.

### 13.6 What this means for the customer

The absence of a dashboard means the platform cannot support any of the normal expectations of a travel purchase: knowing what was bought, knowing when it happens, proving payment, changing a date, cancelling, getting help or leaving feedback.

Because there is also no purchase, the dashboard's absence is consistent with the platform's current state: it is a content showcase, not a transaction service.

---

## 14. Other platform features

### 14.1 Feature matrix

| Feature | Present? | Where | What it does | Customer value |
|---|---|---|---|---|
| Fixed header navigation | Yes | Every page | Jumps to home-page sections | Works |
| **DESTINATIONS** hover dropdown | Yes | Header | Lists the four categories | Works |
| Smooth scroll to sections | Yes | Header | Scrolls with an offset | Works |
| Hero background video | Yes | Home | 30-second looping brand video | Atmospheric |
| **What We Do** video | Yes | Home | 24-second looping travel montage | Atmospheric |
| Preloader | Yes | First load | 2-second yellow-line animation | Delays content |
| Animated statistic counters | Yes | Home | Counts up to four figures | Decorative |
| Scroll reveal animations | Yes | Home | Fades and slides sections in | Decorative |
| Category tiles | Yes | Home | Open category pages | Works, then blocks |
| Activity cards | Designed | Category pages | Would open activity pages | Never appears |
| Activity page | Designed | Inner page | Explains an activity and lists places | Not reachable |
| Location page | Designed | Inner page | Shows fees, timings, tips, hacks | Not reachable |
| **See locations** toggle | Designed | Activity page | Switches to the location list | Not reachable |
| **Start your adventure** | Designed | Activity page | Returns to the description | Misleading; no action |
| Contact form | Yes | Home | Collects **Name**, **Subject**, **Message** | Does not send |
| Social links | Links exist | Hero and contact | Would open social profiles | Icons invisible |
| Mobile hamburger menu | Yes | Mobile | Opens the navigation panel | Opens; stays open |
| Statistics section | Yes | Home | Four social-proof figures | Unclear meaning |
| External operator mentions | Text only | Hacks | Mentions **Outdoorer** offers | No link or booking |
| Browser tab title | Yes | All pages | Shows **Hairyblo** | Works |
| Search | **No** | — | — | — |
| Filters or sort | **No** | — | — | — |
| Breadcrumbs | **No** | — | — | — |
| Back-to-results link | **No** | — | — | — |
| Map | **No** | — | — | — |
| Photo gallery | **No** | — | — | — |
| Reviews or ratings | **No** | — | — | — |
| Testimonials | **No** | — | — | — |
| FAQ | **No** | — | — | — |
| Blog or articles | **No** | — | — | — |
| Events calendar | **No** | — | — | — |
| Wishlist or save | **No** | — | — | — |
| Compare places | **No** | — | — | — |
| Share buttons | **No** | — | — | — |
| Newsletter | **No** | — | — | — |
| Notifications | **No** | — | — | — |
| Promotions | **No** | — | — | — |
| Discounts or promo codes | **No** | — | — | — |
| Loyalty programme | **No** | — | — | — |
| Referral programme | **No** | — | — | — |
| Gift cards | **No** | — | — | — |
| Memberships | **No** | — | — | — |
| Accounts | **No** | — | — | — |
| Basket | **No** | — | — | — |
| Checkout | **No** | — | — | — |
| Payment | **No** | — | — | — |
| Booking | **No** | — | — | — |
| Order tracking | **No** | — | — | — |
| Support or live chat | **No** | — | — | — |
| Contact email or phone | **No** | — | — | — |
| Terms and conditions | **No** | — | — | — |
| Privacy policy | **No** | — | — | — |
| Refund policy | **No** | — | — | — |
| Cancellation policy | **No** | — | — | — |
| Delivery information | **No** | — | — | — |
| Accessibility statement | **No** | — | — | — |
| Language selector | **No** | — | — | — |
| Currency selector | **No** | — | — | — |
| Cookie notice | **No** | — | — | — |

### 14.2 Navigation

The header is the only persistent navigation. It has six items, all of which are anchors or scroll controls rather than separate pages. **HOME** is always highlighted, including on category pages. The **DESTINATIONS** menu is the only dropdown.

There is no logo in the header, no search, no account link and no basket. On mobile, the six items collapse into a hamburger panel that stays open after a section is selected.

### 14.3 Video and visual experience

Two videos are used:

- The hero video, approximately 30 seconds, shows the **HAIRYBLO** name carved in stone with grass and rain.
- The **What We Do** video, approximately 24 seconds, shows postcard-style travel imagery.

Both play automatically, are muted and loop. Neither has visible controls. The visual style is dark, cinematic and editorial, with yellow accents.

### 14.4 Contact and social

The contact form is the only interactive data-entry feature. It does not send, validate, confirm or store anything visible.

The social links exist in the page but their icons are invisible. In the contact panel they point to **Wildnow Foundation** profiles on Facebook, Twitter/X, Instagram and YouTube. In the hero they point to a space, a blank value, the home page and another blank value.

There is no email address, phone number, postal address, WhatsApp link, live chat or support form.

### 14.5 Statistics and social proof

The **Stats** section shows:

- **33,000 Followers**
- **100 Product Design**
- **50 Job Event**
- **10 Brand Deals**

The labels are not explained and do not obviously relate to travel. The section heading is **“We are blowing up the medias”**. No source, date or methodology is given for the figures.

### 14.6 Mobile experience

The mobile site uses the same content in a single column. The hamburger menu opens a white panel with the five navigation items. The menu stays open after a selection. The **Culture and Heritage** and **Nature and Adventure** tiles overlap, hiding the first tile. The **What We Do** text remains clipped in places.

### 14.7 External operator mentions

The only mentions of third-party packages are inside **Hacks**:

- **Outdoorer** day trip at **Ksh 4,000** for **Longonot**.
- **Outdoorer** day trip at **Ksh 4,000** for **Sleeping Warrior**.
- **Outdoorer** “day trip” at **Ksh 15,000** for **Mt Kenya**.
- **Outdoorer** package at **Ksh 200,000** for **My Kilimanjaro**.

There is no link, contact detail, availability, terms or disclosed relationship.

### 14.8 Claims not supported by features

| Claim in the copy | What exists |
|---|---|
| “Honest reviews” | No review feature, no ratings, no comments |
| “Links to relevant websites” | No external place links; only social links |
| “Comprehensive guides” | Partial records for 7 of 32 unique places |
| “Expertly curated lists” | Four categories and ten activities, but only one category has detail |
| “Start your adventure” | Returns to the previous panel; no adventure, booking or payment |
| “Travel Smarter, Experience Deeper!” | A tagline, not a delivered service |

### 14.9 Features that are absent but commonly expected

Search, filtering, sorting, maps, galleries, reviews, ratings, testimonials, FAQs, blog content, events calendars, wishlists, comparison tools, share buttons, newsletters, notifications, promotions, discount codes, loyalty, referrals, gift cards, memberships, accounts, baskets, checkout, payment, booking, order tracking, support, contact details and policies are all absent.

---

## 15. User types and their experiences

### 15.1 User types supported by the platform

| User type | How they are identified | What they see | What they can do | Restrictions |
|---|---|---|---|---|
| **First-time visitor** | No account, no history | Full homepage and category pages | Browse, scroll, open categories, use the contact form | Cannot reach activities or packages |
| **Returning visitor** | No recognition | Same as first-time | Same as first-time | No saved state |
| **Mobile visitor** | Small screen | Hamburger menu, stacked sections | Same as desktop, with overlap defects | **Culture and Heritage** tile hidden |
| **Desktop visitor** | Large screen | Full header, four tiles | Same as mobile, with clipped headings | Two headings clipped |
| **Domestic Kenyan adult** | Citizen price tier | Same content | Read citizen prices for 7 places | No booking |
| **Kenyan child** | Child price tier | Same content | Read child prices | Age not defined |
| **East African visitor** | East African price tier at **Fort Jesus** | Same content | Read East African prices at one place | Country list not defined |
| **Non-citizen / international visitor** | Non-citizen price tier | Same content | Read non-citizen prices, usually in USD | No visa or residency guidance |
| **Social-media follower** | Arrives via social link | Homepage or category page | Same as visitor | Social icons invisible |
| **Prospective partner or operator** | Mentioned only as **Outdoorer** | No partner page | Nothing | No contact route |
| **Registered customer** | Not supported | Not applicable | Not applicable | No registration |
| **Administrator** | No visible interface | Not applicable | Not applicable | No admin area |

### 15.2 What is the same for every user type

Every user type sees the same content and hits the same dead end. There is no personalisation, no segmentation, no gated content and no differentiated journey beyond the price labels.

### 15.3 Three illustrative personas

**Persona 1 — Wanjiru, a Kenyan culture traveller**

Wanjiru wants a weekend culture trip near Nairobi. She opens the homepage, chooses **Culture and Heritage**, and sees **“Loading...”**. She cannot see **Longonot**, **Fort Jesus** or the galleries. She tries the contact form and gets no reply. She leaves.

**Persona 2 — Lukas, an international visitor**

Lukas is planning a Kenya trip from Germany. He finds Hairyblo through a search result. He reads the promise of guides and reviews, chooses **Nature and Adventure**, and sees **“Loading...”**. He cannot see the non-citizen prices or the **Mt Kenya** tiers. He cannot tell whether Hairyblo is a booking site. He leaves.

**Persona 3 — Achieng, a returning user**

Achieng bookmarked the **Relaxation and Wellness** page. When she returns, the page shows **“Loading...”**. There is no account, no saved place and no way to continue. She leaves.

### 15.4 What a user type cannot do

No user type can:

- Obtain a package.
- Book a place.
- Pay.
- Receive a confirmation.
- Create an account.
- Save a place.
- Review a place.
- Contact Hairyblo successfully.
- Read terms, privacy or refund policies.

---

## 16. Customer-facing policies and information

### 16.1 Summary

Hairyblo publishes no customer-facing policies. There are no terms and conditions, no privacy policy, no refund policy, no cancellation policy, no delivery or fulfilment policy, and no payment terms. There is also no FAQ and no contact email or phone number.

The only customer information is the marketing copy on the homepage and the catalogue content for seven places.

### 16.2 What information exists

| Topic | Available? | Where | What it says |
|---|---|---|---|
| **About information** | Yes | Home page, **About** | A short brand statement about discovering hidden gems, guides, videos, reviews and links |
| **Service descriptions** | Partial | Home page, **What We Do**; category and activity records | Curated lists, guides, videos and advice; no description of a purchasable service |
| **Package descriptions** | Partial | Seven place records | Entry fees, timings, reasons, tips and hacks; no inclusions or booking terms |
| **Pricing disclosures** | Partial | Seven place records | Some entry fees and **Mt Kenya** tiers; no taxes, date, currency policy or inclusions |
| **Frequently asked questions** | **No** | None | None |
| **Contact information** | **No** | None | No email, phone, address or hours |
| **Delivery and fulfilment information** | **No** | None | None |
| **Payment policies** | **No** | None | None |
| **Cancellation policy** | **No** | None | None |
| **Refund policy** | **No** | None | None |
| **Privacy policy** | **No** | None | None |
| **Terms and conditions** | **No** | None | None |
| **Cookie notice** | **No** | None | None |
| **Accessibility statement** | **No** | None | None |
| **Complaints procedure** | **No** | None | None |
| **Safety information** | Partial | Tips in some place records | Hydration, altitude, fitness and packing advice |
| **Age policy** | Partial | Adult and child prices | No age ranges |
| **Residency policy** | Partial | Citizen, East African and non-citizen prices | No proof requirements |

### 16.3 What each topic means for the customer

**About information.** The customer learns the brand's ambition but not what Hairyblo will actually do for them. The copy promises reviews and links that do not exist as features.

**Service descriptions.** The customer learns that Hairyblo curates places and provides guides, videos and advice. They do not learn whether Hairyblo sells trips, acts as an agent, earns a commission or only publishes content.

**Package descriptions.** The customer can read prices and advice for seven places, but cannot tell what a price includes, whether it is current, whether it is per person, whether taxes apply or whether a place is available.

**Pricing disclosures.** The customer sees **KES**, **USD** and **Ksh** without an exchange rate or date. Two places show **0** instead of **Free**. One place uses **KES** for non-citizens while others use **USD**. The customer cannot compare prices reliably.

**Frequently asked questions.** There are none. A customer with a question about booking, payment, children, cancellations or access has nowhere to look.

**Contact information.** There is none. The only contact route is a form that does not send. The social links point to Wildnow Foundation and are invisible.

**Delivery and fulfilment.** There is no information because there is no delivery or fulfilment. A customer cannot learn where to meet, when to arrive, what to bring or how to collect a ticket.

**Payment policies.** There are none because there is no payment. A customer cannot learn which methods are accepted, when they are charged or how a refund would be handled.

**Cancellation policy.** There is none. A customer cannot cancel or know what happens if they do.

**Refund policy.** There is none. A customer cannot request a refund or know their rights.

**Privacy policy.** There is none. The contact form collects **Name**, **Subject** and **Message** without a notice explaining what happens to that data.

**Terms and conditions.** There are none. There is no contract, no liability position and no governing law.

**Cookie notice.** There is none. A customer is not told what is stored in their browser.

**Accessibility statement.** There is none. The site has known keyboard and visual issues, including an inaccessible **GET IN TOUCH** item and invisible social icons.

**Complaints procedure.** There is none. A customer has no escalation route.

**Safety information.** The place tips include hydration, altitude, fitness and packing advice. There is no emergency contact, evacuation procedure, insurance requirement or liability statement.

**Age policy.** Adult and child prices exist, but no age range is defined.

**Residency policy.** Citizen, East African and non-citizen prices exist, but no proof or eligibility rules are defined.

### 16.4 Practical effect of the missing policies

A customer cannot:

- Know the terms on which a package would be sold.
- Know whether a price is final.
- Know how to cancel or change a booking.
- Know how to get a refund.
- Know how their data is used.
- Know who is responsible if something goes wrong.
- Know how to complain.
- Know whether the site is accessible to them.

This is consistent with a content showcase, but not with a platform that expects customers to obtain packages.

### 16.5 External policies

The social links point to **Wildnow Foundation** profiles. Those profiles may have their own terms and privacy notices, but they are not linked from Hairyblo and were not verified in this investigation. They should not be treated as Hairyblo's policies.

---

## 17. Customer journey flowcharts

The diagrams below show the journeys as the platform actually behaves. Red nodes are dead ends. Green nodes are working pages. Dashed lines show paths that exist in the design but are not currently reachable.

### 17.1 First-time visitor to package acquisition

```mermaid
flowchart TD
    A["Visitor discovers Hairyblo"] --> B["Home page"]
    B --> C{"Choose a route"}
    C -->|"Category tile"| D["Category page"]
    C -->|"DESTINATIONS dropdown"| D
    C -->|"Get In Touch"| E["Contact form"]
    D --> F["Title and description"]
    F --> G["Loading..."]
    G --> H["No activity cards"]
    H --> I["No package obtained"]
    E --> J["Submit"]
    J --> K["Page reloads and message is lost"]
    K --> I
    classDef live fill:#e6f4ea,stroke:#137333,color:#0b4f2a
    classDef dead fill:#ffe0e0,stroke:#c00000,color:#600000
    class B,D,E live
    class G,H,I,K dead
```

**What the diagram shows:** every route from the home page either stops at the contact form or reaches a category page that never loads. There is no successful package-acquisition path.

### 17.2 Returning customer to package acquisition

```mermaid
flowchart TD
    A["Returning visitor"] --> B{"Entry point"}
    B -->|"Home page"| C["Same homepage"]
    B -->|"Bookmarked category"| D["Category page"]
    B -->|"Bookmarked activity"| E["Blank page"]
    B -->|"Bookmarked place"| F["Header and Location:"]
    C --> G["No recognition or saved state"]
    G --> H["Same dead end"]
    D --> I["Loading..."]
    I --> H
    E --> H
    F --> H
    classDef live fill:#e6f4ea,stroke:#137333,color:#0b4f2a
    classDef dead fill:#ffe0e0,stroke:#c00000,color:#600000
    class C,D live
    class E,F,G,H,I dead
```

**What the diagram shows:** returning adds no advantage. There is no account, no saved selection and no order history. Bookmarks to inner pages produce empty or loading screens.

### 17.3 Registration and login journey

```mermaid
flowchart TD
    A["Customer looks for registration or login"] --> B{"Any account link?"}
    B -->|"No"| C["No registration page"]
    C --> D["No login page"]
    D --> E["No password recovery"]
    E --> F["No profile or saved details"]
    F --> G["Browsing remains anonymous"]
    G --> H["No authentication step in any journey"]
    B -->|"Guest checkout"| I["No checkout exists"]
    I --> H
    classDef dead fill:#ffe0e0,stroke:#c00000,color:#600000
    class C,D,E,F,G,H,I dead
```

**What the diagram shows:** there is no registration or login path at all. Authentication never interrupts the journey because it does not exist.

### 17.4 Package selection and checkout journey

```mermaid
flowchart TD
    A["Customer wants a package"] --> B{"Can they see activities?"}
    B -->|"No"| C["Category page stuck on Loading..."]
    C --> D["No activity cards"]
    D --> E["No place page"]
    E --> F["No package selection"]
    F --> G["No checkout"]
    G --> H["Journey ends"]
    B -->|"If catalogue loaded"| I["Activity card"]
    I --> J["Place page"]
    J --> K["Entry fee or package tiers"]
    K --> L{"Booking control?"}
    L -->|"No"| M["No add to cart or booking form"]
    M --> H
    classDef live fill:#e6f4ea,stroke:#137333,color:#0b4f2a
    classDef dead fill:#ffe0e0,stroke:#c00000,color:#600000
    classDef intended fill:#fff4cc,stroke:#b58900,color:#5c4600
    class C,D,E,F,G,H,M dead
    class I,J,K intended
```

**What the diagram shows:** the actual path stops at **“Loading...”**. Even if the catalogue loaded, the path would stop at the place page because there is no booking control.

### 17.5 Payment success and failure paths

```mermaid
flowchart TD
    A["Customer reaches payment"] --> B{"Is there a checkout?"}
    B -->|"No"| C["No payment page"]
    C --> D["Success path does not exist"]
    C --> E["Failure path does not exist"]
    D --> F["No receipt or confirmation"]
    E --> F
    classDef dead fill:#ffe0e0,stroke:#c00000,color:#600000
    class C,D,E,F dead
```

**What the diagram shows:** there is no payment step, so neither the success path nor the failure path exists. A customer cannot pay, cannot succeed and cannot fail.

### 17.6 Post-purchase customer journey

```mermaid
flowchart TD
    A["Package obtained?"] -->|"No"| B["No order reference"]
    B --> C["No confirmation email or SMS"]
    C --> D["No booking status"]
    D --> E["No tracking, changes, cancellation or support"]
    E --> F["No after-sales journey"]
    classDef dead fill:#ffe0e0,stroke:#c00000,color:#600000
    class B,C,D,E,F dead
```

**What the diagram shows:** because no package can be obtained, there is no post-purchase journey. There is no confirmation, no booking status and no support.

### 17.7 Intended catalogue journey, not currently reachable

```mermaid
flowchart TD
    A["Category page"] -.-> B["Activity cards"]
    B -.-> C["Activity page"]
    C -.-> D["See locations"]
    D -.-> E["Location page"]
    E -.-> F["Fees, tips, hacks and why visit"]
    F -.-> G["Customer decides"]
    G -.-> H["No on-site booking or payment"]
    H -.-> I["Customer must arrange directly"]
    classDef intended fill:#fff4cc,stroke:#b58900,color:#5c4600
    class A,B,C,D,E,F,G,H,I intended
```

**What the diagram shows:** the designed content journey, from category to place detail, exists in the catalogue but is not reachable on the live site. Even if it were, it would end at **“Customer must arrange directly”** because there is no booking or payment.

### 17.8 How to read the flowcharts

- A diamond is a decision point.
- A rectangle is a page, action or outcome.
- A solid arrow is an actual path.
- A dashed arrow is an intended path that is not currently reachable.
- A red node is a dead end for the customer.
- A green node is a working page.
- A yellow node is a designed page that cannot currently be reached.

---

## 18. Platform gaps and observations

### A. Confirmed issues

These issues were directly observed on the live site or are unambiguously present in the catalogue.

| # | Observation | Evidence | Customer impact |
|---|---|---|---|
| A1 | Every category page tested shows **“Loading...”** indefinitely. | Live site; Culture waited 12 seconds; Nature also tested. | The customer cannot reach any activity or place. |
| A2 | No package can be obtained. | No booking, basket, checkout or payment control anywhere. | The platform cannot fulfil its apparent purpose. |
| A3 | Direct category links also show **“Loading...”**. | Live site. | Shared or bookmarked category links fail. |
| A4 | Direct activity links produce a blank page. | Live site; background error. | Shared activity links are unusable. |
| A5 | Direct place links show only **“Location:”**. | Live site. | Shared place links lose all content. |
| A6 | Unknown addresses show only the header. | Live site. | A mistyped link gives no explanation or recovery. |
| A7 | The contact form discards the message and reloads the page. | Live site; page reloads with `?`; fields clear. | Customers believe they have made contact when they have not. |
| A8 | No contact email, phone number, address or hours. | Live site. | Customers have no reliable contact channel. |
| A9 | The logo in the contact panel is broken. | Live site; image area empty. | The brand panel looks unfinished. |
| A10 | Social icons are invisible in the hero and contact panel. | Live site; clickable areas have no size. | Social proof and contact routes are hidden. |
| A11 | Hero social links go to a space, a blank value or the home page. | Live site. | The icons would not work even if visible. |
| A12 | No footer is displayed on any page. | Live site. | No copyright, policy links, contact details or social links at the bottom. |
| A13 | On mobile, the **Culture and Heritage** tile is covered by the **Nature and Adventure** tile. | Live site at 390 × 844; both tiles occupy the same position. | A whole category is invisible and unclickable. |
| A14 | The mobile menu stays open after a section is selected. | Live site. | The selected section is covered by the menu. |
| A15 | On desktop, the **Culture and Heritage** heading is off-screen and the **Urban Exploration** heading is above its tile. | Live site at 1440 × 900. | Two categories are hard to identify. |
| A16 | The **What We Do** text is clipped at the right edge on desktop. | Live site at 1440 × 900. | Part of the brand message is unreadable. |
| A17 | **HOME** stays highlighted on every inner page. | Live site. | The customer cannot tell where they are. |
| A18 | There is no search, filter or sort. | Live site; no controls. | The catalogue cannot be explored beyond four tiles. |
| A19 | Reviews and testimonials are claimed but do not exist. | Homepage copy; no review feature. | The promise is not delivered. |
| A20 | Links to relevant websites are claimed but do not exist. | Homepage copy; no external place links. | The promise is not delivered. |
| A21 | No terms, privacy, refund, cancellation or delivery policy. | Live site. | Customers have no rights or expectations documented. |
| A22 | **“Start your adventure”** only returns to the previous panel. | Activity page design. | The label promises an action that does not happen. |
| A23 | **Ardhi gallery** appears twice in **Museums and Galleries**. | Catalogue. | The list looks duplicated and unmaintained. |
| A24 | Some place images are reused for different places. | Catalogue; **WINGTSUN KUNG FU** uses the **Meditation** image; **Oloolua nature trail** uses the **Karura** image. | The catalogue looks inaccurate. |
| A25 | 25 of 33 place entries have no location, price, timings or advice. | Catalogue. | Most of the catalogue cannot support a decision. |
| A26 | The **direction** note is recorded but never displayed. | Catalogue and location page design. | Useful route guidance is hidden. |
| A27 | Free places show **0** instead of **Free**. | Catalogue. | Customers may read the price as missing. |
| A28 | No breadcrumb, back button or return-to-results control. | Inner pages. | Customers must rely on the browser. |
| A29 | The **GET IN TOUCH** header item is a plain text block, not a link. | Live site. | Keyboard users cannot reach it. |
| A30 | The **Stats** labels **Product Design**, **Job Event** and **Brand Deals** do not describe travel or customer value. | Homepage. | The social proof is confusing. |

### B. Potential issues

These require further verification or depend on conditions that could not be tested.

| # | Observation | Why it is uncertain |
|---|---|---|
| B1 | Restoring the catalogue service may not be enough to make activity cards appear. | The page has never displayed them in the inspected build, so the full path cannot be confirmed. |
| B2 | Prices may be out of date. | No date or validity period is shown. |
| B3 | **Fort Jesus** non-citizen prices are in **KES**, while other parks use **USD**. | It may be intentional, but it is inconsistent and unexplained. |
| B4 | **My Kilimanjaro** is in Tanzania but appears under **Culture and Heritage in Kenya**. | It may be a regional East Africa choice, but it is not explained. |
| B5 | The **Mt Kenya** “day trip” at Ksh 15,000 conflicts with the 3-6 day packages. | It may refer to a different product, but the platform does not say. |
| B6 | The social links point to **Wildnow Foundation**. | The relationship between Hairyblo and Wildnow is not explained. |
| B7 | The **Outdoorer** relationship is undisclosed. | Hairyblo may receive a commission or may simply mention an operator. No evidence either way. |
| B8 | Autoplay may fail on some mobile devices or battery-saver modes. | Not tested across devices; the videos may show a still frame or black area. |
| B9 | The preloader may delay content on slow connections. | It is time-based, not progress-based. |
| B10 | Invisible social icons may be mistaken for missing content. | The link areas exist but cannot be seen. |
| B11 | The contact form may be mistaken for a working channel. | It provides no failure message. |
| B12 | Some text may clip at other screen widths. | Only 1440 × 900 and 390 × 844 were tested. |
| B13 | Duplicate **Ardhi gallery** may create duplicate links or keys. | Not visible on the live site, but present in the catalogue. |
| B14 | The **Stats** figures may be outdated or unsourced. | No date or source is shown. |

### C. Missing information

These are details a customer would need but the platform does not disclose.

| # | Missing information |
|---|---|
| C1 | What each entry fee includes. |
| C2 | What each **Mt Kenya** package includes. |
| C3 | The age range for a child ticket. |
| C4 | The proof required for citizen, East African or non-citizen pricing. |
| C5 | Whether prices include taxes or park fees. |
| C6 | Whether prices are current and how long they are valid. |
| C7 | Opening days, holiday closures and seasonal variations. |
| C8 | Whether a place must be booked in advance. |
| C9 | Availability for a specific date or time. |
| C10 | Meeting points, pickup points and arrival times. |
| C11 | Whether transport is included or can be arranged. |
| C12 | Whether guides, porters or equipment are included. |
| C13 | Accommodation standard and room types for multi-day packages. |
| C14 | Meal arrangements and dietary options. |
| C15 | Cancellation, change and refund rules. |
| C16 | Payment methods and timing of charges. |
| C17 | A contact email, phone number or address. |
| C18 | A privacy notice explaining how contact-form data is used. |
| C19 | Terms and conditions of sale. |
| C20 | Accessibility information for each place. |
| C21 | Safety, health and insurance requirements. |
| C22 | The identity and licensing of third-party operators. |
| C23 | Whether Hairyblo earns a commission. |
| C24 | Student, group, family or senior discounts. |
| C25 | The duration of a day trip or entry ticket. |
| C26 | What the customer receives after paying. |
| C27 | Whether Hairyblo is a booking platform, an agent or a publisher. |
| C28 | How to complain or escalate an issue. |

### D. Content inconsistencies and quality issues

| # | Observation | Where |
|---|---|---|
| D1 | **My Kilimanjaro** is the place name, but the location is **MT KILIMANJARO**. | Culture and Heritage / Hiking |
| D2 | **Motorcross** is spelled with one “t”. | Nature and Adventure / Adrenalin Activities |
| D3 | **WINGTSUN KUNG FU** is fully capitalised while other place names are in sentence case. | Relaxation and Wellness / Health Exercises |
| D4 | **Ngare ndare canopy walk** is not capitalised consistently. | Nature and Adventure / Nature activities |
| D5 | **“We are blowing up the medias”** uses a non-standard plural. | Stats |
| D6 | **“Lace up their boots”** uses the wrong pronoun for “you”. | Hiking description |
| D7 | **“activities like.”** ends a sentence without a list. | Nature activities description |
| D8 | **Ardhi gallery** appears twice. | Museums and Galleries |
| D9 | **WINGTSUN KUNG FU** uses the **Meditation** image. | Health Exercises |
| D10 | **Oloolua nature trail** uses the **Karura** image. | Nature Walks |
| D11 | **Fort Jesus** uses **KES** for non-citizens while other parks use **USD**. | Museums and Galleries |
| D12 | **Mt Kenya** is called a “day trip” in the Outdoorer hack while the packages run for 3-6 days. | Mt Kenya |
| D13 | **My Kilimanjaro** citizen and non-citizen prices use different currencies without an exchange rate. | Hiking |
| D14 | **“Pricings”** is not standard English. | Location page |
| D15 | **“Perfect for  explorers”** contains a double space. | Museums and Galleries description |
| D16 | **“Chagga people..”** ends with two full stops. | My Kilimanjaro |
| D17 | Some tips use inconsistent spacing after colons. | Longonot, Sleeping Warrior |
| D18 | The **“Affordable Packages”** hack sometimes describes a free or minimal-fee experience, not a package. | Galleries |

### E. What works well

The platform has real strengths:

- A clear, memorable brand name and tagline.
- A strong visual identity with video, photography and yellow accents.
- A simple four-category structure that is easy to understand.
- A working hover dropdown for categories.
- Smooth scrolling navigation.
- Two atmospheric videos.
- Animated counters and reveal effects that make the homepage feel alive.
- Detailed, practical records for seven places, including prices, timings, reasons, tips and hacks.
- A contact form that is visually clear, even though it does not send.
- A mobile menu that opens and closes.
- No intrusive pop-ups, no autoplay sound and no aggressive marketing.

The content skeleton is good. The customer experience is not finished.

---

## 19. Glossary of Hairyblo-specific terms

| Term | Meaning in Hairyblo | Where it appears |
|---|---|---|
| **Hairyblo** | The platform and brand name. | Everywhere |
| **“Travel Smarter, Experience Deeper!”** | The main tagline. | Hero and contact panel |
| **“Unveiling Travel Secrets”** | The heading for the **What We Do** section. | Home page |
| **Destinations** | The four-category browsing area and the header dropdown. | Header and home page |
| **Category** | One of four travel themes: **Culture and Heritage**, **Nature and Adventure**, **Urban Exploration**, **Relaxation and Wellness**. | Home and category pages |
| **Activity** | A type of experience inside a category, such as **Hiking** or **Nightlife**. | Category pages |
| **Place entry** | A specific place inside an activity, such as **Longonot** or **Fort Jesus**. | Activity pages |
| **Highlight** | The card that represents a place inside an activity page. | Activity page |
| **Location page** | The page that shows a place's practical details. | Inner page |
| **Hack** | Informal, practical advice, often about saving money or improving the experience. | Place records |
| **Tip** | Practical advice about timing, packing, fitness or duration. | Place records |
| **Why visit** | The reasons the platform gives for visiting a place. | Place records |
| **Pricings** | The label for the price section on a location page. | Location page |
| **Entry fee** | The price a visitor pays at an attraction. | Place records |
| **Citizens** | A lower price tier, presumably for Kenyan citizens. | Price tables |
| **East Africans** | A middle price tier used only at **Fort Jesus**. | Fort Jesus |
| **Non-citizens** | A higher price tier, usually in **USD**. | Price tables |
| **Adult / Child** | Ticket types without a defined age range. | Price tables |
| **Package** | Used for a content bundle, an entry fee or a named offer; never a purchasable Hairyblo product. | Catalogue |
| **3 Day Package / 4 Day Package / 5 Day Package / 6 Day Package** | The four **Mt Kenya** price tiers. | Mt Kenya record |
| **Outdoorer** | A third-party operator mentioned in the **Hacks**. | Longonot, Sleeping Warrior, Mt Kenya, My Kilimanjaro |
| **Wildnow Foundation** | The organisation behind the social links in the contact panel. | Contact panel |
| **KES / Ksh** | Kenyan shillings. **KES** is used in price tables; **Ksh** is used in hack text. | Price tables and hacks |
| **USD** | US dollars, used for non-citizen prices at some places. | Price tables |
| **“Loading...”** | The permanent message on every category page. | Category pages |
| **See locations** | The button that would switch an activity page to its location list. | Activity page |
| **Start your adventure** | A button that only returns to the activity description. | Activity page |
| **View More** | The text on an activity card that would open the activity page. | Category pages |
| **“We are blowing up the medias”** | The heading for the statistics section. | Home page |
| **Followers / Product Design / Job Event / Brand Deals** | The four labels under the statistics counters. | Home page |
| **Get In Touch** | The header item that scrolls to the contact form. | Header |
| **Wildnow Foundation social links** | Facebook, Twitter/X, Instagram and YouTube profiles linked from the contact panel. | Contact panel |

---

## 20. Final consolidated summary

### 20.1 What Hairyblo is

Hairyblo is a Kenya-focused travel discovery and inspiration website. It presents four experience categories, ten activity types and thirty-three place entries, with practical detail for seven unique places. Its visual identity is dark, cinematic and editorial, built around two looping videos, large photographic tiles and yellow accents. Its promise is **“Travel Smarter, Experience Deeper!”**

### 20.2 What Hairyblo offers

| Offering level | What exists | What the customer can do |
|---|---|---|
| **Brand experience** | Home page with hero video, About, What We Do, Destinations, Stats and Contact | Read and scroll |
| **Categories** | Four categories | Click through to a category page |
| **Activities** | Ten activities | Not reachable; category pages show **“Loading...”** |
| **Places** | 33 entries, 32 unique | Not reachable |
| **Practical records** | 7 unique places with fees, timings, reasons, tips, hacks and directions | Not reachable; directions not displayed |
| **Named packages** | 4 **Mt Kenya** tiers | Not reachable and not bookable |
| **Third-party offers** | 4 **Outdoorer** mentions | Text only; no link or booking |
| **Contact** | A form with **Name**, **Subject**, **Message** | Does not send |
| **Accounts** | None | None |
| **Checkout and payment** | None | None |
| **Confirmation** | None | None |
| **Support** | None | None |
| **Policies** | None | None |

### 20.3 What a customer can actually do today

1. Open the home page and watch the hero video.
2. Scroll through **About**, **What We Do**, the four category tiles, **Stats** and **Contact**.
3. Use the header to scroll to a section.
4. Open the **DESTINATIONS** dropdown and choose a category.
5. See the category title, description and **“Loading...”**.
6. Fill in the contact form and press **Submit**; the page reloads and the message is lost.
7. Leave.

That is the complete set of meaningful actions available to a customer.

### 20.4 What a customer cannot do

A customer cannot:

- See the activity cards.
- Reach an activity page through the interface.
- Reach a place page through the interface.
- See the entry fees or **Mt Kenya** tiers.
- Read the tips, hacks or reasons to visit.
- See the direction note.
- Select or book a package.
- Pay.
- Receive a confirmation, ticket or voucher.
- Create an account.
- Save a place.
- Review a place.
- Contact Hairyblo successfully.
- Read terms, privacy, refund or cancellation policies.
- Get support.

### 20.5 The package answer

**Hairyblo does not currently offer a package that a customer can obtain.** The only package-like content is:

- Four **Mt Kenya** price tiers: **3 Day Package**, **4 Day Package**, **5 Day Package**, **6 Day Package**, priced from **KES 1,290 / USD 156** to **KES 2,580 / USD 312**.
- Four **Outdoorer** offers mentioned in **Hacks**, priced at **Ksh 4,000**, **Ksh 4,000**, **Ksh 15,000** and **Ksh 200,000**.
- Entry fees for **Longonot**, **Sleeping Warrior**, **Mt Kenya**, **My Kilimanjaro** and **Fort Jesus**.
- Free entry at **Nairobi contemporary art gallery** and **Ardhi gallery**.

None of these can be selected, booked or paid for on Hairyblo. The package pages are not reachable, and there is no transaction capability anywhere.

### 20.6 The intended path if the catalogue were available

1. Choose a category.
2. Browse activity cards.
3. Open an activity.
4. Press **See locations**.
5. Choose a place.
6. Read its fees, timings, tips, hacks and reasons to visit.
7. Decide whether to visit.
8. Look for a booking control.
9. Find none.
10. Arrange the visit independently with the venue or **Outdoorer**.

Steps 1-7 are designed but not reachable. Steps 8-10 are the only real option today.

### 20.7 Final assessment

Hairyblo has a coherent brand, a clear category structure and a solid content skeleton for seven places. It does not have a working catalogue, a package product, a booking process, a payment process, a confirmation process, an account system, a support channel or any customer-facing policies.

The platform should be understood and described as a **travel discovery showcase**, not as a place where a customer can obtain a package. Any documentation, marketing or partnership conversation that implies otherwise would overstate what the live platform currently does.

The most valuable next step for a customer-facing product would be to make the existing catalogue reachable and to decide whether Hairyblo is a publisher, an agent or a booking platform. That decision determines what must be built next.

---

## Appendix A — Verification log

The live site was inspected on 30 November 2026 at <https://hairyblo-v3.vercel.app/>. The checks below were performed in a desktop browser at 1440 × 900 and a mobile browser at 390 × 844.

| # | Check | Method | Result |
|---|---|---|---|
| 1 | Home page loads | Open `/` | Page loads with hero video, tagline and sections |
| 2 | Header items scroll to sections | Click each header item | **ABOUT US**, **WHAT WE DO**, **STATS**, **GET IN TOUCH** scroll correctly |
| 3 | **DESTINATIONS** dropdown | Hover the label | Four category items appear |
| 4 | Dropdown item opens category | Click **Culture and Heritage** | Navigates to the category page |
| 5 | Category page content | Wait 12 seconds | Title and description appear, then **“Loading...”** remains |
| 6 | Category pages | Test Culture and Heritage and Nature and Adventure | Both show **“Loading...”**; the same page design serves all four |
| 7 | Direct category link | Open `/activities/culture-and-heritage` | **“Loading...”** |
| 8 | Direct activity link | Open `/activities/culture-and-heritage/hiking` | Blank page; background error |
| 9 | Direct place link | Open `/activities/culture-and-heritage/hiking/longonot` | Header and **“Location:”** only |
| 10 | Unknown address | Open `/does-not-exist` | Header only; no 404 message |
| 11 | Contact form submit | Fill all fields and press **Submit** | Page reloads to `/` with `?`; fields clear; no message |
| 12 | Contact logo | Inspect the image | Image does not display |
| 13 | Social icons | Inspect hero and contact links | No visible icon; clickable areas have no size |
| 14 | Footer | Search every page | No footer displayed |
| 15 | Desktop category headings | Measure at 1440 × 900 | **Culture and Heritage** off-screen left; **Urban Exploration** above its tile |
| 16 | Desktop **What We Do** text | Measure at 1440 × 900 | Text clipped at the right edge |
| 17 | Mobile menu | Tap hamburger at 390 × 844 | Menu opens as a white panel |
| 18 | Mobile menu after selection | Tap **STATS** | Menu remains open |
| 19 | Mobile category tiles | Measure at 390 × 844 | **Culture and Heritage** and **Nature and Adventure** occupy the same position; Culture is covered |
| 20 | Catalogue counts | Count the content snapshot | 4 categories, 10 activities, 33 place entries, 32 unique |
| 21 | Detailed records | Count records with fees | 8 entries, 7 unique |
| 22 | Duplicate record | Compare titles | **Ardhi gallery** appears twice |
| 23 | Reused images | Compare image references | **WINGTSUN KUNG FU** uses **Meditation**; **Oloolua nature trail** uses **Karura** |
| 24 | Package tiers | Read the **Mt Kenya** record | Four tiers, each adding KES 430 / USD 52 |
| 25 | Third-party offers | Read the **Hacks** | Four **Outdoorer** mentions, no links |

---

## Appendix B — Catalogue completeness

| Category | Activities | Place entries | Entries with full detail | Entries with name and image only | Priced places |
|---|---|---|---|---|---|
| **Culture and Heritage** | 3 | 11 | 8 entries, 7 unique | 3 | 5 paid, 2 free |
| **Nature and Adventure** | 2 | 6 | 0 | 6 | 0 |
| **Urban Exploration** | 2 | 6 | 0 | 6 | 0 |
| **Relaxation and Wellness** | 3 | 10 | 0 | 10 | 0 |
| **Total** | **10** | **33** | **8 entries, 7 unique** | **25** | **5 paid, 2 free** |

### Detail coverage by activity

| Activity | Places | Full records | Coverage |
|---|---|---|---|
| **Hiking** | 4 | 4 | 100% |
| **Museums and Galleries** | 4 | 4 (3 unique) | 100% of entries, one duplicate |
| **Cultural Festival** | 3 | 0 | 0% |
| **Adrenalin Activities** | 3 | 0 | 0% |
| **Nature activities** | 3 | 0 | 0% |
| **Hotels And Restaurants** | 3 | 0 | 0% |
| **Nightlife** | 3 | 0 | 0% |
| **Health Exercises** | 3 | 0 | 0% |
| **Nature Walks** | 3 | 0 | 0% |
| **Relaxation Activities** | 4 | 0 | 0% |

### Price coverage

| Place | Citizen | East African | Non-citizen | Child price | Currency |
|---|---|---|---|---|---|
| **Longonot** | Yes | No | Yes | Yes | KES / USD |
| **Sleeping Warrior** | Yes | No | No | Yes | KES |
| **Mt Kenya** | Yes | No | Yes | No | KES / USD |
| **My Kilimanjaro** | Yes | No | Yes | Yes | KES / USD |
| **Nairobi contemporary art gallery** | Yes | No | Yes | Yes | KES / USD |
| **Ardhi gallery** | Yes | No | Yes | Yes | KES / USD |
| **Fort Jesus** | Yes | Yes | Yes | Yes | KES |

---

## Appendix C — Limitations of this investigation

1. **The live catalogue could not be exercised.** Every category page remained on **“Loading...”**, so the activity and place pages could not be reached through the interface. Their design and content are documented from the platform's own catalogue snapshot, not from a live walkthrough.
2. **The cause of the catalogue failure was not investigated as an engineering matter.** The document records the customer-visible result only.
3. **The activity and place pages could not be visually verified.** Their layout is described from the platform's design and content, and is labelled **“Implemented, not reachable”** wherever it appears.
4. **No booking, payment, account or confirmation journey could be tested** because none exists.
5. **Third-party offers were not verified with Outdoorer.** The prices and inclusions are quoted as Hairyblo states them. Their availability, accuracy and terms are unknown.
6. **Venue prices and opening times were not independently verified.** They are documented as the platform records them, without confirming them with the venues.
7. **The Wildnow Foundation relationship was not verified.** The social links point to Wildnow Foundation profiles; the relationship between the two organisations is not explained on Hairyblo.
8. **Only two viewport sizes were tested:** 1440 × 900 desktop and 390 × 844 mobile. Other widths, tablets, browsers and devices may behave differently.
9. **Search engine and social sharing appearance were not fully audited.** The browser tab title is **Hairyblo**, but the search description and social preview were not tested across platforms.
10. **No customer data was collected or used.** The investigation was read-only and did not submit personal information.

---

*End of document.*
