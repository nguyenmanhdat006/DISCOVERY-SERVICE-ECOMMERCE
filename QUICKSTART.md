# ⚡ QUICK START - DISCOVERY SERVICE

## 🚀 5-Minute Setup

### Step 1: Start the Discovery Service
```bash
cd /home/nguyendat/workspace/ecommerce-microservice/DISCOVERY-SERVICE-ECOMMERCE
./mvnw spring-boot:run
```

**Expected Output:**
```
...
:: Spring Boot :: (v4.0.3)
...
2026-03-01T... INFO 30112 --- Started DiscoveryApplication in X.XXX seconds
```

### Step 2: Access Eureka Dashboard
Open your browser and navigate to:
```
http://localhost:8761
```

You should see the **Eureka Dashboard** with:
- ✓ Instances registered (currently empty)
- ✓ System status: "UP"
- ✓ Environment information

---

## 📋 Configuration Summary

| Property | Value | Purpose |
|----------|-------|---------|
| Service Name | discovery | Service identifier in registry |
| Port | 8761 | Eureka Server HTTP port |
| Hostname | localhost | Server address |
| Self Registration | false | Server doesn't register itself |
| Self Fetch | false | Server doesn't fetch its own registry |
| Self Preservation | true | Keeps services during network issues |

---

## 🔌 Register a Service

To register another microservice (e.g., User Service):

### 1. Add Dependency to pom.xml
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

### 2. Configure application.yaml
```yaml
spring:
  application:
    name: user-service

eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka/
    register-with-eureka: true
    fetch-registry: true
```

### 3. Add Annotation to Main Class
```java
@SpringBootApplication
@EnableDiscoveryClient
public class UserServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }
}
```

### 4. Start the Service
```bash
./mvnw spring-boot:run
```

### 5. Verify in Dashboard
Visit http://localhost:8761
- You should see **USER-SERVICE** registered
- Status should show as **UP**

---

## 🎯 Key Endpoints

| Endpoint | Purpose |
|----------|---------|
| `http://localhost:8761` | Eureka Dashboard |
| `http://localhost:8761/eureka/apps` | List all registered apps (XML) |
| `http://localhost:8761/eureka/apps/SERVICE-NAME` | Get specific app info |
| `http://localhost:8761/actuator/health` | Health check endpoint |

---

## ❓ Troubleshooting

### Issue: "Failed to connect to localhost:8761"
- **Solution:** Ensure Discovery Service is running
- **Command:** Check if port 8761 is listening: `lsof -i :8761`

### Issue: Service not appearing in dashboard
- **Solution:** 
  1. Verify `register-with-eureka: true` in client service
  2. Check `eureka.client.serviceUrl.defaultZone` is correct
  3. Wait 30 seconds (heartbeat interval)
  4. Refresh dashboard

### Issue: "Connection refused" errors
- **Solution:** Ensure Discovery Service started successfully with no errors

---

## 📊 Monitoring Commands

### Check if Discovery Service is running
```bash
curl http://localhost:8761
# Returns HTML of Eureka dashboard
```

### Get JSON list of all services
```bash
curl http://localhost:8761/eureka/apps -H "Accept: application/json"
```

### Check service health
```bash
curl http://localhost:8761/actuator/health
# Returns: {"status":"UP"}
```

---

## 🛑 Stop the Service

```bash
# Press Ctrl+C in the terminal
# Or kill the process
kill -9 $(lsof -t -i :8761)
```

---

## 📚 Additional Resources

- **COPILOT.MD** - Detailed implementation guide
- **DEPLOYMENT_SUMMARY.md** - Complete deployment documentation
- **Spring Cloud Netflix** - Official documentation

---

## ✅ Checklist

- [ ] Discovery Service started on port 8761
- [ ] Eureka Dashboard accessible at http://localhost:8761
- [ ] No errors in console output
- [ ] Ready to register other services

**Everything ready? Start registering your microservices! 🎉**

