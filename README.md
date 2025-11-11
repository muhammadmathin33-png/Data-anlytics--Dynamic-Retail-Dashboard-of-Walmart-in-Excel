# Data-anlytics--Dynamic-Retail-Dashboard-of-Walmart-in-Excel
🧭 Dynamic Retail Dashboard in Excel
📘 Project Description

This project demonstrates how to design a fully interactive Retail Analytics Dashboard in Microsoft Excel using real-world Walmart data.
The goal is to analyze sales and profit performance across various regions, categories, and customer segments — helping management make data-driven business decisions.

The dashboard is built entirely in Excel, using Pivot Tables, Charts, Slicers, and KPI visuals, turning raw data into actionable insights.

🎯 Objective

To build a professional dashboard that allows users to:

Track key metrics: Sales, Profit, Quantity, Orders, Profit Margin.

Analyze performance by Category, Region, and Segment.

Identify top and bottom sub-categories.

Enable real-time interactive analysis using slicers and visuals.

🧱 Steps to Build the Dashboard (From Scratch)
🩵 Step 1: Understand the Problem Statement

Objective: Analyze business performance using sales, profit, and quantity data.

Identify top-performing and underperforming categories.

Build an interactive dashboard for management to make better decisions.

📂 Step 2: Data Collection & Preparation

Imported three datasets:

Orders – Contains Order ID, Date, Category, Sub-Category, Segment, Region, Sales, Profit, Quantity, etc.

People – Manager details by region.

Return – Returned order information.

Cleaned the data by removing blanks, duplicates, and formatting inconsistencies.

Converted all datasets into Excel Tables (Ctrl + T) for dynamic referencing.

🔗 Step 3: Data Modeling

Created relationships between datasets using Excel’s Data Model:

Linked Orders ↔ People via Region.

Linked Orders ↔ Return via Order ID.

Enabled a unified data model for multi-sheet analysis.

🧮 Step 4: Create KPIs Using Pivot Tables

All KPIs were created dynamically using Pivot Tables for flexibility and auto-refresh.

Inserted a Pivot Table using the Orders dataset.

Dragged the following columns to the Values area:

Sales → Total Sales

Profit → Total Profit

Quantity → Total Quantity

Order ID → Count of Orders

To calculate Profit Margin, created a Calculated Field:

Profit Margin = Profit / Sales


Then applied Conditional Formatting to all KPI values:

Used color scales to visually highlight performance.

Green for higher values, red for lower or negative ones.

Placed all KPI cards (Sales, Profit, Quantity, Orders, Profit Margin) at the top of the dashboard for an instant performance overview.

📊 Step 5: Build Pivot Tables for Analysis

Created multiple Pivot Tables for detailed analysis:

Sales by Category & Segment – Understand product category contribution.

Top 5 & Bottom 5 Sub-Categories – Identify best and worst performers.

Quantity by Country – Used for map visualization.

Sales vs Profit – Used in scatter plot to identify profit efficiency.

🎨 Step 6: Insert Charts & Visuals

Used various chart types to represent data clearly:

Pie Chart: Segment-wise Quantity %

Column Chart: Category-wise Sales & Profit

Map Chart: Country-wise Quantity Distribution

Bar Charts: Top 5 and Bottom 5 Sub-Categories

Scatter Plot: Sales vs Profit Relationship

Formatted all visuals:

Clean, minimal design.

Added proper titles and legends.

Used consistent theme colors across all visuals.

🧩 Step 7: Add Interactivity with Slicers

Added Slicers to make the dashboard dynamic and user-friendly.
Slicers included:

Category

Segment

Region

Order Date

Market

Ship Mode

Order Priority

Connected slicers to all pivot tables:

Right-click Slicer → Report Connections → Select all related Pivot Tables → OK

Now, the entire dashboard updates dynamically with one click.

🪄 Step 8: Dashboard Design & Layout

Created a new sheet called Dashboard.

Placed all KPI cards neatly at the top.

Arranged pivot charts and visuals below in a grid layout.

Used shapes, colors, and alignment to ensure professional appearance.

Added soft shadows, white background, and readable fonts (Segoe UI / Calibri).

💡 Step 9: Apply Final Formatting

Consistent color palette (preferably blue & grey for business theme).

Conditional Formatting for trends.

Borders and alignment for uniform layout.

Dynamic number formatting (₹ for currency, % for margins).

📈 Step 10: Analyze and Generate Insights

After completing the dashboard:

Consumer Segment contributed 51.68% of total sales.

Technology and Office Supplies performed best in profitability.

Tables and Machines were the lowest-performing sub-categories.

Regional data revealed strong market demand in certain zones.

🧠 Key Insights

Sales and Profit are highly correlated for top categories.

Consumer segment dominates total quantity sold.

Certain sub-categories negatively impact profit margin.

Map visuals reveal region-wise business strengths and gaps.

⚙️ Tools & Techniques Used

Microsoft Excel (Advanced)

Pivot Tables & Charts

Slicers & Report Connections

Data Modeling

Calculated Fields

Conditional Formatting

Dashboard Layout Design

Data Storytelling

🏁 Final Output

A fully interactive retail dashboard that provides management with instant visibility into sales and profit performance — across multiple dimensions (category, region, segment, and time).

📊 It’s a perfect example of how Excel can be used as a Business Intelligence (BI) tool without external software.

🧾 Project Structure
📁 Dynamic_Retail_Dashboard/
│
├── 📄 DYNAMIC DASHBOARD AJ.xlsx         # Main Dashboard File
├── 📄 README.md                         # Documentation (this file)
│
├── 📊 Sheets:
│     ├── Problem Statement
│     ├── Order
│     ├── People
│     ├── Return
│     ├── kpis
│     ├── dashboard (Main Visualization)
│     ├── 1–8 (Supporting visuals)
│
└── 📸 Dashboard Preview (Add image here)

📸 Dashboard Preview

(Insert Screenshot)
Example:

![Dashboard Preview](your_image_link_here)

💼 Learning Outcomes

Through this project, I strengthened my understanding of:

Data Cleaning and Transformation in Excel

KPI Design and Visualization

Interactive Dashboard Development

Data Storytelling and Business Insight Generation

🔖 Tags

#ExcelDashboard #DataAnalytics #BusinessIntelligence #RetailAnalytics #DashboardDesign #DataVisualization

👤 Author

Mathin
💻 Data Analyst
📧 Open to collaborations and analytical projects
🔗 LinkedIn---https://www.linkedin.com/in/shaik-mohammad-mathin-816578368?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3B0Ly7RoqETMqqmqnfe%2BH9iQ%3D%3D
 
