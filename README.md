# Home loan EMI calculator

A single-page calculator for a home loan repaid in two phases under simple interest:

1. **Principal phase** (211 months by default): each month you pay a fixed EMI of loan amount ÷ 211. Interest on the principal still owed is worked out for every period and kept aside. It is never added to the principal, so no interest is charged on interest.
2. **Interest phase** (85 months by default): the total interest kept aside is repaid in equal EMIs, with no further interest.

## Using it

Open `index.html` in any browser. There is no build step and no server.

Enter the loan amount, the interest rate, the date the loan was taken and the date of the first EMI. You can also change the number of principal and interest EMIs. The page shows:

- the monthly EMI for each phase, with its date range
- total interest and total amount repaid
- a chart of principal owed and interest due over the life of the loan
- a full schedule, which you can copy into a spreadsheet with **Copy schedule**

Inputs are saved in the browser, so they are still there the next time you open the page.

## How interest is calculated

- Interest for each period runs from one EMI deduction to the day before the next one. For example, with a loan taken on 1 Jan and the first EMI on 25 Jan, the full amount is charged for 1–24 Jan (24 days). From 25 Jan, interest is charged on the principal left after that EMI.
- Interest = principal owed × annual rate × days ÷ 365. A setting switches to rate ÷ 12 per month instead.
- The schedule starts a new row on every EMI date and on the 1st of every month, so each row is a stretch of days at one principal amount.
- EMIs fall on the same date each month. In shorter months they move to the last day of the month.
- Amounts are shown to the paisa. A bank may round each EMI to the rupee.
