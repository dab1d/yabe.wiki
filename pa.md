# PA: Product and Presentation

Going once, going twice, yours.

## A9: Product

This artifact presents the final version of yabe², an online auction platform built with Laravel and PostgreSQL. It explains how to install and use the product, how help, input validation, accessibility and usability were handled, what changed since the prototype, and the state of every user story.

### 1. Installation

Final release: [PA](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/releases/PA) (tag `PA`), with the source code of the final version and the command to run it.

Source code: https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162 (final version: tag `PA`).

The image is stored in the group's Container Registry and is started with the production database (`db.fe.up.pt`, configured in `.env.production` inside the image):

```bash
docker login gitlab.up.pt:5050
docker run -d --name lbaw26162 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2627/lbaw26162
```

The application is available at [http://localhost:8001](http://localhost:8001).

### 2. Usage

#### 2.1. Administration Credentials

Administration URL: [http://localhost:8001/login](http://localhost:8001/login)

| Username | Password |
|----------|----------|
| `d@d.d` | `1234` |

Administrator accounts are independent: they cannot create auctions or bid (`BR.101`).

#### 2.2. User Credentials

All seeded accounts use the password `1234`.

| Type | Username | Password | What to test |
|------|----------|----------|--------------|
| basic account (auction owner with bids) | `artur@d.d` | `1234` | Auction #1 has bids, so it cannot be edited or deleted |
| basic account (auction owner without bids) | `sara@d.d` | `1234` | Create auctions and edit/delete hers (#5, #6) |
| basic account (bidder) | `adan@d.d` | `1234` | Bid on other users' auctions; highest bidder on #1 |
| second administrator | `pedro@d.d` | `1234` | User administration (search, block, create, delete) |

Visitors need no account: they can browse and search auctions and view public profiles.

The production database also holds 38 demo auctions (#13–#50) with realistic items and photos, some with a reserve or Buy Now price and some with bids; they end on 6–7 January 2027.

#### 2.3. Mailtrap

The e-mails sent by the application (password recovery, US12) are delivered to a Mailtrap sandbox inbox (`sandbox.smtp.mailtrap.io`), not to the real addresses. To read them, sign in at [https://mailtrap.io](https://mailtrap.io) and open **Email Testing → Inboxes**.

| Username | Password |
|----------|----------|
| `2006davidferreira@gmail.com` | `Yabe12345678@` |

### 3. Application Help

Help is contextual, embedded where the user needs it, instead of a separate help section:

* **Field hints** under every form input explain format and expected values (`resources/views/components/input.blade.php`, `textarea.blade.php`), e.g. "Enter a bid of at least €X." on the auction page, the date/time hint on the create-auction form, and the optional reserve/buy-now hints.
* **Contextual help buttons** (`?`) next to the bid, auto-bid, search, advanced search and auction fields open a short explanation in place (`components/contextual-help.blade.php`, a `<details>` that works with the keyboard).
* **Placeholders** show examples of the expected content (e.g. "e.g. Seiko wristwatch").
* **Contextual validation errors** appear under the field that caused them, with a message that says how to fix it (e.g. "The end date must be at least 1 minute in the future.", "Your bid must be at least the minimum bid.").
* **Static pages** explain the platform: About Us (`/about`, US29), Main Features (`/features`, US30) and Contacts (`/contacts`, US31).
* Error and success feedback is announced with `role="alert"` / `role="status"`.

### 4. Input Validation

**Client-side (frontend).** Forms use HTML5 constraints rendered by the Blade components: `required`, `type="email|number|datetime-local"`, `min`, `step`, `maxlength`, and `multiple`/`accept` for image uploads. The browser blocks submission and points at the invalid field before any request is sent.

**Server-side (backend).** Every request is validated with Laravel's `$request->validate()` (or the shared rule sets in the models) before touching the database; the rules are the source of truth, the browser checks are only a convenience.

| Scenario | Client-side | Server-side |
|----------|-------------|-------------|
| Register / login | `type="email"`, `required` | unique e-mail, `User::accountRules()` (password with at least 8 characters, including letters, numbers and symbols, and confirmation) |
| Create/edit auction | `required`, `type="number"`, `min`, `step="0.01"`, `datetime-local` | end date at least 1 minute ahead, `buy_now_price` \> `start_price`, reserve \>= start price, price range/precision |
| Place bid | `required`, `type="number"`, `min`, `step="0.01"` | amount \>= current + increment, enough credit, not the owner/admin, active auction; `b_check_bid` trigger re-checks atomically |
| Add credit | `type="number"`, `min`, `step="0.01"` | decimal with at most 2 places, between €0.01 and €9,999,999,999.99 |
| Upload image | `accept="image/jpeg,image/png,image/gif"`, `multiple` | `image` + MIME list (jpg, jpeg, png, gif, webp), max 2 MB each, max 6 per auction |
| URL parameters | — | route model binding + policies + `ensurePublic`, so tampered ids give 403/404 |

Invalid input never reaches the database: failed validation redirects back with per-field errors and the old input. This behaviour is covered by the test suite (497 passing tests, e.g. `CreateAuctionTest`, `AuctionBidTest`, `AuctionImagesTest`).

### 5. Check Accessibility and Usability

The product was reviewed against the two checklists:

* Accessibility: https://ux.sapo.pt/checklists/acessibilidade/
* Usability: https://ux.sapo.pt/checklists/usabilidade/

Reports (in `docs/`):

* [Accessibility checklist — PDF](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/docs/accessibility-checklist.pdf): all 18 checkpoints met.
* [Usability checklist — PDF](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/docs/usability-checklist.pdf): all 28 checkpoints met.

Responsive design: the layout is built with Tailwind breakpoints (one column on phones, two or three on wider screens, the category bar scrolls sideways) and was checked at 375 px and with the text at 200 %.

Key results already applied: semantic landmarks (`header/nav/main/footer`), visible focus outlines, labelled inputs, `alt` text, `aria-label` on icon-only controls, `role="alert"`/`role="status"` for feedback, colour contrast checked (brand accents exempt), and headings in order.

### 6. HTML & CSS Validation

Central page: auction details, `GET /auctions/1` (also reachable from Home).

* HTML (Nu HTML Checker, the engine of validator.w3.org/nu): [HTML validation report — PDF](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/docs/html-validation-report.pdf). 35 pages checked as a visitor, a member and an administrator, including forms with validation messages and the 403/404 pages: 0 errors and 0 warnings.
* CSS (jigsaw.w3.org/css-validator, CSS level 3 + SVG): [CSS validation report — PDF](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/docs/css-validation-report.pdf). Final `app.css` (tag `PA`): the 38 errors all come from modern CSS generated by Tailwind v4 that the validator does not support yet (35 `@property` rules, the `cqw` unit and `container-type` of container queries, `margin-trim` inside a feature query); the 41 warnings are vendor prefixes and CSS variables.

### 7. Revisions to the Project

**A2 (user stories).** Actors corrected (USs under User/Visitor/Authenticated User now match their descriptions); password recovery moved to the Visitor actor, while the authenticated user only changes the password; US37 description fixed; no separate Google sign-out (sign-out is one action); US62 (anti-sniping) and US47 (auto-bidding) added as innovations.

**A7 (OpenAPI).** Added `GET /auctions/{auction}/edit` (R206) and `PUT /auctions/{auction}` (R207) for US56, and `POST /auctions/{auction}/bids` (R301) for US41; `/users/{user}/auctions` (R205) replaced `/auctions/myAuctions` so URLs identify resources; `AuctionForm` schema shared by R204/R207. `a7_openapi.yaml` in the repository now documents every route of the product (58 operations), including password recovery and change (R109–R112, R116), account deletion (R115), avatar (R117), follow (R209–R211), reports and reviews (R213, R214), advanced search and active auctions (R215, R216), bidding history and credit (R303, R306, R307), notifications (R401, R402), the admin area (R501–R509, R513–R517), the static pages (R601–R603) and the auction status (R212), with the new M04 module; R204/R207 now send the photos as multipart.

**Product changes since the prototype.** Full-text search over weighted title/description/item-name with exact-match ranking; advanced filters (category, condition, price range, status); auction images (up to 6 per auction); avatar upload; real-time bid history and notifications over WebSockets (Laravel Reverb); anti-sniping auto-extension (US62, BR.104: a bid in the last 15 minutes adds 30 minutes); bidding and end-of-auction notifications; reviews and reports; account deletion with anonymization; blocking and unblocking of accounts; admin stop-auction with owner notification; admins edit member accounts (US20) and demote another administrator to a regular user (US25, R519; the reports they handled keep their status) and stop the auction or block the seller from a report (US61); owners switch auctions between draft and active (US58) and add or remove photos when editing; followers are notified when a followed auction is deleted (US51), and reports of a deleted auction are kept for the admins; custom 404, 403 and 500 error pages; contextual error messages in every form, including the home search (US27); the auction ended, won and ending soon notifications (US49, US50, US53) arrive in real time, and the bidding history marks the auctions the user won; notification types can be snoozed for 1 hour, 1 day or 1 week, hiding them (and the ones that arrive meanwhile) from the list and the badge until they come back or the user shows them again (US63, R403, R404, BR13); a failed background update (bid history, notifications) is shown on the page instead of only in the console; auto-bidding with a maximum bid (US47): the system bids only what is needed to lead, never above the maximum or the free credit, and an outbid auto-bid is shown as such; **Buy Now** (US64, BR14): a member buys an active auction at its Buy Now price, which closes it and charges the buyer in the same transaction; accessibility and HTML improvements from the final reports (skip link, required-field markers, fieldsets, Open Graph tags, print styles, minified JavaScript, gzip, 0 HTML validation errors).

**Known limitations.** None: every user story is implemented.

### 8. Implementation Details

#### 8.1. Libraries Used

| Library / framework | Version | Use | Example |
|---------------------|---------|-----|---------|
| [Laravel](https://laravel.com) | 12 | MVC framework: routes, controllers, Blade templates, Eloquent, policies, validation | `app/`, `routes/web.php` |
| [PostgreSQL](https://www.postgresql.org) | 17 (production), 16 (local Docker) | Relational database; triggers enforce bid rules, notifications, full-text search | `database/schema.sql` |
| [Laravel Socialite](https://laravel.com/docs/socialite) | 5.33 | Google OAuth sign-up/sign-in | `app/Http/Controllers/Auth/GoogleAuthController.php` |
| [Tailwind CSS CLI](https://tailwindcss.com) | 4 | Utility CSS compiled to `public/css/app.css` (no Vite) | `resources/css/app.css`, `npm run build` |
| [Laravel Reverb](https://laravel.com/docs/reverb) | 1.15 | WebSocket server for broadcasting new bids and notifications | `app/Events/BidPlaced.php`, `routes/channels.php` |
| [esbuild](https://esbuild.github.io) | 0.25.12 | Minifies `public/js/app.js` into `app.min.js` (development) | `package.json` (`npm run build`) |
| [Pusher JS](https://github.com/pusher/pusher-js) | 8.4 | Browser client for Reverb channels (served locally) | `public/js/pusher.min.js`, `public/js/app.js` |
| [PHPUnit](https://phpunit.de) | 11 | Automated feature tests | `tests/Feature` |
| [Laravel Pint](https://laravel.com/docs/pint) | 1 | Code style (development) | `vendor/bin/pint` |
| [Laravel Tinker](https://laravel.com/docs/artisan#tinker) | 2.10 | Debug REPL (development) | `php artisan tinker` |

#### 8.2 User Stories

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
| US01 | Sign-up | M01 | Prototype | **Dário Amaral** | 100% |
| US02 | Sign-in | M01 | Prototype | **David Soares** | 100% |
| US03 | Sign-out | M01 | Prototype | **David Gomes** | 100% |
| US04 | Account Deletion | M01 | Product | **Luís Torrão** | 100% |
| US05 | Changing Password | M01 | Product | **Dário Amaral** | 100% |
| US06 | Profile Picture Upload | M01 | Product | **David Soares** | 100% |
| US07 | Profile Picture Update | M01 | Product | **David Gomes** | 100% |
| US08 | View Profile | M01 | Prototype | **Luís Torrão** | 100% |
| US09 | Edit Profile | M01 | Prototype | **Dário Amaral** | 100% |
| US10 | Google Auth Sign-up | M01 | Innovation | **Luís Torrão** | 100% |
| US11 | Google Auth Sign-in | M01 | Innovation | **Dário Amaral** | 100% |
| US12 | Recovery Password | M01 | Product | **David Soares** | 100% |
| US13 | Search by Exact Identifier | M02 | Prototype | **Luís Torrão** | 100% |
| US14 | Full-Text Search | M02 | Prototype | **Dário Amaral** | 100% |
| US15 | Search by Multiple Attributes | M02 | Product | **David Gomes** | 100% |
| US16 | Apply Search Filters | M02 | Product | **Luís Torrão** | 100% |
| US35 | View Active Auctions | M02 | Prototype | **David Soares** | 100% |
| US36 | View User Profiles | M01 | Prototype | **David Gomes** | 100% |
| US37 | Search Auctions | M02 | Prototype | **Luís Torrão** | 100% |
| US38 | Browse Auctions by Category | M02 | Product | **David Gomes** | 100% |
| US39 | Create Auction | M02 | Prototype | **David Soares** | 100% |
| US40 | View My Auctions | M02 | Prototype | **David Gomes** | 100% |
| US42 | Follow Auction | M02 | Product | **David Gomes** | 100% |
| US43 | View Followed Auctions | M02 | Product | **Luís Torrão** | 100% |
| US56 | Edit Auction | M02 | Prototype | **David Soares** | 100% |
| US57 | Delete Auction | M02 | Prototype | **David Gomes** | 100% |
| US58 | Manage Auction Status | M02 | Product | **David Soares** | 100% |
| US41 | Bid on Auction | M03 | Prototype | **Luís Torrão** | 100% |
| US44 | View My Bidding History | M03 | Product | **Dário Amaral** | 100% |
| US45 | Add Credit to Account | M03 | Product | **David Soares** | 100% |
| US47 | Auto-Bidding / Max Bid | M03 | Innovation | **Luís Torrão** | 100% |
| US64 | Buy Now | M03 | Product | **Dário Amaral** | 100% |
| US54 | View Auction Bidding History | M03 | Product | **Dário Amaral** | 100% |
| US32 | View List of Notifications | M04 | Product | **Luís Torrão** | 100% |
| US33 | Mark Notification as Read | M04 | Product | **Dário Amaral** | 100% |
| US63 | Snooze a Notification Type | M04 | Product | **David Soares** | 100% |
| US34 | View Notifications on Profile | M04 | Product | **David Soares** | 100% |
| US46 | Report Auction | M04 | Innovation | **David Gomes** | 100% |
| US48 | Notification on New Bid | M04 | Product | **David Gomes** | 100% |
| US49 | Notification on Auction Ending | M04 | Product | **Luís Torrão** | 100% |
| US50 | Notification on Auction Ended | M04 | Product | **Dário Amaral** | 100% |
| US51 | Notification on Followed Auction Deleted | M04 | Product | **David Soares** | 100% |
| US52 | Notification on Auction Stopped | M04 | Product | **David Gomes** | 100% |
| US53 | Notification on Auction Winner | M04 | Product | **Luís Torrão** | 100% |
| US55 | Rate Seller | M04 | Product | **Dário Amaral** | 100% |
| US62 | Anti-Sniping Auto-Extension | M02 | Innovation | **Dário Amaral** | 100% |
| US17 | Search User Accounts | M05 | Product | **David Gomes** | 100% |
| US18 | View Details of a User Account | M05 | Product | **Luís Torrão** | 100% |
| US19 | Create a New User Account | M05 | Product | **Dário Amaral** | 100% |
| US20 | Edit an Existing User Account | M05 | Product | **David Soares** | 100% |
| US21 | Block a User Account | M05 | Product | **David Gomes** | 100% |
| US22 | Unblock a User Account | M05 | Product | **Luís Torrão** | 100% |
| US23 | Delete a User Account | M05 | Product | **Dário Amaral** | 100% |
| US24 | Create Admin Account | M05 | Product | **David Soares** | 100% |
| US25 | Manage Admin Permissions | M05 | Product | **David Gomes** | 100% |
| US26 | Placeholder Text in Forms | M05 | Product | **Dário Amaral** | 100% |
| US27 | Contextual Error Messages | M05 | Product | **David Soares** | 100% |
| US28 | Contextual Help | M05 | Product | **David Gomes** | 100% |
| US29 | About Us Page | M05 | Product | **Luís Torrão** | 100% |
| US30 | Main Features Page | M05 | Product | **Dário Amaral** | 100% |
| US31 | Contact Information | M05 | Product | **David Soares** | 100% |
| US59 | Manage Auctions | M05 | Product | **Luís Torrão** | 100% |
| US60 | Stop Auction | M05 | Product | **Dário Amaral** | 100% |
| US61 | Manage Auction Reports | M05 | Innovation | **David Soares** | 100% |

Modules: M01 Authentication and Individual Profile; M02 Auctions; M03 Bids and Balance; M04 Reviews, Reports and Notifications; M05 User Administration and Static Pages.

---

## A10: Presentation

> This artifact corresponds to the presentation of the product.

### 1. Product presentation

**yabe²** ("Going once, going twice, yours.") is an online auction platform where anyone can sell an item and anyone can bid on it. Visitors browse the active auctions by category or find them with full-text search (keywords, exact title or the `#ID` reference code) and advanced filters (category, condition, price range, status), and open each auction to see its photos, item details, current price, time left, bidding history and the seller's profile and reviews. Registered members add credit to their account and use it to bid: the credit of the leading bid is reserved, so every bid is backed by real funds and is released as soon as someone outbids it.

What sets yabe² apart is how it handles the end of an auction. Members can set an **auto-bid** with a maximum, and the system bids only what is needed to keep them in the lead; a bid in the last 15 minutes **extends the auction by 30 minutes** (anti-sniping), so nobody wins by bidding at the last second; and auctions with a **Buy Now** price can be bought on the spot. Bids, the bidding history and notifications (new bid, auction ending soon, ended, won, stopped, followed auction removed) arrive **in real time** over WebSockets, and each notification type can be snoozed. Sellers manage their auctions (drafts, photos, edits until the first bid), members follow the auctions they care about and review an auction they bid on once it ends, while **administrators** moderate the platform: they handle reports, stop auctions, block, edit or delete accounts and manage other administrators. yabe² is built with Laravel 12 and PostgreSQL 17.

**Product URL:** the final version (tag `PA`) is the image `gitlab.up.pt:5050/lbaw/lbaw2627/lbaw26162` in the group's GitLab Container Registry, connected to the production database (`db.fe.up.pt`):

```bash
docker login gitlab.up.pt:5050
docker run -d --name lbaw26162 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2627/lbaw26162
```

The application is then available at [http://localhost:8001](http://localhost:8001).

![Home page with the category bar, the auction search (simple and advanced) and the active auctions](uploads/a10-home.png)

![Auction details showing item information, bidding, auto-bid and bidding history](uploads/a10-auction-details.png)

### 2. Video presentation

TODO: screenshot of the video and link to the 2-minute video uploaded to Moodle.

---

## Revision history

Changes made to the first submission:

1. A9 filled with product presentation, installation/usage, help, validation, revisions and implementation details (55 user stories with modules, owners and state).
2. A10 presentation to be completed.

Revision - 21/12/2026

1. A9: added the goal of the artifact; updated the state of US20, US49, US51, US58, US59 and US61 (100%); section 7 updated with the new product changes, the complete A7 (OpenAPI) and the remaining limitations; section 6 links the CSS validation report.
2. Group information: date updated, editor identified and David Gomes' student number corrected.
3. A9: anti-sniping follows BR.104 (a bid in the last 15 minutes adds 30 minutes); passwords need at least 8 characters with letters, numbers and symbols (section 4); US25 and US47 at 100%, no known limitations left; admin demotion (US25, R519) added to the product changes and to the EBD as BR12; US63 (snooze a notification type, FR.073) added to A2, the EBD (BR13), A7 (R403, R404) and section 8.2; test count and PostgreSQL version updated.
4. A9: final release and tag `PA` linked; Mailtrap credentials (2.3); demo auctions; contextual help buttons; HTML validation, accessibility and usability reports in `docs/` (0 HTML errors, 18/18 and 28/28 checkpoints); responsive design; esbuild added to the libraries; US64 (Buy Now) added to A2 and section 8.2; US12 owner corrected. A10: product presentation, command to run the image and screenshots.

---

GROUP1602, 21/12/2026

* Luís Torrão, up202406471@up.pt
* David Soares, up202406798@up.pt (Editor)
* David Gomes, up202409403@up.pt
* Dário Amaral, up202405681@up.pt