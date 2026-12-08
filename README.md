# ExpenseFlow (`expense-tracker`)

A React and Vite expense tracking dashboard backed by Supabase cloud storage with live multi-currency conversion.

## Features

- **Cloud Persistence with Supabase**: Loads, creates, edits, deletes, and clears transactions in a Supabase `expenses` table (`src/supabaseClient.js`).
- **Live Currency Conversion**: Fetches live USD-based exchange rates from `https://open.er-api.com/v6/latest/USD` on load, populates a currency selector with all available currency codes, and formats totals and transaction amounts using `Intl.NumberFormat`.
- **Spending Analytics**:
  - **Total Spending**: Displays the total amount and transaction count for the currently filtered view in the selected currency.
  - **Category Breakdown**: Renders a proportional progress bar and per-category totals across `Food`, `Utilities`, `Entertainment`, and `Other`.
- **Transaction CRUD**: Add new expenses (`title`, `amount` in USD, `category`, `date`), edit existing entries in place, delete individual items, or clear all records with confirmation.
- **Search, Filter & Sort**: Search by transaction title, filter by category pill (`All`, `Food`, `Utilities`, `Entertainment`, `Other`), and sort by `Newest First`, `Highest Amount`, or `Lowest Amount`.

## Tech Stack

- **Frontend**: React 19, Vite 8
- **Backend / Database**: Supabase (`@supabase/supabase-js`)
- **Exchange Rates**: [Open Exchange Rates API](https://open.er-api.com/v6/latest/USD)
- **Linting**: ESLint 10 (`eslint-plugin-react-hooks`, `eslint-plugin-react-refresh`)

## Project Structure

```text
expense-tracker/
├── index.html              # App entry HTML
├── package.json            # Dependencies and npm scripts
├── vite.config.js          # Vite configuration
├── eslint.config.js        # ESLint flat config
├── public/                 # Static icons (favicon.svg, icons.svg)
└── src/
    ├── main.jsx            # React root mount
    ├── App.jsx             # Main ExpenseFlow dashboard, analytics, CRUD & currency logic
    ├── App.css             # Dashboard and glassmorphism card styles
    ├── index.css           # Base global styles
    └── supabaseClient.js   # Supabase client initialization
```

## Getting Started

### Prerequisites

- Node.js and npm installed
- A Supabase project with an `expenses` table

### Supabase Table Schema

`src/App.jsx` reads and writes to an `expenses` table with the following fields:

| Column | Type | Notes |
| --- | --- | --- |
| `id` | primary key (numeric/int) | Used for updates, single deletes, and `neq("id", 0)` on clear all |
| `title` | `text` | Expense description |
| `amount` | `numeric` / `float` | Stored in base currency (`USD`) |
| `category` | `text` | `Food`, `Utilities`, `Entertainment`, or `Other` |
| `date` | `date` (`YYYY-MM-DD`) | Transaction date |

Configure your Supabase project URL and publishable/anon key in `src/supabaseClient.js`.

### Installation & Scripts

```bash
# Install dependencies
npm install

# Start the development server
npm run dev

# Build for production
npm run build

# Preview the production build locally
npm run preview

# Run ESLint
npm run lint
```
