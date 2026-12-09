# SQL project: wages, food prices and GDP in the Czech Republic

The SQL project of the ENGETO Data Academy. The goal was to find out how wages in
different industries and the prices of basic food changed in the Czech Republic, and
whether these changes followed the development of GDP. The analysis covers the years
2006 to 2018, the period for which both wage and price data are available.

All scripts are written for PostgreSQL and work with the course database. A more
detailed write-up in Czech, including notes on the source data, is in
[README_cs.md](README_cs.md).

## Data

- `czechia_payroll` with its code lists for industries and value types: average gross
  wages by industry and quarter.
- `czechia_price` and `czechia_price_category`: average prices of food categories.
- `economies`: GDP of individual countries by year.

## Files

| File | What it does |
|------|--------------|
| `Primary_table.sql` | Builds `t_jiri_mach_project_sql_primary_final`. It joins average gross wages per employee by industry and quarter with average food prices for the same quarter, limited to 2006-2018. |
| `Secondary_table.sql` | Builds `t_jiri_mach_project_sql_secondary_final` with the GDP of the Czech Republic for 2006-2018. |
| `Answer_1.sql` | Wage trends by industry, quarter on quarter and year on year. |
| `Answer_2.sql` | Average yearly prices of milk and bread in the first and last year. |
| `Answer_3.sql` | Year-on-year price growth of each food category with basic statistics. |
| `Answer_4.sql` | Comparison of year-on-year growth of food prices and wages. |
| `Answer_5.sql` | The same comparison extended with year-on-year GDP growth. |

Run the two table scripts first, then the answers in any order. Most queries use window
functions (`LAG`) to compare a value with the previous quarter or year, and CTEs (`WITH`)
to split the calculation into steps.

## Results

**1. Do wages grow in all industries over the years, or do they fall in some?**
Wages mostly grew in all industries, but the quarterly patterns differ. In agriculture,
forestry and fishing (A) and in construction (F), wages grew within the year and dropped
between the fourth quarter and the first quarter of the next year. In mining and
quarrying (B) and in water supply and waste management (E), wages rose from Q1 to Q2,
fell from Q2 to Q3 and rose again in Q4. Year on year, wages grew throughout the whole
period in manufacturing (C), transportation and storage (H), health and social care (Q)
and other activities (S), and in agriculture (A) everywhere except 2008-2009.

**2. How many litres of milk and kilograms of bread could you buy in the first and last
comparable period?**
The available data was not enough to answer this question. The source tables would need
more information.

**3. Which food category gets more expensive most slowly?**
Round red tomatoes had the lowest year-on-year price growth, which is also supported by
their low average growth over the period.

**4. Is there a year in which food prices grew more than 10 % faster than wages?**
No. The largest difference was in 2013, when food prices grew by 7.08 % more than wages
(wages fell slightly that year). The largest absolute difference, 9.61 %, was in 2009.

**5. Does GDP affect wages and food prices?**
GDP growth of 5.57 % between 2006 and 2007 came with higher food prices and wages. The
GDP drop of 4.66 % between 2008 and 2009 was reflected more in falling food prices than
in wages, and the GDP growth between 2009 and 2010 more in rising food prices. Between
2016 and 2017 GDP growth went together with a strong rise in both food prices and wages.
