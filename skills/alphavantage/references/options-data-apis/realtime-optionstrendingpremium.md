#### Realtime OptionsTrendingPremium

This API returns realtime US options data with full market coverage. Option chains are sorted by expiration dates in chronological order. Within the same expiration date, contracts are sorted by strike prices from low to high.

###### API Parameters

❚ Required:function

The time series of your choice. In this case,function=REALTIME_OPTIONS

❚ Required:symbol

The name of the equity of your choice. For example:symbol=IBM

❚ Optional:require_greeks

Enable greeks & implied volatility (IV) fields. By default,require_greeks=false. Setrequire_greeks=trueto enable greeks & IVs in the API response.

❚ Optional:contract

The US options contract ID you would like to specify. By default, thecontractparameter is not set and the entire option chain for a given symbol will be returned.

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the options data in JSON format;csvreturns the data as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=REALTIME_OPTIONS&symbol=IBM&apikey=demo

https://www.alphavantage.co/query?function=REALTIME_OPTIONS&symbol=IBM&require_greeks=true&apikey=demo

https://www.alphavantage.co/query?function=REALTIME_OPTIONS&symbol=IBM&require_greeks=true&contract=IBM270115C00390000&apikey=demo

💡 Tip: this is a premium API function. Subscribe to either the 600 requests per minute or the 1200 requests per minutepremium membership planto unlock realtime options data.

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
