# 调用API

## 概述

API请求分为GET和POST，GET请求的参数以URL参数传递，POST请求没有URL参数，POST请求的内容为JSON，GET和POST请求的返回内容均为JSON。

API域名为`api.omegax.com`，仅支持https方式。

### 签名

对交易相关API，需要对API进行签名。API签名是为了验证调用方用户身份。具体签名算法请参考[API签名](API签名)。

## 常用API

### GET /v1/common/trades

返回系统支持的所有币种和交易对信息。

返回示例：

```
{
  "currencies": [
    {
      "name": "BTC",
      "meta": {}
    },
    {
      "name": "ETH",
      "meta": {}
    },
    {
      "name": "USDT",
      "meta": {}
    }
  ],
  "symbols": [
    {
      "name": "BTC_USDT",
      "baseName": "BTC"
      "baseScale": 4,
      "baseMinimum": 0.0001,
      "quoteName": "USDT",
      "quoteScale": 2,
      "quoteMinimum": 0.01,
      "startTime": 0,
      "endTime": 0,
      "meta": {}
    },
    {
      "name": "ETH_USDT",
      "baseName": "ETH",
      "baseScale": 4,
      "baseMinimum": 0.0001,
      "quoteName": "USDT",
      "quoteScale": 2,
      "quoteMinimum": 0.01,
      "startTime": 0,
      "endTime": 0,
      "meta": {}
    }
  ]
}
```

### GET /v1/common/timestamp

返回系统当前时间戳（毫秒数）。

返回示例：

```
{
  "timestamp": 1535430278573
}
```

### GET /v1/market/prices

获取市场所有交易对的基本行情信息。

返回示例：

```
{
  "BTC_USDT": [1535344258301, 6687.4067, 6759.0835, 6669.4434, 6726.3267, 9017.11],
  "ETH_USDT": [1535344258301, 278.8807, 280.101, 275.4674, 277.388, 106397.914]
}
```

每一行代表最近24小时的：时间戳，开盘价，最高价，最低价，收盘价，成交量。

### GET /v1/market/{SYMBOL}

获取指定市场深度。

例如：`GET /v1/market/BTC_USDT`返回示例：

```
{
  "symbol": "BTC_USDT",
  "timestamp": 1535430330596,
  "price": 6723.7562,
  "buyOrders": [
    { "price": 6723.4663, "amount": 0.0486 },
    { "price": 6720.6999, "amount": 0.0058 },
    { "price": 6720.6210, "amount": 0.0068 },
    { "price": 6720.0733, "amount": 0.0061 },
    { "price": 6717.4436, "amount": 0.0484 },
    ...
  ],
  "sellOrders": [
    { "price": 6724.8725, "amount": 0.0262 },
    { "price": 6725.2993, "amount": 0.0268 },
    { "price": 6725.6498, "amount": 0.0271 },
    { "price": 6725.6535, "amount": 0.0212 },
    { "price": 6725.7546, "amount": 0.0284 },
    ...
  ]
}
```

### GET /v1/market/bars/{SYMBOL}/{TYPE}

获取指定交易对的指定K线。

例如，请求BTC_USDT交易对的1分钟K线：`GET /v1/market/bars/BTC_USDT/K_1_MIN`，返回示例：

```
{
  "bars": [
    [1535344500000, 6690.0766, 6696.1357, 6680.2549, 6687.4420, 13.7696],
    [1535344560000, 6689.8314, 6696.6803, 6677.1372, 6686.6302, 8.7041],
    [1535344620000, 6688.4312, 6701.7598, 6675.6405, 6695.6757, 8.5562],
    [1535344680000, 6695.2562, 6702.1783, 6681.4116, 6694.9348, 9.5551],
    [1535344740000, 6691.4441, 6708.8478, 6680.4129, 6694.2624, 11.6569],
    ...
  ]
}
```

每一行代表一个K线的：时间戳，开盘价，最高价，最低价，收盘价，成交量。

可用K线类型：

* K_1_SEC：每秒钟K线
* K_1_MIN：每分钟K线
* K_1_HOUR：每小时K线
* K_1_DAY：每日K线

### GET /v1/user/accounts

获取当前用户的账户信息，返回示例：

```
{
  "accounts": [
    {
      "currency": "BTC",
      "available": 2.1103, // 可用数量
      "frozen": 0.1209, // 冻结数量
      "locked": 0 // 锁定数量
    },
    {
      "currency": "ETH",
      "available": 9.8464,
      "frozen": 0,
      "locked": 0
    },
    {
      "currency": "USDT",
      "available": 1200.00,
      "frozen": 0,
      "locked": 0
    }
  ]
}
```

其中，每个币种的可用指可用于下单的数量，冻结是因买卖冻结的数量，锁定是暂时无法使用的数量。

### GET /v1/trade/orders/{ID}

获取指定ID的订单信息。例如：`GET /v1/trade/orders/5124499`，返回示例：

```
{
  "id": 5124499, // 订单ID
  "status": "FULLY_FILLED", // 订单状态
  "userId": 10909, // 订单用户ID，即发起API请求的用户ID
  "source": "WEB", // 订单来源，可选，常见值WEB, APP, API
  "symbol": "BTC_USDT", // 交易对
  "type": "BUY_LIMIT", // 订单类型：BUY_LIMIT=限价买，SELL_LIMIT=限价卖，BUY_MARKET=市价买，SELL_MARKET=市价卖
  "price": 6722.2822, // 买入/卖出价格，注意：对于市价买price是购买总金额，对于市价卖price总是0
  "amount": 0.12, // 买入/卖出数量，注意：对于市价买amount总是0
  "filledAmount": 0.12, // 当前已买到/卖出数量
  "fee": 0.00012, // 当前已收取的手续费
  "createdAt": 1535431374733,
  "updatedAt": 1535431375968
}
```

订单状态包括：

* SUBMITTED: 订单已提交，该状态很短暂，将很快进入SEQUENCED状态；
* SEQUENCED: 订单已被定序，正在等待成交或已部分成交（通过filledAmount判断）；
* FULLY_FILLED: 订单已完全成交；
* FULLY_CANCELLED: 订单已被完全取消；
* PARTIAL_CANCELLED: 订单部分成交后被取消。

订单的最终状态仅限FULLY_FILLED、FULLY_CANCELLED、PARTIAL_CANCELLED。

### GET /v1/trade/orders

获取已有的订单列表。参数包括：

* symbol：可选，只返回指定交易对的订单；
* limit：可选，最多返回的订单数量，默认100；
* offsetId：可选，返回小于指定ID的订单，用于分页。

例如，返回最近20个BTC_USDT的订单：`GET /v1/trade/orders?symbol=BTC_USDT&limit=20`。返回示例：

```
{
  "orders": [  
    { order1信息 },
    { order2信息 },
    { order3信息 },
    ...
  ]
}
```

### POST /v1/trade/orders

创建一个新订单。例如，创建一个限价买单的POST内容：

```
{
  "type": "BUY_LIMIT", // 订单类型
  "symbol": "BTC_USDT", // 交易对
  "price": 6722.2822, // 订单价格
  "amount": 0.12 // 订单数量
}
```

创建一个限价卖单的POST内容：

```
{
  "type": "SELL_LIMIT", // 订单类型
  "symbol": "BTC_USDT", // 交易对
  "price": 6722.2822, // 订单价格
  "amount": 0.12 // 订单数量
}
```

创建一个市价买单的POST内容：

```
{
  "type": "BUY_MARKET", // 订单类型
  "symbol": "BTC_USDT", // 交易对
  "price": 120000 // 买入金额
}
```

创建一个市价卖单的POST内容：

```
{
  "type": "SELL_MARKET", // 订单类型
  "symbol": "BTC_USDT", // 交易对
  "amount": 0.12 // 卖出数量
}
```

### POST /v1/trade/orders/{ID}/cancel

取消指定ID的订单。POST数据可为空。

注意：取消是否成功取决于目标订单的状态。目标订单状态为SEQUENCED时可成功取消，成功取消后的订单状态为PARTIAL_CANCELLED或FULLY_CANCELLED。
