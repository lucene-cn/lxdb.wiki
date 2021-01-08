# kafka数据导入
## 配置方法
**spark-defaults.conf** <br>
spark.hydrogen.kafka.bootstrap.servers test1:9092 <br>
spark.hydrogen.kafka.bufferThreshold 500 <br>
spark.hydrogen.kafka.topics hydrogen <br>
spark.hydrogen.kafka.scheduleDelay 30000 <br>

##数据例子<br>
`{"data":{"name":"zhangsan","id":"1","age":[1,2]},"operation":"insert","table":"kafka_tb"}`<br>

##发送程序示例

`
		
		Properties props = new Properties();
		props.put("bootstrap.servers", "192.168.2.142:9092");
		props.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer");
		props.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer");
		props.put("compression.type", "gzip");
		props.put("linger.ms", "50");
		props.put("acks", "all");
		props.put("retries ", 30);
		props.put("reconnect.backoff.ms ", 20000);
		props.put("retry.backoff.ms", 20000);
		 KafkaProducer<String,String> producer = new KafkaProducer<>(props);
		
		
		 for(int i=0;i<10000000;i++)
		 {
			 
			 ProducerRecord<String, String> record=new ProducerRecord<String,String>("hydrogen","json_"+i,"{\"data\":{\"name\":\"zhangsan\",\"id\":"+i+",\"score\":5,\"_id\":\""+java.util.UUID.randomUUID().toString()+"\"},\"operation\":\"append\",\"table\":\"student\"}");
				producer.send(record,new Callback() {
					
					@Override
					public void onCompletion(RecordMetadata rm, Exception e) {
						
						if(e!=null)
						{
							e.printStackTrace();
						}
						
					}
				});
				
				if(i%1000==0)
				{
					System.out.println(i);
				}

		 }

		
		producer.close();

		System.out.println("finish");
	
		
		

`