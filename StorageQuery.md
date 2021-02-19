以下为伪代码，实际使用时，请将StorageQuery换成: MongoQuery/RedisQuery/OssQuery/NasQuery等，其继承层次如下：

* StorageQuery extends DataQuery
* NasQuery extends StorageQuery：网络附加存储
* OssQuery extends StorageQuery：阿里云对象存储
* MongoQuery extends StorageQuery：MongoDB对象存储
* RedisQuery extends StorageQuery: RedisQuery对象存储
* CacheQuery extends StorageQuery：缓存对象存储

其使用示例：
```
//取得指定目录下的文件清单
DataQuery fq = new StorageQuery(handle);
mq.add("select * from %s", "d:\temp");
//default: subfolder=0|1, type=*|folder|file
mq.add("where subfolder=1 and type='file' and onlymeta=1"); 
for(Record rs : fq.open()){
log.info("path:" + rs.getString("path");
log.info("filename:" + rs.getString("filename"));
log.info("filesize: " + rs.getDouble("filesize");
log.info("type:" + rs.getString("type");
log.info("modifyTime: " + rs.getDateTime("modifyTime");
log.info("createTime: " + rs.getDateTime("createTime");
log.info("author:" + rs.getString("author");
}

//增加文件
DataQuery fq = new StorageQuery(handle);
fq.setMaxinumiue(0);
fq.add("select * from %s where onlymeta=1 ", "d:\temp");
fq.open();
fq.append();
fq.setField("data", new File("c:\test.jpg"));
fq.setField("filename", "a.jpg"); //default: File.name
fq.setField("createTime", new TDateTime()); //default: File.createTime;
fq.post(); //call NasOperation.insert(Record);

//删除文件：
DataQuery fq = new StorageQuery(handle);
fq.add("select * from %s where onlymeta=1 ", "d:\temp");
fq.open();
while(!fq.eof){
fq.delete()
}

//取得文件内容：
DataQuery fq = new StorageQuery(handle);
mq.add("select * from %s", "d:\temp");
////onlymeta=0
mq.add("where filename='%s''', 'a.txt'); 
mq.open();
if(mq.eof())
throw new RuntimeException("文件没有找到");
while(Record rs : fq){
log.info("path:" + rs.getString("path");
log.info("filename:" + rs.getString("filename"));
log.info("filesize: " + rs.getDouble("filesize");
log.info("folder:" + (rs.getBoolean("folder") ? true : false);
log.info("file:" + (rs.getBoolean("file") ? true : false);
log.info("modifyTime: " + rs.getDateTime("modifyTime");
log.info("createTime: " + rs.getDateTime("createTime");
log.info("author:" + rs.getString("author");
log.info("data: " + rs.getObject("data")); //当format=meta时，data = null
}
```