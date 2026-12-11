⚽ European Top 5 Leagues: Multi-Season Scouting & Efficiency Dashboard (2025/26 – 2026/27)


📌 Project Overview

An end-to-end Microsoft Excel scouting analysis and interactive executive dashboard evaluating 60 top-flight attacking and midfield players (120 player-season records) across Europe's top five football leagues (Premier League, La Liga, Bundesliga, Serie A, and Ligue 1) over the 2025/26 and 2026/27 seasons.
The objective of this project is to separate sustainable chance creation from short-term finishing variance, evaluate per-90-minute efficiency, and identify actionable recruitment targets across leagues and club wage tiers.

📄 Full Analytical Report

👉 Read the Complete Analytical Findings Report (Analytical_Report.md) — Includes full methodology, statistical interpretations, recruitment recommendations, and dataset limitations.

🛠️ Excel Techniques & Architecture

• 3-Tier Workbook Design: Separated into Raw_Data (untouched source), Clean_Data (standardized master table), League_Lookup (relational reference table), Pivot_Analysis (aggregation engine), and Dashboard (executive view).
• Data Cleaning & Hygiene: Removed duplicate records, standardized inconsistent casing and trailing spaces (TRIM, PROPER), and isolated zero-minute injury records (IF, IFERROR) so inactive seasons do not skew averages.
• Relational Modeling: Merged club-level metadata (League, Country, Wage_Tier) from League_Lookup using XLOOKUP.
• Feature Engineering: Built custom scouting KPIs including Goal_Contributions, Expected Goal Involvement (xGI), G_A_Per_90, xG_Diff (Goals - xG), and a 3-tier Performance_Tier classification (Top Performer, On Target, Underperformer).
• Interactive Dashboard: Built 4 dynamic Pivot Tables feeding a dual-axis combo chart, clustered column charts, and a finishing distribution doughnut chart controlled by synchronized slicers (Season, League, Wage_Tier).

📊 Key Analytical Highlights

• Net Finishing Overperformance: Across 118 active player-seasons, tracked players scored 1,117 goals against 1,023.0 expected goals (xG), yielding a net overperformance of +94.0 goals.
• Efficiency & Volume Leader: Harry Kane led all tracked players across the two-season window in both cumulative output (57 Goal Contributions) and per-90 rate (1.35 G+A per 90), followed by Mohamed Salah (53) and Erling Haaland (51).
• Finishing Distribution: 80% (95) of active player-seasons finished On Target (-1.5 to +1.5 xG_Diff), 19% (22) achieved Top Performer status (>= +1.5), and 1% (1) fell into Underperformer (<= -1.5).
• Positional Edge: Strikers (ST) and Right Wingers (RW) generated the highest average per-90 goal involvement, with RW players posting the strongest positive xG_Diff.

📂 Repository Contents

• README.md — Project overview and dashboard preview
• Analytical_Report.md — Detailed analytical findings, methodology, and scouting recommendations
• Project_1A_Football_Scouting.xlsx — Complete Excel workbook with formulas, Pivot Tables, and interactive slicers
• Dashboard_Preview.png — High-resolution export of the final dashboard


Note: This project uses a realistic synthetic scouting dataset modeled on European top-flight benchmarks to demonstrate end-to-end data cleaning, relational modeling, and dashboard design.
