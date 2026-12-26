# File Upload Platform

A React client and a Java 17 / Spring Boot API for uploading, listing and deleting files. S3 holds the file contents. DynamoDB stores the filename, upload time, object URL and size so the client can list files without reading the objects.

[API and configuration](backend/README.md) · [React client](frontend/README.md) · [Terraform](terraform/)

## What happens on upload?

1. The [controller](backend/src/main/java/com/tonyyang/fileuploadlookup/controller/FileUploadController.java) accepts a multipart request at `POST /api/files/upload`.
2. The [storage service](backend/src/main/java/com/tonyyang/fileuploadlookup/service/FileMetadataService.java) streams the file to S3 under `uploads/<filename>` and writes a metadata record keyed by filename.
3. A new record generates an `INSERT` event on [DynamoDB Streams](terraform/dynamodb.tf). A [Python Lambda function](backend/lambda/notify_on_upload/handler.py) publishes the upload details to SNS. The HTTP request can finish without waiting for the notification.

## Run the backend tests

Use JDK 17 and the included Maven wrapper. The controller tests mock the service, and the metadata test mocks the AWS clients. Neither suite requires an AWS account.

```sh
cd backend
sh mvnw -Dtest=FileUploadControllerTest,FileMetadataServiceTest test
```

- [Controller tests](backend/src/test/java/com/tonyyang/fileuploadlookup/controller/FileUploadControllerTest.java) exercise multipart upload, listing and deletion through MockMvc.
- [Service test](backend/src/test/java/com/tonyyang/fileuploadlookup/service/FileMetadataServiceTest.java) checks how DynamoDB attributes map to the API model.

## Design trade-offs

- **File identity.** Reusing a filename writes to the same object key and table entry. The notification handler processes inserts only, so replacing an existing record skips the new-file notification.
- **Partial failures.** S3 and DynamoDB writes happen in sequence. If the second write fails, the object can exist without a matching record. A reconciliation job could detect these mismatches.
- **Listing.** The API returns one DynamoDB scan page. Larger collections would need a continuation token.

The [AWS configuration](terraform/) includes ECS, API Gateway and the [stream trigger](terraform/lambda.tf). Review the environment-specific resource names, deployment artifacts and access controls before deploying. The tests above run independently of that infrastructure.
