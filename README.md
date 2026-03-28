# Marketing-Funnel-Conversion-Analysis-Project

Project Overview
This project analyzes a marketing campaign dataset to understand how customers move through the funnel — from initial contact to final conversion.
The goal was to identify drop-off points, evaluate conversion performance, and provide actionable recommendations to improve business outcomes.
This type of analysis is directly used in marketing analytics, growth teams, and sales optimization.


Problem Statement
Businesses often struggle to understand:
- Where users drop off in the funnel  
- Which channels bring high-quality leads  
- Which customer segments perform best  
- Why conversions fail despite strong engagement  
This project answers all of the above using a data-driven approach.

Dataset
- Source: Bank Marketing Dataset (UCI)
- Total Records: **45,211 customers**

The dataset includes:
- Customer demographics (age, job, etc.)
- Campaign interactions (contact type, duration, campaign count)
- Conversion outcome (`y`)

 Tools & Technologies
- Python (Pandas) → Data cleaning & preprocessing  
- Power BI → Dashboard & visualization  
- DAX → KPI calculations & funnel logic  


 Data Cleaning & Preparation
The dataset was cleaned and structured before analysis:
- Replaced "unknown" values with nulls  
- Converted data types appropriately  
- Handled pdays = -1 as no previous contact  
- Created derived features:
  - is_contacted  
  - is_engaged (based on call duration)  
  - is_interested (based on campaign/previous interaction)  
  - converted (target variable)


Funnel Definition
The funnel was structured as:
1. Leads → Total customers  
2. Contacted → Valid contact made  
3. Engaged → Meaningful interaction (duration-based)  
4. Interested → Repeated/continued interaction  
5. Converted → Final subscription (y = yes)


Funnel Performance

| Stage       | Count   |
|------------|--------|
| Leads       | 45,211 |
| Contacted   | 32,191 |
| Engaged     | ~22,000 |
| Interested  | ~11,000 |
| Converted   | 5,289 |


Key Metrics
- Contact Rate: **71.20%**  
- Engagement Rate: **69.08%**  
- Interest Rate: **45.05%**  
- Conversion Rate: **11.70%**  


Drop-Off Analysis
- Leads → Contacted: **28.80% drop**  
- Contacted → Engaged: **30.92% drop**  
- Engaged → Interested: **54.95% drop**  
- Interested → Converted: **74.03% drop**  
The largest drop occurs at the final stage, indicating a major conversion issue.


Key Insights
### Funnel Performance
Although a large number of users progress through the funnel, there is a significant drop of **74.03% at the final stage**, showing that converting interested users into customers is the main challenge.


### Channel Performance
- Cellular: **14.92% conversion**
- Telephone: **13.42%**
- Not Contacted: **4.07%**
Direct contact significantly improves conversion, with cellular performing best.


### Customer Segments
- Students: **28.68% (highest)**
- Retired: **22.79%**
- Blue-collar: **7.27% (lowest)**

Certain segments are far more responsive than others.

### Behavioral Insights
- Conversion decreases with excessive campaign attempts  
- Longer call duration increases conversion (up to **57.42%**)  
- Previous success leads to **64.73% conversion**

Behavior plays a critical role in conversion outcomes.


Recommendations
- Improve final-stage conversion strategy (main bottleneck)  
- Increase customer outreach, especially for uncontacted users  
- Focus on high-performing segments (students, retired)  
- Prioritize quality of interaction over frequency  
- Reduce excessive campaign attempts (avoid user fatigue)  
- Target users with positive past interactions  



Dashboard Features
The Power BI dashboard includes:
- Funnel visualization with drop-offs  
- KPI tracking (Contact, Engagement, Interest, Conversion)  
- Segment analysis (Job, Age, Contact Type)  
- Behavior analysis (Campaign, Duration, Previous Outcome)  
- Insights & Recommendations pages  


Business Impact
This analysis helps businesses:
- Identify where revenue is being lost in the funnel  
- Optimize marketing and sales strategies  
- Improve conversion rates through targeted actions  
- Make data-driven decisions instead of assumptions  

Conclusion
The campaign performs well in reaching and engaging users but struggles at the final conversion stage.
By focusing on closing strategies, better targeting, and improving interaction quality, the business can significantly improve overall performance.

 Project Files
- Power BI Dashboard  
- Cleaned Dataset  
- Python ETL Notebook  
- Insights & Recommendations  

Key Takeaways
This project demonstrates:
- End-to-end data analysis  
- Business-focused thinking  
- Dashboard storytelling  
- Real-world marketing analytics  

