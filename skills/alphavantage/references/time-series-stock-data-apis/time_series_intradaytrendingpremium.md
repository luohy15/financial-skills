#### TIME_SERIES_INTRADAYTrendingPremium

This API returns current and 20+ years of historical intraday OHLCV time series of the equity specified, coveringpre-market and post-market hourswhere applicable (e.g., 4:00am to 8:00pm Eastern Time for the US market). You can query both raw (as-traded) and split/dividend-adjusted intraday data from this endpoint. The OHLCV data is sometimes called "candles" in finance literature.

###### API Parameters

❚ Required:function

The time series of your choice. In this case,function=TIME_SERIES_INTRADAY

❚ Required:symbol

The name of the equity of your choice. For example:symbol=IBM

❚ Required:interval

Time interval between two consecutive data points in the time series. The following values are supported:1min,5min,15min,30min,60min

❚ Optional:adjusted

By default,adjusted=trueand the output time series is adjusted by historical split and dividend events. Setadjusted=falseto query raw (as-traded) intraday values.

❚ Optional:extended_hours

By default,extended_hours=trueand the output time series will include both the regular trading hours and the extended (pre-market and post-market) trading hours (4:00am to 8:00pm Eastern Time for the US market). Setextended_hours=falseto query regular trading hours (9:30am to 4:00pm US Eastern Time) only.

❚ Optional:month

By default, this parameter is not set and the API will return intraday data for the most recent days of trading. You can use themonthparameter (in YYYY-MM format) to query a specific month in history. For example,month=2009-01. Any month in the last 20+ years since 2000-01 (January 2000) is supported.

❚ Optional:outputsize

By default,outputsize=compact. Stringscompactandfullare accepted with the following specifications:compactreturns only the latest 100 data points in the intraday time series;fullreturns trailing 30 days of the most recent intraday data if themonthparameter (see above) is not specified, or the full intraday data for a specific month in history if themonthparameter is specified. The "compact" option is recommended if you would like to reduce the data size of each API call.

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the intraday time series in JSON format;csvreturns the time series as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=TIME_SERIES_INTRADAY&symbol=IBM&interval=5min&apikey=demo

https://www.alphavantage.co/query?function=TIME_SERIES_INTRADAY&symbol=IBM&interval=5min&outputsize=full&apikey=demo

https://www.alphavantage.co/query?function=TIME_SERIES_INTRADAY&symbol=IBM&interval=5min&month=2009-01&outputsize=full&apikey=demo

https://www.alphavantage.co/query?function=TIME_SERIES_INTRADAY&symbol=IBM&interval=5min&apikey=demo&datatype=csv

💡 Tip: This is a premium endpoint. If you would like to access realtime, 15-minute delayed, and/or historical intraday data, please subscribe to apremium membership planfor your personal use. For commercial use, pleasecontact sales.

* Realtime and 15-minute delayed US market data is regulated by the stock exchanges, FINRA, and the SEC.Learn moreabout the key market data policies you need to know as a data consumer.

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
