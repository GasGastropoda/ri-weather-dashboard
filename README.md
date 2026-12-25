# How Rhode Island's Weather is Changing

This is an Excel dashboard built from NOAA data that answers three questions:
- is our state getting warmer?
- what were our biggest snow storms?
- are our summers getting hotter?

![Rhode Island has warmed about 4F since 1895](charts/01_statewide_warming.png)

## Key Findings
- RI has warmed about 4F since 1895. The statewide trendline rises from about 47F to 51F, and 2012 was the warmest year on record, measured at 52.9F.
- The biggest single snow day at T.F. Green Airport was 16.4in on January 23rd, 2005.
- Providence averaged 13 days of 90F heat a year between 2010 and 2021, which is up from 11 between 1998 and 2009. Although the increase is modest, the swings between each year are large.

## Data
| DATASET | SOURCE | COVERAGE |
| --- | --- | --- |
| Statewide annual average temperature | NOAA via [datahub.io/core/us-temperature](https://datahub.io/core/us-temperature) (`states-annual.csv`) | 1998~2021 |
|Daily summaries, Providence T.F. Green Airport (Station `USW00014765`) | NOAA Climate Data Online, Custom GHCN-Daily CSV, standard units | June 17th, 1998~June 13th, 2021 |

I tried to request data for 1895 through 2025, but the data set returned June 1998 through June 2021.

## Project files
| FOLDER | WHAT TO EXPECT |
| --- | --- |
| `charts/` | three finished charts |
| `progress/` | earlier versions of each chart, showcasing improvement |
| `workbooks/` | Excel workbooks with tables, formulas, pivot table, and charts |
| `data/` | the raw NOAA files |

## Tools
- Microsoft Excel: tables, formulas (`YEAR`, `IF`, `MAX`, `INDEX`/`MATCH`, `AVERAGE`), sorting, pivot tables, line, bar, column charts, trendlines.

## How I built it

### Chart 1: Statewide warming since 1895
1. Downloaded `states-annual.csv`, filtered the state column down to RI, and copied those rows to a new workbook.
2. Built a line chart of year v. average temperature and added a linear trendline.
3. Found the warmest years with formulas in an empty cell:
   - Temperature: `=MAX(D2:D132)`
   - Year: `=INDEX(C2:C132, MATCH(MAX(D2:D132, D2:D132, 0))`
4. Labelled record year, set vertical axis to start at 44F, spaced the labels by 10 years, and styled the trendline in orange to contrast against the blue lines.


### Chart 2: Top 10 snow days
1. Saved the daily CSV as an `.xlsx` (since CSVs can't hold pivot tables). Converted the data to a table using CTRL + T, with the range of `$C$1:$O$8399`.
2. Sorted the SNOW column in descending order. Copied the top 10 dates and totals over to a new sheet.
3. Built a horizontal bar chart, switched the date axis to a text axis, reversed the category order so that the biggest storm is on top, set gap width to 50%, formatted dates as `mmm d, yyyy`, and added data labels.

![Top 10 daily snowfalls at T.F. Green Airport](charts/02_top_snow_days.png)


### Chart 3: Days at or above 90F per year
1. Added a Year Column: `=YEAR([@DATE])`
2. Added a Hot Day flag column: `=IF([@TMAX]>=90,1,0)`
3. Built a pivot table with Years in the rows and the Sum of Hot Day in Values. This shrunk down 8000+ rows into a single row per year
4. Charted it as columns and included a trendline. Then compared the two halves of the period:
   - 1998~2009: `=AVERAGE()` of those 12 years -> about 10.6 days (rounded to 11)
   - 2010~2021: `=AVERAGE()` of those 12 years -> about 13.1 days

![Days at or above 90F per year](charts/03_Avg_hot_days.png)


## How the charts improved
| BEFORE | CHANGES |
| --- | --- |
| [First draft of chart 1](progress/01_chart1_first_draft.png) | long title, crowded year labels, faint trendline |
| [Unreadable record label](progress/02_chart1_unreadable_label.png) | finding added as the title, record label was unreadable with red fill |
| [Orange trendline](progress/03_chart1_orange_trendline.png) | trendline was made orange, removed the fill from the label |
| [Date axis bug in chart 2](progress/04_chart2_date_axis_bug.png) | excel spaced the bars as a timeline. needed to change axis to text |
| [Pivot table](progress/05_chart3_pivot_table.png) | 8000+ rows summarized into one row per year |
| [First version of chart 3](progress/06_chart3_first_version.png) | rounding was corrected, added a degree symbol, changed axis labels |


## Problems encountered and their fixes

| PROBLEM | CAUSE | FIX |
| --- | --- | --- |
| Chart came out wrong and Excel kept crashing | Selected entire columns instead of just the data | Highlight only exact cells with data |
| Table covered empty rows | Selected the whole worksheet before CTRL + T | resized the table to fit the data range |
| Dates appeared as `#####` | Column was too narrow | widened the column |
| Snowstorm bars were thin lines with big gaps | excel treated the dates as a timeline | Changed the axis type to text |
| `#SPILL!` error in the YEAR column | Left out the `@` in `[@DATE]`, so the formula grabbed the whole column | corrected to `=YEAR([@DATE])` |
| Years displayed as dates like 6/27/1905 | new column inherited a date format | changed column format to General |
| Formula stopped partway down the column | formula didn't fill the whole range | double clicked the fill handle |

## Lessons learned
- the title should state the finding. "Rhode Island has warmed around 4F since 1895" says so much more than just "Average temperature, 1895-2025".
- bar charts need to start at zero; line charts don't always have to. A bar's length is its value. Cutting the axis distorts it. A line chart, however, displays change, so zooming in is fine when the axis is properly labeled.
- report modest trends honestly. The rise in hot days may be small, but its variability tells another story.
- check even the small numbers. Rounding 10.6 to 11 matters when the whole finding is a 2 day difference.

## Limitations
- charts 2 and 3 only cover 24 years, which is short for climate trends. Chart 1's 130 year window gives a clearer picture.
- daily snowfall counts each day, so a storm spanning two days appears as two entries.
- daily data starts June 17th, 1998 and ends June 13th, 2021, so both years are partial. 








