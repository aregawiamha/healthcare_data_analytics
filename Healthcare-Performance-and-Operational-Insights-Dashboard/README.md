# Healthcare Performance & Operational Insights Dashboard

![Dashboard Preview](./C:\Users\Aregawi\Downloads\Healthcare-Performance-and-Operational-Insights-Dashboard.png)

## Project Overview
This executive Power BI dashboard tracks outpatient and clinical operations across 500 encounters and 100 unique patients between January 1, 2024, and December 9, 2026. Designed for hospital operations and revenue cycle leaders, it monitors appointment adherence, departmental demand, and billing collection efficiency.

## Key Metrics & KPIs
* Total Encounters: 500 encounters across 8 clinical departments
* Total Patients: 100 unique patients
* Completion Rate: 56.2% (281 completed visits)
* No-Show Rate: 23.4% (117 missed visits) | Cancellation Rate: 20.4% (102 cancelled visits)
* Financial Summary:
  * Total Charges: $565K
  * Amount Collected: $428K (75.8% collection rate)
  * Outstanding Balance: $137K (24.2% uncollected)

## Dashboard Visuals & Features
* Interactive Slicers: Filter dynamically by Encounter Date range, Department, Visit Type, and Insurance Provider.
* Monthly Encounters Trend (Jan 2024 – Dec 2026): Time-series line chart highlighting seasonal peaks (e.g., October 2024 peak of 25 encounters) and volume fluctuations.
* Encounters by Department: Horizontal bar chart ranking patient volume across Oncology (78), Neurology (69), Cardiology (65), Emergency (64), Orthopedics (60), Women's Health (57), Primary Care (54), and Pediatrics (53).
* Encounter Status Distribution: Donut chart breaking down completed, no-show, and cancelled appointments.

## Key Insights & Actionable Recommendations
1. Reduce Appointment Attrition (43.8% Combined Non-Completion): With 23.4% no-shows and 20.4% cancellations, nearly half of scheduled encounters are lost. Implementing automated SMS reminders 48 hours prior to visits and waitlist backfilling can significantly improve utilization.
2. Focus Operational Capacity on High-Volume Specialties: Oncology (78), Neurology (69), and Cardiology (65) account for over 42% of all encounters and should be prioritized for staffing and scheduling optimization.
3. Recover Outstanding Balances ($137K): Follow-up workflows targeting the $137K uncollected balance (24.2% of total charges) can directly improve cash flow.

## Technical Details
* Version Control: Connected to Power BI Service via Git integration (.Report and .SemanticModel).
