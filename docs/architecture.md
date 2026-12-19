# 🏗️ Architecture

[← Back to README](../README.md)

![System architecture](../assets/architecture/system-architecture.svg)

## 1. Overview

Cibet Delivery is a **monorepo of seven applications** that share one Node.js backend and one PostgreSQL database.

```mermaid
flowchart TB
    subgraph Clients
        M["📱 Mobile App<br/>React Native<br/>Customer · Driver · Restaurant"]
        CW["🌐 Customer Web<br/>+ Telegram Mini App"]
        AW["🖥️ Admin Portal"]
        RW["🍽️ Merchant Portal"]
        OW["📣 cibetdelivery.com"]
        PW["🏪 Partner restaurant sites"]
    end

    NG["Nginx · TLS · multi-domain reverse proxy"]

    subgraph Backend["Node.js / Express (PM2)"]
        API["REST API<br/>JWT · RBAC · validation"]
        WS["Socket.io<br/>orders · GPS · admin alerts"]
        SV["Domain services<br/>dispatch · pricing · finance · growth"]
        JOB["Monitors<br/>dispatch · offers lifecycle · campaigns"]
    end

    DB[("PostgreSQL<br/>64 models · 86 migrations")]

    subgraph External
        CH["Chapa payments"]
        FCM["Firebase FCM"]
        TG["Telegram Bot API"]
        GEO["Google Maps / Nominatim"]
        SMS["SMS OTP · Email"]
    end

    M & CW & AW & RW & OW & PW --> NG --> API & WS
    API --> SV --> DB
    WS --> SV
    JOB --> SV
    SV --> CH & FCM & TG & GEO & SMS
```

## 2. Backend structure

The backend is split into clear layers:

```
routes/        → 29 route modules (auth, orders, drivers, restaurants, admin, payments,
                 settlements, package-delivery, geo, ...)
controllers/   → 37 controllers: HTTP layer, validation, response shaping
services/      → 77 services: all business logic
                 ├─ dispatch      driverAssignmentService, driverAssignmentMonitor, packageDispatchService
                 ├─ pricing       fee calculation, packagePricingService, commission schedules
                 ├─ finance       paymentService, chapaRefundService, settlement + ledger + receipts
                 ├─ growth        coupons, special offers, banners, orderJourneyService, campaigns
                 ├─ platform      platformControlService (kill switches), service areas / geofence
                 └─ messaging     firebaseService, smsService, telegram bots (4 roles)
socket/        → connection setup, order handler, delivery (GPS) handler, notifications
models/        → 64 Sequelize models
migrations/    → 86 versioned SQL migrations
__tests__/     → 40+ Jest suites
```

**Design principles**
- **Thin controllers, rich services.** Business rules live in services, so REST handlers, socket handlers and background monitors can all reuse them.
- **Server-side pricing.** Every fee (delivery, service, surge, package weight) is calculated on the server. Clients only display the quote.
- **Snapshots.** Order items store a price snapshot, so later menu changes never rewrite history.
- **Status history tables** for orders and packages give a full audit trail.

## 3. Food order lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending: customer places order
    pending --> cancelled: customer cancels (3-min window)
    pending --> confirmed: restaurant accepts
    confirmed --> preparing
    preparing --> ready: food ready
    ready --> picked_up: driver verifies pickup code
    picked_up --> in_transit
    in_transit --> delivered: customer handoff code verified
    pending --> cancelled: restaurant rejects / admin
    delivered --> [*]
    cancelled --> [*]: Chapa refund if paid online
```

- **Fulfilment types:** `delivery` or `pickup`
- **Payment status:** `pending → paid | failed → refunded`
- **Driver assignment** starts automatically. It ranks nearby available drivers by distance and rating. A monitor promotes stuck orders, and admins can assign a driver by hand from the Orders page.

## 4. Package (courier) lifecycle

```mermaid
stateDiagram-v2
    [*] --> available: customer / restaurant creates request + pays quote
    available --> assigned: dispatch to nearest suitable driver (bicycle / motorbike)
    assigned --> picked_up
    picked_up --> in_transit
    in_transit --> delivered: confirmation
    available --> cancelled
    assigned --> cancelled
    delivered --> [*]
```

**Package pricing inputs:** distance, weight tier (5–30 kg), vehicle type, motorbike surge, bicycle distance cutoff, long-haul rules, first-order discounts.

## 5. Realtime flow (driver GPS)

```mermaid
sequenceDiagram
    participant D as Driver app
    participant S as Socket.io server
    participant C as Customer app / web
    participant A as Admin portal
    D->>S: location update (background tracker)
    S->>S: persist latest position
    S-->>C: driver:location (order room)
    S-->>A: live order monitor update
    Note over C: Map marker + ETA update
```

## 6. Payments & settlement flow

```mermaid
flowchart LR
    O[Order delivered] --> L[Settlement ledger entries]
    L --> R[Restaurant share<br/>minus commission]
    L --> D[Driver share<br/>delivery fee minus platform cut]
    L --> P[Platform revenue<br/>service fee, commissions, banners]
    COD[Cash on delivery] --> W[Driver wallet / COD debt]
    W --> D
    R --> S[Weekly settlement cycle]
    D --> S
    S --> RC[Receipt upload + approval]
```

- **Chapa** handles online payments. A pending-payment service reconciles abandoned checkouts, and a refund service handles cancellations.
- **Commission schedules** for drivers and restaurants can change over time without rewriting past settlements.
- **Profit tracking** subtracts platform deductions (coupon discounts, loyalty reward costs) to show true margin.

## 7. Deployment

```mermaid
flowchart LR
    GH[GitHub repo] -->|git pull| VPS
    subgraph VPS["Linux VPS"]
        NG[Nginx + Let's Encrypt]
        PM2[PM2: Node backend]
        PG[(PostgreSQL)]
        DIST[Static SPA builds<br/>website · admin · merchant · customer]
    end
    NG --> DIST
    NG --> PM2 --> PG
    EAS[EAS Build / Gradle] --> STORES[Google Play · App Store]
```

**Release process**
1. Pull the deploy branch and run DB migrations.
2. Rebuild the web apps (Vite) and set static file permissions.
3. Restart PM2 and reload Nginx.
4. For mobile releases, bump versions across all platform files, then build with Gradle (Android) or EAS (iOS).
5. Trigger the forced in-app update **only after** the store build is fully live.

[← Back to README](../README.md)
