# Coffee and Sleep Dashboard

A Tableau workbook on coffee intake, sleep, heart rate and reported health, rebuilt as a single interactive HTML page: how much coffee people drink, what it does to sleep, and what it does not do to the rest.

![Overview page of the report](coffee-sleep-wellness-overview.jpg)

*The dashboard, exported from Tableau.*

## The question

Coffee is blamed for poor sleep, a racing heart and worse health. This file has 9,774 records with intake, caffeine in milligrams, sleep hours and quality, heart rate, BMI, activity, stress and reported health issues, so the question is answerable in numbers: which of those measures actually move with intake, and by how much.

## Try it

`index.html` is an HTML adaptation of the workbook. Same figures, same questions, rebuilt so the filters work without Tableau installed. It is not a published Tableau view: every counter and chart is recalculated in the browser from the same extract, so one filter moves the page.

Filters: gender, country and occupation.

The page uses a navy and green pairing on a light ground, with slate for the negative side of the correlation chart.

## What the numbers say

One unit note first: the file holds 9,774 records across 1,964 people. This page averages over records, so its cards read 238.45 mg of caffeine and 2.51 cups. The original report averages over people and reads 240.72 mg and 2.53 cups. Same data, different denominator.

1. **Sleep falls, a little, and steadily.** Average sleep runs 6.95, 6.82, 6.63, 6.45, 6.29 and 6.13 hours across the six intake bands, a fall of about 49 minutes from the lightest to the heaviest drinkers. The correlation is -0.19.
2. **Stress is the clearest gradient in the file.** The share of records reporting High stress rises with every band, from 5.6% to 18.5%.
3. **Heart rate barely moves.** 69.6 to 72.4 bpm across the whole range, a correlation of 0.06.
4. **BMI and activity do not move at all.** Correlations of -0.01 and 0.005.
5. **Smoking and alcohol tell you nothing about intake.** The spread across the four habit groups is 0.05 cups a day.
6. **The file is mostly healthy and low-stress.** 5,808 of 9,774 records report no health issue, and 6,828 report Low stress, so the worst-off group is thin: 940 High stress and 17 Severe health issues.
7. **Country differences are small.** Spain tops the table at 2.60 cups a day and Belgium sits last at 2.40, which is a spread of a fifth of a cup across twenty countries.

## Data

9,774 records and 16 columns: identifier, age, gender, country, coffee intake in cups, caffeine in milligrams, sleep hours and quality, BMI, heart rate, stress level, physical activity, health issues, occupation, smoking and alcohol.

What this repository publishes is the page and its aggregates. Each row carries an identifier, an age and personal health measures; no individual record is published, and the original workbook stays private.

## Source

The file gives no provenance, no collection method and no licence statement, and its distributions look generated rather than collected. It is presented as a teaching dataset about reading relationships in data, not as a medical study. Nothing on the page is medical advice, and a correlation between two columns is not evidence about a person's body.

## Tools

Tableau Desktop for the workbook: 10 worksheets and a dashboard with a country map, on an embedded extract. The web adaptation is HTML, CSS and vanilla JavaScript, one file with no external requests.

## What I would add next

- A dose-response curve on sleep rather than six bands.
- Stress split by occupation, since the file has both and the two may interact.
- A note on how the data was collected, which is the one thing that would make any of this interpretable.

## Files

- `index.html` the interactive page
- `README.md` this file
- `coffee-sleep-wellness-overview.jpg` the original dashboard page, exported from Tableau
