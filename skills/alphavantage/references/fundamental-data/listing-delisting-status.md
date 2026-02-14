#### Listing & Delisting Status

This API returns a list of active or delisted US stocks and ETFs, either as of the latest trading day or at a specific time in history. The endpoint is positioned to facilitate equity research on asset lifecycle and survivorship.

###### API Parameters

❚ Required:function

The API function of your choice. In this case,function=LISTING_STATUS

❚ Optional:date

If no date is set, the API endpoint will return a list of active or delisted symbols as of the latest trading day. If a date is set, the API endpoint will "travel back" in time and return a list of active or delisted symbols on that particular date in history. AnyYYYY-MM-DDdate later than 2010-01-01 is supported. For example,date=2013-08-03

❚ Optional:state

By default,state=activeand the API will return a list of actively traded stocks and ETFs. Setstate=delistedto query a list of delisted assets.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples

To ensure optimal API response time, this endpoint uses the CSV format which is more memory-efficient than JSON.

https://www.alphavantage.co/query?function=LISTING_STATUS&apikey=demo

https://www.alphavantage.co/query?function=LISTING_STATUS&date=2014-07-10&state=delisted&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
