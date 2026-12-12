# uk_travel_analysis
# UK Young Adult Travel Analysis

A Python project looking at how young UK men and women (ages 16-34) travel abroad, using ONS Travelpac 2023 data.

Used Python (pandas, matplotlib, openpyxl) in Jupyter.

## What I found

**Top destinations**
Spain is easily #1 with about 4.4m visits (2.27m women, 2.13m men), nearly double France (~2.35m). Women travel a bit more to Spain, France, Italy (883k vs 751k), Greece and Poland, while men lead for the Netherlands (639k vs 468k) and Ireland (553k vs 472k).

![Top 10 Destinations](top10_destinations.png)

**Spend per trip**
Men spend around £100 more per trip in both age groups:
- 16-24: £698 vs £589 (12.1 vs 11.4 nights)
- 25-34: £823 vs £718 (9.6 vs 10.4 nights)

**Package vs independent**
Pretty much the same split for both - 77.3% of women's trips and 77.6% of men's are independent, and around 22.5% are package holidays.

![Package vs Independent](package_vs_independent.png)

## Files
- `travel_python_project.ipynb` - notebook with the code and charts
- `top10_destinations.png`
- `package_vs_independent.png`

Data from ONS Travelpac 2023.
