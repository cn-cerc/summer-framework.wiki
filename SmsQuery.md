类的定义与使用范例：

```
class SmsQuery extends DataQuery;

SmsQuery sms = new SmsQuery(handle)
sms.add("select * from %s", "1381234567");
sms.open(); //在此效验

//发送第一条讯息
sms.append();
sms.setField("template", “T0001”); //简讯模版编号
sms.setField("content", "Hello, world");
sms.post();

//发送第二条讯息
sms.append();
sms.setField("template", “T0001”); //简讯模版编号
sms.setFile("content", "内容过长，这是第二条消息");
sms.post();
```

注意：必须存在相应的app-sms.xml文件，以定义各类简讯模版。