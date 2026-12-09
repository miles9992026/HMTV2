# HappyMiles Tours — Comprehensive Codebase Audit & Asset Verification Report

**Project:** HappyMiles Tours Web Application  
**Directory:** `c:\Users\AKSHARA\OneDrive\Desktop\Bharath`  
**Date of Audit:** November 2026  
**Auditor:** Automated Engineering & Quality Assurance  

---

## 1. Executive Summary

This audit assesses the state of implementation for **HappyMiles Tours**, verifying whether digital assets, promotional tour posters, destination photographs, pricing engines, day-wise itineraries, batch dates, and URL routing rules are genuinely implemented or missing/hardcoded.

### Key Audit Findings:
1. **Installed Packages & Dependencies:** All 156 Python packages defined in `requirements.txt` (FastAPI, SQLAlchemy, Uvicorn, Pillow, OpenCV, etc.) are fully installed and operational.
2. **Images & Visual Assets:**
   - **Zero Raw Scenic Photographs:** There are no clean, plain, unedited landscape photographs for any destination.
   - **Promotional Posters / Flyers:** All images associated with destinations in `PLACES/` and `static/images/places/` are promotional Canva/flyer posters containing embedded typography (exact prices, duration badges, day/night counts, telephone numbers, and itineraries) or cropped sections of those posters.
   - **Customer Photos:** All 5 photos in `Happy Costomers/` (`HC1`–`HC5`) are genuine, candid traveler photos without promotional text.
   - **Payment QR Asset:** `Payment Scanner.jpeg` contains the official Kotak 811 UPI QR Code for Miryala Bharath (`...1338@kotakbank`).
3. **Tour Packages, Pricing & Itinerary Implementation:**
   - **Database & Backend:** 6 distinct tour packages are fully seeded in SQLite (`happymiles.db`) via `app/seed_data.py`. Each package has distinct duration strings, unit prices, advance amounts, day-wise itineraries (3 to 6 days), and specific inclusions/exclusions.
   - **Batch Departure Dates:** **Missing** across all packages. Only seasonal strings (e.g., *"September to May"*) or generic badges (e.g., *"Every Thursday Departure"*) exist. No calendar batch dates are implemented.
   - **City-Specific Tiered Pricing:** Missing from the database schema. The original posters advertise location-based discounts (e.g., Coorg from Bengaluru: ₹5,999 vs. Hyderabad: ₹6,999; Gokarna from Hubli: ₹4,499 vs. Hyderabad: ₹5,499; Ooty from Bengaluru: ₹6,699 vs. Hyderabad: ₹7,499). The database only stores a single flat integer `price`.
   - **Hardcoded Booking Modal Fallback:** The initial static HTML markup in `static/index.html`, `static/packages.html`, and `static/package-detail.html` hardcodes a single default price of **₹6,999** and **₹2,100 advance**. While JavaScript updates this dynamically when an API call succeeds, any API failure or offline load leaves the user viewing ₹6,999 / ₹2,100 regardless of the selected package.
4. **Routing, Broken Links & Placeholders:**
   - **Sub-Route Direct Access Failures:** Routes such as `/packages` fail if served via a static web server (e.g., VS Code Live Server) because no static rewrite rules exist.
   - **Missing `/destinations` Route:** The route `/destinations` does not exist in `main.py` and returns a 404 error.
   - **Stat Counter Placeholders:** Counters in `static/index.html` are hardcoded to `0+` in raw HTML, displaying `0+` if JavaScript is disabled or slow to execute.
   - **Exposed Admin Portal:** `/admin` is directly linked in the mobile menu and global footer with default credentials (`admin` / `happymiles2026`) in source code.
   - **Dual Booking Funnel Collision:** Two external Google Form links are duplicated across 12+ locations, competing directly with the native on-site UPI payment verification checkout.

---

## 2. Complete Asset & Image Audit Table

| Image Path / URL | File Type | Dimensions | Alt Text in Code | Contains Tour Package Text / Pricing? | Audit Evidence & Embedded Text Details |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PLACES/COORG & CHIKMAGALUR.jpeg` | Source Poster (JPEG) | `1080 × 1350` | N/A (Root Asset) | **Yes (Full Flyer)** | Contains logo, *"Coorg & Chikmagalur"*, *"3 DAYS · 2 NIGHTS"*, *"9 PLACES COVERED"*, *"WITH TRAIN TICKETS ₹6,999"*, *"FROM BENGALURU ₹5,999"*, inclusions, phone `+91 93819 36910`, `@happymilestours_`. |
| `PLACES/ARAKU VALLEY, VANJANGI & LAMBASINGI.jpeg` | Source Poster (JPEG) | `1080 × 1350` | N/A (Root Asset) | **Yes (Full Flyer)** | Contains *"EVERY THURSDAY Departures"*, *"3 NIGHTS / 4 DAYS"*, strike-through price *"~~₹7,999~~ ₹6,999"*, spots list, inclusions/exclusions, phone `8074016910`. |
| `PLACES/GOKARNA, DANDELI & MURUDESHWAR.jpeg` | Source Poster (JPEG) | `1080 × 1350` | N/A (Root Asset) | **Yes (Full Flyer)** | Contains *"SPECIAL OFFER ~~₹6,000~~ ₹5,499"*, *"3 DAYS · 2 NIGHTS"*, *"Departing from Hubli ₹4,499"*, inclusions list, phone `+91 93819 36910`. |
| `PLACES/KERELA.jpeg` | Source Poster (JPEG) | `900 × 1280` | N/A (Root Asset) | **Yes (Full Flyer)** | Contains *"5 DAYS & 4 NIGHTS"*, *"Alleppey"*, *"Thekkady"*, *"Munnar"*, inclusions, price *"₹14,999 (Save ₹2,000 from ~~₹16,999~~)"*, phone `8074016910`. |
| `PLACES/OOTY & COONOOR.jpeg` | Source Poster (JPEG) | `1080 × 1350` | N/A (Root Asset) | **Yes (Full Flyer)** | Contains *"2 NIGHTS / 3 DAYS"*, *"100% FREE TOY TRAIN RIDE"*, *"FROM BENGALURU ₹6,699"*, *"FROM HYDERABAD ₹7,499"*, *"Pay ₹1,500 advance"*, phone `9381936910`. |
| `PLACES/SHIMLA & MANALI.jpeg` | Source Poster (JPEG) | `941 × 1600` | N/A (Root Asset) | **Yes (Full Flyer)** | Contains *"5 Nights / 6 Days"*, *"Shimla 1N, Manali 3N"*, inclusions/exclusions, price *"ONLY ~~₹13,999~~ ₹10,999"*, phone `8074016910`. |
| `static/images/places/coorg-chikmagalur/coorg-chikmagalur-poster.webp` (and `-900w`, `-400w`) | Web Card / Poster | `1080 × 1350` | `"Coorg and Chikmagalur coffee hills"` | **Yes (Full Flyer)** | Converted WebP derivative of `COORG & CHIKMAGALUR.jpeg`. Displayed in homepage bento grid and package cards. |
| `static/images/places/coorg-chikmagalur/coorg-mountain-ridge.webp` | Hero Banner (WebP) | `1080 × 540` | Used in CSS `background-image` | **Yes (Cropped Flyer)** | Top horizontal crop of the Coorg poster. Explicitly includes embedded text: *"TURNING MILES INTO MEMORIES"*, *"Coorg & Chikmagalur"*, *"3 DAYS · 2 NIGHTS"*, *"9 PLACES COVERED"*. |
| `static/images/places/araku-vanjangi-lambasingi/araku-vanjangi-poster.webp` (and `-900w`, `-400w`) | Web Card / Poster | `1080 × 1350` | `"Vanjangi cloud sea sunrise and Lambasingi mist"` | **Yes (Full Flyer)** | Converted WebP derivative of the Araku poster flyer with embedded prices and phone numbers. |
| `static/images/places/araku-vanjangi-lambasingi/araku-tea-gardens.webp` | Detail Banner (WebP) | `1080 × 364` | Used in CSS `background-image` | **Yes (Cropped Graphic)** | Graphic crop from the Araku poster showing *"INCLUSIONS"* and *"NOT INCLUDED"* bullet points over dark card containers. |
| `static/images/places/gokarna-dandeli-murudeshwar/gokarna-dandeli-poster.webp` (and `-900w`, `-400w`) | Web Card / Poster | `1080 × 1350` | `"Gokarna beaches and Dandeli river rafting"` | **Yes (Full Flyer)** | Converted WebP derivative of the Gokarna poster. |
| `static/images/places/gokarna-dandeli-murudeshwar/murudeshwar-coastal-cliff.webp` | Hero Banner (WebP) | `1080 × 499` | Used in CSS `background-image` | **Yes (Cropped Flyer)** | Top crop of Gokarna poster showing the Lord Shiva statue with embedded text: *"SPECIAL OFFER ₹5,499"*, *"3 DAYS · 2 NIGHTS"*. |
| `static/images/places/kerala/kerala-poster.webp` (and `-900w`, `-400w`) | Web Card / Poster | `900 × 1280` | `"Kerala backwaters and Munnar tea hills"` | **Yes (Full Flyer)** | Converted WebP derivative of Kerala flyer. |
| `static/images/places/kerala/alleppey-houseboat.webp` | Hero Banner (WebP) | `261 × 332` | Used in CSS & dynamic gallery | **Yes (Cropped Card)** | Cropped card from Kerala poster with embedded overlay text: *"Alleppey BACKWATERS & HOUSEBOATS"*. |
| `static/images/places/kerala/munnar-tea-hills.webp` | Gallery Card (WebP) | `261 × 332` | Dynamic `${pkg.name}` | **Yes (Cropped Card)** | Cropped card from Kerala poster with embedded text: *"Munnar TEA GARDENS & HILLS"*. |
| `static/images/places/kerala/thekkady-wildlife.webp` | Gallery Card (WebP) | `261 × 332` | Dynamic `${pkg.name}` | **Yes (Cropped Card)** | Cropped card from Kerala poster with embedded text: *"Thekkady WILDLIFE & PERIYAR"*. |
| `static/images/places/ooty-coonoor/ooty-coonoor-poster.webp` (and `-900w`, `-400w`) | Web Card / Poster | `1080 × 1350` | Dynamic `${p.name}` | **Yes (Full Flyer)** | Converted WebP derivative of Ooty poster. |
| `static/images/places/ooty-coonoor/ooty-pine-hills.webp` | Hero Banner (WebP) | `1080 × 459` | Used in CSS `background-image` | **Yes (Cropped Flyer)** | Crop of Ooty flyer showing *"EXPLORE THE OOTY & COONOOR"*, *"100% FREE TOY TRAIN RIDE"*. |
| `static/images/places/shimla-manali/shimla-manali-poster.webp` (and `-900w`, `-400w`) | Web Card / Poster | `941 × 1600` | `"Shimla, Manali and Kasol Himalayan snow peaks"` | **Yes (Full Flyer)** | Converted WebP derivative of Shimla & Manali flyer. |
| `static/images/places/shimla-manali/manali-temple-peaks.webp` | Hero Banner (WebP) | `202 × 320` | Dynamic `${pkg.name}` | **Yes (Cropped Card)** | Crop from Shimla flyer with embedded label *"Manali"*. |
| `static/images/places/shimla-manali/shimla-ridge.webp` | Gallery Card (WebP) | `202 × 320` | Dynamic `${pkg.name}` | **Yes (Cropped Card)** | Crop from Shimla flyer with embedded label *"Shimla"*. |
| `static/images/places/shimla-manali/kasol-valley.webp` | Gallery Card (WebP) | `202 × 320` | Dynamic `${pkg.name}` | **Yes (Cropped Card)** | Crop from Shimla flyer with embedded label *"Kasol"*. |
| `static/images/places/shimla-manali/manikaran-springs.webp` | Gallery Card (WebP) | `202 × 320` | Dynamic `${pkg.name}` | **Yes (Cropped Card)** | Crop from Shimla flyer with embedded label *"Manikaran"*. |
| `Happy Costomers/HC1.jpeg` / `coorg-bylakuppe-monastery.webp` | Traveler Photo | `1280 × 720` | `"Happy travelers with Buddhist monk at Bylakuppe Monastery, Coorg"` | **No (Plain Photo)** | Authentic traveler group photograph with a monk. No promotional text. |
| `Happy Costomers/HC2.jpeg` / `chikmagalur-coffee-trail-trek.webp` | Traveler Photo | `900 × 1600` | `"Trekking through misty coffee plantation trail in Chikmagalur"` | **No (Plain Photo)** | Authentic vertical traveler trekking photograph in coffee estate. No promotional text. |
| `Happy Costomers/HC3.jpeg` / `coorg-viewpoint-rockfall.webp` | Traveler Photo | `1280 × 720` | `"HappyMiles group at scenic waterfall rock viewpoint in Coorg"` | **No (Plain Photo)** | Authentic group travel photo at rocky viewpoint. No promotional text. |
| `Happy Costomers/HC4.jpeg` / `maddur-highway-journey-stop.webp` | Traveler Photo | `1600 × 803` | `"Breakfast stop at Maddur Tiffany"` | **No (Plain Photo)** | Authentic group photo outside restaurant on the highway. No promotional text. |
| `Happy Costomers/HC5.jpeg` / `travelers-welcome-departure.webp` | Traveler Photo | `1600 × 900` | `"Group selfie getting ready for weekend tour"` | **No (Plain Photo)** | Authentic group departure selfie. No promotional text. |
| `Payment Scanner.jpeg` / `kotak-upi-qr.webp` | QR Asset | `636 × 1386` | `"Kotak 811 UPI QR Scanner"` | **No (QR Asset)** | Official Kotak 811 UPI QR code for Miryala Bharath (`...1338@kotakbank`). |

---

## 3. Tour Packages, Pricing & Itinerary Detailed Audit

### 3.1 Individual Packages Breakdown

| Package Name & Slug | Duration | Base Price | Advance Deposit | Day-Wise Itinerary Included? | Inclusions & Exclusions | Batch Departure Dates | City Pickup Pricing Tier |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Coorg & Chikmagalur Coffee Hills** (`coorg-chikmagalur`) | 3 Days · 2 Nights | ₹6,999 (was ₹7,999) | ₹2,100 | **Yes (3 Days):** Day 1: Namdroling Golden Temple; Day 2: Mullayanagiri Peak & Coffee Walk; Day 3: Abbey Falls & Dubare Elephants. | **Included:** 6 Inclusions, 4 Exclusions | **Missing:** No calendar departure dates. Only seasonal note *"Sep to May"*. | **Missing in DB:** Flyer advertises Bengaluru pickup at ₹5,999 vs. ₹6,999 with train from Hyderabad. DB only stores ₹6,999. |
| **Araku Valley, Vanjangi & Lambasingi + Vizag** (`araku-vanjangi-lambasingi`) | 4 Days · 3 Nights | ₹6,999 (was ₹7,999) | ₹2,100 | **Yes (4 Days):** Day 1: Train from Hyderabad; Day 2: Borra Caves & Lambasingi camp; Day 3: Vanjangi Cloud Sunrise & RK Beach; Day 4: Rushikonda Beach & Return. | **Included:** 5 Inclusions, 4 Exclusions | **Missing:** Badge says *"Every Thursday Departure"*, but no specific calendar dates are selectable. | **N/A:** Single departure point (Hyderabad). |
| **Gokarna, Dandeli & Murudeshwar** (`gokarna-dandeli-murudeshwar`) | 3 Days · 2 Nights | ₹5,499 (was ₹6,000) | ₹1,650 | **Yes (3 Days):** Day 1: Dandeli River Rafting & Camp; Day 2: Vibhuti Falls, Honnavar Mangroves & Murudeshwar Shiva; Day 3: Gokarna Beach Trek & Mirjan Fort. | **Included:** 7 Inclusions, 3 Exclusions | **Missing:** No calendar dates. | **Missing in DB:** Flyer advertises Hubli pickup at ₹4,499 vs. ₹5,499 from Hyd/Blr/Vja. DB only stores ₹5,499. |
| **Kerala — God's Own Country** (`kerala`) | 5 Days · 4 Nights | ₹14,999 (was ₹16,999) | ₹4,500 | **Yes (5 Days):** Day 1: Kochi to Munnar; Day 2: Munnar Tea Hills; Day 3: Thekkady Wildlife & Spices; Day 4: Alleppey Houseboat Cruise; Day 5: Fort Kochi & Return. | **Included:** 6 Inclusions, 4 Exclusions | **Missing:** No calendar dates. | **N/A:** Pickup from Kochi. |
| **Ooty & Coonoor Backpacking Trip** (`ooty-coonoor`) | 3 Days · 2 Nights | ₹7,499 (was ₹8,499) | ₹1,500 | **Yes (3 Days):** Day 1: Bandipur Safari Route & Ooty Pine Forest; Day 2: Free Nilgiri Toy Train & Coonoor Dolphin's Nose; Day 3: Botanical Gardens & Mysore Palace. | **Included:** 6 Inclusions, 4 Exclusions | **Missing:** No calendar dates. | **Missing in DB:** Flyer advertises Bengaluru pickup at ₹6,699 vs. ₹7,499 from Hyd/Vja. DB only stores ₹7,499. |
| **Himachal: Shimla & Manali with Kasol & Manikaran** (`shimla-manali`) | 6 Days · 5 Nights | ₹10,999 (was ₹13,999) | ₹3,300 | **Yes (6 Days):** Day 1: Delhi Volvo bus; Day 2: Shimla Ridge & Kufri; Day 3: Kullu Valley & Manali; Day 4: Solang Valley Snow Point; Day 5: Kasol & Manikaran Hot Springs; Day 6: Delhi. | **Included:** 6 Inclusions, 5 Exclusions | **Missing:** No calendar dates. | **N/A:** Delhi pickup. |

### 3.2 The Booking Modal Fallback Pricing Issue

- **Hardcoded Markup:** In `static/index.html` (lines 713, 718, 768, 772, 791), `static/packages.html` (lines 157, 202, 218), and `static/package-detail.html` (lines 305, 345, 357), default text values are hardcoded in raw HTML:
  ```html
  <div class="payment-option-amount" id="display-advance-amt">₹2,100</div>
  <div class="payment-option-amount" id="display-full-amt">₹6,999</div>
  <strong id="summary-total-amt">₹6,999</strong>
  <strong id="summary-due-now">₹2,100</strong>
  <div id="pay-sheet-amount">₹2,100</div>
  ```
- **How It Works:** When a user clicks "Book Seat", `openBookingModal(slug)` fetches `/api/packages/${slug}` and invokes `updatePriceSummary()`, which overwrites these values with the package's actual price.
- **The Defect:** If the API fetch fails (due to network delay, CORS restriction, or server disconnection), or if the site is viewed on a static file server, the modal never receives package data and permanently displays **₹6,999 / ₹2,100**, misleading the user on trips priced at ₹5,499 (Gokarna), ₹7,499 (Ooty), ₹10,999 (Shimla), or ₹14,999 (Kerala).

---

## 4. Routing, Placeholders, and Broken Flow Analysis

### 4.1 Sub-Route Access Errors (`/packages`, `/packages/{slug}`)
- **FastAPI Environment:** Working as designed when executed with `python -m uvicorn main:app`.
- **Static Hosting / Live Server Environment:** When opening the site via static web servers (e.g. VS Code Live Server on `http://127.0.0.1:5500`), clicking `/packages` or navigating to `/packages/coorg-chikmagalur` returns a `404 Not Found` or `403 Access Error`. This is because there is no directory named `packages/` or file named `packages` in the static root, and standard static servers do not rewrite extensionless URLs to `packages.html`.
- **Missing `/destinations` Route:** Direct access to `/destinations` produces an unhandled 404 error because no backend handler exists for it in `main.py`.

### 4.2 Hardcoded `0+` Stat Counters
- In `static/index.html` (lines 204–218):
  - `data-target="1200">0</span>+`
  - `data-target="85">0</span>+`
  - `data-target="12">0</span>+`
  - `data-target="5">0</span>.0★`
- If JavaScript fails to load or before the IntersectionObserver triggers on scroll, visitors see `0+ Happy Travelers`, `0+ Trips Completed`, `0+ Destinations Covered`, and `0.0★ Google Rating`.

### 4.3 Dual Booking Funnel & Duplicate Google Forms
- The application contains an interactive checkout modal with Kotak UPI QR code, advance deposit calculation, and UTR submission to SQLite and WhatsApp.
- Simultaneously, links to two external Google Forms are duplicated across 12+ locations:
  1. **Enquiry Form (`https://forms.gle/8dFCPRhFAX5Rzg3W7`):** Desktop Navbar, Mobile Menu, Hero CTA, Pre-footer Banner, Footer Quick Links, Package Detail Sticky Bar, Contact Page Card.
  2. **Booking Form (`https://forms.gle/r97LBQdCx39JAZfQ6`):** Mobile Menu, Footer Quick Links, Package Detail Page, and inside the Interactive Booking Modal header.
- This creates severe funnel friction: users attempting to complete a booking on-site are prompted with external Google Form links, risking checkout abandonment.

### 4.4 Exposed Admin Portal Route & Default Credentials
- **Public Visibility:** The administrative dashboard is linked directly in `static/index.html`:
  - Line 121 (Mobile Drawer): `<a href="/admin" class="mobile-nav-link">Admin Portal 🔒</a>`
  - Line 595 (Global Footer): `<a href="/admin" class="footer-link">Admin Portal 🔒</a>`
- **Default Credentials:** In `main.py` (lines 26–27), fallback administrative credentials are hardcoded as `admin` / `happymiles2026`.

---

## 5. Master Findings & Actionable Audit Table

| Item / Feature | Status | Exact File / Route / Evidence | What Needs to Be Collected from the Client |
| :--- | :--- | :--- | :--- |
| **Scenic Landscape Images (No Text)** | **Missing** | `PLACES/*.jpeg`, `static/images/places/**/*.webp` | **High-resolution scenic landscape photographs** of Coorg, Chikmagalur, Araku, Vanjangi, Lambasingi, Gokarna, Murudeshwar, Alleppey, Munnar, Ooty, and Manali without promotional text overlays, prices, or phone numbers. |
| **Promotional Tour Posters / Flyers** | **Included** | `PLACES/*.jpeg`, `static/images/places/**/*-poster.webp` | None; client has already provided full-resolution promotional flyers for all 6 tour packages. |
| **Customer Experience Photos** | **Included** | `Happy Costomers/HC1.jpeg`–`HC5.jpeg`, `static/images/happy-customers/*.webp` | Additional customer group photos if they want to expand beyond the existing 5 Coorg/Chikmagalur trip photos. |
| **Payment UPI QR Asset** | **Included** | `Payment Scanner.jpeg`, `static/images/payment/kotak-upi-qr.webp` | Confirmation whether Kotak 811 UPI ID `7661981338@kotakbank` and account holder Miryala Bharath remain active for customer collections. |
| **Tour Package Details & Day-Wise Itineraries** | **Included** | `app/seed_data.py` (lines 5–477), `data/happymiles.db`, `static/package-detail.html` | Client confirmation on day-by-day itinerary wording and stay categories for each destination. |
| **Batch Departure Dates Calendar** | **Missing** | `app/models.py`, `app/seed_data.py` (no calendar date field) | **Exact upcoming batch departure dates** (e.g., weekend dates or specific monthly batches for each package) so travelers can select real calendar slots instead of generic text. |
| **City-Specific Tiered Pricing (Bengaluru / Hubli)** | **Partially Included / Hardcoded** | Visible on posters (`COORG & CHIKMAGALUR.jpeg`: ₹5,999 Bengaluru; `GOKARNA...jpeg`: ₹4,499 Hubli; `OOTY...jpeg`: ₹6,699 Bengaluru), but missing from DB schema in `app/models.py` | Confirmation of pickup-specific pricing structures and whether a pickup point price modifier should be added to the database schema. |
| **Booking Modal Pricing Logic** | **Partially Included / Hardcoded** | Initial fallback HTML hardcoded to ₹6,999 / ₹2,100 in `static/index.html:713`, `static/packages.html:157`, `static/package-detail.html:305` | N/A (Internal code fix: set default display to empty loader state until package data resolves). |
| **Route `/destinations`** | **Missing** | Missing in `main.py` and `static/`; direct navigation produces 404 | Decision whether `/destinations` should be created as a separate destination guide page or permanently redirected to `/packages`. |
| **SPA Sub-Route Rewriting (`/packages`)** | **Partially Included / Hardcoded** | `main.py` lines 358–365 handles it via FastAPI, but static hosting lacks fallback rules (e.g., `_redirects` or `nginx.conf`) | Confirmation of deployment environment (Docker/FastAPI container vs. static host like Vercel/Netlify/S3) to supply appropriate rewrite configurations. |
| **Stat Counters Baseline (`0+`)** | **Partially Included / Hardcoded** | `static/index.html` lines 205, 209, 213, 217 (`<span class="counter-val" data-target="...">0</span>+`) | Client approval to set reasonable default fallback figures (e.g., `1,200+`, `85+`, `12+`, `5.0★`) in raw HTML so no-JS or slow loads never display `0+`. |
| **Dual Booking Funnel & Duplicate Google Forms** | **Partially Included / Hardcoded** | Hardcoded external links in `static/index.html:85,117,118,162,590,591,688`, `static/package-detail.html:238`, `static/contact.html` | **Clarification on booking workflow:** Confirm whether the client prefers travelers to use the native on-site UPI checkout, or if they prefer to retire the Google Form links from the primary modal to prevent funnel abandonment. |
| **Exposed Admin Portal Route & Credentials** | **Partially Included / Hardcoded** | Public links in `static/index.html:121,595`; default credentials in `main.py:26–27` (`admin` / `happymiles2026`) | **Production Admin credentials** (`ADMIN_USER` and secure `ADMIN_PASS`) to configure in production `.env`, plus approval to remove the `/admin` link from the public footer and mobile navigation. |
