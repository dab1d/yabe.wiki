# EAP: Architecture Specification and Prototype

Going once, going twice, yours.

## A7: Web Resources Specification

This artifact specifies the web application of yabe², an online auction platform. It describes the modules that compose the application, the web resources of each module, the permissions that control access, and the format of the JSON responses. The specification follows the OpenAPI standard in YAML and defines the resources implemented in the vertical prototype.

### 1. Overview

The complete web application is organised into five modules. Each module groups the web resources that share a purpose. The resources of the vertical prototype are detailed in the individual documentation of each module inside the OpenAPI specification.

| Module | Description |
|--------|-------------|
| **M01: Authentication and Individual Profile** | Web resources associated with user authentication and individual profile management. Includes login and logout, registration, password recovery and change, view and edit of the personal profile, avatar upload, and account deletion. |
| **M02: Auctions** | Web resources associated with auctions. Includes searching and browsing active auctions, viewing auction details, creating, editing and deleting auctions, changing an auction’s status between draft and active, and following auctions. |
| **M03: Bids and Balanced** | Web resources associated with bidding and the credit balance. Includes placing bids, viewing the bidding history of an auction and of the user, configuring automatic bids, adding credit, and viewing payments and withdrawals. |
| **M04: Reviews, Reports and Notifications** | Web resources associated with seller ratings, auction reports and notifications. Includes rating sellers, reporting auctions, and viewing and marking notifications as read. |
| **M05: User Administration and Static Pages** | Web resources associated with platform administration, specifically: viewing and searching users, creating, editing, blocking, unblocking and deleting user accounts, managing administrator accounts and permissions, managing and stopping auctions, and handling auction reports. Static pages (home, about us, main features and contact) are associated with this module. |

### 2. Permissions

This section defines the permissions used in the modules to establish the conditions of access to resources.

| ID | Name | Description |
|----|------|-------------|
| **PUB** | Public | Visitors and non-authenticated users. They can browse active auctions, search for auctions, view public profiles and static pages, register and sign in. |
| **USR** | User | Authenticated users. They can create auctions, place bids, follow auctions, manage their credit balance, and receive notifications. Bidders and auction owners are authenticated users with additional conditions. |
| **OWN** | Owner | Users who own the information. They can access, their own profile, their own auctions (while they have no bids), or their own reviews and reports. |
| **ADM** | Admin | Platform administrators. Administrator accounts are independent of user accounts, so they cannot create or bid on auctions. They manage users, auctions and reports. |

### 3. OpenAPI Specification

The OpenAPI 3.0 specification below documents the resources implemented on the `main` branch. The same specification is available as [`a7_openapi.yaml`](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/a7_openapi.yaml) in the group repository.

```yaml
openapi: 3.0.0
info:
  title: yabe² Web Resources
  version: '1.0'
  description: Web resources implemented in the yabe² vertical prototype on the main branch.
servers:
  - url: http://lbaw26162.lbaw.fe.up.pt
    description: Production server
tags:
  - name: 'M01: Authentication and Profiles'
    description: Registration, authentication, logout, and profile access and editing.
  - name: 'M02: Auctions'
    description: Auction browsing, search, creation, and deletion.
  - name: 'M03: Bidding History'
    description: Read-only access to the bidding history of an auction.
paths:
  /login:
    get:
      operationId: R101
      summary: Login form
      description: 'Shows the login form. Permission: PUB. User stories: US02.'
      tags:
        - 'M01: Authentication and Profiles'
      responses:
        '200':
          description: Login page.
    post:
      operationId: R102
      summary: Sign in
      description: 'Authenticates a user. Permission: PUB. User stories: US02.'
      tags:
        - 'M01: Authentication and Profiles'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                  format: email
                password:
                  type: string
                  format: password
              required:
                - email
                - password
      responses:
        '302':
          description: Redirects to the home page after successful sign-in, or back to the login form on failure.
          headers:
            Location:
              schema:
                type: string
  /logout:
    post:
      operationId: R103
      summary: Sign out
      description: 'Ends the authenticated session. Permission: USR. User stories: US03.'
      tags:
        - 'M01: Authentication and Profiles'
      security:
        - sessionAuth: []
      responses:
        '302':
          description: Redirects to the login page after logout or when the user is not authenticated.
          headers:
            Location:
              schema:
                type: string
  /register:
    get:
      operationId: R104
      summary: Registration form
      description: 'Shows the registration form. Permission: PUB. User stories: US01.'
      tags:
        - 'M01: Authentication and Profiles'
      responses:
        '200':
          description: Registration page.
    post:
      operationId: R105
      summary: Register an account
      description: 'Creates an account and signs the user in. Permission: PUB. User stories: US01.'
      tags:
        - 'M01: Authentication and Profiles'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                  maxLength: 250
                email:
                  type: string
                  format: email
                  maxLength: 250
                password:
                  type: string
                  format: password
                  minLength: 4
                password_confirmation:
                  type: string
                  format: password
              required:
                - name
                - email
                - password
                - password_confirmation
      responses:
        '302':
          description: Redirects to the home page after registration, or back to the form on failure.
          headers:
            Location:
              schema:
                type: string
  /users/{user}:
    get:
      operationId: R106
      summary: User profile
      description: 'Shows a public profile. Permission: PUB. User stories: US08, US36.'
      tags:
        - 'M01: Authentication and Profiles'
      parameters:
        - name: user
          in: path
          required: true
          description: User identifier.
          schema:
            type: integer
      responses:
        '200':
          description: User profile page.
        '404':
          description: User not found.
    put:
      operationId: R108
      summary: Update profile
      description: 'Updates the authenticated user''s own profile. Permission: OWN. User stories: US09.'
      tags:
        - 'M01: Authentication and Profiles'
      security:
        - sessionAuth: []
      parameters:
        - name: user
          in: path
          required: true
          description: User identifier.
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                  maxLength: 250
                email:
                  type: string
                  format: email
                  maxLength: 250
                profile_picture:
                  type: string
                  nullable: true
                password:
                  type: string
                  format: password
                  minLength: 4
                  nullable: true
                password_confirmation:
                  type: string
                  format: password
                  nullable: true
                current_password:
                  type: string
                  format: password
                  nullable: true
              required:
                - name
                - email
      responses:
        '302':
          description: Redirects to the edit form after processing or on validation errors; unauthenticated users are sent to the login form.
          headers:
            Location:
              schema:
                type: string
        '403':
          description: The profile belongs to another user.
        '404':
          description: User not found.
  /users/{user}/edit:
    get:
      operationId: R107
      summary: Edit profile form
      description: 'Shows the authenticated user''s own profile form. Permission: OWN. User stories: US09.'
      tags:
        - 'M01: Authentication and Profiles'
      security:
        - sessionAuth: []
      parameters:
        - name: user
          in: path
          required: true
          description: User identifier.
          schema:
            type: integer
      responses:
        '200':
          description: Edit profile page.
        '302':
          description: Redirects to the login form when the user is not authenticated.
        '403':
          description: The profile belongs to another user.
        '404':
          description: User not found.
  /:
    get:
      operationId: R201
      summary: Home and auction search
      description: 'Lists active auctions and supports keyword and exact-identifier search. Permission: PUB. User stories: US13, US14, US35, US37.'
      tags:
        - 'M02: Auctions'
      parameters:
        - name: q
          in: query
          required: false
          description: Keywords, exact title, item name, or auction identifier.
          schema:
            type: string
            maxLength: 255
      responses:
        '200':
          description: Home page with active auctions and search results.
  /auctions/{auction}:
    get:
      operationId: R202
      summary: Auction details
      description: 'Shows details for an active or ended auction. Permission: PUB. User stories: US35.'
      tags:
        - 'M02: Auctions'
      parameters:
        - name: auction
          in: path
          required: true
          description: Auction identifier.
          schema:
            type: integer
      responses:
        '200':
          description: Auction details page, including its bidding history.
        '404':
          description: Auction not found or not publicly visible.
    put:
      operationId: R207
      summary: Update an auction
      description: 'Updates an auction owned by the authenticated user, and its item, when it has no bids. Permission: OWN. User stories: US56.'
      tags:
        - 'M02: Auctions'
      security:
        - sessionAuth: []
      parameters:
        - name: auction
          in: path
          required: true
          description: Auction identifier.
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              $ref: '#/components/schemas/AuctionForm'
      responses:
        '302':
          description: Redirects to the auction on success or back to the edit form on validation failure; unauthenticated users are sent to the login form.
          headers:
            Location:
              schema:
                type: string
        '403':
          description: The auction is not owned by the user or has bids.
        '404':
          description: Auction not found.
    delete:
      operationId: R208
      summary: Delete an auction
      description: 'Deletes an auction owned by the authenticated user when it has no bids. Permission: OWN. User stories: US57.'
      tags:
        - 'M02: Auctions'
      security:
        - sessionAuth: []
      parameters:
        - name: auction
          in: path
          required: true
          description: Auction identifier.
          schema:
            type: integer
      responses:
        '302':
          description: Redirects to the home page after deletion; unauthenticated users are sent to the login form.
          headers:
            Location:
              schema:
                type: string
        '403':
          description: The auction is not owned by the user or has bids.
        '404':
          description: Auction not found.
  /auctions/{auction}/edit:
    get:
      operationId: R206
      summary: Edit auction form
      description: 'Shows the edit form, filled with the current values, for an auction owned by the authenticated user that has no bids. Permission: OWN. User stories: US56.'
      tags:
        - 'M02: Auctions'
      security:
        - sessionAuth: []
      parameters:
        - name: auction
          in: path
          required: true
          description: Auction identifier.
          schema:
            type: integer
      responses:
        '200':
          description: Edit auction form.
        '302':
          description: Redirects to the login form when the user is not authenticated.
        '403':
          description: The auction is not owned by the user or has bids.
        '404':
          description: Auction not found.
  /auctions/create:
    get:
      operationId: R203
      summary: Create auction form
      description: 'Shows the auction creation form to authenticated sellers. Permission: USR. User stories: US39.'
      tags:
        - 'M02: Auctions'
      security:
        - sessionAuth: []
      responses:
        '200':
          description: Auction creation page.
        '302':
          description: Redirects to the login form when the user is not authenticated.
        '403':
          description: The user is not allowed to sell.
  /auctions:
    post:
      operationId: R204
      summary: Create an auction
      description: 'Creates an auction and its item. Permission: USR. User stories: US39.'
      tags:
        - 'M02: Auctions'
      security:
        - sessionAuth: []
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              $ref: '#/components/schemas/AuctionForm'
      responses:
        '302':
          description: Redirects to the created auction on success or back to the form on validation failure; unauthenticated users are sent to the login form.
          headers:
            Location:
              schema:
                type: string
        '403':
          description: The user is not allowed to sell.
  /users/{user}/auctions:
    get:
      operationId: R205
      summary: My auctions
      description: 'Lists the auctions of the authenticated user. Permission: OWN. User stories: US40.'
      tags:
        - 'M02: Auctions'
      security:
        - sessionAuth: []
      parameters:
        - name: user
          in: path
          required: true
          description: User identifier.
          schema:
            type: integer
      responses:
        '200':
          description: My auctions page.
        '302':
          description: Redirects to the login form when the user is not authenticated.
        '403':
          description: The profile belongs to another user, or the user is not allowed to sell.
        '404':
          description: User not found.
  /auctions/{auction}/bids:
    post:
      operationId: R301
      summary: Place a bid
      description: 'Places a bid on an active auction. The bid must reach the minimum bid (start price, or highest bid plus the minimum increment) and the user needs enough credit. Permission: USR, except the auction owner. User stories: US41.'
      tags:
        - 'M03: Bidding History'
      security:
        - sessionAuth: []
      parameters:
        - name: auction
          in: path
          required: true
          description: Auction identifier.
          schema:
            type: integer
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                amount:
                  type: number
                  minimum: 0.01
              required:
                - amount
      responses:
        '302':
          description: Redirects back to the auction with a success message, or with an error when the bid is rejected (validation, minimum bid, credit, already the highest bidder); unauthenticated users are sent to the login form.
          headers:
            Location:
              schema:
                type: string
        '403':
          description: The user owns the auction or is not a member (administrators cannot bid).
        '404':
          description: Auction not found or not publicly visible.
    get:
      operationId: R302
      summary: Auction bidding history
      description: 'Returns the bids for a publicly visible auction in chronological order as JSON. Permission: PUB. User stories: US54.'
      tags:
        - 'M03: Bidding History'
      parameters:
        - name: auction
          in: path
          required: true
          description: Auction identifier.
          schema:
            type: integer
      responses:
        '200':
          description: Bids for the auction.
          content:
            application/json:
              schema:
                type: object
                properties:
                  bids:
                    type: array
                    items:
                      type: object
                      properties:
                        id:
                          type: integer
                        amount:
                          type: string
                          description: Bid amount formatted as a decimal.
                        bid_date:
                          type: string
                          format: date-time
                      required:
                        - id
                        - amount
                        - bid_date
                required:
                  - bids
        '404':
          description: Auction not found or not publicly visible.
components:
  schemas:
    AuctionForm:
      description: Fields of the create (R204) and edit (R207) auction forms.
      type: object
      properties:
        title:
          type: string
          maxLength: 255
        description:
          type: string
        end_date:
          type: string
          format: date-time
        start_price:
          type: number
          minimum: 0.01
        min_increment:
          type: number
          minimum: 0.01
        reserve_price:
          type: number
          minimum: 0.01
          nullable: true
        buy_now_price:
          type: number
          minimum: 0.01
          nullable: true
        item_name:
          type: string
          maxLength: 255
        item_description:
          type: string
        condition:
          type: string
          enum:
            - new
            - used
            - refurbished
        id_category:
          type: integer
      required:
        - title
        - description
        - end_date
        - start_price
        - min_increment
        - item_name
        - item_description
        - condition
        - id_category
  securitySchemes:
    sessionAuth:
      type: apiKey
      in: cookie
      name: laravel_session
```

---

## A8: Vertical prototype

This artifact presents the yabe² vertical prototype, an online auction platform, and summarizes its implemented features, user-story coverage, and instructions for running the application. It demonstrates the main flows currently available, including authentication, auction browsing and search, auction creation and deletion, bidding, profile management, and bidding-history access.

### 1. Implemented Features

#### 1.1. Implemented User Stories

The table below lists all user stories classified as Prototype in the requirements specification and their implementation status in the current vertical prototype.

| User Story reference | Name | Priority | Responsible | Description | Implementation status |
|----------------------|------|----------|-------------|-------------|-----------------------|
| US01 | Sign-up (FR.012) | Prototype | Dário Amaral | As a Visitor, I want to register a new account, so that I can authenticate into the platform and place bids. | Implemented |
| US02 | Sign-in (FR.011) | Prototype | David Soares | As a Visitor, I want to authenticate into the system, so that I can access my private dashboard and participate in auctions. | Implemented |
| US03 | Sign-out (FR.011) | Prototype | David Gomes | As an Authenticated User, I want to log out of the system, so that I can finish my session and leave. | Implemented |
| US08 | View Profile (FR.021) | Prototype | Luís Torrão | As an Authenticated user, I want to view my profile. | Implemented |
| US09 | Edit Profile (FR.022) | Prototype | Dário Amaral | As an Authenticated user, I want to be able to update my profile information. | Implemented |
| US13 | Search for Auctions by Exact Identifier (FR.031) | Prototype | Luís Torrão | As a Non Authenticated User, I want to search for an auction by an exact identifier (e.g. title or reference code) so that I can go straight to a specific item. | Implemented |
| US14 | Full-Text Search Across Auctions (FR.032) | Prototype | Dário Amaral | As a Non Authenticated User, I want to run a full-text search over auction titles and descriptions so that I can find items matching my interests even without an exact term. | Implemented |
| US35 | View Active Auctions (FR.101) | Prototype | David Soares | As a Non Authenticated User, I want to view the list of active ongoing auctions, so that I can explore available items on the platform. | Implemented |
| US36 | View User Profiles (FR.102) | Prototype | David Gomes | As a Non Authenticated User, I want to view the public profile of other users, so that I can check their reputation and sales history. | Implemented |
| US37 | Search Auctions (FR.104) | Prototype | Luís Torrão | As a Non Authenticated User, I want to search for auctions by keywords, so that I can quickly find items I am interested in. | Implemented |
| US39 | Create Auction (FR.201) | Prototype | David Soares | As an Authenticated User, I want to list a new auction with a title, description, category, base price, and deadline, so that I can put an item up for sale and receive bids. | Implemented |
| US40 | View My Auctions (FR.205) | Prototype | David Gomes | As an Authenticated User, I want to view a list of all auctions created by me, so that I can monitor their status and activity. | Implemented |
| US41 | Bid on Auction (FR.207) | Prototype | Luís Torrão | As an Authenticated User, I want to place a bid higher than the current value on an active auction, so that I become the highest bidder and try to win the item. | Implemented |
| US54 | View Auction Bidding History (FR.302) | Prototype | Dário Amaral | As a Bidder, I want to view the chronological list of all bids placed on a specific auction, so that I can verify bidding transparency and competition. | Implemented |
| US56 | Edit Auction (FR.401) | Prototype | David Soares | As an Auction Owner, I want to edit the details of an auction I created that has no bids yet, so that I can correct or update listing details. | Implemented |
| US57 | Delete Auction (FR.403) | Prototype | David Gomes | As an Auction Owner, I want to delete an auction I created that has no bids, so that I can remove the item from sale. | Implemented |

#### 1.2. Implemented Web Resources

The following resources are present in the `main` branch. Their definitions are in [`a7_openapi.yaml`](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162/-/blob/main/a7_openapi.yaml).

**M01: Authentication and Profiles**

| Reference | Method and URL | Permission | User stories |
|-----------|----------------|------------|--------------|
| R101 | GET `/login` | PUB | US02 |
| R102 | POST `/login` | PUB | US02 |
| R103 | POST `/logout` | USR | US03 |
| R104 | GET `/register` | PUB | US01 |
| R105 | POST `/register` | PUB | US01 |
| R106 | GET `/users/{user}` | PUB | US08, US36 |
| R107 | GET `/users/{user}/edit` | OWN | US09 |
| R108 | PUT `/users/{user}` | OWN | US09 |

**M02: Auctions**

| Reference | Method and URL | Permission | User stories |
|-----------|----------------|------------|--------------|
| R201 | GET `/` | PUB | US13, US14, US35, US37 |
| R202 | GET `/auctions/{auction}` | PUB | US35 |
| R203 | GET `/auctions/create` | USR | US39 |
| R204 | POST `/auctions` | USR | US39 |
| R205 | GET `/users/{user}/auctions` | OWN | US40 |
| R206 | GET `/auctions/{auction}/edit` | OWN | US56 |
| R207 | PUT `/auctions/{auction}` | OWN | US56 |
| R208 | DELETE `/auctions/{auction}` | OWN | US57 |

**M03: Bidding History**

| Reference | Method and URL | Permission | User stories |
|-----------|----------------|------------|--------------|
| R301 | POST `/auctions/{auction}/bids` | USR | US41 |
| R302 | GET `/auctions/{auction}/bids` | PUB | US54 |


### 2. Prototype

The prototype is published as a Docker image in the GitLab Container Registry and uses the production database at `db.fe.up.pt`. To start it, run:

```bash
docker login gitlab.up.pt:5050
docker run -d --name lbaw26162 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2627/lbaw26162
```

The application is then available at `http://localhost:8001`. To stop and remove the container:

```bash
docker stop lbaw26162
docker rm lbaw26162
```

The source code is available in the [group GitLab repository](https://gitlab.up.pt/lbaw/lbaw2627/lbaw26162). For local development, install PHP 8.3 or later, Composer, and Docker, then run these commands from the project directory:

```bash
cp .env.example .env
composer install
docker compose up -d
php artisan key:generate
php artisan db:seed
php artisan serve
```

In `.env`, configure the local PostgreSQL connection with `DB_CONNECTION=pgsql`, `DB_HOST=127.0.0.1`, `DB_PORT=5432`, `DB_DATABASE=postgres`, `DB_USERNAME=postgres`, `DB_PASSWORD=password`, and `DB_SCHEMA=lbaw26162`. The seeder creates and populates this schema, so run it only against the local development database. The application is then available at `http://localhost:8000`.

The following accounts can be used to test each role. All of them use the password `1234`.

| Role | Name | Email | Password | What to test |
|------|------|-------|----------|--------------|
| Administrator | David Ferreira | `d@d.d` | `1234` | Administrator account (cannot create auctions or bid) |
| User (owner of auctions without bids) | Sara Ferreira | `sara@d.d` | `1234` | Create auctions, and edit or delete her auctions #5 and #6 |
| User (owner of an auction with bids) | Artur Ferreira | `artur@d.d` | `1234` | Auction #1 has bids, so it can no longer be edited or deleted |
| User (bidder) | Adan Ferreira | `adan@d.d` | `1234` | Bid on other users' auctions; highest bidder on auction #1 |

Visitors do not need an account: they can browse and search auctions and view public profiles.

---

## Revision history

```
Initial submission - 24/09/2026

Revision - 25/11/2026
- A7: added R206 GET /auctions/{auction}/edit and R207 PUT /auctions/{auction}
  (US56), and R301 POST /auctions/{auction}/bids (US41).
- A7: R205 is GET /users/{user}/auctions (was /auctions/myAuctions), so URLs
  identify resources.
- A7: R204 and R207 share the AuctionForm schema; a7_openapi.yaml in the
  repository is the same specification as this page.
```

---

GROUP1602, 23/09/2026

* Luís Torrão, up202406471@up.pt
* David Soares, up202406798@up.pt
* David Gomes, up2024019403@up.pt (Editor)
* Dário Amaral, up202405681@up.pt