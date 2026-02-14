#### Advanced Analytics (Sliding Window)Trending

This endpoint returns a rich set of advanced analytics metrics (e.g., total return, variance, auto-correlation, etc.) for a given time series over sliding time windows. For example, we can calculate a moving variance over 5 years with a window of 100 points to see how the variance changes over time.

###### API Parameters

❚ Required:function

The function of your choice. In this case,function=ANALYTICS_SLIDING_WINDOW

❚ Required:SYMBOLS

A list of symbols for the calculation. It can be a comma separated list of symbols as a string.FreeAPI keys can specify up to 5 symbols per API request.PremiumAPI keys can specify up to 50 symbols per API request.

❚ Required:RANGE

This is the date range for the series being requested. By default, the date range is the full set of data for the equity history. This can be further modified by the LIMIT variable.

RANGE can take certain text values as inputs. They are:

- full
- {N}day
- {N}week
- {N}month
- {N}year
For intraday time series, the following RANGE values are also accepted:

- {N}minute
- {N}hour
Aside from the “full” value which represents the entire time series, the other values specify an interval to return the series for as measured backwards from the current date/time.

To specify start & end dates for your analytics calcuation, simply add two RANGE parameters in your API request. For example:RANGE=2023-07-01&RANGE=2023-08-31orRANGE=2020-12-01T00:04:00&RANGE=2020-12-06T23:59:59with minute-level precision for intraday analytics. If the end date is missing, the end date is assumed to be the last trading date. In addition, you can request a full month of data by using YYYY-MM format like2020-12. One day of intraday data can be requested by using YYYY-MM-DD format like2020-12-06

❚ Optional:OHLC

This allows you to choose which open, high, low, or close field the calculation will be performed on. By default,OHLC=close. Valid values for these fields areopen,high,low,close.

❚ Required:INTERVAL

Time interval between two consecutive data points in the time series. The following values are supported:1min,5min,15min,30min,60min,DAILY,WEEKLY,MONTHLY.

❚ Required:WINDOW_SIZE

An integer representing the size of the moving window. A hard lower boundary of 10 has been set though it is recommended to make this window larger to make sure the running calculations are statistically significant.

❚ Required:CALCULATIONS

A comma separated list of the analytics metrics you would like to calculate.FreeAPI keys can specify 1 metric to be calculated per API request.PremiumAPI keys can specify multiple metrics to be calculated simultaneously per API request.

- MEAN: The mean of all returns in the series
- MEDIAN: The median of all returns in the series
- CUMULATIVE_RETURN: The total return from the beginning to the end of the series range
- VARIANCE: The population variance of returns in the series range. Optionally, you can useVARIANCE(annualized=True)to normalize the output to an annual value. By default, the variance is not annualized.
- STDDEV: The population standard deviation of returns in the series range for each symbol. Optionally, you can useSTDDEV(annualized=True)to normalize the output to an annual value. By default, the standard deviation is not annualized.
- COVARIANCE: Returns a covariance matrix for the input symbols. Optionally, you can useCOVARIANCE(annualized=True)to normalize the output to an annual value. By default, the covariance is not annualized.
- CORRELATION: Returns a correlation matrix for the input symbols, using the PEARSON method as default. You can also specify the KENDALL or SPEARMAN method throughCORRELATION(method=KENDALL)orCORRELATION(method=SPEARMAN), respectively.
❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=ANALYTICS_SLIDING_WINDOW&SYMBOLS=AAPL,IBM&RANGE=2month&INTERVAL=DAILY&OHLC=close&WINDOW_SIZE=20&CALCULATIONS=MEAN,STDDEV(annualized=True)&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
