# Loan Default Analysis Dashboard

### Dashboard Link : [https://app.powerbi.com/links/Bwfzz8543F?ctid=a1b9280f-76c4-4299-8db8-c1f4804d5801&pbi_source=linkShare]

## Problem Statement

This dashboard helps a lender understand its loan portfolio. It shows how loan amounts are spread across loan purposes, employment types, age groups, credit score categories, education levels and income brackets, and how default rates have changed over time. With these views, the lender can see where defaults concentrate and where risk is building up.

Unemployed applicants have the highest default rate among employment types at 3.39%, followed by part-time (3.01%) and self-employed (2.56%) applicants. So the lender should give these groups closer attention when assessing risk.

The default rate by year stayed between about 11.5% and 11.7% from 2013 to 2017, so the lender should also look for the causes behind that steady level of defaults.

### Steps followed

- Step 1 : Connected Power BI Desktop to the loan database in Microsoft SQL Server using Get Data > SQL Server.
- Step 2 : Installed the On-premises data gateway in Standard mode so that the Power BI Service can refresh data from SQL Server.
- Step 3 : Imported the loan data into Power BI Desktop and checked the column quality and column profile options in Power Query Editor.
- Step 4 : Cleaned the data in Power Query where needed. [Add any transformations you applied.]
- Step 5 : Created DAX measures for the calculations used across the dashboards, such as default rate, year-over-year change and year-to-date loan amount.

  Example DAX expression:

        [Average Income by Employment Type] = [CALCULATE(AVERAGE(Loan_default[Income]),ALLEXCEPT('Loan_default','Loan_default'[EmploymentType]))]

- Step 6 : Built three report pages:
  - Loan Default and Overview
  - Applicant Demographics & Financial Profit
  - Financial Risk Metrics
- Step 7 : Applied a theme and added slicers for [list your slicers, e.g. Year, Employment Type].
- Step 8 : Published the report to Power BI Service.

# Snapshot of Dashboard (Power BI Service)
Dashboard 1
<img width="1325" height="732" alt="Dashboard 1" src="https://github.com/user-attachments/assets/38e6c3bc-6c70-4072-90b9-d934d5d93cba" />

Dashboard 2 
<img width="1332" height="727" alt="Dashboard 2" src="https://github.com/user-attachments/assets/549c29a4-f35f-4168-8f22-4c27a4bac0cc" />

Dashboard 3
<img width="1336" height="730" alt="Dashboard 3" src="https://github.com/user-attachments/assets/3e2539bf-ec0a-4774-b0f7-9e1f0b27d93a" />

# Insights

The loan data is presented across three dashboard pages. The following inferences can be drawn from them.

### [1] Loan Amount by Purpose

- Home: 6,545M
- Business: 6,522M
- Education: 6,511M
- Auto: 6,501M
- Other: 6,498M

Home loans have the highest total amount, but the five purposes are closely matched.

### [2] Average Loan Amount

*By employment type*

- Full-time: 82,890
- Self-employed: 82,447
- Part-time: 82,389
- Unemployed: 82,272

*By age group*

- Adults: 127,901
- Middle Age Adults: 127,459
- Senior Citizens: 127,355
- Teen: 126,674

Average loan amounts are similar across employment types and age groups.

### [3] Default Rate

*By employment type*

- Unemployed: 3.39%
- Part-time: 3.01%
- Self-employed: 2.56%

*By year*

- 2013: 11.623%
- 2014: 11.502%
- 2015: 11.702%
- 2016: 11.748%
- 2017: 11.504%

The default rate fell in 2014, rose to a peak in 2016, and then dropped again in 2017.

### [4] Applicant Demographics

- *Median loan amount by credit score category:* Low (128,397), Median (127,764), Very Low (127,615), High (127,149). Loans to lower-credit applicants are slightly higher on median.
- *Total loan amount for adults by credit score bin:* Median 4.6bn, High 4.5bn, Very Low 2.3bn, Low 1.1bn.
- *Number of loans by education type:* Bachelor's (64,366), High School (63,903), Master's (63,541), PhD (63,537).

### [5] Financial Risk Metrics

- *Income bracket:* High Income 21.73bn, Medium Income 7.21bn, Low Income 3.63bn.
- *Employment type:* Full-time 5.44bn, Part-time 5.44bn, Self-employed 5.43bn, Unemployed 5.42bn.
- *Year-over-year loan amount change:* The largest rise was in 2018 (1.72877) and the largest fall was in 2014 (-1.53072).
- *Year-over-year default amount change:* The largest rise was in 2015 (2.7) and the largest fall was in 2017 (-2.8).

Year-over-year loan and default amounts swing up and down from year to year, so the lender should monitor them regularly.

## Tools Used

- Microsoft Power BI Desktop
- DAX
- Microsoft SQL Server
- On-premises data gateway (Standard mode)

