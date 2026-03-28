# Connectly – Social Platform MVP

Full-stack social platform designed to support modern frontend applications, with a strong focus on API-driven architecture and scalable system design.

---

## Preview

![Connectly Preview](./screenshot.png)

---

## Overview

This project represents an early-stage MVP focused on functionality, real-world architecture, and frontend integration.

The system was built to simulate a production-ready environment, where a frontend application (such as React) consumes structured and predictable API data.

Although the current implementation uses Blade templates, the backend was designed from the beginning to support modern frontend frameworks like React or Next.js.

---

## My Role

I independently built and integrated both the frontend and backend of this platform.

* Designed the backend architecture and database from scratch
* Implemented the full system logic and API structure
* Developed the complete frontend interface using Blade
* Structured the application to be easily adaptable to React

This project demonstrates my ability to build complete systems and adapt quickly to frontend technologies.

---

## Frontend Implementation

* Built a complete UI with dynamic data rendering
* Integrated backend data into views and components
* Structured layouts and reusable components
* Implemented responsive design principles
* Designed flows for user interaction (profiles, posts, navigation)

Even though Blade was used, the system structure allows seamless migration to React due to its API-first design.

---

## Core Features

* User authentication and session handling
* Social features (posts, profiles, interactions)
* Event management system
* Basic transactional logic (payments and ticketing)
* Media handling with flexible relationships
* RESTful API designed for frontend consumption

---

## Architecture

* Service-based architecture (business logic separated from controllers)
* Thin controllers for maintainability
* Modular and scalable structure
* API-first design for frontend integration

---

## Database Design

The system uses a relational database with ~25 normalized tables (3NF), designed for scalability and flexibility.

### Key Design Decisions

* Full normalization to reduce redundancy
* Strong relational integrity with foreign keys
* Separation between users, content, and transactions
* Flexible structure for future scaling

### Main Entities

* Users → authentication and identity
* Profiles → extended user data
* Posts → main content system
* Interactions → likes, comments, engagement
* Events → event management
* Tickets → participation and inventory
* Transactions → basic payment handling

---

## Technical Highlights

* Designed and implemented a complete system from scratch
* Structured database with ~25 relational tables
* Built API optimized for frontend consumption
* Implemented scalable architecture using service-based design
* Developed complex logic for social features and transactions

---

## Deployment & Environment

* Configured local development environment for full-stack execution
* Managed backend services and database setup
* Handled environment variables and application configuration
* Ensured the system runs consistently in a development environment

This experience reflects practical understanding of how applications are deployed and maintained.

---------

## Tech Stack

**Frontend**

* Blade (server-rendered UI)
* Tailwind CSS
* Vite

**Backend**

* Laravel 10
* PHP 8.1+
* MySQL / PostgreSQL
* Laravel Sanctum

**Other**

* Redis (optional)

---

## Notes

* This project was developed as an MVP, prioritizing functionality and system design over code organization.
* A geolocation feature using a third-party API was removed to prevent runtime failures and improve stability.
* The system is structured to allow easy migration to a React-based frontend.

---

## Related Projects

* https://github.com/MarxWellB/crud-react
* https://github.com/MarxWellB/clima-news

---

## Quick Start

```bash
git clone https://github.com/MarxWellB/connectly-mvp.git
cd connectly-mvp
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```
