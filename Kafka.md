# Docker kafka commands 

### create
docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --create --topic employee --partitions 1 --replication-factor 1

### List all topics
docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --list
 
### Listen from beginning

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic topic_name --from-beginning

#### Liste from beginning with group
docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic _topic_name_ --group my-second-app --from-beginning

### describe topic
docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --describe --topic nap_watermark_avro


# Kafka Consumer Lag
./kafka-consumer-groups --bootstrap-server hostname --command-config /Users/e1xx/nap-kafka/prod-kafka.config --describe --group group_name


# kafkacat
 kafkacat -b hostname \
   -X security.protocol=sasl_ssl \
   -X sasl.mechanisms=SCRAM-SHA-512 \
   -X sasl.username=access_key \
   -X sasl.password=secret\
   -L -t hello-stream

kafkacat -b bootstrap_server_name  -X security.protocol=sasl_ssl \
  -X sasl.mechanisms=SCRAM-SHA-512 \
  -X sasl.username=key \
  -X sasl.password=secret \
  -C -b hostname -t topic_name

  kafkacat -b bootstrap_server_name  -X security.protocol=sasl_ssl \
   -X sasl.mechanisms=SCRAM-SHA-512 \
   -X sasl.username=key \
   -X sasl.password=secret \
   -C -b hostname -t topic_name \
   -f "\n Key (%K bytes): %k\t\nValue (%S bytes): %s\n"

kafkacat -b bootstrap_server_name   -X security.protocol=sasl_ssl \
     -X sasl.mechanisms=SCRAM-SHA-512 \
     -X sasl.username=key \
     -X sasl.password=secret \
     -C -b hostname -t topic_name \
    -p 0 -o beginning \
  -f "\n Key (%K bytes): %k\t\nValue (%S bytes): %s\n\Partition: %p\tOffset: %o\n--\n" \

# Confluent Kafka-avro-console-consumer
./kafka-avro-console-consumer --bootstrap-server 127.0.0.1:9092 --topic nap_watermark_avro --from-beginning \
   property print.key=true -key-deserializer=org.apache.kafka.common.serialization.KafkaAvroDeserializer \
   --value-deserializer=org.apache.kafka.common.serialization.KafkaAvroDeserializer

/Users/e1xx/Downloads/confluent-5.4.1/bin/kafka-avro-console-consumer --bootstrap-server localhost:9092 \
                                --property schema.registry.url=http://localhost:8081 \
                                --topic lifecycle_object_model_avro \
                                --from-beginning | \
                                jq '.

cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server 127.0.0.1:9092 --topic nap_watermark_avro --from-beginning --key-deserializer "org.apache.kafka.common.serialization.StringDeserializer" --property schema.registry.url="http://localhost:8081

cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server hostname --topic topic_name --from-beginning --key-deserializer "org.apache.kafka.common.serialization.StringDeserializer" 

cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server hostname --consumer-property sasl.mechanisms=SCRAM-SHA-512, sasl.username=key,sasl.password=secret

./kafka-topics --zookeeper 127.0.0.1:2181 --topic topic_name --delete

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

# Schema Registry
### List subjects
curl http://localhost:8081/subjects/

### cleanup schema-registry
curl -X DELETE http://localhost:8081/subjects/user_data_bck_producer-value/versions/1

### Get config
curl -X GET http://localhost:8081/config/

#### for a specific subject
curl -X GET http://localhost:8081/config/customer_model-value

### Set config for a subject
curl -X PUT -H "Content-Type: application/vnd.schemaregistry.v1+json" --data '{"compatibility": "NONE"}' http://localhost:8081/config/customer_model-value

# Kafka connectors
curl -s -X POST -H "Content-type: application/json"  -d @objectmodel-connector.json http://localhost:28082/connectors

#### List all the connectors

curl http://localhost:8083/connectors for i in curl http://localhost:8083/connectors| jq '.[]'; do echo $i; done
produce to kafka topic

# Kafka Producer data
./bin/kafka-avro-console-producer
--broker-list localhost:9092 --topic orders
--property value.schema='{"type":"record","name":"myrecord","fields":[{"name":"id","type":"int"},{"name":"product", "type": "string"}, {"name":"quantity", "type": "int"}, {"name":"price", "type": "float"}]}'