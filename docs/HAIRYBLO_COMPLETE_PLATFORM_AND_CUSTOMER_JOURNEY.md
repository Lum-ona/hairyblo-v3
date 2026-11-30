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

<!-- APPEND -->
