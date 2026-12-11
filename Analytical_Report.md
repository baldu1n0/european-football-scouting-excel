Analytical Findings Report: European Top 5 Leagues Scouting & Player Efficiency (2025/26 – 2026/27)

Prepared by: Balduíno Isaac Iânvua
Tools Used: Microsoft Excel (XLOOKUP, IFERROR, Pivot Tables, Dynamic Slicers, Dual-Axis Combo Charts)
Dataset Scope: 120 Player-Season Records (60 Players across 24 Clubs in Europe's Top 5 Leagues)

1. Executive Summary

To evaluate attacking efficiency and recruitment value across Europe's top five football leagues (Premier League, La Liga, Bundesliga, Serie A, and Ligue 1), this study analyzed 120 player-season records spanning the 2025/26 and 2026/27 campaigns.
Across 118 active player-seasons (excluding two zero-minute injury records), tracked players produced 1,117 actual goals against 1,023.0 expected goals (xG), representing a net finishing overperformance of +94.0 goals. By normalizing output per 90 minutes (G+A per 90) and segmenting players by finishing variance (Goals - xG), this analysis separates sustainable high-volume creators from short-term finishing outliers.

2. Methodology & Data Hygiene

Before modeling, raw scouting exports underwent a four-step cleaning and enrichment pipeline:
1. Deduplication & Standardization: Removed duplicate entries (reducing 122 raw rows to 120 unique player-seasons) and standardized inconsistent text casing and trailing spaces (TRIM, PROPER).
2. Relational Enrichment: Joined club-level attributes (League, Country, and Wage_Tier) via XLOOKUP to enable macro-level league and budget comparisons.
3. Sample Isolation: Flagged zero-minute injury seasons (Jamal Musiala in 2026/27 and Malick Fofana in 2025/26) as "No Data" using IF and IFERROR logic so inactive records would not distort per-90 or finishing averages.
4. Performance Tiering: Classified active player-seasons into three finishing tiers based on xG_Diff (Goals - xG):
	• Top Performer (xG_Diff >= +1.5): Sustained clinical finishing above chance quality.
	• On Target (-1.5 < xG_Diff < +1.5): Expected conversion variance.
	• Underperformer (xG_Diff <= -1.5): Significant underconversion relative to shot quality.

3. Key Analytical Findings


Finding 1: Positive Finishing Skew Among Elite Attackers

• 80% (95 player-seasons) finished within the On Target band, 19% (22) achieved Top Performer status, and only 1% (1) fell into Underperformer.
• Analytical Interpretation: Because the sample tracks 60 premier starters and top-tier attackers rather than average squad players, clinical shot execution skews heavily positive (+94.0 net goals above xG). Elite forwards consistently convert low-probability half-chances that statistical xG models discount.

Finding 2: Volume Leaders vs. Per-90 Efficiency

• Harry Kane led all tracked players across the two-season window in both cumulative output (57 Goal Contributions) and per-90 efficiency (1.35 G+A per 90), followed by Mohamed Salah (53) and Erling Haaland (51).
• Analytical Interpretation: Comparing raw Goal_Contributions alongside G_A_Per_90 prevents availability bias. While high-minute starters dominate cumulative totals, per-90 tracking highlights explosive contributors during partial campaigns (such as early-season 2026/27 fixtures).

Finding 3: Positional Efficiency & Finishing Edge

• Strikers (ST) and Right Wingers (RW) generated the highest average per-90 goal involvement (G_A_Per_90), outpacing central midfielders (CM) and defensive midfielders (CDM).
• Notably, Right Wingers (RW) posted the strongest average positive xG_Diff, driven by high-volume inverted wingers (such as Mohamed Salah, Bukayo Saka, and Lamine Yamal) cutting inside to finish high-value chances.

Finding 4: League Output Concentration

• The Premier League and La Liga accounted for the largest share of cumulative goals and xG, reflecting a higher concentration of "Elite" wage-tier clubs within the tracked cohort.

4. Actionable Scouting & Recruitment Recommendations

1. Prioritize High-xGI, "On Target" Creators for Low-Risk Transfers: Players finishing inside the -1.5 to +1.5 xG_Diff band while maintaining high xGI (xG + xA) per 90 rely on repeatable chance creation rather than hot shooting streaks, minimizing post-transfer regression risk.
2. Target High-xG Underperformers as "Buy-Low" Value Assets: The lone "Underperformer" record—Nicolas Jackson (2025/26: 15 goals from 17.8 xG, -2.80 xG_Diff)—demonstrates strong movement and shot volume (84 shots). Acquiring high-xG underperformers often yields strong upside if finishing efficiency regresses toward the mean.
3. Require Minimum Minute Thresholds in Scouting Filters: Always pair G_A_Per_90 leaderboards with a minimum minutes threshold (e.g., >= 800 minutes) when evaluating early-season 2026/27 data to avoid small-sample distortion.

5. Data Limitations & Next Steps

• Asymmetric Season Windows: The 2025/26 dataset captures a full campaign (2,140–3,120 minutes per regular starter), whereas 2026/27 captures an in-progress season (760–1,080 minutes). Direct year-over-year volume comparisons require per-90 normalization.
• Selection Bias: The cohort focuses on 60 high-profile attacking and midfield players across top European clubs; findings should not be generalized to defensive players or lower-table squads.
• Next Steps (Phase 2 & 3): Migrate this relational model into SQL to run multi-table window functions and build a drill-through Power BI scouting report incorporating shot-conversion rates (Goals / Shots).