#### INCOME_STATEMENT

This API returns the annual and quarterly income statements for the company of interest, with normalized fieldsmapped to GAAP and IFRS taxonomiesof the SEC. Data is generally refreshed on the same day a company reports its latest earnings and financials.

###### API Parameters

❚ Required:function

The function of your choice. In this case,function=INCOME_STATEMENT

❚ Required:symbol

The symbol of the ticker of your choice. For example:symbol=IBM.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Example - annual & quarterly income statements for IBM (click for JSON output)

https://www.alphavantage.co/query?function=INCOME_STATEMENT&symbol=IBM&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
