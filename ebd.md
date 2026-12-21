# EBD: Database Specification Component

Going once, going twice, yours.

## A4: Conceptual Data Model

The Conceptual Data Model identifies and describes the entities, attributes, relationships, and business constraints required to support the platform's domain logic, derived from the user stories in Artifact A2.

### 1. Class diagram

![image.png](uploads/af1d0b35d3c81133a999d0a836ef5b9a/image.png){width=900 height=528}

Figure 5 - UML Class diagram

The figure predates some later changes. In the current model, `Admin` has a set of `AdminPermission` values (BR15), `Bid` has the attribute `isBuyNow` (BR14), the class `Member` (`AuthenticatedUser` in the text) has the attribute `reservedBalance` (BR07), and a `Report` or an `AuctionNotification` refers to `0..1` auctions, because it is kept when the auction is deleted.

### 2. Additional Business Rules

| Identifier | Business Rule Description |
|------------|---------------------------|
| BR01 | **Self-Bidding Prohibition:** An `AuthenticatedUser` cannot place a `Bid` or configure an `AutoBid` on an `Auction` where they are the `owner` (`bid.id_bidder <> auction.id_owner`). |
| BR02 | **Self-Review Prohibition:** An `AuthenticatedUser` cannot submit a `Review` for an `Auction` they own (`review.id_author <> auction.id_owner`). |
| BR03 | **Review Eligibility:** An `AuthenticatedUser` can only review an `Auction` if the auction has ended (`status = 'ended'`) and the user has placed at least one `Bid` in that auction. |
| BR04 | **Bid Value Progression:** Every new `Bid` on an `Auction` must have an `amount` greater than or equal to the current highest bid plus `min_increment` (or greater than or equal to `start_price` if no bids exist yet), and the auction must have `status = 'active'` and `CURRENT_TIMESTAMP < end_date`. The current highest bidder cannot bid again until another bidder takes the lead. A Buy Now purchase follows BR14 instead of the minimum increment and leader rules. |
| BR05 | **Winning Bid Validation:** The `winningBid` (`id_winning_bid`) of an `Auction` must belong to that same `Auction` and can only be assigned when the auction closes (`status = 'ended'`) and the bid amount meets or exceeds `reserve_price` (if defined). |
| BR06 | **Auction Editing & Deletion Restriction:** An `Auction` can only be edited, switched to draft, or deleted by its `owner` if it currently has zero bids associated with it. |
| BR07 | **Credit Balance and Reservations:** Available credit is `credit_balance - reserved_balance`. A new leading bid reserves its full amount and releases the previous leader's reservation. A withdrawal can only spend available credit. Activating an auto-bid checks available credit against its limit but does not reserve that limit. Closing without a winner or stopping an active auction releases its reservation. Closing with a winner creates the `Payment` in the same statement, which debits the winning amount from both balances. |
| BR08 | **Anti-Sniping Auto-Extension:** If a `Bid` is placed in the last 15 minutes of an active `Auction`, before its `end_date`, the `end_date` is extended by 30 minutes (BR.104). Each extension increments `extension_count` by one. |
| BR09 | **Account Deletion Anonymization:** When an `AuthenticatedUser` deletes their account, the row in `users` is kept but its personal data is removed or replaced by neutral values (`name`, `email`, `password_hash`, `google_id`, `profile_picture`). Personal records that are not shared with other users (`password_reset_token`, `follow_auction`, `auto_bid`, `notification`) are deleted. Shared records (`Auction`, `Bid`, `Review`, `Report`, `Transaction`) are preserved and keep referencing the anonymized user. |
| BR10 | **Self-Report Prohibition:** An `AuthenticatedUser` cannot submit a `Report` against their own `Auction` (`report.id_author <> auction.id_owner`). |
| BR11 | **Past Dates:** Registration and creation dates (`users.created_at`, `bid.bid_date`, `auto_bid.created_at`, `report.report_date`, `review.review_date`, `notification.creation_date`, `transaction.transaction_date`) cannot be in the future. |
| BR12 | **Admin Demotion:** An `Admin` with the `manageAdmins` permission can demote another `Admin` (never themselves) to an `AuthenticatedUser` with the same `users` row. In one transaction, the reports they handled keep their status with `report.id_admin` set to NULL, the `admin` row (and its `admin_permission` rows) is deleted and an `authenticated_user` row with zero balances is created, so the `{disjoint, complete}` generalization still holds at commit (US25, R519). |
| BR13 | **Notification Snooze Inheritance:** When an `AuthenticatedUser` snoozes a notification type, every `Notification` of that type gets the same `snoozed_until`, and a new `Notification` of that type for that user inherits the latest `snoozed_until` that has not passed yet (trigger `inherit_notification_snooze`, BEFORE INSERT on `notification`). Snoozed notifications are hidden until `snoozed_until` passes (US63). |
| BR14 | **Buy Now:** While an `Auction` with a `buy_now_price` is active and its highest bid is below that price, an `AuthenticatedUser` other than the `owner` can buy it at exactly `buy_now_price`. The purchase is a `Bid` with `is_buy_now = true` that closes the auction, wins it and pays for it at once, without extending the deadline (BR08). Ordinary bids must be below `buy_now_price`, and `buy_now_price` cannot be lower than `reserve_price` (US64). |
| BR15 | **Admin Permissions:** Each `Admin` has zero or more permissions: `manageUsers` (member accounts), `manageAuctions` (auctions and reports) and `manageAdmins` (administrator accounts and their permissions). Admin actions require the matching permission, and an `Admin` cannot change their own permissions (US25). |

---

## A5: Relational Schema, validation and schema refinement

This artifact contains the Relational Schema obtained by mapping from the Conceptual Data Model (A4). The Relational Schema includes each relation schema, attributes, domains, primary keys, foreign keys, and integrity rules (UNIQUE, NOT NULL, DEFAULT, CHECK), followed by schema normalization and SQL statements.

### 1. Relational Schema

| Relation reference | Relation Compact Notation |
|--------------------|---------------------------|
| R01 | users(<ins>id</ins>, name NN, email UK NN, password_hash, google_id UK, profile_picture, is_blocked NN DF false, created_at NN DF Today **CK** created_at \<= Today, **CK** password_hash IS NOT NULL OR google_id IS NOT NULL) |
| R02 | authenticated_user(<ins>id_user</ins> -\> users, credit_balance NN DF 0 **CK** credit_balance \>= 0, reserved_balance NN DF 0 **CK** 0 \<= reserved_balance \<= credit_balance) |
| R03 | admin(<ins>id_user</ins> -\> users) |
| R04 | password_reset_token(<ins>id</ins>, token_hash UK NN, expires_at NN, used_at, id_user -\> users NN) |
| R05 | category(<ins>id</ins>, name UK NN) |
| R06 | auction(<ins>id</ins>, title NN, description NN, start_date NN DF Now, end_date NN **CK** end_date \> start_date, start_price NN **CK** start_price \> 0, min_increment NN **CK** min_increment \> 0, reserve_price **CK** reserve_price IS NULL OR reserve_price \>= start_price, buy_now_price **CK** buy_now_price IS NULL OR buy_now_price \> start_price, **CK** buy_now_price IS NULL OR reserve_price IS NULL OR buy_now_price \>= reserve_price, status NN DF 'active' **CK** status IN AuctionStatus, extension_count NN DF 0 **CK** extension_count \>= 0, id_owner -\> authenticated_user NN, id_winning_bid -\> bid UK) |
| R07 | item(<ins>id</ins>, name NN, description NN, condition NN **CK** condition IN ItemCondition, id_auction -\> auction UK NN, id_category -\> category NN) |
| R08 | image(<ins>id</ins>, path NN, id_item -\> item NN) |
| R09 | bid(<ins>id</ins>, amount NN **CK** amount \> 0, bid_date NN DF Now **CK** bid_date \<= Now, id_auction -\> auction NN, id_bidder -\> authenticated_user, is_buy_now NN DF false) |
| R10 | auto_bid(<ins>id</ins>, max_amount NN **CK** max_amount \> 0, is_active NN DF false, created_at NN DF Today **CK** created_at \<= Today, id_user -\> authenticated_user NN, id_auction -\> auction NN) |
| R11 | follow_auction(<ins>id_user</ins> -\> authenticated_user, <ins>id_auction</ins> -\> auction) |
| R12 | report(<ins>id</ins>, reason NN, report_date NN DF Today **CK** report_date \<= Today, status NN DF 'pending' **CK** status IN ReportStatus, id_author -\> authenticated_user, id_auction -\> auction, id_admin -\> admin) |
| R13 | review(<ins>id_author</ins> -\> authenticated_user, <ins>id_auction</ins> -\> auction, rating NN **CK** rating \>= 1 AND rating \<= 5, comment, review_date NN DF Today **CK** review_date \<= Today) |
| R14 | notification(<ins>id</ins>, message NN, creation_date NN DF Now **CK** creation_date \<= Now, is_read NN DF false, snoozed_until **CK** snoozed_until IS NULL OR snoozed_until \> creation_date, type NN **CK** type IN NotificationType, id_user -\> authenticated_user NN) |
| R15 | bid_notification(<ins>id_notification</ins> -\> notification, id_bid -\> bid NN) |
| R16 | auction_notification(<ins>id_notification</ins> -\> notification, id_auction -\> auction) |
| R17 | transaction(<ins>id</ins>, amount NN **CK** amount \> 0, transaction_date NN DF Today **CK** transaction_date \<= Today, id_user -\> authenticated_user NN) |
| R18 | payment(<ins>id_transaction</ins> -\> transaction, id_auction -\> auction UK NN) |
| R19 | withdrawal(<ins>id_transaction</ins> -\> transaction) |
| R20 | deposit(<ins>id_transaction</ins> -\> transaction) |
| R21 | admin_permission(<ins>id_admin</ins> -\> admin, <ins>permission</ins> **CK** permission IN AdminPermission) |

**Legend:**

- <ins>attribute</ins> = PRIMARY KEY
- **UK** = UNIQUE KEY
- **NN** = NOT NULL
- **DF** = DEFAULT
- **CK** = CHECK

**Deleting an auction.** `report.id_auction` and `auction_notification.id_auction` are nullable and use `ON DELETE SET NULL`, so the reports stay available to the administrators and the notifications to their recipients after the auction is deleted (TRAN01).

**Relation names.** Relations are named in the singular. The only exception is `users`, because `USER` is a reserved word in PostgreSQL and a table with that name would have to be quoted in every query.

**Generalization mapping**

All generalizations were mapped using the _one relation per class_ strategy: the superclass keeps the shared attributes, and each subclass has its own relation whose primary key is also a foreign key to the superclass. This avoids NULL-valued columns and keeps each fact stored in a single place.

**User → AuthenticatedUser, Admin** (`{disjoint, complete}`). Only authenticated users have a `credit_balance`, and only administrators can handle reports (`report.id_admin`). Keeping `admin` as its own relation lets `report` reference it directly with a foreign key, which guarantees that only administrators handle reports. A single `users` table with a role column was rejected, because it would force `credit_balance` to be NULL for administrators and would not allow `report.id_admin` to be constrained to administrators.

**Notification → BidNotification, AuctionNotification** (`{disjoint, complete}`). Each subclass has a different mandatory reference: `bid_notification` points to a `bid` and `auction_notification` points to an `auction`. With a single table, each row would always leave one of the foreign keys empty. With separate relations, `id_bid` is `NOT NULL`, and `id_auction` is NULL only when the auction was deleted.

**Transaction → Payment, Withdrawal, Deposit** (`{disjoint, complete}`). The common attributes (`amount`, `transaction_date`, `id_user`) stay in `transaction`. `payment` adds a mandatory, unique reference to the paid `auction`, which does not apply to the other two. `withdrawal` and `deposit` have no extra attributes, but they are kept as separate relations so that the type of each transaction is explicit and the specialization of the UML is preserved.

The `{disjoint, complete}` constraints cannot be expressed with `CHECK` or foreign keys alone, so they are enforced with triggers (see A6).

### 2. Domains

| Domain Name | Domain Specification |
|-------------|----------------------|
| Today | DATE DEFAULT CURRENT_DATE |
| Now | TIMESTAMP DEFAULT CURRENT_TIMESTAMP |
| Instant | TIMESTAMP (used for end_date, expires_at, used_at, snoozed_until) |
| MoneyValue | NUMERIC(12,2) (used for credit_balance, amount, prices, min_increment, max_amount) |
| FilePath | TEXT (used for profile_picture and image.path) |
| ReportStatus | ENUM ('pending', 'resolved', 'dismissed') |
| AuctionStatus | ENUM ('active', 'ended', 'draft', 'stopped') |
| ItemCondition | ENUM ('new', 'used', 'refurbished') |
| NotificationType | ENUM ('newBid', 'auctionEnding', 'auctionEnded', 'auctionStopped', 'auctionWon', 'followedDeleted') |
| AdminPermission | ENUM ('manageUsers', 'manageAuctions', 'manageAdmins') |

### 3. Schema validation

| **TABLE R01** | User |
|---------------|------|
| **Keys** | { id }, { email }, { google_id } |
| **Functional Dependencies:** |  |
| FD0101 | {id} -\> {name, email, password_hash, google_id, profile_picture, is_blocked, created_at} |
| FD0102 | {email} -\> {id, name, password_hash, google_id, profile_picture, is_blocked, created_at} |
| FD0103 | {google_id} -\> {id, name, email, password_hash, profile_picture, is_blocked, created_at} |
| **NORMAL FORM** | **BCNF** (every determinant is a candidate key) |

| **TABLE R02** | AuthenticatedUser |
|---------------|-------------------|
| **Keys** | {id_user} |
| **Functional Dependencies:** |  |
| FD0201 | {id_user} -\> {credit_balance, reserved_balance} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R03** | Admin |
|---------------|-------|
| **Keys** | {id_user} |
| **Functional Dependencies:** | none |
| **NORMAL FORM** | **BCNF** (only the key attribute) |

| **TABLE R04** | PasswordResetToken |
|---------------|--------------------|
| **Keys** | {id}, {token_hash} |
| **Functional Dependencies:** |  |
| FD0401 | {id} -\> {token_hash, expires_at, used_at, id_user} |
| FD0402 | {token_hash} -\> {id, expires_at, used_at, id_user} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R05** | Category |
|---------------|----------|
| **Keys** | {id}, {name} |
| **Functional Dependencies:** |  |
| FD0501 | {id} -\> {name} |
| FD0502 | {name} -\> {id} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R06** | Auction |
|---------------|---------|
| **Keys** | {id}, {id_winning_bid} |
| **Functional Dependencies:** |  |
| FD0601 | {id} -\> {title, description, start_date, end_date, start_price, min_increment, reserve_price, buy_now_price, status, extension_count, id_owner, id_winning_bid} |
| FD0602 | {id_winning_bid} -\> {id, title, description, start_date, end_date, start_price, min_increment, reserve_price, buy_now_price, status, extension_count, id_owner} |
| **NORMAL FORM** | **BCNF** (both determinants are candidate keys) |

| **TABLE R07** | Item |
|---------------|------|
| **Keys** | {id}, {id_auction} |
| **Functional Dependencies:** |  |
| FD0701 | {id} -\> {name, description, condition, id_auction, id_category} |
| FD0702 | {id_auction} -\> {id, name, description, condition, id_category} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R08** | Image |
|---------------|-------|
| **Keys** | {id} |
| **Functional Dependencies:** |  |
| FD0801 | {id} -\> {path, id_item} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R09** | Bid |
|---------------|-----|
| **Keys** | {id} |
| **Functional Dependencies:** |  |
| FD0901 | {id} -\> {amount, bid_date, id_auction, id_bidder, is_buy_now} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R10** | AutoBid |
|---------------|---------|
| **Keys** | {id} |
| **Functional Dependencies:** |  |
| FD1001 | {id} -\> {max_amount, is_active, created_at, id_user, id_auction} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R11** | FollowAuction |
|---------------|---------------|
| **Keys** | {id_user, id_auction} |
| **Functional Dependencies:** | none |
| **NORMAL FORM** | **BCNF** (the relation contains only the attributes of its composite primary key) |

| **TABLE R12** | Report |
|---------------|--------|
| **Keys** | {id} |
| **Functional Dependencies:** |  |
| FD1201 | {id} -\> {reason, report_date, status, id_author, id_auction, id_admin} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R13** | Review |
|---------------|--------|
| **Keys** | {id_author, id_auction} |
| **Functional Dependencies:** |  |
| FD1301 | {id_author, id_auction} -\> {rating, comment, review_date} |
| **NORMAL FORM** | **BCNF** (the determinant is the composite candidate key) |

| **TABLE R14** | Notification |
|---------------|--------------|
| **Keys** | {id} |
| **Functional Dependencies:** |  |
| FD1401 | {id} -\> {message, creation_date, is_read, snoozed_until, type, id_user} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R15** | BidNotification |
|---------------|-----------------|
| **Keys** | {id_notification} |
| **Functional Dependencies:** |  |
| FD1501 | {id_notification} -\> {id_bid} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R16** | AuctionNotification |
|---------------|---------------------|
| **Keys** | {id_notification} |
| **Functional Dependencies:** |  |
| FD1601 | {id_notification} -\> {id_auction} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R17** | Transaction |
|---------------|-------------|
| **Keys** | {id} |
| **Functional Dependencies:** |  |
| FD1701 | {id} -\> {amount, transaction_date, id_user} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R18** | Payment |
|---------------|---------|
| **Keys** | {id_transaction}, {id_auction} |
| **Functional Dependencies:** |  |
| FD1801 | {id_transaction} -\> {id_auction} |
| FD1802 | {id_auction} -\> {id_transaction} |
| **NORMAL FORM** | **BCNF** |

| **TABLE R19** | Withdrawal |
|---------------|------------|
| **Keys** | {id_transaction} |
| **Functional Dependencies:** | none |
| **NORMAL FORM** | **BCNF** |

| **TABLE R20** | Deposit |
|---------------|---------|
| **Keys** | {id_transaction} |
| **Functional Dependencies:** | none |
| **NORMAL FORM** | **BCNF** |

| **TABLE R21** | AdminPermission |
|---------------|-----------------|
| **Keys** | {id_admin, permission} |
| **Functional Dependencies:** | none |
| **NORMAL FORM** | **BCNF** (the relation contains only the attributes of its composite primary key) |

Because all determinants in the non-trivial functional dependencies are candidate keys, every relation is in Boyce–Codd Normal Form (BCNF). Therefore, the relational schema is fully normalized and requires no further refinement.

---

## A6: Indexes, triggers, transactions and database population

This artifact contains the physical schema of the database, the identification and characterization of the indexes, the support of data integrity rules with triggers and the definition of the user-defined functions. It also presents the transactions needed to keep the data consistent under concurrent access, with the isolation level of each one stated and justified, and the complete creation and population scripts.

### 1. Database Workload

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | users | 10 k (tens of thousands) | 10 / day |
| R02 | authenticated_user | 10 k | 10 / day |
| R03 | admin | 10 (tens) | 1 / year |
| R04 | password_reset_token | 10 k | 100 / day |
| R05 | category | 10 | 1 / year |
| R06 | auction | 10 k | 10 / day |
| R07 | item | 10 k | 10 / day |
| R08 | image | 10 k | 10 / day |
| R09 | bid | 100 k (hundreds of thousands) | 100 (hundreds) / day |
| R10 | auto_bid | 1 k | 10 / day |
| R11 | follow_auction | 10 k | 10 / day |
| R12 | report | 100 (hundreds) | 1 / day |
| R13 | review | 10 k | 10 / day |
| R14 | notification | 100 k | 100 / day |
| R15 | bid_notification | 100 k | 100 / day |
| R16 | auction_notification | 10 k | 10 / day |
| R17 | transaction | 10 k | 10 / day |
| R18 | payment | 1 k | 1 / day |
| R19 | withdrawal | 1 k | 1 / day |
| R20 | deposit | 10 k | 10 / day |
| R21 | admin_permission | 10 | 1 / year |

### 2. Proposed Indices

#### 2.1. Performance Indices

<table>
<tr>
<th>

**Index**
</th>
<th>IDX01</th>
</tr>
<tr>
<td>

**Relation**
</td>
<td>bid</td>
</tr>
<tr>
<td>

**Attribute**
</td>
<td>id_auction, amount (DESC)</td>
</tr>
<tr>
<td>

**Type**
</td>
<td>B-tree</td>
</tr>
<tr>
<td>

**Cardinality**
</td>
<td>Medium</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>bid is the largest relation. For every auction page, every new bid (TRIGGER03 reads the highest bid) and every auction closing, the system needs the bids of one auction ordered by amount. An exact match on id_auction plus the descending order of amount is served by a composite B-tree index, so the highest bid is the first entry. A hash index cannot provide the ordering. Clustering is not proposed because bids are inserted continuously and the table would soon lose its physical order.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE INDEX bid_auction_amount_idx ON bid USING btree (id_auction, amount DESC);
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Index**
</th>
<th>IDX02</th>
</tr>
<tr>
<td>

**Relation**
</td>
<td>auction</td>
</tr>
<tr>
<td>

**Attribute**
</td>
<td>status, end_date</td>
</tr>
<tr>
<td>

**Type**
</td>
<td>B-tree</td>
</tr>
<tr>
<td>

**Cardinality**
</td>
<td>Medium</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>The most frequent queries on auction list active auctions (home page, search results, "ending soon") and ordered by closing time, and the closing job looks for active auctions whose end_date has passed. Both filter on an exact status and a range or order on end_date, which a composite B-tree covers. Clustering is not proposed because status and end_date change (anti-sniping, closing), so the table would not stay clustered.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE INDEX auction_status_end_idx ON auction USING btree (status, end_date);
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Index**
</th>
<th>IDX03</th>
</tr>
<tr>
<td>

**Relation**
</td>
<td>notification</td>
</tr>
<tr>
<td>

**Attribute**
</td>
<td>id_user, creation_date (DESC)</td>
</tr>
<tr>
<td>

**Type**
</td>
<td>B-tree</td>
</tr>
<tr>
<td>

**Cardinality**
</td>
<td>Medium</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Each page load shows the latest notifications of the logged-in user, so the table is filtered by an exact id_user and ordered by newest first. The composite B-tree avoids scanning and sorting a table that grows by hundreds of rows per day. No clustering because rows are inserted all the time and is_read is updated often.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE INDEX notification_user_idx ON notification USING btree (id_user, creation_date DESC);
```
</td>
</tr>
</table>

#### 2.2. Full-text Search Indices

<table>
<tr>
<th>

**Index**
</th>
<th>IDX11</th>
</tr>
<tr>
<td>

**Relation**
</td>
<td>auction</td>
</tr>
<tr>
<td>

**Attribute**
</td>
<td>title (weight A), description (weight B), name of the auction's item (weight C)</td>
</tr>
<tr>
<td>

**Type**
</td>
<td>GIN</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Provides keyword search over auctions, ranked by relevance with ts_rank: a match in the title counts more than one in the description, which counts more than one in the item name. GIN is used because the indexed text rarely changes (BR06 locks it once there are bids). The vector is refreshed by a trigger on auction and by a trigger on item.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
ALTER TABLE auction ADD COLUMN tsvectors TSVECTOR;

-- Builds the weighted document of an auction:
-- title (A), description (B) and the name of its item (C).
CREATE OR REPLACE FUNCTION auction_tsvector(a_id INTEGER, a_title TEXT, a_description TEXT)
RETURNS TSVECTOR AS $$
BEGIN
    RETURN setweight(to_tsvector('english', coalesce(a_title, '')), 'A') ||
           setweight(to_tsvector('english', coalesce(a_description, '')), 'B') ||
           setweight(to_tsvector('english',
               coalesce((SELECT string_agg(name, ' ') FROM item WHERE id_auction = a_id), '')), 'C');
END $$
LANGUAGE plpgsql;

-- Refresh the vector when the title or description of an auction changes.
CREATE OR REPLACE FUNCTION auction_search_update() RETURNS TRIGGER AS $$
BEGIN
    NEW.tsvectors = auction_tsvector(NEW.id, NEW.title, NEW.description);
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER auction_search_update
    BEFORE INSERT OR UPDATE OF title, description ON auction
    FOR EACH ROW
    EXECUTE FUNCTION auction_search_update();

-- Refresh the vector of the auction when its item is created, renamed, or deleted.
CREATE OR REPLACE FUNCTION item_search_update() RETURNS TRIGGER AS $$
DECLARE
    v_auction_id INTEGER;
BEGIN
    IF TG_OP = 'DELETE' THEN
        v_auction_id := OLD.id_auction;
    ELSE
        v_auction_id := NEW.id_auction;
    END IF;

    UPDATE auction
    SET tsvectors = auction_tsvector(id, title, description)
    WHERE id = v_auction_id;

    IF TG_OP = 'DELETE' THEN
        RETURN OLD;
    ELSE
        RETURN NEW;
    END IF;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER item_search_update
    AFTER INSERT OR UPDATE OF name OR DELETE ON item
    FOR EACH ROW
    EXECUTE FUNCTION item_search_update();

-- GIN index for full-text search.
CREATE INDEX auction_search_idx ON auction USING GIN (tsvectors);
```
</td>
</tr>
</table>

### 3. Triggers

<table>
<tr>
<th>TRIGGER01</th>
<th>Self-Bidding Prohibition</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Prevents an authenticated user from placing a bid or configuring an automatic bid on an auction they own (BR01).</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION a_forbid_owner_bidding() RETURNS TRIGGER AS $$
DECLARE
    bidder INTEGER;
BEGIN
    bidder := (to_jsonb(NEW) ->> TG_ARGV[0])::INTEGER;
    IF EXISTS (SELECT 1 FROM auction WHERE id = NEW.id_auction AND id_owner = bidder) THEN
        RAISE EXCEPTION 'The owner of an auction cannot bid on it.';
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER a_forbid_owner_bid
    BEFORE INSERT OR UPDATE ON bid
    FOR EACH ROW
    EXECUTE FUNCTION a_forbid_owner_bidding('id_bidder');

CREATE TRIGGER a_forbid_owner_auto_bid
    BEFORE INSERT OR UPDATE ON auto_bid
    FOR EACH ROW
    EXECUTE FUNCTION a_forbid_owner_bidding('id_user');
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

A CHECK constraint cannot query other tables, so BR01 (no self-bidding) can only be enforced with a trigger. It covers both `bid` (US41) and `auto_bid` (US47).
</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER02</th>
<th>Financial Processor</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>

A deposit increases total credit. A withdrawal uses a conditional update to debit only available credit. A payment must match the winner and winning amount of an ended auction; it debits total and reserved credit together (BR07).
</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION process_financial_transaction() RETURNS TRIGGER AS $$
DECLARE
    v_amount NUMERIC(12,2);
    v_user INTEGER;
BEGIN
    SELECT amount, id_user INTO v_amount, v_user
    FROM transaction WHERE id = NEW.id_transaction;

    IF TG_TABLE_NAME = 'withdrawal' THEN
        UPDATE authenticated_user
        SET credit_balance = credit_balance - v_amount
        WHERE id_user = v_user AND credit_balance - reserved_balance >= v_amount;
        IF NOT FOUND THEN
            RAISE EXCEPTION 'Insufficient available funds to complete the withdrawal (BR07).';
        END IF;
    ELSIF TG_TABLE_NAME = 'payment' THEN
        IF NOT EXISTS (
            SELECT 1 FROM auction AS a
            JOIN bid AS b ON b.id = a.id_winning_bid
            WHERE a.id = NEW.id_auction AND a.status = 'ended'
              AND b.id_bidder = v_user AND b.amount = v_amount
        ) THEN
            RAISE EXCEPTION 'Payment must match the winning bidder and amount.';
        END IF;
        UPDATE authenticated_user
        SET credit_balance = credit_balance - v_amount,
            reserved_balance = reserved_balance - v_amount
        WHERE id_user = v_user AND reserved_balance >= v_amount;
        IF NOT FOUND THEN
            RAISE EXCEPTION 'The winning bid has no funds reserved for payment.';
        END IF;
    ELSIF TG_TABLE_NAME = 'deposit' THEN
        UPDATE authenticated_user
        SET credit_balance = credit_balance + v_amount
        WHERE id_user = v_user;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER process_withdrawal_trigger
    AFTER INSERT ON withdrawal
    FOR EACH ROW EXECUTE FUNCTION process_financial_transaction();

CREATE TRIGGER process_payment_trigger
    AFTER INSERT ON payment
    FOR EACH ROW EXECUTE FUNCTION process_financial_transaction();

CREATE TRIGGER process_deposit_trigger
    AFTER INSERT ON deposit
    FOR EACH ROW EXECUTE FUNCTION process_financial_transaction();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Keeps balances consistent with financial records. The balance update serializes withdrawals and reservations on the same account row, so a withdrawal cannot spend credit committed to an auction.</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER03</th>
<th>Bid Validation</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Validates the auction deadline, minimum amount and available credit. Rejects another bid from the current leader. Reserves the new bid's amount and releases the previous leader's reservation only if the insert succeeds (BR04, BR07). A Buy Now bid (<code>is_buy_now</code>) must match the Buy Now price and exceed the highest bid; the current leader can also use it and only reserves the difference. Ordinary bids must stay below the Buy Now price (BR14).</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION b_check_bid() RETURNS TRIGGER AS $$
DECLARE
    v_auction auction%ROWTYPE;
    v_highest NUMERIC(12,2);
    v_leader INTEGER;
    v_is_buy_now BOOLEAN;
    v_reservation NUMERIC(12,2);
BEGIN
    SELECT * INTO v_auction FROM auction WHERE id = NEW.id_auction FOR UPDATE;

    IF v_auction.status <> 'active' OR CURRENT_TIMESTAMP >= v_auction.end_date THEN
        RAISE EXCEPTION 'Bids can only be placed on active auctions that have not ended.';
    END IF;

    v_is_buy_now := NEW.is_buy_now;

    IF v_is_buy_now THEN
        IF v_auction.buy_now_price IS NULL OR NEW.amount <> v_auction.buy_now_price THEN
            RAISE EXCEPTION 'The bid must match the Buy Now price.';
        END IF;
        IF v_auction.reserve_price IS NOT NULL AND NEW.amount < v_auction.reserve_price THEN
            RAISE EXCEPTION 'The Buy Now price must meet the reserve price.';
        END IF;
    ELSIF v_auction.buy_now_price IS NOT NULL AND NEW.amount >= v_auction.buy_now_price THEN
        RAISE EXCEPTION 'Use Buy Now to purchase at the listed price.';
    END IF;

    SELECT b.amount, b.id_bidder INTO v_highest, v_leader
    FROM bid AS b
    WHERE b.id_auction = NEW.id_auction
    ORDER BY b.amount DESC
    LIMIT 1;

    IF v_leader = NEW.id_bidder AND NOT v_is_buy_now THEN
        RAISE EXCEPTION 'You are already the highest bidder.';
    END IF;

    IF v_is_buy_now THEN
        IF v_highest IS NOT NULL AND NEW.amount <= v_highest THEN
            RAISE EXCEPTION 'Bidding has already reached the Buy Now price.';
        END IF;
    ELSE
        IF v_highest IS NULL THEN
            IF NEW.amount < v_auction.start_price THEN
                RAISE EXCEPTION 'The first bid must be at least the start price.';
            END IF;
        ELSIF NEW.amount < v_highest + v_auction.min_increment THEN
            RAISE EXCEPTION 'A bid must exceed the highest bid by at least the minimum increment.';
        END IF;
    END IF;

    -- Lock both accounts in ID order when the reservation moves between bidders.
    PERFORM au.id_user FROM authenticated_user AS au
    WHERE au.id_user IN (NEW.id_bidder, v_leader)
    ORDER BY au.id_user
    FOR NO KEY UPDATE;

    IF NEW.id_bidder IS NULL THEN
        RAISE EXCEPTION 'A new bid must have a bidder.';
    END IF;

    v_reservation := NEW.amount;
    IF v_is_buy_now AND v_leader = NEW.id_bidder THEN
        v_reservation := NEW.amount - v_highest;
    END IF;

    UPDATE authenticated_user
    SET reserved_balance = reserved_balance + v_reservation
    WHERE id_user = NEW.id_bidder AND credit_balance - reserved_balance >= v_reservation;
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Insufficient available credit balance to place this bid.';
    END IF;

    IF v_leader IS NOT NULL AND v_leader <> NEW.id_bidder THEN
        UPDATE authenticated_user
        SET reserved_balance = reserved_balance - v_highest
        WHERE id_user = v_leader;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER b_check_bid
    BEFORE INSERT ON bid
    FOR EACH ROW
    EXECUTE FUNCTION b_check_bid();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>The auction row lock serializes bids on the same auction. The account row locks, taken in user ID order, serialize changes to the same user's available credit even when the bids target different auctions (US41).</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER04</th>
<th>Winning Bid Selection and Validation</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>On an <code>active</code> to <code>ended</code> transition, selects the highest bid that meets the reserve price, if any, while the auction row is locked. Validates the winner and prevents reopening a closed auction with bids or changing its winner (BR05).</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION a_check_winning_bid() RETURNS TRIGGER AS $$
DECLARE
    v_amount NUMERIC(12,2);
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.status = 'active' AND NEW.status = 'ended' THEN
            -- The auction row is locked; choose the winner from the latest bids.
            SELECT b.id INTO NEW.id_winning_bid
            FROM bid AS b
            WHERE b.id_auction = NEW.id
              AND (NEW.reserve_price IS NULL OR b.amount >= NEW.reserve_price)
            ORDER BY b.amount DESC
            LIMIT 1;
        ELSIF OLD.status IN ('ended', 'stopped')
            AND (NEW.status <> OLD.status OR NEW.id_winning_bid IS DISTINCT FROM OLD.id_winning_bid)
            AND EXISTS (SELECT 1 FROM bid WHERE id_auction = OLD.id) THEN
            RAISE EXCEPTION 'A closed auction with bids cannot be reopened or have its winner changed.';
        END IF;
    END IF;

    IF NEW.id_winning_bid IS NOT NULL THEN
        IF NEW.status <> 'ended' THEN
            RAISE EXCEPTION 'A winning bid can only be set when the auction has ended.';
        END IF;
        SELECT amount INTO v_amount FROM bid WHERE id = NEW.id_winning_bid AND id_auction = NEW.id;
        IF NOT FOUND THEN
            RAISE EXCEPTION 'The winning bid must belong to the same auction.';
        END IF;
        IF NEW.reserve_price IS NOT NULL AND v_amount < NEW.reserve_price THEN
            RAISE EXCEPTION 'The winning bid does not reach the reserve price.';
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER a_check_winning_bid
    BEFORE INSERT OR UPDATE ON auction
    FOR EACH ROW
    EXECUTE FUNCTION a_check_winning_bid();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

BR05 involves the `auction`, `bid` and reserve price, which no declarative constraint can express. The `a_` prefix makes it fire before the other `BEFORE` triggers on `auction`, which PostgreSQL runs in alphabetical order.
</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER05</th>
<th>Auction Editing and Deletion Restrictions</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Prevents the deletion or modification of essential auction information once at least one bid has been placed (BR06).</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION restrict_auction_change() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        IF EXISTS (SELECT 1 FROM bid WHERE id_auction = OLD.id) THEN
            RAISE EXCEPTION 'An auction with bids cannot be deleted.';
        END IF;
        RETURN OLD;
    END IF;

    IF EXISTS (SELECT 1 FROM bid WHERE id_auction = OLD.id) AND (
           NEW.title IS DISTINCT FROM OLD.title
        OR NEW.description IS DISTINCT FROM OLD.description
        OR NEW.start_date IS DISTINCT FROM OLD.start_date
        OR NEW.start_price IS DISTINCT FROM OLD.start_price
        OR NEW.min_increment IS DISTINCT FROM OLD.min_increment
        OR NEW.reserve_price IS DISTINCT FROM OLD.reserve_price
        OR NEW.buy_now_price IS DISTINCT FROM OLD.buy_now_price
        OR (NEW.status = 'draft' AND OLD.status <> 'draft')
    ) THEN
        RAISE EXCEPTION 'An auction with bids cannot be edited.';
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER restrict_auction_change
    BEFORE UPDATE OR DELETE ON auction
    FOR EACH ROW
    EXECUTE FUNCTION restrict_auction_change();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>BR06 depends on the existence of bids, which a CHECK cannot see. It protects bidders from changes to an auction they already bid on (US56, US57, US58).</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER06</th>
<th>Anti-Sniping Auto-Extension</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Any bid placed in the last 15 minutes of an active auction extends its deadline by 30 minutes (BR08). A Buy Now bid does not, because it closes the auction.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION extend_auction()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.is_buy_now THEN
        RETURN NULL;
    END IF;

    UPDATE auction
    SET end_date = end_date + INTERVAL '30 minutes', extension_count = extension_count + 1
    WHERE id = NEW.id_auction
        AND status = 'active'
        AND CURRENT_TIMESTAMP < end_date
        AND CURRENT_TIMESTAMP >= end_date - INTERVAL '15 minutes';
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER extend_auction
    AFTER INSERT ON bid
    FOR EACH ROW
    EXECUTE FUNCTION extend_auction();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>BR08 (anti-sniping) runs inside the same statement as the bid insert, so no bid is accepted without the extension being applied (US41).</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER07</th>
<th>Review Validation</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Validates BR02 (Self-Review Prohibition) and BR03 (Review Eligibility): a user cannot review their own auction, the auction must be ended, and the user must have placed at least one bid.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION check_review() RETURNS TRIGGER AS $$
DECLARE
    v_status AuctionStatus;
    v_owner INTEGER;
BEGIN
    SELECT status, id_owner INTO v_status, v_owner FROM auction WHERE id = NEW.id_auction;
    IF v_owner = NEW.id_author THEN
        RAISE EXCEPTION 'The owner of an auction cannot review it.';
    END IF;
    IF v_status <> 'ended' THEN
        RAISE EXCEPTION 'Only ended auctions can be reviewed.';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM bid WHERE id_auction = NEW.id_auction AND id_bidder = NEW.id_author) THEN
        RAISE EXCEPTION 'Only users who bid on an auction can review it.';
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER check_review
    BEFORE INSERT OR UPDATE ON review
    FOR EACH ROW
    EXECUTE FUNCTION check_review();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>BR02 and BR03 require checking the auction owner, its status and the author's bids, so a trigger is needed (US55).</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER08</th>
<th>Automatic Bid Balance Validation</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Ensures that an automatic bid can only be activated when available credit covers its maximum amount. Activation itself does not reserve credit; a bid placed later goes through TRIGGER03 (BR07). The bids themselves are placed by the application (see "Resolve the auto-bids" in 4.2).</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION check_auto_bid_balance() RETURNS TRIGGER AS $$
DECLARE
    v_balance NUMERIC(12,2);
BEGIN
    IF NEW.is_active THEN
        SELECT credit_balance - reserved_balance INTO v_balance FROM authenticated_user WHERE id_user = NEW.id_user;
        IF v_balance < NEW.max_amount THEN
            RAISE EXCEPTION 'Insufficient credit balance to activate this auto bid.';
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER check_auto_bid_balance
    BEFORE INSERT OR UPDATE ON auto_bid
    FOR EACH ROW
    EXECUTE FUNCTION check_auto_bid_balance();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Prevents activating an auto bid that the balance cannot cover (BR07), and fails early instead of at bid time (US47).</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER09</th>
<th>New Bid Notification</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>

Generates one `newBid` notification and its `bid_notification` link per eligible recipient: the auction owner and distinct previous bidders, excluding the new bidder and blocked accounts. The `notification_recipients()` function is also used by TRIGGER12 and by `notify_auction_ending()` (see 4.2).
</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION notification_recipients(p_auction INTEGER, p_exclude_user INTEGER DEFAULT NULL)
RETURNS TABLE (id_user INTEGER) AS $$
    SELECT r.id_user
    FROM (
        SELECT auction.id_owner AS id_user
        FROM auction
        WHERE auction.id = p_auction
        UNION
        SELECT bid.id_bidder AS id_user
        FROM bid
        WHERE bid.id_auction = p_auction
          AND bid.id_bidder IS NOT NULL
    ) AS r
    JOIN users ON users.id = r.id_user
    WHERE users.is_blocked = FALSE
      AND (p_exclude_user IS NULL OR r.id_user <> p_exclude_user);
$$ LANGUAGE sql;

CREATE OR REPLACE FUNCTION notify_new_bid() RETURNS TRIGGER AS $$
DECLARE
    v_owner INTEGER;
    v_title TEXT;
BEGIN
    SELECT id_owner, title INTO v_owner, v_title FROM auction WHERE id = NEW.id_auction;

    IF v_owner = NEW.id_bidder THEN
        RETURN NEW;
    END IF;

    WITH created_notifications AS (
        INSERT INTO notification (message, creation_date, is_read, type, id_user)
        SELECT format('A new bid has been placed on the auction "%s".', v_title), CURRENT_TIMESTAMP, FALSE, 'newBid'::NotificationType, id_user
        FROM notification_recipients(NEW.id_auction, NEW.id_bidder)
        RETURNING id
    )
    INSERT INTO bid_notification (id_notification, id_bid)
    SELECT id, NEW.id
    FROM created_notifications;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_new_bid
    AFTER INSERT ON bid
    FOR EACH ROW EXECUTE FUNCTION notify_new_bid();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>Stores notifications for eligible recipients in the same statement as the bid (US48). After the insert commits, the application signals those recipients over private Reverb channels so their browsers can refresh the notification list.</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER10</th>
<th>Self-Report Prohibition</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Prevents users from submitting or updating a report against an auction they own (BR10).</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION forbid_self_report() RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM auction WHERE id = NEW.id_auction AND id_owner = NEW.id_author) THEN
        RAISE EXCEPTION 'A user cannot report their own auction.';
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER forbid_self_report
    BEFORE INSERT OR UPDATE ON report
    FOR EACH ROW
    EXECUTE FUNCTION forbid_self_report();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>BR10 refers to the auction owner, which lives in another table (US46).</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER11</th>
<th>Disjoint and Complete Generalization</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Defines ten deferred constraint triggers covering users → authenticated_user/admin (3), notification → bid_notification/auction_notification (3), and transaction → payment/withdrawal/deposit (4). They check that each inserted supertype or subtype key belongs to exactly one subtype when the transaction commits.</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION check_generalization() RETURNS TRIGGER AS $$
DECLARE
    v_key INTEGER;
    v_count INTEGER := 0;
    v_found BOOLEAN;
    v_parts TEXT[];
BEGIN
    v_key := (to_jsonb(NEW) ->> TG_ARGV[0])::INTEGER;
    FOR i IN 1 .. TG_NARGS - 1 LOOP
        v_parts := string_to_array(TG_ARGV[i], '.');
        EXECUTE format('SELECT EXISTS (SELECT 1 FROM %I WHERE %I = $1)', v_parts[1], v_parts[2])
            INTO v_found USING v_key;
        IF v_found THEN
            v_count := v_count + 1;
        END IF;
    END LOOP;
    IF v_count <> 1 THEN
        RAISE EXCEPTION 'Row % of % must belong to exactly one subtype.', v_key, TG_TABLE_NAME;
    END IF;
    RETURN NULL;
END $$
LANGUAGE plpgsql;

-- User -> AuthenticatedUser, Admin
CREATE CONSTRAINT TRIGGER user_generalization AFTER INSERT ON users
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id', 'authenticated_user.id_user', 'admin.id_user');
CREATE CONSTRAINT TRIGGER authenticated_user_generalization AFTER INSERT ON authenticated_user
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_user', 'authenticated_user.id_user', 'admin.id_user');
CREATE CONSTRAINT TRIGGER admin_generalization AFTER INSERT ON admin
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_user', 'authenticated_user.id_user', 'admin.id_user');

-- Notification -> BidNotification, AuctionNotification
CREATE CONSTRAINT TRIGGER notification_generalization AFTER INSERT ON notification
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id', 'bid_notification.id_notification', 'auction_notification.id_notification');
CREATE CONSTRAINT TRIGGER bid_notification_generalization AFTER INSERT ON bid_notification
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_notification', 'bid_notification.id_notification', 'auction_notification.id_notification');
CREATE CONSTRAINT TRIGGER auction_notification_generalization AFTER INSERT ON auction_notification
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_notification', 'bid_notification.id_notification', 'auction_notification.id_notification');

-- Transaction -> Payment, Withdrawal, Deposit
CREATE CONSTRAINT TRIGGER transaction_generalization AFTER INSERT ON transaction
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id', 'payment.id_transaction', 'withdrawal.id_transaction', 'deposit.id_transaction');
CREATE CONSTRAINT TRIGGER payment_generalization AFTER INSERT ON payment
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_transaction', 'payment.id_transaction', 'withdrawal.id_transaction', 'deposit.id_transaction');
CREATE CONSTRAINT TRIGGER withdrawal_generalization AFTER INSERT ON withdrawal
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_transaction', 'payment.id_transaction', 'withdrawal.id_transaction', 'deposit.id_transaction');
CREATE CONSTRAINT TRIGGER deposit_generalization AFTER INSERT ON deposit
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_transaction', 'payment.id_transaction', 'withdrawal.id_transaction', 'deposit.id_transaction');
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

SQL cannot express _disjoint and complete_ generalizations. Deferred constraint triggers check the rule at commit, so the supertype and subtype rows can be inserted in any order, either by two statements of one transaction or by a single statement with a data-modifying CTE (US01, US19, US24, US45).
</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER12</th>
<th>Auction Ended or Stopped Notification</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>

When an `auction` changes from `active` to `ended` or `stopped`, creates an `auction_notification` for each eligible recipient returned by `notification_recipients()`. If it ended, the winning bidder gets `auctionWon` and the owner and the other bidders get `auctionEnded`. If an administrator stopped it, the owner and all bidders get `auctionStopped`. Blocked accounts are excluded.
</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION notify_auction_status_change() RETURNS TRIGGER AS $$
BEGIN
    WITH active_recipients AS (
        SELECT
            recipients.id_user,
            CASE
                WHEN NEW.status = 'stopped'
                    THEN 'An auction you own or participate in was stopped by an administrator.'
                WHEN recipients.id_user = winner.id_bidder
                    THEN format('You won the auction %s.', NEW.title)
                WHEN recipients.id_user = NEW.id_owner
                    THEN format('Your auction %s has ended.', NEW.title)
                ELSE format('The auction %s has ended.', NEW.title)
            END AS message,
            CASE
                WHEN NEW.status = 'stopped' THEN 'auctionStopped'::NotificationType
                WHEN recipients.id_user = winner.id_bidder
                    THEN 'auctionWon'::NotificationType
                ELSE 'auctionEnded'::NotificationType
            END AS type
        FROM notification_recipients(NEW.id, NULL) AS recipients
        LEFT JOIN bid AS winner ON winner.id = NEW.id_winning_bid
    ),
    created_notifications AS (
        INSERT INTO notification (message, creation_date, is_read, type, id_user)
        SELECT message, CURRENT_TIMESTAMP, FALSE, type, id_user
        FROM active_recipients
        RETURNING id
    )
    INSERT INTO auction_notification (id_notification, id_auction)
    SELECT id, NEW.id
    FROM created_notifications;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_auction_status_change
    AFTER UPDATE OF status ON auction
    FOR EACH ROW
    WHEN (OLD.status = 'active' AND NEW.status IN ('ended', 'stopped'))
    EXECUTE FUNCTION notify_auction_status_change();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

Notifies the participants (US50, US52, US53, US60) in the same statement that closes or stops the auction, whoever does it (the scheduled job, a Buy Now purchase or an administrator). The `WHEN` clause only fires when an `active` auction changes, so an auction that is already closed is never notified twice.
</td>
</tr>
</table>

#### TRIGGER13 — Release reserved credit

`release_closed_auction_credit` runs after an auction changes from `active` to `stopped`, or to `ended` without a winner. It releases the highest bidder's reservation, if there is one. When the auction has a winner, TRIGGER15 pays the winning bid instead. See the SQL in [Annex A.1](#a1-database-schema).

<table>
<tr>
<th>TRIGGER14</th>
<th>Followed Auction Deleted Notification</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>

Before an `auction` is deleted, creates a `followedDeleted` notification ("The auction X you follow was deleted.") and its `auction_notification` link for each follower whose account is not blocked.
</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION notify_followed_deleted() RETURNS TRIGGER AS $$
BEGIN
    WITH created_notifications AS (
        INSERT INTO notification (message, creation_date, is_read, type, id_user)
        SELECT format('The auction %s you follow was deleted.', OLD.title), CURRENT_TIMESTAMP, FALSE,
               'followedDeleted'::NotificationType, follow_auction.id_user
        FROM follow_auction
        JOIN users ON users.id = follow_auction.id_user
        WHERE follow_auction.id_auction = OLD.id
          AND users.is_blocked = FALSE
        RETURNING id
    )
    INSERT INTO auction_notification (id_notification, id_auction)
    SELECT id, OLD.id
    FROM created_notifications;

    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_followed_deleted
    BEFORE DELETE ON auction
    FOR EACH ROW EXECUTE FUNCTION notify_followed_deleted();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

Notifies the followers (US51) in the same statement that deletes the auction. It runs before the deletion because the `follow_auction` rows are deleted with the auction; `auction_notification.id_auction` then becomes NULL. PostgreSQL runs the `BEFORE` triggers of a table in alphabetical order, so `restrict_auction_change` (TRIGGER05) first rejects the deletion of an auction with bids (BR06).
</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER15</th>
<th>Winning Bid Payment</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>

When an `auction` changes from `active` to `ended` with a winner, creates the `transaction` and the `payment` of the winning bid. The new `payment` row fires TRIGGER02, which debits total and reserved credit.
</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION settle_closed_auction_payment() RETURNS TRIGGER AS $$
DECLARE
    v_user INTEGER;
    v_amount NUMERIC(12,2);
    v_transaction INTEGER;
BEGIN
    SELECT id_bidder, amount INTO v_user, v_amount
    FROM bid
    WHERE id = NEW.id_winning_bid;

    INSERT INTO transaction (amount, id_user)
    VALUES (v_amount, v_user)
    RETURNING id INTO v_transaction;

    INSERT INTO payment (id_transaction, id_auction)
    VALUES (v_transaction, NEW.id);

    RETURN NULL;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER settle_closed_auction_payment
    AFTER UPDATE ON auction
    FOR EACH ROW
    WHEN (OLD.status = 'active' AND NEW.status = 'ended' AND NEW.id_winning_bid IS NOT NULL)
    EXECUTE FUNCTION settle_closed_auction_payment();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

The winner pays in the same statement that closes the auction, both at the deadline and with Buy Now (US53, US64), so a closed auction never has a winner without a payment (BR07, BR14).
</td>
</tr>
</table>

<table>
<tr>
<th>TRIGGER16</th>
<th>Notification Snooze Inheritance</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>

A new `notification` gets the latest `snoozed_until` that has not passed yet among the notifications of the same type and user (BR13).
</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

```sql
CREATE OR REPLACE FUNCTION inherit_notification_snooze()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.snoozed_until IS NULL THEN
        SELECT max(snoozed_until) INTO NEW.snoozed_until
        FROM notification
        WHERE id_user = NEW.id_user
            AND type = NEW.type
            AND snoozed_until > CURRENT_TIMESTAMP;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER inherit_notification_snooze
    BEFORE INSERT ON notification
    FOR EACH ROW
    EXECUTE FUNCTION inherit_notification_snooze();
```
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

Keeps a snoozed type hidden when new notifications of that type arrive, whichever trigger or function creates them (US63).
</td>
</tr>
</table>

### 4. Transactions

A single SQL statement is atomic in PostgreSQL, even when it modifies several tables through data-modifying CTEs (`WITH ... INSERT/UPDATE ... RETURNING`) and fires triggers: it runs in its own implicit transaction, and the deferred constraint triggers (TRIGGER11) run when that transaction commits. Wrapping one statement in `BEGIN ... COMMIT` therefore adds no safety.

Section 4.1 describes operations that use explicit transactions. Section 4.2 lists the single-statement operations and explains how they handle concurrent access.

#### 4.1. Multi-statement transactions

<table>
<tr>
<th>TRAN01</th>
<th>Delete an Auction</th>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

Covers US57 (Delete Auction) and US51 (Notification on Followed Auction Deleted). TRIGGER14 creates the followers' notifications inside the `DELETE`, so the notifications and the deletion succeed or fail together. If TRIGGER05 rejects the deletion because the auction already has bids, nobody is told about a deletion that did not happen. `AuctionController::destroy` uses an explicit transaction because it also reads the followers before they are deleted, to signal them over Reverb after the commit. `AuctionPolicy::delete` checks beforehand that the user owns the auction.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>

READ COMMITTED (default) with a `FOR UPDATE` lock on the auction row (`lockForUpdate`). A new bid or follower needs a lock on the same row, because of TRIGGER03 and the foreign keys, so it waits for the deletion. The followers read by the application are therefore the ones TRIGGER14 notifies. If a bid was placed first, the deletion waits for it and is then rejected by TRIGGER05.
</td>
</tr>
<tr>
<td>

`Complete SQL Code`
</td>
<td>

```sql
BEGIN;

SELECT id
FROM auction
WHERE id = :id_auction
FOR UPDATE;

-- Followers to signal over Reverb after the commit.
SELECT u.id
FROM follow_auction AS f
JOIN users AS u ON u.id = f.id_user
WHERE f.id_auction = :id_auction
    AND u.is_blocked = FALSE;

-- TRIGGER05 rejects an auction with bids; TRIGGER14 notifies the followers.
DELETE FROM auction
WHERE id = :id_auction;

COMMIT;
```
</td>
</tr>
</table>

<table>
<tr>
<th>TRAN02</th>
<th>Delete a User</th>
</tr>
<tr>
<td>

**Justification**
</td>
<td>

Covers US04 (Account Deletion) and US23 (Admin deletes a user account). Personal data is erased, while shared data (bids, reviews, reports, transactions, auctions) is kept and made anonymous by rewriting the `users` row in place (BR09). The application refuses to anonymize a user who owns or leads an active auction, or has reserved credit.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>READ COMMITTED in the Laravel implementation. The account balance row is locked with <code>FOR NO KEY UPDATE</code> before checking reserved credit, so a bid cannot reserve funds between the check and the balance being cleared.</td>
</tr>
<tr>
<td>

`Complete SQL Code`
</td>
<td>

```sql
BEGIN;

SELECT reserved_balance
FROM authenticated_user
WHERE id_user = :id_user
FOR NO KEY UPDATE;

-- The application aborts on a nonzero reservation or an owned/led active auction.
SELECT a.id
FROM auction AS a
WHERE a.status = 'active'
  AND (a.id_owner = :id_user OR :id_user = (
      SELECT b.id_bidder FROM bid AS b WHERE b.id_auction = a.id
      ORDER BY b.amount DESC LIMIT 1
  ));

DELETE FROM auto_bid             WHERE id_user = :id_user;
DELETE FROM follow_auction       WHERE id_user = :id_user;
DELETE FROM notification         WHERE id_user = :id_user;
DELETE FROM password_reset_token WHERE id_user = :id_user;

UPDATE users
SET name            = 'Deleted user',
    email           = 'deleted_' || id || '@deleted.invalid',
    password_hash   = :anonymized_password_hash,
    google_id       = NULL,
    profile_picture = NULL,
    is_blocked      = TRUE
WHERE id = :id_user;

UPDATE authenticated_user
SET credit_balance = 0
WHERE id_user = :id_user;

COMMIT;
```
</td>
</tr>
</table>

**Replace a profile picture (US06, US07)**

The controller validates and stores the uploaded file. `User::replaceProfilePicture()` locks the user's row, checks the current blocked and anonymized flags, and updates the stored path in one transaction. This serializes replacements with concurrent updates to the same account. The previous file is deleted after commit. If the replacement fails, the new upload is removed and the previous picture is retained.

**Create an administrator and change permissions (US24, US25)**

`User::createAdmin()` inserts the `users`, `admin` and `admin_permission` rows in one transaction, and `AdminAccountController::updatePermissions` deletes and reinserts the permissions of an administrator in one transaction, so an error never leaves a partial set. Both use READ COMMITTED.

#### 4.2. Single-statement operations (no explicit transaction)

These operations are atomic because each one is a single statement. They run with the default isolation level (READ COMMITTED). The table explains what keeps each one correct under concurrent access.

| Operation | User stories | Concurrency |
|-----------|--------------|-------------|
| Place a bid | US41, US48 | TRIGGER03 locks the auction before reading its highest bid and locks affected account rows in user ID order. A conditional update protects available credit across auctions. TRIGGER09 inserts notifications in the same statement. |
| Resolve the auto-bids | US47 | Runs after a bid is placed or an auto-bid is saved. Each automatic bid is a separate `INSERT INTO bid`, so it goes through the same locks and checks as a manual bid. If a concurrent bid makes it invalid, TRIGGER03 rejects it and the bids already placed are kept. |
| Buy now | US64 | `buy_now` locks the auction (`FOR UPDATE`) before checking its status and highest bid, so only one of several concurrent purchases succeeds. The bid, the closing and the payment succeed or fail together. |
| Close an auction | US50, US53 | The update only matches active auctions. TRIGGER04 selects the winner while the auction row is locked. TRIGGER13 releases the reservation if nobody wins; TRIGGER15 pays the winning bid if there is one; TRIGGER12 creates the closing notifications. |
| Stop an auction | US52, US60 | The update only matches active auctions. TRIGGER13 releases any outstanding bid reservation; TRIGGER12 creates the `auctionStopped` notifications. |
| Notify auctions ending soon | US49 | `notify_auction_ending` skips users who already have an `auctionEnding` notification for the auction. The scheduler does not overlap runs, so each user is notified once per auction. |
| Make a deposit | US45 | `make_deposit` inserts the two records in one statement. TRIGGER02 adds the amount to the current balance on the account row. |
| Make a withdrawal | BR07 | TRIGGER02 debits only if `credit_balance - reserved_balance` covers the withdrawal, using the same account row as bid reservations. |
| Make a payment | US53, US64 | Done by TRIGGER15 inside the statement that closes the auction. TRIGGER02 verifies the winner and winning amount, then debits total and reserved credit together. `payment.id_auction` is UNIQUE, so an auction cannot be paid twice. |
| Register an account | US01, US19, US24 | Only inserts new rows. The UNIQUE constraint on `email` rejects concurrent registrations with the same address. |
| Reset a password | US05, US12 | The conditional `UPDATE ... WHERE used_at IS NULL` is re-evaluated after a concurrent use of the same token, so a token can only be used once. |
| Create an auction | US39 | Only inserts new rows. |

**Place a bid**

```sql
INSERT INTO bid (amount, id_auction, id_bidder)
VALUES (:amount, :id_auction, :id_bidder);
```

**Resolve the auto-bids**

No trigger places automatic bids: they are resolved in PHP by `AutoBidService`, after each manual bid and each time an auto-bid is saved. The database only validates `auto_bid` (TRIGGER01, TRIGGER08) and every resulting `bid`.

- The active auto-bid with the highest limit wins; on a tie, the oldest one. It bids the runner-up's limit plus `min_increment` (or the minimum valid bid, if that is higher), never above its own limit.
- The limit used is `max_amount`, reduced if needed to the user's available credit (BR07) and kept below `buy_now_price` (BR14). Auto-bids of blocked users are ignored.
- The final amount is calculated at once, so at most two automatic bids are inserted each time. The second one is needed when the winner is already leading, because a leader cannot bid again (BR04).
- Auto-bids that can no longer place a valid bid are deactivated (`is_active = FALSE`).

**Buy now**

```sql
SELECT buy_now(CAST(:id_auction AS INTEGER), CAST(:id_user AS INTEGER));
```

The function inserts a bid with `is_buy_now = TRUE` and changes the auction to `ended`. TRIGGER04 then selects that bid as the winner, TRIGGER15 pays it and TRIGGER12 notifies the participants.

```sql
CREATE OR REPLACE FUNCTION buy_now(p_auction INTEGER, p_user INTEGER)
RETURNS INTEGER AS $$
DECLARE
    v_auction auction%ROWTYPE;
    v_highest NUMERIC(12,2);
    v_bid INTEGER;
BEGIN
    SELECT * INTO v_auction
    FROM auction
    WHERE id = p_auction
    FOR UPDATE;

    IF NOT FOUND OR v_auction.status <> 'active' OR CURRENT_TIMESTAMP >= v_auction.end_date THEN
        RAISE EXCEPTION 'This auction is no longer available for Buy Now.';
    END IF;
    IF v_auction.buy_now_price IS NULL THEN
        RAISE EXCEPTION 'Buy Now is not available for this auction.';
    END IF;
    IF v_auction.reserve_price IS NOT NULL AND v_auction.buy_now_price < v_auction.reserve_price THEN
        RAISE EXCEPTION 'The Buy Now price must meet the reserve price.';
    END IF;

    SELECT amount INTO v_highest
    FROM bid
    WHERE id_auction = p_auction
    ORDER BY amount DESC
    LIMIT 1;
    IF v_highest IS NOT NULL AND v_highest >= v_auction.buy_now_price THEN
        RAISE EXCEPTION 'Bidding has already reached the Buy Now price.';
    END IF;
    IF p_user = v_auction.id_owner THEN
        RAISE EXCEPTION 'The auction owner cannot buy their own auction.';
    END IF;

    INSERT INTO bid (amount, id_auction, id_bidder, is_buy_now)
    VALUES (v_auction.buy_now_price, p_auction, p_user, TRUE)
    RETURNING id INTO v_bid;

    UPDATE auction
    SET status = 'ended'
    WHERE id = p_auction;

    RETURN v_bid;
END;
$$ LANGUAGE plpgsql;
```

**Close an auction** (run by a scheduled job for auctions whose `end_date` has passed)

```sql
UPDATE auction
SET status = 'ended'
WHERE status = 'active'
    AND end_date <= CURRENT_TIMESTAMP;
```

TRIGGER04 sets `id_winning_bid` and TRIGGER12 creates the closing notifications. TRIGGER15 pays the winning bid, or TRIGGER13 releases the reservation when there is no winner.

**Stop an auction**

```sql
UPDATE auction
SET status = 'stopped'
WHERE id = :id_auction
    AND status = 'active';
```

TRIGGER12 creates the notifications and TRIGGER13 releases the reservation of the highest bidder.

**Notify auctions ending soon** (run every five minutes by the scheduler, for each active auction that ends within two hours)

```sql
SELECT id_user FROM notify_auction_ending(CAST(:id_auction AS INTEGER));
```

No row changes when the deadline gets close, so a trigger cannot create these notifications. The function creates one `auctionEnding` notification for the owner and each bidder who does not have one yet for that auction, and returns the notified users so that the application can signal them over Reverb.

```sql
CREATE OR REPLACE FUNCTION notify_auction_ending(p_auction INTEGER)
RETURNS TABLE (id_user INTEGER) AS $$
    WITH created_notifications AS (
        INSERT INTO notification (message, creation_date, is_read, type, id_user)
        SELECT format(CASE WHEN recipients.id_user = auction.id_owner
                           THEN 'Your auction %s is ending soon.'
                           ELSE 'The auction %s is ending soon.' END, auction.title),
               CURRENT_TIMESTAMP, FALSE, 'auctionEnding'::NotificationType, recipients.id_user
        FROM notification_recipients(p_auction) AS recipients
        JOIN auction ON auction.id = p_auction
        WHERE NOT EXISTS (
            SELECT 1
            FROM notification
            JOIN auction_notification ON auction_notification.id_notification = notification.id
            WHERE notification.id_user = recipients.id_user
              AND notification.type = 'auctionEnding'
              AND auction_notification.id_auction = p_auction
        )
        RETURNING notification.id, notification.id_user
    ),
    linked_notifications AS (
        INSERT INTO auction_notification (id_notification, id_auction)
        SELECT id, p_auction
        FROM created_notifications
    )
    SELECT created_notifications.id_user
    FROM created_notifications;
$$ LANGUAGE sql;
```

**Make a deposit**

```sql
SELECT make_deposit(CAST(:amount AS NUMERIC), CAST(:id_user AS INTEGER));
```

The `make_deposit(p_amount NUMERIC, p_user_id INTEGER)` function returns `VOID` and uses a CTE to insert the `transaction` and its `deposit` subtype together. Laravel binds the amount and user ID as parameters. When the deposit row is inserted, `process_financial_transaction()` (TRIGGER02) adds the amount to the user's credit balance.

The call is atomic. If either insert or the balance update fails, PostgreSQL rolls back the entire statement. The caller does not need an explicit transaction.

**Make a withdrawal**

```sql
WITH new_transaction AS (
    INSERT INTO transaction (amount, id_user)
    VALUES (:amount, :id_user)
    RETURNING id
)
INSERT INTO withdrawal (id_transaction)
SELECT id FROM new_transaction;
```

**Make a payment** (the same inserts that TRIGGER15 runs when an auction closes with a winner)

```sql
WITH new_transaction AS (
    INSERT INTO transaction (amount, id_user)
    VALUES (:amount, :id_user)
    RETURNING id
)
INSERT INTO payment (id_transaction, id_auction)
SELECT id, :id_auction FROM new_transaction;
```

**Register an account** (for an admin account, the last `INSERT` targets `admin` instead)

```sql
WITH new_user AS (
    INSERT INTO users (name, email, password_hash)
    VALUES (:name, :email, :password_hash)
    RETURNING id
)
INSERT INTO authenticated_user (id_user)
SELECT id FROM new_user;
```

**Reset a password** (if no row is updated, the token is invalid, expired or already used)

```sql
WITH used_token AS (
    UPDATE password_reset_token
    SET used_at = CURRENT_TIMESTAMP
    WHERE token_hash = :token_hash
        AND used_at IS NULL
        AND expires_at > CURRENT_TIMESTAMP
    RETURNING id_user
)
UPDATE users
SET password_hash = :new_password_hash
WHERE id IN (SELECT id_user FROM used_token);
```

**Create an auction** (the `tsvectors` column is filled by the IDX11 triggers)

```sql
WITH new_auction AS (
    INSERT INTO auction (title, description, end_date, start_price, min_increment,
                         reserve_price, buy_now_price, status, id_owner)
    VALUES (:title, :description, :end_date, :start_price, :min_increment,
            :reserve_price, :buy_now_price, :status, :id_owner)
    RETURNING id
),
new_item AS (
    INSERT INTO item (name, description, condition, id_auction, id_category)
    SELECT :item_name, :item_description, :condition, id, :id_category
    FROM new_auction
    RETURNING id
)
INSERT INTO image (path, id_item)
SELECT p, new_item.id
FROM new_item, unnest(:image_paths::TEXT[]) AS p;
```

## Annex A. SQL Code

### A.1. Database schema

The script below initializes a fresh database and drops the existing schema. For an existing database, apply the relevant SQL statements directly. When upgrading bid reservations, install the revised triggers and initialize `reserved_balance` from active leading bids and unpaid winning bids. To install the deposit function, run its `CREATE OR REPLACE FUNCTION make_deposit` definition in the application schema.

Repository file: [schema.sql](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/database/schema.sql)

```sql
DROP SCHEMA IF EXISTS lbaw26162 CASCADE;
CREATE SCHEMA lbaw26162;
SET search_path TO lbaw26162;

-- Domains
CREATE DOMAIN Today AS DATE DEFAULT CURRENT_DATE;
CREATE DOMAIN Now AS TIMESTAMP DEFAULT CURRENT_TIMESTAMP;
CREATE DOMAIN Instant AS TIMESTAMP;
CREATE DOMAIN MoneyValue AS NUMERIC(12,2);
CREATE DOMAIN FilePath AS TEXT;

CREATE TYPE ReportStatus AS ENUM ('pending', 'resolved', 'dismissed');
CREATE TYPE AuctionStatus AS ENUM ('active', 'ended', 'draft', 'stopped');
CREATE TYPE ItemCondition AS ENUM ('new', 'used', 'refurbished');
CREATE TYPE NotificationType AS ENUM ('newBid', 'auctionEnding', 'auctionEnded', 'auctionStopped', 'auctionWon', 'followedDeleted');
CREATE TYPE AdminPermission AS ENUM ('manageUsers', 'manageAuctions', 'manageAdmins');

-- Users
CREATE TABLE users (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    password_hash TEXT,
    google_id TEXT UNIQUE,
    profile_picture FilePath,
    is_blocked BOOLEAN NOT NULL DEFAULT FALSE,
    created_at Today NOT NULL CHECK (created_at <= CURRENT_DATE),
    CHECK (password_hash IS NOT NULL OR google_id IS NOT NULL)
);

CREATE TABLE authenticated_user (
    id_user INTEGER PRIMARY KEY REFERENCES users (id) ON DELETE CASCADE,
    credit_balance MoneyValue NOT NULL DEFAULT 0 CHECK (credit_balance >= 0),
    reserved_balance MoneyValue NOT NULL DEFAULT 0,
    CHECK (reserved_balance >= 0 AND reserved_balance <= credit_balance)
);

CREATE TABLE admin (
    id_user INTEGER PRIMARY KEY REFERENCES users (id) ON DELETE CASCADE
);

-- US25 / FR.041: permissions granted to each administrator account.
CREATE TABLE admin_permission (
    id_admin INTEGER NOT NULL REFERENCES admin (id_user) ON DELETE CASCADE,
    permission AdminPermission NOT NULL,
    PRIMARY KEY (id_admin, permission)
);

CREATE TABLE password_reset_token (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    token_hash TEXT NOT NULL UNIQUE,
    expires_at Instant NOT NULL,
    used_at Instant,
    id_user INTEGER NOT NULL REFERENCES users (id) ON DELETE CASCADE
);

-- Catalog
CREATE TABLE category (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL UNIQUE
);

CREATE TABLE auction (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    start_date Now NOT NULL,
    end_date Instant NOT NULL,
    start_price MoneyValue NOT NULL CHECK (start_price > 0),
    min_increment MoneyValue NOT NULL CHECK (min_increment > 0),
    reserve_price MoneyValue,
    buy_now_price MoneyValue,
    status AuctionStatus NOT NULL DEFAULT 'active',
    extension_count INTEGER NOT NULL DEFAULT 0 CHECK (extension_count >= 0),
    id_owner INTEGER NOT NULL REFERENCES authenticated_user (id_user),
    id_winning_bid INTEGER UNIQUE,
    CHECK (end_date > start_date),
    CHECK (reserve_price IS NULL OR reserve_price >= start_price),
    CHECK (buy_now_price IS NULL OR buy_now_price > start_price),
    CHECK (buy_now_price IS NULL OR reserve_price IS NULL OR buy_now_price >= reserve_price)
);

CREATE TABLE item (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT NOT NULL,
    condition ItemCondition NOT NULL,
    id_auction INTEGER NOT NULL UNIQUE REFERENCES auction (id) ON DELETE CASCADE,
    id_category INTEGER NOT NULL REFERENCES category (id)
);

CREATE TABLE image (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    path FilePath NOT NULL,
    id_item INTEGER NOT NULL REFERENCES item (id) ON DELETE CASCADE
);

-- Bidding
CREATE TABLE bid (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount MoneyValue NOT NULL CHECK (amount > 0),
    bid_date Now NOT NULL CHECK (bid_date <= CURRENT_TIMESTAMP),
    id_auction INTEGER NOT NULL REFERENCES auction (id),
    id_bidder INTEGER REFERENCES authenticated_user (id_user),
    is_buy_now BOOLEAN NOT NULL DEFAULT FALSE
);

ALTER TABLE auction
    ADD CONSTRAINT auction_id_winning_bid_fkey
    FOREIGN KEY (id_winning_bid) REFERENCES bid (id);

CREATE TABLE auto_bid (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    max_amount MoneyValue NOT NULL CHECK (max_amount > 0),
    is_active BOOLEAN NOT NULL DEFAULT FALSE,
    created_at Today NOT NULL CHECK (created_at <= CURRENT_DATE),
    id_user INTEGER NOT NULL REFERENCES authenticated_user (id_user) ON DELETE CASCADE,
    id_auction INTEGER NOT NULL REFERENCES auction (id) ON DELETE CASCADE
);

CREATE TABLE follow_auction (
    id_user INTEGER REFERENCES authenticated_user (id_user) ON DELETE CASCADE,
    id_auction INTEGER REFERENCES auction (id) ON DELETE CASCADE,
    PRIMARY KEY (id_user, id_auction)
);

-- Reports and reviews
CREATE TABLE report (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    reason TEXT NOT NULL,
    report_date Today NOT NULL CHECK (report_date <= CURRENT_DATE),
    status ReportStatus NOT NULL DEFAULT 'pending',
    id_author INTEGER REFERENCES authenticated_user (id_user),
    -- TRAN01: deleting a reported auction keeps its reports for the admins (NULL = auction deleted)
    id_auction INTEGER REFERENCES auction (id) ON DELETE SET NULL,
    id_admin INTEGER REFERENCES admin (id_user)
);

CREATE TABLE review (
    id_author INTEGER REFERENCES authenticated_user (id_user),
    id_auction INTEGER REFERENCES auction (id),
    rating INTEGER NOT NULL CHECK (rating >= 1 AND rating <= 5),
    comment TEXT,
    review_date Today NOT NULL CHECK (review_date <= CURRENT_DATE),
    PRIMARY KEY (id_author, id_auction)
);

-- Notifications
CREATE TABLE notification (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    message TEXT NOT NULL,
    creation_date Now NOT NULL CHECK (creation_date <= CURRENT_TIMESTAMP),
    is_read BOOLEAN NOT NULL DEFAULT FALSE,
    snoozed_until Instant,
    type NotificationType NOT NULL,
    id_user INTEGER NOT NULL REFERENCES authenticated_user (id_user) ON DELETE CASCADE,
    CHECK (snoozed_until IS NULL OR snoozed_until > creation_date)
);

CREATE TABLE bid_notification (
    id_notification INTEGER PRIMARY KEY REFERENCES notification (id) ON DELETE CASCADE,
    id_bid INTEGER NOT NULL REFERENCES bid (id)
);

CREATE TABLE auction_notification (
    id_notification INTEGER PRIMARY KEY REFERENCES notification (id) ON DELETE CASCADE,
    id_auction INTEGER REFERENCES auction (id) ON DELETE SET NULL
);

-- Transactions
CREATE TABLE transaction (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount MoneyValue NOT NULL CHECK (amount > 0),
    transaction_date Today NOT NULL CHECK (transaction_date <= CURRENT_DATE),
    id_user INTEGER NOT NULL REFERENCES authenticated_user (id_user)
);

CREATE TABLE payment (
    id_transaction INTEGER PRIMARY KEY REFERENCES transaction (id) ON DELETE CASCADE,
    id_auction INTEGER NOT NULL UNIQUE REFERENCES auction (id)
);

CREATE TABLE withdrawal (
    id_transaction INTEGER PRIMARY KEY REFERENCES transaction (id) ON DELETE CASCADE
);

CREATE TABLE deposit (
    id_transaction INTEGER PRIMARY KEY REFERENCES transaction (id) ON DELETE CASCADE
);

CREATE INDEX bid_auction_amount_idx ON bid USING btree (id_auction, amount DESC);

CREATE INDEX auction_status_end_idx ON auction USING btree (status, end_date);

CREATE INDEX notification_user_idx ON notification USING btree (id_user, creation_date DESC);

-- Column that stores the computed ts_vector of each auction.
ALTER TABLE auction ADD COLUMN tsvectors TSVECTOR;

-- Builds the weighted document of an auction:
-- title (A), description (B) and the name of its item (C).
CREATE OR REPLACE FUNCTION auction_tsvector(a_id INTEGER, a_title TEXT, a_description TEXT)
RETURNS TSVECTOR AS $$
BEGIN
    RETURN setweight(to_tsvector('english', coalesce(a_title, '')), 'A') ||
           setweight(to_tsvector('english', coalesce(a_description, '')), 'B') ||
           setweight(to_tsvector('english',
               coalesce((SELECT string_agg(name, ' ') FROM item WHERE id_auction = a_id), '')), 'C');
END $$
LANGUAGE plpgsql;

-- Refresh the vector when the title or description of an auction change.
CREATE OR REPLACE FUNCTION auction_search_update() RETURNS TRIGGER AS $$
BEGIN
    NEW.tsvectors = auction_tsvector(NEW.id, NEW.title, NEW.description);
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER auction_search_update
    BEFORE INSERT OR UPDATE OF title, description ON auction
    FOR EACH ROW
    EXECUTE FUNCTION auction_search_update();

-- Refresh the vector of the auction when its item is created, renamed or deleted.
CREATE OR REPLACE FUNCTION item_search_update() RETURNS TRIGGER AS $$
DECLARE
    v_auction_id INTEGER;
BEGIN
    IF TG_OP = 'DELETE' THEN
        v_auction_id := OLD.id_auction;
    ELSE
        v_auction_id := NEW.id_auction;
    END IF;

    UPDATE auction
    SET tsvectors = auction_tsvector(id, title, description)
    WHERE id = v_auction_id;

    IF TG_OP = 'DELETE' THEN
        RETURN OLD;
    ELSE
        RETURN NEW;
    END IF;
END $$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS item_search_update ON item;
CREATE TRIGGER item_search_update
    AFTER INSERT OR UPDATE OF name OR DELETE ON item
    FOR EACH ROW
    EXECUTE FUNCTION item_search_update();

CREATE INDEX auction_search_idx ON auction USING GIN (tsvectors);

-- BR01: nobody can bid (or configure an auto bid) on their own auction.
-- The column holding the bidder is passed as trigger argument.
CREATE OR REPLACE FUNCTION a_forbid_owner_bidding() RETURNS TRIGGER AS $$
DECLARE
    bidder INTEGER;
BEGIN
    bidder := (to_jsonb(NEW) ->> TG_ARGV[0])::INTEGER;
    IF EXISTS (SELECT 1 FROM auction WHERE id = NEW.id_auction AND id_owner = bidder) THEN
        RAISE EXCEPTION 'The owner of an auction cannot bid on it.';
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER a_forbid_owner_bid
    BEFORE INSERT OR UPDATE ON bid
    FOR EACH ROW
    EXECUTE FUNCTION a_forbid_owner_bidding('id_bidder');

CREATE TRIGGER a_forbid_owner_auto_bid
    BEFORE INSERT OR UPDATE ON auto_bid
    FOR EACH ROW
    EXECUTE FUNCTION a_forbid_owner_bidding('id_user');

-- BR02 and BR03: no self-reviews; only bidders of ended auctions can review.
CREATE OR REPLACE FUNCTION check_review() RETURNS TRIGGER AS $$
DECLARE
    v_status AuctionStatus;
    v_owner INTEGER;
BEGIN
    SELECT status, id_owner INTO v_status, v_owner FROM auction WHERE id = NEW.id_auction;
    IF v_owner = NEW.id_author THEN
        RAISE EXCEPTION 'The owner of an auction cannot review it.';
    END IF;
    IF v_status <> 'ended' THEN
        RAISE EXCEPTION 'Only ended auctions can be reviewed.';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM bid WHERE id_auction = NEW.id_auction AND id_bidder = NEW.id_author) THEN
        RAISE EXCEPTION 'Only users who bid on an auction can review it.';
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER check_review
    BEFORE INSERT OR UPDATE ON review
    FOR EACH ROW
    EXECUTE FUNCTION check_review();

-- BR04 and BR07: a bid must target an open auction, respect the minimum
-- increment and be covered by available credit. The current leader cannot bid again.
CREATE OR REPLACE FUNCTION b_check_bid() RETURNS TRIGGER AS $$
DECLARE
    v_auction auction%ROWTYPE;
    v_highest NUMERIC(12,2);
    v_leader INTEGER;
    v_is_buy_now BOOLEAN;
    v_reservation NUMERIC(12,2);
BEGIN
    SELECT * INTO v_auction FROM auction WHERE id = NEW.id_auction FOR UPDATE;

    IF v_auction.status <> 'active' OR CURRENT_TIMESTAMP >= v_auction.end_date THEN
        RAISE EXCEPTION 'Bids can only be placed on active auctions that have not ended.';
    END IF;

    v_is_buy_now := NEW.is_buy_now;

    IF v_is_buy_now THEN
        IF v_auction.buy_now_price IS NULL OR NEW.amount <> v_auction.buy_now_price THEN
            RAISE EXCEPTION 'The bid must match the Buy Now price.';
        END IF;
        IF v_auction.reserve_price IS NOT NULL AND NEW.amount < v_auction.reserve_price THEN
            RAISE EXCEPTION 'The Buy Now price must meet the reserve price.';
        END IF;
    ELSIF v_auction.buy_now_price IS NOT NULL AND NEW.amount >= v_auction.buy_now_price THEN
        RAISE EXCEPTION 'Use Buy Now to purchase at the listed price.';
    END IF;

    SELECT b.amount, b.id_bidder INTO v_highest, v_leader
    FROM bid AS b
    WHERE b.id_auction = NEW.id_auction
    ORDER BY b.amount DESC
    LIMIT 1;

    IF v_leader = NEW.id_bidder AND NOT v_is_buy_now THEN
        RAISE EXCEPTION 'You are already the highest bidder.';
    END IF;

    IF v_is_buy_now THEN
        IF v_highest IS NOT NULL AND NEW.amount <= v_highest THEN
            RAISE EXCEPTION 'Bidding has already reached the Buy Now price.';
        END IF;
    ELSE
        IF v_highest IS NULL THEN
            IF NEW.amount < v_auction.start_price THEN
                RAISE EXCEPTION 'The first bid must be at least the start price.';
            END IF;
        ELSIF NEW.amount < v_highest + v_auction.min_increment THEN
            RAISE EXCEPTION 'A bid must exceed the highest bid by at least the minimum increment.';
        END IF;
    END IF;

    -- Lock both accounts in ID order when the reservation moves between bidders.
    PERFORM au.id_user FROM authenticated_user AS au
    WHERE au.id_user IN (NEW.id_bidder, v_leader)
    ORDER BY au.id_user
    FOR NO KEY UPDATE;

    IF NEW.id_bidder IS NULL THEN
        RAISE EXCEPTION 'A new bid must have a bidder.';
    END IF;

    v_reservation := NEW.amount;
    IF v_is_buy_now AND v_leader = NEW.id_bidder THEN
        v_reservation := NEW.amount - v_highest;
    END IF;

    UPDATE authenticated_user
    SET reserved_balance = reserved_balance + v_reservation
    WHERE id_user = NEW.id_bidder AND credit_balance - reserved_balance >= v_reservation;
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Insufficient available credit balance to place this bid.';
    END IF;

    IF v_leader IS NOT NULL AND v_leader <> NEW.id_bidder THEN
        UPDATE authenticated_user
        SET reserved_balance = reserved_balance - v_highest
        WHERE id_user = v_leader;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER b_check_bid
    BEFORE INSERT ON bid
    FOR EACH ROW
    EXECUTE FUNCTION b_check_bid();

-- BR05: the winning bid belongs to the auction, the auction has ended and
-- the reserve price (if any) was reached.
CREATE OR REPLACE FUNCTION a_check_winning_bid() RETURNS TRIGGER AS $$
DECLARE
    v_amount NUMERIC(12,2);
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.status = 'active' AND NEW.status = 'ended' THEN
            -- The auction row is locked; choose the winner from the latest bids.
            SELECT b.id INTO NEW.id_winning_bid
            FROM bid AS b
            WHERE b.id_auction = NEW.id
              AND (NEW.reserve_price IS NULL OR b.amount >= NEW.reserve_price)
            ORDER BY b.amount DESC
            LIMIT 1;
        ELSIF OLD.status IN ('ended', 'stopped')
            AND (NEW.status <> OLD.status OR NEW.id_winning_bid IS DISTINCT FROM OLD.id_winning_bid)
            AND EXISTS (SELECT 1 FROM bid WHERE id_auction = OLD.id) THEN
            RAISE EXCEPTION 'A closed auction with bids cannot be reopened or have its winner changed.';
        END IF;
    END IF;

    IF NEW.id_winning_bid IS NOT NULL THEN
        IF NEW.status <> 'ended' THEN
            RAISE EXCEPTION 'A winning bid can only be set when the auction has ended.';
        END IF;
        SELECT amount INTO v_amount FROM bid WHERE id = NEW.id_winning_bid AND id_auction = NEW.id;
        IF NOT FOUND THEN
            RAISE EXCEPTION 'The winning bid must belong to the same auction.';
        END IF;
        IF NEW.reserve_price IS NOT NULL AND v_amount < NEW.reserve_price THEN
            RAISE EXCEPTION 'The winning bid does not reach the reserve price.';
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER a_check_winning_bid
    BEFORE INSERT OR UPDATE ON auction
    FOR EACH ROW
    EXECUTE FUNCTION a_check_winning_bid();

CREATE OR REPLACE FUNCTION release_closed_auction_credit() RETURNS TRIGGER AS $$
DECLARE
    v_leader INTEGER;
    v_amount NUMERIC(12,2);
BEGIN
    SELECT b.id_bidder, b.amount INTO v_leader, v_amount
    FROM bid AS b
    WHERE b.id_auction = NEW.id
    ORDER BY b.amount DESC
    LIMIT 1;

    UPDATE authenticated_user
    SET reserved_balance = reserved_balance - v_amount
    WHERE id_user = v_leader;
    RETURN NULL;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER release_closed_auction_credit
    AFTER UPDATE ON auction
    FOR EACH ROW
    WHEN (OLD.status = 'active' AND NEW.status IN ('ended', 'stopped') AND NEW.id_winning_bid IS NULL)
    EXECUTE FUNCTION release_closed_auction_credit();

CREATE OR REPLACE FUNCTION settle_closed_auction_payment() RETURNS TRIGGER AS $$
DECLARE
    v_user INTEGER;
    v_amount NUMERIC(12,2);
    v_transaction INTEGER;
BEGIN
    SELECT id_bidder, amount INTO v_user, v_amount
    FROM bid
    WHERE id = NEW.id_winning_bid;

    INSERT INTO transaction (amount, id_user)
    VALUES (v_amount, v_user)
    RETURNING id INTO v_transaction;

    INSERT INTO payment (id_transaction, id_auction)
    VALUES (v_transaction, NEW.id);

    RETURN NULL;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER settle_closed_auction_payment
    AFTER UPDATE ON auction
    FOR EACH ROW
    WHEN (OLD.status = 'active' AND NEW.status = 'ended' AND NEW.id_winning_bid IS NOT NULL)
    EXECUTE FUNCTION settle_closed_auction_payment();

-- BR06: an auction with bids cannot be deleted, edited or switched to draft.
-- end_date, status 'ended'/'stopped' and id_winning_bid stay writable because
-- they are changed by the system (anti-sniping, closing, moderation).
CREATE OR REPLACE FUNCTION restrict_auction_change() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        IF EXISTS (SELECT 1 FROM bid WHERE id_auction = OLD.id) THEN
            RAISE EXCEPTION 'An auction with bids cannot be deleted.';
        END IF;
        RETURN OLD;
    END IF;

    IF EXISTS (SELECT 1 FROM bid WHERE id_auction = OLD.id) AND (
           NEW.title IS DISTINCT FROM OLD.title
        OR NEW.description IS DISTINCT FROM OLD.description
        OR NEW.start_date IS DISTINCT FROM OLD.start_date
        OR NEW.start_price IS DISTINCT FROM OLD.start_price
        OR NEW.min_increment IS DISTINCT FROM OLD.min_increment
        OR NEW.reserve_price IS DISTINCT FROM OLD.reserve_price
        OR NEW.buy_now_price IS DISTINCT FROM OLD.buy_now_price
        OR (NEW.status = 'draft' AND OLD.status <> 'draft')
    ) THEN
        RAISE EXCEPTION 'An auction with bids cannot be edited.';
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER restrict_auction_change
    BEFORE UPDATE OR DELETE ON auction
    FOR EACH ROW
    EXECUTE FUNCTION restrict_auction_change();

-- BR08 (BR.104): a bid placed in the last 15 minutes of an active auction
-- that has not ended extends end_date by 30 minutes; extension_count is incremented.
CREATE OR REPLACE FUNCTION extend_auction()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.is_buy_now THEN
        RETURN NULL;
    END IF;

    UPDATE auction
    SET end_date = end_date + INTERVAL '30 minutes', extension_count = extension_count + 1
    WHERE id = NEW.id_auction
        AND status = 'active'
        AND CURRENT_TIMESTAMP < end_date
        AND CURRENT_TIMESTAMP >= end_date - INTERVAL '15 minutes';
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER extend_auction
    AFTER INSERT ON bid
    FOR EACH ROW
    EXECUTE FUNCTION extend_auction();

-- BR10: nobody can report their own auction.
CREATE OR REPLACE FUNCTION forbid_self_report() RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM auction WHERE id = NEW.id_auction AND id_owner = NEW.id_author) THEN
        RAISE EXCEPTION 'A user cannot report their own auction.';
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER forbid_self_report
    BEFORE INSERT OR UPDATE ON report
    FOR EACH ROW
    EXECUTE FUNCTION forbid_self_report();

-- BR07: an active auto bid must be covered by the user's credit balance.
CREATE OR REPLACE FUNCTION check_auto_bid_balance() RETURNS TRIGGER AS $$
DECLARE
    v_balance NUMERIC(12,2);
BEGIN
    IF NEW.is_active THEN
        SELECT credit_balance - reserved_balance INTO v_balance FROM authenticated_user WHERE id_user = NEW.id_user;
        IF v_balance < NEW.max_amount THEN
            RAISE EXCEPTION 'Insufficient credit balance to activate this auto bid.';
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

CREATE TRIGGER check_auto_bid_balance
    BEFORE INSERT OR UPDATE ON auto_bid
    FOR EACH ROW
    EXECUTE FUNCTION check_auto_bid_balance();

-- Generalizations {disjoint, complete} (see A5): every supertype row must have
-- exactly one subtype row. The trigger arguments are the key column of the
-- table where the trigger is defined, followed by the 'subtype.key_column'
-- pairs. Constraint triggers are DEFERRED, so supertype and subtype rows can be
-- inserted in any order inside the same transaction.
CREATE OR REPLACE FUNCTION check_generalization() RETURNS TRIGGER AS $$
DECLARE
    v_key INTEGER;
    v_count INTEGER := 0;
    v_found BOOLEAN;
    v_parts TEXT[];
BEGIN
    v_key := (to_jsonb(NEW) ->> TG_ARGV[0])::INTEGER;
    FOR i IN 1 .. TG_NARGS - 1 LOOP
        v_parts := string_to_array(TG_ARGV[i], '.');
        EXECUTE format('SELECT EXISTS (SELECT 1 FROM %I WHERE %I = $1)', v_parts[1], v_parts[2])
            INTO v_found USING v_key;
        IF v_found THEN
            v_count := v_count + 1;
        END IF;
    END LOOP;
    IF v_count <> 1 THEN
        RAISE EXCEPTION 'Row % of % must belong to exactly one subtype.', v_key, TG_TABLE_NAME;
    END IF;
    RETURN NULL;
END $$
LANGUAGE plpgsql;

-- User -> AuthenticatedUser, Admin
CREATE CONSTRAINT TRIGGER user_generalization AFTER INSERT ON users
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id', 'authenticated_user.id_user', 'admin.id_user');
CREATE CONSTRAINT TRIGGER authenticated_user_generalization AFTER INSERT ON authenticated_user
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_user', 'authenticated_user.id_user', 'admin.id_user');
CREATE CONSTRAINT TRIGGER admin_generalization AFTER INSERT ON admin
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_user', 'authenticated_user.id_user', 'admin.id_user');

-- Notification -> BidNotification, AuctionNotification
CREATE CONSTRAINT TRIGGER notification_generalization AFTER INSERT ON notification
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id', 'bid_notification.id_notification', 'auction_notification.id_notification');
CREATE CONSTRAINT TRIGGER bid_notification_generalization AFTER INSERT ON bid_notification
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_notification', 'bid_notification.id_notification', 'auction_notification.id_notification');
CREATE CONSTRAINT TRIGGER auction_notification_generalization AFTER INSERT ON auction_notification
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_notification', 'bid_notification.id_notification', 'auction_notification.id_notification');

-- Transaction -> Payment, Withdrawal, Deposit
CREATE CONSTRAINT TRIGGER transaction_generalization AFTER INSERT ON transaction
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id', 'payment.id_transaction', 'withdrawal.id_transaction', 'deposit.id_transaction');
CREATE CONSTRAINT TRIGGER payment_generalization AFTER INSERT ON payment
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_transaction', 'payment.id_transaction', 'withdrawal.id_transaction', 'deposit.id_transaction');
CREATE CONSTRAINT TRIGGER withdrawal_generalization AFTER INSERT ON withdrawal
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_transaction', 'payment.id_transaction', 'withdrawal.id_transaction', 'deposit.id_transaction');
CREATE CONSTRAINT TRIGGER deposit_generalization AFTER INSERT ON deposit
    DEFERRABLE INITIALLY DEFERRED FOR EACH ROW
    EXECUTE FUNCTION check_generalization('id_transaction', 'payment.id_transaction', 'withdrawal.id_transaction', 'deposit.id_transaction');

-- FINANCIAL TRIGGERS (BR07)
-- Process deposits, withdrawals, and payments to update the user's credit balance.
CREATE OR REPLACE FUNCTION process_financial_transaction() RETURNS TRIGGER AS $$
DECLARE
    v_amount NUMERIC(12,2);
    v_user INTEGER;
BEGIN
    SELECT amount, id_user INTO v_amount, v_user 
    FROM transaction WHERE id = NEW.id_transaction;
    
    IF TG_TABLE_NAME = 'withdrawal' THEN
        UPDATE authenticated_user
        SET credit_balance = credit_balance - v_amount
        WHERE id_user = v_user AND credit_balance - reserved_balance >= v_amount;
        IF NOT FOUND THEN
            RAISE EXCEPTION 'Insufficient available funds to complete the withdrawal (BR07).';
        END IF;
    ELSIF TG_TABLE_NAME = 'payment' THEN
        IF NOT EXISTS (
            SELECT 1 FROM auction AS a
            JOIN bid AS b ON b.id = a.id_winning_bid
            WHERE a.id = NEW.id_auction AND a.status = 'ended'
              AND b.id_bidder = v_user AND b.amount = v_amount
        ) THEN
            RAISE EXCEPTION 'Payment must match the winning bidder and amount.';
        END IF;
        UPDATE authenticated_user
        SET credit_balance = credit_balance - v_amount,
            reserved_balance = reserved_balance - v_amount
        WHERE id_user = v_user AND reserved_balance >= v_amount;
        IF NOT FOUND THEN
            RAISE EXCEPTION 'The winning bid has no funds reserved for payment.';
        END IF;
    ELSIF TG_TABLE_NAME = 'deposit' THEN
        UPDATE authenticated_user 
        SET credit_balance = credit_balance + v_amount 
        WHERE id_user = v_user;
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER process_withdrawal_trigger
    AFTER INSERT ON withdrawal
    FOR EACH ROW EXECUTE FUNCTION process_financial_transaction();

CREATE TRIGGER process_payment_trigger
    AFTER INSERT ON payment
    FOR EACH ROW EXECUTE FUNCTION process_financial_transaction();

CREATE TRIGGER process_deposit_trigger
    AFTER INSERT ON deposit
    FOR EACH ROW EXECUTE FUNCTION process_financial_transaction();

-- US45: record a deposit; the existing trigger updates the balance.
CREATE OR REPLACE FUNCTION make_deposit(p_amount NUMERIC, p_user_id INTEGER)
RETURNS VOID AS $$
    WITH new_transaction AS (
        INSERT INTO "transaction" (amount, id_user)
        VALUES (p_amount, p_user_id)
        RETURNING id
    )
    INSERT INTO deposit (id_transaction)
    SELECT id FROM new_transaction;
$$ LANGUAGE sql;

-- US64: the bid flag identifies Buy Now to the bid trigger; closing the auction
-- creates its payment and debits the reserved credit.
CREATE OR REPLACE FUNCTION buy_now(p_auction INTEGER, p_user INTEGER)
RETURNS INTEGER AS $$
DECLARE
    v_auction auction%ROWTYPE;
    v_highest NUMERIC(12,2);
    v_bid INTEGER;
BEGIN
    SELECT * INTO v_auction
    FROM auction
    WHERE id = p_auction
    FOR UPDATE;

    IF NOT FOUND OR v_auction.status <> 'active' OR CURRENT_TIMESTAMP >= v_auction.end_date THEN
        RAISE EXCEPTION 'This auction is no longer available for Buy Now.';
    END IF;
    IF v_auction.buy_now_price IS NULL THEN
        RAISE EXCEPTION 'Buy Now is not available for this auction.';
    END IF;
    IF v_auction.reserve_price IS NOT NULL AND v_auction.buy_now_price < v_auction.reserve_price THEN
        RAISE EXCEPTION 'The Buy Now price must meet the reserve price.';
    END IF;

    SELECT amount INTO v_highest
    FROM bid
    WHERE id_auction = p_auction
    ORDER BY amount DESC
    LIMIT 1;
    IF v_highest IS NOT NULL AND v_highest >= v_auction.buy_now_price THEN
        RAISE EXCEPTION 'Bidding has already reached the Buy Now price.';
    END IF;
    IF p_user = v_auction.id_owner THEN
        RAISE EXCEPTION 'The auction owner cannot buy their own auction.';
    END IF;

    INSERT INTO bid (amount, id_auction, id_bidder, is_buy_now)
    VALUES (v_auction.buy_now_price, p_auction, p_user, TRUE)
    RETURNING id INTO v_bid;

    UPDATE auction
    SET status = 'ended'
    WHERE id = p_auction;

    RETURN v_bid;
END;
$$ LANGUAGE plpgsql;

-- NOTIFICATION TRIGGERS
-- BR13 (US63): a new notification inherits the snooze its user set on that notification type,
-- so a snoozed type stays hidden until snoozed_until passes, including the notifications that arrive meanwhile.
CREATE OR REPLACE FUNCTION inherit_notification_snooze()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.snoozed_until IS NULL THEN
        SELECT max(snoozed_until) INTO NEW.snoozed_until
        FROM notification
        WHERE id_user = NEW.id_user
            AND type = NEW.type
            AND snoozed_until > CURRENT_TIMESTAMP;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER inherit_notification_snooze
    BEFORE INSERT ON notification
    FOR EACH ROW
    EXECUTE FUNCTION inherit_notification_snooze();

-- Notify the auction owner and the other bidders when a new bid is placed.
CREATE OR REPLACE FUNCTION notification_recipients(p_auction INTEGER, p_exclude_user INTEGER DEFAULT NULL)
RETURNS TABLE (id_user INTEGER) AS $$
    SELECT r.id_user
    FROM (
        SELECT auction.id_owner AS id_user
        FROM auction
        WHERE auction.id = p_auction
        UNION
        SELECT bid.id_bidder AS id_user
        FROM bid
        WHERE bid.id_auction = p_auction
          AND bid.id_bidder IS NOT NULL
    ) AS r
    JOIN users ON users.id = r.id_user
    WHERE users.is_blocked = FALSE
      AND (p_exclude_user IS NULL OR r.id_user <> p_exclude_user);
$$ LANGUAGE sql;

CREATE OR REPLACE FUNCTION notify_new_bid() RETURNS TRIGGER AS $$
DECLARE
    v_owner INTEGER;
    v_title TEXT;
BEGIN
    SELECT id_owner, title INTO v_owner, v_title FROM auction WHERE id = NEW.id_auction;

    IF v_owner = NEW.id_bidder THEN
        RETURN NEW;
    END IF;

    WITH created_notifications AS (
        INSERT INTO notification (message, creation_date, is_read, type, id_user)
        SELECT format('A new bid has been placed on the auction "%s".', v_title), CURRENT_TIMESTAMP, FALSE, 'newBid'::NotificationType, id_user
        FROM notification_recipients(NEW.id_auction, NEW.id_bidder)
        RETURNING id
    )
    INSERT INTO bid_notification (id_notification, id_bid)
    SELECT id, NEW.id
    FROM created_notifications;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_new_bid
    AFTER INSERT ON bid
    FOR EACH ROW EXECUTE FUNCTION notify_new_bid();

-- Notify the owner and bidders whenever an active auction ends or is stopped.
CREATE OR REPLACE FUNCTION notify_auction_status_change() RETURNS TRIGGER AS $$
BEGIN
    WITH active_recipients AS (
        SELECT
            recipients.id_user,
            CASE
                WHEN NEW.status = 'stopped'
                    THEN 'An auction you own or participate in was stopped by an administrator.'
                WHEN recipients.id_user = winner.id_bidder
                    THEN format('You won the auction %s.', NEW.title)
                WHEN recipients.id_user = NEW.id_owner
                    THEN format('Your auction %s has ended.', NEW.title)
                ELSE format('The auction %s has ended.', NEW.title)
            END AS message,
            CASE
                WHEN NEW.status = 'stopped' THEN 'auctionStopped'::NotificationType
                WHEN recipients.id_user = winner.id_bidder
                    THEN 'auctionWon'::NotificationType
                ELSE 'auctionEnded'::NotificationType
            END AS type
        FROM notification_recipients(NEW.id, NULL) AS recipients
        LEFT JOIN bid AS winner ON winner.id = NEW.id_winning_bid
    ),
    created_notifications AS (
        INSERT INTO notification (message, creation_date, is_read, type, id_user)
        SELECT message, CURRENT_TIMESTAMP, FALSE, type, id_user
        FROM active_recipients
        RETURNING id
    )
    INSERT INTO auction_notification (id_notification, id_auction)
    SELECT id, NEW.id
    FROM created_notifications;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_auction_status_change
    AFTER UPDATE OF status ON auction
    FOR EACH ROW
    WHEN (OLD.status = 'active' AND NEW.status IN ('ended', 'stopped'))
    EXECUTE FUNCTION notify_auction_status_change();

-- US51 / TRAN01: tell the followers of an auction that its owner deleted it.
-- Runs before the delete so it can read follow_auction; the FK then sets auction_notification.id_auction to NULL.
CREATE OR REPLACE FUNCTION notify_followed_deleted() RETURNS TRIGGER AS $$
BEGIN
    WITH created_notifications AS (
        INSERT INTO notification (message, creation_date, is_read, type, id_user)
        SELECT format('The auction %s you follow was deleted.', OLD.title), CURRENT_TIMESTAMP, FALSE,
               'followedDeleted'::NotificationType, follow_auction.id_user
        FROM follow_auction
        JOIN users ON users.id = follow_auction.id_user
        WHERE follow_auction.id_auction = OLD.id
          AND users.is_blocked = FALSE
        RETURNING id
    )
    INSERT INTO auction_notification (id_notification, id_auction)
    SELECT id, OLD.id
    FROM created_notifications;

    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

-- Named after restrict_auction_change so that one refuses auctions with bids first (BR06).
CREATE TRIGGER trigger_notify_followed_deleted
    BEFORE DELETE ON auction
    FOR EACH ROW EXECUTE FUNCTION notify_followed_deleted();

-- US49: notify the owner and bidders of an auction that ends soon, once each.
-- Nothing changes in the database as the end gets close, so the scheduler calls this instead of a trigger.
CREATE OR REPLACE FUNCTION notify_auction_ending(p_auction INTEGER)
RETURNS TABLE (id_user INTEGER) AS $$
    WITH created_notifications AS (
        INSERT INTO notification (message, creation_date, is_read, type, id_user)
        SELECT format(CASE WHEN recipients.id_user = auction.id_owner
                           THEN 'Your auction %s is ending soon.'
                           ELSE 'The auction %s is ending soon.' END, auction.title),
               CURRENT_TIMESTAMP, FALSE, 'auctionEnding'::NotificationType, recipients.id_user
        FROM notification_recipients(p_auction) AS recipients
        JOIN auction ON auction.id = p_auction
        WHERE NOT EXISTS (
            SELECT 1
            FROM notification
            JOIN auction_notification ON auction_notification.id_notification = notification.id
            WHERE notification.id_user = recipients.id_user
              AND notification.type = 'auctionEnding'
              AND auction_notification.id_auction = p_auction
        )
        RETURNING notification.id, notification.id_user
    ),
    linked_notifications AS (
        INSERT INTO auction_notification (id_notification, id_auction)
        SELECT id, p_auction
        FROM created_notifications
    )
    SELECT created_notifications.id_user
    FROM created_notifications;
$$ LANGUAGE sql;
```

### A.2. Database population

Repository file: [populate.sql](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/database/populate.sql). Outside the tests, the seeder also loads extra demonstration auctions from [demo.sql](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/database/demo.sql).

```sql
-----------------------------------------
-- Populate the database
-- Run after the schema script. Everything runs in a single transaction
-- because the generalization constraint triggers are deferred to COMMIT.
-----------------------------------------

SET search_path TO lbaw26162;

BEGIN;

-- every account uses the password 1234 php -r 'echo password_hash("1234", PASSWORD_BCRYPT, ["cost" => 12]), "\n";'
INSERT INTO users (id, name, email, password_hash, google_id, profile_picture, is_blocked, created_at) OVERRIDING SYSTEM VALUE VALUES
(1, 'David Ferreira'  , 'd@d.d'      , '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 300),
(2, 'Pedro Ferreira'  , 'pedro@d.d'  , '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 280),
(3, 'Artur Ferreira'  , 'artur@d.d'  , '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 260),
(4, 'Adan Ferreira'   , 'adan@d.d'   , '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 240),
(5, 'Sara Ferreira'   , 'sara@d.d'   , '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 220),
(6, 'Sandra Ferreira' , 'sandra@d.d' , '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 200),
(7, 'Cátia Ferreira'  , 'catia@d.d'  , '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 180),
(8, 'Mariana Ferreira', 'mariana@d.d', '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 160),
(9, 'Inês Ferreira'   , 'ines@d.d'   , '$2y$12$mJyJCcpCbq5xRyhwVHUH6eELXhNFFu9WRpyEH0PWRfawZlp8nBZCy', NULL, NULL, FALSE, CURRENT_DATE - 140);

INSERT INTO admin (id_user) VALUES (1), (2);
INSERT INTO admin_permission (id_admin, permission) VALUES
    (1, 'manageUsers'), (1, 'manageAuctions'), (1, 'manageAdmins'),
    (2, 'manageUsers'), (2, 'manageAuctions'), (2, 'manageAdmins');
INSERT INTO authenticated_user (id_user) VALUES (3), (4), (5), (6), (7), (8), (9);


INSERT INTO transaction (id, amount, transaction_date, id_user) OVERRIDING SYSTEM VALUE VALUES
(1, 1000.00, CURRENT_DATE - 30, 3),
(2,  900.00, CURRENT_DATE - 28, 4),
(3,  800.00, CURRENT_DATE - 25, 5),
(4,  700.00, CURRENT_DATE - 20, 6),
(5,  600.00, CURRENT_DATE - 15, 7),
(6,  500.00, CURRENT_DATE - 10, 8);

INSERT INTO deposit (id_transaction) VALUES (1), (2), (3), (4), (5), (6);
SELECT setval(pg_get_serial_sequence('transaction', 'id'), 6);

-- token hashes: php -r 'echo hash("sha256", "reset-d"), "\n";'   (and "reset-d1")
INSERT INTO password_reset_token (id, token_hash, expires_at, used_at, id_user) OVERRIDING SYSTEM VALUE VALUES
(1, '48bab52ac7064af94d69a241b83077e8c20169a3d17fc986e54a41babf884b1f', CURRENT_TIMESTAMP + INTERVAL '1 hour'                    , NULL                                                  , 4),
(2, '285dd7940f6dc412be30a1b4975fa2ebbc38677648d06a85b65dae44e4b23678', CURRENT_TIMESTAMP - INTERVAL '1 day' + INTERVAL '1 hour', CURRENT_TIMESTAMP - INTERVAL '1 day' + INTERVAL '10 minutes', 6);

INSERT INTO category (id, name) OVERRIDING SYSTEM VALUE VALUES
(1, 'Watches & Accessories'), (2, 'Computers & Gaming'), (3, 'Antiques & Decor'), (4, 'Bikes & Fitness'),
(5, 'Instruments & Vinyl'), (6, 'Fashion & Shoes'), (7, 'Appliances');

-- auctions 7 and 8 start active so they can receive bids; they are closed below
INSERT INTO auction (id, title, description, start_date, end_date, start_price, min_increment, reserve_price, buy_now_price, status, id_owner) OVERRIDING SYSTEM VALUE VALUES
(1 , 'Seiko Presage Automatic'     , 'Blue dial dress watch, sapphire crystal, box and papers included.'      , CURRENT_TIMESTAMP - INTERVAL '2 days' , CURRENT_TIMESTAMP + INTERVAL '4 days', 180, 10, 250 , 500 , 'active' , 3),
(2 , 'Custom Gaming PC RTX 3070'   , 'Ryzen 7, 32GB RAM, 1TB NVMe, runs everything at 1440p.'                 , CURRENT_TIMESTAMP - INTERVAL '1 day'  , CURRENT_TIMESTAMP + INTERVAL '5 days', 600, 25, 800 , 1400, 'active' , 3),
(3 , 'Victorian Mantel Clock'      , 'Black slate clock from the 1890s, keeps time, chimes on the hour.'      , CURRENT_TIMESTAMP - INTERVAL '3 days' , CURRENT_TIMESTAMP + INTERVAL '2 days', 90 , 5 , NULL, NULL, 'active' , 4),
(4 , 'Specialized Road Bike'       , 'Carbon fork, Shimano 105 groupset, size 54, serviced last month.'       , CURRENT_TIMESTAMP - INTERVAL '1 day'  , CURRENT_TIMESTAMP + INTERVAL '6 days', 400, 20, NULL, 900 , 'active' , 4),
(5 , 'Fender Stratocaster Mexico'  , 'Sunburst finish, new strings, small dent on the back.'                  , CURRENT_TIMESTAMP - INTERVAL '2 days' , CURRENT_TIMESTAMP + INTERVAL '3 days', 350, 15, 450 , NULL, 'active' , 5),
(6 , 'Levi''s Trucker Denim Jacket', 'Size L, classic blue wash, barely worn.'                                , CURRENT_TIMESTAMP                     , CURRENT_TIMESTAMP + INTERVAL '7 days', 25 , 5 , NULL, 70  , 'active' , 5),
(7 , 'KitchenAid Stand Mixer'      , 'Red, 4.8L bowl, includes whisk, hook and paddle.'                       , CURRENT_TIMESTAMP - INTERVAL '10 days', CURRENT_TIMESTAMP + INTERVAL '1 day' , 120, 10, NULL, NULL, 'active' , 6),
(8 , 'Steam Deck 512GB'            , 'Comes with the original case and charger, screen protector applied.'    , CURRENT_TIMESTAMP - INTERVAL '10 days', CURRENT_TIMESTAMP + INTERVAL '1 day' , 250, 10, 280 , NULL, 'active' , 6),
(9 , 'Box of Jazz Vinyl LPs'       , 'Around forty records: Coltrane, Davis, Monk. Sleeves worn, discs clean.', CURRENT_TIMESTAMP + INTERVAL '1 day'  , CURRENT_TIMESTAMP + INTERVAL '8 days', 80 , 5 , NULL, NULL, 'draft'  , 7),
(10, 'Teak Coffee Table'           , 'Danish design from the 60s, some water marks on top.'                   , CURRENT_TIMESTAMP - INTERVAL '2 days' , CURRENT_TIMESTAMP + INTERVAL '5 days', 100, 10, NULL, NULL, 'stopped', 7),
(11, 'Dumbbell Set 2x20kg'         , 'Adjustable cast iron dumbbells with case.'                              , CURRENT_TIMESTAMP - INTERVAL '1 day'  , CURRENT_TIMESTAMP + INTERVAL '3 days', 40 , 5 , NULL, 90  , 'active' , 8),
(12, 'Nespresso Vertuo Machine'    , 'Used for six months, descaled, works perfectly.'                        , CURRENT_TIMESTAMP - INTERVAL '20 days', CURRENT_TIMESTAMP - INTERVAL '5 days', 30 , 5 , NULL, NULL, 'ended'  , 8);

INSERT INTO item (id, name, description, condition, id_auction, id_category) OVERRIDING SYSTEM VALUE VALUES
(1 , 'Seiko Presage'    , 'Steel case, automatic movement.'      , 'used'       , 1 , 1),
(2 , 'Gaming PC'        , 'Tower, power cable and Wi-Fi antenna.', 'used'       , 2 , 2),
(3 , 'Mantel clock'     , 'Key and pendulum included.'           , 'used'       , 3 , 3),
(4 , 'Specialized Allez', 'Pedals not included.'                 , 'used'       , 4 , 4),
(5 , 'Stratocaster'     , 'Gig bag included.'                    , 'used'       , 5 , 5),
(6 , 'Denim jacket'     , 'Size L.'                              , 'used'       , 6 , 6),
(7 , 'Stand mixer'      , 'All original attachments.'            , 'refurbished', 7 , 7),
(8 , 'Steam Deck'       , 'Case and charger.'                    , 'used'       , 8 , 2),
(9 , 'Jazz LPs'         , 'About forty records.'                 , 'used'       , 9 , 5),
(10, 'Teak coffee table', '120 x 60 cm.'                         , 'used'       , 10, 3),
(11, 'Dumbbells'        , 'Two 20 kg dumbbells.'                 , 'new'        , 11, 4),
(12, 'Nespresso Vertuo' , 'Machine and milk frother.'            , 'used'       , 12, 7);

INSERT INTO image (path, id_item) VALUES
('uploads/items/seiko_1.jpg'    , 1 ), ('uploads/items/pc_1.jpg'       , 2 ), ('uploads/items/clock_1.jpg'    , 3 ),
('uploads/items/bike_1.jpg'     , 4 ), ('uploads/items/strat_1.jpg'    , 5 ), ('uploads/items/jacket_1.jpg'   , 6 ),
('uploads/items/mixer_1.jpg'    , 7 ), ('uploads/items/deck_1.jpg'     , 8 ), ('uploads/items/lps_1.jpg'      , 9 ),
('uploads/items/table_1.jpg'    , 10), ('uploads/items/dumbbells_1.jpg', 11), ('uploads/items/nespresso_1.jpg', 12);

INSERT INTO bid (id, amount, bid_date, id_auction, id_bidder) OVERRIDING SYSTEM VALUE VALUES
(1 , 180, CURRENT_TIMESTAMP - INTERVAL '40 hours', 1, 4),
(2 , 200, CURRENT_TIMESTAMP - INTERVAL '20 hours', 1, 5),
(3 , 220, CURRENT_TIMESTAMP - INTERVAL '5 hours' , 1, 4),
(4 , 90 , CURRENT_TIMESTAMP - INTERVAL '2 days'  , 3, 5),
(5 , 100, CURRENT_TIMESTAMP - INTERVAL '1 day'   , 3, 7),
(6 , 120, CURRENT_TIMESTAMP - INTERVAL '9 days'  , 7, 7),
(7 , 140, CURRENT_TIMESTAMP - INTERVAL '6 days'  , 7, 8),
(8 , 160, CURRENT_TIMESTAMP - INTERVAL '3 days'  , 7, 7),
(9 , 250, CURRENT_TIMESTAMP - INTERVAL '8 days'  , 8, 3),
(10, 290, CURRENT_TIMESTAMP - INTERVAL '4 days'  , 8, 5);

-- close auctions 7 and 8 now that they have bids
UPDATE auction SET status = 'ended', end_date = CURRENT_TIMESTAMP - INTERVAL '1 day', id_winning_bid = 8  WHERE id = 7;
UPDATE auction SET status = 'ended', end_date = CURRENT_TIMESTAMP - INTERVAL '1 day', id_winning_bid = 10 WHERE id = 8;

INSERT INTO transaction (id, amount, transaction_date, id_user) OVERRIDING SYSTEM VALUE VALUES
(9, 100.00, CURRENT_DATE - 2, 3);
INSERT INTO withdrawal (id_transaction) VALUES (9);

INSERT INTO auto_bid (max_amount, is_active, created_at, id_user, id_auction) VALUES
(300, TRUE , CURRENT_DATE - 1, 5, 1),
(150, FALSE, CURRENT_DATE    , 8, 3);

INSERT INTO follow_auction (id_user, id_auction) VALUES (4, 2), (5, 1), (6, 1), (3, 11), (7, 4), (8, 6);

INSERT INTO report (reason, report_date, status, id_author, id_auction, id_admin) VALUES
('The description does not match the photos.', CURRENT_DATE - 3, 'resolved', 4, 2, 1),
('Suspected item.'                           , CURRENT_DATE - 1, 'pending' , 8, 5, NULL);

INSERT INTO review (id_author, id_auction, rating, comment, review_date) VALUES
(7, 7, 5, 'Mixer as described.', CURRENT_DATE),
(8, 7, 4, NULL                 , CURRENT_DATE),
(5, 8, 4, 'Good seller.'       , CURRENT_DATE);

INSERT INTO notification (id, message, creation_date, is_read, type, id_user) OVERRIDING SYSTEM VALUE VALUES
(101, 'You won the auction KitchenAid Stand Mixer.'   , CURRENT_TIMESTAMP - INTERVAL '1 day', FALSE, 'auctionWon'  , 7),
(102, 'Your auction KitchenAid Stand Mixer has ended.', CURRENT_TIMESTAMP - INTERVAL '1 day', TRUE , 'auctionEnded', 6),
(103, 'You won the auction Steam Deck 512GB.'         , CURRENT_TIMESTAMP - INTERVAL '1 day', FALSE, 'auctionWon'  , 5);

INSERT INTO auction_notification (id_notification, id_auction) VALUES (101, 7), (102, 7), (103, 8);

-- move MAX(id) to avoid duplicate keys.
SELECT setval(pg_get_serial_sequence('users', 'id'), (SELECT MAX(id) FROM users));
SELECT setval(pg_get_serial_sequence('transaction', 'id'), (SELECT MAX(id) FROM transaction));
SELECT setval(pg_get_serial_sequence('password_reset_token', 'id'), (SELECT MAX(id) FROM password_reset_token));
SELECT setval(pg_get_serial_sequence('category', 'id'), (SELECT MAX(id) FROM category));
SELECT setval(pg_get_serial_sequence('auction', 'id'), (SELECT MAX(id) FROM auction));
SELECT setval(pg_get_serial_sequence('item', 'id'), (SELECT MAX(id) FROM item));
SELECT setval(pg_get_serial_sequence('bid', 'id'), (SELECT MAX(id) FROM bid));
SELECT setval(pg_get_serial_sequence('notification', 'id'), (SELECT MAX(id) FROM notification));

COMMIT;
```

---

## Revision history

Changes made to the first submission:

```
Initial submission - 04/11/2026

Revision - 17/11/2026
- A4: added BR11 (registration and creation dates cannot be in the future).
- A5: relations renamed to the singular (transactions -> transaction); users keeps
  the plural because USER is a reserved word in PostgreSQL.
- A5: password_hash stays nullable for Google accounts (US10), with
  CHECK (password_hash IS NOT NULL OR google_id IS NOT NULL) in R01, as agreed
  with the professor; the UML already had passwordHash [0..1] with this
  constraint. Added CHECK <= Today/Now to the creation
  dates of R01, R09, R10, R12, R13, R14 and R17.
- A6: password_reset_token workload raised to 100 / day.
- A6: TRIGGER03 locks the auction row (FOR UPDATE) to serialize concurrent bids;
  TRIGGER04 name aligned with the schema (a_check_winning_bid); user stories
  filled in the trigger justifications.
- A6: explicit transactions are only kept for multi-statement operations
  (TRAN01 Delete an Auction, TRAN02 Delete a User). Single-statement operations
  (old TRAN01-07 and TRAN09) no longer use BEGIN/COMMIT and SERIALIZABLE is no
  longer used; their concurrency handling is described in 4.2.
- Annex A: schema and population scripts updated; the population script was
  rewritten by the group.

Revision - 09/12/2026
- A6: added TRIGGER12 (Auction Ended Notification). Closing an auction is now a
  single UPDATE of all expired auctions, run every minute by the scheduler, and
  the notifications of the owner and the bidders come from the trigger.
- Annex A: schema script updated with TRIGGER12.

Revision - 15/12/2026 (MR !50)
- A4/A5: documented the leader rule and added reserved_balance to R02.
- A6: documented atomic bid reservations, withdrawals, payments and releases
  on auction closure or stoppage. Documented eligible notification recipients
  and the post-commit Reverb signal for new bids.
- Annex A: updated the affected schema definitions.

Revision - 16/12/2026
- A6: moved the deposit CTE from the Laravel model into PostgreSQL's
  make_deposit function to improve separation of concerns and maintainability
  and keep the SQL with the database schema.
- Annex A.1: synchronized the schema listing with database/schema.sql.

Revision - 21/12/2026
- A4: BR08 follows BR.104 (a bid in the last 15 minutes adds 30 minutes); added
  BR12 (admin demotion), BR13 (notification snooze), BR14 (Buy Now) and BR15
  (admin permissions); BR07 states that the winner pays when the auction closes.
- A5: report.id_auction is nullable (ON DELETE SET NULL); added R21
  admin_permission, the AdminPermission domain, bid.is_buy_now and the CHECK
  between buy_now_price and reserve_price.
- A6: TRAN01 (Delete an Auction) now uses a row lock and TRIGGER14 for the
  followers' notifications (MR !89). Added TRIGGER14 (followed auction deleted),
  TRIGGER15 (winning bid payment) and TRIGGER16 (snooze inheritance). TRIGGER12
  also covers stopped auctions. TRIGGER03 and TRIGGER06 updated for Buy Now and
  BR.104.
- A6: section 4.2 documents auto-bids (MR !79), Buy Now (MR !78) and the "ending
  soon" notifications (MR !81); stopping an auction is a single UPDATE.
- Annex A: synchronized with database/schema.sql and database/populate.sql.
```

---

GROUP1602, 23/09/2026

- Luís Torrão, up202406471@up.pt
- David Soares, up202406798@up.pt (Editor)
- David Gomes, up2024019403@up.pt
- Dário Amaral, up202405681@up.pt
