Welcome to the articles wiki!

Spark
=

spark-submit --master local --driver-memory 4g --num-executors 2 --executor-memory 2g --executor-cores 2  \
               --className=com.nordstrom.nap.mm.app.MetaMorph \
               --jars  /Users/e1xx/Downloads/config-1.2.1.jar \
               --files "/Users/e1xx/repos/nap/metamorph/src/main/resources/metamorph-semantics.json", "/Users/e1xx/repos/nap/metamorph/src/dev/resources/metamorph.conf" \
               /Users/e1xx/repos/nap/metamorph/target/metamorph-1.0-SNAPSHOT.jar \
               /Users/e1xx/repos/nap/metamorph/src/dev/resources/metamorph-semantics-customer.json

spark-submit --master local --driver-memory 4g --num-executors 2 --executor-memory 2g --executor-cores 2  \
              --class com.nordstrom.nap.mm.app.MetaMorph \
              --files "/Users/e1xx/repos/nap/metamorph/src/main/resources/metamorph-semantics.json", "/Users/e1xx/repos/nap/metamorph/src/dev/resources/metamorph.conf" \
              /Users/e1xx/repos/nap/metamorph/target/metamorph-1.0-SNAPSHOT.jar \
              /Users/e1xx/repos/nap/metamorph/src/dev/resources/metamorph-semantics-customer.json



S3-to-kafka
=

for i in `ls /Users/e1xx/test-data/data/1rec`; do; java -jar /Users/e1xx/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka*.jar --input_type=HistoricalEncryptedIcon --keyArn=arn:aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0 --input=/Users/e1xx/test-data/data/1rec/$i &; done

java -jar ~/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka-0.8.0.jar --input=/Users/e1xx/test-data/0 --input_type=icon --keyArn=arn:aws:kms:uwest-2:221105833536:key/334a3d37-bebd-4c24-f1-5dcd3d3219c0

java -jar s3_to_kafka/build/libs/s3_to_kafka-0.8.0.jar --input=~/test_amperity --input_type=Amperity --keyArn=arn:aws:kms:uwest-2:221105833536:key/334a3d37-bebd-4c24-f1-5dcd3d3219c0

Profile-generator
=

java -jar profile/build/libs/profile-0.8.0.jar --group_id 'abcd23921' --dynamo_db_endpoint=localhost:8000

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --topic amperity_updates_avro --delete


docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic nap_watermark_avro --from-beginning

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --topic customer_analytical_profiles_avro --delete

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic amperity_updates_avro --from-beginning

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic customer_analytical_profiles_avro --group my-second-app --from-beginning



java -jar ~/repos/nap/ingestion/kafka_to_s3/build/libs/kafka_to_s3-feature-adding-schema-version-to-dynamoDB-objectmodel-eef2cb1-dirty.jar --dynamo_db_endpoint=http://localhost:8000 --table_name=tf-icon --topic_name=icon_object_model_avro --spill_bucket_name tf-nap-nonprod-ops-landing

java -jar ~/repos/nap/ingestion/kafka_to_s3/build/libs/kafka_to_s3*.jar --dynamo_db_endpoint=http://localhost:8000 --table_name=tf-icon --topic_name=icon_object_model_avro --spill_bucket_name tf-nap-nonprod-ops-landing --use_sasl=false --schema_registry_url_config=http://localhost:8081

java -jar ~/repos/nap/ingestion/kafka_to_s3/build/libs/kafka_to_s3*.jar --dynamo_db_endpoint=http://localhost:8000 --table_name=tf-icon --topic_name=icon_object_model_avro-value --spill_bucket_name tf-nap-nonprod-ops-landing --use_sasl=true --schema_registry_url_config=https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/

export SASL_ACCESS_KEY="spectacular-hamster.3BGBRTV9LMW58F7";
export SASL_SECRET="FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO";
curl -i -u spectacular-hamster.3BGBRTV9LMW58F7:FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/subjects

docker run --rm -it --net=host confluentinc/cp-kafka kafka-console-consumer --bootstrap-server 127.0.0.1:9092 --topic icon_object_model_avro --from-beginning

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --list


 java -jar ~/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka-*.jar --input=/Users/e1xx/Downloads/missing_icon_ids2.gz --input_type=HistoricalEncryptedIcon --keyArn=arn:aws:kms:uwest-2:221105833536:key/334a3d37-bebd-4c24-f1-5dcd3d3219c0

java -jar ~/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka-*.jar  --input_type=HistoricalEncryptedIcon --keyArn=arn:aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0 --input=/Users/e1xx/Downloads/missing_icon_ids4
 
kafka-topics --zookeeper 127.0.0.1:2181 --topic amperity_updates_avro --delete


open profile/build/reports/jacoco/test/html/index.html

aws dynamodb list-tables --region us-west-2 --endpoint-url http://localhost:8000

aws dynamodb scan --table-name tf-ertm —region us-west-2 --endpoint-url http://localhost:8000

aws dynamodb scan --table-name icon —region us-west-2 --endpoint-url http://localhost:8000


kill -9 `ps -ef | grep dirty*.jar  | awk '{print $2}'`

kill -9 `ps -ef | grep s3_to_kafka  | awk '{print $2}'`


/usr/local/Homebrew/Library/Taps/homebrew/homebrew-core/Aliases/kubectl
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl


http://localhost:8081/subjects/amperity_updates_avro-value/versions/1

 docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --describe --topic nap_watermark_avro


 aws dynamodb scan --table-name icon --region us-west-2 --endpoint-url http://localhost:8000
 aws dynamodb list-tables--region us-west-2 --endpoint-url http://localhost:8000

 

 curl -i -u "spectacular-hamster.3BGBRTV9LMW58F7:FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO" https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/subjects

 curl -i -u "3BGBRTV9LMW58F7:FZaGmwLU40-0tiSfHn5NCHCLmAjixeNcfyeqqEm2qkyJ8moOiMgFwMDmelflAfEfG9sUMlzuJmhjSUuetVBEvRDOHwrK3hv_6o9dOAlmLyCfgD0Raa5Pq-bFJf4886bO" https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/subjects




  classpath "com.google.guava:guava:23.5-jre"


docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --create --topic employee --partitions 1 --replication-factor 1

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --create --topic icon_object_model_avro-value --partitions 1 --replication-factor 1

docker run --rm -it --net=host confluentinc/cp-kafka kafka-topics --zookeeper 127.0.0.1:2181 --list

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

java -jar ~/repos/nap/ingestion/kafka_to_s3/build/libs/kafka_to_s3*.jar --dynamo_db_endpoint=http://localhost:8000 --table_name=tf-icon --spill_bucket_name tf-nap-nonprod-ops-landing --use_sasl=true --schema_registry_url_config=https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/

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
   
   
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl scale deployment ertm-objectmodel-ingestor-deployment --replicas=3;
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl scale deployment icon-objectmodel-ingestor-deployment --replicas=3;
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl scale deployment profile-generator-deployment --replicas=3;
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl scale deployment s3-ingestor-deployment --replicas=10;


/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl delete pod ertm-objectmodel-ingestor-deployment-7c95d5b9c5-pw8rg --grace-period=0 --force 
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl delete pod icon-objectmodel-ingestor-deployment-586c4bbf47-w56vw --grace-period=0 --force
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl delete pod profile-generator-deployment-79b869d64c-bsbq2 --grace-period=0 --force
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl delete pod s3-ingestor-deployment-f45664f55-rc78f --grace-period=0 --force
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl delete pod s3-ingestor-deployment-f45664f55-s789g --grace-period=0 --force


/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl scale deployment ertm-objectmodel-ingestor-deployment --replicas=0;
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl scale deployment icon-objectmodel-ingestor-deployment --replicas=0;
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl scale deployment profile-generator-deployment --replicas=0;
/usr/local/Caskroom/google-cloud-sdk/latest/google-cloud-sdk/bin/kubectl scale deployment s3-ingestor-deployment --replicas=0


java -jar /Users/e1xx/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka*.jar --input_type=HistoricalEncryptedIcon --keyArn=arn:aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0 --input=${source_dir}/${new_file_name} --data_topic=icon_object_model_avro"


IEC - aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0

aws-kmsKarn:aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0
