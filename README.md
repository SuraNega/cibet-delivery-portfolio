<div align="center">

# 🛵 Cibet Delivery

### An on-demand delivery platform for food, groceries, pharmacy, cosmetics and courier packages, live in Ethiopia

**Portfolio & case study by [Sura Nega](https://github.com/SuraNega)**, Co-Founder & Full-Stack Engineer

[![Website](https://img.shields.io/badge/Website-cibetdelivery.com-D96B27?style=for-the-badge&logo=googlechrome&logoColor=white)](https://cibetdelivery.com/)
[![Google Play](https://img.shields.io/badge/Google_Play-Live-34A853?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.cibet)
[![App Store](https://img.shields.io/badge/App_Store-Live-0D96F6?style=for-the-badge&logo=appstore&logoColor=white)](https://apps.apple.com/us/app/cibet-delivery/id6820234819)

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?logo=socketdotio&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?logo=react&logoColor=black)
![React 19](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?logo=redux&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_FCM-FFCA28?logo=firebase&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)

</div>

---

> **Note:** This repository is a **portfolio showcase**. Cibet Delivery is a commercial product, so its source code is private. This repo documents the product, its architecture and **my personal role and contributions** in building it.

## 📌 At a Glance

| | |
|---|---|
| **Product** | Multi-vendor delivery platform: restaurants, groceries, pharmacy, cosmetics + door-to-door courier |
| **Market** | Bishoftu, Babogeya & Dukem, Ethiopia 🇪🇹 |
| **My role** | Co-Founder & Full-Stack Engineer: backend architecture, admin platform, payments & settlements, package delivery, web & mobile features |
| **Team** | Two-person engineering team |
| **Timeline** | February 2026 → present (in production) |
| **Status** | ✅ Live on **Google Play**, **App Store** and **web**, with 17+ partner merchants |
| **Languages** | English · Amharic (አማርኛ) · Afaan Oromoo |

## 🔗 Live Links

| Platform | Link |
|---|---|
| 🌐 Company website | [cibetdelivery.com](https://cibetdelivery.com/) |
| 🤖 Android app | [Google Play: Cibet Delivery](https://play.google.com/store/apps/details?id=com.cibet) |
| 🍎 iOS app | [App Store: Cibet Delivery](https://apps.apple.com/us/app/cibet-delivery/id6820234819) |

---

## 🧭 What I Built: Summary

I co-founded the platform and started its codebase. I'm one of its two core engineers, and I work across the **entire stack**:

- 🏗️ **Laid the foundation.** I created the initial repository and backend structure, moved the database from MySQL to **PostgreSQL**, and built **JWT authentication** with multi-role registration, OTP phone verification and role switching.
- 🧮 **Pricing & dispatch engine.** I built distance-based delivery fees with caching, peak-hour and demand-surge pricing, commission schedules, and driver assignment ranked by **distance and rating**.
- 📦 **Package / courier delivery, end to end.** This covers weight tariffs, vehicle types (bicycle / motorbike), surge and long-haul rules, drafts, recipient handling, driver confirmation, and admin oversight.
- 🖥️ **Admin operations platform.** I built most of the 60-page admin portal: dashboards, analytics, reports, profit tracking, settlements, service control, special offers, ad banners, coupons, the Order Journey loyalty program, phone orders and announcements.
- 💳 **Payments & finance.** I integrated **Chapa** and handle refunds. I also built driver wallets and COD debt tracking, weekly settlement cycles, receipt uploads and invoice export.
- 🛒 **Ordering experience.** I built server-synced carts, **preorders**, "add more food" to an existing order, a 3-minute cancellation window, delivery vs self-pickup, and multi-store types with dynamic themes.
- 📱 **Mobile, web and marketing sites.** I worked on many React Native screens, the restaurant merchant portal, the **official website** (cibetdelivery.com) and standalone partner restaurant websites.

➡️ **Full breakdown:** [docs/my-contributions.md](docs/my-contributions.md)

---

## 📱 Mobile App: Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/mobile-splash.jpg" width="200" alt="Splash screen"/><br/><sub><b>Splash screen</b></sub></td>
    <td align="center"><img src="assets/screenshots/mobile-home.jpg" width="200" alt="Customer home"/><br/><sub><b>Home</b>: store types, hero carousel, categories, nearby restaurants</sub></td>
    <td align="center"><img src="assets/screenshots/mobile-home-popular.jpg" width="200" alt="Popular dishes and reorder"/><br/><sub><b>Popular dishes, Order Again</b> & courier entry</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/mobile-send-package.jpg" width="200" alt="Send package"/><br/><sub><b>Send Package</b>: recipient, category, weight tier, vehicle</sub></td>
    <td align="center"><img src="assets/screenshots/mobile-checkout.jpg" width="200" alt="Checkout"/><br/><sub><b>Checkout</b>: delivery / self-pickup, address, Chapa</sub></td>
    <td align="center"><img src="assets/screenshots/mobile-order-summary.jpg" width="200" alt="Order summary"/><br/><sub><b>Order summary</b>: distance fee, service fee, coupons</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/mobile-profile-journey.jpg" width="200" alt="Profile and Order Journey"/><br/><sub><b>Profile</b>: Order Journey loyalty, language, theme</sub></td>
    <td colspan="2" valign="middle">
      <b>Highlights shown</b>
      <ul>
        <li>4 store types (Restaurants, Groceries, Cosmetics, Pharmacy) with their own themes</li>
        <li>Distance-based delivery fee shown live (e.g. <i>45.77 km</i>)</li>
        <li>Rule: deliveries over 5.5 km require online payment</li>
        <li>Weight-tiered courier pricing (5–30 kg) and choice of vehicle</li>
        <li>Order Journey: a reward milestone every N orders</li>
      </ul>
    </td>
  </tr>
</table>

## 🖥️ Admin Operations Portal

<img src="assets/screenshots/admin-operations-hub.png" alt="Admin dashboard" width="100%"/>

<sub>The super-admin operations hub shows:
<br/>• <b>Live KPIs</b>: orders today, week, month and all time; packages; active restaurants; online drivers
<br/>• <b>Live delivery map</b> with driver routes, plus on-the-road and idle driver counts and average ETA
<br/>• <b>Active deliveries</b> with status and ETA progress
<br/>• <b>Recent orders</b>, <b>top restaurants</b> this month, and a <b>driver status</b> split
<br/>The sidebar groups modules into Orders, Partners, Finance and Marketing. <i>Customer names are blurred for privacy.</i></sub>

## 🌐 Official Website: [cibetdelivery.com](https://cibetdelivery.com/)

<img src="assets/screenshots/website-hero.png" alt="Website hero" width="100%"/>

<table>
  <tr>
    <td><img src="assets/screenshots/website-features.png" alt="Website features" width="100%"/><br/><sub><b>Feature grid</b>: tracking & handoff code, payments, multi-store, pin-drop, 3 languages, courier</sub></td>
    <td><img src="assets/screenshots/website-partners.png" alt="Partners and call-to-order" width="100%"/><br/><sub><b>17+ partners</b> carousel & phone-order call to action</sub></td>
  </tr>
</table>

---

## 🏗️ System Architecture

<img src="assets/architecture/system-architecture.svg" alt="System architecture" width="100%"/>

The platform has **seven applications** sharing one Node.js backend:

| App | Stack | Purpose |
|---|---|---|
| **Backend API** | Node.js, Express, Sequelize, PostgreSQL, Socket.io | REST API, realtime events, dispatch, pricing, finance |
| **Mobile app** | React Native (Android & iOS), Redux Toolkit | One app with three roles: Customer, Driver, Restaurant |
| **Customer web** | React 19, Vite, Leaflet | Browser ordering + Telegram Mini App |
| **Admin portal** | React 19, Vite, Recharts, TipTap | Operations, finance, marketing, platform control |
| **Merchant portal** | React 19, Vite | Restaurant order handling, menu, hours, courier requests |
| **Official website** | React, Vite, GSAP, Anime.js, Express | Marketing site, app downloads, contact |
| **Partner websites** | React, Vite / vanilla JS | Standalone branded sites for partner restaurants |

➡️ Deep dive: [docs/architecture.md](docs/architecture.md)

## 📊 Scale of the Codebase

| Metric | Count |
|---|---|
| Applications in the monorepo | **7** |
| Database models | **64** |
| SQL migrations | **86** |
| Backend controllers / services / route modules | **37 / 77 / 29** |
| Mobile screens | **72** |
| Admin portal pages | **60** |
| Backend automated test suites (Jest) | **40+** |
| Total commits (Feb – Dec 2026) | **960** (357 authored by me) |

---

## 📚 Documentation

| Document | What's inside |
|---|---|
| [✨ Features](docs/features.md) | Every feature, app by app |
| [🛠️ Technologies](docs/technologies.md) | Full tech stack and why each piece was chosen |
| [🏗️ Architecture](docs/architecture.md) | System design, data flows, order and package lifecycles, deployment |
| [👨‍💻 My Contributions](docs/my-contributions.md) | Detailed breakdown of what I designed and built |

---

<div align="center">

**Sura Nega**, Full-Stack Engineer

[GitHub](https://github.com/SuraNega) · [Cibet Delivery](https://cibetdelivery.com/)

<sub>© 2026 Sura Nega. Screenshots and the Cibet brand belong to Cibet Delivery. Shown with permission for portfolio purposes.</sub>

</div>
