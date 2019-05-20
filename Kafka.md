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
