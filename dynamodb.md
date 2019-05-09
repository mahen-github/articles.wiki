aws dynamodb scan --table-name tf-icon --region us-west-2 --filter-expression "usid = :s " \
--expression-attribute-values '{ ":s": { "S": "IEC::" }}'

aws dynamodb scan --table-name tf-icon --region us-west-2 --filter-expression "usid = :s " \
--expression-attribute-values '{ ":s": { "S": "ICON::5b5273f7-cdfb-4a02-8fbc-f91349669a71" }}'

aws dynamodb scan --table-name tf-icon--region us-west-2 --filter-expression "schemaVersion = :s" --expression-attribute-values '{ ":s": {"N" : "5"} }

aws dynamodb scan --table-name tf-icon --region us-west-2 --filter-expression "schemaVersion = :s" --expression-attribute-values '{ ":s": {"N" : "5"} }' --projection-expression "usid"