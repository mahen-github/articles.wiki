

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic _topic_name_ --group my-second-app --from-beginning


docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --create --topic employee --partitions 1 --replication-factor 1


docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --list
 

curl -i -u "key:value" schema_registry_url/subjects

curl -i -u "key:value" schema_registry_url/subjects




kafkacat -b kafka.nonprod.us-west-2.aws.proton.nordstrom.com:9093 \

  -L -t topic_name

kafkacat   -X security.protocol=sasl_ssl \
  -X sasl.mechanisms=SCRAM-SHA-512 \
  -X sasl.username=key \
  -X sasl.password=secret \
  -C -b hostname -t topic_name

  kafkacat   -X security.protocol=sasl_ssl \
   -X sasl.mechanisms=SCRAM-SHA-512 \
   -X sasl.username=key \
   -X sasl.password=secret \
   -C -b hostname -t topic_name \
   -f "\n Key (%K bytes): %k\t\nValue (%S bytes): %s\n\Partschema_registry_urlcol=sasl_ssl \
     -X sasl.mechanisms=SCRAM-SHA-512 \
     -X sasl.username=key \
     -X sasl.password=secret \
     -C -b hostname -t topic_name \
    -p 0 -o beginning \
  -f "\n Key (%K bytes): %k\t\nValue (%S bytes): %s\n\Partition: %p\tOffset: %o\n--\n" \

curl -i -u key:secret schema_registry_url/subjects

export SASL_ACCESS_KEY="access_key";
export SASL_SECRET="secret";
curl -i -u spectacular-hamster.key:value schema_registry_url/subjects

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic topic_name --from-beginning

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --list



http://localhost:8081/subjects/topic_name-value/versions/1

 docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --describe --topic nap_watermark_avro

cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server 127.0.0.1:9092 --topic nap_watermark_avro --from-beginning --key-deserializer "org.apache.kafka.common.serialization.StringDeserializer" --property schema.registry.url="http://localhost:8081

./kafka-consumer-groups --bootstrap-server hostname --command-config /Users/e1xx/nap-kafka/prod-kafka.config --describe --group group_name

--kafka_bootstrap_servers hostname --schema_registry_url_config schema_registry_url --group_id group_name

--kafka_bootstrap_servers hostname --schema_registry_url_config schema_registry_url --group_id group_name --object_type ICON --table_name tf-icon --topic_name topic_name --spill_bucket_name tf-nap-prod-ops-landing
icon-objectmodel-ingestor WARNING: sun.reflect.Reflection.getCallerClass is not supported. This will impact performance.


 cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server hostname --topic topic_name --from-beginning --key-deserializer "org.apache.kafka.common.serialization.StringDeserializer" 

cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server hostname --consumer-property sasl.mechanisms=SCRAM-SHA-512, sasl.username=key,sasl.password=secret
 
 kafkacat -b hostname \
   -X security.protocol=sasl_ssl \
   -X sasl.mechanisms=SCRAM-SHA-512 \
   -X sasl.username=access_key \
   -X sasl.password=secret\
   -L -t hello-stream


./kafka-avro-console-consumer --bootstrap-server 127.0.0.1:9092 --topic nap_watermark_avro --from-beginning \
   property print.key=true -key-deserializer=org.apache.kafka.common.serialization.KafkaAvroDeserializer \
   --value-deserializer=org.apache.kafka.common.serialization.KafkaAvroDeserializer
   


kafka-topics --zookeeper 127.0.0.1:2181 --topic topic_name --delete

./kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic topic_name --from-beginning

./kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic topic_name --from-beginning


### Create
./kafka-topics --zookeeper 127.0.0.1:2181 --create --topic user_data_bck_producer --partitions 1 --replication-factor 1
./kafka-topics --zookeeper 127.0.0.1:2181 --create --topic user_data_bck_consumer --partitions 1 --replication-factor 1
./kafka-topics --zookeeper 127.0.0.1:2181 --create --topic user_data_fwd_producer --partitions 1 --replication-factor 1
./kafka-topics --zookeeper 127.0.0.1:2181 --create --topic user_data_fwd_consumer --partitions 1 --replication-factor 1

### Delete
./kafka-topics --zookeeper 127.0.0.1:2181 --topic user_data_bck_producer --delete
./kafka-topics --zookeeper 127.0.0.1:2181 --topic user_data_fwd_producer --delete
./kafka-topics --zookeeper 127.0.0.1:2181 --topic user_data_bck_consumer --delete
./kafka-topics --zookeeper 127.0.0.1:2181 --topic user_data_fwd_consumer --delete

### cleanup schema-registry
curl -X DELETE http://localhost:8081/subjects/user_data_bck_producer-value/versions/1

### Get config
curl -X GET http://localhost:8081/config/user_data_bck_producer-value


curl -s -X POST -H "Content-type: application/json"  -d @objectmodel-connector.json http://localhost:28082/connectors