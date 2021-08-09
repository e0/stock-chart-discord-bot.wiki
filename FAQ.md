# FAQ

### What is this?

A discord bot that generates a stock chart image.

### How does it work?

You type `!chart AAPL` and the bot responds with an image. Replace AAPL with the symbol of the stock you want to look up.

### What timeframes are supposed?

By default, the daily timeframe is used. Currently, weekly and monthly are supported.

- `!chart AAPL -w` or `!chart AAPL --weekly` for weekly
- `!chart AAPL -m` or `!chart AAPL --monthly ` for monthly charts

### Can I specify an earlier date?

Yes. `!chart KODK -d 2020-07-29` or `!chart KODK --date 2020-07-29`.

You can also use the date modifier together with the timeframe modifier. For example: `!chart AAPL -w -d 2015-12-31`.

### Why is the current day's data not shown?

The data is sourced from Alpha Vantage, which does not include the current day's data. Currently, you would need to wait until after midnight ET to get the most up to date data.

### Which exchanges are included?

The following countries and their exchanges are included.
USA is default. For other exchanges, add `.EXCHANGE_CODE` to the symbol.
For example: `!chart TSCO.LON`

* USA
* London Stock Exchange: LON
* Toronto: TRT
* Toronto Ventures: TRV
* Germany - XETRA: DEX
* Germany - Frankfurt: FRK
* Euronext - Paris: PAR
* Euronext - Amsterdam: AMS
* Euronext - Lisbon: LIS
* Euronext - Brussels: BRU
* China - Shanghai: SHH
* China - Shenzhen: SHZ
* India - BSE: BSE
* Brazil - São Paulo: SAO


### What does it look like?

<img src="https://media.discordapp.net/attachments/871548635815489637/874320321216389151/file.jpg" width=700 />