所有函数名均按文档中的定义命名

account module------账户处理模块：
checkMomey(token):
查看用户余额：传入token，返回用户余额或错误信息查看用户余额：传入token，返回用户余额或错误信息
 

checkBond(token):
查看用户证券数量：传入token，股票code，返回用户证券数量或错误信息


freezeBond(token,code):
冻结某一证券：传入token，股票code，返回true或错误信息


freezeMoney(token):
冻结用户资金：传入token，返回true或错误信息
 

defreezeBond(token,code):
取消冻结某一证券：传入token，股票code，返回true或错误信息
 

defreezeMoney(token):
取消冻结用户资金：传入token，返回true或错误信息
 

decreaseMoney(token,amount):
扣除用户资金：传入token，数量amount，返回true或错误信息
 

decreaseBond(token,code,amount):
减少某一证券：传入token，股票code，数量amount，返回true或错误信息
  

increaseMoney(token,amount):
增加用户资金：传入token，数量amount，返回true或错误信息
  

increaseBond(token,code,amount):
增加某一证券：传入token，股票code，数量amount，返回true或错误信息
  


  
  
  
data module------数据服务模块：
queryStockCode(id)：
根据指令id，返回股票code


queryCancellable(id)：
根据指令id查询是否可取消，返回true或false
  

queryAccount(id)：
根据指令id查询账户，返回账户或错误信息


insertIns(owner, stock, price, amount, is_buying)：
加入买或卖指令，返回被提交的指令id


recallIns(id):
根据指令id撤销指令，返回被提交的指令id


insertDeal(buying_id, selling_id, amount,price)：
撮合成功后进行交易，若不满足条件会抛出异常



接口部分：
参见大群定义接口文档