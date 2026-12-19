# 🛠️ Technologies

[← Back to README](../README.md)

## Backend

| Technology | Used for |
|---|---|
| **Node.js + Express** | REST API server (29 route modules, 37 controllers, 77 services) |
| **PostgreSQL** | Main relational database. Replaced MySQL early in the project because the order, ledger and settlement data needed strong relational integrity. |
| **Sequelize ORM** + raw SQL migrations | 64 models, 86 versioned migrations |
| **Socket.io** | Realtime order status, driver GPS streaming, admin notifications |
| **JWT + bcrypt** | Stateless authentication and password hashing |
| **express-validator** | Request validation |
| **Helmet, CORS, express-rate-limit, compression** | API hardening and performance |
| **Multer + Cloudinary** | Image uploads (menus, banners, categories, receipts) |
| **PDFKit** | Invoice and settlement receipt generation |
| **Winston + Morgan** | Structured logging |
| **firebase-admin** | Push notifications (FCM) |
| **Telegram (GramJS / Bot API)** | Telegram bots for customers, restaurants, partners and admins |
| **Resend** | Transactional email |
| **Jest** | Backend unit and integration tests (40+ suites) |

## Mobile

| Technology | Used for |
|---|---|
| **React Native** (Android & iOS) | One app with Customer, Driver and Restaurant roles |
| **Redux Toolkit + React Redux** | App state (auth, cart, orders, driver) |
| **React Navigation** | Role-based navigators (stack and bottom tabs) |
| **react-native-maps** | Google Maps, location picking, live tracking |
| **@react-native-firebase/messaging** | Push notifications |
| **socket.io-client** | Realtime updates |
| **React Hook Form + Yup** | Forms and validation |
| **React Native Paper, Vector Icons, SVG** | UI components |
| **Native iOS module (Objective-C, CoreLocation)** | Reliable location on iOS (React Native bridgeless architecture) |
| **EAS Build / Gradle** | iOS and Android release builds |

## Web apps

| Technology | Used for |
|---|---|
| **React 19 + Vite** | Customer web, admin portal, merchant portal |
| **React Router** | Client-side routing |
| **Recharts** | Admin analytics and charts |
| **TipTap** | Rich-text editor (announcements, legal pages) |
| **Leaflet / React-Leaflet + OpenStreetMap / Nominatim** | Map picker and geocoding on web |
| **Firebase JS SDK** | Admin web push notifications |
| **Telegram WebApp** | Customer web inside Telegram as a Mini App |

## Marketing sites

| Technology | Used for |
|---|---|
| **React + Vite** | cibetdelivery.com |
| **GSAP, Anime.js, Motion, Lenis, OGL** | Animations, smooth scrolling, WebGL effects |
| **Express** | Download and stats server for the website |

## Payments & integrations

- **Chapa**: payment gateway with telebirr, CBE Birr, M-Pesa, E-Birr, Amole, bank and card payments, plus refunds
- **Google Maps / Nominatim**: geocoding, reverse geocoding, distance
- **Firebase Cloud Messaging**, **SMS OTP**, **Telegram Bot API**

## Infrastructure & DevOps

- **Linux VPS** with **Nginx** reverse proxy and multi-domain routing
- **PM2** process management
- **Let's Encrypt** TLS (Certbot)
- **GitHub Actions**: CI (lint and test), CD (deploy), CodeQL security scanning
- **Google Play Console** and **App Store Connect / TestFlight** release pipelines

[← Back to README](../README.md)
