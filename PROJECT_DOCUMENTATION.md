# WSB Digital — Complete Project Documentation

## 1. Project Overview

**WSB Digital** is a member-owned banking portal built as a React single-page application. It includes a marketing site, member dashboard, and admin console, all running against a local mock backend so the full product can be explored without external services.

### What problem does it solve?
Many banking demos require complex backend infrastructure. WSB Digital provides a complete banking frontend experience — account management, transfers, cards, statements, and admin controls — using only localStorage as a mock backend. This makes it perfect for demonstrations, prototyping, and learning banking UI patterns without needing a real banking core.

---

## 2. Key Features

### Marketing Site
- **Home** — Landing page with service overview
- **About** — Company information
- **Products** — Product information with loan calculator (`/products#calculators`)
- **Contact** — Contact form
- **404** — Page not found

### Member Portal (`/dashboard`)
Tabbed interface accessible via `?tab=` parameter:

| Tab | Features |
|-----|----------|
| Overview | Total balance, account cards, recent activity, transfer allowance |
| Transfers | Internal, external US, international, member-to-member, bill pay |
| Cards | Debit/credit cards, freeze/unfreeze, card details, card controls |
| Statements | Filterable transactions, CSV export |
| Profile | Contact and personal details |
| Security | Password change, 2FA toggle, local data reset |
| Deposit | Deposit modal |
| Bill Pay | Bill-pay modal |

### Admin Console (`/admin`)
- Member stats, search, and status filters
- Approve, reject, and reinstate applications
- Edit balances, post and delete transactions
- Reset transfer allowances per member or for everyone
- Create members directly

### Authentication
- Sign in, multi-section application, registration confirmation
- Pending approval screen that updates live after approval

---

## 3. Seeded Accounts (Mock Data)

Mock data is created on first load. Sign in with any of the following accounts:

| Role | Email | Password |
|------|-------|----------|
| Member | member@wsbdigital.com | Member123! |
| Admin | admin@wsbdigital.com | Admin123! |
| Pending | pending@wsbdigital.com | Pending123! |

New applications created through **Open an account** (`/signup`) start in `pending` status until an administrator approves them.

---

## 4. Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React 19, Vite 8 |
| Routing | React Router 7 |
| Styling | Plain CSS (`src/styles.css`) — no UI framework |
| Linting | oxlint |
| Mock Backend | localStorage-based (`src/lib/db.js`) |
| Deployment | Static build (Vercel-compatible) |

---

## 5. Data Layer

Everything runs in `src/lib/db.js`, a mock backend over `localStorage`:

### Storage Keys
| Key | Description |
|-----|-------------|
| `wsb_users_v2` | User accounts |
| `wsb_session_v2` | Active sessions |
| `wsb_transactions_v2` | Transaction records |
| `wsb_transfers_v2` | Transfer records |

### Reactivity
- Mutations emit a `wsb:change` event
- `AuthContext` subscribes and refreshes
- Admin changes appear on the member side without a reload

### Security Note
Passwords are stored in plain text for local development only. **Do not use this in production.**

### To Point at a Real API
Replace the functions exported by `src/lib/db.js` with network calls. The rest of the application is already written against that module boundary.

---

## 6. Getting Started

### Prerequisites
- Node.js installed
- npm, yarn, pnpm, or bun

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/IbnAbubakri/wsbdigital-bank.git
cd wsbdigital-bank

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open http://localhost:5173
```

### Available Scripts

| Script | Purpose |
|--------|---------|
| `npm run dev` | Start Vite dev server |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run oxlint |

---

## 7. Project Structure

```
wsbdigital-bank/
├── src/
│   ├── App.jsx           # Route table
│   ├── main.jsx          # Providers + styles
│   ├── lib/db.js         # Mock backend, seeding, all mutations
│   ├── lib/format.js     # Currency/date helpers
│   ├── context/AuthContext.jsx
│   ├── components/       # Logo, Navbar, Footer, AppHeader, Modal, Toast, Icons, Guards
│   ├── pages/            # Home, About, Products, Contact, Login, Signup,
│   │                     # RegistrationSuccess, PendingApproval, Dashboard,
│   │                     # Admin, ResetTransfers, NotFound
│   └── styles.css        # All styling
├── public/               # Static assets
├── index.html            # HTML entry point
├── package.json          # Dependencies and scripts
├── vite.config.js        # Vite configuration
├── vercel.json           # Vercel deployment config
└── README.md             # Project README
```

---

## 8. Deployment

`npm run build` outputs a static bundle to `dist/`. Because the app uses the History API, configure the host to serve `index.html` for unknown routes (e.g., a catch-all rewrite to `/index.html`).

---

## 9. Important Notes

- This is a **frontend implementation with local mock data**
- It is **not connected** to a banking core, payment network, or identity provider
- Passwords are stored in plain text — **for local development only**
- Not suitable for production banking use

---

## 10. License

This project is private and licensed under the terms specified in the repository.

---

## 11. Contact

**Abubakri Faaruq Adebowale**  
GitHub: [@IbnAbubakri](https://github.com/IbnAbubakri)  
Email: faruqsuzay@gmail.com
