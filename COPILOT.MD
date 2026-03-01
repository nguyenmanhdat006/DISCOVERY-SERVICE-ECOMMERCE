# SERVICE DISCOVERY - GITHUB COPILOT GUIDE

**Port:** 8761 | **Files:** 1 | **Time:** 10 min

---

## 📁 STRUCTURE (1 file!)

```
src/main/java/com/ecommerce/servicediscovery/
└── ServiceDiscoveryApplication.java
```

---

## 🎯 IMPLEMENTATION

### ServiceDiscoveryApplication.java
```java
@SpringBootApplication
@EnableEurekaServer
public class ServiceDiscoveryApplication {
    public static void main(String[] args) {
        SpringApplication.run(ServiceDiscoveryApplication.class, args);
    }
}
```

**That's it! Just 1 file!**

---

## 🔌 HOW IT WORKS

**1. Services Register:**
```yaml
# In each service's application.yml
eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka/
```

**2. Eureka Tracks Services:**
- Service starts → Register with Eureka
- Service healthy → Send heartbeat every 30s
- Service down → Eureka removes after 90s

**3. Gateway Uses Eureka:**
```yaml
# Gateway uses lb://service-name
uri: lb://product-service
```

---

## 🌐 EUREKA DASHBOARD

**Access:** http://localhost:8761

**You'll see:**
- All registered services
- Instance count per service
- Health status
- Last heartbeat

---

## ⚙️ CLIENT CONFIGURATION

Add to ALL services (User, Product, Cart, etc.):

**pom.xml:**
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

**application.yml:**
```yaml
eureka:
  client:
    serviceUrl:
      defaultZone: http://localhost:8761/eureka/
    fetch-registry: true
    register-with-eureka: true
  instance:
    prefer-ip-address: true
```

**Main class:**
```java
@SpringBootApplication
@EnableDiscoveryClient  // Add this
public class UserServiceApplication { ... }
```

---

## 🧪 TESTING

```bash
# 1. Start Eureka
mvn spring-boot:run

# 2. Open dashboard
open http://localhost:8761

# 3. Start a service (e.g., User Service)
# Wait 30s

# 4. Check dashboard - should see USER-SERVICE registered!
```

---

## ⏱️ IMPLEMENTATION

**Total: 10 minutes**
- Create main class (5 min)
- Test registration (5 min)

---

## 🔥 BENEFITS

✅ **Dynamic Discovery** - Services find each other
✅ **Load Balancing** - Multiple instances supported
✅ **Health Checks** - Auto-remove dead services
✅ **Zero Config** - Just @EnableEurekaServer