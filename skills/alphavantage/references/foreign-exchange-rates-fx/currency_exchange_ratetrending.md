#### CURRENCY_EXCHANGE_RATETrending

This API returns the realtime exchange rate for a pair of fiat currencies (e.g., USD, EUR, CNY, etc.).

💡 Tip: Looking for gold and silver spot prices? Please check out our dedicatedgold & silver APIsin the Commodities section.

###### API Parameters

❚ Required:function

The function of your choice. In this case,function=CURRENCY_EXCHANGE_RATE

❚ Required:from_currency

The currency you would like to get the exchange rate for. It can either be aphysical currencyorcryptocurrency. For example:from_currency=USDorfrom_currency=BTC.

❚ Required:to_currency

The destination currency for the exchange rate. It can either be aphysical currencyorcryptocurrency. For example:to_currency=USDorto_currency=BTC.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=CURRENCY_EXCHANGE_RATE&from_currency=USD&to_currency=JPY&apikey=demo

https://www.alphavantage.co/query?function=CURRENCY_EXCHANGE_RATE&from_currency=BTC&to_currency=EUR&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
