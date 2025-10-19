## E-Commerce Microservices Platform - GitHub Wiki Documentation
main]
  pull_request:
    branches: [main]

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: ecommerce
  ECS_CLUSTER: ecommerce-cluster

jobs:
  build-and-test:
    name: Build and Test
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: maven
      
      - name: Run tests
        run: mvn clean test
      
      - name: Build with Maven
        run: mvn clean package -DskipTests
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: jar-files
          path: '**/target/*.jar'

  build-and-push-docker:
    name: Build and Push Docker Images
    runs-on: ubuntu-latest
    needs: build-and-test
    if: github.ref == 'refs/heads/main'
    
    strategy:
      matrix:
        service: [user-service, product-service, cart-service, order-service, payment-service]
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build, tag, and push image to Amazon ECR
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          cd ${{ matrix.service }}
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:$IMAGE_TAG .
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:$IMAGE_TAG \
                     $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY/${{ matrix.service }}:latest

  deploy-to-ecs:
    name: Deploy to ECS
    runs-on: ubuntu-latest
    needs: build-and-push-docker
    if: github.ref == 'refs/heads/main'
    
    strategy:
      matrix:
        service: [user-service, product-service, cart-service, order-service, payment-service]
    
    steps:
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      
      - name: Update ECS service
        run: |
          aws ecs update-service \
            --cluster ${{ env.ECS_CLUSTER }} \
            --service ${{ matrix.service }} \
            --force-new-deployment
      
      - name: Wait for service to stabilize
        run: |
          aws ecs wait services-stable \
            --cluster ${{ env.ECS_CLUSTER }} \
            --services ${{ matrix.service }}

  notify:
    name: Send Notifications
    runs-on: ubuntu-latest
    needs: [build-and-test, build-and-push-docker, deploy-to-ecs]
    if: always()
    
    steps:
      - name: Send Slack notification
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: 'Deployment to ECS completed!'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Pipeline Stages Explained

**Stage 1: Build and Test**
- Checks out code from repository
- Sets up Java 17 environment
- Runs all unit tests
- Builds JAR files for all services
- Uploads artifacts for later stages

**Stage 2: Build and Push Docker Images**
- Builds Docker images for each microservice
- Tags images with commit SHA and 'latest'
- Pushes images to Amazon ECR
- Runs in parallel for all services

**Stage 3: Deploy to ECS**
- Updates ECS services with new images
- Forces new deployment
- Waits for services to become stable
- Ensures zero-downtime deployment

**Stage 4: Notify**
- Sends notifications to Slack/Email
- Reports success or failure
- Provides deployment details

### Required GitHub Secrets

Set these in your GitHub repository settings (Settings > Secrets):

```
AWS_ACCESS_KEY_ID          - Your AWS access key
AWS_SECRET_ACCESS_KEY      - Your AWS secret key
SLACK_WEBHOOK              - Slack webhook for notifications
SONAR_TOKEN                - SonarQube token (for code quality)
```

---

## Monitoring & Logging

### AWS CloudWatch Integration

**Enable CloudWatch Logs for ECS**:

Each task definition includes log configuration:

```json
"logConfiguration": {
  "logDriver": "awslogs",
  "options": {
    "awslogs-group": "/ecs/user-service",
    "awslogs-region": "us-east-1",
    "awslogs-stream-prefix": "ecs"
  }
}
```

### Spring Boot Actuator

**Add dependencies**:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

**Configure actuator endpoints**:
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
  metrics:
    export:
      prometheus:
        enabled: true
```

**Available Health Check Endpoints**:
- `GET /actuator/health` - Overall health status
- `GET /actuator/info` - Application information
- `GET /actuator/metrics` - Application metrics
- `GET /actuator/prometheus` - Prometheus metrics

### Distributed Tracing with Sleuth

**Add dependency**:
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>
```

This automatically adds trace IDs to all logs, making it easy to track requests across services.

**Log format example**:
```
2025-10-19 10:30:45.123 INFO [user-service,a1b2c3d4,e5f6g7h8] UserController: User logged in
```

Where:
- `user-service` = Service name
- `a1b2c3d4` = Trace ID (same across all services for one request)
- `e5f6g7h8` = Span ID (unique per service)

### Monitoring Dashboard

**Key Metrics to Monitor**:

1. **Application Metrics**:
   - Request count per endpoint
   - Average response time
   - Error rate
   - Active users

2. **System Metrics**:
   - CPU usage
   - Memory usage
   - Disk I/O
   - Network traffic

3. **Business Metrics**:
   - Orders per hour
   - Revenue
   - Cart abandonment rate
   - Popular products

### Setting Up CloudWatch Alarms

```bash
# High CPU alarm
aws cloudwatch put-metric-alarm \
  --alarm-name user-service-high-cpu \
  --alarm-description "Alert when CPU exceeds 80%" \
  --metric-name CPUUtilization \
  --namespace AWS/ECS \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2

# High error rate alarm
aws cloudwatch put-metric-alarm \
  --alarm-name user-service-high-errors \
  --alarm-description "Alert when error rate exceeds 5%" \
  --metric-name 5xxErrors \
  --namespace AWS/ApplicationELB \
  --statistic Sum \
  --period 60 \
  --threshold 5 \
  --comparison-operator GreaterThanThreshold
```

---

## API Documentation

### Swagger/OpenAPI Integration

**Add dependencies**:
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.2.0</version>
</dependency>
```

**Configuration**:
```java
@Configuration
public class OpenApiConfig {
    
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("E-Commerce Microservices API")
                .version("1.0")
                .description("Complete API documentation for all microservices")
                .contact(new Contact()
                    .name("Support Team")
                    .email("support@ecommerce.com")))
            .addSecurityItem(new SecurityRequirement().addList("bearerAuth"))
            .components(new Components()
                .addSecuritySchemes("bearerAuth", 
                    new SecurityScheme()
                        .type(SecurityScheme.Type.HTTP)
                        .scheme("bearer")
                        .bearerFormat("JWT")));
    }
}
```

**Access Swagger UI**:
- User Service: `http://localhost:8081/swagger-ui.html`
- Product Service: `http://localhost:8082/swagger-ui.html`
- Cart Service: `http://localhost:8083/swagger-ui.html`
- Order Service: `http://localhost:8084/swagger-ui.html`
- Payment Service: `http://localhost:8085/swagger-ui.html`

### API Documentation Example

**User Service API**:

#### POST /api/users/register
Register a new user

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "name": "John Doe",
  "phoneNumber": "+1234567890"
}
```

**Response** (201 Created):
```json
{
  "id": 1,
  "email": "user@example.com",
  "name": "John Doe",
  "role": "CUSTOMER",
  "createdAt": "2025-10-19T10:30:00Z"
}
```

**Error Response** (400 Bad Request):
```json
{
  "timestamp": "2025-10-19T10:30:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Email already exists",
  "path": "/api/users/register"
}
```

#### POST /api/users/login
Authenticate user and receive JWT token

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response** (200 OK):
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "type": "Bearer",
  "expiresIn": 86400,
  "user": {
    "id": 1,
    "email": "user@example.com",
    "name": "John Doe",
    "role": "CUSTOMER"
  }
}
```

### Postman Collection

We provide a complete Postman collection for testing all APIs.

**Import the collection**:
1. Download `postman_collection.json` from repository
2. Open Postman
3. Click Import
4. Select the file
5. Collection will be added with all endpoints

**Environment Variables**:
```json
{
  "base_url": "http://localhost:8080",
  "jwt_token": "",
  "user_id": ""
}
```

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: Service Not Registering with Eureka

**Symptoms**:
- Service starts but doesn't appear in Eureka dashboard
- Other services can't discover the service

**Solutions**:

1. Check Eureka configuration:
```yaml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/  # Correct URL?
    register-with-eureka: true  # Should be true
    fetch-registry: true  # Should be true
```

2. Verify network connectivity:
```bash
curl http://localhost:8761/eureka/apps
```

3. Check application name is set:
```yaml
spring:
  application:
    name: user-service  # Must be set!
```

---

#### Issue 2: JWT Token Validation Fails

**Symptoms**:
- "Invalid JWT token" error
- 401 Unauthorized responses

**Solutions**:

1. Verify token is being sent correctly:
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:8080/api/products
```

2. Check token hasn't expired:
```java
// JWT tokens expire after configured time
jwt.expiration=86400000  // 24 hours in milliseconds
```

3. Ensure JWT secret is same across all services:
```yaml
jwt:
  secret: ${JWT_SECRET}  # Must be identical everywhere
```

4. Validate token format:
```
Correct: Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Wrong:   Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

#### Issue 3: Database Connection Failed

**Symptoms**:
- Application fails to start
- "Connection refused" errors
- "Unknown database" errors

**Solutions**:

1. Verify PostgreSQL is running:
```bash
docker ps | grep postgres
# or
sudo systemctl status postgresql
```

2. Check database credentials:
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/ecommerce
    username: postgres
    password: your_password  # Correct password?
```

3. Ensure database exists:
```bash
psql -U postgres -c "CREATE DATABASE ecommerce;"
```

4. Test connection manually:
```bash
psql -h localhost -U postgres -d ecommerce
```

5. Check firewall rules (AWS RDS):
```bash
# Security group should allow inbound traffic on port 5432
# from ECS tasks or your IP
```

---

#### Issue 4: Service Communication Fails

**Symptoms**:
- Services can't call each other
- "Connection refused" when one service calls another
- Timeout errors

**Solutions**:

1. Check services are registered with Eureka:
```bash
# Visit Eureka dashboard
http://localhost:8761
```

2. Use service name (not localhost):
```java
// Wrong
String url = "http://localhost:8082/api/products";

// Correct (with service discovery)
String url = "http://PRODUCT-SERVICE/api/products";
```

3. Verify RestTemplate is load-balanced:
```java
@Bean
@LoadBalanced  // Don't forget this!
public RestTemplate restTemplate() {
    return new RestTemplate();
}
```

4. Check network configuration in Docker:
```yaml
# Services should be on same network
networks:
  - ecommerce-network
```

---

#### Issue 5: ECS Task Fails to Start

**Symptoms**:
- ECS service shows tasks starting and stopping repeatedly
- Task status shows "STOPPED"

**Solutions**:

1. Check CloudWatch logs:
```bash
aws logs tail /ecs/user-service --follow
```

2. Verify task definition:
```bash
aws ecs describe-task-definition --task-definition user-service
```

3. Common issues:
   - Insufficient CPU/Memory allocation
   - Wrong container image
   - Environment variables missing
   - Secrets not accessible

4. Check IAM permissions:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "*"
    }
  ]
}
```

---

#### Issue 6: High Memory Usage

**Symptoms**:
- Service crashes with OutOfMemoryError
- Slow response times
- ECS tasks restarting

**Solutions**:

1. Increase JVM heap size:
```dockerfile
ENTRYPOINT ["java", "-Xms512m", "-Xmx1024m", "-jar", "app.jar"]
```

2. Optimize database queries:
```java
// Use pagination
Page<Product> products = productRepository.findAll(PageRequest.of(0, 20));

// Fetch only needed fields
@Query("SELECT new ProductDTO(p.id, p.name, p.price) FROM Product p")
List<ProductDTO> findAllLight();
```

3. Enable connection pooling:
```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
```

4. Increase ECS task memory:
```json
{
  "memory": "1024",  // Increase from 512
  "cpu": "512"
}
```

---

#### Issue 7: Email Not Sending

**Symptoms**:
- Emails not received
- Authentication errors in logs

**Solutions**:

1. For Gmail, enable "Less secure app access" or use App Password:
   - Go to Google Account settings
   - Security > 2-Step Verification
   - App passwords > Generate new password

2. Check SMTP configuration:
```yaml
spring:
  mail:
    host: smtp.gmail.com
    port: 587  # TLS port
    username: your-email@gmail.com
    password: your-app-password  # Not your regular password!
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enable: true
            required: true
```

3. Test email manually:
```java
@SpringBootTest
class EmailServiceTest {
    @Autowired
    private EmailService emailService;
    
    @Test
    void testSendEmail() {
        emailService.sendTestEmail("recipient@example.com");
    }
}
```

---

### Debugging Tips

**Enable Debug Logging**:
```yaml
logging:
  level:
    root: INFO
    com.ecommerce: DEBUG
    org.springframework.security: DEBUG
    org.hibernate.SQL: DEBUG
```

**Check Service Health**:
```bash
# Check all services
for port in 8081 8082 8083 8084 8085; do
  echo "Checking port $port..."
  curl http://localhost:$port/actuator/health
done
```

**View Docker Logs**:
```bash
docker-compose logs -f user-service
```

**Check Eureka Registry**:
```bash
curl http://localhost:8761/eureka/apps | jq
```

**Test JWT Token**:
```bash
# Decode JWT (without verification)
echo "YOUR_TOKEN" | cut -d'.' -f2 | base64 -d | jq
```

---

## Contributing

### How to Contribute

We welcome contributions! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Make your changes**
4. **Write/update tests**
5. **Commit your changes**:
   ```bash
   git commit -m "Add amazing feature"
   ```
6. **Push to your fork**:
   ```bash
   git push origin feature/amazing-feature
   ```
7. **Open a Pull Request**

### Code Style Guidelines

**Java Code Style**:
- Follow Google Java Style Guide
- Use meaningful variable names
- Add JavaDoc comments for public methods
- Keep methods short and focused

**Example**:
```java
/**
 * Creates a new user account and sends welcome email.
 *
 * @param userDto User registration data
 * @return Created user with generated ID
 * @throws UserAlreadyExistsException if email is already registered
 */
public User createUser(UserRegistrationDto userDto) {
    // Implementation
}
```

**Commit Message Format**:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Example**:
```
feat(user-service): add password reset functionality

- Add forgot password endpoint
- Implement email token generation
- Add password reset endpoint with token validation

Closes #123
```

### Running Tests

```bash
# Run all tests
mvn test

# Run specific service tests
cd user-service
mvn test

# Run integration tests
mvn verify

# Generate coverage report
mvn jacoco:report
```

### Code Review Checklist

Before submitting a PR, ensure:

- [ ] All tests pass
- [ ] Code follows style guidelines
- [ ] New features have tests
- [ ] Documentation is updated
- [ ] No sensitive data (passwords, keys) in code
- [ ] Commit messages are clear
- [ ] Branch is up to date with main

---

## Additional Resources

### Official Documentation

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Cloud Netflix](https://spring.io/projects/spring-cloud-netflix)
- [Spring Security](https://spring.io/projects/spring-security)
- [AWS ECS Documentation](https://docs.aws.amazon.com/ecs/)
- [Docker Documentation](https://docs.docker.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

### Tutorials and Guides

- [Microservices with Spring Boot](https://spring.io/guides/gs/service-registration-and-discovery)
- [JWT Authentication in Spring](https://www.baeldung.com/spring-security-oauth-jwt)
- [Docker Compose for Microservices](https://docs.docker.com/compose/)
- [AWS ECS Fargate Tutorial](https://aws.amazon.com/getting-started/hands-on/deploy-docker-containers/)

### Community and Support

- **Stack Overflow**: Tag your questions with `spring-boot`, `microservices`, `aws-ecs`
- **GitHub Issues**: Report bugs and request features
- **Discord/Slack**: Join our community chat
- **Email**: support@ecommerce.com

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Changelog

### Version 1.0.0 (2025-10-19)

**Initial Release**:
- ✅ Complete microservices architecture
- ✅ JWT authentication and authorization
- ✅ Service discovery with Eureka
- ✅ API Gateway implementation
- ✅ Email notification system
- ✅ Docker containerization
- ✅ AWS ECS deployment
- ✅ CI/CD with GitHub Actions

### Upcoming Features

**Version 1.1.0 (Planned)**:
- [ ] Product recommendation engine
- [ ] Advanced search with Elasticsearch
- [ ] Real-time inventory updates with WebSockets
- [ ] Multi-language support
- [ ] Customer reviews and ratings
- [ ] Wishlist functionality

**Version 1.2.0 (Planned)**:
- [ ] Mobile app (React Native)
- [ ] Admin dashboard
- [ ] Analytics and reporting
- [ ] Promotional codes and discounts
- [ ] Multi-vendor support

---

## FAQ

**Q: Can I use a different database instead of PostgreSQL?**  
A: Yes! Just update the dependencies and datasource configuration. The application works with MySQL, MariaDB, or any JPA-supported database.

**Q: How do I scale individual services?**  
A: In AWS ECS, update the desired count in your service definition. You can also set up auto-scaling based on CPU/memory usage.

**Q: Is this production-ready?**  
A: The architecture is production-ready, but you should:
- Add comprehensive monitoring
- Implement circuit breakers (Resilience4j)
- Set up backup and disaster recovery
- Conduct security audits
- Load test your system

**Q: Can I deploy without AWS?**  
A: Absolutely! You can deploy to:
- Google Cloud (GKE)
- Azure (AKS)
- On-premises Kubernetes
- Digital Ocean
- Heroku

**Q: How do I handle file uploads (product images)?**  
A: Integrate AWS S3 or similar object storage. Add an endpoint to upload files and store URLs in the database.

**Q: What about payment gateway integration?**  
A: The payment service is designed to integrate with Stripe, PayPal, or any payment gateway. Update the PaymentService with your provider's SDK.

---

**Last Updated**: October 19, 2025  
**Contributors**: Development Team  
**Repository**: https://github.com/yourusername/ecommerce-microservices

---

## Quick Links

| Resource | Link |
|----------|------|
| 📖 Main Documentation | [README.md](README.md) |
| 🏗️ Architecture Diagram | [docs/architecture.md](docs/architecture.md) |
| 🔐 Security Guide | [docs/security.md](docs/security.md) |
| 🚀 Deployment Guide | [docs/deployment.md](docs/deployment.md) |
| 🧪 Testing Guide | [docs/testing.md](docs/testing.md) |
| 📊 API Reference | [docs/api-reference.md](docs/api-reference.md) |
| 🐛 Issue Tracker | [GitHub Issues](https://github.com/yourusername/ecommerce-microservices/issues) |
| 💬 Discussions | [GitHub Discussions](https://github.com/yourusername/ecommerce-microservices/discussions) |

---

*Built with ❤️ by the Development Team*

