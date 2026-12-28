# VALE-BANKING-SYSTEM
 BANKS WITH SECURITY
How It Was Built & Implemented

1. Database Setup & Schema Design

A dedicated PostgreSQL 15 cluster was initialized at D:\work\pg and bound strictly to 127.0.0.1:55439 (isolated from the default port 5432). A least-privilege role (banker) owns the valebank database.

Core tables inside the public schema:

auth_user — Stores usernames, salted password hashes, and login status

auth_group / auth_user_groups — Defines and assigns the 5 RBAC roles

bank_account — Links customer users to their live account numbers and balances

bank_entry — Immutable credit/debit ledger records (deposits, utility payments, payroll, market purchases)

django_session — Tracks active authenticated sessions

2. Relational Models & Atomic Transactions (bank/models.py)

Account Model: One-to-one relation with Django’s User table, tracking account_number and balance.

Entry Model: Foreign-key relation to Account, recording entry_type (CREDIT / DEBIT), amount, description, and timestamps.

post_entry() Method: Wrapped in @transaction.atomic so that balance checks, updates, and ledger row creation succeed or roll back together.

3. Role-Based Access Control (RBAC)

Admin: Full Django admin access, user and group governance.

Manager: Branch-level oversight across all customer accounts and activity.

Cashier / Teller: Counter transaction processing for deposits and withdrawals.

Exchange: Dedicated scope for currency desk operations.

Customer: Personal banking view limited strictly to their own account balance and transaction history.

4. Automated Seeding (seed.py)

Running python seed.py automatically:

Configures DJANGO_SETTINGS_MODULE to load Django standalone.

Creates all 5 auth_group roles (admin, manager, cashier, exchange, customer).

Generates demo users (admin, manager, cashier, teller, exchange, sara, ali, noor) with unique random passwords.

Saves generated login credentials to Demo-logins.txt (excluded from Git via .gitignore).

Seeds sample customer ledger entries: Opening deposit, Utility payment, Studio payroll, and Market purchase.

5. Security Practices

Externalized DB password loaded dynamically from D:\work\appkey.

Least-privilege database role (banker) instead of the default postgres superuser.

Salted cryptographic password hashing handled by Django.

Local-only binding (127.0.0.1) for both PostgreSQL (55439) and Django (8765), with CSRF protection enabled on all forms.

Project Structure

vale_bank/
├── manage.py
├── seed.py
├── requirements.txt
├── .gitignore
├── README.md
├── core/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── bank/
    ├── __init__.py
    ├── apps.py
    ├── admin.py
    ├── models.py
    ├── urls.py
    ├── views.py
    └── templates/
        └── bank/
            ├── base.html
            ├── login.html
            └── dashboard.html
