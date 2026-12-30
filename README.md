# Bank Customer Churn and Fraud Analysis

**PostgreSQL · Excel · Power BI** | Business simulation by DataSimHQ | Nexus Financial Services (US) | 2023–2024

![Churn overview](images/churn_overview.png)

## Business problem
A commercial bank's leadership saw customers leaving and fraud cases rising, and needed to know when it started, who was affected and which branches needed action.

## Key findings
- **Churn rose sharply:** 503 customers left in 2023 and 1,848 in 2024. 1,494 of the 2024 departures came in July to December.
- **Fraud rose at the same time:** cases went from 495 to 1,305, and confirmed losses from $3.49M to $9.66M.
- **Wire transactions show a clear break:** the share flagged for fraud was under 1% each month until June 2024, then 4.7% to 5.5% from July.
- **Three industries stand out:** Construction (14.4% churn), Retail Trade (14.2%) and Accommodation & Food (13.8%), against 9% or less elsewhere.
- **Region is not the driver:** churn is 9.1% to 10.0% in all five regions.
- **No branch met all four restructuring criteria** (low customers, low lending, high fraud loss and low retention).

## Recommendations
1. Check what changed in bank systems, controls or staffing around July 2024.
2. Tighten fraud review on wire transactions, starting with the three high-churn industries.
3. Target retention work at those industries.
4. Re-test whether fraud leads to churn over a longer period before acting on that link.

## Data and grain
25,000 business customers, 58,910 accounts, about 1.99M transactions and 45 branches.

| Table | One row is |
|---|---|
| `customers` | one business customer |
| `accounts` | one account |
| `transactions` | one transaction |
| `fraud_cases` | one fraud case |
| `loans` | one loan |

## Limitations
- Churn and fraud rose together. This does not show that fraud caused churn.
- The trigger for the July 2024 change is unknown.
- Amounts are read as US dollars.
- Data is simulated, and the database is not included.

## Repository structure
```
sql/      four PostgreSQL scripts, numbered by question
excel/    board report workbook
images/   screenshots
```v
