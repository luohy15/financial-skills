#### FX_DAILY

This API returns the daily time series (timestamp, open, high, low, close) of the FX currency pair specified, updated realtime.

###### API Parameters

❚ Required:function

The time series of your choice. In this case,function=FX_DAILY

❚ Required:from_symbol

A three-letter symbol from theforex currency list. For example:from_symbol=EUR

❚ Required:to_symbol

A three-letter symbol from theforex currency list. For example:to_symbol=USD

❚ Optional:outputsize

By default,outputsize=compact. Stringscompactandfullare accepted with the following specifications:compactreturns only the latest 100 data points in the daily time series;fullreturns the full-length daily time series. The "compact" option is recommended if you would like to reduce the data size of each API call.

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the daily time series in JSON format;csvreturns the time series as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=FX_DAILY&from_symbol=EUR&to_symbol=USD&apikey=demo

https://www.alphavantage.co/query?function=FX_DAILY&from_symbol=EUR&to_symbol=USD&outputsize=full&apikey=demo

https://www.alphavantage.co/query?function=FX_DAILY&from_symbol=EUR&to_symbol=USD&apikey=demo&datatype=csv

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
