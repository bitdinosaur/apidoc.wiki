# Rate Limit

目前，每个用户通过API操作时，每秒调用不超过5次。如果一个用户申请了多个API Key，则所有API Key的次数都会被计算到该用户名下。

调用公开API（/v1/common/*）和市场行情API（/v1/market/*）不计入限速。

当达到限速后，API将返回HTTP 429状态码。
