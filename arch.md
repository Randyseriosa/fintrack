# Fintracker - Daily Expense Tracker Architecture & Workflow

## Overview
Fintracker is a Daily Expense Tracker web application that helps users manage their finances based on a defined budget plan (e.g. the 50/30/20 rule). It tracks daily expenses against bi-weekly pay periods and automatically calculates the remaining daily budget.

## User Workflow

### 1. Onboarding & Setup
- **Authentication**: Prompt the user to log in or create an account.
- **Initial Configuration**:
  - **Monthly Salary**: Ask the user to input their total monthly salary.
  - **Budget Plan**: Ask the user to select or define a budget plan. The default is the `50/30/20` plan:
    - 50% for Needs
    - 30% for Wants
    - 20% for Savings
  - **Pay Period Setup**: Ask the user to configure their pay period (bi-weekly). The user selects the specific dates they get paid (e.g., the 15th and 30th of every month).
  - **Special / Fixed Items**: User can add fixed monthly items (bills, subscriptions, etc.). 
    - For each specified item (e.g., Gas, Rent), the user determines:
      - The exact pay period from which it should be deducted (e.g., "30th pay period").
      - The budget plan category it will be pulled from (e.g., "Needs").

### 2. Dashboard Experience
The main dashboard is divided into specific sections to provide an at-a-glance view of the user's financial status.

- **High-Level Overview Panel**: 
  - Displayed prominently at the top of the dashboard.
  - Shows the **Total Amount Left** for the currently selected tab.
  - If the user's spending exceeds the allocated amount, the value will be shown as a negative number.
- **Category Tabs**:
  The dashboard consists of 3 distinct tabs representing the budget categories:
  1. **Needs**
  2. **Wants**
  3. **Savings**

### 3. Daily Expense Tracking
- **Daily Entry**: The user can log specific items and the amount spent each day.
- **Daily Reporting Task**: Every day, the user needs to report or confirm the total amount spent on that day.
- **Budget Deduction**: Based on the inputted amounts and categorized expenses, the salary budget plan will directly apply those deductions to the respective tabs.

### 4. Automatic Calculations & Pay Cycle Management
- **Daily Allowance Calculation**: The application counts each day and automatically divides the remaining budget by the number of days left until the next pay period. This provides a dynamic limit for daily spending.
- **Bi-Weekly Cycles Check**: Continuously tracks dates against the bi-weekly schedule (e.g., 15th and 30th).
- **Salary Input Prompt**: Before or exactly on the day of the designated Pay Period, the user will be prompted to input their salary to replenish the available budgets for the new cycle.

## Frontend UI Architecture

- **Login / Setup View**: Simple linear forms to capture Salary, Budget Plan, Pay Period, and Special Items.
- **Main View (Dashboard)**:
  - Header: Unified amount left & warnings (negative balance).
  - Body: Tabbed navigation between Needs / Wants / Savings.
  - Actions: Floating Action Button (FAB) or dedicated section to add a daily expense.
- **State Flow**:
  1. Load total salary + deduct any fixed items for the current pay period.
  2. Split remaining amount by budget rule percentages.
  3. Sum all items submitted daily between the last pay date and the current date.
  4. Subtract spent amount from the allocated budget to show **Total Amount Left**.
  5. Divide **Total Amount Left** by the remaining days in the pay cycle for the daily recommended limit.
