### MongoQuery存储层次：
```
db  -  table  -  record      -  detail

db1 -> table1 -> table1.key1 -> head
db1 -> table1 -> table1.key1 -> data

db1 -> table1 -> table1.key2 -> head
db1 -> table1 -> table1.key2 -> data

db1 -> table2 -> table2.key1 -> head
db1 -> table2 -> table2.key1 -> data
```

### MongoQuery使用范例：
```
//列出所有的员工id：
MongoQuery ds = new MongoQuery(handle);
ds.add("select * from %s", appdb.getPerson(handle));
ds.open();
for(Record rs : ds){
    log.info("_id:" + rs.getString("_id"));
    log.info("personId:" + rs.getString("key"));
}

//列出员工的讯息:
MongoQuery ds = new MongoQuery(handle);
ds.select("select * from %s.%s", appdb.getPerson(handle), "ID001");
ds.open();
log.info("person name:" + ds.getHead().getString("name"));
for(Record rs: ds){
    log.info("school:" + ds.getString("school"));
}
```