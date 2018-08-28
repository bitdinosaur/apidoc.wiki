# API签名

## API Key和API Secret

用户可以申请API Key和API Secret。Key和Secret均为随机字符构成的字符串串。

## 签名请求

要对一个HTTP请求进行签名，需要以下步骤：

1. 准备一个byte缓冲区作为待签名的payload

2. 将每一行添加至缓冲区

例如，对于GET请求：`https://api.omegax.com/orders?id=12345&filter=byName`:

```
GET\n
api.omegax.com\n
/orders\n
filter=byName&id=12345\n
API-KEY: AbC123XyZ\n
API-SIGNATURE-METHOD: HmacSHA256\n
API-SIGNATURE-VERSION: 1\n
API-TIMESTAMP: 1234500000\n
```

对于POST请求，如果有body，还需要把body附加到最后：

```
POST\n
api.omegax.com\n
/orders\n
\n
API-KEY: AbC123XyZ\n
API-SIGNATURE-METHOD: HmacSHA256\n
API-SIGNATURE-VERSION: 1\n
API-TIMESTAMP: 1234500000\n
posted binary data...
```

通过API Secret计算该payload的HmacSHA256：

```
signature = HmacSHA256(payload, apiSecret)
```

将计算结果以`API-SIGNATURE: abc123ff0011...`添加到Header。

## 注意事项

请求方法必须是`GET`或`POST`，需要全部大写。

域名：全部小写。

路径：大小写敏感，注意结尾没有`?`

请求参数：

首先，构造一个List，类似：`['key1=value1', 'key2=value2', 'key3=xxx']`，并对List排序；

将排序后的List构造为`key1=value1&key2=value2`，注意Key和Value均大小写敏感，并且，Value*不要*进行URL编码。

注意：对于POST请求，通常没有参数，需要添加一个空行。

请求头：

所有以`API-`开头的Header都必须被包含至payload中。

API-Key: `<你的API Key>`, 必须；
API-Signature-Method: HmacSHA256. 必须是`HmacSHA256`；
API-Signature-Version: 1. 必须是`1`；
API-Timestamp: 123000000. 必须，以毫秒整数表示的时间戳；
API-Unique-ID: `any-unique-string`, 可选, 1～40个字符构成的随机字符串，推荐UUID或者时间戳+随机数。

请求头名称必须全部大写，请求头的值是大小写敏感的。

每行以`\n`结束，不是`\r\n`。

如果是POST请求，且含有body，注意附加body后不要添加`\n`。
