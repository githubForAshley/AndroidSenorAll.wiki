# 合约行情 API

```
获取OKEx合约行情数据
```

1.  获取BigGet合约行情
    请求参数：

参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd

    请求：Get http://internal-capi.bitget.com/api/swap/v1/instruments/symbol/ticker
    
    返回值说明：

```
instrument_id:合约代码
last：最新成交价
best_ask:卖一价
best_bid:买一价
high_24h:24小时最高价
low_24h:24小时最低价
volume_24h:24小时成交量
timestamp:系统时间戳
```

    返回实例：
       
```
{
    "data":{
        "instrument_id":"btcusd",
        "last":"7047.5",
        "best_ask":"7048.0",
        "best_bid":"7046.5",
        "high_24h":"8037",
        "low_24h":"6380.5",
        "volume_24h":"32450014",
        "timestamp":"0"
    },
    "status":"ok",
    "err_code":"00000"
}
```
    
2.  获取BitGet合约深度信息

请求参数：

参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd
size | int |是|20



    请求：Get http://internal-capi.bitget.com/api/swap/v1/instruments/symbol//depth?size=20
    返回值说明：

```
asks :卖方深度
bids :买方深度
```

    返回实例：

```
{
    "data":{
        "asks":[
            [
                "6941.0",
                "9600",
                2
            ],
            [
                "6941.5",
                "270",
                2
            ]
        ],
         "bids":[
            [
                "6941.0",
                "9600",
                2
            ],
            [
                "6941.5",
                "270",
                2
            ]
        ],
        "timestamp":"1558096089132"
    },
    "status":"ok",
    "err_code":"00000"
}
```


3.  获取BitGet合约交易记录信息
  
请求参数：

参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd
limit | int |是|20

请求：Get http://internal-capi.bitget.com/api/swap/v1/instruments/symbol/trades?limit=20
    
返回值说明：

```
trade_id :成交Id
price :成交价格
size：成交数量
side：成交方向
timestamp：成交时间
instrument_id：合约代码
```

返回实例：

```
{
    "data":{
        "tradeApiDtos":[
            {
                "trade_id":"513258837944303615",
                "price":"7005.50",
                "size":"835",
                "side":"buy",
                "timestamp":"1558096363540",
                "instrument_id":"btcusd"
            }
        ]
    },
    "status":"ok",
    "err_code":"00000"
}
```
4.  获取BitGet合约指数信息
 
请求参数：

参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd 

请求：Get http://internal-capi.bitget.com/api/swap/v1/instruments/symbol/index
    
返回值说明：

``` 
index：现货指数价格
timestamp：系统时间戳
instrument_id：合约代码
```

返回实例：

```
{
    "data":{
        "instrument_id":"btcusd",
        "index":"7072.06",
        "timestamp":"1558097030906"
    },
    "status":"ok",
    "err_code":"00000"
}
```

5.  获取美元人民币汇率(无)
6.  获取交割预估价(无)
7.  获取BitGet合约K线信息

请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd 
start | String |是|开始时间 
end | String |是|结束时间 
granularity | String |是|粒度

请求：Get http://internal-capi.bitget.com/api/swap/v1/instruments/btcusd/candles?start=2019-05-01T04:12:12.000Z&end=2019-05-01T05:12:12.000Z&granularity=60
    
返回值说明：

```  
timestamp：系统时间戳 
low:最低价格
high:最高价格
open:开盘价格
close:收盘价格
volume:交易量(按张折算)
currency_volume:交易量（按币折算）
```

返回实例：

```
{
    "data":{
        "data":[
            [
                "1556687460000",
                "5315.5",
                "5315.5",
                "5315.5",
                "5315.5",
                "342",
                "0.064340137494"
            ],
            [
                "1556687520000",
                "5315.5",
                "5315.5",
                "5315.5",
                "5315.5",
                "290",
                "0.05455742653"
            ]
        ]
    },
    "status":"ok",
    "err_code":"00000"
}
```

8.  获取当前可用合约总持仓量

请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd  

请求：Get http://internal-capi.bitget.com/api/swap/v1/instruments/btcusd/open_interest
    
返回值说明：

```  
timestamp：系统时间戳 
amount:总持仓量 
instrument_id:合约代码
```

返回实例：

```
{
    "data":{
        "instrument_id":"btcusd",
        "amount":"8258.0000000000000000",
        "timestamp":"0"
    },
    "status":"ok",
    "err_code":"00000"
}
```

9.  获取合约最高限价和最低限价

请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd  

请求：Get http://internal-capi.bitget.com/api/swap/v1/instruments/btcusd/price_limit
    
返回值说明：

```  
timestamp：系统时间戳  
instrument_id:合约代码
highest：最高买价
lowest：最低卖价
```

返回实例：

```
{
    "data":{
        "instrument_id":"btcusd",
        "highest":"7316.62",
        "lowest":"6864.69",
        "timestamp":"1558097981714"
    },
    "status":"ok",
    "err_code":"00000"
}
```

10. 获取合约标记价格


请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd  

请求：Get http://internal-capi.bitget.com/api/swap/v1/instruments/symbol/mark_price
    
返回值说明：

```  
timestamp：系统时间戳  
instrument_id:合约代码
mark_price：标记价格 
```

返回实例：

```
{
    "data":{
        "instrument_id":"btcusd",
        "mark_price":"7109.17",
        "timestamp":"1558098078443"
    },
    "status":"ok",
    "err_code":"00000"
}
```
# 合约交易 API

```
用于BitGet快速进行合约交易
```
1. 获取BitGet合约账户信息(全仓)
    
请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---

请求：Get http://internal-capi.bitget.com/api/swap/v1/accounts?accesskey=ak3565fe42ed3d4d03&method=accounts&req_time=1558098686700&sign=83cb5eb84a7b6e3890abf77c8fa8c519
    
返回值说明：

```  
timestamp：系统时间戳  
instrument_id:合约代码
equity：账户权益
fixed_balance:逐仓账户余额
total_avail_balance:账户余额
margin:已用保证金
realized_pnl:已实现盈亏
unrealized_pnl:未实现盈亏
margin_frozen:开仓冻结保证金
margin_mode:仓位模式
```

返回实例：

```
{
    "data":{
        "info":[
            {
                "equity":"0.00000000",
                "fixed_balance":"0.00000000",
                "total_avail_balance":"0.00000000",
                "margin":"0",
                "realized_pnl":"0",
                "unrealized_pnl":"0",
                "instrument_id":"bchusd",
                "margin_frozen":"0",
                "timestamp":"1558098718494",
                "margin_mode":"fixed"
            },
            {
                "equity":"0.00000000",
                "fixed_balance":"0.00000000",
                "total_avail_balance":"0.00000000",
                "margin":"0.0000000000000000",
                "realized_pnl":"0.0000000000000000",
                "unrealized_pnl":"0",
                "instrument_id":"btcusd",
                "margin_frozen":"0.0000000000000000",
                "timestamp":"1558098718569",
                "margin_mode":"fixed"
            }
        ]
    },
    "status":"ok",
    "err_code":"00000"
}
```
2. 获取用户持仓获取BitGet合约账户信息 （全仓）

请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd  

请求：http://internal-capi.bitget.com/api/swap/v1/btcusd/position?accesskey=ak3565fe42ed3d4d03&method=position&req_time=1558099045557&sign=8b5d51f0f2d23f61709ed4be620a9789
    
返回值说明：

```  
timestamp：系统时间戳  
instrument_id:合约代码
liquidation_price：预估爆仓价
position:持仓数量
avail_position:可平数量
avg_cost:开仓平均价
leverage:杠杆
realized_pnl:已实现盈亏
side:方向
margin:
```

返回实例：

```
{
    "data":{
        "margin_mode":"fixed",
        "holding":[
            {
                "liquidation_price":"0.00",
                "position":"0",
                "avail_position":"0",
                "avg_cost":"0.00",
                "instrument_id":"btcusd",
                "leverage":"2",
                "realized_pnl":"0.00000000",
                "side":"long",
                "timestamp":"1557571623963",
                "margin":"0.0000000000000000"
            },
            {
                "liquidation_price":"0.00",
                "position":"0",
                "avail_position":"0",
                "avg_cost":"0.00",
                "instrument_id":"btcusd",
                "leverage":"2",
                "realized_pnl":"0.00000000",
                "side":"short",
                "timestamp":"1557571623963",
                "margin":"0.0000000000000000"
            }
        ]
    },
    "status":"ok",
    "err_code":"00000"
}
```
3. 合约下单


请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
instrument_id | String |是|btcusd 
client_oid | String |是|客户端请求标识  
size | String |是|下单数量  
type | String |是|1:开多 2:开空 3:平多 4:平空
match_price | String |是|限价还是市价
price | String |是|委托价格
order_type | String|是|0:普通，1：只做maker;2:全部成交或立即取消;3:立即成交并取消剩余




请求：POST http://internal-capi.bitget.com/api/swap/v1/order?sign=bb9c72e8b3fe8a4f066e8d629e29d8a9&req_time=1558099275296&accesskey=ak3565fe42ed3d4d03
    
返回值说明：

```  
client_oid：客户端请求标识  
order_id:订单号 
```

返回实例：

```
{
    "data":{
        "client_oid":"dxdanzi",
        "order_id":"513466539039522813"
    },
    "status":"ok",
    "err_code":"00000"
}
```
4. 获取BitGet合约交易历史（非个人）访问频率（无）
5. 批量下单

请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
instrument_id | String |是|btcusd 
client_oid | String |是|客户端请求标识  
size | String |是|下单数量  
type | String |是|1:开多 2:开空 3:平多 4:平空
match_price | String |是|限价还是市价
price | String |是|委托价格
order_type | String|是|0:普通，1：只做maker;2:全部成交或立即取消;3:立即成交并取消剩余

请求：POST http://internal-capi.bitget.com/api/swap/v1/orders?sign=7cd7ea462e1dbc3312639d855c201ef8&req_time=1558146239275&accesskey=ak899e552618ef4500
    
返回值说明：

```  
result：成交结果  
client_oid:客户端请求标识
order_id：成交订单Id 
```

返回实例：

```
{
    "result":true,
    "order_info":[
        {
            "result":true,
            "client_oid":"dxdanzi",
            "order_id":"513468410013679613"
        },
        {
            "result":true,
            "client_oid":"dxdanzi",
            "order_id":"513468410001096713"
        }
    ]
}
```
6. 取消合约订单


请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd  

请求：Get http://internal-capi.bitget.com/api/swap/v1/cancel_order/btcusd/502285028512759813?sign=9c6b152f61da109bbc41e128180e46f8&req_time=1558146612156&accesskey=ak899e552618ef4500
    
返回值说明：

```  
order_id：订单号  
client_oid:客户端标识
instrument_id：合约账户 
```

返回实例：

```
{
    "data":{
        "order_id":"513468410013679613",
        "client_oid":"dxdanzi",
        "instrument_id":"btcusd"
    },
    "status":"ok",
    "err_code":"00000"
}
```
7. 获取合约订单信息


请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd  
orderId | String |是|513468410013679613  


请求：Get http://internal-capi.bitget.com/api/swap/v1/orders/symbol/orderId ?accesskey=ak899e552618ef4500&method=getOrderDetail&req_time=1558148224422&sign=ee38a2fd36f6aca3e8886bbc31da038f
    
返回值说明：

```   
instrument_id:合约代码
size：委托数量 
filled_qty：成交数量 
fee：手续费 
order_id：订单号 
price：委托价格 
status：订单状态( -1:撤销成功 0:等待成交 1:部分成交 2:完全成交) 
type：1:开多 2:开空 3:平多 4:平空
```

返回实例：

```
{
    "data":{
        "instrument_id":"btcusd",
        "size":"12",
        "filled_qty":"0",
        "fee":"0",
        "order_id":"513468410013679613",
        "price":"12",
        "price_avg":"0",
        "status":"-1",
        "type":"1" 
    },
    "status":"ok",
    "err_code":"00000"
}
```
8. 获取订单列表


请求参数：
参数名	 | 参数类型	| 必填		|描述	
---|---|---|---
symbol | String |是|btcusd  
status | String |是|-1:已撤单，0:未成交，1:部分成交，2：完全成交， 3:未成交或部分成交，4：已撤单或完全成交
from | String |是|from 和to主要是组成查第几页的数据
to | String |是|from 和to主要是组成查第几页的数据  
limit | String |是|每页数量  



请求：Get http://internal-capi.bitget.com/api/swap/v1/orders/symbol?accesskey=ak899e552618ef4500&from=null&limit=5&method=orders&req_time=1558148543438&sign=55820582491bb5549ef717a0c1d8b9da&status=-1&to=5
    
返回值说明：

```  
instrument_id:合约代码
size：委托数量 
filled_qty：成交数量 
fee：手续费 
order_id：订单号 
price：委托价格 
status：订单状态( -1:撤销成功 0:等待成交 1:部分成交 2:完全成交) 
type：1:开多 2:开空 3:平多 4:平空
```

返回实例：

```
{
    "data":{
        "list":[
            {
                "size":"300",
                "filled_qty":"7",
                "fee":"0.000000342198",
                "order_id":"504480715782488013",
                "price":"5114",
                "price_avg":"5114",
                "status":"-1",
                "type":"1" 
            },
            {
                "size":"12",
                "filled_qty":"0",
                "fee":"0",
                "order_id":"503112784146333613",
                "price":"12",
                "price_avg":"0",
                "status":"-1",
                "type":"1" 
            }
        ]
    },
    "status":"ok",
    "err_code":"00000"
}
```
 




