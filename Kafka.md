docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --topic amperity_updates_avro --delete


docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic nap_watermark_avro --from-beginning

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --topic customer_analytical_profiles_avro --delete

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic amperity_updates_avro --from-beginning

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic customer_analytical_profiles_avro --group my-second-app --from-beginning


docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --create --topic employee --partitions 1 --replication-factor 1

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --create --topic icon_object_model_avro-value --partitions 1 --replication-factor 1

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --list
 

curl -i -u "spectacular-hamster.3BGBRTV9LMW58F7:FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO" https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/subjects

curl -i -u "3BGBRTV9LMW58F7:FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO" https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/subjects




kafkacat -b kafka.nonprod.us-west-2.aws.proton.nordstrom.com:9093 \

  -L -t icon_object_model_avro

kafkacat   -X security.protocol=sasl_ssl \
  -X sasl.mechanisms=SCRAM-SHA-512 \
  -X sasl.username=spectacular-hamster.SGWBSGQLRZXGWAU \
  -X sasl.password=s8GH9DdoztROqcIfy7Y2sfqmMKd75tTGGRUqHwwDfXD7_bGQKiqDPTCR2d2ojc6BNXIImr8Wsoz-yzdlToDKy0YrwIrmTztNagizjyLFeogvygGLdepwO1vcwUd5hP2Y \
  -C -b meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 -t icon_object_model_avro

  kafkacat   -X security.protocol=sasl_ssl \
   -X sasl.mechanisms=SCRAM-SHA-512 \
   -X sasl.username=spectacular-hamster.SGWBSGQLRZXGWAU \
   -X sasl.password=s8GH9DdoztROqcIfy7Y2sfqmMKd75tTGGRUqHwwDfXD7_bGQKiqDPTCR2d2ojc6BNXIImr8Wsoz-yzdlToDKy0YrwIrmTztNagizjyLFeogvygGLdepwO1vcwUd5hP2Y \
   -C -b meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 -t icon_object_model_avro \
   -f "\n Key (%K bytes): %k\t\nValue (%S bytes): %s\n\Partition: %p\tOffset: %o\n--\n" \
   
   kafkacat   -X security.protocol=sasl_ssl \
     -X sasl.mechanisms=SCRAM-SHA-512 \
     -X sasl.username=spectacular-hamster.SGWBSGQLRZXGWAU \
     -X sasl.password=s8GH9DdoztROqcIfy7Y2sfqmMKd75tTGGRUqHwwDfXD7_bGQKiqDPTCR2d2ojc6BNXIImr8Wsoz-yzdlToDKy0YrwIrmTztNagizjyLFeogvygGLdepwO1vcwUd5hP2Y \
     -C -b meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 -t icon_object_model_avro \
    -p 0 -o beginning \
  -f "\n Key (%K bytes): %k\t\nValue (%S bytes): %s\n\Partition: %p\tOffset: %o\n--\n" \

curl -i -u spectacular-hamster.SGWBSGQLRZXGWAU:s8GH9DdoztROqcIfy7Y2sfqmMKd75tTGGRUqHwwDfXD7_bGQKiqDPTCR2d2ojc6BNXIImr8Wsoz-yzdlToDKy0YrwIrmTztNagizjyLFeogvygGLdepwO1vcwUd5hP2Y https://schema-registry.prod.us-west-2.aws.proton.nordstrom.com/subjects

export SASL_ACCESS_KEY="spectacular-hamster.3BGBRTV9LMW58F7";
export SASL_SECRET="FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO";
curl -i -u spectacular-hamster.3BGBRTV9LMW58F7:FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/subjects

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic icon_object_model_avro --from-beginning

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --list



http://localhost:8081/subjects/amperity_updates_avro-value/versions/1

 docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --describe --topic nap_watermark_avro

cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server 127.0.0.1:9092 --topic nap_watermark_avro --from-beginning --key-deserializer "org.apache.kafka.common.serialization.StringDeserializer" --property schema.registry.url="http://localhost:8081

./kafka-consumer-groups --bootstrap-server kafka.prod.us-west-2.aws.proton.nordstrom.com:9093 --command-config /Users/e1xx/nap-kafka/prod-kafka.config --describe --group icon-objectmodel-ingestion

--kafka_bootstrap_servers meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 --schema_registry_url_config https://schema-registry.prod.us-west-2.aws.proton.nordstrom.com --group_id icon-objectmodel-ingestion

--kafka_bootstrap_servers meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 --schema_registry_url_config https://schema-registry.prod.us-west-2.aws.proton.nordstrom.com --group_id icon-objectmodel-ingestion --object_type ICON --table_name tf-icon --topic_name icon_object_model_avro --spill_bucket_name tf-nap-prod-ops-landing
icon-objectmodel-ingestor WARNING: sun.reflect.Reflection.getCallerClass is not supported. This will impact performance.


 cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 --topic icon_object_model_avro --from-beginning --key-deserializer "org.apache.kafka.common.serialization.StringDeserializer" 

cd ~/Downloads/confluent-5.2.1/bin; ./kafka-avro-console-consumer --bootstrap-server meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 --consumer-property sasl.mechanisms=SCRAM-SHA-512, sasl.username=spectacular-hamster.SGWBSGQLRZXGWAU,sasl.password=s8GH9DdoztROqcIfy7Y2sfqmMKd75tTGGRUqHwwDfXD7_bGQKiqDPTCR2d2ojc6BNXIImr8Wsoz-yzdlToDKy0YrwIrmTztNagizjyLFeogvygGLdepwO1vcwUd5hP2Y
 
 kafkacat -b meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 \
   -X security.protocol=sasl_ssl \
   -X sasl.mechanisms=SCRAM-SHA-512 \
   -X sasl.username=spectacular-hamster.3BGBRTV9LMW58F7 \
   -X sasl.password=FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO\
   -L -t hello-stream


./kafka-avro-console-consumer --bootstrap-server 127.0.0.1:9092 --topic nap_watermark_avro --from-beginning \
   property print.key=true -key-deserializer=org.apache.kafka.common.serialization.KafkaAvroDeserializer \
   --value-deserializer=org.apache.kafka.common.serialization.KafkaAvroDeserializer
   


kafka-topics --zookeeper 127.0.0.1:2181 --topic amperity_updates_avro --delete

./kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic amperity_updates_avro --from-beginning

./kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic customer_marketing_profiles_avro --from-beginning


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