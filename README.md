# Starbucks_Project

1. ☕ Starbucks Analytics: Beverage Nutrition & Global Presence Dashboard

An interactive Power BI dashboard built to explore Starbucks beverage nutrition across categories and sizes, along with the brand's global store footprint, focusing on calories, sugar, caffeine, category mix and store locations.

2. Short Description / Purpose

The Starbucks Analytics Dashboard is a clean and interactive Power BI report designed to help users analyse 242 beverage records covering 25 unique beverages, 8 beverage categories and 17 prep options, along with a directory of 1,000 Starbucks stores across 10 countries. It highlights key metrics like total beverages, average sugar, average calories and average caffeine, broken down by beverage category, individual beverage and country. This tool is intended for nutrition-conscious customers, menu and category managers, product teams and business strategists who want to understand what is inside the Starbucks menu and where the brand operates.

3. Tech Stack

The dashboard was built using the following tools and technologies:

📊 Power BI Desktop – Main data visualization platform used for report creation.
📁 Power Query – Data transformation layer for loading CSV and Excel files, promoting headers, setting data types and renaming columns.
🧠 DAX (Data Analysis Expressions) – Used for calculated measures: Total Beverages, Avg Calories, Avg Sugar, Avg Caffeine.
📗 CSV and Microsoft Excel – Source files (Starbucks_242_Rows_Similar_Data.csv and Starbucks_Directory_Similar_Data_1000_Rows.xlsx).
📁 File Format – .pbix for development.
4. Data Source

Source: Two files loaded into Power BI.

Beverage nutrition data (CSV: Starbucks_242_Rows_Similar_Data.csv) with 242 records and 18 columns.
Store directory (Excel workbook, sheet: directory) with 1,000 store records and 9 columns.

Beverage data columns

Beverage: Beverage Category, Beverage, Beverage Prep
Nutrition: Calories, Total Fat (g), Trans Fat (g), Saturated Fat (g), Sodium (mg), Total Carbohydrates (g), Cholesterol (mg), Dietary Fibre (g), Sugars (g), Protein (g), Vitamin A (% DV), Vitamin C (% DV), Calcium (% DV), Iron (% DV)
Stimulant: Caffeine (mg)

Directory columns

Store: Brand, Store Number, Store Name
Location: City, State/Province, Country, Postcode, Longitude, Latitude
5. Features / Highlights
🎯 KPI cards showing Total Beverage, Average Sugar, Average Calories and Average Caffeine together
🎚️ Two slicers – a Protein range slider and a Beverage dropdown that filter the beverage visuals
🗺️ Filled map showing the countries where Starbucks stores are located
📈 7 visual types: cards, line, column, donut, clustered bar, filled map and slicers
🎨 Custom Starbucks-themed design in green and cream with the tagline "Brewing Insights. Fueling Connections." on a single 1920 × 1080 page
6. Business Problem

Starbucks offers a wide menu of beverages in different categories, sizes and milk options, yet customers and decision-makers lack a single view of how these drinks compare on calories, sugar and caffeine, and where the brand is present.

Key questions such as:

Which beverage categories are the highest in calories, sugar and caffeine?
Which beverages contribute the most calories across their size and prep options?
How is the menu distributed across beverage categories?
How much protein do different drinks provide?
In which countries does Starbucks have the largest store presence?
7. Goal of the Dashboard

To give users a single, filterable view of Starbucks beverage nutrition and store presence so they can quickly spot high and low calorie, sugar and caffeine options and make better decisions on menu choices, category focus and market understanding.

8. Walk-through of Key Visuals
KPI Cards: Total Beverage 25, Average Sugar 19.39 g, Average Calories 175.50 kcal, Average Caffeine 144.69 mg
Average Calories by Beverage Category (Line): Average calories for each of the 8 beverage categories, sorted high to low
Column Chart: Average calories by beverage category, shown as columns
Beverage Category Distribution (Donut): Share of the 25 unique beverages in each category
Top 5 Highest Calories Beverages (Clustered Bar): Five beverages with the highest total calories across their size and prep options
Map (Filled Map): Countries where Starbucks stores are located, from the 1,000-store directory
Slicers: Filter by Protein range (Between slider) or by Beverage (dropdown)
9. Business Impact & Insights
🥤 Menu snapshot: 25 unique beverages across 8 categories, with an average of 175.5 kcal, 19.4 g sugar and 144.7 mg caffeine per record.
🔥 Highest calorie categories: Signature Espresso Drinks (198.7 kcal), Shaken Iced Beverages (197.8) and Smoothies (195.8) lead on average calories. Frappuccino Blended Coffee is lowest at 152.2.
📏 Categories are fairly close: the gap between the highest and lowest category is only about 46 kcal, so size and milk choice matter as much as category.
☕ Classic Espresso Drinks dominate the menu: 10 of the 25 beverages (40%) belong to this category, followed by Frappuccino Blended Coffee (4) and Tazo Tea Drinks (3).
🏆 Top 5 by total calories: Caffè Latte (3,890), Brewed Coffee (2,827), Caffè Mocha without whipped cream (2,520), Flat White (2,472) and Vanilla Bean (2,396). This is a sum over all size and prep rows, so drinks with more variants rank higher. On a per-record average, Flat White is highest at about 275 kcal.
🍓 Heaviest single serving: Strawberry Banana Smoothie (Venti, 2% Milk) at 577 kcal. The lightest is a Short Brewed Coffee at 3 kcal.
🍬 Sugar: Shaken Iced Beverages have the highest average sugar (25.4 g). The highest single record is Caffè Latte (Venti, Nonfat Milk) at 74 g.
⚡ Caffeine: Coffee has the highest average caffeine (208.2 mg), while Tazo Tea Drinks are lowest at about 100 mg, which makes tea the lighter option.
🌍 Global presence: The directory covers 1,000 stores in 15 cities across 10 countries. AE leads with 361 stores (about 36%), followed by SA (115), BH (71), JP (71) and AD (70).
⚠️ Data note: Both source files are "Similar Data" datasets, so the insights are illustrative and should not be read as official Starbucks figures.
10. Screenshots / Demos

Show what the dashboard looks like.-(https://github.com/abhishekydv-ins/Starbucks_Project/blob/main/Starbucks_Dashboard.png)
