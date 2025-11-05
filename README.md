# House Prices And Homelessness Dissertation
Undergraduate Dissertation involving the effect of house price changes on the level of homeless in England and the impact of policy.

Created May 2024
Using Excel, Stata and Tableau

#Data
The data used for both homeless and house price figures is quarterly, starting from
the second quarter of 2008 until the third quarter of 2023, and has been obtained
from the UK government. The data is a time-series table, meaning I have collected 62 total observations. Ideally, a greater number of data points would be available, but in order to ensure the data is reliable, there is no viable alternative. Other constants are used such as minimum wage, interest rate, houses built and RGDP for England. These are all quantitative factors that can be used in the model in order to provide a more accurate regression and provide more robust results. Inflation isn’t used as a control variable as all the data is adjusted for inflation.

#Homeless data
The homeless data looks at the total number of households who are designated to
be ‘statutory homeless’ and under government assistance, either through
prevention duty or relief duty. Households vary from single men and women to
whole families that are under support. Data is released quarterly, except between
2011Q2 and 2015Q1, where data was released annually instead. This means that
the option of having anomalous results where the level of homelessness didn’t
change when all other variables did was possible, which would skew the data, or
switching to yearly data which would severely decrease the number of observations.
Ultimately, a rolling 5-year average was used in order to smooth these results in
order to maintain the structure of the results, reducing the number of total
observations to 42. Whilst other data sources are available for the number of
homeless and were considered (such as through the charity Shelter, which uses
individuals rather than households) these figures remain as estimates and as such
are far less reliable data sources.

#Housing data
The housing data uses average housing price data (seasonally adjusted) from
England as a whole. Preferably, regional data would be able to be used, however
regional homeless data only started being documented in 2018, which gave more
observations overall but less changes over time. With better documentation
regional data would give greater insight into regional trends, but the change over
time is more relevant and concise for the scope of this paper. Additionally, data on
low price housing (such as flats or social housing) would be more valuable as it
shows the lower thresholds for getting onto the housing ladder, but this was
unavailable. The data originally was monthly, so was converted to quarterly to match
the cadence of the rest of the data by taking the value for the last month of each
quarter.