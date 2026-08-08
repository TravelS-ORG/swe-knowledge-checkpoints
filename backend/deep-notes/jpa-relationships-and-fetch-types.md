# JPA Relationships & Fetch Types — Explained

## Tại sao cần relationship annotations?

Database lưu data trong nhiều tables liên kết nhau (Foreign Key), Java lưu data trong objects chứa objects khác. Annotations nói cho Hibernate: “2 bảng này liên kết thế nào → map sang Java objects ra sao.”

Không có annotations → Hibernate không biết FK liên kết → không tự JOIN → phải viết SQL tay mọi lúc.

## 4 loại relationship

## @ManyToOne — Nhiều orders thuộc 1 user

Phổ biến nhất. FK nằm ở bảng "Many" (orders).

```java
@Entity
class Order {
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
}
```

```text
orders table:
| id | amount | user_id |     ← user_id là FK trỏ tới users.id
|----|--------|---------|
| 1  | 500    | 10      |     ← order 1 thuộc user 10
| 2  | 300    | 10      |     ← order 2 cũng thuộc user 10
| 3  | 800    | 20      |     ← order 3 thuộc user 20
```

## @OneToMany — 1 user có nhiều orders

Phía ngược lại của @ManyToOne. Không tạo FK mới, trỏ về field bên kia.

```java
@Entity
class User {
    @OneToMany(mappedBy = "user")        // "user" = tên field trong Order class
    private List<Order> orders;
}
```

`mappedBy = "user"` nghĩa là: "Tôi KHÔNG own relationship. Order.user mới là chủ (có FK). Tôi chỉ là phía đọc ngược."

## @OneToOne — 1 user có 1 profile

```java
@Entity
class User {
    @OneToOne(mappedBy = "user")
    private UserProfile profile;
}

@Entity
class UserProfile {
    @OneToOne
    @JoinColumn(name = "user_id")
    private User user;
}
```

## @ManyToMany — Users có nhiều roles, Role thuộc nhiều users

Cần join table (bảng trung gian):

```java
@Entity
class User {
    @ManyToMany
    @JoinTable(
        name = "user_roles",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "role_id")
    )
    private Set<Role> roles;
}

@Entity
class Role {
    @ManyToMany(mappedBy = "roles")
    private Set<User> users;
}
```

```text
user_roles table (join table):
| user_id | role_id |
|---------|---------|
| 10      | 1       |      ← user 10 có role ADMIN
| 10      | 2       |      ← user 10 có role USER
| 20      | 2       |      ← user 20 có role USER
```

## LAZY vs EAGER

## EAGER — Load ngay lập tức

```java
@ManyToOne(fetch = FetchType.EAGER)
private User user;
```

```sql
-- Load Order → Hibernate TỰ ĐỘNG join user:
SELECT o.*, u.* FROM orders o LEFT JOIN users u ON o.user_id = u.id WHERE o.id = 1;
```

Chưa cần `user` cũng load → waste memory nếu không dùng.

## LAZY — Load khi access

```java
@ManyToOne(fetch = FetchType.LAZY)
private User user;
```

```sql
-- Load Order: chỉ query orders
SELECT * FROM orders WHERE id = 1;

-- Lúc gọi order.getUser().getName(): MỚI query users
SELECT * FROM users WHERE id = 10;
```

Tiết kiệm memory, nhưng gọi trong loop → N+1 problem.

## Default fetch types

| Annotation | Default | Lý do |
|---|---|---|
| @ManyToOne | EAGER | Load 1 object nhỏ |
| @OneToOne | EAGER | Load 1 object nhỏ |
| @OneToMany | LAZY | Load list lớn |
| @ManyToMany | LAZY | Load list lớn |

Best practice: Set tất cả thành LAZY, dùng `JOIN FETCH` / `@EntityGraph` khi cần.

## Attributes cần master

## @JoinColumn

```java
@JoinColumn(
    name = "user_id",                 // tên FK column trong DB
    nullable = false,                 // NOT NULL constraint
    updatable = false                 // không cho update FK sau khi insert
)
```

## cascade — Lan truyền operations

```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL)
private List<OrderItem> items;
```

| Cascade | Nghĩa |
|---|---|
| PERSIST | Save order → tự save items |
| REMOVE | Delete order → tự delete items |
| MERGE | Update order → tự update items |
| ALL | Tất cả trên |

Cẩn thận `REMOVE` — Delete user → delete ALL orders → delete ALL items. Chỉ dùng cho parent-child (Order → OrderItem), KHÔNG dùng cho refere[unclear]

## orphanRemoval — Xóa child khi bị bỏ khỏi list

```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderItem> items;
```

```java
order.getItems().remove(item);        // bỏ item khỏi list
orderRepository.save(order);          // → Hibernate tự DELETE item trong DB
```

Không có `orphanRemoval` → item bị bỏ khỏi list nhưng vẫn tồn tại trong DB.

## mappedBy — Ai own relationship?

```java
// OWNING SIDE (có FK trong DB)
class Order {
    @ManyToOne
    @JoinColumn(name = "user_id")     // FK ở đây = owning side
    private User user;
}

// INVERSE SIDE (đọc ngược)
class User {
    @OneToMany(mappedBy = "user")     // "tôi không own, Order.user mới own"
    private List<Order> orders;
}
```

Rule: `mappedBy` đặt ở phía KHÔNG có FK. Quên `mappedBy` → Hibernate tạo join table thừa.

## Cheat Sheet

| Relationship | FK ở đâu | Phía own | Phía ngược |
|---|---|---|---|
| @ManyToOne | Bảng "Many" | Order: @ManyToOne User | User: @OneToMany(mappedBy) |
| @OneToOne | Bảng con | Profile: @OneToOne User | User: @OneToOne(mappedBy) |
| @ManyToMany | Join table | User: @JoinTable | Role: @ManyToMany(mappedBy) |

| Attribute | Ý nghĩa | Cẩn thận |
|---|---|---|
| cascade | Lan truyền save/delete | ALL + REMOVE có thể xóa data không mong muốn |
| orphanRemoval | Xóa child khi bỏ khỏi list | Chỉ dùng cho parent-child |
| mappedBy | Phía không own FK | Quên = Hibernate tạo join table thừa |
| fetch | LAZY vs EAGER | Luôn LAZY, JOIN FETCH khi cần |
