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
