# Spring Boot

> 相關筆記：[[Java]] | [[OOP]] | [[Database]] | [[Docker]]

---

## 一句話理解 Spring Boot

> Spring Boot 是 Spring Framework 的「懶人包」——把所有繁瑣的設定都幫你做好了，讓你專注在寫業務邏輯。

```
Spring Framework（強大但設定複雜）
         ↓ Spring Boot 包裝它
Spring Boot（自動設定 + 快速啟動）
```

---

## Spring Boot vs Spring Framework

| | Spring Framework | Spring Boot |
|--|-----------------|-------------|
| 設定方式 | 大量 XML / Java Config | 幾乎零設定（自動設定） |
| 啟動難度 | 高（需要設定 Tomcat 等） | 低（內建 Tomcat，直接跑） |
| 依賴管理 | 手動管理版本 | Starter 自動處理版本相容 |
| 適合情境 | 需要細緻控制 | 快速開發、微服務 |

**自動設定（Auto-Configuration）原理：**
```
你加了 spring-boot-starter-web
   ↓
Spring Boot 偵測到這個 dependency
   ↓
自動設定：Tomcat、DispatcherServlet、Jackson（JSON轉換）...
   ↓
你只需要寫 @RestController，就能收 HTTP 請求
```

---

## Starter Dependency

> 一行依賴，幫你把相關的所有函式庫都打包進來。

```xml
<!-- pom.xml -->
<!-- 只加這一行，就包含了 Spring MVC、Tomcat、Jackson... -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- 資料庫相關：JPA + Hibernate -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- 安全性 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

---

## IoC 控制反轉 & DI 依賴注入

### 白話解釋

**IoC（Inversion of Control）：**
> 傳統：你自己 `new` 物件；IoC：你告訴 Spring「我需要這個」，Spring 幫你建立並管理。

**DI（Dependency Injection）：**
> Spring 把你需要的物件「注入」進來，你不用自己建立。

```java
// 傳統方式（你自己管）
public class OrderService {
    private UserRepository userRepo = new UserRepository(); // 自己 new
    private EmailService emailService = new EmailService(); // 自己 new
    // 問題：耦合度高！改 UserRepository 就要改這裡
}

// Spring 方式（Spring 幫你管）
@Service
public class OrderService {
    private final UserRepository userRepo;
    private final EmailService emailService;

    // Constructor Injection（推薦方式）
    public OrderService(UserRepository userRepo, EmailService emailService) {
        this.userRepo = userRepo;           // Spring 自動注入
        this.emailService = emailService;   // Spring 自動注入
    }
}
```

> 這正是 [[OOP]] SOLID 原則中 D（Dependency Inversion）的實踐！

---

## Bean 是什麼

> Spring 管理的物件就叫 **Bean**。Spring 容器負責建立、管理、銷毀這些 Bean。

### 常用宣告 Bean 的方式

```java
@Component          // 通用元件
@Service            // 業務邏輯層（語意上的 @Component）
@Repository         // 資料存取層（語意上的 @Component）
@Controller         // MVC 控制器
@RestController     // REST API 控制器（= @Controller + @ResponseBody）

// 也可以用 @Configuration + @Bean 手動定義
@Configuration
public class AppConfig {
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(); // Spring 管理這個 Bean
    }
}
```

### Bean Scope（生命週期範圍）

| Scope | 說明 | 使用時機 |
|-------|------|--------|
| `singleton`（預設） | 整個 Spring 容器只有一個實例 | 大多數情況（Service、Repository） |
| `prototype` | 每次注入都建立新實例 | 有狀態的物件 |
| `request` | 每個 HTTP 請求一個實例 | Web 應用 |
| `session` | 每個 HTTP Session 一個實例 | Web 應用 |

```java
@Component
@Scope("prototype") // 每次注入都是新的
public class ShoppingCart {
    private List<Item> items = new ArrayList<>();
}
```

### Bean 生命週期

```
Spring 容器啟動
       ↓
掃描並建立 Bean（@ComponentScan）
       ↓
注入依賴（DI）
       ↓
執行 @PostConstruct 方法（初始化後的邏輯）
       ↓
應用程式運行中...
       ↓
執行 @PreDestroy 方法（銷毀前的邏輯）
       ↓
Spring 容器關閉
```

```java
@Component
public class DatabasePool {
    @PostConstruct
    public void init() {
        System.out.println("連線池初始化"); // Bean 建立後執行
    }

    @PreDestroy
    public void cleanup() {
        System.out.println("連線池關閉"); // Bean 銷毀前執行
    }
}
```

---

## REST API 寫法

### 基本架構（MVC 三層）

```
請求 Request
     ↓
@RestController（接收請求，返回 JSON）
     ↓
@Service（業務邏輯）
     ↓
@Repository（資料存取）
     ↓
Database
```

### Controller 範例

```java
@RestController
@RequestMapping("/api/users") // 所有路由的前綴
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    // GET /api/users
    @GetMapping
    public List<User> getAllUsers() {
        return userService.findAll();
    }

    // GET /api/users/42
    @GetMapping("/{id}")
    public User getUserById(@PathVariable Long id) {
        return userService.findById(id);
    }

    // GET /api/users?name=Shawn&age=30
    @GetMapping("/search")
    public List<User> searchUsers(
            @RequestParam String name,
            @RequestParam(required = false, defaultValue = "0") Integer age) {
        return userService.search(name, age);
    }

    // POST /api/users
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED) // 回傳 201
    public User createUser(@RequestBody UserRequest request) {
        return userService.create(request);
    }

    // PUT /api/users/42
    @PutMapping("/{id}")
    public User updateUser(@PathVariable Long id, @RequestBody UserRequest request) {
        return userService.update(id, request);
    }

    // DELETE /api/users/42
    @DeleteMapping("/{id}")
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
}
```

---

## @RequestBody vs @PathVariable vs @RequestParam

| 注解 | 資料來自 | 範例 URL | 適合場景 |
|------|---------|---------|---------|
| `@PathVariable` | URL 路徑 | `/users/42` | 資源 ID |
| `@RequestParam` | URL 查詢參數 | `/users?name=Shawn` | 過濾、分頁 |
| `@RequestBody` | 請求 Body（JSON） | POST body: `{"name":"Shawn"}` | 建立/更新資料 |

```java
// 三種方式同時出現的例子：
// PATCH /api/users/42/orders?notify=true
// Body: {"status": "SHIPPED"}

@PatchMapping("/{userId}/orders")
public Order updateOrder(
        @PathVariable Long userId,           // 來自路徑 /42
        @RequestParam boolean notify,         // 來自 ?notify=true
        @RequestBody OrderUpdateRequest body) // 來自 JSON Body
{
    return orderService.update(userId, body, notify);
}
```

---

## application.properties / application.yml

> 應用程式的設定中心，集中管理所有設定值。

```yaml
# application.yml（YAML 格式，比 .properties 更易讀）
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
    password: secret
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update  # 自動更新 table 結構
    show-sql: true      # 印出 SQL 語句（除錯用）

# 自訂設定值
app:
  jwt-secret: my-secret-key
  token-expire-days: 7
```

**在程式中讀取自訂設定：**
```java
@Component
public class AppProperties {
    @Value("${app.jwt-secret}")
    private String jwtSecret;

    @Value("${app.token-expire-days}")
    private int tokenExpireDays;
}
```

**多環境設定：**
```
application.yml          → 共用設定
application-dev.yml      → 開發環境
application-prod.yml     → 正式環境
```

```bash
# 啟動時指定環境
java -jar app.jar --spring.profiles.active=prod
```

---

## Spring Data JPA

> 讓你幾乎不用寫 SQL，就能操作資料庫。

### Repository 層

```java
// Entity：對應資料庫的 table
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    private String email;
    // getter / setter...
}

// Repository：繼承 JpaRepository，自動獲得 CRUD 方法
public interface UserRepository extends JpaRepository<User, Long> {
    // Spring Data 自動實作以下方法（根據方法名稱！）
    List<User> findByName(String name);
    Optional<User> findByEmail(String email);
    List<User> findByAgeGreaterThan(int age);

    // 自訂 JPQL
    @Query("SELECT u FROM User u WHERE u.name LIKE %:keyword%")
    List<User> searchByName(@Param("keyword") String keyword);
}

// Service 層使用
@Service
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public List<User> findAll() {
        return userRepository.findAll(); // JpaRepository 內建的方法
    }

    public User findById(Long id) {
        return userRepository.findById(id)
                .orElseThrow(() -> new RuntimeException("User not found"));
    }
}
```

**JpaRepository 內建方法：**
```java
userRepository.findAll()        // 查全部
userRepository.findById(id)     // 查一筆
userRepository.save(user)       // 新增或更新
userRepository.deleteById(id)   // 刪除
userRepository.count()          // 計數
userRepository.existsById(id)   // 是否存在
```

---

## Filter vs Interceptor

> 兩者都能攔截 HTTP 請求，但層級不同。

```
HTTP Request
     ↓
  [ Filter ]       ← Servlet 層，Spring 管不到的地方也能用
     ↓
  DispatcherServlet
     ↓
  [ Interceptor ]  ← Spring MVC 層，能存取 HandlerMethod 資訊
     ↓
  Controller
```

| | Filter | Interceptor |
|--|--------|-------------|
| 所屬層 | Servlet（Java EE） | Spring MVC |
| 設定方式 | 實作 `javax.servlet.Filter` | 實作 `HandlerInterceptor` |
| 能存取 Spring Bean | 可以（但麻煩） | 輕鬆存取 |
| 適合用途 | 跨域（CORS）、編碼、日誌 | 權限驗證、效能監控、日誌 |

```java
// Filter 範例
@Component
public class LoggingFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        System.out.println("Request 進來了");
        chain.doFilter(request, response); // 繼續往下
        System.out.println("Response 出去了");
    }
}

// Interceptor 範例
@Component
public class AuthInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        String token = request.getHeader("Authorization");
        if (token == null) {
            response.setStatus(401);
            return false; // 攔截，不往下執行
        }
        return true; // 放行
    }
}
```

---

## 常見 HTTP 狀態碼

| 狀態碼 | 意義 | 使用情境 |
|--------|------|--------|
| 200 OK | 成功 | GET 成功 |
| 201 Created | 建立成功 | POST 成功 |
| 204 No Content | 成功但無回應 | DELETE 成功 |
| 400 Bad Request | 請求格式錯誤 | 參數驗證失敗 |
| 401 Unauthorized | 未驗證身份 | 未登入 |
| 403 Forbidden | 無權限 | 權限不足 |
| 404 Not Found | 找不到資源 | ID 不存在 |
| 500 Internal Server Error | 伺服器錯誤 | 程式 bug |

---

## 全域例外處理

```java
@RestControllerAdvice // 攔截所有 Controller 的例外
public class GlobalExceptionHandler {

    @ExceptionHandler(RuntimeException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public Map<String, String> handleNotFound(RuntimeException e) {
        return Map.of("error", e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> handleValidation(MethodArgumentNotValidException e) {
        return Map.of("error", "請求格式錯誤");
    }
}
```

---

## 與 FastAPI 比較

> 見 [[FastAPI]] 了解 Python 的 Web 框架

| | Spring Boot | FastAPI |
|--|------------|---------|
| 語言 | Java | Python |
| 效能 | 高（JVM 預熱後） | 高（ASGI 非同步） |
| 型別安全 | 編譯期保證 | Pydantic 執行期驗證 |
| 啟動速度 | 較慢（JVM 預熱） | 快 |
| 適合情境 | 大型企業系統 | 快速開發、微服務、ML API |
| 自動文件 | Swagger UI（需設定） | 內建 /docs（自動生成） |

---

## 面試快速複習

- [ ] 說明 IoC 和 DI 的關係，並舉例
- [ ] `@Component`、`@Service`、`@Repository` 的差異（功能相同，語意不同）
- [ ] `@PathVariable`、`@RequestParam`、`@RequestBody` 各適用什麼情境
- [ ] singleton vs prototype scope 的差別
- [ ] JpaRepository 內建了哪些方法
- [ ] Filter 和 Interceptor 的層級差異
