# 👨‍💻 My Contributions: Sura Nega

[← Back to README](../README.md)

**Role:** Co-Founder & Full-Stack Engineer
**Period:** February 2026 → present
**Team:** Two-person core engineering team
**Commits:** 357 of the project's 960 commits, including the first commit that started the repository

I work across the whole platform, from database schema and backend services to the admin portal, mobile screens and marketing websites. This page lists the systems I designed and built myself.

---

## Contents

1. [Project foundation & backend architecture](#1-project-foundation--backend-architecture)
2. [Pricing, fees & dispatch engine](#2-pricing-fees--dispatch-engine)
3. [Package / courier delivery (end to end)](#3-package--courier-delivery-end-to-end)
4. [Admin operations platform](#4-admin-operations-platform)
5. [Payments, settlements & finance](#5-payments-settlements--finance)
6. [Growth & marketing systems](#6-growth--marketing-systems)
7. [Ordering & checkout experience](#7-ordering--checkout-experience)
8. [Mobile app (React Native)](#8-mobile-app-react-native)
9. [Restaurant merchant portal](#9-restaurant-merchant-portal)
10. [Official website & partner restaurant websites](#10-official-website--partner-restaurant-websites)
11. [Quality, testing, DevOps & documentation](#11-quality-testing-devops--documentation)

---

## 1. Project foundation & backend architecture

- **Started the project.** I created the repository and the initial backend structure, then added cart, order and delivery routes on Node.js and Express.
- **Database migration.** I moved the data layer from **MySQL to PostgreSQL** with Sequelize ORM and versioned SQL migrations.
- **Authentication & identity:**
  - JWT authentication with registration and login validation middleware
  - Multi-role registration (customer, driver, restaurant owner, admin) with email verification
  - Phone OTP verification, password reset and change password
  - **Role switching**: one account can act as customer, driver or merchant
  - User-type-specific login, account activation and deactivation, a pending-approval flow for drivers and restaurants
  - Phone number normalization (with data migration scripts) and alternative phone numbers
  - A business rule that blocks one person from being both the creator and the driver of the same order
- **Admin authentication and roles.** Admin routes, super-admin-only settings, and admin permissions for sensitive modules such as coupons.
- **Realtime layer.** Socket.io for real-time order tracking and assignment, live order status updates, and admin notifications.
- **Media handling.** Image uploads for menus, categories and banners, with media URL resolution that works across mobile and web.

## 2. Pricing, fees & dispatch engine

- **Smart delivery fee calculation.** Fees are based on distance and peak hours, with **result caching**, unit tests for the distance calculator, and tax and service-fee handling.
- **Platform pricing controls:**
  - **Peak-hour and demand-surge toggles**, each with its own fee structure
  - Base-rate management with **schedule overrides**
  - **Commission schedules** for drivers and restaurants
  - Delivery fee levels for restaurant courier requests
  - Dual driver markup for food and package orders
- **Driver assignment:**
  - Assignment flow ranked by **distance and rating**, documented in a design doc
  - Order dispatch monitoring that promotes pending orders
  - Driver availability logic
- **Delivery tracking.** A simplified **5-stage delivery tracking** model designed for the Ethiopian market, plus a **delivery verification / handoff code**.
- **Service areas.** Dynamic service-area configuration with **geofence checks**, service-availability handling, and long-haul vehicle rules.

## 3. Package / courier delivery (end to end)

I built the courier product across backend, mobile, customer web, admin and merchant apps:

- Package models, services and screens, including the **Send Package** flow, active deliveries and tracking
- **Weight-tiered pricing**, from "up to 5 kg" to "up to 30 kg"
- Vehicle selection (**bicycle vs motorbike**), a **motorbike surge fee**, and a **bicycle cutoff**
- **"Who gets it?"**: send to yourself or to someone else, with a "use my details" shortcut
- Validation that stops the sender and recipient from having the same phone number
- Package **drafts**, saved terms agreement, and dropoff location handling
- **Package confirmation** for drivers and admins, and driver assignment for package orders
- **Admin Package Requests page** plus package metrics in the orders and analytics views
- **Restaurant courier requests**: a pricing structure, quote normalization and a service charge calculation

## 4. Admin operations platform

I built most of the **60-page admin web portal** (React 19 + Vite + Recharts):

| Area | What I built |
|---|---|
| **Dashboard** | KPI summary (orders today, week, month and all time; packages; active restaurants and drivers), recent orders, notification integration |
| **Merchants & drivers** | Verification and approval workflow, CRUD, restaurant profile editing, activation and deactivation, `PhoneInput` component, admin password reset |
| **Customers** | Search, pagination, account activation and deactivation |
| **Orders** | Live order monitor, filtering, **AssignDriverModal** for manual dispatch, **invoice export**, **Chapa refund** handling |
| **Phone orders** | A page for off-app orders taken by phone, with fixed company cuts and driver amounts |
| **Analytics & reports** | Analytics dashboard (KPI grid, charts, period comparison modal, export), revenue analytics, a reports module with preview, `PeriodCalendarPicker` |
| **Profit tracking** | Super-admin profit tracking and a **Platform Deductions** panel (journey reward costs and coupon discounts) |
| **Service control** | Super-admin control center: platform toggles, peak and surge switches, service availability |
| **Settings** | Service fee, delivery pricing and commission configuration |
| **Categories** | Category management with image upload |
| **Disputes & contact** | Dispute detail flow and contact messages from the website |
| **Notifications** | Admin notification system over Socket.io plus **Firebase web push** |

## 5. Payments, settlements & finance

- **Chapa payment gateway**: payment flow, **pending-payment handling** with user notifications, and **refunds**
- Early **telebirr** payment integration and delivery verification codes
- **Restaurant payment method modes**, plus a rule that deliveries over a set distance (5.5 km) require online payment
- **Driver wallets and debt management**, plus cash-on-delivery (COD) tracking
- **Settlements module**:
  - Drivers, restaurants and history tabs, with detailed summaries
  - **Settlement cycle preferences** and an editor component
  - **Receipt upload** for restaurant settlements
  - Search and filtering in settlement history, plus an open-balances note

## 6. Growth & marketing systems

- **Special offers**: an offer form modal, grouped lists, markup rate, split-share calculations, and **sales tracking**
- **Weekly rotation board**: a weekly offer schedule with entry status, notifications and **bearer funding** options
- **Hero carousel engine**: slide generation by priority and active sales, store-type filtering, and auto-fill exclusions
- **Ad banners**: banner management, a termination action, and **banner revenue tracking**
- **Coupons & referrals**:
  - Promo status filtering and sorting, a paused status, expiry date and time
  - Customer and restaurant search pickers, a promo recipients modal
  - Notification messages for individual coupons
- **Order Journey loyalty program**: milestone management, reward controls, customer progress ("7 / 10 orders"), gift hints, and notifications
- **Announcements**:
  - A broadcaster with a recipient picker, today/history tabs and localization
  - **Automated announcement campaigns** with import support
- **Food recommendation assistant**: an in-app assistant that recommends food, with session tracking, event logging and a backend schema

## 7. Ordering & checkout experience

- Order fee calculation and **server-synced cart** across devices
- **Happy-hour deals**
- **Preorders**: schedule an order for later, with a scheduling modal and food instructions
- **Order amendment**: add items to an existing order ("+ Add more food")
- A **3-minute customer cancellation window**, with order visibility rules for restaurants and drivers during that window
- **Delivery vs self-pickup**, with matching payment rules
- **Maximum items per order** and **dish capacity limits**
- **Multi-store support** (restaurants, supermarket / groceries, cosmetics, pharmacy) with **dynamic store themes** and a store type that stays selected
- Late-order banner, active order count, store-closure notifications
- **Post-delivery rating prompts** for the restaurant and the driver
- Dispute submission flow

## 8. Mobile app (React Native)

- Customer, driver and restaurant screens on **Android and iOS**
- **Google Maps** integration and location / address selection
- **Responsive scaling** for fonts and layout, and global font-scaling control
- Driver dashboard: order assignment popups, profile management, the delivery completion flow, and a call button in tracking cards
- Restaurant: menu management with **image upload**, happy hour configuration, and category handling
- Role-switching modal on profile screens, the registration-pending screen, and the double-back-to-exit gesture
- The food assistant component, announcement subscriptions, and in-app rating

## 9. Restaurant merchant portal

- Profile, **operating hours with live open/closed status**, order history
- **Incoming order alerts** with sound and visual notifications, and dynamic active-orders screens
- Regenerate pickup code, owner order date filters, and multi-store order type labels
- "Merchant Portal" branding and real-time socket fixes for active orders

## 10. Official website & partner restaurant websites

- **[cibetdelivery.com](https://cibetdelivery.com/)**: the official marketing website, with:
  - App download links and download stats
  - A contact form connected to the admin portal
  - Feature, FAQ, partner and phone-order sections
  - Working hours, motion design with **Anime.js**, and responsive layouts
- **Carmel Kitchen** website: a standalone branded restaurant site with:
  - Hero and **PizzaCraft** animated sections
  - Special dishes, an interactive photo stack, a gallery page, and a menu with cart
  - Smooth scrolling and navbar interactions
- **Sodran Donut** website: a "drift wall" animated donut menu, split-text animations, and custom delivery sections

## 11. Quality, testing, DevOps & documentation

- **Jest** test setup and unit tests (distance calculator, operating hours, special offers and more)
- **CI/CD workflow documentation**: GitHub Actions for test and lint, deploy, and CodeQL
- **Database schema documentation** and a **security details** document
- Phase 1 and Phase 2 implementation plans, the driver-assignment flow doc, and a testing strategy
- Developer tooling: Android emulator location scripts, a USB launcher, Metro bundler management, and local/LAN environment configuration
- Production deployment on a Linux VPS: **Nginx** multi-domain routing, **PM2**, **PostgreSQL**, and **Let's Encrypt** TLS

---

## Skills demonstrated

`System design` · `REST API design` · `Realtime systems (WebSockets)` · `Relational data modeling` · `Payment integration` · `Financial ledgers & settlements` · `Geolocation & geofencing` · `Dynamic pricing` · `Admin tooling & dashboards` · `React Native` · `React 19` · `Product thinking` · `Production operations` · `Localization (EN / AM / OM)`

[← Back to README](../README.md)
