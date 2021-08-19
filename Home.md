
# 这是对sdk中各个接口响应参数的说明

## 注意事项:第12个接口回调中,如果第一次回调失败则会回调三次,三次以后不再回调,接受到回调以后请回应"code:200",否则认为回调失败

## 1.获取币种列表

### 该接口可以不调用,在sdk中已经封装为枚举,参见CoinNameEnum.java

**响应参数**:


| 参数名称 | 参数说明 | 类型 | 
| -------- | -------- | ----- |
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|&emsp;&emsp;coinCode|币种代码|string||
|&emsp;&emsp;coinName|币种名称|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": [
		{
			"coinCode": "",
			"coinName": ""
		}
	],
	"msg": ""
}
```

## 2.获取法币列表

### 该接口可以不调用,在sdk中已经封装为枚举,参见CurrencyCodeEnum.java

**响应参数**:


| 参数名称 | 参数说明 | 类型 | 
| -------- | -------- | ----- |
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|&emsp;&emsp;currency|简称|string||
|&emsp;&emsp;isDefault|是否默认 0否 1是|integer(int32)||
|&emsp;&emsp;name|名称|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": [
		{
			"currency": "",
			"isDefault": 0,
			"name": ""
		}
	],
	"msg": ""
}
```



## 3.获取币种汇率


**请求参数**

| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 |
| -------- | -------- | ----- | -------- | -------- | 
|&emsp;&emsp;coinName|币种,可用值:BTC,ETH,TRX,USDT||false|枚举CoinNameEnum||
|&emsp;&emsp;currency|法币||false|枚举CurrencyCodeEnum||

**请求示例**:

```javascript
       BaseVo<CoinPriceResponse> baseVo = PaymentInfo.getCoinPrice(CoinNameEnum.USDT,CurrencyCodeEnum.CNY);
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```

**响应参数**:


| 参数名称 | 参数说明 | 类型 |
| -------- | -------- | ----- |
|&emsp;&emsp;price|价格|string||



**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"amount": "",
		"coinName": "",
		"currency": "",
		"money": "",
		"payType": "",
		"price": ""
	},
	"msg": ""
}
```



## 4.付款

### orderNo,orderType,subject为必传,orderType为BY_AMOUNT,参数coinName和amount为必传,orderType为BY_MONEY,参数currency和money为必传,merchantUser为用户唯一识别,不传就是临时用户,返回参数orderInfoUrl是给接入我们h5页面的人用到的,其他人可以忽略

**请求参数**

| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | 
| -------- | -------- | ----- | -------- | -------- | 
|&emsp;&emsp;amount|数量(数量购买时需要)||false|string||
|&emsp;&emsp;body|商品描述信息【长度10到100】||false|string||
|&emsp;&emsp;coinName|币种(数量购买时需要)【长度3到4】||false|枚举类型CoinNameEnum||
|&emsp;&emsp;currency|法币(法币购买时需要:人民币CNY,美元USD)【长度3】||false|枚举类型CurrencyCodeEnum||
|&emsp;&emsp;description|附加说明【长度10到50】||false|string||
|&emsp;&emsp;merchantUser|商家用户【长度大于1】||false|string||
|&emsp;&emsp;money|金额(法币购买时需要)||false|string||
|&emsp;&emsp;orderNo|订单号【长度10到30】||true|string||
|&emsp;&emsp;orderType|订单类型,可用值:BY_AMOUNT,BY_MONEY||true|枚举类型OrderTypeCodeEnum||
|&emsp;&emsp;subject|商品标题||true|string||

**请求示例**:

```javascript
        String orderNo = "SJDD" + String.valueOf(System.currentTimeMillis());
        BaseVo<PayResponseData> baseVo = PaymentInfo.pay("","", CoinNameEnum.USDT, CurrencyCodeEnum.CNY, "17788888888", orderNo,
                "我要买币的", "", "", OrderTypeCodeEnum.BY_AMOUNT);
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```


**响应参数**:


| 参数名称 | 参数说明 | 类型 | 
| -------- | -------- | ----- |
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|&emsp;&emsp;orderCode|服务订单号|string||
|&emsp;&emsp;orderInfoUrl|h5url|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"orderCode": ""
                "orderInfoUrl":""
	},
	"msg": ""
}
```



## 5.获取订单信息

**请求参数**

| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | 
| -------- | -------- | ----- | -------- | -------- |
|&emsp;&emsp;orderCode|订单号【长度20到50】||true|string||


**请求示例**
```javascript
        BaseVo<OrderInfoResponseData> baseVo = PaymentInfo.getOrderInfo("ZF202108031533160485277800");
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```
**响应参数**:


| 参数名称 | 参数说明 | 类型 | 
| -------- | -------- | ----- |
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|
|&emsp;&emsp;amount|订单数量|string||
|&emsp;&emsp;amountPaid|支付数量|string||
|&emsp;&emsp;amountRefunded|已退数量|string||
|&emsp;&emsp;amountSettle|结算数量|string||
|&emsp;&emsp;appId|应用id|string||
|&emsp;&emsp;body|商品描述信息|string||
|&emsp;&emsp;code|订单号|string||
|&emsp;&emsp;coinName|币种名称|string||
|&emsp;&emsp;currency|法币简称|string||
|&emsp;&emsp;description|订单附加说明|string||
|&emsp;&emsp;expireTime|订单超时时间|string(date-time)||
|&emsp;&emsp;feeRate|手续费费率|string||
|&emsp;&emsp;merchantName|商家名称|string||
|&emsp;&emsp;money|订单金额|string||
|&emsp;&emsp;orderNo|商户订单号|string||
|&emsp;&emsp;orderTime|下单时间|string(date-time)||
|&emsp;&emsp;orderType|订单类型|string||
|&emsp;&emsp;paid|是否已付款|boolean||
|&emsp;&emsp;paidTime|付款完成时间|string(date-time)||
|&emsp;&emsp;paymentInfo|支付详情|array|ChainCoinResp|
|&emsp;&emsp;&emsp;&emsp;chainInfos|链信息|array|PaidPaymentResp|
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;address|地址|string||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;amount|数量|string||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;chainCoinCode|链币种代码|string||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;chainCoinName|链币种名称|string||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;isDefault|是否默认 0否 1是|integer||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;paymentStatus|支付状态 0否 1是|integer||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;price|价格|string||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;protocolName|协议名称|string||
|&emsp;&emsp;&emsp;&emsp;coinName|币种名称|string||
|&emsp;&emsp;&emsp;&emsp;isDefault|是否默认 0否 1是|integer||
|&emsp;&emsp;refunded|是否存在退款信息，无论退款是否成功。|boolean||
|&emsp;&emsp;reversed|订单是否撤销|boolean||
|&emsp;&emsp;settleTime|订单清算时间|string(date-time)||
|&emsp;&emsp;subject|商品标题|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"amount": "",
		"amountPaid": "",
		"amountRefunded": "",
		"amountSettle": "",
		"appId": "",
		"body": "",
		"code": "",
		"coinName": "",
		"currency": "",
		"description": "",
		"expireTime": "",
		"feeRate": "",
		"merchantName": "",
		"money": "",
		"orderNo": "",
		"orderTime": "",
		"orderType": "",
		"paid": true,
		"paidTime": "",
		"paymentInfo": [
			{
				"chainInfos": [
					{
						"address": "",
						"amount": "",
						"chainCoinCode": "",
						"chainCoinName": "",
						"isDefault": 0,
						"paymentStatus": 0,
						"price": "",
						"protocolName": ""
					}
				],
				"coinName": "",
				"isDefault": 0
			}
		],
		"refunded": true,
		"reversed": true,
		"settleTime": "",
		"subject": ""
	},
	"msg": ""
}
```



## 6.获取支付信息


### chainCoinCode可以不传,如需要传则是接口5返回的参数chainCoinCode

**请求参数**


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | 
| -------- | -------- | ----- | -------- | -------- |
|&emsp;&emsp;chainCoinCode|链币种代码【长度4】||false|string||
|&emsp;&emsp;coinName|币种名称,可用值:BTC,ETH,TRX,USDT||true|枚举类型,CoinNameEnum||
|&emsp;&emsp;orderCode|订单号【长度10到30】||true|string||

**请求示例**

```javascript
        BaseVo<PaymentInfoResponseData> baseVo =  PaymentInfo.getPaymentInfo(CoinNameEnum.USDT,"0004" ,"ZF202107280739365664124421");
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```

**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|PaymentInfoResp|PaymentInfoResp|
|&emsp;&emsp;address|地址|string||
|&emsp;&emsp;amount|数量|string||
|&emsp;&emsp;chainCoinCode|链币种代码|string||
|&emsp;&emsp;chainCoinName|链币种名称|string||
|&emsp;&emsp;isDefault|是否默认 0否 1是|integer(int32)||
|&emsp;&emsp;paymentMethods|支付方式|array|PaymentMethodResp|
|&emsp;&emsp;&emsp;&emsp;channelList|币种支付方式|array|PaymentChannelResp|
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;icon|图标|string||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;link|链接|string||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;name|名称|string||
|&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;remark|说明|string||
|&emsp;&emsp;&emsp;&emsp;paymentMethodCode|支付方式代码|string||
|&emsp;&emsp;&emsp;&emsp;paymentMethodName|支付方式名称|string||
|&emsp;&emsp;paymentStatus|支付状态 0否 1是|integer(int32)||
|&emsp;&emsp;price|价格|string||
|&emsp;&emsp;protocolName|协议名称|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"address": "",
		"amount": "",
		"chainCoinCode": "",
		"chainCoinName": "",
		"isDefault": 0,
		"paymentMethods": [
			{
				"channelList": [
					{
						"icon": "",
						"link": "",
						"name": "",
						"remark": ""
					}
				],
				"paymentMethodCode": "",
				"paymentMethodName": ""
			}
		],
		"paymentStatus": 0,
		"price": "",
		"protocolName": ""
	},
	"msg": ""
}
```



## 7.取消


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 |
| -------- | -------- | ----- | -------- | -------- | 
|&emsp;&emsp;orderCode|订单编号【长度10到50】||true|string|

**请求示例**:


```javascript
      BaseVo<PayResponseData> baseVo =  PaymentInfo.cancleOrder("ZF2021072611592641684287991");
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```
**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|OrderCancelReq|OrderCancelReq|
|&emsp;&emsp;orderCode|订单编号【长度10到50】|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"orderCode": ""
	},
	"msg": ""
}
```



## 8.退款

### refundType为NEW_ADDRESS时参数address为必传,refundType为OLD_ADDRESS时参数address可以不传

**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|refundReq|refundReq|body|true|RefundReq|RefundReq|
|&emsp;&emsp;address|退款地址【长度5到50】||true|string||
|&emsp;&emsp;amount|退款数量【长度1到50】||true|string||
|&emsp;&emsp;orderCode|订单编号【长度5到50】||true|string||
|&emsp;&emsp;refundType|退款类型,可用值:NEW_ADDRESS,OLD_ADDRESS||true|枚举RefundType||
|&emsp;&emsp;remark|备注【长度大于2】||true|string||

**请求示例**:


```java
 BaseVo<RefundResponseData> baseVo = PaymentInfo.refund(RefundType.NEW_ADDRESS,"TEQrvHyU54YibVHMGb7475n8y3mXBofaaR", "15.8", "ZF202107291547355277965323", "退1个啦啦啦");
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|RefundResp|RefundResp|
|&emsp;&emsp;orderCode|订单号|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"orderCode": ""
	},
	"msg": ""
}
```



## 9.获取退款信息


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|refundsReq|refundsReq|body|true|RefundsReq|RefundsReq|
|&emsp;&emsp;orderCode|订单编号【长度20到50】||true|string||

**请求示例**:


```java
        BaseVo<RefundInfoResponseData> baseVo = PaymentInfo.getRefunds("ZF202107280739365664124421");
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```
**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|array|RefundListResp|
|&emsp;&emsp;address|地址|string||
|&emsp;&emsp;amount|退款数量|string||
|&emsp;&emsp;orderCode|主订单号|string||
|&emsp;&emsp;refundCode|退款单号|string||
|&emsp;&emsp;refundStatus|退款状态 0进行中 1成功 2失败|integer(int32)||
|&emsp;&emsp;remark|备注|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": [
		{
			"address": "",
			"amount": "",
			"orderCode": "",
			"refundCode": "",
			"refundStatus": 0,
			"remark": ""
		}
	],
	"msg": ""
}
```



## 10.查询币种链信息

**请求示例**:


```java
       BaseVo<CoinChainCodeResp> baseVo = PaymentInfo.getCoinChainCodes(CoinNameEnum.USDT);
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```


**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|&emsp;&emsp;coinName|币种名称,可用值:BTC,ETH,TRX,USDT||true|枚举CoinNameEnum||

**响应参数**:

| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|array|ChainCoinsResp|
|&emsp;&emsp;chainCoinCode|链币种代码|string||
|&emsp;&emsp;chainCoinName|链币种名称|string||
|&emsp;&emsp;protocolCode|协议代码|string||
|&emsp;&emsp;protocolName|协议名称|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": [
		{
			"chainCoinCode": "",
			"chainCoinName": "",
			"protocolCode": "",
			"protocolName": ""
		}
	],
	"msg": ""
}
```



## 11.提币


### 当orderType为BY_AMOUNT时amount为必传参数,当orderType为BY_MONEY时money和currency为必传参数,参数protocolName为接口10返回的参数协议名称

**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | schema |
| -------- | -------- | ----- | -------- | -------- | ------ |
|&emsp;&emsp;address|地址||true|string||
|&emsp;&emsp;amount|数量||false|string||
|&emsp;&emsp;coinName|币种,可用值:BTC,ETH,TRX,USDT||true|枚举CoinNameEnum||
|&emsp;&emsp;currency|法币||false|枚举CurrencyCodeEnum||
|&emsp;&emsp;merchantUser|商家用户【长度10到20之间】||true|string||
|&emsp;&emsp;money|金额||false|string||
|&emsp;&emsp;protocolName|协议名称||true|string||
|&emsp;&emsp;orderNo|订单号【长度10到30】||true|string||
|&emsp;&emsp;orderType|订单类型,可用值:BY_AMOUNT,BY_MONEY||true|枚举OrderTypeCodeEnum||

**请求示例**:


```java
        String orderNo = "SHYH" + String.valueOf(System.currentTimeMillis());
        BaseVo<WithdrawResponse> baseVo = PaymentInfo.withdraw("ERC20","0x5e725D789ab3552c6D0f60ee0057b5626629D4C5", "5", CoinNameEnum.USDT, orderNo, orderNo,"500",OrderTypeCodeEnum.BY_AMOUNT,CurrencyCodeEnum.CNY);
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```


**响应参数**:


| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|WithdrawalResp|WithdrawalResp|
|&emsp;&emsp;orderCode|订单编号|string||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {
		"orderCode": ""
	},
	"msg": ""
}
```



## 12.补单



**请求参数**:


| 参数名称 | 参数说明 | 请求类型    | 是否必须 | 数据类型 | 
| -------- | -------- | ----- | -------- | -------- | 
|&emsp;&emsp;orderCode|订单号||true|string||
|&emsp;&emsp;remark|备注||true|string||


**请求示例**:


```javascript
  BaseVo<MakeUpResponse> baseVo = PaymentInfo.maleUp("需要补单","ZF202107281302375977458662");
        if (baseVo.getCode() == 200) {
            System.out.println("-------------------------" + baseVo.getData().toString());
        }else {
            System.out.println(baseVo.getCode() + "-------------------------" + baseVo.getMsg());
        }
```


**响应参数**:


| 参数名称 | 参数说明 | 类型 | 
| -------- | -------- | ----- |
|code|返回标记：成功标记=200，失败标记=500|integer(int32)|integer(int32)|
|data|数据|object||
|msg|返回信息|string||


**响应示例**:
```javascript
{
	"code": 0,
	"data": {},
	"msg": ""
}
```

## 13.回调验证

### 用户付款,用户提币和补单是有回调的,sdk提供一个方法来验证回调,需要传入接口的body体和header中的参数,header参数获取方法,回调类型以及对应参数请见下面

**header中参数获取和使用示例**
```java
    @ApiOperation(value = "回调", notes = "回调")
    @RequestMapping(value = "/payCallBack", method = RequestMethod.POST)
    public Map<String, Object> payCallBack(HttpServletRequest request) {


        String headString = request.getHeader("X-Merchant-sign");
        String bodyString = HttpContextUtils.getBodyString(request);
       

        PaymentInfo.verifySignAndGetResult(headString, bodyString, new CallBackListener<PaymentCallBackResponse>() {
            @Override
            public void onFinish(PaymentCallBackResponse paymentCallBackResponse) {
                System.out.println("充值回调:" + paymentCallBackResponse.toString());
            }

            @Override
            public void onError(int i, String s) {
                System.out.println("充值回调报错:" + "i = " + i + ",s = " + s);

            }
        }, new CallBackListener<UserWithdrawCallBackResponse>() {
            @Override
            public void onFinish(UserWithdrawCallBackResponse userWithdrawCallBackResponse) {
                System.out.println("提币回调:" + userWithdrawCallBackResponse.toString());
            }

            @Override
            public void onError(int i, String s) {
                System.out.println("提币回调报错:" + "i = " + i + ",s = " + s);
            }
        }, new CallBackListener<MakeUpCallBackResponse>() {
            @Override
            public void onFinish(MakeUpCallBackResponse makeUpCallBackResponse) {
                System.out.println("补单回调:" + makeUpCallBackResponse.toString());
                System.out.println(LocalDateTime.now());
            }

            @Override
            public void onError(int i, String s) {
                System.out.println("补单回调报错:" + "i = " + i + ",s = " + s);
            }
        });

        Map<String, Object> map = new HashMap<>();
        map.put("code", 200);
        map.put("message", "success");
        return map;
    }
```

**回调类型1:充值回调**

| 参数名称 | 参数说明 | 类型 | 
| -------- | -------- | ----- |
|&emsp;&emsp;address|地址|string||
|&emsp;&emsp;amountPaid|支付数量|string||
|&emsp;&emsp;coinName|币种名称|string||
|&emsp;&emsp;money|支付金额|string||
|&emsp;&emsp;orderCode|支付订单号|string||
|&emsp;&emsp;orderType|订单类型|string||
|&emsp;&emsp;paymentStatus|支付状态 0未付款 1正常付款 2多付 3少付|integer(int32)||
|&emsp;&emsp;price|价格|string||
|&emsp;&emsp;protocolName|协议名称|string||
|&emsp;&emsp; hashId |交易哈希|string||
|&emsp;&emsp;result|结果 true成功 false失败|boolean||
|&emsp;&emsp; hashId |交易哈希|string||
|&emsp;&emsp;orderNo|商户订单号|string||

**回调类型2:补单回调**

| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|&emsp;&emsp;orderCode|支付订单号|string||
|&emsp;&emsp;orderType|订单类型|string||
|&emsp;&emsp;coinName|币种名称|string||
|&emsp;&emsp;protocolName|协议名称|string||
|&emsp;&emsp;price|价格|string||
|&emsp;&emsp;address|地址|string||
|&emsp;&emsp;amountPaid|支付数量|string||
|&emsp;&emsp;money|支付金额|string||
|&emsp;&emsp;paymentStatus|支付状态 0未付款 1正常付款 2多付 3少付|integer(int32)||
|&emsp;&emsp;orderNo|商户订单号|string||

**回调类型3:提币回调**

| 参数名称 | 参数说明 | 类型 | schema |
| -------- | -------- | ----- |----- | 
|&emsp;&emsp;orderCode|支付订单号|string||
|&emsp;&emsp;orderType|订单类型|string||
|&emsp;&emsp;coinName|币种名称|string||
|&emsp;&emsp;address|地址|string||
|&emsp;&emsp;amount|数量|string||
|&emsp;&emsp;price|价格|string||
|&emsp;&emsp;money|支付金额|string||
|&emsp;&emsp;currency|法币标识|string||
|&emsp;&emsp;hashId |交易哈希|string||
|&emsp;&emsp;result|结果 true成功 false失败|boolean||
|&emsp;&emsp;orderNo|商户订单号|string||

