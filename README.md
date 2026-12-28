# 🏢 Axon ERP — نظام تخطيط موارد المؤسسات ونقاط البيع

A comprehensive **Arabic RTL Enterprise Resource Planning (ERP) & Point of Sale (POS)** web application built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **Tailwind CSS v4**, and **Recharts**. Designed with a dark-first corporate UI, 10 role-specific workspaces, and modular business domains covering Accounting, Sales, Purchases, Inventory, HR, Maintenance, CRM, and POS.

<p align="center">
  <img src="public/axon-mark.png" alt="Axon ERP Logo" width="120" />
</p>

![Next.js 16](https://img.shields.io/badge/Next.js-16.2-000000?logo=next.js)
![React 19](https://img.shields.io/badge/React-19.2-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Tailwind CSS v4](https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss)
![Recharts](https://img.shields.io/badge/Charts-Recharts%203-22B5BF)

---

## 🏛️ Architecture & Design Patterns

- **Next.js 16 App Router with Route Groups**:
  - `(auth)/login`: Authentication entry with quick-switch demo accounts for testing each role.
  - `(dashboard)/*`: Main ERP shell (`Sidebar`, `Header`, `InventoryProvider`) hosting all enterprise modules.
  - `/pos/terminal`: Standalone full-screen POS terminal layout optimized for cashier workflows.
- **Role-Based Access & Dynamic Dashboards (10 Roles)**:
  - `src/config/menus.tsx` defines tailored navigation trees for `ADMIN`, `MANAGER`, `ACCOUNTANT`, `CASHIER`, `STOREKEEPER`, `HR`, `TECHNICIAN`, `SALESMAN`, `VIEWER`, and `CRM`.
  - `/dashboard` dynamically routes and renders the matching role-specific dashboard view.
- **State & Mock API Abstraction**:
  - `InventoryProvider` (`src/lib/inventory-store.tsx`): React Context managing products, categories, brands, and units with seeded CRUD state.
  - `mockApi` (`src/lib/api.ts`): Simulated async REST client (`get/post/put/delete`) structured for drop-in replacement with a live backend API (e.g., via `axios`).
- **Dark-First Corporate Theming**:
  - Powered by `next-themes` and CSS variables in `src/app/globals.css` (`#0a0a0a` dark surface, `#C2102A` Axon crimson accent, plus `.light` mode overrides) and the `Cairo` Google Font (`lang="ar"`, `dir="rtl"`).

---

## 📂 Project Structure

```text
Axon-erp/
├── public/                         # Brand assets (axon-mark.png)
├── src/
│   ├── proxy.ts                    # Next.js 16 request proxy
│   ├── config/
│   │   └── menus.tsx               # Role-based sidebar menus (10 roles)
│   ├── lib/
│   │   ├── api.ts                  # Mock REST API client
│   │   ├── inventory-store.tsx     # React Context store for inventory & catalog
│   │   └── utils.ts                # Tailwind class-merging helper (cn)
│   ├── components/
│   │   ├── theme-provider.tsx      # next-themes wrapper
│   │   ├── theme-toggle.tsx        # Dark/Light theme switcher
│   │   ├── shared/                 # Sidebar, Header, DataTable, AxonMark
│   │   └── ui/                     # Base UI primitives (button, modal, table)
│   └── app/
│       ├── layout.tsx              # Root RTL layout (Cairo font, ThemeProvider)
│       ├── page.tsx                # Redirects to /dashboard
│       ├── globals.css             # Tailwind v4 + CSS theme variables
│       ├── (auth)/login/           # Login page with role switcher
│       ├── pos/terminal/           # Standalone full-screen POS terminal
│       └── (dashboard)/            # ERP shell & modules:
│           ├── dashboard/          # Main & role-routed dashboards
│           ├── accounting/         # Chart of accounts, trial balance, P&L, expenses, payments, partners
│           ├── pos/                # POS overview & shifts management
│           ├── sales/              # Customers, invoices, quotes, returns
│           ├── purchases/          # Suppliers, purchase invoices, returns
│           ├── inventory/          # Products, categories, brands, units, warehouses, stock, transfers, damages, barcodes
│           ├── maintenance/        # Tickets, technicians, checklists
│           ├── hr/                 # Employees, attendance, leaves, payroll, recruitment & HR settings
│           ├── digital/            # Digital transformation initiatives & skills
│           ├── crm/                # CRM dashboard
│           ├── cashier/ | warehouse/ | technician/ | salesman/ | auditor/
│           ├── reports/ & alerts/  # System reports & alerts log
│           └── settings/           # General, users, roles, license
├── components.json                 # shadcn/base-nova configuration
├── next.config.ts                  # Next.js configuration
├── package.json                    # Dependencies & scripts
└── tsconfig.json                   # TypeScript configuration
```

---

## ✨ Core Modules

- **📊 Role-Aware Dashboards & Analytics**: KPI cards, Recharts area/pie charts, and inventory movement logs tailored to each of the 10 user roles.
- **🧾 Point of Sale (POS)**: Full-screen `/pos/terminal` with category filtering, cart, checkout, and `/pos/shifts` shift management.
- **💼 Sales & Purchases**: Customer/supplier directories, sales & purchase invoices (with `/new` creation flows), quotations, and returns.
- **📦 Inventory & Warehouses**: Multi-warehouse stock tracking, stock transfers, damage logs, barcode/QR generation, and full catalog management (products, categories, brands, units).
- **📒 Accounting & Finance**: Chart of accounts, trial balance, Profit & Loss (P&L), expenses, payments/receipts, and partner equity.
- **👥 Human Resources (HR)**: Employees, attendance, leave requests, payroll, job postings, candidates, plus configurable branches, shifts, departments, job titles, and holidays.
- **🔧 Maintenance, CRM & Settings**: Maintenance tickets/checklists, CRM overview, digital initiatives, system alerts, reports, and user/role/license management.

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Framework** | Next.js `16.2.9` (App Router), React `19.2.4`, TypeScript `5` |
| **Styling & UI** | Tailwind CSS `v4`, `shadcn` (`base-nova`), `@base-ui/react`, `next-themes` |
| **Charts & Icons** | `recharts` `3.9.1`, `lucide-react` `1.22.0` |
| **HTTP Client** | `axios` `1.18.1` (ready for backend integration) |

---

## 🚀 Getting Started

```powershell
# 1. Install dependencies
npm install

# 2. Start development server (http://localhost:3000)
npm run dev

# 3. Build for production
npm run build
npm run start

# 4. Run linter
npm run lint
```

> **Note:** This repository currently runs with an in-memory mock API (`src/lib/api.ts`) and React Context store (`src/lib/inventory-store.tsx`) for frontend demonstration.
