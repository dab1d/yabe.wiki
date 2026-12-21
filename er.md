---
title: ER - Requirements Specification
---
# ER: Requirements Specification Component

Going once, going twice, yours.

## A1: yabe²

## Goals, Business Context and Environment:

* **Goals:** Develop an interactive, secure, and scalable online auction web platform, with real-time updates, strict bid integrity, and automated closing for each transaction.
* **Business Context:** E-commerce market based on dynamic pricing (auctions for collectibles, rarities, and second-hand items), monetized through sales commissions and featured listing fees.
* **Environment:** Responsive web application accessible across multiple devices, with WebSocket communication for instant bid updates, integration with secure payment _gateways_, and GDPR compliance.

## Motivation

* **Transparency and Trust:** Eliminate the risk of fraud and the price uncertainty typical of standard classifieds through formal rules and an auditable bidding history.
* **Dynamic Experience:** Bring the adrenaline and speed of in-person auctions to the digital channel with reactive countdowns.
* **Liquidity:** Enable the rapid liquidation of items at their true market value, without the friction of prolonged manual negotiations.

## Main Features

* **User Authentication:** Secure standard sign-up and sign-in processes, complemented by seamless OAuth integration (e.g., Google account login) for quick access.
* **Platform & User Management:** Dedicated administrative dashboards to create, edit, block, or delete user accounts, alongside tools to resolve reports and moderate or stop irregular auctions.
* **Advanced Search Capabilities:** A robust search engine supporting full-text search, exact identifier lookups, faceted browsing, and complex filtering using multiple combined attributes (category, price range, status).
* **Core Auction Mechanics:** Complete lifecycle management for auctions, featuring real-time dynamic bidding, automated transaction closing and anti-sniping auto-extensions to guarantee fair competition.

## User Profiles

The system organizes its users into groups, each with a distinct set of permissions.

* **Visitors / Non-authenticated users:** People that can browse active auctions, search for items, and view public profiles, but cannot participate in bidding.
* **Authenticated Users:** These users are able to manage their accounts, deposit funds, set up new auctions, place bids on active listings and receive notifications about the auctions they are in.
* **Administrators:** They that oversee platform moderation by managing user accounts and monitoring or intervening in active auctions when necessary.

---

## A2: Actors and User stories

This artifact contains the specification of the actors and their user stories, serving as agile documentation of the project’s requirements.

### 1. Actors

![image.png](uploads/067b8174a95794883a3bac99642128a3/image.png){width="891" height="600"}

Figure 1: Yabe² actors.

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>

**User**
</td>
<td>Base actor representing anyone interacting with the platform. Has access to public information, can browse active auctions, search for items, and view public profiles.</td>
</tr>
<tr>
<td>

**Visitor**
</td>
<td>Unauthenticated user who can register (sign-up) for a new account or sign in to the system.</td>
</tr>
<tr>
<td>

**Authenticated User**
</td>
<td>Registered user who can create auctions, bid on items, follow auctions, manage their account balance, and receive real-time notifications.</td>
</tr>
<tr>
<td>

**Bidder**
</td>
<td>An Authenticated User who is actively participating in an auction by placing bids. They can view detailed bidding histories and rate sellers.</td>
</tr>
<tr>
<td>

**Auction Owner**
</td>
<td>An Authenticated User who has listed an item for sale. They can manage the status of their auctions, and edit or delete them (if no bids exist).</td>
</tr>
<tr>
<td>

**Admin**
</td>
<td>Independent account responsible for platform moderation, overseeing all auctions, handling user reports, and suspending irregular activities.</td>
</tr>
<tr>
<td>

**Google Auth API**
</td>
<td>Google authentication service that can be used to register or authenticate into the system.</td>
</tr>
</table>

Table 1: Yabe² actors description.

### 2. User Stories

User stories organized by actor.

For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description

#### 2.1. Actor 1: User (Non-Authenticated)

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US13 | Search for Auctions by Exact Identifier (FR.031) | Prototype | Luís Torrão | As a Non Authenticated User, I want to search for an auction by an exact identifier (e.g. title or reference code) so that I can go straight to a specific item. |
| US14 | Full-Text Search Across Auctions (FR.032) | Prototype | Dário Amaral | As a Non Authenticated User, I want to run a full-text search over auction titles and descriptions so that I can find items matching my interests even without an exact term. |
| US35 | View Active Auctions (FR.101) | Prototype | David Soares | As a Non Authenticated User, I want to view the list of active ongoing auctions, so that I can explore available items on the platform. |
| US36 | View User Profiles (FR.102) | Prototype | David Gomes | As a Non Authenticated User, I want to view the public profile of other users, so that I can check their reputation and sales history. |
| US37 | Search Auctions (FR.104) | Prototype | Luís Torrão | As a Non Authenticated User, I want to search for auctions by keywords, so that I can quickly find items I am interested in. |
| US15 | Search Auctions by Multiple Attributes (FR.033) | Product | David Gomes | As a Non Authenticated User, I want to combine several attributes (category, price range, condition, status) in a single search so that I can narrow results precisely |
| US16 | Apply Search Filters (FR.034) | Product | Luís Torrão | As a Non Authenticated User, I want to apply filters to my search results (category, price range, auction status) so that I only see relevant auctions. |
| US26 | See Placeholder Text in Forms (FR.051) | Product | Dário Amaral | As a Non Authenticated User, I want form inputs to show placeholder text so that I understand what kind of information is expected before I type it. |
| US27 | Receive Contextual Error Messages (FR.052) | Product | David Soares | As a Non Authenticated User, I want to receive a clear, contextual error message when I make a mistake in a form so that I understand what went wrong and how to fix it. |
| US28 | Access Contextual Help (FR.053) | Product | David Gomes | As a Non Authenticated User, I want to access contextual help while filling in a form or using a feature so that I can understand how to use it without leaving the page. |
| US29 | View About Us Page (FR.061) | Product | Luís Torrão | As a Non Authenticated User, I want to view an "About Us" page so that I can learn about the platform, its purpose, and who runs it. |
| US30 | View Main Features Page (FR.062) | Product | Dário Amaral | As a Non Authenticated User, I want to view a page listing the platform's main features so that I understand what I can do on it before registering. |
| US31 | View Contact Information (FR.063) | Product | David Soares | As a Non Authenticated User, I want to view the platform's contact information so that I can reach out with questions, feedback, or complaints. |
| US38 | Browse Auctions by Category (FR.103) | Product | David Gomes | As a Non Authenticated User, I want to browse and filter auctions by thematic categories, so that I can discover items organized by specific areas |

#### 2.2. Actor 2: **Visitor**

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US01 | Sign-up (FR.012) | Prototype | Dário Amaral | As a Visitor, I want to register a new account, so that I can authenticate into the platform and place bids. |
| US02 | Sign-in (FR.011) | Prototype | David Soares | As a Visitor, I want to authenticate into the system, so that I can access my private dashboard and participate in auctions. |
| US10 | Google Auth Sign-up (FR.012) | Innovation | Luís Torrão | As a Visitor, I want to register using my Google account (OAuth), so that I can create an account quickly without filling out forms. |
| US12 | Recovery Password (FR.013) | Product | David Ferreira | As a Visitor, I want to recover my password through a secure email link, so that I can regain access to my account. |
| US11 | Google Auth Sign-in (FR.011) | Innovation | Dário Amaral | As a Visitor, I want to sign in through my Google account (OAuth), so that I can authenticate quickly and securely. |

#### 2.3. Actor 3: Authenticated User

Note: This also includes topic 1.5

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US03 | Sign-out (FR.011) | Prototype | David Gomes | As an Authenticated User, I want to log out of the system, so that I can finish my session and leave. |
| US08 | View Profile (FR.021) | Prototype | Luís Torrão | As an Authenticated user, I want to view my profile. |
| US09 | Edit Profile (FR.022) | Prototype | Dário Amaral | As an Authenticated user, I want to be able to update my profile information. |
| US39 | Create Auction (FR.201) | Prototype | David Soares | As an Authenticated User, I want to list a new auction with a title, description, category, base price, and deadline, so that I can put an item up for sale and receive bids. |
| US40 | View My Auctions (FR.205) | Prototype | David Gomes | As an Authenticated User, I want to view a list of all auctions created by me, so that I can monitor their status and activity. |
| US41 | Bid on Auction (FR.207) | Prototype | Luís Torrão | As an Authenticated User, I want to place a bid higher than the current value on an active auction, so that I become the highest bidder and try to win the item. |
| US04 | Account Deletion (FR.014) | Product | Luís Torrão | As an Authenticated user, I want to delete my account, ensuring shared data (e.g., history) is anonymized. |
| US05 | Changing Password (FR.013) | Product | Dário Amaral | As an authenticated user, I want to request a password reset through a secure email link, so that I can securely change my password. |
| US06 | Profile Picture Upload (FR.023) | Product | David Soares | As an Authenticated user, I want to upload an avatar image to my profile. |
| US07 | Profile Picture Update (FR.023) | Product | David Gomes | As an Authenticated user, I want to update my avatar image to personalize my profile. |
| US32 | View List of Notifications (FR.071) | Product | Luís Torrão | As a Authenticated user, I want to view a list of all my notifications so that I can review everything relevant that has happened since I last checked. |
| US33 | Mark Notification as Read (FR.072) | Product | Dário Amaral | As a Authenticated user, I want to mark a notification as read so that I can distinguish updates I've already seen from new ones. |
| US63 | Snooze a Notification Type (FR.073) | Product | David Soares | As an Authenticated user, I want to snooze a specific type of notification for a while so that I stop receiving it temporarily without disabling all notifications. |
| US34 | View Personal Notifications on My Profile (FR.024) | Product | David Soares | As a Authenticated user, I want to view my personal notifications directly from my profile page so that I have quick access to relevant updates without navigating away. |
| US42 | Follow Auction (FR.202) | Product | David Gomes | As an Authenticated User, I want to follow auctions of interest, so that I am linked to their updates. |
| US43 | View Followed Auctions (FR.203) | Product | Luís Torrão | As an Authenticated User, I want to view the list of auctions I am following, so that I can access and track them easily. |
| US44 | View My Bidding History (FR.204) | Product | Dário Amaral | As an Authenticated User, I want to view the history of all bids I have placed, so that I can track my active and past participation. |
| US45 | Add Credit to Account (FR.206) | Product | David Soares | As an Authenticated User, I want to add funds to my virtual account balance, so that I have necessary credits to bid on items. |
| US48 | Notification on New Bid (FR.501) | Product | David Gomes | As an Authenticated User, I want to receive a notification when a new bid is placed on an auction I own or participate in, so that I can monitor new activity in real time. |
| US49 | Notification on Auction Ending (FR.502) | Product | Luís Torrão | As an Authenticated User, I want to receive a notification when an auction I own or participate in is nearing its deadline, so that I can take timely action. |
| US50 | Notification on Auction Ended (FR.503) | Product | Dário Amaral | As an Authenticated User, I want to receive a notification when an auction I own or participate in closes, so that I am informed of the final status. |
| US51 | Notification on Followed Auction Deleted (FR.504) | Product | David Soares | As an Authenticated User, I want to receive a notification when a followed auction is removed by its owner, so that I know it is no longer active. |
| US52 | Notification on Auction Stopped (FR.505) | Product | David Gomes | As an Authenticated User, I want to receive a notification when an auction I own or participate in is stopped by an admin, so that I am aware of moderation actions. |
| US53 | Notification on Auction Winner (FR.506) | Product | Luís Torrão | As an Authenticated User, I want to receive a notification when I win an auction, so that I can proceed with the transaction. |
| US46 | Report Auction (FR.211) | Innovation | David Gomes | As an Authenticated User, I want to report a suspicious or inappropriate auction to admins, so that platform integrity and safety are maintained |
| US47 | Auto-Bidding / Max Bid (FR.213) | Innovation | Luís Torrão | As an Authenticated User, I want to set a maximum auto-bidding limit, so that the system automatically outbids competing offers up to my defined threshold. |
| US62 | Anti-Sniping Auto-Extension (BR.104) | Innovation | Dário Amaral | As an Authenticated User, I want the auction deadline to automatically extend by 30 minutes if a bid is placed in the last 15 minutes, so that all bidders have a fair chance to counter-offer. |
| US64 | Buy Now (FR.214) | Product | Dário Amaral | As an Authenticated User, I want to buy an active auction immediately at its Buy Now price, so that I get the item without waiting for the auction to end. |

#### 2.4. Actor 4: **Bidder**

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US54 | View Auction Bidding History (FR.302) | Prototype | Dário Amaral | As a Bidder, I want to view the chronological list of all bids placed on a specific auction, so that I can verify bidding transparency and competition. |
| US55 | Rate Seller (FR.301) | Product | Dário Amaral | As a Bidder, I want to leave a rating and comment for the seller, so that I can share my purchasing experience with the community. |

#### 2.5. Actor 5: Auction Owner

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US56 | Edit Auction (FR.401) | Prototype | David Soares | As an Auction Owner, I want to edit the details of an auction I created that has no bids yet, so that I can correct or update listing details. |
| US57 | Delete Auction (FR.403) | Prototype | David Gomes | As an Auction Owner, I want to delete an auction I created that has no bids, so that I can remove the item from sale. |
| US58 | Manage Auction Status (FR.402) | Product | David Soares | As an Auction Owner, I want to switch my auction status between draft and active, so that I can review details before making it public. |

#### 2.6. Actor 6: Admin

| Identifier | Name | Priority | Responsible | Description |
|------------|------|----------|-------------|-------------|
| US17 | Search Existing User Accounts (FR.042) | Product | David Gomes | As an Admin, I want to search for user accounts by criteria such as name or email so that I can quickly locate the account I need to manage. |
| US18 | View Details of a User Account (FR.042) | Product | Luís Torrão | As an Admin, I want to view the full details of a user account so that I can assess its activity and status before taking action. |
| US19 | Create a New User Account (FR.042) | Product | Dário Amaral | As aN Admin, I want to manually create a user account so that I can onboard users who cannot register themselves. |
| US20 | Edit an Existing User Account (FR.042) | Product | David Soares | As an Admin, I want to edit the details of an existing user account so that I can correct or update information on behalf of a user. |
| US21 | Block a User Account (FR.043) | Product | David Gomes | As an Admin, I want to block a user account so that I can immediately stop a user who is violating platform rules from acting on the system. |
| US22 | Unblock a User Account (FR.043) | Product | Luís Torrão | As an Admin, I want to unblock a previously blocked user account so that a user can regain access once the issue is resolved. |
| US23 | Delete a User Account (FR.044) | Product | Dário Amaral | As an Admin, I want to permanently delete a user account so that I can remove users who seriously or repeatedly violate platform policies. |
| US24 | Create Admin Account (FR.041) | Product | David Soares | As an Admin, I want to create a new admin account so that I can delegate platform management to trusted staff. |
| US25 | Manage Admin Permissions (FR.041) | Product | David Gomes | As an Admin, I want to manage which permissions an admin account has so that I can control what each admin is allowed to do. |
| US59 | Manage Auctions (FR.601) | Product | Luís Torrão | As an Admin, I want to view and manage all platform auctions, so that I can ensure content compliance with system rules. |
| US60 | Stop Auction (FR.602) | Product | Dário Amaral | As an Admin, I want to stop or suspend active auctions with irregularities, so that I can prevent fraud and protect users. |
| US61 | Manage Auction Reports (FR.611) | Innovation | David Soares | As an Admin, I want to review and resolve auction reports submitted by users, so that I can apply sanctions or remove flagged listings. |

#### 

### 3. Supplementary Requirements

#### 3.1. Business rules

| Identifier | Name | Description |
|------------|------|-------------|
| BR.011 | Anonymous Data on Account Deletion | Upon account deletion, shared user data (e.g., comments, reviews, likes) is kept but is made anonymous. |
| BR.101 | Administrator Independence | Administrator accounts are independent of the user accounts, i.e. they cannot create or participate in auctions. |
| BR.102 | Auction Deletion Restriction | An auction can only be deleted if there are no bids. |
| BR.103 | Highest Bidder Restriction | A user cannot bid if their bid is the current highest. |
| BR.104 | Anti-Sniping Soft Close | When a bid is made in the last 15 minutes of the auction, the auction deadline is extended by 30 minutes. |
| BR.105 | Self-Interaction Restriction | An Auction Owner cannot leave a rating, review, or comment on their own profile or their own auctions. |
| BR.106 | Chronological Dates Consistency | The defined ending date and time of an auction must be strictly greater than its creation/start date and time. |

#### 3.2. Technical requirements

| Identifier | Name | Description |
|------------|------|-------------|
| TR.01 | **\*Performance** | The system must have response times shorter than 2s. **Justification:** Auctions are highly time-sensitive environments. Any delay or lag during the final seconds of an auction could result in a user unfairly losing an item, ruining the dynamic experience. |
| TR.02 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur. |
| TR.03 | **\* Scalability** | The system must be prepared to deal with the growth in the number of users and their actions. **Justification:** Popular auctions create sudden, massive spikes in traffic as many users bid simultaneously in the closing minutes. The system must not crash during these critical moments. |
| TR.04 | Accessibility | The system must ensure that everyone can access the pages, regardless of disabilities or browser used. |
| TR.05 | **\* Security** | The system must store user passwords securely and protect information from unauthorized access. **Justification:** The platform handles financial transactions. If an account is compromised, malicious actors could place fraudulent bids, destroying the platform's core trust. |

_Note: Requirements marked in bold with an asterisk (**\***) represent the three most critical technical requirements for the platform._

#### 3.3. Restrictions

| Identifier | Name | Description |
|------------|------|-------------|
| RST.01 | Web Application | The system must be developed as a web application, accessible via standard web browsers (e.g., Chrome, Firefox, Safari) without requiring additional plugins. |
| RST.02 | Responsive Design | The user interface must be fully responsive and adapt gracefully to different screen sizes, including desktops, tablets, and mobile devices. |
| RST.03 | Real-Time Protocol | The platform must use WebSockets (or a similar real-time protocol) to guarantee instant bid updates and countdown synchronization across all active clients. |
| RST.04 | Data Privacy Compliance | The system architecture and data management practices must strictly comply with the General Data Protection Regulation (GDPR), including user consent and data anonymization. |
| RST.05 | Relational Database | The system must rely on a relational database management system (RDBMS) with ACID properties to ensure strict data consistency and prevent race conditions during bidding. |

---

## A3: Information Architecture

This artifact specifies the information architecture for the yabe² online auction platform. It outlines the overall application hierarchy and navigation paths via a detailed sitemap, and provides wireframe designs for key user interface pages.

### 1. Sitemap

The sitemap presents the overall hierarchical navigation structure and page layout of the yabe² online auction platform. It maps all primary navigation pathways from the main Home page down to public, authenticated, and administrative sections. Pages that represent multiple dynamic instances (such as individual auction listings or public user profiles) are represented as page stacks to indicate repeatable page templates.

![image.png](uploads/5b34aeccc790c939828b5fd61a553762/image.png){width="661" height="553"}

Figure 2: Yabe² Sitemap.

### 2. Wireframes

The following wireframes illustrate the structural layout, visual hierarchy, and functional component placement for key pages of the **yabe²** platform. They establish screen region boundaries, main header and footer structures, navigation mechanisms, and primary call-to-action controls without visual styling or color branding.

#### UI01: Home & Auction Catalog

![image.png](uploads/5d5224da396dcd7378383609c80ec02f/image.png){width="900" height="497"}

Figure 3: Yabe² Home Page (UI01) wireframe.

#### UI06: Item Details

![image.png](uploads/a009afbfb77561586c5a0f22f9842866/image.png){width="1074" height="594"}

Figure 4: Yabe² Item Details (UI06) wireframe.

---

## Revision history

Changes made to the first submission:

```
Initial submission - 03/10/2026
```

```
Changes Made — 26/10/2026

  - Poorly defined User Stories (USs):** Several inconsistencies were identified in the definition of the USs, particularly regarding the assignment of actors to their respective functionalities.
  - Table 1 (User): USs starting with *"As a Visitor...".
  - Table 3 (Auth User): USs starting with *"As a registered user...".

- Password Recovery: The US concerning password recovery should be associated with the Visitor actor, since this functionality must be available even when the user is not authenticated. The Authenticated User actor should only be associated with the password change functionality.

- US37 — Formatting: Identified a formatting error in the description of US37: "As a Visitor, I want to search for auctions by keywords, so Visitthat I can quickly find items I am interested in".

- Google Sign-Out: Clarified the need for a User Story covering the sign-out functionality. Sign-out should be treated as a single action, regardless of the authentication method used (Google or traditional credentials). Therefore, a separate US for Google Sign-Out is unnecessary.
```

---

GROUP1602, 23/09/2026

* Luís Torrão, up202406471@up.pt
* David Soares, up202406798@up.pt
* David Gomes, up2024019403@up.pt
* Dário Amaral, up202405681@up.pt (Editor)