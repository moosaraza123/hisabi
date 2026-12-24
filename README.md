# Hisabi · حسابي

**The GCC Finance Hub.** A bilingual (English + Arabic, RTL) Laravel 11 platform of finance calculators for the UAE and Saudi Arabia. It includes a professional day count convention suite for fixed-income work. Every result comes with a step-by-step breakdown.

## Calculators

### Day count conventions (`Modules/DayCountCalculator`)

30/360 US · 30/360 Bond Basis · 30E/360 (Eurobond) · 30E/360 ISDA · Actual/360 · Actual/364 · Actual/365 Fixed · Actual/Actual · Actual/Actual ISDA

- Step-by-step explanation of each result
- Compare several conventions for the same date range
- Accounts for saving, naming and favouriting calculations
- PDF and Excel export
- Email subscriptions with verification
- Admin dashboard with usage analytics

### Gulf calculators (`Modules/GulfCalculators`)

| UAE | Saudi Arabia | Both |
|---|---|---|
| End-of-service gratuity | End-of-service award | VAT |
| Take-home salary (GPSSA) | GOSI / net salary | Zakat (live gold nisab) |
| Corporate tax | Iqama & dependant fees | Loan / EMI |
| Overstay fines | Real estate transaction tax (RETT) | |
| Mortgage affordability | | |
| Personal loan eligibility | | |

Every page is served in English at `/…` and in Arabic at `/ar/…`.

## Tech stack

Laravel 11 · MySQL · nwidart/laravel-modules · Vite · Tailwind CSS · Alpine.js · Chart.js · Flatpickr · Laravel Excel · DomPDF

## Getting started

```bash
git clone https://github.com/moosaraza123/30-360-project.git
cd 30-360-project

composer install
npm install

cp .env.example .env
php artisan key:generate
# Fill in DB_* and SUPER_ADMIN_* in .env

php artisan migrate
php artisan db:seed --class=SuperAdminSeeder

composer dev   # server, queue worker, logs and Vite
```

If `SUPER_ADMIN_PASSWORD` is empty, the seeder generates a random password and prints it once.

Transactional emails are queued, so a queue worker must run in every environment. See [docs/DEPLOY.md](docs/DEPLOY.md) for production setup.

## Tests

```bash
vendor/bin/phpunit
```

## License

MIT
