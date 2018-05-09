使用lcn时了解到的东西：
1. dubbo调用默认会调用3次
2. redis.clients.jedis.exceptions.JedisMovedDataException: MOVED 表示使用的是Redis群集。而 Jedis 不是集群模式。

lcn添加事务组过程：
1. 通过aop将自定影注解@TxTransaction作为切入点，具体代码入（transaction-dubbo：TransactionAspect）；
2. 进入切面后，通过调用AspectBeforeService获取TxTransaction；
3. 通过transactionServerFactoryService.createTransactionServer判断是事务的开始还事务已经开始并进入到执行业务环节返回TransactionServer；
4. 如果是事务的开始，则通过TxStartTransactionServerImpl来创建事务组；
5. 如果事务已经开始执行业务