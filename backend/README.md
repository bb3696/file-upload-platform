# File API

[Project overview](../README.md) · [Client setup](../frontend/README.md)

The service uses Java 17, Spring Boot 3.5.3 and the AWS SDK for Java v2. The [controller](src/main/java/com/tonyyang/fileuploadlookup/controller/FileUploadController.java) exposes four routes.

| Method | Path | Result |
| --- | --- | --- |
| POST | `/api/files/upload` | Accepts a multipart field named `file` and writes to S3 and DynamoDB |
| GET | `/api/files` | Returns a JSON array of file metadata with sizes in bytes |
| GET | `/api/files/` | Returns the health check text `OK` |
| DELETE | `/api/files/delete/{filename}` | Removes the S3 object, then the DynamoDB item |

The trailing slash distinguishes the health check from the list route. The [multipart configuration](src/main/resources/application.properties) limits both the file and the entire request to 10 MB.

## Run locally

For tests without AWS, follow the [test instructions](../README.md#run-the-backend-tests). For live requests, use an isolated S3 bucket and a DynamoDB table with a string partition key named `filename`. Configure the AWS SDK with credentials for those resources. Uploads and deletes change real AWS data.

From the `backend` directory, replace the bucket, table and region with your own values.

```sh
APP_S3_BUCKET=your-test-bucket \
APP_DYNAMODB_TABLE=YourTestTable \
AWS_REGION=us-east-1 \
SERVER_ADDRESS=127.0.0.1 \
sh mvnw spring-boot:run
```

In a second terminal, check the local service and list metadata.

```sh
curl -fsS http://127.0.0.1:8080/api/files/
curl -fsS http://127.0.0.1:8080/api/files
```

## Lambda functions

The [notification handler](lambda/notify_on_upload/handler.py) consumes DynamoDB stream records and uses `SNS_TOPIC_ARN`. The separate [lookup handler](lambda/lookup_files/handler.py) serves the API Gateway lookup route and formats sizes as strings in KB. The React client expects numeric byte counts, so use the Spring list endpoint for local development.
