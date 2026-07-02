# Playwright Automation Assessment

This project contains end-to-end (E2E) UI automation tests built using Playwright with Page Object Model design pattern.

The automation covers the core user journey of the SauceDemo application including:

- User Login
- Product Validation
- Cart Management
- Product Sorting & Filtering
- Checkout Process
- Order Confirmation

---

## Tech Stack

- Playwright
- TypeScript
- Node.js

---

## Project Structure


.
├── pages/
│   ├── saucedemologinflow.page.ts
│   ├── saucedemocartitems.page.ts
│   ├── saucedemo-home.page.ts
│   └── saucedemo-orderplaced.page.ts
│
├── tests/
│   ├── 1-saucedemo-loginflow.spec.ts
│   ├── 2-saucedemo-cartitems.spec.ts
│   ├── 3-saucedemo-filter-sort-prod.spec.ts
│   ├── 4-saucedemo-orderplaced.spec.ts
│   
│
├── playwright.config.ts
├── tsconfig.json
├── package.json
└── README.md

## Test Scenarios

### 1. Login Flow

- Navigate to SauceDemo
- Login with valid credentials
- Verify successful login

---

### 2. Cart Items

- Add products to cart
- Verify cart badge count
- Validate cart contents

---

### 3. Product Filter & Sort

- Apply sorting options
- Verify products are sorted correctly
- Validate filter functionality

---

### 4. Checkout & Order Placement

- Add products
- Complete checkout information
- Finish checkout
- Verify order confirmation

---


## Author :: Gaurav Kumar Mitra
