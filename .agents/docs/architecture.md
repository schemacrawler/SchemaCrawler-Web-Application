# Architecture

Spring Boot 4, Bootstrap and Thymeleaf templates, with the OpenAPI specification in `src/main/resources/api/schemacrawler-web-application.yaml`.

Flow: `DiagramRequestController` / `DiagramResultController` → `ProcessingService` (`@Async`) → `StorageService`, `NotificationService` and the SchemaCrawler library.

| Class | Role |
|-------|------|
| `DiagramRequestController` | Upload form at `/schemacrawler` |
| `DiagramResultController` | Diagrams at `/diagrams/{key}` |
| `ProcessingService` | Generates diagrams asynchronously |
| `AmazonS3StorageService` | `StorageService` on AWS S3 |
| `AmazonSESNotificationService` | `NotificationService` on AWS SES |

The thread pool is set in `AsyncConfiguration` (2 to 5 threads, queue of 500). The controller returns as soon as the job is queued.

Add a backend by implementing `StorageService` or `NotificationService`, not by adding conditions to an existing implementation.
