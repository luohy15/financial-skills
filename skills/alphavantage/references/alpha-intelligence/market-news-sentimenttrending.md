#### Market News & SentimentTrending

Looking for market news data to train your LLM models or to augment your trading strategy? You have just found it. This API returns live and historical market news & sentiment data from a large & growing selection of premier news outlets around the world, covering stocks, cryptocurrencies, forex, and a wide range of topics such as fiscal policy, mergers & acquisitions, IPOs, etc. This API, combined with our core stock API, fundamental data, and technical indicator APIs, can provide you with a 360-degree view of the financial market and the broader economy.

###### API Parameters

❚ Required:function

The function of your choice. In this case,function=NEWS_SENTIMENT

❚ Optional:tickers

The stock/crypto/forex symbols of your choice. For example:tickers=IBMwill filter for articles that mention the IBM ticker;tickers=COIN,CRYPTO:BTC,FOREX:USDwill filter for articles thatsimultaneouslymention Coinbase (COIN), Bitcoin (CRYPTO:BTC), and US Dollar (FOREX:USD) in their content.

❚ Optional:topics

The news topics of your choice. For example:topics=technologywill filter for articles that write about the technology sector;topics=technology,ipowill filter for articles thatsimultaneouslycover technologyandIPO in their content. Below is the full list of supported topics:

- Blockchain:blockchain
- Earnings:earnings
- IPO:ipo
- Mergers & Acquisitions:mergers_and_acquisitions
- Financial Markets:financial_markets
- Economy - Fiscal Policy (e.g., tax reform, government spending):economy_fiscal
- Economy - Monetary Policy (e.g., interest rates, inflation):economy_monetary
- Economy - Macro/Overall:economy_macro
- Energy & Transportation:energy_transportation
- Finance:finance
- Life Sciences:life_sciences
- Manufacturing:manufacturing
- Real Estate & Construction:real_estate
- Retail & Wholesale:retail_wholesale
- Technology:technology
❚ Optional:time_fromandtime_to

The time range of the news articles you are targeting, in YYYYMMDDTHHMM format. For example:time_from=20220410T0130. If time_from is specified but time_to is missing, the API will return articles published between the time_from value and the current time.

❚ Optional:sort

By default,sort=LATESTand the API will return the latest articles first. You can also setsort=EARLIESTorsort=RELEVANCEbased on your use case.

❚ Optional:limit

By default,limit=50and the API will return up to 50 matching results. You can also setlimit=1000to output up to 1000 results.

❚ Required:apikey

Your API key. Claim your free API keyhere.

###### Examples (click for JSON output)

https://www.alphavantage.co/query?function=NEWS_SENTIMENT&tickers=AAPL&apikey=demo

https://www.alphavantage.co/query?function=NEWS_SENTIMENT&tickers=COIN,CRYPTO:BTC,FOREX:USD&time_from=20220410T0130&limit=1000&apikey=demo

###### Language-specific guides

❚ Looking for more programming languages? The open-source community has developed over 1000 libraries for Alpha Vantage across 20+ programming languages and frameworks - you may want togive them a try.

❚ ✨Want to integrate stock market data into your LLMs or AI agents? Check out our officialMCP server.

❚ If you are a spreadsheet user (e.g., Excel or Google Sheets), please check out our dedicatedspreadsheet add-ons.
