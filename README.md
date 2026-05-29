Data Cleaning and Preparation Workflow

This project involves cleaning and formatting raw customer appointment data for analysis. The key steps include:

Remove Blank Rows: Filter and delete any incomplete or blank records to ensure clean data.
Date and Time Formatting: Split and format date and time fields (e.g., removing UTC 'Z', converting to readable formats).
Age Validation: Check for invalid age values (e.g., negative or unrealistic ages) and categorize them into age groups (Child, Adult, Middle Age, Senior).
Convert 0/1 Flags: Transform binary indicators (e.g., Scholarship, Diabetes, Alcoholism) from 0/1 to "No"/"Yes" for clarity.
Standardize Labels: Rename columns for consistency (e.g., fix spelling errors like "Hipertensio" to "Hypertension").
Waiting Days Calculation: Compute the waiting days between the scheduled and appointment dates.
Pivot and Dashboard Prep: Organize data for analysis—use pivot tables and create visualizations (e.g., no-show rates by age group or neighborhood).

This workflow ensures a clean, structured dataset ready for insightful analysis.
