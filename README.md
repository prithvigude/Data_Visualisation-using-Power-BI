# US City Populations in Power BI

A small practice project that uses Python to reshape census-style data and Power BI to explore it. It shows the largest US cities by population for each decade from 1790 to 1990.

## What it does

1. **Reshape:** the source file has one row per city and one column per decade. `Student_Prithvi.py` turns it into one row per city and decade.
2. **Rank:** the script sorts the cities by population within each decade and gives each one a rank.
3. **Visualize:** the Power BI report plots the cities on a scatter chart, with a slicer to choose which ranks to show. It also adds a Workforce measure.

## Files

| File | What it is |
|---|---|
| `Largest_Cities.csv` | Source data, one column per decade |
| `Student_Prithvi.py` | Python script that reshapes and ranks the data |
| `FinalList.csv` | Output of the script, loaded into Power BI |
| `Student_Prithvi.pbix` | Power BI report |
| `Student_Prithvi.mp4` | Video that goes with the project |
| `Data Visualization using PowerBI Desktop.docx` | Screenshots of each step |

To run the script, change the two file paths in it to match your computer.

**Tools:** Python, Power BI Desktop, DAX

For recent work, see my [portfolio](https://prithvigude.github.io/portfolio/).
