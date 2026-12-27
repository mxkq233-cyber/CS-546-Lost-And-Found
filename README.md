# WhereDis — Campus Lost & Found

A full-stack campus lost-and-found web application built with Node.js, Express, Handlebars, and MongoDB for CS 546 Web Programming I at Stevens Institute of Technology. Students post lost or found items, search and filter nearby posts on an interactive map, get ranked potential matches, and coordinate returns through comments and claims.

## Screenshots

| Browse posts | Search & filters |
|---|---|
| ![Browse lost and found posts](docs/screenshots/browse.jpg) | ![Keyword search with filters](docs/screenshots/search-filters.jpg) |

| Nearby feed (map + radius search) | Best-match results |
|---|---|
| ![Proximity and radius search on the map](docs/screenshots/nearby-feed.jpg) | ![Matching results ranked by relevance](docs/screenshots/matching.jpg) |

## Team & My Contributions

WhereDis was built by a five-person team. This repository is Jiahao Liu's fork of the team project.

**Jiahao Liu's contributions:**
- **Proximity & Radius Search** — map pin selection with radius-based filtering of nearby items
- **Unified Nearby Feed** — nearby items feed sorted by distance from a selected location
- **Search & Filter Integration** — keyword search combined with category, tag, location, and date-range filters, including the search UI and date filtering fixes
- **Lost and Found Matching Algorithm** — relevance ranking that scores potential matches between lost and found items
- **Shared validation helper** — common input validation reused by the search and matching features

## Features

### User Accounts
- Register and Log in with either your username or email address.
- Password is secured with bcrypt.
- View profile to check uploaded items and made claims.

### Lost and Found Posts
- Create, edit, or delete posts.
- Classify post as a lost or found item.
- Include title, categories, description, tags, locations, and photos.
- View item details and comments.

### Search and Locations
- Browse Lost and Found posts.
- Search for items using keywords and filters.
- Filter by category, tags, date, and distance.
- Find items on interactive map.
- Search nearby items within a given radius.

### Item Matching
- Find potential matches between lost and found items.
- Uses match scores from given categories, descriptions, tags, location, and dates to rank possible matches.

### Comments and Claims
- Leave comments and replies on posts.
- Submit claims for items.
- Allow multiple users to claim items.
- Post owners can reject or accept claims.
- Withdraw claims.
- Track claim statuses.
- Confirm when item is returned.

## Installation and Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Start MongoDB

Make sure your local MongoDB server is running.

### 3. Seed the Database

```bash
npm run seed
```

### 4. Start the Application

```bash
npm start
```

Open your browser and navigate to:

[http://localhost:3000](http://localhost:3000)

## Seed Accounts

The seed task creates several accounts to observe the features of this site with.

| Username | Email | Password | 
|---|---|---|
| joeschmoe1 | joe@schmoe.com | Password123! | 
| jdoe5 | jdoe@email.com | Password123! |
| marklastname | marklastname@email.com | Password123! |
| marylastname | marylastname@email.com | Password123! |
