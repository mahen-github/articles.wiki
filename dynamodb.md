aws dynamodb --endpoint-url http://localhost:8000 --region us-west-2

aws dynamodb scan --table-name tf-icon --region us-west-2 --filter-expression "usid = :s " \
--expression-attribute-values '{ ":s": { "S": "IEC::" }}'

aws dynamodb scan --table-name tf-icon --region us-west-2 --filter-expression "usid = :s " \
--expression-attribute-values '{ ":s": { "S": "ICON::5b5273f7-cdfb-4a02-8fbc-f91349669a71" }}'

aws dynamodb scan --table-name tf-icon--region us-west-2 --filter-expression "schemaVersion = :s" --expression-attribute-values '{ ":s": {"N" : "5"} }

aws dynamodb scan --table-name tf-icon --region us-west-2 --filter-expression "schemaVersion = :s" --expression-attribute-values '{ ":s": {"N" : "5"} }' --projection-expression "usid"


LOCAL SCAN
===========
aws dynamodb scan --table-name tf-icon-test --region us-west-2 --filter-expression "schemaVersion = :s" --expression-attribute-values '{ ":s": {"N" : "5"} }' --projection-expression "usid" --endpoint-url http://localhost:8000

aws dynamodb scan --table-name tf-icon-test --region us-west-2  --projection-expression "usid" --endpoint-url http://localhost:8000


Query
==

aws dynamodb query --table-name tf-icon --region us-west-2 \
 --key-condition-expression 'usid = :id' \
 --expression-attribute-values '{ ":id": {"S": "ICON::79188e3d-28a5-4555-967e-fe71bb09545b"}}'




 aws dynamodb scan --table-name icon --region us-west-2 --endpoint-url http://localhost:8000
 aws dynamodb list-tables--region us-west-2 --endpoint-url http://localhost:8000


aws dynamodb list-tables --region us-west-2 --endpoint-url http://localhost:8000

aws dynamodb scan --table-name tf-ertm —region us-west-2 --endpoint-url http://localhost:8000

aws dynamodb scan --table-name icon —region us-west-2 --endpoint-url http://localhost:8000



