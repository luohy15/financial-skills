#### Advanced Analytics (Fixed Window)

This endpoint returns a rich set of advanced analytics metrics (e.g., total return, variance, auto-correlation, etc.) for a given time series over a fixed temporal window.

###### API Parameters

❚ Required:function

The function of your choice. In this case,function=ANALYTICS_FIXED_WINDOW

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

❚ Required:CALCULATIONS

A comma separated list of the analytics metrics you would like to calculate:

- MIN: The minimum return (largest negative or smallest positive) for all values in the series
- MAX: The maximum return for all values in the series
- MEAN: The mean of all returns in the series
- MEDIAN: The median of all returns in the series
- CUMULATIVE_RETURN: The total return from the beginning to the end of the series range
- VARIANCE: The population variance of returns in the series range. Optionally, you can useVARIANCE(annualized=True)to normalize the output to an annual value. By default, the variance is not annualized.
- STDDEV: The population standard deviation of returns in the series range for each symbol. Optionally, you can useSTDDEV(annualized=True)to normalize the output to an annual value. By default, the standard deviation is not annualized.
- MAX_DRAWDOWN: Largest peak to trough interval for each symbol in the series range
- HISTOGRAM: For each symbol, place the observed total returns in bins. By default, bins=10. UseHISTOGRAM(bins=20)to specify a custom bin value (e.g., 20).
- AUTOCORRELATION: For each symbol place, calculate the autocorrelation for the given lag (e.g., the lag in neighboring points for the autocorrelation calculation). By default, lag=1. UseAUTOCORRELATION(lag=2)to specify a custom lag value (e.g., 2).
- COVARIANCE: Returns a covariance matrix for the input symbols. Optionally, you can useCOVARIANCE(annualized=True)to normalize the output to an annual value. By default, the covariance is not annualized.
- CORRELATION: Returns a correlation matrix for the input symbols, using the PEARSON method as default. You can also specify the KENDALL or SPEARMAN method throughCORRELATION(method=KENDALL)orCORRELATION(method=SPEARMAN), respectively.
❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=ANALYTICS_FIXED_WINDOW&SYMBOLS=AAPL,MSFT,IBM&RANGE=2023-07-01&RANGE=2023-08-31&INTERVAL=DAILY&OHLC=close&CALCULATIONS=MEAN,STDDEV,CORRELATION&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
