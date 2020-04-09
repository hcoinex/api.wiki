   Hcoin交易所开发者文档([English Docs](https://github.com/hcoinex/api_en/wiki/Hcoin-official-API-document))

* <a href="#jieshao">介绍</a>
* <a href="#start">开始使用</a>
* <a href="#spot">现货(Spot)业务API参考</a>
* <a href="#spotapi">币币行情API</a>   
   + <a href="#api1">1.获取hcoin币币行情</a>   
   + <a href="#api2">2.获取hcoin币币市场深度</a>   
   + <a href="#api3">3.获取hcoin币币交易信息 </a>   
   + <a href="#api4">4.获取hcoin的币对k线数据</a>   
   + <a href="#api5">5.获取交易币对信息</a>
   + <a href="#api6">6.获取hcoinToken流通量和销毁量</a>   
* <a href="#futuresapi">合约行情API</a>  
   + <a href="#futuresApi1">1.获取hcoin合约行情</a>  
   + <a href="#futuresApi2">2.获取hcoin合约市场深度</a>  
   + <a href="#futuresApi3">3.获取hcoin合约交易信息</a>  
# <a name="jieshao">介绍</a>

欢迎使用HCoin开发者文档。

本文档提供了现货(Spot)业务的公开的行情数据接口。

# <a name="start">开始使用</a>

REST，即Representational State Transfer的缩写，是一种流行的互联网传输架构。它具有结构清晰、符合标准、易于理解、扩展方便的，正得到越来越多网站的采用。其优点如下：

   + 在RESTful架构中，每一个URL代表一种资源；
   + 客户端和服务器之间，传递这种资源的某种表现层；
   + 客户端通过四个HTTP指令，对服务器端资源进行操作，实现“表现层状态转化”。


# <a name="spot">币币行情API</a>

## <a name="spotapi">币币行情API</a>


### <a name="api1">1. Get /api/oms/v1/common/tickers</a>    获取hcoin币币行情

示例	
**Get** https://www.hcoin.com/api/oms/v1/common/tickers	

		
```
	{
		"date":"1410431279",
		ticker: [
			{
				symbol: "eth_btc",
				buy: "0.0705",
				high: "0.07164215",
				last: "0.07059800",
				low: "0.06913527",
				sell: "0.0707",
				vol: "7044.12905226",
				change: "3.5"
			},
			{
				symbol: "ada_usdt",
				buy: "0.1319",
				high: "0.13620000",
				last: "0.13210000",
				low: "0.11380000",
				sell: "0.1324",
				vol: "72907962.72000000",
				change: "-13.5"
			}
		]
	}
```
	
#### 返回值说明	
	
```
	date: 返回数据时服务器时间
	symbol: 币对
	buy: 买一价
	high: 最高价
	last: 最新成交价
	low: 最低价
	sell: 卖一价
	vol: 成交量(最近的24小时)
	change: 涨跌幅
```

### <a name="api2">2. Get /api/oms/v1/common/depth</a>   获取hcoin币币市场深度

示例
**Get** https://www.hcoin.com/api/oms/v1/common/depth?symbol=btc_usdt
	
```
	{
		"asks": [
			[0.07110844,2.530496],
			[0.07105606,1.08948],
			[0.07103762,1.565339]
		],
		"bids": [
			[0.07049902,1.276972],
			[0.07049802,1.562819],
			[0.07047939,0.42464]
		]
	}
```

#### 请求参数	
	
|参数名 |	参数类型|	必填|	描述|
| :-----    | :-----   | :-----    | :-----   |
|symbol|String|是|币对如eth_btc|
|size|Integer|否|value: 1-200 (默认200)|


	
#### 返回值说明	
	
```
    asks :卖方深度
    bids :买方深度
```
	

### <a name="api3">3. Get /api/oms/v1/ac/trades</a>   获取hcoin币币交易信息

示例
**Get** https://www.hcoin.com/api/oms/v1/ac/trades?symbol=btc_usdt&since=1378088
	
	
```
	[
		{
			date: "1530346361",
			date_ms: "1530346361913",
			price: 0.1324,
			amount: 5656,
			tid: "1378097",
			type: "buy"
		},
		{
			date: "1530346390",
			date_ms: "1530346390372",
			price: 0.1324,
			amount: 10817,
			tid: "1378101",
			type: "buy"
		},
		{
			date: "1530346398",
			date_ms: "1530346398661",
			price: 0.1324,
			amount: 1876,
			tid: "1378104",
			type: "buy"
		}
	]
```

#### 请求参数
	
| 参数名 |	参数类型 |	必填 |	描述 |
| :-----    | :-----   | :-----    | :-----   |
| symbol | String |是 | 币对如ltc_btc |
| since | Long |  否| tid:交易记录ID(返回数据不包括当前tid值,最多返回60条数据) |
	
#### 返回值说明	
	
```
	date:交易时间
	date_ms:交易时间(ms)
	price: 交易价格
	amount: 交易数量
	tid: 交易生成ID
	type: buy/sell
```
	

### <a name="api4">4.  Get /api/oms/v1/ac/kline</a>   获取hcoin的币对k线数据（以时间降序返回最新的K线数据）

示例
**Get**  https://www.hcoin.com/api/oms/v1/ac/kline?type=15min&symbol=btc_usdt&size=1000
       	
```
   [
       [
           1532655360000,
           2339.11,
           2383.15,
           2322,
           2369.85,
           83850.06
       ],
       [
          1532655300000,
          2370.16,
          2380,
          2352,
          2367.37,
          17259.83
       ] 
   ]
```
	
#### 返回值说明	
	
```
[
      1532655300000, 时间戳 
      2370.16, 开盘价
      2380, 最高价
      2352, 最低价
      2367.37, 收盘价 
      17259.83 交易量
]
```
	
#### 请求参数	
	
|参数名|	参数类型|	必填|	描述|
| :-----    | :-----   | :-----    | :-----   |
| type |String|是|k线时间类型（1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,day,3day,week）|
| symbol | String |是|币对符号如 btc_usdt |
| size |int|否 |返回的条数(默认返回最近成交1000条)|


### <a name="api5">5. Get /api/oms/v1/ac/exchangeInfo</a>   获取交易币对信息

示例        
**Get**  https://www.hcoin.com/api/oms/v1/ac/exchangeInfo
       
```
[
    {
        "symbol":"btc_usdt",
        "status":"trading",
        "baseAsset":"btc",
        "baseAssetPrecision":8,
        "quoteAsset":"usdt",
        "quoteAssetPrecision":8
    },
    {
        "symbol":"eth_usdt",
        "status":"trading",
        "baseAsset":"eth",
        "baseAssetPrecision":8,
        "quoteAsset":"usdt",
        "quoteAssetPrecision":8
    },
    {
        "symbol":"eos_usdt",
        "status":"trading",
        "baseAsset":"eos",
        "baseAssetPrecision":8,
        "quoteAsset":"usdt",
        "quoteAssetPrecision":8
    }
]	
```
       
#### 返回值说明	
	
```
{
        "symbol":"eos_usdt",      //币对代号
        "status":"trading",      //都是trading
        "baseAsset":"eos",       //基础币种
        "baseAssetPrecision":8,  //基础币种精度
        "quoteAsset":"usdt",     //计价货币
        "quoteAssetPrecision":8  //计价货币精度
}
```

### <a name="api6">6.  Get /api/oms/v1/common/count</a>   获取hcoinToken流通量和销毁量  
示例
**Get** https://www.hcoin.com/api/oms/v1/common/count

		
```
{
    "circulation_num":9141279013,   //流通数量
    "destroy_num":1568440,          //昨日销毁数量
    "hold_num":4513,        	    //持仓数量
    "total_num":166210984           //销毁总数
    "total_supply":16000000000      //发行量
}	
```

# <a name="futures">合约行情API</a>

## <a name="futuresApi">合约行情API</a>

### <a name="futuresApi1">1. Get /api/oms/v1/common/futures/tickers</a>    获取hcoin合约行情

示例	
**Get** https://www.hcoin.com/api/oms/v1/common/futures/tickers

		
```
{
  "date": "1586412095330",
  "ticker": [
    {
      "symbol": "BTC_USDT",
      "buy": "7319.5",
      "high": "7390.5",
      "last": "7320.5",
      "low": "7240.5",
      "sell": "7318",
      "vol": "2220812",
      "change": "0.60"
    },
    {
      "symbol": "BTC_USD-R",
      "buy": "7327",
      "high": "7397.5",
      "last": "7326.5",
      "low": "7240",
      "sell": "7325.5",
      "vol": "19408676",
      "change": "0.74"
    }
  ]
}
```
#### 请求参数	
	
|参数名 |	参数类型|	必填|	描述|
| :-----    | :-----   | :-----    | :-----   |
|symbol|String|否|币对如btc_usdt，默认全部|


#### 返回值说明	
	
```
	date: 返回数据时服务器时间
	symbol: 币对
	buy: 买一价
	high: 最高价
	last: 最新成交价
	low: 最低价
	sell: 卖一价
	vol: 成交量(最近的24小时)
	change: 涨跌幅
```
### <a name="futuresApi2">2. Get /api/oms/v1/common/futures/depth</a>   获取hcoin合约市场深度

示例
**Get** https://www.hcoin.com/api/oms/v1/common/futures/depth?symbol=btc_usdt
	
```
{
  "asks": [
    [
      "7319.5",
      "472"
    ],
    [
      "7320",
      "1496"
    ],
    [
      "7320.5",
      "1003"
    ]
  ],
  "bids": [
    [
      "7318.5",
      "945"
    ],
    [
      "7318",
      "1939"
    ],
    [
      "7317.5",
      "1305"
    ]
  ]
}
```

#### 请求参数	
	
|参数名 |	参数类型|	必填|	描述|
| :-----    | :-----   | :-----    | :-----   |
|symbol|String|是|币对如eth_btc|
|size|Integer|否|value: 1-200 (默认200)|


	
#### 返回值说明	
	
```
    asks :卖方深度
    bids :买方深度
```
### <a name="futuresApi3">3.  Get /api/oms/v1/futures/ac/klinee</a>   获取hcoin合约的币对k线数据（以时间降序返回最新的K线数据）

示例
**Get**  https://www.hcoin.com/api/oms/v1/futures/ac/kline?type=15min&symbol=btc_usdt&size=1000
       	
```
[
  [
    1586325780000,
    "7380.5",
    "7381",
    "7365.5",
    "7375.5",
    "2173"
  ],
  [
    1586325840000,
    "7375.5",
    "7378",
    "7368.5",
    "7368.5",
    "4523"
  ]
]
```
	
#### 返回值说明	
	
```
[
      1532655300000, 时间戳 
      2370.16, 开盘价
      2380, 最高价
      2352, 最低价
      2367.37, 收盘价 
      17259.83 交易量
]
```
	
#### 请求参数	
	
|参数名|	参数类型|	必填|	描述|
| :-----    | :-----   | :-----    | :-----   |
| type |String|是|k线时间类型（1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,day,week）|
| symbol | String |是|币对符号如 btc_usdt |
| size |int|否 |返回的条数(默认返回最近成交1000条)|

