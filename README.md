# Amortization_Table
https://airlegendz.github.io/Amortization_Table/

A simple static website that calculates a fixed-payment loan amortization schedule and renders the full month-by-month table.

## Features

- Loan inputs: **principal**, **APR (%)**, **term (years)**
- Outputs: **monthly payment** and full **amortization schedule** (payment, interest, principal, remaining balance)
- **Lender-style rounding**: all amounts are tracked in whole cents, so every row reconciles exactly
- **Light/Dark mode** toggle (saved in `localStorage`)
- **Export CSV** of the generated schedule

## How the math works

- The monthly payment is computed with the standard amortization formula and rounded to the cent.
- Each month's interest is the current balance × (APR / 12), rounded to the cent.
- Principal paid = payment − interest.
- The final payment is adjusted to pay off exactly the remaining balance, so the loan ends at $0.00. Because of this, the last payment may differ from the regular payment by a few cents.

Each row satisfies `interest + principal = payment` and `previous balance − principal = new balance`, and principal across all rows sums to the original loan amount.

## Using the calculator

1. Open the [live site](https://airlegendz.github.io/Amortization_Table/) or a local copy (see below).
2. Enter the **loan amount**. Dollar signs and commas are fine, e.g. `$250,000`.
3. Enter the **APR** as a percent, e.g. `6.5` for 6.5%. Use `0` for an interest-free loan.
4. Enter the **term in years**. Decimals work, e.g. `2.5` for 30 months.
5. Click **Calculate** to see the monthly payment and the full schedule.
6. Click **Export CSV** to download the schedule as `amortization-table.csv`, which opens in Excel or Google Sheets.
7. Click **Reset** to clear the form.

## Run locally

No build step or dependencies are needed. It's plain HTML, CSS and JavaScript.

1. Get the code:

   ```bash
   git clone https://github.com/Airlegendz/Amortization_Table.git
   cd Amortization_Table
   ```

   Or download the ZIP from GitHub (**Code → Download ZIP**) and unzip it.

2. Open it, using either option:

   - **Quickest:** double-click `index.html` to open it in your browser.
   - **Local server:** run one of these from the project folder, then go to `http://localhost:8080`:

     ```bash
     python3 -m http.server 8080   # Python 3
     npx serve -l 8080             # Node.js
     ```

     Stop the server with `Ctrl+C`.

If **Calculate** does nothing, refresh the page and check the browser console (`F12` → **Console**) for errors.

## Files

- `index.html`: page layout
- `styles.css`: styling + light/dark theme variables
- `calc.js`: calculator logic + CSV export
