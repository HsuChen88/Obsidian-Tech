# OOP 物件導向程式設計

> 相關筆記：[[Java]] | [[Spring Boot]] | [[Software Engineering]]

---

## 一句話理解 OOP

> 把程式世界裡的一切，想成現實世界的「物件」。物件有**屬性**（是什麼）和**行為**（能做什麼）。

---

## 四大特性

### 1. 封裝 Encapsulation

**白話：** 把資料藏起來，只開放必要的門。

就像汽車的引擎蓋：你不需要知道引擎怎麼運作，只要踩油門就好。

```java
public class BankAccount {
    private double balance; // 私有，外部無法直接存取

    public void deposit(double amount) { // 公開方法才能操作
        if (amount > 0) balance += amount;
    }

    public double getBalance() {
        return balance;
    }
}
```

**重點：**
- `private` 屬性：外部不可直接改
- `public` 方法：提供受控的存取介面
- 好處：防止外部任意修改，維護資料一致性

---

### 2. 繼承 Inheritance

**白話：** 子類別「繼承」父類別的特性，再加上自己的特色。

就像「動物 → 狗」，狗是動物的一種，繼承了動物的基本特性，但又有自己的叫聲。

```java
public class Animal {
    public void eat() {
        System.out.println("吃東西");
    }
}

public class Dog extends Animal {
    public void bark() {
        System.out.println("汪汪！");
    }
}

// Dog 繼承了 eat()，又有自己的 bark()
Dog dog = new Dog();
dog.eat();   // 繼承自 Animal
dog.bark();  // Dog 自己的方法
```

**重點：**
- `extends` 關鍵字
- 子類別擁有父類別所有 `public`/`protected` 成員
- Java 只支援**單一繼承**（一個類別只能繼承一個父類別）

---

### 3. 多型 Polymorphism

**白話：** 同一個方法，對不同物件有不同的行為。

就像「發出聲音」這個動作，貓咪喵喵叫、狗狗汪汪叫，同樣的指令，不同的結果。

```java
public class Animal {
    public void makeSound() {
        System.out.println("...");
    }
}

public class Cat extends Animal {
    @Override
    public void makeSound() {
        System.out.println("喵喵！");
    }
}

public class Dog extends Animal {
    @Override
    public void makeSound() {
        System.out.println("汪汪！");
    }
}

// 多型的威力：同樣的呼叫，不同的結果
Animal[] animals = { new Cat(), new Dog() };
for (Animal a : animals) {
    a.makeSound(); // 各自執行自己的版本
}
```

**兩種多型：**
| 類型 | 時機 | 範例 |
|------|------|------|
| 編譯期多型（靜態） | 方法重載 Overloading | 同名方法，不同參數 |
| 執行期多型（動態） | 方法覆寫 Overriding | 子類別覆蓋父類別方法 |

---

### 4. 抽象 Abstraction

**白話：** 只定義「要做什麼」，不管「怎麼做」。

就像咖啡機的面板：你只需要按「濃縮咖啡」，不需要知道內部流程。

```java
// 抽象類別：有抽象方法，無法直接實例化
public abstract class Shape {
    public abstract double area(); // 只定義，不實作

    public void describe() {
        System.out.println("面積是：" + area());
    }
}

// 介面：純粹的契約
public interface Printable {
    void print(); // 所有實作者都必須提供這個方法
}

public class Circle extends Shape implements Printable {
    private double radius;

    public Circle(double radius) { this.radius = radius; }

    @Override
    public double area() {
        return Math.PI * radius * radius; // 自己決定怎麼算
    }

    @Override
    public void print() {
        System.out.println("這是一個圓形");
    }
}
```

**抽象類別 vs 介面：**
| | 抽象類別 | 介面 |
|---|---------|------|
| 方法 | 可有具體方法 | Java 8 前只能抽象方法 |
| 繼承 | 只能繼承一個 | 可實作多個 |
| 用途 | 共同基底邏輯 | 定義行為契約 |
| 關鍵字 | `abstract class` | `interface` / `implements` |

---

## UML Class Diagram 基本符號

```
┌─────────────────┐
│   <<ClassName>> │  ← 類別名稱
├─────────────────┤
│ - privateField  │  ← 屬性（- 私有 / + 公開 / # 保護）
│ + publicField   │
├─────────────────┤
│ + method()      │  ← 方法
└─────────────────┘
```

**關係符號：**

| 關係 | 符號 | 白話 | 範例 |
|------|------|------|------|
| 繼承 Inheritance | `──▷` (空心箭頭) | 「是一種」 | Dog 是 Animal |
| 實作 Realization | `- - ▷` (虛線空心) | 「履行契約」 | Cat 實作 Printable |
| 關聯 Association | `──→` | 「用到」 | Order 使用 Customer |
| 聚合 Aggregation | `◇──` (空心菱形) | 「有但可獨立存在」 | 部門 has 員工 |
| 組合 Composition | `◆──` (實心菱形) | 「不可分割」 | 房子 has 房間 |
| 依賴 Dependency | `- - →` | 「暫時用到」 | 方法參數 |

**聚合 vs 組合的差別：**
- **聚合**：員工離職，部門還在；部門解散，員工還活著 → 可獨立存在
- **組合**：房間拆掉，房子也毀了；房子沒了，房間也消失 → 生命週期綁定

---

## 設計模式 Design Patterns

> 前人總結的「解題套路」，面對常見問題的最佳解法。

### Singleton（單例模式）

**情境：** 整個系統只需要一個實例（如：設定管理、Logger）

```java
public class Config {
    private static Config instance; // 唯一實例

    private Config() {} // 私有建構子，外部無法 new

    public static Config getInstance() {
        if (instance == null) {
            instance = new Config();
        }
        return instance;
    }
}

// 使用方式
Config config = Config.getInstance(); // 永遠是同一個
```

---

### Factory（工廠模式）

**情境：** 建立物件的邏輯複雜，或想隱藏具體實作（如：[[Spring Boot]] 的 Bean 建立）

```java
public interface Notification {
    void send(String message);
}

public class EmailNotification implements Notification {
    public void send(String message) { /* 寄 Email */ }
}

public class SmsNotification implements Notification {
    public void send(String message) { /* 傳簡訊 */ }
}

// 工廠：根據類型決定建立哪個物件
public class NotificationFactory {
    public static Notification create(String type) {
        return switch (type) {
            case "email" -> new EmailNotification();
            case "sms"   -> new SmsNotification();
            default      -> throw new IllegalArgumentException("未知類型");
        };
    }
}

// 呼叫者不需知道具體類別
Notification n = NotificationFactory.create("email");
n.send("Hello!");
```

---

### Observer（觀察者模式）

**情境：** 一個事件發生，要通知多個物件（如：事件驅動、[[Kafka]] 消費者）

```java
// 被觀察者（Subject）
public class EventSystem {
    private List<Observer> observers = new ArrayList<>();

    public void subscribe(Observer o) { observers.add(o); }

    public void publish(String event) {
        for (Observer o : observers) {
            o.update(event); // 通知所有訂閱者
        }
    }
}

// 觀察者（Observer）
public interface Observer {
    void update(String event);
}

public class Logger implements Observer {
    public void update(String event) {
        System.out.println("記錄事件：" + event);
    }
}
```

---

### Strategy（策略模式）

**情境：** 同一件事有多種做法，可以在執行期動態替換（如：排序演算法、支付方式）

```java
// 策略介面
public interface SortStrategy {
    void sort(int[] data);
}

public class BubbleSort implements SortStrategy {
    public void sort(int[] data) { /* 泡泡排序 */ }
}

public class QuickSort implements SortStrategy {
    public void sort(int[] data) { /* 快速排序 */ }
}

// Context：使用策略
public class DataProcessor {
    private SortStrategy strategy;

    public DataProcessor(SortStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(SortStrategy strategy) {
        this.strategy = strategy; // 動態替換！
    }

    public void process(int[] data) {
        strategy.sort(data);
    }
}
```

---

## SOLID 原則

> 讓程式碼更**可維護**、**可擴展**、**可測試**的五大原則。

| 字母 | 原則 | 一句話 |
|------|------|--------|
| **S** | Single Responsibility | 一個類別只做一件事 |
| **O** | Open/Closed | 對擴展開放，對修改關閉 |
| **L** | Liskov Substitution | 子類別要能完全替代父類別 |
| **I** | Interface Segregation | 介面要小而精，不要塞太多方法 |
| **D** | Dependency Inversion | 依賴抽象，不依賴具體實作 |

**範例（D 原則）：**
```java
// 違反 DIP：高層直接依賴低層
public class OrderService {
    private MySQLDatabase db = new MySQLDatabase(); // 綁死了！
}

// 符合 DIP：依賴抽象介面
public class OrderService {
    private Database db; // 依賴介面

    public OrderService(Database db) { // 注入進來
        this.db = db;
    }
}
// 這就是 Spring Boot IoC/DI 的核心概念！→ 見 [[Spring Boot]]
```

---

## 面試快速複習

- [ ] 四大特性各舉一個生活例子
- [ ] 說出抽象類別與介面的差異
- [ ] 畫出 Singleton 的 UML
- [ ] 用一句話說出 Factory、Observer、Strategy 的使用情境
- [ ] SOLID 每個字母背後的完整原則名稱
