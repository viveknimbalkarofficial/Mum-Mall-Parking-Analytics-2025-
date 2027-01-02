# Mum-Mall-Parking-Analytics-2025
Power BI parking analytics dashboard analysing 42,973 transactions, revenue performance, operations, customer behaviour and business recommendations.

**1. Summary**
Metric	Value
Total revenue	83.98 lakh
Parking revenue	35.33 lakh
Pass revenue	48.66 lakh (58% of total)
Transactions	42,973 (1 Jan to 31 Dec 2025)
Active passes	178 of 180

**Top findings**
1.	Valet is 18% of visits but 52% of parking revenue (238 per visit vs 60 for regular).
2.	Saturday and Sunday bring 42% of parking revenue.
3.	Passes are the biggest and most stable income stream, at 58% of total revenue.
4.	Weekdays peak at 4 to 7 pm, weekends at 12 to 3 pm. QR ticket exits take 23 seconds against about 5 for FASTag.
5.	Oct to Dec traffic is about 21% above the Jan to Sep average.

**2. Business Problem**
The mall wants to understand how its parking performs and where to improve. This case study answers questions for four teams:
**Team	Questions**
**Mall Management	How did parking perform in 2025? What are the priorities for 2026?
Operations	When and where is it busiest? What slows exits and valet service?
Finance	Which segments, zones and payment modes earn revenue? How important are passes?
Marketing	Where do visitors come from? How long do they stay? When should campaigns run?**

**3. Data**
Item	Detail
Source file	mum_mall_parking_2025_revised.xlsx: parking transactions, 22 columns
Added by me	Pass subscription data: Pass_Rates, Pass_Master (180 passes), Pass_Renewals (2,149 monthly renewals)

**Data note (please read):**
•	Pass rates for staff (2,500 for 4-wheelers, 1,000 for 2-wheelers) and shop owners (3,000 for 4-wheelers, 1,500 for 2-wheelers) follow the pricing rules I defined for this case study.
•	VIP pass prices (4,000 for 4-wheelers, 1,500 for 2-wheelers) are my assumption.
•	Renewal payment dates and payment modes are simulated, so no insight is drawn from them.
•	EV (4W) vehicles are priced as 4-wheelers.

**4. Approach**
1.	Cleaning (Power Query): fixed data types, replaced blank Pass_Category with "Non-Pass", and left valet fields blank for non-valet visits so averages stay correct.
2.	New columns: Entry_Hour, Time_Band, Dwell_Bucket, Origin_Group, Month_Num, Time_Band_Sort.
3.	Data model: star schema with Dim_Date and Dim_Pass linked to Fact_Parking and Fact_PassRenewals (one-to-many, single direction).
4.	DAX measures: Parking Revenue, Pass Revenue, Total Revenue, Revenue per Visit, Valet Revenue %, Weekend Revenue %, Avg Exit Sec, Avg Valet Retrieval Mins, Revenue per Parking Hour (visitors only), Repeat Visitor %, Outstation %, MoM Growth %.
5.	Dashboard: 5 pages, one for each audience, with slicers and a short insight box on every page.

**5. Dashboard Pages**
Page	Audience	Focus
Executive Summary	Centre Head	Revenue, monthly trend, segments, zones, passes
Operations	Operations Head	Peak times heatmap, exit speed, valet retrieval time
Finance	Finance team	Pass revenue, payment modes, revenue per hour, revenue by zone
Marketing	Marketing team	Visitor origin, dwell time, weekend and seasonal traffic
Recommendations	All	Insight, evidence, action and KPI for each finding
### P1 — Executive Summary   ![P1 Summary](screenshots/P1_Summary.png)

### P2 — Operations      ![P2 Operations](screenshots/P2_Operations.png)

### P3 — Finance         ![P3 Finance](screenshots/P3_Finance.png)

### P4 — Marketing       ![P4 Marketing](screenshots/P4_Marketing.png)

### P5 — Recommendations ![P5 Recommendations](screenshots/P5_Recommendations.png)

**6. Key Insights and Recommendations**
#	Insight	Evidence	Recommended action	KPI
1	Valet drives revenue	18% of visits, 52% of parking revenue	Add valet staff at peak hours and promote valet	Valet share of visits
2	Weekends are the money days	Sat and Sun = 42% of parking revenue	Test weekend afternoon pricing (12 to 4 pm), after checking which zone fills first	Weekend revenue per visit
3	Passes are the largest income stream	58% of total revenue	Send renewal reminders in the last week of each month	Passes renewed by the 5th
4	Weekday and weekend peaks differ	Weekdays 4 to 7 pm, weekends 12 to 3 pm, busiest hour 5 pm	Staff lanes by day type	Avg exit seconds
5	QR tickets slow exits	23 sec vs about 5 sec for FASTag, ANPR, RFID	Promote FASTag, ANPR and UPI at peak lanes	QR exit share
6	Two-wheeler visitors earn little	28% of visits, 7% of parking revenue; 13 vs 52 per hour for 4-wheelers	Review fee slabs for long stays	Revenue per parking hour
7	Festive peak	Oct to Dec volume about 21% above Jan to Sep	Start campaigns and staffing plans in October	Q4 transactions
8	Few repeat visitors	About 5.7% of non-pass vehicles return	Loyalty and validation offers for Thane-Kalyan and Navi Mumbai	Repeat Visitor %

**7. Assumptions and Limitations**
•	Revenue covers parking and valet fees plus pass fees only, not mall sales.
•	No capacity data, so occupancy rates cannot be measured.
•	One year of data, so year-on-year growth cannot be measured.
•	Two-wheelers also bring 10.2 lakh from passes, so their share of total revenue is 15%, not 7%.
•	Pass renewal timing is simulated.

**8. Repository Structure**
├── data/          (source and pass data, Excel)
├── powerbi/       (Mall_Parking_Analysis.pbix)
├── screenshots/   (one image per dashboard page)
├── docs/          (PDF export and guides)
└── README.md

**9. Skills Demonstrated**
Power BI, Power Query, DAX, star-schema data modeling, data cleaning, feature engineering, KPI design, dashboard design, business storytelling.

**10. About Me**
Vivek R. Nimbalkar - aspiring Data / Business Analyst with 9+ years in B2B solution sales and pre-sales (IoT, smart parking).
LinkedIn: linkedin.com/in/viveknimbalkarofficial
