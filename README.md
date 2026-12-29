
# IPL Cricket Data Analysis | Tableau Project

## 1. Project Overview

The Indian Premier League (IPL) is one of the most popular cricket tournaments in the world. Every season generates a large amount of data about matches, teams, players, toss decisions, venues, and match results.

This project analyzes historical IPL data to understand team performance, player performance, match outcomes, toss decisions, and home-versus-away performance.

Using Microsoft Excel datasets and Tableau, the data is presented through visualizations and interactive dashboards to make cricket performance trends easier to understand.

## 2. Business Objective

The main objective of this project is to analyze IPL match and player data to identify important performance trends and understand what happened across different teams, players, and match conditions.

The analysis focuses on answering questions such as:

- Which cities have hosted the highest number of IPL matches?
- Which teams have won the most matches?
- Which players have received the most Player of the Match awards for Mumbai Indians?
- What is the maximum winning performance of Mumbai Indians?
- Who are the top three players based on strike rate?
- Who are the top three players based on balls faced?
- What toss decisions are associated with Mumbai Indians' match wins?
- How does Mumbai Indians perform at its home stadium?
- How do teams perform in home matches compared with away matches?

## 3. Why Are We Doing This Analysis?

The purpose of this analysis is to convert historical IPL data into meaningful information.

It helps us:

- Understand team strengths and weaknesses.
- Compare player performance.
- Identify teams with better match-winning records.
- Understand the relationship between toss decisions and match results.
- Compare home and away team performance.
- Identify important patterns across IPL matches.

The findings can help cricket fans, analysts, and sports management professionals understand historical IPL performance more easily.

## 4. Dataset Description

The project uses an IPL dataset containing match information, batsman performance, team information, and home-and-away performance.

The Excel workbook contains four worksheets:

| Dataset / Sheet | Records | Columns | Purpose |
|---|---:|---:|---|
| matches | 756 | 18 | Match-level information and results |
| most_runs_average_strikerate | 516 | 5 | Batsman performance statistics |
| teams | 15 | 1 | List of IPL teams |
| teamwise_home_and_away | 14 | 7 | Team performance at home and away |

**Dataset coverage:** The match records cover IPL seasons from 2008 to 2019.

The match dates range from April 2008 to May 2019.

## 5. Data Dictionary (Metadata)

This section explains what each column means in simple language.

### A. Matches Dataset

This dataset contains information about individual IPL matches.

| Column Name | Description |
|---|---|
| id | Unique identification number for each match |
| Season | IPL season in which the match was played |
| city | City where the match was played |
| date | Date of the match |
| team1 | First team participating in the match |
| team2 | Second team participating in the match |
| toss_winner | Team that won the toss |
| toss_decision | Decision taken after winning the toss, such as batting or fielding |
| result | Type of match result |
| dl_applied | Indicates whether the Duckworth-Lewis method was applied |
| winner | Team that won the match |
| win_by_runs | Number of runs by which the winning team won |
| win_by_wickets | Number of wickets by which the winning team won |
| player_of_match | Player selected as Player of the Match |
| venue | Stadium where the match was played |
| umpire1 | First umpire |
| umpire2 | Second umpire |
| umpire3 | Third umpire, where recorded |

### B. Most Runs, Average and Strike Rate Dataset

This dataset contains batsman performance statistics.

| Column Name | Description |
|---|---|
| batsman | Name or short name of the batsman |
| total_runs | Total runs scored by the batsman |
| out | Number of times the batsman was dismissed |
| numberofballs | Total number of balls faced |
| average | Batting average recorded in the dataset |

### C. Teams Dataset

This dataset contains the names of IPL teams.

| Column Name | Description |
|---|---|
| team | Name of the IPL team |

### D. Teamwise Home and Away Dataset

This dataset compares the performance of teams in home and away matches.

| Column Name | Description |
|---|---|
| team | Name of the IPL team |
| home_wins | Number of matches won at home |
| away_wins | Number of matches won away from home |
| home_matches | Total home matches played |
| away_matches | Total away matches played |
| home_win_percentage | Percentage of home matches won |
| away_win_percentage | Percentage of away matches won |

## 6. Key Analysis Performed

The project focuses on the following analysis areas:

### A. Match Analysis by City

**Business question:** Which cities have hosted the highest number of IPL matches?

- Compared the number of matches played in different cities.
- Identified cities with a higher number of hosted matches.
- Used match counts to understand the distribution of IPL matches across locations.

### B. Team Winning Analysis

**Business question:** Which teams have won the most matches?

- Compared match wins across IPL teams.
- Identified teams with higher winning records.
- Used match results to understand team performance.

### C. Mumbai Indians – Player of the Match Analysis

**Business question:** Which players have received the most Player of the Match awards for Mumbai Indians?

- Examined Player of the Match records.
- Compared player awards associated with Mumbai Indians' wins.
- Identified players with more match-winning recognitions.

### D. Mumbai Indians – Winning Margin Analysis

**Business question:** What is the maximum winning performance of Mumbai Indians?

- Analyzed winning margins.
- Examined wins by runs and wickets.
- Used the match results to understand winning performance.

### E. Top 3 Players by Strike Rate

**Business question:** Which three players have the highest strike rate?

- Compared batsman runs and balls faced.
- Used strike rate to understand scoring speed.
- Identified the top three players based on the analysis.

Strike rate helps explain how quickly a batsman scores runs.

### F. Top 3 Players by Balls Faced

**Business question:** Which three players have faced the highest number of balls?

- Compared the number of balls faced by batsmen.
- Identified players with higher ball-facing records.
- Used this information to understand batting participation.

### G. Toss Decision and Mumbai Indians Wins

**Business question:** What toss decisions are associated with Mumbai Indians' match wins?

- Examined toss-winning teams and their decisions.
- Compared batting and fielding decisions.
- Analyzed the relationship between toss decisions and Mumbai Indians' match wins.

### H. Mumbai Indians Home Stadium Analysis

**Business question:** How has Mumbai Indians performed at its home stadium?

- Examined Mumbai Indians' match results at its home venue.
- Analyzed winning performance at the stadium.
- Used the results to understand home-ground performance.

### I. Teamwise Home and Away Performance

**Business question:** Do teams perform differently in home and away matches?

- Compared home wins and away wins.
- Examined home and away matches played.
- Compared home and away winning percentages.
- Identified differences in team performance across locations.

## 7. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Storing and reviewing the datasets |
| Tableau | Data visualization and dashboard development |
| Tableau Calculated Field | Creating a strike-rate calculation |
| Tableau Charts | Presenting match and player performance |
| Tableau Dashboards | Combining multiple visualizations |
| Tableau Story | Organizing the analysis into a story format |

## 8. Important Calculation

### Strike Rate

Strike rate measures how many runs a batsman scores per 100 balls faced.

The calculation used in Tableau:

`SUM([total_runs]) / SUM([numberofballs]) * 100`

A higher strike rate generally indicates faster scoring.

## 9. Dashboard Development

The analysis was organized into two Tableau dashboards and one Tableau story.

### Dashboard 1 – IPL Performance Analysis

The project includes visualizations related to:

- Number of IPL matches by city.
- Team winning performance.
- Mumbai Indians Player of the Match analysis.
- Mumbai Indians winning margin.

### Dashboard 2 – Player and Team Analysis

The project includes visualizations related to:

- Top three players by strike rate.
- Top three players by balls faced.
- Toss decision analysis for Mumbai Indians' wins.
- Mumbai Indians' home-stadium performance.

### Tableau Story

A Tableau story is also included to present the analysis in an organized sequence.

## 10. Key Findings and Business Insights

The analysis helps identify:

- Cities with a higher number of IPL matches.
- Teams with stronger historical winning records.
- Players with notable batting and match performance.
- Differences between batting and fielding toss decisions.
- Mumbai Indians' historical home-stadium performance.
- Differences between home and away winning percentages.

The exact findings should be interpreted from the visualizations and figures displayed in the Tableau dashboards.

## 11. Project Workflow

The project was completed through the following steps:

1. Collected and reviewed the IPL datasets.
2. Identified the purpose of each dataset.
3. Reviewed match, team, and player information.
4. Connected the datasets to Tableau.
5. Created visualizations for different business questions.
6. Created a calculated field for strike rate.
7. Compared team and player performance.
8. Developed two interactive dashboards.
9. Created a Tableau story to organize the analysis.
10. Reviewed the visualizations to understand IPL performance trends.

## 12. Project Files

| File Name | Description |
|---|---|
| IPL Dataset.xlsx | Contains the four IPL datasets |
| IPL Project.twb | Tableau workbook containing worksheets, dashboards, and story |

## 13. Limitations

- The match dataset covers IPL seasons from 2008 to 2019, so it does not represent more recent seasons.
- Some fields contain missing values, including third umpire information.
- Historical performance does not guarantee future team or player performance.
- Toss decisions and match wins may be related, but this analysis alone does not prove that toss decisions cause a team to win.

## 14. Conclusion

This project demonstrates how historical IPL data can be used to understand cricket performance through data analysis and visualization.

By analyzing matches, teams, batsmen, toss decisions, and home-and-away records, the project converts raw cricket data into meaningful insights.

Tableau dashboards make the analysis easier to explore and understand, helping users compare team performance, identify player trends, and learn more about IPL match outcomes.

---

**Project Name:** IPL Cricket Data Analysis

**Project Type:** Sports Analytics

**Tools Used:** Microsoft Excel, Tableau

**Dataset Coverage:** IPL 2008–2019
