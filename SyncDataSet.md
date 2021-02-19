数据集内容同步工具：
```
SyncDataSet sync = new SyncDataSet(ds1, ds2, "productCode");
sync.execute((src, tar) -> {
	if(src == null){
		ds1.append();
		ds1.setField("xxx", ds2.getField("xxx"));
		ds1.post();
	}else if(tar == null){
		ds2.append();
		ds2.setField("xxx", ds1.getField("xxx"));
		ds2.post();
	}else{
		ds1.edit();
		ds1.setField("xxx", ds2.getField("xxx"));
		ds1.post();
	}
});
```
