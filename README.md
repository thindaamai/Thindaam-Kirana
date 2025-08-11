# Thindam Kirana — Open Source Monorepo

**Thindam Kirana** is an **open-source rural & semi-urban Kirana store management platform**.  
This monorepo contains **Backend (NestJS)**, **Web App (Next.js SSR)**, and **Mobile App (React Native)** along with shared packages for types, utilities, and UI components.

---

## 📦 Monorepo Structure


thindam-kirana/
│
├── apps/
│ ├── backend/ # NestJS API (Inventory, Billing, Delivery, Reports)
│ ├── web/ # Next.js SSR web app (Admin, Store Listing, Dashboard)
│ └── mobile/ # React Native app (Customer, Store Owner, Delivery Agent)
│
├── packages/
│ ├── shared/ # Shared utilities, constants
│ ├── types/ # Shared TypeScript types for API & UI
│ └── ui/ # Shared React UI components
│
└── README.md


---

## 🚀 Features
- Multi-store & warehouse/dark store support
- Offline-first mobile app for rural usage
- Role-based employee access control
- Integrated billing & POS system
- Real-time delivery tracking
- Stock alerts & expiry management
- Sales & performance analytics

---

## 🛠 Tech Stack
- **Backend:** NestJS, PostgreSQL, Prisma/TypeORM
- **Web:** Next.js (SSR), Tailwind CSS
- **Mobile:** React Native, Expo
- **Shared:** TypeScript Monorepo with Yarn/NPM workspaces
- **Deployment:** Docker, Kubernetes, Vercel

---

## 📦 Installation
```bash
# Clone repository
git clone https://github.com/<your-username>/thindam-kirana.git
cd thindam-kirana

# Install dependencies
npm install  # or yarn install

# Configure environment
cp .env.example .env

# Run backend (NestJS)
cd apps/backend
npm run start:dev

# Run web app (Next.js)
cd ../web
npm run dev

# Run mobile app (React Native)
cd ../mobile
npm run start


🤝 Contributing
We welcome contributions!
Please check the CONTRIBUTING.md for setup, coding standards, and PR guidelines.

📜 License
This project is licensed under the MIT License – see the LICENSE file for details.


---

If you want, I can now add **shields.io badges and a project banner** so that your GitHub page looks like a polished open-source project. That will make it much more appealing for developers browsing GitHub.

