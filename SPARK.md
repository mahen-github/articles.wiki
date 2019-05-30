
spark-submit --master local --driver-memory 4g --num-executors 2 --executor-memory 2g --executor-cores 2 
--className=com.nordstrom.nap.mm.app.MetaMorph 
--jars /Users/e1xx/Downloads/config-1.2.1.jar 
--files "/Users/e1xx/repos/nap/metamorph/src/main/resources/metamorph-semantics.json", "/Users/e1xx/repos/nap/metamorph/src/dev/resources/metamorph.conf" 
/Users/e1xx/repos/nap/metamorph/target/metamorph-1.0-SNAPSHOT.jar 
/Users/e1xx/repos/nap/metamorph/src/dev/resources/metamorph-semantics-customer.json

spark-submit --master local --driver-memory 4g --num-executors 2 --executor-memory 2g --executor-cores 2 
--class com.nordstrom.nap.mm.app.MetaMorph 
--files "/Users/e1xx/repos/nap/metamorph/src/main/resources/metamorph-semantics.json", "/Users/e1xx/repos/nap/metamorph/src/dev/resources/metamorph.conf" 
/Users/e1xx/repos/nap/metamorph/target/metamorph-1.0-SNAPSHOT.jar 
/Users/e1xx/repos/nap/metamorph/src/dev/resources/metamorph-semantics-customer.json


--packages org.apache.spark:spark-avro_2.11:2.4.0 --class com.mahen.spark.Extractor --master yarn --deploy-mode cluster --driver-memory 4g --num-executors 2 --executor-memory 2g --executor-cores 2
