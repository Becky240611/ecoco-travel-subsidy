---
name: evaluate-trip-subsidy
description: Evaluates whether an operations staff member is eligible for a business trip subsidy (meals and accommodation) according to ECOCO's routing and time logs. Use this skill when the user asks to analyze logs or verify an employee's meal subsidy application.
---

# Evaluate Trip Subsidy (出差與餐費補助邏輯分析技能)

This skill enables the core logic of ECOCO's Operations Staff Travel & Meal Subsidy System.

## Trigger Scenarios
- When a user asks "Does this employee's trip qualify for a meal allowance?"
- When analyzing an assignment's location constraints and times to approve dinner/breakfast/lunch support.
- When validating if an employee who traveled to `City A` from `City B` logging `Time X` to `Time Y` gets subsidized.

## Core Evaluation Logic

Follow these steps faithfully to determine subsidy eligibility.

### Step 1: Base Eligibility
The staff member **MUST** be:
1. A **full-time employee** (正職人員).
2. Employed for **at least 3 months** prior to the trip date (到職滿三個月).
   - *Example*: Hired on March 5th -> Becomes eligible on June 5th.
3. Within the valid period: `Previous month's 26th` to `Current month's 25th`.

*If not met, halt and reject all trip subsidies.*

### Step 2: Trip Definition (出差條件)
A trip is considered a "Business Trip" if it meets **at least ONE** of the following conditions:
- **Location Rule**: The starting location and furthest destination are in **different counties/cities**.
  - **Exception**: Travel strictly between New Taipei City (新北市) and Taipei City (台北市) does NOT count.
- **Distance Rule**: The straight-line distance between the starting location and destination is **>= 120 km**.

*If neither is met, it is a normal assignment and NO meal/accommodation subsidies are granted.*

### Step 3: Allowances (餐費與住宿補助)
If the trip is validated in Step 2, evaluate the following times/outcomes based on check-in and check-out logs:

1. **Breakfast (早餐)**: Granted if ANY of the following is true:
   - Check-in time is `<= 07:30 AM`.
   - Traveled to a different city AND declared an overnight stay.

2. **Lunch (午餐)**: Granted if:
   - Check-in time is `<= 10:30 AM`.

3. **Dinner (晚餐)**: Granted if ALL of the following are true:
   - Check-out time is `>= 19:00 (07:00 PM)`.
   - The staff is physically ending their shift / clocking out in a **different county/city** from their base.

4. **Accommodation (住宿)**:
   - Must be manually declared by the user with a fee amount.
   - Proof (Receipt) must be provided or "deferred" (must be uploaded before the 1st of next month).

## Output Format Example
When returning the result to a user, provide a clear structured breakdown:

```markdown
### 審查報告: [Employee Name/ID]
- **基本資格**: ✅ 符合 (到職滿三個月)
- **出差判定**: ✅ 符合 [跨縣市: 新北市 -> 台中市]
- **餐費核發**:
  - 早餐: ❌ 不符合 (出勤時間 08:00)
  - 午餐: ✅ 符合 (出勤時間 08:00 <= 10:30)
  - 晚餐: ✅ 符合 (外縣市收班且時間 19:30 >= 19:00)
- **總結**: 應核發 【午餐, 晚餐】, 及住宿補助 $1200 元
```
