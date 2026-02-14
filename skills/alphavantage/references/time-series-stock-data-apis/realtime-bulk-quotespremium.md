#### Realtime Bulk QuotesPremium

This API returns realtime quotes for US-traded symbols in bulk, accepting up to100 symbolsper API request and covering both regular and extended (pre-market and post-market) trading hours. You can use this endpoint as a high-throughput alternative to theGlobal Quote API, which accepts one symbol per API request.

###### API Parameters

❚ Required:function

The time series of your choice. In this case,function=REALTIME_BULK_QUOTES

❚ Required:symbol

Up to100 symbolsseparated by comma. For example:symbol=MSFT,AAPL,IBM. If more than 100 symbols are provided, only the first 100 symbols will be honored as part of the API input.

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the search results in JSON format;csvreturns the search results as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=REALTIME_BULK_QUOTES&symbol=MSFT,AAPL,IBM&apikey=demo

💡 Tip: this is a premium API function. Please subscribe to anypremium membership planthat mentions "Realtime US Market Data" in its description to unlock this endpoint for your personal use. For commercial use, pleasecontact sales.

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
