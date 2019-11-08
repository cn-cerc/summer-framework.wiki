Welcome to the summer-framework wiki!
欢迎 jdb 工具包!

核心对象为 DataSet，其模型参考于Delphi的TDataSet对象，以及.net中DataSet的对象, 对象继承层次为: 
**DataSet->DataQuery**

常用对象列表：
* Record：内存数据表，近似于List&lt;Object&gt;
* [DataSet](https://github.com/cn-cerc/summer-db/wiki/DataSet)：内存数据表，近似于 List&lt;Record&gt; + Record
* [DataQuery](https://github.com/cn-cerc/summer-db/wiki/SqlQuery)：实体数据表，近似于 DataQuery + SqlOperator，处理table增删改查
* Transaction：自动事务处理，可嵌套
* [BuildQuery](https://github.com/cn-cerc/summer-db/wiki/BuildQuery)：组合查询工具对象
* [BatchScript](https://github.com/cn-cerc/summer-db/wiki/BatchScript)：批处理脚本对象，可一次性编写多条数据更新指令。