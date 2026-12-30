# Healthcare Provider Performance & Financial Analytics Dashboard

![Dashboard Preview](./Healthcare-Provider-Performance-and%20Financial-Analytics-Dashboard.png)
## Project Overview
This interactive financial and clinical analytics dashboard provides a comprehensive view of $3M in healthcare billing across procedures, diagnoses, service types, departments, and geographic locations in the United Kingdom. It enables healthcare executives and finance teams to analyze cost drivers, payer coverage, and patient out-of-pocket expenses.

## Key Financial KPIs & Averages per Visit
* Total Billing Amount: $3M (Average per visit: $674.86)
* Total Treatment Cost: $3M (Average per visit: $526.08)
* Insurance Covered: $2M (Average per visit: $456.04)
* Out-of-Pocket Costs: $1M (Average per visit: $227.26)
* Medication Cost: $546K (Average per visit: $109.21)
* Room Charges: $180K (Average per visit: $36.12)

## Dashboard Visuals & Features
* **Geospatial Billing Analysis (City / State Toggle): Interactive map visualizing total billing volume across major UK hubs including London, Birmingham, Manchester, and Glasgow**.
* Total Billing Amount by Procedure: Column chart comparing diagnostic and lab revenue:
  * X-Ray: $1,053,529 (31%)
  * CT Scan: $805,508 (24%)
  * MRI Scan: $600,739 (18%)
  * Ultrasound: $481,347 (14%)
  * Blood Test: $414,952 (12%)
* Total Billing Amount by Diagnosis and Service Type: 100% stacked bar chart analyzing Emergency, Inpatient, and Outpatient mix across Hypertension, Appendicitis, Asthma, Fracture, and Migraine.
* Departmental Revenue Share: Horizontal bar chart displaying total billing and percentage of grand total across **Cardiology ($846,925 | 25.2%), Orthopedics ($813,253 | 24.2%), General Surgery ($783,247 | 23.3%), Neurology ($478,200 | 14.2%), and Pediatrics ($434,450 | 12.9%)**.

## Key Insights & Actionable Recommendations
1. Top Revenue-Generating Departments: Cardiology (25.2%), Orthopedics (24.2%), and General Surgery (23.3%) drive 72.7% of total billing volume, representing core service lines for resource allocation.
2. Imaging Drives Procedure Revenue: High-cost imaging (X-Ray, CT Scan, and MRI) accounts for 73% ($2.46M) of procedure-related billing, highlighting the importance of equipment uptime and scheduling efficiency.
3. Outpatient Dominance Across Chronic & Acute Conditions: Outpatient care represents the largest billing share across all five tracked diagnoses—led by Appendicitis (56.13%) and Hypertension (53.92%)—while Asthma (29.71%) and Fracture (29.62%) show the highest Emergency service shares.

## Technical Details
* Version Control: Connected to Power BI Service via Git integration (.Report and .SemanticModel).
