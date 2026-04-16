# Java 核心概念

> 相關筆記：[[OOP]] | [[Spring Boot]] | [[Software Engineering]]

---

## 一句話理解 Java

> Java 是一門「寫一次，到處跑」的強型別物件導向語言。靠 **JVM（Java Virtual Machine）** 在任何平台上執行。

```
你寫的 .java 檔
       ↓ javac 編譯
    .class 檔（Bytecode）
       ↓ JVM 執行
  任何作業系統都能跑
```

---

## JVM / JDK / JRE 的差別

| 名詞 | 全名 | 是什麼 | 誰需要 |
|------|------|--------|--------|
| **JVM** | Java Virtual Machine | 執行 bytecode 的虛擬機 | 執行 Java 程式 |
| **JRE** | Java Runtime Environment | JVM + 標準函式庫 | 只要跑程式的人 |
| **JDK** | Java Development Kit | JRE + 編譯器 + 工具 | 開發者 |

> 記法：JDK ⊃ JRE ⊃ JVM（大包含小）

---

## 資料型別

### 基本型別（Primitive）
```java
byte   b = 127;          // 1 byte,  -128 ~ 127
short  s = 32767;        // 2 bytes
int    i = 2147483647;   // 4 bytes  ← 最常用
long   l = 100L;         // 8 bytes，要加 L
float  f = 3.14f;        // 4 bytes，要加 f
double d = 3.14159;      // 8 bytes  ← 最常用
boolean flag = true;     // true / false
char   c = 'A';          // 2 bytes，單引號
```

### 參考型別（Reference）
```java
String name = "Shawn";   // 物件，雙引號
int[]  arr  = {1, 2, 3}; // 陣列
List<String> list = new ArrayList<>();
```

**重要：`String` 是不可變的（immutable）**
```java
String s = "Hello";
s = s + " World"; // 不是修改原來的，而是建立新物件！
// 效能考量：大量字串操作用 StringBuilder
StringBuilder sb = new StringBuilder();
sb.append("Hello").append(" World");
String result = sb.toString();
```

---

## 物件與類別

```java
// 類別定義
public class Person {
    // 屬性（Field）
    private String name;
    private int age;

    // 建構子（Constructor）
    public Person(String name, int age) {
        this.name = name; // this 指向當前物件
        this.age = age;
    }

    // Getter / Setter
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    // 方法
    public void introduce() {
        System.out.println("我是 " + name + "，今年 " + age + " 歲");
    }

    // toString（常用於 debug）
    @Override
    public String toString() {
        return "Person{name=" + name + ", age=" + age + "}";
    }
}

// 使用
Person p = new Person("Shawn", 30);
p.introduce(); // 我是 Shawn，今年 30 歲
System.out.println(p); // Person{name=Shawn, age=30}
```

---

## 常用集合（Collections）

> 白話：Java 內建的「容器」，用來存放多個物件。

### 常用介面與實作對照

| 介面 | 常用實作 | 特性 | 使用時機 |
|------|---------|------|--------|
| `List` | `ArrayList` | 有序、可重複、隨機存取快 | 大多數情況 |
| `List` | `LinkedList` | 有序、插入/刪除快 | 頻繁插入刪除 |
| `Set` | `HashSet` | 無序、不重複 | 去重複 |
| `Set` | `LinkedHashSet` | 有插入順序、不重複 | 有序去重 |
| `Map` | `HashMap` | Key-Value、無序 | 查找/對應關係 |
| `Map` | `LinkedHashMap` | Key-Value、有插入順序 | 有序 Map |

```java
// List
List<String> list = new ArrayList<>();
list.add("Apple");
list.add("Banana");
list.get(0);        // "Apple"
list.size();        // 2
list.contains("Apple"); // true

// Map
Map<String, Integer> scores = new HashMap<>();
scores.put("Shawn", 95);
scores.put("Amy", 87);
scores.get("Shawn");        // 95
scores.containsKey("Amy");  // true
scores.getOrDefault("Bob", 0); // 0（不存在時的預設值）

// 遍歷 Map
for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
```

---

## 例外處理（Exception Handling）

```java
// 基本結構
try {
    int result = 10 / 0; // 可能拋出例外的程式碼
} catch (ArithmeticException e) {
    System.out.println("除以零錯誤：" + e.getMessage());
} catch (Exception e) {
    System.out.println("其他錯誤：" + e.getMessage());
} finally {
    System.out.println("不管有沒有例外，都會執行"); // 常用於釋放資源
}
```

**Checked vs Unchecked：**
| 類型 | 說明 | 例子 | 是否必須處理 |
|------|------|------|------------|
| Checked | 編譯期就要處理 | `IOException`、`SQLException` | 必須 try-catch 或 throws |
| Unchecked | 執行期才出現 | `NullPointerException`、`ArrayIndexOutOfBoundsException` | 不強制 |

```java
// 自訂例外
public class InsufficientFundsException extends RuntimeException {
    public InsufficientFundsException(String message) {
        super(message);
    }
}

// 拋出例外
public void withdraw(double amount) {
    if (amount > balance) {
        throw new InsufficientFundsException("餘額不足，目前餘額：" + balance);
    }
    balance -= amount;
}
```

---

## 介面與抽象類別（複習自 [[OOP]]）

```java
// 介面：定義契約
public interface Flyable {
    void fly();            // 抽象方法（必須實作）
    default void land() {  // Java 8+：預設實作
        System.out.println("降落");
    }
}

// 抽象類別：提供部分實作
public abstract class Vehicle {
    protected String brand;

    public Vehicle(String brand) { this.brand = brand; }

    public abstract void move(); // 子類別必須實作

    public void stop() {         // 已有實作
        System.out.println(brand + " 停止");
    }
}
```

---

## Java 8+ 重要特性

### Lambda 表達式

```java
// 傳統寫法
List<String> names = Arrays.asList("Banana", "Apple", "Cherry");
Collections.sort(names, new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.compareTo(b);
    }
});

// Lambda 寫法（簡潔多了！）
names.sort((a, b) -> a.compareTo(b));
// 更簡潔：
names.sort(String::compareTo);
```

### Stream API

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// 找出偶數，乘以 2，收集成新 List
List<Integer> result = numbers.stream()
    .filter(n -> n % 2 == 0)    // 過濾
    .map(n -> n * 2)             // 轉換
    .collect(Collectors.toList()); // 收集
// 結果：[4, 8, 12, 16, 20]

// 計算總和
int sum = numbers.stream()
    .reduce(0, Integer::sum);
```

### Optional（避免 NullPointerException）

```java
// 不用 Optional（危險）
String name = user.getName(); // 如果 user 是 null，就爆炸！

// 用 Optional（安全）
Optional<String> name = Optional.ofNullable(user)
    .map(User::getName);

name.ifPresent(n -> System.out.println("Name: " + n));
String result = name.orElse("匿名"); // 沒有值時的預設
```

---

## 存取修飾詞

| 修飾詞 | 同類別 | 同套件 | 子類別 | 其他 |
|--------|--------|--------|--------|------|
| `public` | ✅ | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| （無）package | ✅ | ✅ | ❌ | ❌ |
| `private` | ✅ | ❌ | ❌ | ❌ |

---

## static 關鍵字

```java
public class MathUtils {
    // static 屬性：屬於類別，不屬於物件
    public static final double PI = 3.14159;

    // static 方法：不需要建立物件就能呼叫
    public static int add(int a, int b) {
        return a + b;
    }
}

// 直接用類別名稱呼叫，不用 new
MathUtils.add(3, 5); // 8
MathUtils.PI;        // 3.14159
```

---

## 常用注解（Annotation）

```java
@Override      // 標示覆寫父類別方法（編譯器會幫你檢查）
@Deprecated    // 標示方法已過時
@SuppressWarnings("unchecked") // 壓制警告

// Spring 框架大量使用注解 → 見 [[Spring Boot]]
@Component     // 宣告這是 Spring 管理的 Bean
@Autowired     // 自動注入依賴
```

---

## 與 Python / JavaScript 比較

| 特性 | Java | Python | JavaScript |
|------|------|--------|-----------|
| 型別 | 靜態強型別 | 動態型別 | 動態型別 |
| 執行方式 | 編譯成 bytecode → JVM | 解釋執行 | 解釋執行（V8） |
| 並發 | Thread / ExecutorService | GIL 限制 | 事件迴圈（非同步） |
| 效能 | 高 | 中 | 中 |
| 學習曲線 | 較陡 | 平緩 | 平緩 |
| 常見用途 | 企業後端、Android | 數據科學、後端 | 前端、後端（Node） |

---

## 面試快速複習

- [ ] JVM / JDK / JRE 的差別
- [ ] `==` vs `.equals()` 的差別（比較地址 vs 比較內容）
- [ ] `ArrayList` vs `LinkedList` 的差別
- [ ] Checked vs Unchecked Exception
- [ ] Lambda 表達式語法
- [ ] `static` 的用途
