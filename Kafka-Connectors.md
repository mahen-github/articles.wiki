

### List all the connectors
curl http://localhost:8083/connectors
for i in `curl http://localhost:8083/connectors| jq '.[]'`; do echo $i; done

### produce to kafka topic
./bin/kafka-avro-console-producer \
--broker-list localhost:9092 --topic orders \
--property value.schema='{"type":"record","name":"myrecord","fields":[{"name":"id","type":"int"},{"name":"product", "type": "string"}, {"name":"quantity", "type": "int"}, {"name":"price",
"type": "float"}]}'