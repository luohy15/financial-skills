#### TIME_SERIES_MONTHLY_ADJUSTED

This API returns monthly adjusted time series (last trading day of each month, monthly open, monthly high, monthly low, monthly close, monthly adjusted close, monthly volume, monthly dividend) of the equity specified, covering 20+ years of historical data.

###### API Parameters

❚ Required:function

The time series of your choice. In this case,function=TIME_SERIES_MONTHLY_ADJUSTED

❚ Required:symbol

The name of the equity of your choice. For example:symbol=IBM

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the monthly time series in JSON format;csvreturns the time series as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Example (click for JSON output)

https://www.alphavantage.co/query?function=TIME_SERIES_MONTHLY_ADJUSTED&symbol=IBM&apikey=demo

https://www.alphavantage.co/query?function=TIME_SERIES_MONTHLY_ADJUSTED&symbol=TSCO.LON&apikey=demo

https://www.alphavantage.co/query?function=TIME_SERIES_MONTHLY_ADJUSTED&symbol=IBM&apikey=demo&datatype=csv

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
