#### Earnings Call TranscriptTrending

This API returns the earnings call transcript for a given company in a specific quarter, covering over 15 years of history and enriched with LLM-based sentiment signals.

###### API Parameters

❚ Required:function

The function of your choice. In this case,function=EARNINGS_CALL_TRANSCRIPT

❚ Required:symbol

The symbol of the ticker of your choice. For example:symbol=IBM.

❚ Required:quarter

Fiscal quarter in YYYYQM format. For example:quarter=2024Q1. Any quarter since 2010Q1 is supported.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Example (click for JSON output)

https://www.alphavantage.co/query?function=EARNINGS_CALL_TRANSCRIPT&symbol=IBM&quarter=2024Q1&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
