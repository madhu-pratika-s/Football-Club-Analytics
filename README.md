## Global Football Analytics Dashboard (Power BI)

## 📌 Project Overview
This Power BI capstone project transforms fragmented global football records into an interactive, three-page business intelligence dashboard. Using a structured **12-table Star Schema**, the dashboard connects player profiles, matchday lineups, transfer histories, club squads, stadium venues, and national team rosters to deliver end-to-end insights into player valuations, tactical outcomes, and global talent production.

* **Dataset Source:** Kaggle (https://www.kaggle.com/datasets/davidcariboo/player-scores)
* **Tools Used:** Microsoft Power BI (Power Query, Data Modeling, DAX), Microsoft Excel
* **Scale:** 12 Relational Tables | 50,225 Players | 1,766 Clubs | 89K+ Matches | Multiple Seasons (1993–2025)

---

## 🎯 Problem Statement & Objectives
**Problem Statement:**
In global football, fixture, club-performance, lineup, player, valuation, and transfer records are stored across separate entities, making it difficult to evaluate how squad profiles, lineup roles, and transfer activity translate into match outcomes and market worth.

**Objectives:**
* Unify 12 siloed football datasets into a single Star Schema data model.
* Evaluate how squad depth, home advantage, and tactics impact matchday outcomes.
* Track how playing positions, roles, and minutes influence market valuations and transfer fees.
* Benchmark clubs, nations, and confederations globally across multiple seasons.

---

## 🏗️ Data Architecture (Star Schema)
The model uses **Many-to-one (`*:1`)** relationships with **Single** cross-filter direction and **Active** status flowing from Dimension tables (`1`) to Fact tables (`*`).

### Dimension Tables (Descriptive & Filtering)
* **`players`** – Player attributes (name, position, preferred foot, age, nationality)
* **`clubs`** – Club profiles (name, squad size, foreign player %, stadium name, capacity)
* **`competitions`** – League/cup metadata (name, type, country)
* **`countries`** – Nation reference (country name, code, confederation/region)
* **`games`** – Match context (date, season, round, attendance, venue)

### Fact Tables (Events, Metrics & Transactions)
* **`appearances`** – Player-per-match performance (minutes, goals, assists, cards)
* **`game_lineups`** – Starting XI vs. substitute entries and captain status
* **`game_events`** – Granular in-match events (goals, cards, substitutions)
* **`club_games`** – Club-level match results and goals per fixture
* **`player_valuations`** – Historical market value snapshots (€)
* **`transfers`** – Player transfer records and transfer fees (€)

*(Reference table: `national_teams`)*

---

## 🧹 Data Cleaning & Preparation (Power Query)
**Common Rules Applied Across All Tables:**
* Standardized text fields using **Trim**, **Clean**, and **Capitalize Each Word**.
* Replaced missing/null text values with `"Unknown"`.
* Imputed numeric missing values using **Mean (Average)** or **Median** for continuous values.
* Turned off default summarization on ID columns (`player_id`, `club_id`, `game_id`, `country_id`).

**Sheet-Specific Cleaning:**
* **`game_lineups`:** Verified data types and standardized date formats (`YYYY-MM-DD`).
* **`games`:** Removed redundant home/away club, URL, and aggregate columns; fixed data types and nulls.
* **`national_teams`:** Removed URL, text/image, and `coach_name`; imputed missing `foreigners_percentage` with Median.
* **`player_valuations`:** Formatted dates; replaced empty text with `"Unknown"` and continuous numeric nulls with Average/Median.
* **`game_events`:** Removed `description`, `player_in_id`, and `assist_id`.
* **`clubs`:** Removed `filename`, URL, and total market value columns.
* **`competitions`:** Removed URL column and replaced unknown entries.
* **`countries`:** Removed URL column and capitalized text fields.

---

## 📊 Dashboard Pages & Key Insights

### Page 1: Inside the Squad (Player Lineups, Valuations & Transfers)
* **KPIs:** 50K Total Players | 13K Team Captains | 175K Total Transfers | €1,29,593.37M Cumulative Transfer Spend | €1.51M Avg Market Value
* **Slicers:** Type (`Starting_Lineup` / `Substitutes`), Transfer Year, Position
* **Visuals & Insights:**
  * *Squad Depth vs. Market Value:* Defenders make up the largest pool (~16K), while Attackers command the highest average valuation (~€1.8M).
  * *Valuations & Transfer Waves Over Time:* Transfer spending grew steadily after 2005 and surged sharply post-2015, peaking in 2024–2025.
  * *Top Players by Peak Value & Transfer Fees:* Erling Haaland, Lamine Yamal, and Kylian Mbappé lead valuations (~€180M–€200M).
  * *Squad Split by Preferred Foot & Lineup Status:* Starting lineup share stays balanced (~55%–58%) across right-, left-, and both-footed players.

### Page 2: Matchday Edge (Club Squads, Tactics & Stadium Venues)
* **KPIs:** 89K Total Matches | 19M Total Stadium Capacity | 39.15% Overall Win Rate | 796 Total Clubs | 40.06% Avg Foreign Player %
* **Slicers:** Competition Type, Club Name, Season
* **Visuals & Insights:**
  * *Average Goals by Venue:* Clear home-field advantage — Home teams average **1.60 goals/match (54.59%)** vs. **1.33 goals (45.41%)** Away.
  * *Match Volume & Attendance by Competition:* Domestic Leagues drive match volume (~63K), while International Cups draw the largest average crowds (~35K–45K).
  * *Average Match Attendance by Season:* Averages **17.56K spectators** per game across seasons.
  * *Top 10 Clubs:* Real Madrid, Bayern Munich, FC Barcelona, Liverpool FC, and Manchester City lead in stadium capacity, lineup depth, and goals.

### Page 3: Global Football Atlas (Nations & Confederations)
* **KPIs:** 124 National Teams | 26.87 Avg Squad Age | 79.67 Avg FIFA Ranking | €15,844.44M Total National Team Value | 50K Combined Players
* **Slicers:** Citizenship, Confederation, Position
* **Visuals & Insights:**
  * *Players & Clubs by Region:* Europe leads global football infrastructure (20K+ players), followed by Asia, the Americas, and Africa.
  * *Top 10 Nations by Talent Value:* England, Brazil, and France lead (~€5B each), ahead of Spain, Germany, and Argentina.
  * *Top 10 Nationalities by Transfer Fees (Treemap):* Brazil, France, and Spain are the top transfer-fee exporting nations.
  * *Top 10 Nations by Goals & Assists:* Spain ranks #1 in combined attacking output, followed by Brazil, France, and the Netherlands.

---

## 👥 Target Audience
* **Scouting & Recruitment Teams** – Comparing player valuations, fees, and roles.
* **Coaches & Performance Analysts** – Evaluating home advantage, squad depth, and lineup splits.
* **Club Management & Commercial Teams** – Tracking stadium capacity and crowd engagement.
* **Sports Analysts & Enthusiasts** – Exploring global football talent pipelines.

---

## 🚀 How to Use
1. Download the `.pbix` file and open it in **Microsoft Power BI Desktop**.
2. Refresh the data connections if pointing to local CSV/Excel files.
3. Navigate between the three report tabs (**Inside the Squad**, **Matchday Edge**, **Global Football Atlas**).
4. Use the top slicers on each page to dynamically cross-filter KPIs, charts, and drill-down tables.

---

## 📌 Conclusion
This project demonstrates how relational data modeling, systematic Power Query cleaning, and interactive DAX-powered visuals turn fragmented football data into actionable intelligence for player scouting, tactical evaluation, and global talent benchmarking.
