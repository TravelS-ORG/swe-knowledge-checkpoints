# Java Developer — Deep Study Guide

> Kiến thức Java từ core tới mid-level. Target: hiểu sâu cách Java vận hành, viết code hiệu quả, xử lý concurrent/distributed, và apply design patterns đúng chỗ. 8 Topics, 48 sub-sections.

## Roadmap tổng quan
JVM, JRE, JDK — Ba tầng khác nhau, developer cần JDK, production cần JRE
```text
Topic 1: JVM & Runtime Internals        ← Máy ảo Java hoạt động thế nào
Topic 2: OOP & Core Java                ← Nền tảng ngôn ngữ
Topic 3: Collections & Data Structures  ← Cấu trúc dữ liệu trong Java
Topic 4: Functional Java — Stream & Lambda ← Viết code modern, declarative
Topic 5: Concurrency & Multithreading   ← Xử lý đồng thời
Topic 6: I/O, Networking & Serialization ← Đọc ghi dữ liệu, giao tiếp mạng
Topic 7: Design Patterns & Best Practices ← Kiến trúc code sạch, scalable
Topic 8: Modern Java — Version Features ← Java 8/11/17/21 language evolution
```

---

# TOPIC 1: JVM & Runtime Internals

> Không cần biết từng bytecode instruction, nhưng phải hiểu JVM làm gì với code của bạn.

## 1.1 — JVM Architecture

- JVM, JRE, JDK — Ba tầng khác nhau, developer cần JDK, production cần JRE
- Class Loading — Bootstrap → Extension → Application class loader, delegation model (parent-first)
- Bytecode — `.java` → `javac` → `.class` (bytecode) → JVM interpret/compile, tại sao Java "compile once, run anywhere"
- JIT Compiler (Just-In-Time) — HotSpot detect "hot" methods → compile sang native code at runtime, C1 (client) vs C2 (server) compiler

## 1.2 — Memory Model (JMM)

- Runtime Data Areas — Method Area, Heap, Stack, PC Register, Native Method Stack
- Heap structure — Young Generation (Eden + Survivor S0/S1) → Old Generation (Tenured)
- Stack frame — Mỗi method call tạo 1 frame: local variables, operand stack, return address
- `StackOverflowError` — Recursion quá sâu, hết stack space
- `OutOfMemoryError` — Hết Heap (Java heap space) hoặc hết Metaspace

## 1.3 — Garbage Collection (GC)

- Reachability — Object không còn reference nào trỏ tới → eligible for GC
- GC Roots — Local variables, static fields, active threads, JNI references
- Minor GC vs Major GC vs Full GC — Young gen collection vs Old gen vs toàn bộ heap
- GC Algorithms — Serial, Parallel, CMS (deprecated), G1 (default từ Java 9), ZGC, Shenandoah
- GC Tuning basics — `-Xms`, `-Xmx`, `-XX:+UseG1GC`, `-XX:MaxGCPauseMillis`, GC logs
- `finalize()` — Tại sao deprecated, dùng `Cleaner` hoặc try-with-resources thay thế

## 1.4 — Performance & Monitoring

- JVM flags quan trọng — `-Xms`, `-Xmx`, `-XX:MetaspaceSize`, `-XX:+HeapDumpOnOutOfMemoryError`
- Profiling tools — `jconsole`, `jvisualvm`, `jmap`, `jstack`, `jstat`
- Thread dump — Cách đọc thread dump để tìm deadlock, blocked threads
- Heap dump — Analyze memory leak bằng Eclipse MAT hoặc VisualVM
- Benchmarking — JMH (Java Microbenchmark Harness), tại sao `System.currentTimeMillis()` không đủ chính xác

## 1.5 — JVM Tuning for High Traffic

- Heap sizing — `-Xms = -Xmx` (tránh resize at runtime), sizing theo workload (rule of thumb: live data set × 3–4)
- GC selection for low latency — G1 (balanced), ZGC (ultra-low pause <1ms), Shenandoah (low pause, RedHat)
- GC log analysis — `-Xlog:gc*`, GCViewer, GCEasy, identify long pauses, frequent full GC
- Thread stack size — `-Xss`, giảm khi có nhiều threads, default 512KB–1MB
- Metaspace tuning — `-XX:MetaspaceSize`, `-XX:MaxMetaspaceSize`, class loader leak detection
- JVM warmup — JIT chưa compile → cold start chậm, warm-up requests, AOT compilation (GraalVM native image)
- Container-aware JVM — `-XX:+UseContainerSupport` (default từ Java 10+), JVM đọc cgroup limits thay vì host resources

---

# TOPIC 2: OOP & Core Java

> Phần này ai cũng "biết" nhưng ít người hiểu sâu. Nắm kỹ để tránh bug ngớ ngẩn.

## 2.1 — OOP Principles

- Encapsulation — Data hiding, access modifiers (`private`, `protected`, `public`, package-private), getter/setter không phải lúc nào cũng cần
- Inheritance — `extends`, single inheritance, `super()`, constructor chain, tại sao "prefer composition over inheritance"
- Polymorphism — Compile-time (overloading) vs Runtime (overriding), method dispatch, `@Override`
- Abstraction — `abstract class` vs `interface`, khi nào dùng cái nào
- SOLID principles — Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion

## 2.2 — Type System & Generics

- Primitive vs Reference types — `int` vs `Integer`, autoboxing/unboxing, `null` chỉ apply cho reference
- `equals()` vs `==` — Reference equality vs value equality, contract giữa `equals()` và `hashCode()`
- `hashCode()` — Tại sao phải override cùng `equals()`, ảnh hưởng tới HashMap/HashSet
- Generics — Type parameter (`<T>`), bounded types (`<T extends Comparable>`), wildcard (`<?>`, `<? extends>`, `<? super>`)
- Type erasure — Generics chỉ tồn tại lúc compile, runtime bị xóa, hệ quả và workarounds
- `Comparable` vs `Comparator` — Natural ordering vs custom ordering

## 2.3 — String & Immutability

- String Pool — String literal được intern trong pool, `new String()` tạo object mới trên heap
- Immutability — Tại sao String immutable (thread-safe, cacheable, security), cách tạo immutable class
- `StringBuilder` vs `StringBuffer` — Mutable string, `StringBuffer` thread-safe nhưng chậm hơn
- String performance — Concatenation trong loop dùng `StringBuilder`, `String.format()` vs `+`

## 2.4 — Exception Handling

- Checked vs Unchecked — `Exception` (checked, phải handle) vs `RuntimeException` (unchecked)
- `Error` vs `Exception` — `Error` không nên catch (`OutOfMemoryError`, `StackOverflowError`)
- `try-catch-finally` — Execution flow, `finally` luôn chạy (trừ `System.exit()`)
- try-with-resources — `AutoCloseable`, tại sao tốt hơn `finally` cho resource cleanup
- Custom exceptions — Khi nào tạo, extend `RuntimeException` hay `Exception`
- Best practices — Không catch `Exception` chung chung, không swallow exception, log rồi rethrow

## 2.5 — Annotations & Reflection

- Built-in annotations — `@Override`, `@Deprecated`, `@SuppressWarnings`, `@FunctionalInterface`
- Custom annotations — `@interface`, `@Target`, `@Retention` (SOURCE, CLASS, RUNTIME)
- Reflection API — `Class.forName()`, `getMethod()`, `invoke()`, `getDeclaredFields()`
- Tại sao reflection quan trọng — Spring DI, JPA, Jackson dùng reflection để wire/map objects
- Trade-offs — Reflection chậm, phá vỡ encapsulation, không type-safe

---

# TOPIC 3: Collections & Data Structures

> Chọn đúng collection = performance tốt. Chọn sai = bottleneck khó debug.

## 3.1 — Collection Framework Overview

- Hierarchy — `Iterable` → `Collection` → `List`, `Set`, `Queue`; `Map` riêng biệt
- `List` — Ordered, cho phép duplicate, access by index
- `Set` — Không duplicate, unordered (trừ `TreeSet`, `LinkedHashSet`)
- `Queue` / `Deque` — FIFO / double-ended, `offer()`, `poll()`, `peek()`
- `Map` — Key-value pairs, key unique

## 3.2 — List Implementations

- `ArrayList` — Backed by array, fast random access `O(1)`, slow insert/remove ở giữa `O(n)`
- `LinkedList` — Doubly-linked list, fast insert/remove `O(1)` ở đầu/cuối, slow random access `O(n)`
- `CopyOnWriteArrayList` — Thread-safe, copy toàn bộ array khi write, dùng cho read-heavy concurrent scenarios
- Khi nào dùng gì — 95% dùng `ArrayList`, `LinkedList` hiếm khi tốt hơn trong thực tế

## 3.3 — Set & Map Implementations

- `HashSet` / `HashMap` — Hash-based, `O(1)` average lookup, phải override `hashCode()` + `equals()`
- HashMap internals — Bucket array, hash collision → linked list → treeify (>8 entries, Java 8+), load factor 0.75, resize
- `LinkedHashSet` / `LinkedHashMap` — Giữ insertion order, hữu ích cho LRU cache
- `TreeSet` / `TreeMap` — Red-black tree, sorted, `O(log n)` operations, cần `Comparable` hoặc `Comparator`
- `ConcurrentHashMap` — Thread-safe, segment locking (Java 7) → node-level CAS (Java 8+), không lock toàn bộ map
- `EnumSet` / `EnumMap` — Optimized cho enum keys, dùng bitwise operations

## 3.4 — Choosing the Right Collection

- `List` vs `Set` — Cần thứ tự + duplicate? → `List`. Cần unique? → `Set`
- `HashMap` vs `TreeMap` — Cần sorted? → `TreeMap`. Không cần? → `HashMap` (nhanh hơn)
- `ArrayList` vs `LinkedList` — Random access nhiều? → `ArrayList`. Insert/remove ở giữa nhiều? → Vẫn `ArrayList` (cache locality)
- Thread-safe collections — `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue` thay vì `Collections.synchronizedXxx()`
- Immutable collections — `List.of()`, `Map.of()`, `Collections.unmodifiableList()` (Java 9+)

---

# TOPIC 4: Functional Java — Stream & Lambda

> Java 8+ mang functional programming vào Java. Viết code ngắn gọn, declarative, dễ parallelize.

## 4.1 — Functional Interface (Deep Dive)

- Định nghĩa — Interface có đúng 1 abstract method. Có thể có nhiều `default/static` methods
- `@FunctionalInterface` — Annotation optional nhưng nên dùng, compiler báo lỗi nếu có > 1 abstract method
- Tại sao cần — Lambda expression chỉ hoạt động với Functional Interface. Lambda = implementation của abstract method đó
- Mối quan hệ Lambda ↔ Functional Interface:

```java
// Functional Interface
@FunctionalInterface
interface Converter {
    String convert(int number);    // 1 abstract method
}

// Lambda = implementation ngắn gọn
Converter toHex = (n) -> Integer.toHexString(n);
toHex.convert(255); // "ff"

// Tương đương anonymous class (cách cũ):
Converter toHex = new Converter() {
    @Override
    public String convert(int number) {
        return Integer.toHexString(number);
    }
};
```

- Built-in Functional Interfaces (`java.util.function`):

| Interface | Abstract Method | Ý nghĩa | Ví dụ |
|---|---|---|---|
| `Function<T,R>` | `R apply(T t)` | Nhận T → trả R | `Function<String, Integer> len = s -> s.length()` |
| `Predicate<T>` | `boolean test(T t)` | Nhận T → trả true/false | `Predicate<String> notEmpty = s -> !s.isEmpty()` |
| `Consumer<T>` | `void accept(T t)` | Nhận T → không trả gì | `Consumer<String> print = s -> System.out.println(s)` |
| `Supplier<T>` | `T get()` | Không nhận → trả T | `Supplier<LocalDate> today = () -> LocalDate.now()` |
| `UnaryOperator<T>` | `T apply(T t)` | Nhận T → trả T (cùng type) | `UnaryOperator<String> upper = s -> s.toUpperCase()` |
| `BiFunction<T,U,R>` | `R apply(T t, U u)` | Nhận T + U → trả R | `BiFunction<Integer,Integer,Integer> add = (a,b) -> a+b` |
| `BinaryOperator<T>` | `T apply(T t1, T t2)` | Nhận T + T → trả T | `BinaryOperator<Integer> max = Math::max` |

- Composition — Chain functional interfaces:
  - `function1.andThen(function2)` — Chạy f1 trước, kết quả pass vào f2
  - `function1.compose(function2)` — Chạy f2 trước, kết quả pass vào f1
  - `predicate1.and(predicate2)`, `predicate1.or(predicate2)`, `predicate1.negate()`

- Custom Functional Interface — Khi built-in không đủ:

```java
@FunctionalInterface
interface TriFunction<A, B, C, R> {
    R apply(A a, B b, C c);
}
```

- Tại sao dùng ở đâu — Functional Interface là nền tảng của Stream API. `filter()` nhận `Predicate`, `map()` nhận `Function`, `forEach()` nhận `Consumer`

## 4.2 — Lambda Expressions (Deep Dive)

- Syntax forms:

```java
// 1 param, 1 expression (ngắn nhất)
x -> x * 2

// 1 param, block
x -> { int result = x * 2; return result; }

// nhiều params
(x, y) -> x + y

// không có param
() -> System.out.println("hello")

// khai báo type (optional)
(String s) -> s.length()
```

- Method Reference — Shorthand cho lambda đơn giản:

| Loại | Lambda | Method Reference |
|---|---|---|
| Static method | `x -> Math.abs(x)` | `Math::abs` |
| Instance method (bound) | `x -> str.contains(x)` | `str::contains` |
| Instance method (unbound) | `s -> s.toUpperCase()` | `String::toUpperCase` |
| Constructor | `s -> new User(s)` | `User::new` |

- Effectively final — Lambda capture biến ngoài phải là `final` hoặc không bao giờ reassign (effectively final):

```java
String prefix = "Hello";          // effectively final (OK)
Consumer<String> greet = name -> System.out.println(prefix + " " + name);

String prefix2 = "Hello";
prefix2 = "Hi";                   // reassigned → NOT effectively final
Consumer<String> greet2 = name -> System.out.println(prefix2 + name); // COMPILE ERROR
```

Tại sao: Lambda có thể chạy trên thread khác, nếu biến bị thay đổi → race condition

- Lambda vs Anonymous Class — Lambda nhẹ hơn (không tạo .class file riêng), `this` trong lambda trỏ tới enclosing class (không phải lambda)
- Khi nào dùng Lambda — Callback, event handler, strategy pattern, mọi chỗ nhận Functional Interface

## 4.3 — Stream API (Deep Dive)

- Stream là gì — Pipeline xử lý data, KHÔNG lưu trữ data (khác Collection)
- Lazy evaluation — Intermediate operations KHÔNG chạy cho tới khi gặp terminal operation:

```java
list.stream()
    .filter(x -> { System.out.println("filter " + x); return x > 5; }) // KHÔNG in gì
    .map(x -> x * 2);                                                  // KHÔNG in gì
// Không có terminal operation → chưa chạy gì cả!

list.stream()
    .filter(x -> x > 5)
    .map(x -> x * 2)
    .collect(Collectors.toList()); // terminal → BÂY GIỜ mới chạy filter + map
```

- Short-circuit — Dừng sớm khi đủ kết quả: `findFirst()`, `anyMatch()`, `limit()`:

```java
list.stream()
    .filter(x -> x > 100)
    .findFirst(); // tìm thấy 1 → dừng, không scan hết list
```

- Tạo Stream:
  - `collection.stream()`, `collection.parallelStream()`
  - `Stream.of("a", "b", "c")`
  - `Arrays.stream(array)`
  - `IntStream.range(0, 10)`, `IntStream.rangeClosed(1, 10)`
  - `Stream.iterate(0, n -> n + 2)` → 0, 2, 4, 6... (infinite)
  - `Stream.generate(Math::random)` → random, random, random... (infinite)
  - `"hello".chars()` → IntStream
  - `Files.lines(path)` → Stream (lazy, từng dòng)

- Intermediate operations (trả về Stream, lazy):

| Operation | Làm gì | Ví dụ |
|---|---|---|
| `filter(Predicate)` | Giữ lại elements match condition | `.filter(u -> u.getAge() > 18)` |
| `map(Function)` | Transform mỗi element | `.map(User::getName)` → Stream |
| `flatMap(Function)` | Transform + flatten nested | `.flatMap(u -> u.getOrders().stream())` |
| `sorted()` / `sorted(Comparator)` | Sắp xếp | `.sorted(Comparator.comparing(User::getAge))` |
| `distinct()` | Loại duplicate (dùng `equals()`) | `.distinct()` |
| `peek(Consumer)` | Side effect, debug | `.peek(x -> log.debug("processing: {}", x))` |
| `limit(n)` | Lấy tối đa n elements | `.limit(10)` |
| `skip(n)` | Bỏ qua n elements đầu | `.skip(20)` |
| `takeWhile(Predicate)` (Java 9) | Lấy cho tới khi condition false | `.takeWhile(x -> x < 100)` |
| `dropWhile(Predicate)` (Java 9) | Bỏ cho tới khi condition false | `.dropWhile(x -> x < 10)` |

- Terminal operations (trigger pipeline, trả về result):

| Operation | Return | Ví dụ |
|---|---|---|
| `collect(Collector)` | Collection/Object | `.collect(Collectors.toList())` |
| `forEach(Consumer)` | void | `.forEach(System.out::println)` |
| `reduce(identity, BinaryOperator)` | T | `.reduce(0, Integer::sum)` |
| `count()` | long | `.count()` |
| `findFirst()` | Optional | `.findFirst()` |
| `findAny()` | Optional | `.findAny()` (bất kỳ, tốt cho parallel) |
| `anyMatch(Predicate)` | boolean | `.anyMatch(u -> u.isActive())` |
| `allMatch(Predicate)` | boolean | `.allMatch(u -> u.getAge() > 0)` |
| `noneMatch(Predicate)` | boolean | `.noneMatch(u -> u.isDeleted())` |
| `min(Comparator)` / `max(Comparator)` | Optional | `.max(Comparator.comparing(User::getAge))` |
| `toArray()` | Object[] / T[] | `.toArray(String[]::new)` |
| `toList()` (Java 16) | List | `.toList()` (immutable, thay `collect(toList())`) |

- Stream chỉ dùng 1 lần — Sau terminal operation, stream đóng, không reuse. Gọi lại → `IllegalStateException`
- Primitive Streams — `IntStream`, `LongStream`, `DoubleStream` → tránh autoboxing overhead:
  - `mapToInt(User::getAge)` → `IntStream`
  - `IntStream.sum()`, `.average()`, `.max()`, `.summaryStatistics()`

## 4.4 — Collectors & Reduction (Deep Dive)

- Collect vào Collection:
  - `Collectors.toList()` — Mutable list
  - `Collectors.toUnmodifiableList()` (Java 10) — Immutable list
  - `Collectors.toSet()` — Mutable set
  - `Collectors.toMap(keyMapper, valueMapper)` — Cẩn thận duplicate key → `IllegalStateException`
  - `Collectors.toMap(keyMapper, valueMapper, mergeFunction)` — Handle duplicate: `(v1, v2) -> v1`

- Grouping:

```java
// Group users by status → Map<String, List<User>>
users.stream().collect(Collectors.groupingBy(User::getStatus));

// Group + count → Map<String, Long>
users.stream().collect(Collectors.groupingBy(User::getStatus, Collectors.counting()));

// Group + sum → Map<String, Integer>
users.stream().collect(Collectors.groupingBy(User::getStatus, Collectors.summingInt(User::getAge)));

// Multi-level grouping → Map<String, Map<String, List<User>>>
users.stream().collect(Collectors.groupingBy(User::getCountry, Collectors.groupingBy(User::getCity)));
```

- Partitioning — Split thành 2 nhóm (true/false):

```java
Map<Boolean, List<User>> = users.stream().collect(Collectors.partitioningBy(u -> u.getAge() >= 18));
```

- Joining — `Collectors.joining(", ", "[", "]")` → `[a, b, c]`
- `reduce()`:

```java
// Sum: identity = 0, accumulator = add
int total = numbers.stream().reduce(0, Integer::sum);

// No identity → Optional (list có thể rỗng)
Optional<Integer> max = numbers.stream().reduce(Math::max);
```

- `reduce()` vs `collect()` — `reduce()` cho immutable accumulation (numbers, strings). `collect()` cho mutable accumulation (collections, StringBuilder)

## 4.5 — Optional (Deep Dive)

- Tại sao cần — Tránh `NullPointerException`, express rõ ràng "có thể không có giá trị"
- Tạo:
  - `Optional.of(value)` — Value KHÔNG được null, ném NPE nếu null
  - `Optional.ofNullable(value)` — Value có thể null → empty Optional
  - `Optional.empty()` — Empty Optional

- Sử dụng (chain operations):

```java
// BAD: kiểu cũ
User user = repo.findById(id);
if (user != null) {
    Address addr = user.getAddress();
    if (addr != null) {
        return addr.getCity();
    }
}
return "Unknown";

// GOOD: Optional chain
return repo.findById(id)                 // Optional<User>
    .map(User::getAddress)               // Optional<Address>
    .map(Address::getCity)               // Optional<String>
    .orElse("Unknown");                  // String
```

- `orElse()` vs `orElseGet()`:
  - `orElse(defaultValue)` — Default value luôn được tạo dù Optional có giá trị
  - `orElseGet(() -> expensiveCall())` — Chỉ gọi khi Optional empty (lazy)
  - `orElseThrow(() -> new NotFoundException("..."))` — Throw nếu empty

- `flatMap()` — Khi mapper return Optional: `optional.flatMap(user -> user.getOptionalEmail())`
- `ifPresent()` / `ifPresentOrElse()`:

```java
optional.ifPresent(user -> sendEmail(user));
optional.ifPresentOrElse(user -> sendEmail(user), () -> logMissing());  // Java 9
```

- `or()` (Java 9) — Fallback sang Optional khác: `optional.or(() -> findByEmail(email))`
- `stream()` (Java 9) — Convert Optional → Stream (0 hoặc 1 element), hữu ích cho flatMap
- Anti-patterns:
  - KHÔNG dùng `optional.get()` mà không check → giống NPE, vô nghĩa
  - KHÔNG dùng Optional làm method parameter → dùng overloading hoặc nullable
  - KHÔNG dùng Optional cho field / constructor parameter → chỉ cho return type
  - KHÔNG `if (optional.isPresent()) { optional.get() }` → dùng `map()`/`orElse()` thay thế
  - KHÔNG `Optional.of(null)` → dùng `Optional.ofNullable()`

## 4.6 — Parallel Streams & Performance

- `parallelStream()` — Dùng ForkJoinPool, chia stream thành chunks, process song song
- Khi nào dùng — Data lớn (>10K elements) + CPU-intensive operation + stateless + thread-safe
- Khi nào KHÔNG dùng — I/O operations, shared mutable state, data nhỏ (overhead > benefit), ordered operations
- Thread safety — Parallel stream dùng chung ForkJoinPool common pool, cẩn thận blocking operations
- Ordering — `forEachOrdered()` giữ thứ tự nhưng giảm parallelism
- Custom pool — `new ForkJoinPool(4).submit(() -> stream.parallel()...)` để isolate khỏi common pool

---

# TOPIC 5: Concurrency & Multithreading

> Topic khó nhất nhưng quan trọng nhất cho mid-level. Production code luôn chạy multi-threaded.

## 5.1 — Thread Fundamentals

- Tạo thread — `extends Thread` vs `implements Runnable` vs `implements Callable<V>`
- Thread states — NEW → RUNNABLE → BLOCKED → WAITING → TIMED_WAITING → TERMINATED
- `start()` vs `run()` — `start()` tạo thread mới, `run()` chạy trên thread hiện tại
- `sleep()` vs `wait()` vs `yield()` — `sleep()` giữ lock, `wait()` release lock, `yield()` hint cho scheduler
- `join()` — Thread A gọi `threadB.join()` → A chờ B xong
- Daemon thread — Background thread, JVM shutdown khi chỉ còn daemon threads

## 5.2 — Synchronization & Locks

- Race condition — Nhiều thread đọc/ghi shared state cùng lúc → kết quả sai
- `synchronized` — Monitor lock, method-level vs block-level, intrinsic lock
- `volatile` — Đảm bảo visibility (đọc từ main memory, không từ CPU cache), không đảm bảo atomicity
- `ReentrantLock` — Explicit lock, `tryLock()`, `lockInterruptibly()`, fair/unfair lock
- `ReadWriteLock` — Nhiều reader đồng thời, writer exclusive, tốt cho read-heavy scenarios
- Deadlock — 4 điều kiện (mutual exclusion, hold and wait, no preemption, circular wait), cách phòng tránh
- Starvation & Livelock — Thread không bao giờ được chạy / threads liên tục nhường nhau

## 5.3 — java.util.concurrent (JUC)

- `AtomicInteger`, `AtomicLong`, `AtomicReference` — Lock-free thread-safe operations dùng CAS (Compare-And-Swap)
- `CountDownLatch` — Chờ N events xong rồi mới tiếp tục, one-shot
- `CyclicBarrier` — N threads chờ nhau tại 1 điểm, reusable
- `Semaphore` — Giới hạn N threads được access resource cùng lúc
- `CompletableFuture` — Async computation, `thenApply()`, `thenCompose()`, `thenCombine()`, `exceptionally()`, `allOf()`, `anyOf()`
- `BlockingQueue` — `ArrayBlockingQueue`, `LinkedBlockingQueue` — Producer-consumer pattern

## 5.4 — Thread Pool & Executor Framework

- Tại sao cần thread pool — Tạo thread tốn kém, pool reuse threads
- `ExecutorService` — `Executors.newFixedThreadPool()`, `newCachedThreadPool()`, `newSingleThreadExecutor()`
- `ThreadPoolExecutor` — Core pool size, max pool size, queue capacity, rejection policy
- `ScheduledExecutorService` — `schedule()`, `scheduleAtFixedRate()`, `scheduleWithFixedDelay()`
- `ForkJoinPool` — Work-stealing, RecursiveTask, RecursiveAction, parallel streams dùng common pool
- Shutdown — `shutdown()` vs `shutdownNow()`, `awaitTermination()`

## 5.5 — Concurrent Patterns & Best Practices

- Immutability — Object không thay đổi sau khi tạo → thread-safe by design
- Thread-local — `ThreadLocal<T>`, mỗi thread có bản copy riêng, dùng cho request context
- Producer-Consumer — `BlockingQueue` giữa producer và consumer threads
- Double-checked locking — Singleton pattern thread-safe, tại sao cần `volatile`
- Happens-before — JMM guarantee, `synchronized` block, `volatile` write → read, `Thread.start()` → run

## 5.6 — Virtual Threads (Java 21+)

- Platform thread vs Virtual thread — Platform thread = OS thread (heavy, ~1MB stack), Virtual thread = lightweight (managed by JVM)
- Tạo virtual thread — `Thread.ofVirtual().start()`, `Executors.newVirtualThreadPerTaskExecutor()`
- Tại sao game-changing — Tạo hàng triệu virtual threads, 1 virtual thread per request thay vì thread pool
- Blocking I/O trở nên "free" — Virtual thread bị block → JVM unmount khỏi carrier thread → carrier thread phục vụ task khác
- Carrier threads — Platform threads carry virtual threads, ForkJoinPool mặc định
- Pinning — Virtual thread bị pin vào carrier khi dùng `synchronized` hoặc native code, dùng `ReentrantLock` thay thế
- Structured Concurrency (Preview) — `StructuredTaskScope`, `ShutdownOnFailure`, `ShutdownOnSuccess`, manage concurrent subtasks as a [unclear]
- Scoped Values (Preview) — Thay thế `ThreadLocal` cho virtual threads, immutable, inherited by child tasks
- Migration path — Thay `Executors.newFixedThreadPool()` bằng `newVirtualThreadPerTaskExecutor()`, hầu hết code không cần đổi

## 5.7 — Reactive Programming (Project Reactor)

- Reactive Streams spec — `Publisher`, `Subscriber`, `Subscription`, `Processor`, backpressure built-in
- Mono & Flux — `Mono<T>` (0..1 element), `Flux<T>` (0..N elements), lazy (không chạy cho tới khi subscribe)
- Operators — `map()`, `flatMap()`, `filter()`, `zip()`, `merge()`, `concat()`, `switchIfEmpty()`, `onErrorResume()`
- Backpressure — Subscriber báo publisher gửi chậm lại, strategies: buffer, drop, latest, error
- Schedulers — `Schedulers.parallel()` (CPU-bound), `Schedulers.boundedElastic()` (blocking I/O), `publishOn()` vs `subscribeOn()`
- WebFlux — Spring reactive web, Netty-based (non-blocking), `RouterFunction` hoặc `@RestController` + reactive return types
- R2DBC — Reactive database driver, non-blocking DB access, thay thế JDBC trong reactive stack
- Khi nào dùng Reactive — High concurrency + I/O-heavy (API gateway, streaming), KHÔNG phải silver bullet
- Khi nào KHÔNG dùng — CPU-heavy tasks, simple CRUD apps, team chưa quen reactive (debugging khó hơn)
- Virtual Threads vs Reactive — Virtual threads đơn giản hơn (imperative style), reactive mạnh hơn ở backpressure & event-driven

---

# TOPIC 6: I/O, Networking & Serialization

> Mọi app đều đọc/ghi data từ file, network, hoặc stream. Hiểu I/O model ảnh hưởng trực tiếp tới throughput.

## 6.1 — Java I/O (java.io)

- Byte streams — `InputStream` / `OutputStream`, đọc ghi từng byte, dùng cho binary data
- Character streams — `Reader` / `Writer`, đọc ghi characters (Unicode-aware)
- Buffered I/O — `BufferedReader`, `BufferedWriter`, `BufferedInputStream` — tại sao cần buffer (giảm syscall)
- try-with-resources — `AutoCloseable`, tự động close resource khi xong, tránh resource leak
- `File` class — Legacy API, path operations, `exists()`, `mkdir()`, `listFiles()`

## 6.2 — Java NIO (java.nio)

- `Path` & `Files` — Modern file API (Java 7+), `Paths.get()`, `Files.readAllLines()`, `Files.walk()`
- `ByteBuffer` — Fixed-size buffer, `flip()`, `clear()`, `compact()`, position/limit/capacity
- Channel — `FileChannel`, `SocketChannel` — bidirectional, đọc/ghi qua Buffer
- Blocking vs Non-blocking I/O — NIO channels có thể set non-blocking mode
- `Selector` — Multiplex nhiều channels trên 1 thread, event-driven I/O, nền tảng của Netty

## 6.3 — Networking

- `Socket` & `ServerSocket` — TCP client/server, blocking I/O
- `HttpClient` (Java 11+) — Modern HTTP client, sync/async, HTTP/2 support
- `URL` / `URI` — URL parsing, encoding, difference giữa URL và URI
- Timeouts — Connect timeout vs Read timeout, tại sao production phải set cả hai

## 6.4 — Serialization

- Java Serialization — `Serializable`, `serialVersionUID`, `transient`, tại sao Java serialization bị coi là insecure
- JSON — Jackson (`ObjectMapper`), Gson — serialize/deserialize objects ↔ JSON
- Jackson annotations — `@JsonProperty`, `@JsonIgnore`, `@JsonFormat`, `@JsonCreator`, `@JsonTypeInfo`
- Binary formats — Protocol Buffers, Avro, MessagePack — compact hơn JSON, dùng trong high-throughput systems
- DTO pattern — Tại sao không serialize entity trực tiếp, tách input/output DTO

## 6.5 — I/O Performance Patterns

- Buffering — Batch reads/writes thay vì từng byte/character
- Memory-mapped files — `FileChannel.map()`, OS map file vào memory, fast random access cho file lớn
- Async I/O — `AsynchronousFileChannel`, `CompletableFuture`-based I/O
- Blocking vs Non-blocking vs Async — 3 models khác nhau, khi nào dùng cái nào
- Connection pooling (HTTP) — Reuse TCP connections thay vì mở mới mỗi request (`HttpClient` tự pool)

## 6.6 — I/O Models Deep Dive

- Thread-per-request (BIO) — 1 thread per connection, đơn giản nhưng tốn resource, Tomcat default mode
- Event loop (NIO) — 1 thread handle nhiều connections, non-blocking, Netty / Node.js model
- Reactor pattern — Event loop + handlers, single-threaded event dispatch, multi-threaded handler execution
- Proactor pattern — OS handle async I/O, notify khi xong, `AsynchronousSocketChannel`
- Epoll / Kqueue — OS-level I/O multiplexing, Linux (`epoll`) vs macOS (`kqueue`), Netty tự chọn
- Zero-copy — `FileChannel.transferTo()`, OS gửi data từ disk → network mà không copy qua user space
- Comparison table — BIO (simple, low concurrency) → NIO (complex, high concurrency) → Virtual Threads (simple, high concurrency)

---

# TOPIC 7: Design Patterns & Best Practices

> Pattern không phải để show off, mà để giải quyết recurring problems. Biết khi nào KHÔNG dùng cũng quan trọng.

## 7.1 — Creational Patterns

- Singleton — 1 instance duy nhất, `enum` singleton (recommended), thread-safe lazy init
- Factory Method — Subclass quyết định tạo object nào, ví dụ `LoggerFactory.getLogger()`
- Abstract Factory — Factory của factories, tạo family of related objects
- Builder — Tạo complex object step-by-step, immutable objects, Lombok `@Builder`
- Prototype — Clone existing object thay vì tạo mới, `Cloneable` interface (shallow vs deep copy)

## 7.2 — Structural Patterns

- Adapter — Convert interface này sang interface khác, wrapper, ví dụ `Arrays.asList()` (array → List)
- Decorator — Thêm behavior mà không sửa class gốc, wrapping, ví dụ `BufferedReader(new FileReader())`
- Proxy — Đại diện cho object khác, control access, ví dụ Spring AOP proxy, lazy loading
- Facade — Simplified interface cho complex subsystem, ví dụ `JdbcTemplate` wrap JDBC boilerplate
- Composite — Tree structure, node và leaf dùng chung interface

## 7.3 — Behavioral Patterns

- Strategy — Swap algorithm at runtime, ví dụ sort strategy, payment method
- Observer — Pub-sub, event-driven, ví dụ `ApplicationEventPublisher` trong Spring
- Template Method — Skeleton algorithm trong base class, subclass override specific steps
- Chain of Responsibility — Request đi qua chuỗi handlers, ví dụ Servlet Filter Chain
- Iterator — Traverse collection mà không expose internal structure, `Iterable` + `Iterator`
- Command — Encapsulate request thành object, undo/redo, queue commands

## 7.4 — Concurrency Patterns

- Producer-Consumer — `BlockingQueue` giữa 2 nhóm threads
- Thread Pool — Reuse threads, `ExecutorService`
- Future / Promise — Async result, `CompletableFuture`
- Read-Write Lock — Multiple readers, single writer
- Monitor — `synchronized` + `wait()`/`notify()`

## 7.5 — Architecture & Code Quality

- DRY — Don't Repeat Yourself, nhưng đừng over-abstract quá sớm
- KISS — Keep It Simple Stupid, solution đơn giản nhất thường đúng nhất
- YAGNI — You Ain't Gonna Need It, không build feature chưa cần
- Composition over Inheritance — Inject behavior thay vì extend class
- Law of Demeter — Chỉ nói chuyện với "bạn trực tiếp", tránh `a.getB().getC().doSomething()`
- Clean Code basics — Meaningful names, small functions, single responsibility, no side effects
- Code smells — God class, long method, feature envy, primitive obsession, shotgun surgery

## 7.6 — Domain-Driven Design: Tactical Patterns

> Tactical DDD là cách tổ chức code bên trong 1 service/module. Trả lời câu hỏi: "Business logic nên nằm ở đâu? Object nào chứa gì?"

Tại sao cần — Không có DDD, code thường trở thành:

- Anemic Domain Model: Entity chỉ có getters/setters, logic nằm hết ở Service → Service phình to, Entity vô nghĩa
- God Service: `OrderService` có 2000 dòng, làm mọi thứ → khó đọc, khó test, khó maintain
- DDD đưa logic vào đúng chỗ: logic thuộc về Order thì nằm trong Order, không phải OrderService

Building Blocks:

- Entity — Object có identity (ID), mutable, có lifecycle, so sánh bằng ID (không phải value)

```java
class Order {
    private Long id;                  // identity
    private OrderStatus status;
    private List<OrderItem> items;
    private Money totalAmount;

    // Business logic TRONG entity, không phải ở Service
    public void addItem(Product product, int quantity) {
        if (status != OrderStatus.DRAFT) throw new IllegalStateException("Cannot modify confirmed order");
        items.add(new OrderItem(product, quantity));
        recalculateTotal();
    }

    public void confirm() {
        if (items.isEmpty()) throw new IllegalStateException("Cannot confirm empty order");
        this.status = OrderStatus.CONFIRMED;
    }
}
```

  - 2 orders có cùng items nhưng khác ID → là 2 orders khác nhau

- Value Object — Object không có ID, immutable, so sánh bằng value (all fields)

```java
// Java record = perfect cho Value Object
record Money(BigDecimal amount, String currency) {
    Money {  // validation trong constructor
        if (amount.compareTo(BigDecimal.ZERO) < 0) throw new IllegalArgumentException("Amount cannot be negative");
    }

    public Money add(Money other) {
        if (!currency.equals(other.currency)) throw new IllegalArgumentException("Currency mismatch");
        return new Money(amount.add(other.amount), currency);
    }
}

record Address(String street, String city, String zipCode) {}
record Email(String value) {
    Email { if (!value.contains("@")) throw new IllegalArgumentException("Invalid email"); }
}
```

  - `new Money(100, "USD").equals(new Money(100, "USD"))` → true (so sánh value, không cần ID)
  - Immutable → thread-safe, cacheable, dùng làm Map key
  - Dùng khi: tiền tệ, địa chỉ, email, date range, coordinates, bất kỳ "giá trị" nào không cần track identity

- Aggregate — Cluster of entities + value objects được thay đổi cùng nhau như 1 đơn vị

```text
Order (Aggregate Root)
├── OrderItem (Entity, thuộc về Order)
├── Money totalAmount (Value Object)
└── Address shippingAddress (Value Object)
```

  - Aggregate Root = entry point duy nhất. Bên ngoài chỉ nói chuyện với Root
  - KHÔNG trực tiếp sửa `OrderItem` từ bên ngoài. Phải qua `order.addItem()`, `order.removeItem()`
  - Root đảm bảo invariants (business rules) luôn đúng trong aggregate
  - Rule: 1 transaction = 1 aggregate. Không modify 2 aggregates trong cùng 1 transaction

- Repository — Interface để persist và retrieve aggregates, ẩn DB details

```java
interface OrderRepository {
    Order findById(OrderId id);
    void save(Order order);
    // Chỉ có methods cho Aggregate Root
    // KHÔNG có: findOrderItemById() ← vi phạm aggregate boundary
}
```

  - Repository KHÔNG phải DAO (Data Access Object). DAO = per table, Repository = per aggregate
  - Spring Data JPA `JpaRepository` đóng vai trò repository

- Domain Service — Business logic không thuộc về entity nào cụ thể

```java
class PricingService {
    // Tính giá cần biết cả Order, Customer, Promotion → không thuộc riêng entity nào
    public Money calculateFinalPrice(Order order, Customer customer, Promotion promo) {
        Money basePrice = order.getTotalAmount();
        Money discount = promo.calculateDiscount(basePrice, customer.getTier());
        return basePrice.subtract(discount);
    }
}
```

  - Dùng khi logic cần nhiều aggregates hoặc external information
  - KHÔNG nhầm với Application Service (orchestration, gọi repo + domain service + publish event)

- Domain Event — Thông báo something happened trong domain

```java
record OrderPlacedEvent(Long orderId, Long customerId, Money totalAmount, LocalDateTime occurredAt) {}

class Order {
    private List<DomainEvent> events = new ArrayList<>();

    public void confirm() {
        this.status = OrderStatus.CONFIRMED;
        events.add(new OrderPlacedEvent(id, customerId, totalAmount, LocalDateTime.now()));
    }

    public List<DomainEvent> getDomainEvents() { return Collections.unmodifiableList(events); }
}
```

  - Past tense: `OrderPlaced`, `PaymentCompleted`, `UserRegistered`
  - Dùng để decouple: Order service publish event → Inventory service react (không gọi trực tiếp)

- Factory — Tạo complex aggregates khi constructor quá phức tạp

```java
class OrderFactory {
    public static Order createFromCart(Cart cart, Customer customer) {
        Order order = new Order(customer.getId());
        cart.getItems().forEach(item -> order.addItem(item.getProduct(), item.getQuantity()));
        order.setShippingAddress(customer.getDefaultAddress());
        return order;
    }
}
```

So sánh: Anemic Model vs Rich Domain Model

```java
// ANEMIC (logic ở Service, Entity rỗng) ← anti-pattern theo DDD
class Order {
    private Long id;
    private String status;
    private List<OrderItem> items;
    // chỉ có getters/setters, KHÔNG có logic
}
class OrderService {
    public void confirmOrder(Long orderId) {
        Order order = repo.findById(orderId);
        if (order.getItems().isEmpty()) throw ...;   // logic lẽ ra thuộc về Order
        order.setStatus("CONFIRMED");                // set trực tiếp, ai cũng set được
        repo.save(order);
    }
}

// RICH DOMAIN MODEL (logic ở Entity) — DDD approach
class Order {
    public void confirm() {                           // Order tự biết cách confirm
        if (items.isEmpty()) throw ...;               // Order tự enforce rules
        this.status = OrderStatus.CONFIRMED;
    }
}
class OrderApplicationService {
    public void confirmOrder(Long orderId) {
        Order order = repo.findById(orderId);
        order.confirm();                              // Service chỉ orchestrate
        repo.save(order);
    }
}
```

Layered Architecture với DDD

```text
Controller (REST API)
└── Application Service (orchestration: gọi repo, domain service, publish events)
    └── Domain Layer (entities, value objects, domain services, domain events)
        └── Repository Interface (định nghĩa ở domain)
            └── Infrastructure (JPA implementation, external APIs)
```

- Domain layer KHÔNG depend on infrastructure (không import JPA, Spring, HTTP)
- Infrastructure implement domain interfaces (Repository interface → JPA Repository)

Khi nào dùng DDD — Business logic phức tạp, nhiều rules, domain experts tham gia. CRUD đơn giản → không cần DDD (overkill)

---

# TOPIC 8: Modern Java — Version Features

> Java evolve nhanh sau Java 8. Mỗi LTS version (8, 11, 17, 21) thêm features quan trọng. Biết chúng để viết code modern, đọc code người khác, và trả lời interview.

## 8.1 — Interface Evolution (Java 8, 9)

- `default` method (Java 8) — Interface có thể có method implementation:

```java
interface Sortable {
    void sort();                              // abstract (bắt buộc implement)
    default void sortDesc() {                 // default (có sẵn implementation)
        sort();
        reverse();
    }
}
```

  - Tại sao cần: thêm method vào interface mà KHÔNG break existing implementations (backward compatible)
  - Real-world: `List.sort()`, `Iterable.forEach()`, `Map.getOrDefault()`, `Comparator.thenComparing()`

- `static` method (Java 8) — Utility method trong interface:

```java
interface Validator {
    boolean validate(String input);
    static Validator emailValidator() {       // factory method
        return input -> input.contains("@");
    }
}
// Gọi: Validator v = Validator.emailValidator();
```

  - Real-world: `Comparator.comparing()`, `Predicate.not()`, `Function.identity()`

- `private` method (Java 9) — Shared logic giữa default methods, không expose ra ngoài:

```java
interface Logger {
    default void logInfo(String msg) { log("INFO", msg); }
    default void logError(String msg) { log("ERROR", msg); }
    private void log(String level, String msg) {     // shared, private
        System.out.println("[" + level + "] " + msg);
    }
}
```

- `abstract class` vs `interface` (updated):
  - Interface: multiple inheritance, no state (no instance fields), no constructor
  - Abstract class: single inheritance, can have state, constructor, non-public methods
  - Rule: dùng interface khi có thể, abstract class khi cần shared state

## 8.2 — java.time API (Java 8)

- Tại sao — `java.util.Date` và `Calendar` là legacy: mutable, thread-unsafe, API khó dùng. `java.time` immutable, thread-safe, clear API

- Core classes:

| Class | Chứa gì | Ví dụ | Dùng khi |
|---|---|---|---|
| `LocalDate` | Date only (no time) | `2024-01-15` | Ngày sinh, ngày hết hạn |
| `LocalTime` | Time only (no date) | `14:30:00` | Giờ mở cửa, alarm |
| `LocalDateTime` | Date + Time (no timezone) | `2024-01-15T14:30:00` | Created/updated timestamps |
| `ZonedDateTime` | Date + Time + Timezone | `2024-01-15T14:30+07:00[Asia/Ho_Chi_Minh]` | Scheduling across timezones |
| `Instant` | Timestamp (epoch millis) | `1705312200000` | Machine timestamps, DB storage |
| `Duration` | Time-based amount | `PT2H30M` (2h30m) | Khoảng cách giữa 2 thời điểm |
| `Period` | Date-based amount | `P1Y2M3D` (1y 2m 3d) | Tuổi, thời hạn hợp đồng |

- Thao tác cơ bản:

```java
LocalDate today = LocalDate.now();
LocalDate birthday = LocalDate.of(1995, 6, 15);
LocalDate nextWeek = today.plusWeeks(1);
long daysBetween = ChronoUnit.DAYS.between(birthday, today);
boolean isBefore = birthday.isBefore(today);
```

- Formatting / Parsing:

```java
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
String str = LocalDateTime.now().format(fmt);        // "15/01/2024 14:30"
LocalDateTime parsed = LocalDateTime.parse(str, fmt); // parse back
```

- Convert legacy ↔ modern:

```java
// Date → Instant → LocalDateTime
Date old = new Date();
LocalDateTime modern = old.toInstant().atZone(ZoneId.systemDefault()).toLocalDateTime();

// LocalDateTime → Instant → Date
Date back = Date.from(modern.atZone(ZoneId.systemDefault()).toInstant());
```

- JPA mapping — `LocalDateTime` map trực tiếp với PostgreSQL `TIMESTAMP`, không cần converter (Java 8+ / Hibernate 5+)

## 8.3 — var & Type Inference (Java 10)

- Local variable type inference — Compiler tự suy ra type:

```java
// Trước Java 10
Map<String, List<UserResponse>> grouped = userService.getGroupedUsers();

// Java 10+
var grouped = userService.getGroupedUsers();  // compiler biết type
```

- Chỉ dùng cho local variables — KHÔNG dùng cho: fields, method parameters, return types
- Khi nào dùng:
  - Type dài, rõ ràng từ right-hand side: `var list = new ArrayList<String>()`
  - Type rõ ràng từ method name: `var user = userRepository.findById(id)`
- Khi nào KHÔNG dùng:
  - Type không rõ ràng: `var result = process(data)` ← result là gì?
  - Diamond problem: `var list = new ArrayList<>()` ← `ArrayList<Object>`, KHÔNG phải `ArrayList<String>`
- `var` trong lambda (Java 11) — `(var x, var y) -> x + y`, hữu ích khi cần annotation: `(@NotNull var x) -> x.length()`

## 8.4 — Records (Java 14+, finalized Java 16)

- Tại sao — Java class cho data cần quá nhiều boilerplate: constructor, getters, equals, hashCode, toString. Record tự generate tất cả
- Syntax:

```java
// Thay vì 30 dòng class + constructor + getters + equals + hashCode + toString:
record UserResponse(Long id, String name, String email) {}
```

Compiler tự tạo: constructor, `id()`, `name()`, `email()`, `equals()`, `hashCode()`, `toString()`

- Đặc điểm:
  - Immutable — Fields là `final`, không có setters
  - Transparent — Tất cả fields public (qua accessor methods)
  - Không thể `extends` class khác (đã extend `Record`), nhưng có thể `implements` interfaces
  - Có thể thêm methods, static fields, custom constructor

- Custom compact constructor — Validation:

```java
record UserResponse(Long id, String name, String email) {
    UserResponse {      // compact constructor (không cần params)
        if (name == null || name.isBlank()) throw new IllegalArgumentException("Name required");
        email = email.toLowerCase();    // normalize
    }
}
```

- Dùng ở đâu trong Spring Boot:
  - DTO (Request/Response): `record CreateUserRequest(String name, String email) {}`
  - Configuration: `@ConfigurationProperties` (Java 16+ / Spring Boot 3+)
  - Value objects: `record Money(BigDecimal amount, String currency) {}`
- Record vs Lombok `@Data` — Record: built-in, immutable, no setters. Lombok: mutable, setters, builders, more flexible

## 8.5 — Sealed Classes & Interfaces (Java 17)

- Tại sao — Restrict ai được `extends/implements`. Enum giới hạn ở constants, sealed cho phép class hierarchy
- Syntax:

```java
sealed interface Shape permits Circle, Rectangle, Triangle {}

record Circle(double radius) implements Shape {}
record Rectangle(double width, double height) implements Shape {}
final class Triangle implements Shape { ... }
// class Pentagon implements Shape {} → COMPILE ERROR: không nằm trong permits
```

- Subclass phải là `final`, `sealed`, hoặc `non-sealed`
- Kết hợp với pattern matching (Java 21):

```java
double area = switch (shape) {
    case Circle c    -> Math.PI * c.radius() * c.radius();
    case Rectangle r -> r.width() * r.height();
    case Triangle t  -> calculateTriangleArea(t);
};
// Compiler biết đã cover hết cases → không cần default
```

- Dùng khi — Domain modeling: `sealed interface PaymentMethod permits CreditCard, BankTransfer, Wallet {}`

## 8.6 — Syntax Enhancements (Java 13-21)

- Text Blocks (Java 15) — Multi-line strings:

```java
// Trước
String json = "{\n  \"name\": \"John\",\n  \"age\": 30\n}";

// Text block
String json = """
    {
        "name": "John",
        "age": 30
    }
    """;
```

Indentation tự strip theo vị trí `"""` đóng

- Switch Expressions (Java 14) — Switch trả về value, arrow syntax:

```java
// Trước (statement)
String label;
switch (status) {
    case "A": label = "Active"; break;
    case "I": label = "Inactive"; break;
    default: label = "Unknown";
}

// Java 14+ (expression)
String label = switch (status) {
    case "A" -> "Active";
    case "I" -> "Inactive";
    default  -> "Unknown";
};
```

Không cần `break`, multi-value: `case "A", "B" -> "AB"`

- Pattern Matching `instanceof` (Java 16) — Cast tự động:

```java
// Trước
if (obj instanceof String) {
    String s = (String) obj;      // phải cast tay
    System.out.println(s.length());
}

// Java 16+
if (obj instanceof String s) {    // cast tự động, bind vào s
    System.out.println(s.length());
}
```

- Pattern Matching for Switch (Java 21) — Kết hợp type check + destructuring:

```java
String describe(Object obj) {
    return switch (obj) {
        case Integer i when i > 0 -> "Positive int: " + i;
        case Integer i            -> "Non-positive int: " + i;
        case String s             -> "String of length " + s.length();
        case null                 -> "null";
        default                   -> "Other: " + obj;
    };
}
```

- Sequenced Collections (Java 21) — `SequencedCollection`, `SequencedSet`, `SequencedMap`:
  - `collection.getFirst()`, `collection.getLast()`, `collection.reversed()`
  - Unified API cho ordered collections (List, LinkedHashSet, SortedSet, Deque)
