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
   "type_is_crypto":1,
   "data_quote_start":"2014-02-24T17:43:05.0000000Z",
   "data_quote_end":"2021-09-05T22:45:50.9334261Z",
   "data_orderbook_start":"2014-02-24T17:43:05.0000000Z",
   "data_orderbook_end":"2020-08-05T14:38:00.7082850Z",
   "data_trade_start":"2010-07-17T23:09:17.0000000Z",
   "data_trade_end":"2021-09-05T22:42:55.6740000Z",
   "data_symbols_count":74521,
   "volume_1hrs_usd":3602949281038,
   "volume_1day_usd":104596967163848.84,
   "volume_1mth_usd":3569675626720051,
   "id_icon":"0a4185f2-1a03-4a7c-b866-ba7076d8c73b",
   "data_start":"2010-07-17",
   "data_end":"2021-09-05",
   "price_usd": "50000.1333"
} 