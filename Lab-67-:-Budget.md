# OCI Budget

# first we give access to stpractice3 for create budget alert rule

       allow group St_practice2_group to manage usage-budgets in compartment St_practice2 where request.region = 'us-ashburn-1'

<img width="1361" height="651" alt="4" src="https://github.com/user-attachments/assets/e89890a6-970e-45dd-9e64-bacd5f0b2684" />

***

**Create a monthly budget for an OCI development compartment, configure spending alerts, verify the budget, and understand how it connects with Cost Analysis and Notifications.**


# 1. Architecture

                    OCI TENANCY
                         │
                         ▼
              ┌──────────────────────────┐
              │ Santosh_St_practice2_compartment │
              │                          │
              │ Compute                  │
              │ Block Volume             │
              │ Object Storage           │
              │ Networking               │
              └──────────┬───────────────┘
                         │
                         ▼
                 ┌───────────────┐
                 │ OCI BUDGET    │
                 │               │
                 │ $50 / Month   │
                 └───────┬───────┘
                         │
                Spending Threshold
                         │
                         ▼
                ┌─────────────────┐
                │ Notification    │
                │ / Alert         │
                └─────────────────┘


***

# 2. Scenario

**You are an OCI Cloud Administrator responsible for a Santosh_St_practice2_compartment environment.**

**Your manager gives you this requirement:**

    "The Amazon Spoke compartment should have a monthly OCI budget of $50. Configure alerts when spending reaches 80%, 90%, and 100%."


**values**


Parameter | Value
-- | --
Compartment | St_practice2_compartment
Budget Name | Santosh_St_practice2_compartment
Monthly Budget | $50
Alert 1 | 80%
Alert 2 | 90%
Alert 3 | 100%
Purpose | Development cost control

***

# 3. Prerequisite

**You need:**

* OCI tenancy
* Access to the OCI Console
* A compartment such as OCI-Lab-Dev
* Permission to manage budgets
* An email address that can receive OCI notifications

**Important: You don't need to create expensive resources just to practice the budget configuration.**


***

# 4. Create a Budget

Go to:

☰ → Governance & Administration → Cost Management → Budgets

<img width="1333" height="645" alt="1" src="https://github.com/user-attachments/assets/1edfa285-610d-4913-9e6c-e58e401dea13" />


### Create Budget

configure Approximately

    Budget Name:
    Santosh_St_practice2_compartment

    Target:
    St_practice2_compartment

    Budget Amount:
    $50

    Reset Period:
    Monthly

## Review the configuration and create the budget.

    OCI Console labels can change slightly over time, so focus on the Budgets page under Cost Management if the menu wording differs in your tenancy.


<img width="1355" height="679" alt="2" src="https://github.com/user-attachments/assets/f27fc6cc-4b4f-40d2-b1a0-3638d5b1652c" />

***

# 5. Configure the 80% Alert

**For a $50 budget:**

      $50 × 80% = $40

So your first alert represents approximately:

$40 spending

Configure an alert around:

    Threshold = 80%

If the console asks whether the alert is based on actual spending or forecasted spending, pay attention to the selection.


Why?

Actual spending

means:

      "We have already consumed this amount."

Forecasted spending

means:

      "Based on current trends, OCI expects spending to reach this level."

That's an important interview distinction.

***

<img width="1353" height="677" alt="5" src="https://github.com/user-attachments/assets/66c7bffb-b07e-42ba-8fd8-23f589fed808" />


***

<img width="1355" height="671" alt="6" src="https://github.com/user-attachments/assets/f251d80e-ce19-4009-9f93-53196a292df4" />

***

<img width="1347" height="683" alt="7" src="https://github.com/user-attachments/assets/51b83378-4154-4e9e-a887-7194318226a2" />

