# Bike Sales Excel Dashboard
**Project overview**:

This analysis indentifies the demographic and behavioral profile of customers most likely to purchase a bike.I used excel to audit raw customer and sales records to clean ,segment and built an interactive dashboard so that stakeholders can compare purchasing patterns across groups.

**Raw data**:
<img width="1436" height="687" alt="bike_sales_raw_data" src="https://github.com/user-attachments/assets/08196217-8495-4b00-b0ef-590f3916589c" />

**Project workflow**:

**1.Data cleaning and standardization**:

*Audited and cleaned a raw bike sales dataset by identifying and removing duplicate entries,

*Standardized currency and number formatting across financial fields for consistent reporting  and

*Applied **Find and Replace** to resolve inconsistent text values across Marital Status, Gender and Commute Distance column.

**2.Calculated field**:

Created a calculated **Age Bracket** column using **nested =IF()** logical formulas, grouping raw customer ages into structured demographic tiers to uncover clear purchasing patterns .

**Cleaned data**:
<img width="1844" height="681" alt="bike_sales_cleaned_data" src="https://github.com/user-attachments/assets/18d53fd7-66b2-4384-abdc-89b757955c73" />

_Note on data labels: Please note that during **Find and Replace** standardization for Commute Distance column **10+ Miles** was inadvertently renamed to **More then 10 Miles** instead of **More than 10 Miles**. All underlying counts,averages,percentages and analysis remain accurate. _

**3.Pivot table**:

Constructed **three dynamic pivot tables** to evaluate key customer metrics:

*Comparing average income per purchase ,

*Analyzing buying habits across commute distances,

*Tracking total purchase volume by age group .

<img width="651" height="587" alt="bike_sales_pivot_table" src="https://github.com/user-attachments/assets/2e2ea805-cda5-4c33-9e45-b06892578396" />

**4.Interactive Dashboard & Visualization**:

Built an executive-ready excel dashboard integrating linked **pivot charts** and interactive **Slicers**(Marital Status, Education and Region) enabling stakeholders to dynamically filter and compare customer segments in real time.

<img width="1203" height="692" alt="bike_sales_dashboard_v1" src="https://github.com/user-attachments/assets/d0edbab9-c4d1-40bc-9ee2-0951b275fe2b" />


**Key Findings**:

**Average income and purchasing behaviour**:

*Customers who purchased a bike had a higher average income of **57.963** than non-buyers with **54.875**,

*Male buyers are averaging **60.124** vs **56.208** for non-buyers and

*Female buyers averaging **55.774** vs **53.440** for non-buyers

**Commute distance**:

*Out of **418 purchases** 0-1 Miles (short distance commuters) generated **200 purchases**,

*The Outpacing distance **2-5 Miles** generated **95 purchases** and 

***1-2 Miles** generated **77 purchases**

**Purchased bike per age**:

*Grouping ages revealed that **Middle Age** customers nearly drive 80% of all sales which is **383** out of **481** purchases,

*Whereas **Old** made 12.3% which is **59 purchases** and 

***Adolescent** generated  8.1%(**39 purchases**)

**Recommandations**:

Target **Middle Age** commuters in the **0-1 Miles** bracket with commuter focused messaging and local promotions and filter the dashboard by **Region**, **Education**, and **Marital Status** before launching campaigns to match offers with each segments purchasing power.



