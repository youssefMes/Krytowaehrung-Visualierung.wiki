To obtain cryptocurrencies data we used two different free APIs, reason is these free api allow limited number of Requests in the day: 
1. [Cryptowatch API](https://docs.cryptowat.ch/rest-api/)
1. [CoinAPI](https://www.coinapi.io/)
These two apis provide real-time market data for thousands of markets on 23 exchanges. they can be used to fetch last price, 24 hour market statistics, recent trades, order books, and candlestick data. 

<br>
The data acquired needed a cleanup: the candle sticks data contained more than a thousand records, which made the candlesticks charts unreadable

### Routes
1. Get Asset CandleSticks Data 
#### Route `{API_ENDPOINT}/api/asset/price`

#### Response : 
Returns an array of objects, each object contains data about the asset open, close ,high , low Price and the time for each candle grouped by candle time (1-minute candles are under the "60" key. 3-minute are "180", and so on).

```json
{
"60": [
   {
     "closePrice" : "1.25355",
     "closeTime": 1630778160,
     "highPrice": "1.25355",
     "lowPrice": "1.25197",
     "openPrice": "1.25197",
     "quoteVolume": "9422.757279816384"
  }
],
"180": [{}]
}
``` 

2. Fetch Assets current prices 
#### Route `{API_ENDPOINT}/api/asset/price`
#### Response : 
Returns an array of objects, each object contains data about the asset and its price see example below
```json
{
   "asset_id":"BTC",
   "name":"Bitcoin",
   "price_usd": "50000.1333"
} 