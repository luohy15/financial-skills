#### CRYPTO_INTRADAYTrendingPremium

This API returns intraday time series (timestamp, open, high, low, close, volume) of the cryptocurrency specified, updated realtime.

###### API Parameters

❚ Required:function

The time series of your choice. In this case,function=CRYPTO_INTRADAY

❚ Required:symbol

The cryptocurrency of your choice. It can be any of the "from" currencies in thecryptocurrency list. For example:symbol=ETH.

❚ Required:market

The exchange market of your choice. It can be any of the "to" currencies in thecryptocurrency list. For example:market=USD.

❚ Required:interval

Time interval between two consecutive data points in the time series. The following values are supported:1min,5min,15min,30min,60min

❚ Optional:outputsize

By default,outputsize=compact. Stringscompactandfullare accepted with the following specifications:compactreturns only the latest 100 data points in the intraday time series;fullreturns the full-length intraday time series. The "compact" option is recommended if you would like to reduce the data size of each API call.

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the intraday time series in JSON format;csvreturns the time series as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=CRYPTO_INTRADAY&symbol=ETH&market=USD&interval=5min&apikey=demo

https://www.alphavantage.co/query?function=CRYPTO_INTRADAY&symbol=ETH&market=USD&interval=5min&outputsize=full&apikey=demo

https://www.alphavantage.co/query?function=CRYPTO_INTRADAY&symbol=ETH&market=USD&interval=5min&apikey=demo&datatype=csv

💡 Tip: this is a premium API function. Subscribe to apremium membership planto instantly unlock all premium APIs.

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
