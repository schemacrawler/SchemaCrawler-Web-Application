# Running

```bash
# Run locally at http://localhost:8080 (no Docker)
mvn spring-boot:run -Dspring-boot.run.fork=false

# Build the Docker image
mvn -Ddocker.skip=false clean package

# Run the image
docker run -d --rm -e AWS_ACCESS_KEY_ID=... -e AWS_SECRET_ACCESS_KEY=... -e AWS_S3_BUCKET=... -p 8080:8080 schemacrawler/schemacrawler-webapp
```
