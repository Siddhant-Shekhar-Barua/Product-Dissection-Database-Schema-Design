# Product Dissection & Database Schema Design

**Case Study: Zomato (Food Delivery Platform)**

## Table of Contents

1. [Overview](#1-overview)
2. [Problem-Solving Analysis](#2-problem-solving-analysis)
3. [Platform Features & User Interactions](#3-platform-features--user-interactions)
4. [ER Modeling Approach](#4-er-modeling-approach)
5. [Database Schema Design (SQL Implementation)](#5-database-schema-design-sql-implementation)
6. [Challenges, Optimization & Future Improvements](#6-challenges-optimization--future-improvements)

---

## 1. Overview

Zomato is a meal delivery service that helps customers find local eateries, browse menus, read reviews, and place online orders for takeout or delivery. It is a digital link between hunger and happiness.

- **Founded:** 2008 as *Foodiebay*, a restaurant-finding website, by Deepinder Goyal and Pankaj Chaddah.
- **Growth:** Evolved into a full food delivery and dining ecosystem connecting patrons, eateries, and delivery partners in 1,000+ locations worldwide.
- **Scale (2025):** 85M+ monthly active users, operations in 24+ countries, millions of orders processed daily.
- **Features:** Eco-friendly packaging, real-time order tracking.

### Why is it popular?

User-first strategy, AI-powered personalization, open reviews, and a wide range of services, including delivery, **Zomato Gold** (subscription) and **Hyperpure** (B2B restaurant supplies).

---

## 2. Problem-Solving Analysis

Zomato uses a data-driven approach to solve real-world problems:

| Problem | Zomato's Solution |
|---|---|
| **Discovery Friction:** users struggle to find restaurants matching their budget/location | **Location-based Search:** filtered listings and transparent digital menus |
| **Operational Inefficiency:** manual order processing leads to errors and delays | **Automated Lifecycle:** end-to-end automation from placement to delivery |
| **The Trust Gap:** difficulty assessing restaurant quality beforehand | **Social Proof:** a robust ratings and review system |

### Case 1: Enhancing User Convenience (Customer Flow)

- **Difficulty:** Traditional ordering has fragmented information (paper menus), no pricing visibility, no tracking accountability, and disjointed payment steps. This causes high bounce rates and "decision fatigue".
- **Platform Solution:** Restaurant discovery, real-time menu status, checkout, and transactional tracking in a single client interface.
- **Database Mapping & State Logic:** Rows move through an explicit lifecycle state schema. A customer's session modifies `order_status` in the `Orders` table. With strict RDBMS constraints, an order cannot move to `Preparing` unless a matching row with status `Success` has been validated in the `Payments` table (One-to-One relationship).

### Case 2: Supporting Restaurant Operations (Vendor Flow)

- **Difficulty:** Restaurant owners work on thin margins with high logistical volatility. Without automated data ingestion, kitchens record phone orders manually, fail to track item supply in real time, mismanage payouts, and lose money to human error.
- **Platform Solution:** An automated merchant backend dashboard that visualizes structured transactional data.
- **Database Mapping & Integrity Logic:** `Menu_Items` has a boolean `availability_status`. If a kitchen runs out of an ingredient, an update sets `availability_status = FALSE`. Foreign key constraints then prevent new rows in the `Order_Items` bridge table from pointing to an unavailable `menu_item_id`, stopping order failure before it reaches the kitchen.

### Case 3: Building and Maintaining Customer Trust (Review Flow)

- **Difficulty:** Ordering from an unknown restaurant gives no signal about cleanliness, portions, or taste. This "Trust Gap" makes users leave without ordering.
- **Platform Solution:** An open 1-5 star rating and text review system for every restaurant, using social proof to build confidence.
- **Database Mapping & Simple Logic:** A `Reviews` table connects a `User` to a `Restaurant`. Each review sets two main columns, `rating` and `review_text`. The app averages all ratings for a restaurant and shows it at the top of the page (e.g. ⭐ 4.5/5).

### Case Study Summary

Through its integrated ecosystem, Zomato addresses food accessibility, operational efficiency, and trust. A well-structured schema lets the platform store, organize, and analyze data for seamless interaction among users, restaurants, and delivery partners. This sets the foundation for the ER model and database schema below.

---

## 3. Platform Features & User Interactions

| Feature | Description |
|---|---|
| **User Registration & Profile Management** | Create accounts, manage personal details, save delivery addresses, track order history |
| **Restaurant Discovery** | Browse by location, cuisine, ratings, and pricing |
| **Menu Browsing & Food Ordering** | Restaurants upload menus with pricing and availability; users select items and place orders |
| **Online Payments** | UPI, cards, or wallets |
| **Order Tracking & Delivery** | Real-time tracking of preparation and delivery status |
| **Ratings & Reviews** | User feedback and ratings that help others decide |

These interactions generate large volumes of structured data, so effective database design is essential for reliability and scalability.

---

## 4. ER Modeling Approach

The ER modeling phase translates business requirements into a structured logical representation of data: identify entities, define attributes, and establish relationships.

### 4.1 Identification of Core Entities

| # | Entity | Description |
|---|---|---|
| 1 | `Users` | Customers who browse restaurants and place orders |
| 2 | `Restaurants` | Food providers registered on the platform |
| 3 | `Menu_Items` | Individual food items offered by restaurants |
| 4 | `Orders` | Transactions placed by users |
| 5 | `Order_Items` | Bridge entity linking orders and menu items |
| 6 | `Payments` | Payment records associated with orders |
| 7 | `Reviews` | Feedback provided by users for restaurants |
| 8 | `Delivery_Partners` | Individuals responsible for delivering orders |

**Why these entities?** They were chosen as the minimum yet essential building blocks to support the complete ordering lifecycle of a food delivery platform similar to Zomato or Swiggy, from browsing menu items to completing payments.

### 4.2 Definition of Attributes

**Users**
- `user_id` (PK)
- `name`
- `email`
- `phone`
- `address`
- `created_at`

**Restaurants**
- `restaurant_id` (PK)
- `name`
- `location`
- `cuisine_type`
- `rating`
- `is_active`

**Menu_Items**
- `menu_item_id` (PK)
- `restaurant_id` (FK)
- `item_name`
- `price`
- `availability_status`

**Orders**
- `order_id` (PK)
- `user_id` (FK)
- `restaurant_id` (FK)
- `delivery_partner_id` (FK)
- `order_date`
- `total_amount`
- `order_status`

**Order_Items**
- `order_item_id` (PK)
- `order_id` (FK)
- `menu_item_id` (FK)
- `quantity`
- `item_price`

**Payments**
- `payment_id` (PK)
- `order_id` (FK)
- `payment_method`
- `payment_status`
- `payment_date`

**Reviews**
- `review_id` (PK)
- `user_id` (FK)
- `restaurant_id` (FK)
- `rating`
- `comment`
- `review_date`

**Delivery_Partners**
- `delivery_partner_id` (PK)
- `name`
- `phone`
- `vehicle_type`
- `availability_status`

These attributes were selected for data completeness while avoiding redundancy.

### 4.3 Identification of Relationships

| Relationship | Cardinality |
|---|---|
| A User places multiple Orders | One-to-Many |
| A Restaurant receives multiple Orders | One-to-Many |
| A Restaurant offers multiple Menu_Items | One-to-Many |
| An Order contains multiple Menu_Items, and a Menu_Item can appear in multiple Orders | Many-to-Many |
| A User can write multiple Reviews | One-to-Many |
| A Restaurant can have multiple Reviews | One-to-Many |
| A Delivery Partner delivers multiple Orders | One-to-Many |
| Each Order has one associated Payment | One-to-One |

### 4.4 Resolution of Many-to-Many Relationships

Many-to-many relationships cannot be implemented directly in a relational database. The Orders-Menu_Items relationship is resolved with an associative entity, **`Order_Items`**, which holds foreign keys to both `Orders` and `Menu_Items` plus extra attributes (`quantity`, `item_price`). This gives flexibility, scalability, and normalization.

### 4.5 Logical Validation of the ER Model

The model was validated by checking that it supports key business queries:

- Total revenue generated by a restaurant
- Order history of a user
- Average ratings for restaurants
- Most ordered menu items
- Delivery performance

### Conclusion of ER Modeling Phase

The phase produced a conceptual blueprint for the logical schema: entities, attributes, relationships, and resolved many-to-many dependencies. It enables data management, integrity enforcement, and efficient querying in the schema design phase.

---

## 5. Database Schema Design (SQL Implementation)

After ER modeling, the conceptual design was translated into a relational schema in **PostgreSQL**, with primary keys, foreign keys, and integrity constraints for consistency and scalability.

```sql
CREATE TABLE users (
    user_id    SERIAL PRIMARY KEY,
    name       VARCHAR(100) NOT NULL,
    email      VARCHAR(150) UNIQUE NOT NULL,
    phone      VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

> **Note:** The source document shows the SQL for the `users` table only. The remaining tables are defined by the attribute lists in section 4.2.

---

## 6. Challenges, Optimization & Future Improvements

### 6.1 Challenges Faced during Design

- **Entity Identification & Boundary Setting:** Finding the minimum number of entities to support the full order lifecycle without over-complicating the schema.
- **Handling Many-to-Many Relationships:** Linking `Orders` and `Menu_Items` directly would cause redundancy, so the associative entity `Order_Items` was needed to track quantities and historical prices.
- **Balancing Simplicity and Completeness:** Simple enough for fast reads, complete enough for analytics such as revenue tracking and user behavior analysis.

### 6.2 Applied Optimizations

- **Normalization (3NF):** `Payments` and `Order_Items` are separate tables, reducing data anomalies so each fact is stored once.
- **Standardized Relationship Mapping:** `SERIAL` primary keys and strictly enforced foreign keys ensure referential integrity (an order can never reference a non-existent restaurant or user).
- **Temporal Tracking:** `created_at` and `order_date` timestamps support time-series analysis and delivery performance monitoring.

### 6.3 Future Improvements & Scaling

- **Database Indexing:** Add B-tree indexes on `user_id`, `restaurant_id`, and `order_date` to speed up search and retrieval.
- **Read-Only Replicas:** Offload heavy analytical queries (e.g. the yearly recap "wrapped") from the primary transaction database.
- **Geospatial Data Types:** Use PostGIS for the `location` attribute in `Restaurants` for precise distance calculations and faster "Nearby" search.
- **Constraint Hardening:** Add `CHECK` constraints (e.g. `price > 0`, `rating` between 1 and 5) so bad data never enters the system.
