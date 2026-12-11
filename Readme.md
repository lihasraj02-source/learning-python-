# IPL 2022 Exploratory Data Analysis & Visualization

An exploratory data analysis (EDA) and data visualization project built using Python to analyze match statistics, team performances, toss decisions, and player highlights from the **2022 Indian Premier League (IPL)** season. 

This project was created as a hands-on exercise to practice data manipulation and statistical plotting using **Pandas**, **Matplotlib**, and **Seaborn**.

---

## 📊 Dataset Overview

The analysis uses the `IPL.csv` dataset, which covers all **74 matches** of the IPL 2022 season across **20 features**, including[cite: 1]:
* **Match Details:** `match_id`, `date`, `venue`, `stage` (Group, Playoff, Final)
* **Team & Toss Info:** `team1`, `team2`, `toss_winner`, `toss_decision`
* **Innings & Results:** `first_ings_score`, `first_ings_wkts`, `second_ings_score`, `second_ings_wkts`, `match_winner`, `won_by`, `margin`
* **Individual Performances:** `player_of_the_match`, `top_scorer`, `highscore`, `best_bowling`, `best_bowling_figure`[cite: 1]

---

## 🔍 Key Analyses & Visualizations

The Jupyter Notebook explores six core questions through summary statistics and bar/count plots[cite: 1]:

1. **Most Successful Teams (`match_winner`)**
   * Visualizes total match wins per franchise using a horizontal bar chart.
   * **Top Performer:** Gujarat led the season with **12 wins**, followed by Rajasthan (**10 wins**), and Bangalore & Lucknow (**9 wins** each)[cite: 1].

2. **Toss Decision Trends (`toss_decision`)**
   * Compares captains' choices after winning the toss.
   * **Insight:** Teams overwhelmingly preferred chasing, opting to **Field in 59 matches** (~80%) versus **Bat in 15 matches**[cite: 1].

3. **Match Victory Methods (`won_by`)**
   * Examines whether matches were won more frequently by defending a target (`Runs`) or chasing (`Wickets`) using a Seaborn count plot[cite: 1].

4. **Top Player of the Match Winners (`player_of_the_match`)**
   * Highlights the top 10 most impactful players across the tournament.
   * **Leaders:** **Kuldeep Yadav** topped the chart with **4 awards**, followed by **Jos Buttler** with **3 awards**[cite: 1].

5. **Venue Distribution (`venue`)**
   * Analyzes match hosting frequency across stadiums.
   * **Insight:** Due to the bio-bubble format in Maharashtra, **Wankhede Stadium (21)**, **Dr DY Patil Sports Academy (20)**, **Brabourne Stadium (16)**, and **MCA Stadium, Pune (13)** hosted the bulk of the matches, while Kolkata and Ahmedabad hosted 2 playoff/final games each[cite: 1].

6. **Top Bowling Performances (`best_bowling`)**
   * Ranks the top 10 bowlers with the most "best bowling figure" appearances in a match.
   * **Leaders:** **Yuzvendra Chahal** led with **5 appearances**, followed by **Rashid Khan** with **4**[cite: 1].

7. **Winning Margins (`margin`)**
   * Displays the top 10 most common victory margins (in runs or wickets), with **5-wicket/run margins (10 times)** and **7-wicket/run margins (9 times)** occurring most frequently[cite: 1].

---

## 🛠️ Tech Stack

* **Python 3**
* **Pandas & NumPy** – Data loading, aggregation, and value-count frequency analysis
* **Seaborn & Matplotlib** – Statistical data visualization (`barplot`, `countplot`, custom color palettes)
* **Jupyter Notebook** – Interactive development environment[cite: 1]

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
