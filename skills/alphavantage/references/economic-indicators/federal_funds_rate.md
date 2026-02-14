#### FEDERAL_FUNDS_RATE

This API returns the daily, weekly, and monthly federal funds rate (interest rate) of the United States.

Source: Board of Governors of the Federal Reserve System (US), Federal Funds Effective Rate, retrieved from FRED, Federal Reserve Bank of St. Louis (https://fred.stlouisfed.org/series/FEDFUNDS). This data feed uses the FRED® API but isnotendorsed or certified by the Federal Reserve Bank of St. Louis. By using this data feed, you agree to be bound by theFRED® API Terms of Use.

###### API Parameters

❚ Required:function

The function of your choice. In this case,function=FEDERAL_FUNDS_RATE

❚ Optional:interval

By default,interval=monthly. Stringsdaily,weekly, andmonthlyare accepted.

❚ Optional:datatype

By default,datatype=json. Stringsjsonandcsvare accepted with the following specifications:jsonreturns the time series in JSON format;csvreturns the time series as a CSV (comma separated value) file.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=FEDERAL_FUNDS_RATE&interval=monthly&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
