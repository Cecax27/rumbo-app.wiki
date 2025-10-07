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

---

# Database

## Table: `saving_goals`

This table stores the **saving goals** that users have configured within the application. Each record represents a specific saving plan with its details, such as the target amount, expected return, and duration.

---

### Table Structure

| Column | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | **PK**, `NOT NULL`, `DEFAULT gen_random_uuid()` | Unique identifier for the saving goal. |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` | Timestamp of the record creation. |
| `goal_amount` | `numeric` | `NOT NULL` | The **total amount** the user wants to reach for this saving goal. |
| `range_type` | `text` | `NOT NULL` | Defines the **unit of time** for the goal's duration (e.g., 'months', 'years', 'weeks'). |
| `range` | `integer` | `NOT NULL` | The **numeric value** for the duration, to be interpreted with `range_type`. |
| `annual_interest_rate` | `numeric` | `NOT NULL` | The **expected annual interest rate** (return) for this goal (e.g., $5$ for $5\%$). |
| `initial_amount` | `numeric` | `NOT NULL` | The **initial amount** the user started with for this saving goal. |
| `account_id` | `bigint` | **FK**, `NOT NULL` | Reference to the `id` from the `accounts` table. Identifies the account to which this saving goal is linked. |

---

### Constraints and Relationships

#### Primary Key (PK)

* **`saving_goals_pkey`**: The `id` column is the primary key for the table.

#### Foreign Keys (FK)

* **`saving_goals_account_id_fkey`**: Establishes a relationship with the `accounts` table.
    * **Local Column**: `account_id`
    * **Referenced Table**: `accounts`
    * **Referenced Column**: `id`
    * **`ON UPDATE` Action**: `CASCADE` (If the account ID changes, it's updated here).
    * **`ON DELETE` Action**: `CASCADE` (If the account is deleted, all its associated saving goals are also deleted).

---

### Common Usage

This table is crucial for the financial planning functionality. The data here allows for:

1.  **Progress Calculation**: Comparing `initial_amount` and current contributions against the `goal_amount`.
2.  **Financial Projections**: Using `range`, `range_type`, and `annual_interest_rate` to estimate when the goal will be reached and how much return will be gained.
3.  **Goal Visualization**: Displaying all active and completed saving goals to the user.