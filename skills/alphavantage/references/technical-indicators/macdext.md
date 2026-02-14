#### MACDEXT

This API returns the moving average convergence / divergence values with controllable moving average type. See also:Investopedia articleandmathematical reference.

###### API Parameters

❚ Required:function

The technical indicator of your choice. In this case,function=MACDEXT

❚ Required:symbol

The name of the ticker of your choice. For example:symbol=IBM

❚ Required:interval

Time interval between two consecutive data points in the time series. The following values are supported:1min,5min,15min,30min,60min,daily,weekly,monthly

❚ Optional:month

By default, this parameter is not set and the technical indicator values will be calculated based on the default length of the underlying intraday, daily, weekly, or monthly time series data. You can use themonthparameter (in YYYY-MM format) to return technical indicators for a specific month in history. For example,month=2009-01.

❚ Required:series_type

The desired price type in the time series. Four types are supported:close,open,high,low

❚ Optional:fastperiod

Positive integers are accepted. By default,fastperiod=12.

❚ Optional:slowperiod

Positive integers are accepted. By default,slowperiod=26.

❚ Optional:signalperiod

Positive integers are accepted. By default,signalperiod=9.

❚ Optional:fastmatype

Moving average type for the faster moving average. By default,fastmatype=0. Integers 0 - 8 are accepted with the following mappings. 0 = Simple Moving Average (SMA), 1 = Exponential Moving Average (EMA), 2 = Weighted Moving Average (WMA), 3 = Double Exponential Moving Average (DEMA), 4 = Triple Exponential Moving Average (TEMA), 5 = Triangular Moving Average (TRIMA), 6 = T3 Moving Average, 7 = Kaufman Adaptive Moving Average (KAMA), 8 = MESA Adaptive Moving Average (MAMA).

❚ Optional:slowmatype

Moving average type for the slower moving average. By default,slowmatype=0. Integers 0 - 8 are accepted with the following mappings. 0 = Simple Moving Average (SMA), 1 = Exponential Moving Average (EMA), 2 = Weighted Moving Average (WMA), 3 = Double Exponential Moving Average (DEMA), 4 = Triple Exponential Moving Average (TEMA), 5 = Triangular Moving Average (TRIMA), 6 = T3 Moving Average, 7 = Kaufman Adaptive Moving Average (KAMA), 8 = MESA Adaptive Moving Average (MAMA).

❚ Optional:signalmatype

Moving average type for the signal moving average. By default,signalmatype=0. Integers 0 - 8 are accepted with the following mappings. 0 = Simple Moving Average (SMA), 1 = Exponential Moving Average (EMA), 2 = Weighted Moving Average (WMA), 3 = Double Exponential Moving Average (DEMA), 4 = Triple Exponential Moving Average (TEMA), 5 = Triangular Moving Average (TRIMA), 6 = T3 Moving Average, 7 = Kaufman Adaptive Moving Average (KAMA), 8 = MESA Adaptive Moving Average (MAMA).

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the daily time series in JSON format;csvreturns the time series as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=MACDEXT&symbol=IBM&interval=daily&series_type=open&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
