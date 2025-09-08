# Savings goals

**Savings Goals** is a tool that helps users plan and reach a target amount of money in a savings account.  
It provides two main calculations:

- **Periodic Contributions**: The regular amount to save (monthly, weekly, or annually).  
- **Compound Interest**: The accumulated interest earned over time.

---


## API Reference

### Savings Calculator

**Endpoint:**  
`POST https://vnvosctyzocafkhgrvfl.supabase.co/functions/v1/savings-calculator`
#### Request Body (JSON)
```json
{
  "goalAmount": 100000,
  "rangeType": "month",
  "range": 24,
  "annualInterestRate": 0.07,
  "initialAmount": 0
}
```
##### Parameters

* **goalAmount** _(number, required)_

The target amount of money to save. Must be a positive real number.

* **rangeType** _(string, required)_

The period of contribution. Possible values: `month`, `week` and `year`.

* **range** _(number, required)_

The number of periods (rangeType) for the savings plan.

* **annualInterestRate** _(number, required)_

Annual interest rate expressed as a decimal between 0 and 1.
Example: 0.07 for 7% annual interest.

* **initialAmount** _(number, required)_

The amount of money already saved at the start. Must be a positive real number.

#### Return 

```json
{
    "contribution": 3842.27,
    "totalContributed": 61476.37,
    "totalInterest": 6523.63,
    "params": {
        "goalAmount": 100000,
        "rangeType": "month",
        "range": 16,
        "annualInterestRate": 0.0773,
        "initialAmount": 32000
    }
}
```