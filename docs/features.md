# ✨ Features

[← Back to README](../README.md)

Cibet Delivery serves four groups of people: **customers**, **drivers**, **merchants** (restaurants and shops) and the **operations team**. Each group has its own app or role.

---

## 🧑 Customer (Mobile App · Web · Telegram Mini App)

### Discover
- Four store types: **Restaurants, Groceries, Cosmetics, Pharmacy**. Each has its own theme and categories.
- Autoplay **hero carousel** of promotions and banners
- **Special offers**, popular dishes, "Order Again" one-tap reorder
- Restaurants sorted by distance, showing live **open/closed** status, ratings and estimated time
- Search, favorites, category filters

### Order
- Server-synced cart that stays the same across devices
- Item customization, food instructions, happy-hour deals
- **Preorders**: schedule an order for later
- **Delivery or self-pickup**
- Pin-drop address on a street map, plus saved Home and Work addresses
- Coupons and promo codes at checkout
- Transparent fee breakdown: subtotal, distance-based delivery fee, service fee
- Payment by **cash on delivery** or **Chapa** (telebirr, CBE Birr, M-Pesa, E-Birr, Amole, bank transfer, cards)
- Online payment is required for long-distance deliveries (over 5.5 km)

### Track & after-order
- Live 5-stage order timeline, with the driver card and live GPS position
- **Handoff verification code** for a safe delivery at the door
- Cancel within a **3-minute window**
- **Add more food** to an order that is already placed
- Rate the restaurant and the driver after delivery
- Report a problem (disputes)

### Courier: Send Package
- Send to **me** or to **someone else**
- Package category: document, food, clothing, electronics, other
- Weight tiers from **up to 5 kg** to **up to 30 kg**
- Vehicle: **bicycle** (cheaper, for light items) or **motorbike** (faster, for heavier items)
- Instant quote, live tracking, cancellation timer, delivery confirmation

### Account
- **Order Journey** loyalty: earn a reward every N orders
- Invite friends (referrals), My Coupons
- **English, Amharic, Afaan Oromoo**; light, dark or system theme
- Push notifications and announcements

---

## 🛵 Driver (Mobile App)
- Availability toggle, incoming delivery popups, available orders
- Active delivery flow: pickup, call the customer or restaurant, complete with code verification
- Package pickup and drop-off flow with recipient contact
- Background GPS tracking
- Earnings, wallet, COD balance and settlements
- Vehicle schedules and shifts

---

## 🍽️ Merchant / Restaurant (Mobile App · Merchant Web Portal)
- Incoming orders with **sound and visual alerts**, accept or reject, active orders
- Pickup code (which can be regenerated)
- Menu management: items, prices, images, stock toggle, happy hour, dish capacity limits
- Operating hours with live open/closed status
- **Request a courier** for their own deliveries, with an instant quote
- Order history, revenue and settlement breakdown

---

## 🖥️ Operations Team (Admin Portal)

| Module | Capabilities |
|---|---|
| Dashboard | Live KPIs: orders (today, week, month, all time), packages, active restaurants and drivers |
| Merchants / Drivers / Customers | Onboarding, document verification, approval, activation and deactivation, password reset |
| Orders | Live monitor, manual driver assignment, invoice export, refunds |
| Phone Orders | Take orders for customers who call in, including from shops not listed in the app |
| Restaurant & Package Requests | Monitor courier requests |
| QR Menu Sync | Sync menus for partner restaurants |
| Settlements | Driver and restaurant payouts, cycles, receipts, history |
| Analytics / Reports / Profit | Charts, period comparisons, exports, profit and platform deductions |
| Special Offers | Offer management, weekly rotation board, funding split |
| Featured & Popular / Ad Banners | Control what appears on home screens, with banner revenue tracking |
| Coupons & Referrals | Create, target, pause and track promo codes |
| Order Journey | Configure loyalty milestones and rewards |
| Announcements | Targeted push broadcasts and automated campaigns |
| Categories | Category management with images |
| Disputes | Customer complaints and contact messages |
| Service Control & Settings | Kill switches, service areas, peak and surge pricing, fees, commissions |

---

## 🔔 Cross-cutting
- **Realtime** updates over Socket.io (orders, driver location, admin alerts)
- **Push notifications** via Firebase Cloud Messaging (mobile and web)
- **Telegram bots** for customers, restaurants, partners and admins
- **SMS OTP** and email
- Geofenced **service areas**
- Forced app-update mechanism for mobile releases

[← Back to README](../README.md)
