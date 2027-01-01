# PaperTrail

> An online marketplace to buy, sell, lend and borrow physical and digital books.

**Project type:** Small Business & Professional Support, with AI integration

## Contents

- [Overview](#overview)
- [Target Audience](#target-audience)
- [User Roles & Accessibility](#user-roles--accessibility)
- [Tech Stack](#tech-stack)
- [Core Features](#core-features)
- [AI Features](#ai-features)
- [Authentication](#authentication)
- [CRUD Operations](#crud-operations)
- [API Endpoints](#api-endpoints)
- [Milestones](#milestones)
- [Team](#team)

## Overview

PaperTrail is an online book marketplace for buying, selling, lending and borrowing books.

Books are spread across shops, publishers and personal shelves. PaperTrail brings them into one marketplace where anyone can buy, sell, lend or borrow, with AI to help find the right book.

## Target Audience

- Individual readers who buy, sell, lend and borrow books
- Bookstores, publishers and other businesses that sell books
- Admins who keep the platform safe

## User Roles & Accessibility

PaperTrail serves readers, sellers, borrowers and publishers, providing easy access to both physical and digital books through one platform.

## Tech Stack

| Layer    | Technology   | Details                                                              |
| -------- | ------------ | -------------------------------------------------------------------- |
| Frontend | React + Vite | Single-page app rendered in the browser; talks to the API with Axios |
| Backend  | Laravel      | REST API with Sanctum session auth, Policies and Gates               |
| Database | PostgreSQL   | Users, books, orders, loans, payments and reviews                    |

- **Rendering:** Client-Side Rendering (CSR)
- **Google login:** OAuth 2.0 via Laravel Socialite
- **AI integration:** Recommendations and natural-language search

## Core Features

UI design link - https://canva.link/pnksp8ja5ff9tjn

### Explore Page

Explore books organized by genres and categories, and discover popular books and personalized recommendations.

<img src="docs/screenshots/explore.jpg" alt="Explore page" width="600">

### Book Details

View book information, description, synopsis and purchase options.

<img src="docs/screenshots/book-details.jpg" alt="Book details page" width="700">

### Market Place

Browse and purchase books listed by publishers and businesses.

<img src="docs/screenshots/marketplace.jpg" alt="Market Place page" width="700">

### Pre-Loved Books

Buy, sell or donate second-hand books to other readers.

<img src="docs/screenshots/pre-loved.jpg" alt="Pre-Loved Books page" width="700">

### My Bookshelf

Keep track of your books, including owned books, favourites and wishlist.

<img src="docs/screenshots/bookshelf.jpg" alt="My Bookshelf page" width="700">

### Buy & Sell Academic Books

Buy, sell or donate used academic books to make education more affordable.

### My Sellings

Manage your listed books, check their selling status and track your sales.

<img src="docs/screenshots/my-sellings.jpg" alt="My Sellings page" width="700">

## AI Features

### 1. AI Book Recommendation System

Suggests books based on reading interests, browsing history, previous purchases and ratings in the **“Recommended For You”** section.

### 2. AI-Powered Book Search

Allows users to search for books using natural-language queries, such as:

> “Suggest beginner-friendly programming books under ৳500.”

## Authentication

| Feature                   | Implementation                       |
| ------------------------- | ------------------------------------ |
| Email & password          | Laravel Sanctum                      |
| Google login              | Google OAuth 2.0 (Laravel Socialite) |
| Email verification        | Laravel Email Verification           |
| Password recovery         | Secure password reset                |
| Role-based authentication | Individual, Business, Admin          |
| Session management        | Secure cookie-based sessions         |
| Authorization             | Laravel Policies and Gates           |

## CRUD Operations

| Entity               | Create | Read | Update | Delete |
| -------------------- | :----: | :--: | :----: | :----: |
| User profiles        |   ✓    |  ✓   |   ✓    |   ✓    |
| Business profiles    |   ✓    |  ✓   |   ✓    |   ✓    |
| Book listings        |   ✓    |  ✓   |   ✓    |   ✓    |
| Book categories      |   ✓    |  ✓   |   ✓    |   ✓    |
| Book inventory       |   ✓    |  ✓   |   ✓    |   ✓    |
| Shopping cart        |   ✓    |  ✓   |   ✓    |   ✓    |
| Orders               |   ✓    |  ✓   |   ✓    |   —    |
| Borrowing requests   |   ✓    |  ✓   |   ✓    |   —    |
| Lending records      |   ✓    |  ✓   |   ✓    |   —    |
| Reviews & ratings    |   ✓    |  ✓   |   ✓    |   ✓    |
| Notifications        |   ✓    |  ✓   |   ✓    |   ✓    |
| Payment records      |   ✓    |  ✓   |   —    |   —    |
| Reports & complaints |   ✓    |  ✓   |   ✓    |   —    |

## API Endpoints

### 1. Authentication & User Management

| Method | Endpoint                    | Purpose                |
| ------ | --------------------------- | ---------------------- |
| `POST` | `/api/register`             | Register a new user    |
| `POST` | `/api/login`                | User login             |
| `POST` | `/api/logout`               | User logout            |
| `GET`  | `/api/user`                 | Get authenticated user |
| `PUT`  | `/api/profile`              | Update user profile    |
| `POST` | `/api/forgot-password`      | Request password reset |
| `POST` | `/api/reset-password`       | Reset password         |
| `GET`  | `/api/email/verify`         | Verify email           |
| `GET`  | `/api/auth/google/redirect` | Google login redirect  |
| `GET`  | `/api/auth/google/callback` | Google login callback  |

### 2. Business Management

| Method   | Endpoint               | Purpose                 |
| -------- | ---------------------- | ----------------------- |
| `POST`   | `/api/businesses`      | Register a business     |
| `GET`    | `/api/businesses`      | View businesses         |
| `GET`    | `/api/businesses/{id}` | View business details   |
| `PUT`    | `/api/businesses/{id}` | Update business profile |
| `DELETE` | `/api/businesses/{id}` | Remove business profile |

### 3. Book Marketplace

| Method   | Endpoint                 | Purpose                 |
| -------- | ------------------------ | ----------------------- |
| `POST`   | `/api/books`             | Create a book listing   |
| `GET`    | `/api/books`             | Get all available books |
| `GET`    | `/api/books/{id}`        | Get book details        |
| `PUT`    | `/api/books/{id}`        | Update book listing     |
| `DELETE` | `/api/books/{id}`        | Delete book listing     |
| `GET`    | `/api/categories`        | Get book categories     |
| `GET`    | `/api/books/search`      | Search for books        |
| `GET`    | `/api/books/recommended` | Get recommended books   |

### 4. Shopping Cart & Orders

| Method   | Endpoint                  | Purpose                  |
| -------- | ------------------------- | ------------------------ |
| `POST`   | `/api/cart/items`         | Add book to cart         |
| `GET`    | `/api/cart`               | View shopping cart       |
| `PUT`    | `/api/cart/items/{id}`    | Update cart item         |
| `DELETE` | `/api/cart/items/{id}`    | Remove cart item         |
| `POST`   | `/api/orders`             | Place an order           |
| `GET`    | `/api/orders`             | View user orders         |
| `GET`    | `/api/orders/{id}`        | View order details       |
| `PUT`    | `/api/orders/{id}/cancel` | Cancel an eligible order |

### 5. Lending & Borrowing

| Method | Endpoint                            | Purpose                        |
| ------ | ----------------------------------- | ------------------------------ |
| `POST` | `/api/borrow-requests`              | Request to borrow a book       |
| `GET`  | `/api/borrow-requests`              | View borrowing requests        |
| `GET`  | `/api/borrow-requests/{id}`         | View request details           |
| `PUT`  | `/api/borrow-requests/{id}/approve` | Approve borrowing request      |
| `PUT`  | `/api/borrow-requests/{id}/reject`  | Reject borrowing request       |
| `PUT`  | `/api/borrow-requests/{id}/cancel`  | Cancel borrowing request       |
| `GET`  | `/api/loans`                        | View active and previous loans |
| `PUT`  | `/api/loans/{id}/return`            | Mark a book as returned        |

### 6. Payments & Transactions

| Method | Endpoint                    | Purpose                         |
| ------ | --------------------------- | ------------------------------- |
| `POST` | `/api/payments/checkout`    | Initiate payment                |
| `POST` | `/api/payments/callback`    | Handle payment gateway response |
| `GET`  | `/api/payments`             | View payment history            |
| `GET`  | `/api/payments/{id}`        | View payment details            |
| `POST` | `/api/payments/{id}/refund` | Request an eligible refund      |

### 7. Reviews, Notifications & Administration

| Method   | Endpoint                       | Purpose                   |
| -------- | ------------------------------ | ------------------------- |
| `POST`   | `/api/reviews`                 | Submit a review           |
| `GET`    | `/api/books/{id}/reviews`      | View book reviews         |
| `PUT`    | `/api/reviews/{id}`            | Update review             |
| `DELETE` | `/api/reviews/{id}`            | Delete review             |
| `GET`    | `/api/notifications`           | View notifications        |
| `PUT`    | `/api/notifications/{id}/read` | Mark notification as read |
| `POST`   | `/api/reports`                 | Report a listing or user  |
| `GET`    | `/api/admin/dashboard`         | View admin dashboard      |
| `GET`    | `/api/admin/users`             | Manage users              |
| `GET`    | `/api/admin/reports`           | View reported content     |

### 8. AI Integration

| Method | Endpoint                  | Purpose                                    |
| ------ | ------------------------- | ------------------------------------------ |
| `GET`  | `/api/ai/recommendations` | Generate personalised book recommendations |
| `POST` | `/api/ai/search`          | Natural-language book search               |

## Milestones

| Milestone | Focus                          |
| :-------: | ------------------------------ |
|     1     | Foundation & user management   |
|     2     | Marketplace & transactions     |
|     3     | Advanced features & deployment |

Each milestone is tested with real readers before the next one starts.

## Team

| Name  | Role      | Roll No.       | Email                               |
| ----- | --------- | -------------- | ----------------------------------- |
| Adnan | Team Lead | 00724105101066 | adnan.cse.00724105101066@aust.edu   |
| Tanha | Frontend  | 00724105101076 | zaherin.cse.00724105101076@aust.edu |
| Raya  | Backend   | 00724105101057 | raya.cse.00724105101057@aust.edu    |

---

_PaperTrail is a book marketplace where readers buy, sell, borrow and rediscover books, all in one place._
