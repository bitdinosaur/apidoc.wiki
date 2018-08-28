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

## SDK

直接通过原始https调用API，需要自己构造签名，解析返回JSON等，工作量繁琐。因此，我们提供了常用语言的SDK，方便调用。

### Python SDK

感谢热心网友XXX

### Java SDK

感谢热心网友XXX
