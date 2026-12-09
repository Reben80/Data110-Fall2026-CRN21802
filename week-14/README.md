# Week 14 — Dec 9: Tableau Dashboards

**DATA 110: Data Visualization and Communication · Fall 2026 · CRN 21802**

This week we use Tableau to connect charts around a clear question, explore data through interaction, and communicate a supported comparison.

## Before class

1. Follow the [Tableau installation instructions](tableau-installation.md). Use **Tableau Desktop Public Edition** for the class activities.
2. Download [happiness.csv](data/happiness.csv) and [penguins.csv](data/penguins.csv).
3. Open Tableau. Under **Connect**, choose **Text file** and select the CSV. Open **Sheet 1** to begin building a chart. The **Data Source** tab shows the underlying table; a worksheet is where you create a visualization.

To download a CSV from GitHub, open its link and choose **Download raw file**. Save the actual `.csv` file, rather than the GitHub webpage.

## Learning goals

- Distinguish dimensions, measures, and aggregations such as Sum, Average, and Count.
- Choose charts that match a question about comparison, relationships, composition, or distributions.
- Combine views into a dashboard and test a shared filter.
- Use readable titles, labels, colors, and appropriate axis ranges.
- Explain missing values, denominators, and the difference between counts, proportions, and density.

## Activity 1: Happiness dashboard

**Question:** How does happiness vary across countries, and how is it related to income and social support?

Use [happiness.csv](data/happiness.csv). Follow the class demonstration to build a country bar chart, scatter plots, and a map. Combine the main views into a dashboard and test selecting and clearing countries. Explore a histogram and a separate filled map as additional worksheets.

Start the country bar axis at zero. Use **Average** for Happiness Score when comparing mean scores. Check the level of detail before interpreting an aggregation.

## Activity 2: Penguins composition and distributions

**Question:** How do penguin groups differ in composition and body-mass distributions?

Use [penguins.csv](data/penguins.csv). Explore pie charts, box plots, 100% stacked bars, a categorical heatmap, a mirrored histogram (pyramid), and KDE curves. Keep these as separate worksheets while learning each chart type.

The original file contains 344 observations. Two lack body mass, and eleven lack sex. Identify which records each chart includes and disclose its denominator.

Prepared files for selected exercises:

- [species_island_counts.csv](data/species_island_counts.csv): counts for all nine species-island combinations, including zero cells.
- [body_mass_pyramid.csv](data/body_mass_pyramid.csv): counts by sex and 250 g body-mass interval; negative plotting counts place males on the left.
- [body_mass_KDE.csv](data/body_mass_KDE.csv): precomputed Gaussian density curves by species, with a common bandwidth of 0.20 kg. These rows are curve locations, not additional penguins. Filtering the prepared curves does not recompute the KDE from the original records.

## Practice and discussion

See the [student activity sheet](student-activities.md) for the class workflow and reflection questions.

- A dashboard should answer a clear question for a particular audience.
- Selecting a country should affect the intended views, and clearing the selection should restore the full view.
- A zero cell describes this sample; it does not prove that a species is absent from an island.
- Density is not a count. Compare distribution shape while keeping sample sizes visible.

## Save your work

Save a **Tableau Packaged Workbook (`.twbx`)** so its data travels with it. Reopen the saved file to confirm the charts and interactions work. Check Blackboard for any official submission instructions and deadlines.

Work published to Tableau Public is publicly accessible. Use the supplied class practice datasets.

## Final project

Use the dashboard and communication ideas in your [final project](../final-project/). Presentations are in Week 15. Consult Blackboard for the official project requirements.

---

*See the main [README.md](../README.md) for the full course schedule.*
