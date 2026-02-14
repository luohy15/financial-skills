#### Historical OptionsTrendingPremium

This API returns the full historical options chain for a specific symbol on a specific date, covering 15+ years of history. Implied volatility (IV) and common Greeks (e.g., delta, gamma, theta, vega, rho) are also returned. Option chains are sorted by expiration dates in chronological order. Within the same expiration date, contracts are sorted by strike prices from low to high.

###### API Parameters

❚ Required:function

The time series of your choice. In this case,function=HISTORICAL_OPTIONS

❚ Required:symbol

The name of the equity of your choice. For example:symbol=IBM

❚ Optional:date

By default, thedateparameter is not set and the API will return data for the previous trading session. Any date later than 2008-01-01 is accepted. For example,date=2017-11-15.

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the options data in JSON format;csvreturns the data as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Example (click for JSON output)

https://www.alphavantage.co/query?function=HISTORICAL_OPTIONS&symbol=IBM&apikey=demo

https://www.alphavantage.co/query?function=HISTORICAL_OPTIONS&symbol=IBM&date=2017-11-15&apikey=demo

https://www.alphavantage.co/query?function=HISTORICAL_OPTIONS&symbol=IBM&date=2017-11-15&apikey=demo&datatype=csv

💡 Tip: this is a premium API function. Subscribe to any of thepremium membership plansto unlock historical options data.

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
