# MessManager.mir

An offline-capable Progressive Web Application (PWA) and Android app for managing shared living expenses, daily meal tracking, market ledgers, and monthly financial settlements. Built with React 19, TypeScript, Tailwind CSS, Vite, and Firebase Firestore.

---

## Live Access & Downloads

- **Web Application:** [https://mess-manager-xi.vercel.app](https://mess-manager-xi.vercel.app)
  - Accessible from any modern browser (Chrome, Edge, Safari, Firefox, Brave).
  - **Desktop Installation (Windows / macOS):** Open in Chrome or Edge and select **Install** from the address bar.
  - **iOS Installation:** Open in Safari, tap **Share**, and select **Add to Home Screen**.
- **Android Application (APK):** [Download Latest APK (`MessManager.mir.apk`)](https://github.com/mahiristyaq/Mess-Manager/releases/latest/download/MessManager.mir.apk) · [Release History](https://github.com/mahiristyaq/Mess-Manager/releases)
  - Packaged as a Trusted Web Activity (TWA) with verified Digital Asset Links for full-screen native execution and automatic synchronization with the live web deployment.

---

## Core Capabilities

- **Live Monthly Dashboard:** Opens to the current calendar month (`YYYY-MM`) by default, computing real-time meal rates (`Total Market Expenses / Total Meals`), total expenses, meal counts, active member counts, and per-member receivable/payable balances.
- **Daily Meal Tracking:** Fast per-member meal logging with `+` / `-` steppers, half-meal (`0.5`) toggles, and single-tap daily presets.
- **Market Expense Ledger:** Record, edit, and filter monthly market transactions by member, export records to CSV, and recover unsaved entries automatically via local draft persistence.
- **Settlement Reports & Backups:** Switch between a responsive full-table summary and detailed member cards, export monthly statements to CSV, or download and restore complete JSON backups.
- **Historical-Safe Member Lifecycle:**
  - **Onboarding (`joinedMonth`):** Tags new members with their join month so historical member counts and fixed-cost allocations remain unchanged.
  - **Offboarding (`leftMonth`):** Schedules member departures for the following month while preserving current and past settlement records.
- **Security & Access Control:**
  - **Manager PIN Protection:** SHA-256 hashed manager PIN with brute-force mitigation (30-second cooldown after 5 consecutive failed attempts).
  - **Automatic Month Locking:** Past months lock automatically for regular members after the 5th of the following month unless explicitly unlocked by a manager.
  - **Hardened Firestore Rules:** Anti-enumeration (`allow get` only, `allow list: if false`) with strict payload schema and size validation.
- **Bilingual & Multi-Currency Support:** Instant switching between **English** and **Bangla**, with formatting support for 9 currencies (`BDT`, `USD`, `EUR`, `GBP`, `INR`, `SAR`, `AED`, `CAD`, `MYR`).
- **Offline-First Synchronization:** Persists state locally via IndexedDB/LocalStorage and synchronizes changes automatically with Firebase Firestore when connectivity is restored.

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **UI Framework** | React 19, TypeScript |
| **Styling** | Tailwind CSS |
| **Build & PWA** | Vite 6, `vite-plugin-pwa` |
| **Backend & Sync** | Firebase Firestore |
| **Android Packaging** | Trusted Web Activity (TWA), Digital Asset Links |

---

## Project Structure

```text
Mess-Manager/
├── public/
│   ├── .well-known/
│   │   └── assetlinks.json           # Digital Asset Links for Android TWA verification
│   ├── apple-touch-icon.png
│   ├── favicon.png
│   ├── icon.svg
│   ├── manifest.json
│   ├── pwa-192x192.png
│   ├── pwa-512x512.png
│   └── pwa-maskable-512x512.png
├── src/
│   ├── components/
│   │   ├── modals/
│   │   │   ├── AdminGateModal.tsx    # Manager PIN setup, unlock, and lockout handling
│   │   │   ├── AuthModal.tsx         # Mess authentication, creation, and switcher
│   │   │   ├── ConfirmModal.tsx      # Confirmation dialog for destructive actions
│   │   │   ├── EntryModal.tsx        # Market expense form with draft auto-save
│   │   │   ├── ReportEditModal.tsx   # Manager adjustments for settlement reports
│   │   │   └── SettingsModal.tsx     # Mess configuration and member management
│   │   ├── tabs/
│   │   │   ├── HomeTab.tsx           # Dashboard overview, meal rate, and balances
│   │   │   ├── MealsTab.tsx          # Date navigation and daily meal tracker
│   │   │   ├── MarketTab.tsx         # Monthly market ledger, filters, and CSV export
│   │   │   └── ReportTab.tsx         # Settlement table/cards and JSON backup/restore
│   │   ├── Header.tsx                # Top bar, month selector, and sync indicator
│   │   ├── Navbar.tsx                # Bottom navigation bar
│   │   ├── PWAInstallButton.tsx      # Install prompt and iOS installation guide
│   │   ├── QuickSettingsDrawer.tsx   # Theme, language, and account drawer
│   │   ├── Toast.tsx                 # Toast notification component
│   │   └── TransactionItem.tsx       # Market expense list item
│   ├── context/
│   │   ├── LanguageContext.tsx       # Localization (EN/BN) and currency formatting
│   │   ├── MessContext.tsx           # Application state, calculations, and sync engine
│   │   └── ThemeContext.tsx          # Dark / Light / System theme provider
│   ├── hooks/
│   │   └── usePWAInstall.ts          # Service worker registration and install hook
│   ├── services/
│   │   └── firebaseSync.ts           # Firestore SDK + REST fallback and atomic summaries
│   ├── utils/
│   │   ├── helpers.ts                # Calculation, date, and formatting utilities
│   │   └── translations.ts           # English and Bangla translation dictionary
│   ├── App.tsx                       # Root application layout
│   ├── index.css                     # Tailwind directives and design tokens
│   ├── main.tsx                      # React DOM entry point
│   └── types.ts                      # TypeScript domain interfaces
├── firestore.rules                   # Production Firestore security rules
├── package.json                      # Dependencies and npm scripts
├── tailwind.config.js                # Tailwind CSS configuration
├── tsconfig.json                     # TypeScript compiler configuration
└── vite.config.ts                    # Vite and PWA build configuration
```

---

## Local Development

### Prerequisites

- Node.js (LTS recommended)
- npm

### Setup & Commands

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mahiristyaq/Mess-Manager.git
   cd Mess-Manager
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server** (available at `http://localhost:3000`):
   ```bash
   npm run dev
   ```

4. **Type-check or build for production:**
   ```bash
   npm run lint
   npm run build
   ```
