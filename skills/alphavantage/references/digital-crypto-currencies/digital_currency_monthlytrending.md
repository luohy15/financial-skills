#### DIGITAL_CURRENCY_MONTHLYTrending

This API returns the monthly historical time series for a cryptocurrency (e.g., BTC) traded on a specific market (e.g., EUR/Euro), refreshed daily at midnight (UTC). Prices and volumes are quoted in both the market-specific currency and USD.

###### API Parameters

❚ Required:function

The time series of your choice. In this case,function=DIGITAL_CURRENCY_MONTHLY

❚ Required:symbol

The cryptocurrency of your choice. It can be any of the "from" currencies in thecryptocurrency list. For example:symbol=BTC.

❚ Required:market

The exchange market of your choice. It can be any of the "to" currencies in thecryptocurrency list. For example:market=EUR.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=DIGITAL_CURRENCY_MONTHLY&symbol=BTC&market=EUR&apikey=demo

https://www.alphavantage.co/query?function=DIGITAL_CURRENCY_MONTHLY&symbol=BTC&market=EUR&apikey=demo&datatype=csv

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
