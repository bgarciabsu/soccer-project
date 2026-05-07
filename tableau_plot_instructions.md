# Tableau Plot Material: Soccer Analytics Project

## Dataset to Use

Use the file:

`soccer_match_data.csv`

This dataset contains original match data for a fictional soccer team called Falcons FC. It includes match location, result, goals, shots, possession, corners, yellow cards, goal difference, and points.

---

## Tableau Plot 1: Match Results Breakdown

### Chart Type
Bar chart

### Columns and Rows
- Drag `Result` to Columns.
- Drag `Match` to Rows.
- Change the aggregation to `COUNT(Match)`.

### Steps
1. Open Tableau.
2. Connect to `soccer_match_data.csv`.
3. Drag `Result` to Columns.
4. Drag `Match` to Rows.
5. Make sure the measure is counting matches.
6. Rename the sheet: `Match Results Breakdown`.
7. Add the title: `Falcons FC Match Results`.

### One-Paragraph Narrative
This chart shows how many wins, draws, and losses Falcons FC had in the dataset. The chart is useful because it gives a quick summary of the team's performance across all recorded matches. A larger number of wins shows strong results, while a larger number of losses may suggest problems with consistency, defense, or scoring. This visualization helps turn match results into a simple comparison that is easy to understand.

---

## Tableau Plot 2: Goals For vs Goals Against

### Chart Type
Line chart

### Columns and Rows
- Drag `Match` to Columns.
- Drag `Goals For` to Rows.
- Drag `Goals Against` to Rows or use Measure Values.
- Show both goal measures on the same chart.

### Steps
1. Open a new worksheet.
2. Drag `Match` to Columns.
3. Drag `Goals For` to Rows.
4. Drag `Goals Against` to the same view.
5. Change the marks type to Line.
6. Rename the sheet: `Goals For vs Goals Against`.
7. Add the title: `Goals For vs Goals Against by Match`.

### One-Paragraph Narrative
This line chart compares the number of goals Falcons FC scored with the number of goals the team allowed in each match. It helps show the relationship between attacking performance and defensive performance. When goals for are higher than goals against, the team usually earned a positive result. When goals against are higher, the team likely lost or struggled defensively. This chart is helpful because it shows performance changes from match to match instead of only showing totals.

---

## Tableau Plot 3: Points by Match

### Chart Type
Line chart or bar chart

### Columns and Rows
- Drag `Match` to Columns.
- Drag `Points` to Rows.

### Steps
1. Open a new worksheet.
2. Drag `Match` to Columns.
3. Drag `Points` to Rows.
4. Choose either a bar chart or line chart.
5. Rename the sheet: `Points by Match`.
6. Add the title: `Points Earned by Match`.

### One-Paragraph Narrative
This chart shows how many points Falcons FC earned in each match. In soccer, a win is worth 3 points, a draw is worth 1 point, and a loss is worth 0 points. This visualization helps show whether the team was consistent throughout the dataset. A team that regularly earns points is usually more reliable and competitive. This chart can also show where the team had strong or weak stretches during the season.

---

## Suggested Dashboard Title

`Falcons FC Soccer Analytics Dashboard`

## Suggested Dashboard Description

This dashboard analyzes Falcons FC's match performance using goals, results, shots, possession, and points. The dashboard helps identify performance trends, offensive strength, defensive issues, and overall consistency across the season.