# Infrastructure as Code (IaC) & Terraform — Deep Notes

> Trả lời: **IaC để làm gì? Terraform làm được gì? Sao AWS/Vault “hiểu” được file config? Có cần học để setup infra không?**  
> Ground bằng ví dụ kiểu `terraform-resources/` trong project backend Java/Spring.

---

## 1. Infrastructure as Code (IaC) là gì? Để làm gì?

### Vấn đề: Setup infra bằng tay (ClickOps)

```text
❌ Cách cũ — vào AWS Console click chuột:
   1. Login AWS Console
   2. Click "Create RDS" → chọn engine, size, VPC... (rất nhiều click)
   3. Click "Create ElastiCache Redis" → chọn node type, shards...
   4. Click "Create IAM role" → gắn policy...
   5. ...

Vấn đề:
   - Không lặp lại được: tạo môi trường dev/sit/prod dễ sai khác
   - Không track được: ai đổi gì, khi nào?
   - Không review được: không ai duyệt trước khi tạo
   - Drift: config thực tế khác với ý định ban đầu do sửa tay
   - Disaster recovery: mất region → dựng lại thủ công mất nhiều ngày
```

### Giải pháp: Mô tả infra bằng code

```hcl
# Terraform file: database.tf
resource "aws_db_instance" "postgres" {
  engine         = "aurora-postgresql"
  instance_class = "db.r6gd.2xlarge"
  # ... VPC, subnet, security group, tags ...
}
```

```text
terraform apply
→ AWS tự tạo resource đúng như mô tả trong file
```

### Lợi ích

```text
✅ IaC:
   - Reproducible: cùng 1 file → tạo dev/sit/prod giống nhau
   - Version control: commit lên git → track ai đổi gì, review qua PR
   - Documentation: file code chính là tài liệu infra hiện tại
   - Rollback: git revert → về config cũ
   - Disaster recovery: terraform apply → dựng lại toàn bộ nhanh hơn nhiều
```

**Câu trả lời ngắn:** IaC dùng để quản lý hạ tầng như server, database, network, secrets bằng **code** thay vì click tay. Nhờ vậy infra có thể lặp lại, review được, tự động hóa được và dễ rollback hơn.

---

## 2. Terraform là gì? Làm được những gì?

Terraform là tool IaC phổ biến của HashiCorp. Nó dùng ngôn ngữ **HCL** để mô tả infra, rồi tạo/sửa/xóa resource trên cloud hoặc platform như AWS, Azure, GCP, Vault, Kubernetes.

### Terraform tạo được gì?

```text
Terraform là CÁCH TẠO RA infra như:

Compute     : EC2, EKS (Kubernetes cluster), ECS, Lambda
Database    : RDS Aurora PostgreSQL, ElastiCache Redis
Network     : VPC, Subnet, Security Group, Route53 DNS
Security    : IAM role/policy, KMS key, Vault secrets
Gateway/LB  : ALB, NLB, API Gateway, Kong provider nếu có
Storage     : S3, EBS
```

### Ví dụ thật trong project backend

Project có thể tạo Redis/PostgreSQL bằng Terraform.

```hcl
# terraform-resources/redis.tf — tạo ElastiCache Redis cluster
module "cbs_redis" {
  source = "git@github.aus.thenational.com:NAB/cbs_terraform_aws_elasticache?ref=..."

  elasticache_name        = local.elasticache_name
  engine_version          = var.redis_engine_version        # "7.1"
  node_type               = var.redis_node_type             # "cache.t3.micro"
  num_node_groups         = var.redis_shards                # 2 shards
  replicas_per_node_group = var.redis_replicas_per_node_group # 1 replica

  # Auth token lấy từ Vault, không hardcode password
  auth_token = trimspace(
    data.vault_generic_secret.redis_initial_auth_token.data["redis_token"]
  )

  kms_key = trimspace(module.kms_key.kms_arn) # mã hóa bằng KMS

  # ... network, subnet group, security group, tags ...
}
```

```text
terraform apply
→ AWS tạo Redis cluster 2 shards, mỗi shard 1 replica, mã hóa bằng KMS,
  password/token lấy từ Vault.
```

---

## 3. Sao AWS/Vault “hiểu” được file để config? Provider

Đây là câu hỏi cốt lõi: **Terraform không “gọi thẳng” AWS/Vault theo kiểu tự hiểu mọi thứ. Nó dùng Provider.**

### Provider = plugin dịch HCL → API call

```text
File .tf (HCL)           Terraform Core          Provider              Platform
────────────────        ───────────────         ───────────           ──────────────
resource "aws_          đọc & build             AWS Provider          AWS REST API
  db_instance" {   →    dependency graph   →    dịch HCL        →     tạo RDS
  ... }                                          thành API call

resource "vault_        Terraform Core          Vault Provider        Vault API
  generic_secret" { →   điều phối         →     dịch HCL        →     tạo secret
  ... }
```

**Provider chính là “translator”.** Mỗi platform có provider riêng: AWS provider, Vault provider, Kubernetes provider, Kong provider...

### Ví dụ khai báo provider

```hcl
# terraform-resources/provider.tf
provider "aws" {
  version = ">= 2.49.0, < 5"
  region  = "ap-southeast-2" # Sydney

  assume_role {
    role_arn = "arn:aws:iam::${...}:role/${local.kms_admin_role}"
  }
}

provider "vault" {
  address = var.vault_address
  # ví dụ: "https://hcvaultpreprod.aus.thenational.com:8200"
}
```

### Cơ chế “hiểu”

```text
1. Terraform Core đọc file .tf
2. Thấy resource "aws_db_instance" → biết cần AWS provider
3. AWS provider biết map aws_db_instance → AWS SDK/API CreateDBInstance
4. Provider dùng credentials/IAM role để authenticate với AWS
5. AWS API nhận lệnh → tạo resource thật
```

**Chốt:** AWS/Vault không đọc file HCL. **Provider dịch HCL thành API call** mà AWS/Vault vốn đã hiểu.

---

## 4. Terraform hoạt động thế nào? State + Plan/Apply

### 4 câu lệnh chính

```bash
terraform init     # tải providers + modules, giống kiểu "install dependencies"
terraform plan     # xem trước sẽ tạo/sửa/xóa gì, chưa thực thi
terraform apply    # thực thi thay đổi
terraform destroy  # xóa toàn bộ resource Terraform quản lý
```

### State file — “trí nhớ” của Terraform

```text
terraform.tfstate = file ghi lại "hiện tại Terraform đã tạo những gì"

Flow:
   File .tf (mong muốn) ┐
                        ├── Terraform so sánh → ra "diff"
   State (thực tế) ─────┘

Ví dụ:
   .tf nói   : Redis 2 shards
   State nói : Redis 1 shard đang có
   → plan    : "sẽ tăng từ 1 → 2 shards"
   → apply   : thực thi thay đổi
```

Trong team, state thường lưu **remote** như S3, kèm DynamoDB lock để nhiều người không apply cùng lúc và đạp lên nhau.

### Declarative — mô tả “cái gì”, không phải “làm sao”

```text
Imperative (script bash):              Declarative (Terraform):
   "tạo redis"                            "tôi MUỐN có redis 2 shards"
   "rồi tạo thêm 1 shard"                 → Terraform tự tính cần làm gì
   → phải tự viết từng bước                → chạy lại nhiều lần vẫn ra cùng kết quả
                                         → idempotent
```

---

## 5. Variables & Environments — 1 code, nhiều môi trường

Terraform thường dùng cùng một bộ code cho dev/sit/prod, chỉ khác file giá trị biến.

### Cấu trúc thường gặp

```text
terraform-resources/
├── provider.tf              ┐
├── redis.tf                 │ code chung, giống nhau mọi env
├── rds-aurora-*.tf          │
├── iam.tf                   │
├── var.tf                   ← khai báo biến: tên, kiểu
└── envs/
    ├── dev.tfvars           ← giá trị biến cho dev
    ├── sit.tfvars           ← giá trị biến cho sit
    └── prod.tfvars          ← giá trị biến cho prod
```

### Khai báo biến

```hcl
# var.tf — khai báo biến, chưa có giá trị
variable "redis_node_type" {
  type = string
}

variable "redis_shards" {
  type = number
}
```

### Giá trị theo môi trường

```hcl
# envs/dev.tfvars — giá trị cho DEV nhỏ, rẻ
redis_node_type       = "cache.t3.micro"
redis_shards          = 2
cluster_instance_class = "db.r6gd.2xlarge"
env                  = "development"
```

### Dùng biến trong resource/module

```hcl
# redis.tf — dùng biến, không hardcode
module "cbs_redis" {
  node_type       = var.redis_node_type    # lấy từ .tfvars
  num_node_groups = var.redis_shards
}
```

### Deploy từng môi trường

```bash
terraform apply -var-file="envs/dev.tfvars"   # tạo infra dev
terraform apply -var-file="envs/prod.tfvars"  # tạo infra prod, giá trị lớn hơn
```

```text
→ 1 codebase, N môi trường.
Prod chỉ khác dev ở giá trị biến: node lớn hơn, nhiều replica hơn, cấu hình mạnh hơn.
```

---

## 6. Data Sources & Modules — 2 khái niệm quan trọng

### Data source — đọc resource đã có, không tạo mới

```hcl
# data.tf — đọc thông tin từ AWS/Vault mà không tạo

data "aws_vpc" "private" {
  tags = {
    Name = "*private*"
  }
}

data "vault_generic_secret" "rds_master_admin_credentials" {
  path = local.vault_rds_password_secret_path
}
```

```text
resource = TẠO mới
  Ví dụ: tạo Redis, tạo RDS, tạo Security Group

data = ĐỌC cái đã có để dùng
  Ví dụ: đọc VPC có sẵn, đọc secret trong Vault, đọc DNS zone
```

### Module — đóng gói tái sử dụng, giống function/library

```hcl
# redis.tf dùng module có sẵn của NAB
module "cbs_redis" {
  source = "git@github.aus.thenational.com:NAB/cbs_terraform_aws_elasticache?ref=..."

  # module NAB đã đóng gói sẵn cách tạo Redis đúng chuẩn
  node_type = var.redis_node_type
}
```

```text
NAB viết sẵn module giống thư viện.
Team chỉ gọi module và truyền tham số.
Lợi ích: mọi Redis được tạo theo cùng chuẩn: security group, encryption, tags, naming.
```

---

## 7. IaC & Spring Boot — Quan hệ thế nào?

### Câu hỏi: “Enable Terraform trong project Spring Boot thế nào?”

IaC **không nằm trong code Spring Boot**. Đây là 2 tầng tách biệt.

```text
┌─────────────────────────────────────────────┐
│ TERRAFORM (terraform-resources/)             │  ← tạo INFRA
│ - Tạo RDS PostgreSQL, ElastiCache Redis      │     chạy TRƯỚC khi deploy app
│ - Tạo IAM role, KMS key, network             │
│ - Output: endpoint DB, endpoint Redis        │
└─────────────────────────────────────────────┘
                    │ cung cấp: db_host, redis_host, secrets
                    ▼
┌─────────────────────────────────────────────┐
│ SPRING BOOT APP (src/main/...)               │  ← CHẠY TRÊN infra đó
│ application.yml:                             │
│   datasource.url: ${db_host}       ← từ TF    │
│   redis.host: ${redis_host}        ← từ TF    │
│   password: ${vault...}            ← từ Vault │
└─────────────────────────────────────────────┘
```

### Thứ tự thực tế

```text
1. terraform apply → tạo RDS, Redis, IAM, KMS, network
2. Terraform output endpoint, ví dụ:
   fc-db.xxx.rds.amazonaws.com
3. App Spring Boot deploy lên EKS/ECS
4. App đọc endpoint qua env var / Vault / application.yml
5. App connect tới DB/Redis vừa tạo
```

**Chốt:** App không cần “enable Terraform”. App chỉ **tiêu thụ infra** mà Terraform tạo ra, thông qua config như `application.yml`.

### Trong project, sợi dây liên kết thường là config

```text
Terraform (dev.tfvars):
   master_database_name = "wbtex"
   db_username          = "tx_admin"
   vault_address        = "https://hcvaultpreprod..."
        │
        ▼ tạo DB + lưu password vào Vault
Spring Boot (application.yml):
   services.vault.jasypt.encryptor.password: ${jasypt_encryptor_password}
        ▲
        └── đọc secret từ Vault mà Terraform đã setup
```

---

## 8. Có cần học Terraform không? Câu trả lời thẳng

### Với vai trò Backend Developer Java/Spring

```text
CẦN BIẾT để đọc hiểu:
   ✓ Đọc được file .tf để hiểu infra project dùng gì: DB size, Redis config
   ✓ Hiểu terraform plan/apply để biết PR infra thay đổi gì
   ✓ Biết sửa .tfvars khi cần đổi config môi trường: ví dụ tăng DB size
   ✓ Hiểu quan hệ: Terraform tạo infra → app consume infra qua config

CHƯA CẦN SÂU, trừ khi làm Platform/DevOps:
   - Viết module Terraform từ đầu
   - Quản lý remote state/backend phức tạp
   - Viết custom provider
```

### Ở NAB cụ thể

```text
- Infra thường do Platform/DevOps team + module chuẩn như cbs_redis lo
- Developer chủ yếu: sửa .tfvars, đọc hiểu, review PR
- Deploy qua Harness/NEF 2.0 (manifest.yaml) → orchestrate cả Terraform lẫn app
- Ưu tiên học ĐỌC HIỂU trước, viết sau khi cần
```

**Lời khuyên:** Học đủ để đọc hiểu và sửa tham số trong `.tfvars` là đủ cho phần lớn tình huống backend dev. Viết module Terraform từ đầu để dành khi chuyển hướng Platform/DevOps.

---

## 9. Tóm tắt

```text
INFRASTRUCTURE AS CODE
──────────────────────

File .tf (HCL)  →  Terraform Core  →  Provider       →  Platform API
"tôi muốn gì"     so sánh state       dịch sang          thực thi thật
                  ra diff             API call           AWS/Vault/K8s

┌────────────────────────────────────────────────────────────┐
│ terraform init    → tải provider + module                  │
│ terraform plan    → xem trước diff an toàn                 │
│ terraform apply   → thực thi                               │
│ terraform.tfstate → trí nhớ: thực tế đang có gì             │
└────────────────────────────────────────────────────────────┘
```

| Khái niệm | Ý nghĩa | Ví dụ trong project |
|---|---|---|
| Provider | Plugin dịch HCL → API của platform | `provider "aws"`, `provider "vault"` |
| Resource | Tạo infra mới | `resource "aws_db_instance"`, `module "cbs_redis"` |
| Data source | Đọc infra/secret đã có | `data "vault_generic_secret"` |
| Module | Đóng gói tái sử dụng | `cbs_terraform_aws_elasticache` |
| Variable | Tham số hóa | `var.redis_shards` |
| tfvars | Giá trị theo môi trường | `dev.tfvars`, `prod.tfvars` |
| State | Trạng thái thực tế Terraform quản lý | `terraform.tfstate` |

### 3 câu chốt

1. **IaC để làm gì?**  
   Quản lý infra bằng code thay vì click tay: lặp lại được, review được, tự động hóa được.

2. **Sao platform hiểu được?**  
   Platform không đọc HCL. **Provider** dịch HCL thành API call mà platform hiểu.

3. **Liên quan Spring Boot thế nào?**  
   Tách tầng. Terraform tạo infra trước; Spring Boot app consume infra qua `application.yml`, env var hoặc Vault. App không “enable Terraform”.

---

## Quick Cheat Sheet

```text
terraform init
→ tải provider/module lần đầu

terraform plan -var-file="envs/dev.tfvars"
→ xem trước dev sẽ thay đổi gì

terraform apply -var-file="envs/dev.tfvars"
→ tạo/sửa infra dev

terraform apply -var-file="envs/prod.tfvars"
→ tạo/sửa infra prod với config prod

resource
→ tạo mới

data
→ đọc cái có sẵn

module
→ gọi bộ code Terraform đóng gói sẵn

.tfvars
→ giá trị config theo môi trường

terraform.tfstate
→ trí nhớ Terraform, biết thực tế đang có gì
```

### Mental model dễ nhớ

```text
Terraform không phải code chạy trong app.
Terraform là người "dọn nhà, xây nhà, nối điện nước" trước.
Spring Boot là người "vào nhà đó để sống và làm việc".

Terraform tạo DB/Redis/Vault/IAM.
Spring Boot chỉ đọc endpoint/password rồi connect tới chúng.
```
