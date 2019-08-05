S3-to-kafka
=

for i in `ls /Users/e1xx/test-data/data/1rec`; do; java -jar /Users/e1xx/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka*.jar --input_type=HistoricalEncryptedIcon --keyArn=arn:aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0 --input=/Users/e1xx/test-data/data/1rec/$i &; done

java -jar ~/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka-0.8.0.jar --input=/Users/e1xx/test-data/0 --input_type=icon --keyArn=arn:aws:kms:uwest-2:221105833536:key/334a3d37-bebd-4c24-f1-5dcd3d3219c0

java -jar s3_to_kafka/build/libs/s3_to_kafka-0.8.0.jar --input=~/test_amperity --input_type=Amperity --keyArn=arn:aws:kms:uwest-2:221105833536:key/334a3d37-bebd-4c24-f1-5dcd3d3219c0


java -jar /Users/e1xx/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka*.jar --input_type=HistoricalEncryptedIcon --keyArn=arn:aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0 --input=${source_dir}/${new_file_name} --data_topic=icon_object_model_avro"




 java -jar ~/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka-*.jar --input=/Users/e1xx/Downloads/missing_icon_ids2.gz --input_type=HistoricalEncryptedIcon --keyArn=arn:aws:kms:uwest-2:221105833536:key/334a3d37-bebd-4c24-f1-5dcd3d3219c0

java -jar ~/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka-*.jar  --input_type=HistoricalEncryptedIcon --keyArn=arn:aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0 --input=/Users/e1xx/Downloads/missing_icon_ids4
 


Kafka_to_s3
=

java -jar ~/repos/nap/ingestion/kafka_to_s3/build/libs/kafka_to_s3-feature-adding-schema-version-to-dynamoDB-objectmodel-eef2cb1-dirty.jar --dynamo_db_endpoint=http://localhost:8000 --table_name=tf-icon --topic_name=icon_object_model_avro --spill_bucket_name tf-nap-nonprod-ops-landing



java -jar ~/repos/nap/ingestion/kafka_to_s3/build/libs/kafka_to_s3*.jar --dynamo_db_endpoint=http://localhost:8000 --table_name=tf-icon --topic_name=icon_object_model_avro --spill_bucket_name tf-nap-nonprod-ops-landing --use_sasl=false --schema_registry_url_config=http://localhost:8081

java -jar ~/repos/nap/ingestion/kafka_to_s3/build/libs/kafka_to_s3*.jar --dynamo_db_endpoint=http://localhost:8000 --table_name=tf-icon --topic_name=icon_object_model_avro-value --spill_bucket_name tf-nap-nonprod-ops-landing --use_sasl=true --schema_registry_url_config=https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/

java -jar ~/repos/nap/ingestion/kafka_to_s3/build/libs/kafka_to_s3*.jar --dynamo_db_endpoint=http://localhost:8000 --table_name=tf-icon --spill_bucket_name tf-nap-nonprod-ops-landing --use_sasl=true --schema_registry_url_config=https://schema-registry.nonprod.us-west-2.aws.proton.nordstrom.com/


Profile-generator
=

java -jar profile/build/libs/profile-0.8.0.jar --group_id 'abcd23921' --dynamo_db_endpoint=localhost:8000






  classpath "com.google.guava:guava:23.5-jre"


java -jar /Users/e1xx/repos/nap/ingestion/s3_to_kafka/build/libs/s3_to_kafka*.jar --input_type=Amperity --keyArn=arn:aws:kms:us-west-2:221105833536:key/334a3d37-bebd-4c24-a8f1-5dcd3d3219c0 --input=/Users/e1xx/test-data/data/amp/amp_icon_mahendran


java -jar ~/repos/nap/ingestion/profile/build/libs/profile*.jar --use_sasl --kafka_bootstrap_servers meadow.prod.us-west-2.aws.proton.nordstrom.com:9093 --schema_registry_url https://schema-registry.prod.us-west-2.aws.proton.nordstrom.com --group_id nap-profile-generator --bucket_name tf-nap-prod-ops-landing --amperity_association_table_name tf-amperity-association --icon_table_name tf-icon --ertm_table_name tf-ertm --profile_spill_bucket_name tf-nap-prod-customerprofile-landing
