启动kafka
.\bin\windows\kafka-server-start.bat .\config\server.properties
Windows下查看topic
.\bin\windows\kafka-topics.bat --describe --zookeeper localhost:2181 --topic     business_log（主题的名字）
查看topic的content
.\bin\windows\kafka-console-consumer.bat --zookeeper localhost:2181 --from-beginning --topic business_log（主题的名字）

往topic写入消息
kafka-console-producer.bat --broker-list localhost:9092 --topic business_log（主题的名字）

创建topic 
 .\bin\windows\kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic business_log（主题的名字）

查看topic列表
.\bin\windows\kafka-topics.bat --list --zookeeper localhost:2181

打开producer
 .\bin\windows\kafka-console-producer.bat --broker-list localhost:9092 --topic business_log（主题的名字）

打开Consumer
.\bin\windows\kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic business_log（主题的名字）--from-beginning

然后就可以在Producer控制台窗口输入消息了。在消息输入过后，很快Consumer窗口就会显示出Producer发送的消息

彻底删除本机kafka的topic
   
1.server.properties 中添加delete.topic.enable=true
   
2.执行.\bin\windows\kafka-topics.bat --zookeeper 127.0.0.1（本机的IP）:2181 --delete --topic business_log（主题的名字）
  
3. 执行zookeeper-server-stop.bat，重启kafka
若是重新发送消息，会自动根据配置的partitions重建。

注意：不执行1步骤，就是假删除
