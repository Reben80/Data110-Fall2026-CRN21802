# Week 14 — Student Activities

**DATA 110 · Tableau · December 9, 2026**

Follow the instructor's demonstration. Use these prompts to check your own work. These are practice activities; consult Blackboard for graded submission requirements.

## 1. Connect and inspect

1. Download [happiness.csv](data/happiness.csv).
2. In Tableau, choose **Connect > Text file**, then select the downloaded file.
3. Inspect the columns in the **Data Source** tab. Open **Sheet 1** to make your first chart.
4. Identify the country field and the numerical measures. Check the number of distinct countries rather than assuming the number of rows equals the number of countries.

## 2. Build a Happiness dashboard

1. Put **Country** on Rows and **Happiness Score** on Columns.
2. Open the Happiness Score pill menu and choose **Measure > Average**. Sort countries from highest to lowest score.
3. Keep the bar axis starting at zero. Set the view to **Fit Width** so the country list can scroll. Give the chart a clear title and label the numerical axis **Happiness Score**.
4. Add Happiness Score to Label. Format it to two decimal places; check that you have only the intended measure on Label.
5. In separate worksheets, explore **Log GDP per capita** versus **Happiness Score**, and **Social support** versus **Happiness Score**. Use Average for the numerical measures and put Country on Detail so countries remain separate marks. Check for missing values.
6. Build a country map. Check that Country has the appropriate geographic role and inspect any unknown locations.
7. Create a dashboard that combines the main views. Configure the map as a filter and test selecting one country, selecting two countries, and clearing the selection. On a Mac, try holding Command when selecting multiple marks; on Windows, try Ctrl.
8. Add a histogram of Happiness Score in a separate worksheet. Try different bin widths and describe how the appearance changes.
9. Build a separate filled map colored by Happiness Score. Explain what its color legend represents.

Reflection: Write one comparison supported by the dashboard and one limitation. Explain why changing a bar axis to start above zero could exaggerate a difference.

## 3. Explore Penguins in new ways

Connect to [penguins.csv](data/penguins.csv) as a separate data source or start a new workbook. One row represents one observed penguin.

### Composition

- Create a pie chart of species counts. Use species on Color, Count on Angle, and add percentage labels. State which whole the percentages describe.
- Create 100% stacked bars of sex within species. Exclude missing/NA sex values. Compute percentages across sex within each species, and verify that every species bar totals 100%.
- Use [species_island_counts.csv](data/species_island_counts.csv) for a heatmap. Put island on Columns, species on Rows, choose Square marks, and put Sum of Observed penguins on Color and Label. Explain the zero cells.

### Distributions

- Make box plots of body_mass_g by species. Keep individual observations separate by turning off **Analysis > Aggregate Measures** before choosing a box plot. Exclude missing body mass. Explain the median, middle 50%, and potential outliers.
- Connect to [body_mass_pyramid.csv](data/body_mass_pyramid.csv). Put **Body mass bin (g)** on Rows as a continuous dimension, **SUM(Signed count)** on Columns, and sex on Color. Use bars, with a 250 g size and alignment to the lower bin boundary. Put **SUM(Penguin count)** on Label. Set a symmetric horizontal range around zero. Explain why negative plotting values do not mean negative penguin counts.
- Connect to [body_mass_KDE.csv](data/body_mass_KDE.csv). Put **Body mass (kg)** on Columns as a **continuous dimension**, **AVG(Density per kg)** on Rows, and species on Color. Choose Line marks. Keep mass values in ascending order. Label the vertical axis **Probability density (per kg)**.

The KDE curves are already computed. Each species curve has area approximately 1, using a common bandwidth of 0.20 kg. Curve height is not sample size, and filtering these prepared rows does not recalculate the density from raw penguins.

Reflection: Compare the box plot, pyramid, and KDE. Which shows center and spread most compactly? Which makes binning visible? Which makes smoothing visible? Identify the denominator and units for each.

## 4. Check and save

- Give each chart a title that states its comparison.
- Keep units, legends, and sample sizes clear.
- Distinguish Count, Sum, Average, percentage, and density.
- Test dashboard filtering and clearing the selection.
- Save as a packaged workbook (`.twbx`) and reopen it.
- Check Blackboard for submission instructions.
