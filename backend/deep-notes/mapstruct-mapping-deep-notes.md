# MapStruct — Object Mapping Explained

## Vấn đề: Tại sao cần mapping?

Trong Spring Boot, thường có nhiều loại object cho cùng một “thứ”. Ví dụ với `User`:

```text
Entity (DB)                  DTO Request (Client gửi)        DTO Response (Server trả)
+----------------+           +----------------------+         +------------------+
| UserEntity     |           | CreateUserRequest    |         | UserResponse     |
+----------------+           +----------------------+         +------------------+
| id             |           | name                 |         | id               |
| name           |           | email                |         | name             |
| email          |           | password             |         | email            |
| password       |           | role                 |         | role             |
| role           |           +----------------------+         | createdAt        |
| createdAt      |           <- không có id, createdAt       +------------------+
| updatedAt      |           <- client gửi khi tạo user       <- không có password!
| deletedAt      |                                             <- server trả cho client
+----------------+
```

Bạn cần convert qua lại giữa các object này. Đây gọi là **mapping**.

---

## Cách cũ: Tự viết tay mapper

```java
// Bạn viết function mapping thủ công
public class UserMapper {

    public static UserEntity toEntity(CreateUserRequest request) {
        UserEntity entity = new UserEntity();
        entity.setName(request.getName());
        entity.setEmail(request.getEmail());
        entity.setPassword(request.getPassword());
        entity.setRole(request.getRole());
        return entity;
    }

    public static UserResponse toResponse(UserEntity entity) {
        UserResponse response = new UserResponse();
        response.setId(entity.getId());
        response.setName(entity.getName());
        response.setEmail(entity.getEmail());
        response.setRole(entity.getRole());
        response.setCreatedAt(entity.getCreatedAt());
        return response;
    }
}
```

### Vấn đề khi viết tay

- 10 fields = 10 dòng `set`. 30 fields = 30 dòng.
- Thêm field mới thì phải nhớ sửa mapper. Quên sửa dễ gây bug hoặc mất data.
- 20 entities × 2–3 DTOs mỗi entity = 40–60 mapper methods viết tay.
- Boring, error-prone, zero value-add.

---

## MapStruct: Auto-generate mapping code

MapStruct là **compile-time code generator**. Bạn viết interface + annotation, MapStruct tự generate implementation giống code viết tay.

```java
@Mapper(componentModel = "spring")
public interface UserMapper {

    UserEntity toEntity(CreateUserRequest request);

    UserResponse toResponse(UserEntity entity);
}
```

MapStruct tự generate:

```java
// AUTO-GENERATED bởi MapStruct (bạn không viết, không sửa file này)
@Component
public class UserMapperImpl implements UserMapper {

    @Override
    public UserEntity toEntity(CreateUserRequest request) {
        if (request == null) return null;

        UserEntity entity = new UserEntity();
        entity.setName(request.getName());       // tự match by field name
        entity.setEmail(request.getEmail());
        entity.setPassword(request.getPassword());
        entity.setRole(request.getRole());
        return entity;
    }

    @Override
    public UserResponse toResponse(UserEntity entity) {
        if (entity == null) return null;

        UserResponse response = new UserResponse();
        response.setId(entity.getId());
        response.setName(entity.getName());
        response.setEmail(entity.getEmail());
        response.setRole(entity.getRole());
        response.setCreatedAt(entity.getCreatedAt());
        return response;
    }
}
```

MapStruct match fields **by name**:

```text
request.getName() -> entity.setName()
```

---

## Tại sao dùng MapStruct thay vì alternatives?

| Cách | Thời điểm | Speed | Type-safe | Detect lỗi |
|---|---|---|---|---|
| Viết tay | Runtime | Nhanh nhất | Có | Compile-time |
| MapStruct | Compile-time, generate code | Nhanh như viết tay | Có | Compile-time |
| ModelMapper | Runtime, reflection | Chậm | Không | Runtime |
| BeanUtils.copyProperties() | Runtime, reflection | Chậm | Không | Runtime, có thể silent fail |

MapStruct generate code thật bằng plain Java, nên nhanh gần như viết tay và không dùng reflection. Nếu thiếu field hoặc type mismatch thì báo **compile error**, không phải runtime bug.

---

## Setup Gradle

```gradle
dependencies {
    implementation 'org.mapstruct:mapstruct:1.5.5.Final'
    annotationProcessor 'org.mapstruct:mapstruct-processor:1.5.5.Final'

    // Nếu dùng Lombok, phải add processor sau Lombok
    annotationProcessor 'org.projectlombok:lombok-mapstruct-binding:0.2.0'
}
```

Thứ tự annotation processors quan trọng:

```text
Lombok trước -> MapStruct sau
```

Vì MapStruct cần getters/setters mà Lombok generate.

---

# Annotations cần biết

## `@Mapper` — đánh dấu interface là mapper

```java
@Mapper(componentModel = "spring") // "spring" -> generate @Component, inject được bằng @Autowired
public interface UserMapper {
    // ...
}
```

`componentModel = "spring"` làm class generated có `@Component`, Spring tự scan và quản lý bean, nên inject bình thường.

```java
@Service
public class UserService {
    private final UserMapper userMapper; // Spring inject MapStruct implementation

    public UserResponse createUser(CreateUserRequest request) {
        UserEntity entity = userMapper.toEntity(request);
        UserEntity saved = userRepository.save(entity);
        return userMapper.toResponse(saved);
    }
}
```

---

## `@Mapping` — custom field mapping khi tên khác nhau

Khi source field và target field khác tên, dùng `@Mapping(source = ..., target = ...)`.

```java
@Mapper(componentModel = "spring")
public interface OrderMapper {

    // Source field "customer.name" -> target field "customerName"
    @Mapping(source = "customer.name", target = "customerName")
    @Mapping(source = "customer.email", target = "customerEmail")
    @Mapping(source = "items", target = "orderItems")
    OrderResponse toResponse(OrderEntity order);
}
```

---

## `@Mapping` — ignore fields

Dùng khi field không nên map, ví dụ `id`, `createdAt`, `password`.

```java
@Mapping(target = "id", ignore = true)         // không map id auto-generated
@Mapping(target = "createdAt", ignore = true)  // không map createdAt do DB set
@Mapping(target = "password", ignore = true)   // không map password vào response
UserEntity toEntity(CreateUserRequest request);
```

---

## `@Mapping` — default values & expressions

```java
@Mapping(target = "status", constant = "ACTIVE")
@Mapping(target = "createdAt", expression = "java(LocalDateTime.now())")
@Mapping(
    target = "fullName",
    expression = "java(request.getFirstName() + \" \" + request.getLastName())"
)
UserEntity toEntity(CreateUserRequest request);
```

- `constant`: hardcode value.
- `expression`: Java expression.

---

## `@Mapping` — nested object mapping

MapStruct có thể dùng mapper khác cho nested object.

```java
// MapStruct tự dùng AddressMapper nếu tìm thấy trong cùng @Mapper
@Mapper(componentModel = "spring", uses = {AddressMapper.class})
public interface UserMapper {

    // user.address (AddressEntity) -> response.address (AddressResponse)
    // MapStruct tự gọi AddressMapper.toResponse() cho field address
    UserResponse toResponse(UserEntity user);
}

@Mapper(componentModel = "spring")
public interface AddressMapper {
    AddressResponse toResponse(AddressEntity entity);
}
```

---

## Update existing entity — partial update

Dùng `@MappingTarget` khi muốn update object có sẵn, không tạo object mới.

```java
@Mapper(componentModel = "spring")
public interface UserMapper {

    // Update entity TỪ request, chỉ override fields có trong request
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    void updateEntityFromRequest(UpdateUserRequest request, @MappingTarget UserEntity entity);
}
```

Service:

```java
public UserResponse updateUser(Long id, UpdateUserRequest request) {
    UserEntity entity = userRepository.findById(id).orElseThrow();
    userMapper.updateEntityFromRequest(request, entity); // update in-place, không tạo mới
    UserEntity saved = userRepository.save(entity);
    return userMapper.toResponse(saved);
}
```

`@MappingTarget` nghĩa là: “update object này, đừng tạo mới”.

---

## Collection mapping — tự động

Bạn chỉ cần define mapping cho single object, MapStruct tự generate list mapping.

```java
@Mapper(componentModel = "spring")
public interface UserMapper {

    UserResponse toResponse(UserEntity entity);

    // MapStruct tự loop + gọi toResponse() cho mỗi element
    List<UserResponse> toResponseList(List<UserEntity> entities);
}
```

---

## `@AfterMapping` / `@BeforeMapping` — custom logic

Khi cần logic trước hoặc sau mapping, thường dùng `abstract class` thay vì `interface`.

```java
@Mapper(componentModel = "spring")
public abstract class OrderMapper {

    @Mapping(source = "items", target = "orderItems")
    public abstract OrderResponse toResponse(OrderEntity order);

    @AfterMapping
    protected void calculateTotal(@MappingTarget OrderResponse response) {
        // Custom logic SAU khi mapping xong
        BigDecimal total = response.getOrderItems().stream()
            .map(item -> item.getPrice().multiply(BigDecimal.valueOf(item.getQuantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);

        response.setTotalAmount(total);
    }
}
```

Dùng `abstract class` thay vì `interface` khi cần `@AfterMapping` hoặc `@BeforeMapping`.

---

## Enum mapping

```java
@Mapper(componentModel = "spring")
public interface StatusMapper {

    @ValueMapping(source = "ACTIVE", target = "A")
    @ValueMapping(source = "INACTIVE", target = "I")
    @ValueMapping(source = MappingConstants.ANY_REMAINING, target = "UNKNOWN")
    String toCode(UserStatus status);
}
```

---

# Patterns thực tế

## Pattern 1: Centralized mapper per entity

```text
src/main/java/com/myapp/
├── mapper/
│   ├── UserMapper.java        <- 1 mapper per entity
│   ├── OrderMapper.java
│   └── ProductMapper.java
├── dto/
│   ├── request/
│   │   ├── CreateUserRequest.java
│   │   └── UpdateUserRequest.java
│   └── response/
│       └── UserResponse.java
├── entity/
│   └── UserEntity.java
└── service/
    └── UserService.java
```

---

## Pattern 2: Mapper interface structure

```java
@Mapper(componentModel = "spring", uses = {AddressMapper.class})
public interface UserMapper {

    // Entity <- Request
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    UserEntity toEntity(CreateUserRequest request);

    // Entity <- Update Request (partial update)
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "email", ignore = true) // email không cho update
    void updateEntity(UpdateUserRequest request, @MappingTarget UserEntity entity);

    // Entity -> Response
    @Mapping(target = "password", ignore = true) // không expose password
    UserResponse toResponse(UserEntity entity);

    // List mapping
    List<UserResponse> toResponseList(List<UserEntity> entities);
}
```

---

## Pattern 3: Dùng trong Service

```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository;
    private final UserMapper userMapper;
    private final PasswordEncoder passwordEncoder;

    @Transactional
    public UserResponse create(CreateUserRequest request) {
        UserEntity entity = userMapper.toEntity(request);
        entity.setPassword(passwordEncoder.encode(request.getPassword())); // logic ngoài mapper
        return userMapper.toResponse(userRepository.save(entity));
    }

    @Transactional(readOnly = true)
    public UserResponse getById(Long id) {
        return userRepository.findById(id)
            .map(userMapper::toResponse) // method reference
            .orElseThrow(() -> new ResourceNotFoundException("User not found"));
    }

    @Transactional(readOnly = true)
    public Page<UserResponse> search(Pageable pageable) {
        return userRepository.findAll(pageable)
            .map(userMapper::toResponse); // Page.map() tự convert từng element
    }

    @Transactional
    public UserResponse update(Long id, UpdateUserRequest request) {
        UserEntity entity = userRepository.findById(id).orElseThrow();
        userMapper.updateEntity(request, entity); // update in-place
        return userMapper.toResponse(userRepository.save(entity));
    }
}
```

### Lưu ý

- Logic nghiệp vụ như encode password nên để ở service, không để mapper xử lý quá nhiều.
- Mapper chỉ nên làm nhiệm vụ convert shape của object.

---

# Debug & Troubleshooting

## Xem generated code

Với Gradle, tìm file generated tại:

```text
build/generated/sources/annotationProcessor/
```

Tìm file dạng:

```text
*MapperImpl.java
```

---

## Compile error: “Unmapped target property”

MapStruct warning khi target có field mà source không có.

Cách xử lý:

```java
@Mapping(target = "fieldName", ignore = true)
```

Hoặc map rõ field đó nếu thật sự cần.

---

## Suppress warnings

```java
@Mapper(unmappedTargetPolicy = ReportingPolicy.IGNORE)
```

Cách này sẽ tắt warning. Không recommend nếu project cần strict, vì dễ miss fields.

---

## Null handling

MapStruct tự generate null check:

```java
if (source == null) return null;
```

---

## Lombok conflict

Đảm bảo Lombok processor chạy **trước** MapStruct processor.

---

# Cheat Sheet

```text
@Mapper(componentModel = "spring")                 Tạo mapper, Spring manage bean
@Mapping(source = "a", target = "b")              Map field khác tên
@Mapping(target = "x", ignore = true)             Bỏ qua field
@Mapping(target = "x", constant = "VALUE")        Hardcode value
@Mapping(target = "x", expression = "java(...)")  Java expression
@MappingTarget                                      Update object có sẵn, không tạo mới
@AfterMapping / @BeforeMapping                      Custom logic trước/sau mapping
uses = {OtherMapper.class}                          Dùng mapper khác cho nested objects
List<Response> toList(List<Entity>)                 Tự generate loop mapping
```

## Khi nào dùng MapStruct?

Nên dùng khi:

- Entity ↔ DTO conversion, chiếm khoảng 90% use cases.
- Nhiều fields, ví dụ hơn 5 fields.
- Nhiều DTOs cho mỗi entity.
- Team lớn, cần consistency.

Không cần dùng khi:

- Chỉ có 2–3 fields, viết tay nhanh hơn.
- Record + constructor đã đủ dùng.
- Mapping có complex business logic, viết tay có thể rõ ràng hơn.
