# Testing

- JUnit 6 with Hamcrest: use `assertThat(actual, matcher)`, not `assertEquals` or `assertTrue`; `assertThrows` is fine for exceptions.
- Mock with Mockito.
- Name tests with `@DisplayName`.
- Keep `schemacrawler-testdb` and `schemacrawler-test-utility` in `test` scope.

## In This Repository

Uses Spring Boot Test and Testcontainers (LocalStack). Tests are in `src/test/java/us/fatehi/schemacrawler/webapp/test/`; they replace AWS with `FileSystemStorageService` and `LogNotificationService`.

| Test class | Type |
|------------|------|
| `RequestControllerTest`, `ResultControllerTest` | Spring MVC slice tests |
| `ControllerRoundtripTest` | Request and response flow |
| `RequestControllerAPITest`, `ResultControllerAPITest` | OpenAPI validation |
| `RequestControllerWithS3Test`, `LocalStackS3BucketTest` | S3 integration |
