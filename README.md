# Thindaam Kirana — Multi-Store + Warehouse/Darkstore + Billing + Employee Roles

## Overview
Thindaam Kirana is a SaaS platform designed to digitize inventory, billing, and delivery operations for rural & semi-urban Kirana stores, warehouses, and darkstores. It supports multi-store management, central warehouse integration, real-time billing, and role-based employee access. The platform enables owners to track stock, sales, deliveries, and employees across locations in a unified dashboard.

---

## Features

### 1. Multi-Store Management
- Add & manage multiple stores under one account.
- Store-level dashboards with sales, stock, and delivery metrics.
- Separate billing and inventory per store.
- Centralized control for owners to monitor all stores.

**Example:**
- Store A (Village 1) → independent billing, delivery team, inventory.
- Store B (Village 2) → independent operations but linked to central owner account.

---

### 2. Warehouse / Darkstore Integration
- Central warehouse for bulk stock storage.
- Automated stock transfers to stores based on demand & reorder levels.
- Darkstore mode for fast delivery (no walk-in customers, only online orders).
- Real-time stock sync between warehouse and stores.

**Example:**
- Warehouse in Town X supplies Store A and Store B.
- Store A runs out of rice → auto stock request to Warehouse.
- Warehouse dispatches stock → Store A inventory updates automatically.

---

### 3. Billing System
- POS billing for walk-in customers.
- Online order billing (integrated with delivery module).
- GST & non-GST billing support.
- Barcode scanning for quick checkout.
- Daily sales report generation.

**Example:**
- Walk-in customer buys 2kg sugar → cashier scans barcode → bill generated.
- End of day → owner downloads daily sales CSV.

---

### 4. Role-Based Access
- Owner: Full access to all modules.
- Store Manager: Access to store-specific billing, inventory, and employee management.
- Cashier: Billing-only access.
- Warehouse Manager: Stock management & transfer control.
- Delivery Staff: Order details & delivery tracking only.

**Example:**
- Owner sees all stores + warehouse.
- Store Manager sees only their store.
- Cashier cannot access stock transfer module.

---

### 5. Inventory & Stock Management
- Add, edit, delete products with category mapping.
- Stock alerts when items run low.
- Batch & expiry date tracking for perishable goods.
- Import/export inventory via Excel.

---

### 6. Delivery Management
- Assign orders to delivery staff.
- Track live delivery status.
- Auto-routing for delivery efficiency.
- Customer SMS/WhatsApp updates for order status.

---

### 7. Reports & Analytics
- Daily/weekly/monthly sales reports.
- Store performance comparison.
- Warehouse dispatch and restocking trends.
- Employee performance metrics.

---

## Tech Stack
- **Frontend:** React.js / Next.js
- **Backend:** Node.js / NestJS
- **Database:** PostgreSQL
- **Realtime:** WebSocket / Firebase
- **Maps & Routing:** Mapbox / Google Maps
- **Cloud:** AWS / GCP
- **POS Hardware:** Barcode Scanner, Thermal Printer

---

## Installation
```bash
# Clone repository
git clone https://github.com/your-repo/thindaam-kirana.git
cd thindaam-kirana

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env

# Run database migrations
npm run migrate

# Start server
npm run dev
