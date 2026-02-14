#### Earnings Calendar

This API returns a list of company earnings expected in the next 3, 6, or 12 months.

###### API Parameters

❚ Required:function

The API function of your choice. In this case,function=EARNINGS_CALENDAR

❚ Optional:symbol

By default, no symbol will be set for this API. When no symbol is set, the API endpoint will return the full list of company earnings scheduled. If a symbol is set, the API endpoint will return the expected earnings for that specific symbol. For example,symbol=IBM

❚ Optional:horizon

By default,horizon=3monthand the API will return a list of expected company earnings in the next 3 months. You may sethorizon=6monthorhorizon=12monthto query the earnings scheduled for the next 6 months or 12 months, respectively.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples

To ensure optimal API response time, this endpoint uses the CSV format which is more memory-efficient than JSON.

https://www.alphavantage.co/query?function=EARNINGS_CALENDAR&horizon=3month&apikey=demo

https://www.alphavantage.co/query?function=EARNINGS_CALENDAR&symbol=IBM&horizon=12month&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
