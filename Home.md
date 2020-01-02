### 一个开源的钱包生成app
https://github.com/allanclempe/ether-wallet-flutter

### 小白健康SHT智能合约
主网地址：0x3d9c6c5a7b2b2744870166eac237bd6e366fa3ef

### 一个flutter钱包课程
http://xc.hubwiz.com/course/5d0f51ba574541f94050cf4e

### 产品原型地址
https://org.modao.cc/app/e30cfca2a7bbd116bf20d986b4d2d828
### 产品流程图
https://www.processon.com/colla

### 合约地址
```

contract YouWalletToken address: 0x58071a19e2189B9C13aE9d5F9eba71406222105f
contract Proxy address: 0xB720Af17388207C2616496CCa6150947b36a7957
contract HybridExchange address: 0xC34528755ACBcf1872FeE04c5Cf4BbE112cdafA2
contract TempMatch address: 0x3762fF9389feaE5C7C00aC765C1f0056f9B53eCB

contract tokena address: 0x6C3118c39FAB22caF3f9910cd054F8ea435B5FFB
contract tokenb address: 0xe898663A2CbDf7a371bB4B6a5dd7aC93d4505C9a
contract tokenc address: 0xEAB3A69a992aeC845099717B148DC1995DD57685
contract tokend address: 0x2e01154391F7dcBf215c77DBd7fF3026Ea7514ce

```

### 种子用户钱包地址
```
@zhaobinglong 0xAB890808775D51e9bF9fa76f40EE5fff124deCE5
```

### 接口
```


-------------------------------------------------------------------------
结构体
-------------------------------------------------------------------------

/* 交易签名数据
 * config: 包含签名v和签名方法（各占以1个字节, 其它字节缺省）
 * r: 签名r
 * s: 签名s
 * */
struct OrderSignature {
    bytes32 config;
    bytes32 r;
    bytes32 s;
}

/* 订单参数
 * trader: taker 地址
 * baseTokenAmount: 交易token的数量
 * quoteTokenAmount: 报价token的数量
 * gasTokenAmount: 交易费用token的数量，一般默认0
 * data: 交易参数的设置, 包含hydro版本号、交易买卖标志等, 生成方式参见接口getConfigData
 * signature: 交易签名数据, 包含签名的vrs, 以及签名方法, 生成方式参见接口 getConfigSignature
 */
struct OrderParam {
    address trader;
    uint256 baseTokenAmount;
    uint256 quoteTokenAmount;
    uint256 gasTokenAmount;
    bytes32 data;
    OrderSignature signature;
}

/* 订单地址集合
 * baseToken: 交易token的合约地址
 * quoteToken: 报价token的合约地址
 * relayer: 交易费用接收账户地址
 * */
struct OrderAddressSet {
    address baseToken;
    address quoteToken;
    address relayer;
}


/* 订单信息
 * order: 订单参数
 * filled: 订单匹配额(已匹配的交易token的数量)
 * next: 该订单的下一个订单的哈希值
 * */
struct QueueElem {
    OrderParam order;
    uint256 filled;
    bytes32 next;
}

/* 队列信息
 * elems: 订单队列QueueElem
 * start: 订单队列中第一个订单的订单哈希值
 * end: 订单队列中最后一个订单的订单哈希值
 *
 * 说明，该结构配合sellQueue和buyQueue可以获得卖单和买单的完整队列。
 */
struct Queue{
    mapping(bytes32 => QueueElem) elems;
    bytes32 start;
    bytes32 end;
}

-------------------------------------------------------------------------
接口
-------------------------------------------------------------------------

/* 发起订单
 * takerOrderParam: 订单参数
 * orderAddressSet: 订单地址集合
 * */
function takeOrder(OrderParam takerOrderParam, OrderAddressSet orderAddressSet);

/* 获取订单相关hash值
 * orderParam: 订单参数
 * orderAddressSet: 订单地址集合
 *
 * 返回值
 * bq_hash: base-token/quote-token 哈希值
 * od_hash: 订单哈希值
 * */
function getBQODHash(OrderParam orderParam, OrderAddressSet orderAddressSet);

/* 获取订单信息
 * bq_hash: base-token/quote-token 哈希值
 * od_hash: 订单哈希值
 * is_sell: true 为卖单，false为买单
 *
 * 返回值：
 * 订单信息 QueueElem(参考该结构体)
 * */
function getOrderInfo(bytes32 bq_hash, bytes32 od_hash, bool is_sell);

/* 获取卖单队列
 * bq_hash: base-token/quote-token 哈希值
 *
 * 返回值:
 * 队列信息 Queue(参考该结构体)
 */
function sellQueue(bytes32 bq_hash);

/* 获取买单队列
 * bq_hash: base-token/quote-token 哈希值
 *
 * 返回值:
 * 队列信息 Queue(参考该结构体)
 */
function buyQueue(bytes32 bq_hash);

/* 取消订单
 * orderParam: order信息
 * orderAddressSet: 订单地址集合
 * */
function cancelOrder(OrderParam orderParam, OrderAddressSet orderAddressSet);


/* 获取订单参数中的data
 * is_sell: true 为卖单, false 为买单
 *
 * 返回值：
 * bytes32 data
 * */
function getConfigData(bool is_sell);

/* 获取交易签名数据
 * v: 签名v值
 * r: 签名r值
 * s: 签名s值
 * signMethod: 签名方法, 0为eth.sign, 1为EIP712
 *
 * 返回值：
 * OrderSignature 结构体
 * */
function getConfigSignature(bytes1 v,  bytes32 r, bytes32 s, uint8 signMethod);

/* 设置配置数据
 * key: 配置key
 * value: 配置value
 * */
function setConfiguration(string key, string value);

/* 删除配置数据
 * key: 配置key
 * */
function delConfiguration(string key);

/* 获取配置信息
 * key: 配置key
 *
 * 返回值:
 * string value
 */
function configurations(string key);


```