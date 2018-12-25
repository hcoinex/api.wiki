# 1.	 获取hcoin币币 行情
**Get** /api/oms/v1/common/tickers  
    URL https://www.hcoin.com/api/oms/v1/common/tickers  
    示例  
### 响应格式
```javascript
{
	date: "1410431279",
	ticker: [{
		symbol: "eth_btc",
		buy: "0.0705",
		high: "0.0716",
		last: "0.00705",
		low: "0.006",
		sell: "0.0707",
		vol: "7044.129",
		change: "3.5"
	}, {
		symbol: "hcoin_usdt",
		buy: "0.002009",
		high: "0.0002058",
		last: "0.002009",
		low: "0.0019",
		sell: "0.002010",
		vol: "73648438",
		change: "3.5"
	}]
}
```

### 返回值说明  

|Name|	Type|	Required|	Description|
| :----- | :-----   | :-----    | :-----   |
|date|	String|	YES|	server time when returning data|
|symbol|	String|	YES|	trading pair|
|buy|	String|	YES|	best bid price|
|high|	String|	YES|	24 hour high|
|last|	String|	YES|	last traded price|
|low|	String|	YES|	24 hour low|
|sell|	String|	YES|	best ask price|
|vol|	String|	YES|	24 hour trading volume of the base currency |
|symbol|	String|	是|	qute change|
       


 
# 2.	获取hcoin币币市场深度  
**Get** /api/oms/v1/common/depth  
    URL https://www.hcoin.com/api/oms/v1/common/depth  
    示例  
```javascript
{
	asks: [
		[0.0711, 2.5],
		[0.07105, 1.08],
		[0.07103, 1.56]
	],
	bids: [
		[0.07049, 1.276],
		[0.0704, 1.5628],
		[0.07047, 0.424]
	]
}
```

### 请求参数  

  | Name  | Type  | Required  | Description  |
  | :----- | :-----| :-----| :-----|
  | symbol| String| 是| eth_btc|
  | size| Integer| 否| 值: 1-200（默认200）|

### 返回值说明 
 
|Name|	Type|	Required|	Description|
| :----- | :-----   | :-----    | :-----   |
|asks|	Array|	YES|	ask depth|
|bids|	Array|	YES|	bid depth|

       


# 3.	  获取hcoin币币交易信息 
**Get** /api/oms/v1/ac/trades   
URL https://www.hcoin.com/api/oms/v1/ac/trades  
示例  
![](https://github.com/hcoinex/api_en/blob/master/5.png)

请求参数

|Name|	Type|	Required|	Description|
| :----- | :-----   | :-----    | :-----   |
|symbol|	String|	是|	ltc_btc|
|since|	Long|	否|	tid:交易记录ID（返回数据不包括当前tid值，最多返回60条）|
 
返回值说明 
![](https://github.com/hcoinex/api_en/blob/master/6.png)
 
# 4.	  获取hcoin的币对k线数据（以时间降序返回最新的K线数据）
**Get** /api/oms/v1/ac/kline   
URL https://www.hcoin.com/api/oms/v1/ac/kline  
示例  
![](https://github.com/hcoinex/api_en/blob/master/7.png)
 
请求参数

|Name|Type|Required|Description|
| :----- | :-----   | :-----    | :-----   |
|type|	String|	是|	k线类型（1min,3min,5min,15min,30min,1hour,2hour,4hour,6hour,12hour,day,3day,week）|
|symbol|	String|	是|	btc_usdt|
|size|	int|	否|	返回条数（默认1000条）|


返回值说明 
![](https://github.com/hcoinex/api_en/blob/master/8.png)
 
# 5.	 获取交易币对信息
**Get** /api/oms/v1/ac/exchangeInfo  
URL https://www.hcoin.com/api/oms/v1/ac/exchangeInfo  
示例  
![](https://github.com/hcoinex/api_en/blob/master/9.png)
 
返回值说明  
![](https://github.com/hcoinex/api_en/blob/master/10.png)
 
# 6.	  获取交易所总交易量
**Get** /api/oms/v1/common/count   
URL https://www.hcoin.com/api/oms/v1/common/count  
示例   
![](https://github.com/hcoinex/api_en/blob/master/12.png)
 

