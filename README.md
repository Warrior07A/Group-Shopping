# 📦 BatchCart – Group Ordering Platform

## 🧠 Overview
BatchCart is a hyperlocal group-ordering platform designed for shared communities like hostels, PGs, and offices. It enables multiple users to combine their orders into a single batch, reducing delivery costs and improving convenience.
Instead of individuals placing separate orders with high delivery fees, BatchCart introduces time-bound order windows, aggregates items into a shared cart, and places a single consolidated order via Swiggy MCP APIs.

## 🚀 Problem Statement
In shared living environments:
- Users avoid ordering due to high delivery charges
- Coordination via WhatsApp groups is messy and unreliable
- Payment splitting is manual and error-prone
- Trust issues arise around order placement and fairness

BatchCart solves this by providing:
- Structured group ordering
- Automated cost splitting
- Transparent and prepaid transactions

## 🏗️ Tech Stack
### Frontend
- React (Next.js) – fast, scalable UI
- Tailwind CSS – rapid styling
- PWA Support – mobile-friendly without native apps

### Backend
- Node.js (Express / Fastify) – API layer
- REST-based architecture

### Database & Caching
| Technology | Usage |
| --- | --- |
| PostgreSQL | transactional data (users, orders, payments) |
| Redis | caching, active sessions, timers |

### Payments 
Razorpay / Cashfree (UPI) – prepaid model 
 
### Notifications 
Firebase Cloud Messaging (FCM) / Web Push 
 
## 🔄 Core Workflow
d1. **Batch Creation**
   - A user (runner) creates a batch.
   - Sets a time window (e.g., 10 minutes).
2. **Product Discovery**
   - Backend fetches product catalog via MCP APIs.
   - Results cached in Redis for performance.
3. **Virtual Cart (Core Layer)**
   - Users add items to a shared batch cart.
   - Stored in backend (not directly in Swiggy).
4. **Cost Calculation**
   - System dynamically computes:
     - Total cart value,
     - Delivery fee split,
     - Per-user payable amount,
     - Savings vs individual order.
5. **Payment (Prepaid Model)**
   - Users must pay before batch closes.
   - Ensures commitment and eliminates trust issues.
6. **Batch Lock**
   - When timer expires:
     - Cart is frozen.
     - No new items allowed.
b7. **Order Placement**
d    - Virtual cart → converted into MCP-compatible cart.
d    - Backend places single consolidated order via MCP.
 
to be continued...
