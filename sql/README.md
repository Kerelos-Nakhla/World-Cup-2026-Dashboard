# SQL practice: World-Cup-2026-Dashboard

Status: **not written yet.** This folder holds the SQL side of the project: one query per question below, run against the same schema the Power BI report uses.

## Checklist

- [ ] **Q1.** For each stadium, rank matches by attendance and return the top 3 per stadium with each match's share of stadium capacity (`ROW_NUMBER` over `fact_matches` and `dim_stadiums`).
- [ ] **Q2.** Goals per match by stage with a running total and cumulative share of all goals as the tournament progresses (`SUM ... OVER` with `dim_stage.sort_order`).
- [ ] **Q3.** Reconcile `fact_group_standings` against `fact_match_teams`: recompute wins, draws, losses, goals for and against per team from match results and compare with the standings table (data-quality check).
- [ ] **Q4.** Referee workload: matches officiated, total and average attendance, and average goals per match for each referee (`RANK()`), then each referee's average goals compared with the tournament average (`AVG ... OVER ()`).
- [ ] **Q5.** Late-match impact: goals scored after the 75th minute per team, and how those matches ended, using `fact_player_goals.goal_minute` joined to `fact_match_teams.result`.

## Where the schema lives

The tables are the workbooks in [`../Data/`](../Data), one table per file. Load them as-is into any SQL engine (DuckDB, SQLite, SQL Server, PostgreSQL) so the questions can be answered without reshaping anything.

| Table | Columns |
| :--- | :--- |
| `dim_group` | `group_key`, `group` |
| `dim_players` | `players_key`, `player_name`, `nationality`, `player_url_pic` |
| `dim_refereees` | `referee_key`, `referee_name`, `referee_nationality`, `referee_url_pic` |
| `dim_stadiums` | `stadium_key`, `country`, `city`, `stadium_name`, `capacity`, `stadium_url_pic` |
| `dim_stage` | `stage_key`, `stage`, `stage_type`, `sort_order` |
| `dim_teams` | `team_key`, `team_name`, `continent`, `team_url_pic` |
| `fact_group_standings` | `team_key`, `group_key`, `position`, `pld`, `w`, `d`, `l`, `gf`, `ga`, `gd`, `pts`, `qualification` |
| `fact_match_teams` | `match_key`, `team_key`, `side`, `goals_for`, `goals_against`, `goal_difference`, `result` |
| `fact_matches` | `match_key`, `group_key`, `referee_key`, `stadium_key`, `stage_key`, `team_1_key`, `team_2_key`, `team_1_goals`, `team_2_goals`, `attendance`, `match_date`, `match_kickoff_time` |
| `fact_player_discipline` | `players_key`, `number_yellow_cards`, `number_red_cards` |
| `fact_player_goals` | `match_key`, `team_key`, `players_key`, `goal_minute`, `goal_type` |

## Conventions for the queries

- One query per question, numbered to match this checklist.
- Each query starts with a comment naming the question and what the result should show.
- Join the fact tables to the dimensions on their `*_key` columns; do not hard-code dimension values.
- Include at least one query that checks data quality (a fact row with no matching dimension row), not only reporting queries.
