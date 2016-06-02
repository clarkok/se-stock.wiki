# Database API

## 基本用法

```JavaScript
'use strict';

let config = require('../../config.json');
let db = require('../database/database.js')(config.database);

db.getAllInstructions().then((insts) => {
    // do something with `insts`
});
```

## `Instruction` 结构

```
{
    id 				: 整数，指令 ID，唯一标示这条指令
    owner 			: 整数，指令发起者的 UserID
    stock			: 字符串，股票代码
    price 			: 浮点数，保证两位精度，交易价格
    amount			: 整数，交易中还需要的股票数量，当这一项为 0 时，该指令被视为交易完成
    original		: 整数，交易股票数量
    is_buying		: 整数，1 为买指令，0 为卖指令
    is_cancelled	: 整数，1 为已经被撤销，0 为没有被撤销
    time			: Date 对象，指令被提交的时间
}
```

## `Operation` 结构

```
{
    id			: 整数，交易 ID，唯一标示这个
    time		: Date 对象，交易发生的时间
    buying_id	: 整数，买指令的 ID
    selling_id	: 整数，卖指令的 ID
    amount		: 整数，交易股票的数量
    price 		: 浮点数，交易股票的价格
    stock 		: 字符串，股票代码
}
```

## 查询类 API

### `getAllInstructions()`

 * 请求所有指令
 * 无参数
 * Promsied Value `[ <Instructions> ]`

### `getAllBuyingInstructions(stock)`

 * 请求所有对股票 stock 的买指令
 * @param stock 字符串，股票代码
 * Promised Value `[ <Instructions> ]`
 * 按价格从高到低排序

### `getAllSellingInstructions(stock)`

 * 请求所有对股票 stock 的卖指令
 * @param stock 字符串，股票代码
 * Promised Value `[ <Instructions> ]`
 * 按价格从低到高排序

### `getInstructionById(id)`

 * 根据 ID 请求一条指令
 * @param id 要请求的指令 ID
 * Promised Value `<Instruction>`
 * Reject condition
 	* 股票 ID 不存在

### `queryLastOperation(stock)`

 * 根据股票 ID 查询最近一次交易
 * @param stock 字符串，股票代码
 * Promised Value `<Operation>`
 * Reject condition
 	* 该股票没有任何交易
 	* 股票 ID 不存在

### `queryMaxMin(stock)`

 * 根据股票 ID 查询当天交易的最高价和最低价
 * @param stock 字符串，股票代码
 * Promised Value `{ max: <Highest price>, min: <Lowest price> }`

### `queryTotalAmount(stock)`

 * 根据股票 ID 查询当天总计交易量
 * @param stock 字符串，股票代码
 * Promised Value `<Total Mount>`

### `queryAllOperationStocks()`

 * 查询所有数据库中被操作过的股票
 * 无参数
 * Promised Value `[ stock... ]`

### `getClosingPrice(stock)`

 * 根据股票 ID 查询上一次收盘价
 * @param stock 字符串，股票代码
 * Promised Value `<price>`

## 提交指令类 API

### `commitBuyingInstruction(owner, stock, price, amount)`

 * 提交一条买指令
 * @param owner 整数，指令提交的 User ID
 * @param stock 字符串，股票代码
 * @param price 浮点数，指令中的价格，仅会保留两位小数，四舍五入
 * @param amount 整数，指令中的数量
 * Promised Value `stock_id` 被提交的指令 ID

### `commitSellingInstruction(owner, stock, price, amount)`

 * 提交一条卖指令
 * @param owner 整数，指令提交的 User ID
 * @param stock 字符串，股票代码
 * @param price 浮点数，指令中的价格，仅会保留两位小数，四舍五入
 * @param amount 整数，指令中的数量
 * Promised Value `stock_id` 被提交的指令 ID

## 指令操作 API

### `makeTrade(buying_id, selling_id, amount, price)`

 * 在一个事务中完成股票交易
 * @param buying_id 整数，买指令的 ID
 * @param selling_id 整数，卖指令的 ID
 * @param amount 整数，交易的股票数量
 * @param price 浮点数，交易价格
 * Promised Value 无
 * 会进行条件判断，若不满足条件，会抛出相应异常

### `cancelInstruction(id)`

 * 取消一条指令
 * @param id 整数，指令 ID
 * Promised Value 无
 * Reject Condition
 	* 指令已经被执行
 	* 指令不存在

## 杂项 API

### `storeClosingPrice(stock, price)`

 * 储存收盘价
 * @param stock 字符串，股票代码
 * @param price 浮点数，要储存的交易价格
 * Promised Value 无

### `clearAll()`

 * 清除所有指令和所有股票操作
 * 无参数
 * Promised Value 无
