# Cloud (AWS) & Deployment — Practical Guide

> Từ zero tới deploy được app lên cloud. Bắt đầu từ network/Linux cơ bản, qua private network setup, rồi tới AWS cloud và CI/CD deployment. Target: junior level, chỉ tập trung ~5-6 AWS services đủ dùng. 6 Topics, 36 sub-sections.

## Roadmap

```text
Topic 1: Linux & Server Basics              ← Chuẩn bị trước khi chạm server
Topic 2: Networking cho Deployment          ← Hiểu network trước khi config
Topic 3: Private Network Deployment         ← Deploy trong mạng nội bộ (trường học, công ty)
Topic 4: AWS Core Services                  ← 5-6 services cốt lõi, đủ dùng
Topic 5: AWS Networking & Security          ← VPC, subnet, security group
Topic 6: CI/CD & Production Deployment      ← Từ code tới production
```

---

# TOPIC 1: Linux & Server Basics

> Mọi server đều chạy Linux. Không biết Linux = không deploy được.

## 1.1 — Linux Command Line Essentials

- Navigation — `pwd`, `ls -la`, `cd`, `~` (home), `.` (current), `..` (parent)
- File operations — `cp`, `mv`, `rm`, `mkdir -p`, `touch`, `cat`, `less`, `head`, `tail`
- Text processing — `grep` (search text), `wc` (count lines), `sort`, `uniq`, `cut`, `awk` (basic)
- Permissions — `rwx` (read/write/execute), `chmod 755`, `chown user:group`, tại sao app không start → permission denied
- File system — `/etc` (config), `/var/log` (logs), `/home` (users), `/opt` (optional software), `/tmp` (temporary)
- Package manager — Ubuntu: `apt update`, `apt install`, `apt remove`. Tại sao phải `apt update` trước
- Tìm file — `find / -name "*.log"`, `which java`, `whereis nginx`

## 1.2 — Process & Service Management

- Process commands — `ps aux` (list all), `top` / `htop` (live monitor), `kill PID`, `kill -9 PID` (force kill)
- Background process — `command &`, `nohup command &` (survive logout), `jobs`, `fg`, `bg`
- systemd — `systemctl start/stop/restart/status service`, `enable` (auto-start on boot), `disable`
- Tạo systemd service — File `/etc/systemd/system/myapp.service`, `ExecStart`, `User`, `Restart=always`
- Logs — `journalctl -u myapp -f` (follow logs), `tail -f /var/log/syslog`
- Cron jobs — `crontab -e`, syntax `* * * * *` (min hour day month weekday), `crontab -l` (list)
- Use case: Deploy Java app: tạo systemd service → `ExecStart=/usr/bin/java -jar /opt/myapp/app.jar` → `systemctl enable myapp` → app tự start khi server reboot

## 1.3 — SSH & Remote Access

- SSH basics — `ssh user@host`, `ssh -p 2222 user@host` (custom port), `ssh -i key.pem user@host`
- SSH key pair — `ssh-keygen -t ed25519`, public key (`.pub`) → server, private key → giữ bí mật
- `~/.ssh/config` — Alias: `Host myserver` + `HostName 192.168.1.100` + `User deploy` → `ssh myserver`
- SCP / rsync — `scp file user@host:/path` (copy file), `rsync -avz ./build/ user@host:/opt/app/` (sync folder, incremental)
- SSH tunnel — `ssh -L 5432:localhost:5432 user@server` → access remote DB qua localhost
- Use case: Server trong private network không có public IP → SSH tunnel qua bastion/jump host → access DB, admin panel

## 1.4 — Disk, Memory & Monitoring

- Disk — `df -h` (disk usage), `du -sh /var/log` (folder size), `lsblk` (list disks)
- Memory — `free -h` (RAM usage), swap space, tại sao swap quá nhiều = vấn đề
- Network — `ip addr` (IP addresses), `ss -tlnp` (listening ports), `curl -v localhost:8080` (test endpoint)
- System info — `uname -a` (kernel), `cat /etc/os-release` (OS version), `nproc` (CPU cores)
- Log rotation — `logrotate`, config `/etc/logrotate.d/myapp`, tại sao cần (disk full vì log)
- Use case: Server chậm: `top` → CPU 95% do Java process → `jstack PID` → deadlock. Hoặc: `df -h` → disk 100% → `/var/log` 50GB → cần logrotate

---

# TOPIC 2: Networking cho Deployment

> Deploy = kết nối máy này với máy kia. Không hiểu network = không biết tại sao app không connect được.

## 2.1 — IP Address & Subnetting

- IPv4 — 4 octets (192.168.1.100), 32-bit, total ~4.3 billion addresses
- Private IP ranges — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` → không route được trên internet
- Public IP — Unique trên internet, ISP cấp, server cần public IP để client truy cập
- CIDR notation — `192.168.1.0/24` = 256 IPs (192.168.1.0 → 192.168.1.255), `/16` = 65536 IPs
- Subnet — Chia network thành sub-networks, ví dụ: `10.0.1.0/24` cho web servers, `10.0.2.0/24` cho DB servers
- Gateway — Router/gateway chuyển traffic giữa subnets hoặc ra internet, `ip route` xem default gateway
- Use case: Công ty có mạng `10.0.0.0/16`. IT chia: `10.0.1.0/24` (dev), `10.0.2.0/24` (staging), `10.0.3.0/24` (production). Mỗi subnet ~254 usable IPs.

## 2.2 — DNS & Domain

- DNS resolution — Browser → local cache → `/etc/hosts` → DNS resolver → Root → TLD → Authoritative NS → IP
- A record — Domain → IPv4 (`api.example.com` → `54.123.45.67`)
- CNAME — Domain → another domain (`www.example.com` → `app.example.com`)
- Private DNS — Internal DNS server, resolve internal hostnames (`db-master.internal` → `10.0.2.10`)
- `/etc/hosts` — Local override, `10.0.2.10 db-master` → dùng cho dev/testing
- `/etc/resolv.conf` — DNS server config, `nameserver 8.8.8.8`, `nameserver 10.0.0.2` (internal DNS)
- Use case: Private network: không có public DNS → config `/etc/hosts` trên mỗi server hoặc setup internal DNS (dnsmasq/CoreDNS). App connect DB bằng hostname `db-master` thay vì IP

## 2.3 — Firewall & Port Management

- Firewall concept — Cho phép/chặn traffic dựa trên IP, port, protocol (TCP/UDP)
- `ufw` (Ubuntu) — `ufw allow 22` (SSH), `ufw allow 8080/tcp`, `ufw deny 3306` (block MySQL from outside), `ufw enable`
- `iptables` — Lower level, `INPUT` / `OUTPUT` / `FORWARD` chains, `iptables -L` (list rules)
- Inbound vs Outbound — Inbound: traffic vào server (cần allow 22, 80, 443). Outbound: traffic ra (usually allow all)
- Port best practices — Chỉ mở ports cần thiết, DB port (5432) KHÔNG mở public, chỉ allow từ app server IP
- Use case: Server setup: `ufw allow 22` (SSH) + `ufw allow 80,443` (HTTP/HTTPS) + `ufw deny 5432` (block DB port from public). DB server: chỉ `ufw allow from 10.0.1.0/24 to any port 5432`

## 2.4 — NAT, Port Forwarding & Reverse Proxy

- NAT (Network Address Translation) — Private IP → Public IP, router thay source IP khi ra internet
- Port forwarding — Router forward traffic từ public IP:port → internal IP:port
- Reverse proxy (Nginx) — Client → Nginx (port 80/443) → App (port 8080), SSL termination, load balancing
- Nginx basic config — `proxy_pass http://localhost:8080;`, `server_name api.example.com;`
- SSL with Let's Encrypt — Free SSL cert, `certbot --nginx`, auto-renew
- Use case: Trường học A: 1 public IP + router. Web server ở `192.168.1.10:8080`. Router port forward: `public_IP:80 → 192.168.1.10:80`. Nginx reverse proxy: `:80 → localhost:8080`

## 2.5 — Private Network Architecture

- Bastion host (Jump box) — Server duy nhất có public IP + SSH, từ đó SSH tới internal servers
- DMZ (Demilitarized Zone) — Subnet cho public-facing servers (web), tách biệt internal servers (DB, app)
- VPN — Kết nối vào private network từ bên ngoài (OpenVPN, WireGuard), admin access
- Network segmentation — Web tier / App tier / Data tier, firewall rules giữa các tiers
- Use case: Trường học A setup:

```text
Internet → Firewall/Router (1 public IP)
├── DMZ subnet (10.0.1.0/24): Nginx reverse proxy, bastion host
├── App subnet (10.0.2.0/24): Spring Boot apps
└── Data subnet (10.0.3.0/24): PostgreSQL, Redis
```

Firewall rules: DMZ → App (allow 8080), App → Data (allow 5432, 6379), Data → DMZ (deny all)

---

# TOPIC 3: Private Network Deployment (On-Premise)

> Trước khi lên cloud, hiểu cách deploy trên server vật lý / VM trong mạng nội bộ.

## 3.1 — Manual Deployment (Bare Metal / VM)

- Prepare server — Install JDK, tạo user `deploy`, setup SSH key, create directories (`/opt/myapp`, `/var/log/myapp`)
- Build artifact — `./gradlew bootJar` → `build/libs/myapp-1.0.0.jar`
- Deploy — `scp myapp.jar deploy@10.0.2.10:/opt/myapp/` → `ssh deploy@10.0.2.10 "systemctl restart myapp"`
- Config management — application-prod.yml trên server, hoặc env vars trong systemd unit file
- Database setup — Install PostgreSQL, create database + user, run Flyway migrations
- Reverse proxy — Nginx trên DMZ server, proxy tới app server
- Use case: Deploy Spring Boot app:

```text
1. Build: ./gradlew bootJar
2. Copy: scp app.jar deploy@app-server:/opt/myapp/
3. SSH: ssh deploy@app-server
4. Restart: sudo systemctl restart myapp
5. Verify: curl http://localhost:8080/actuator/health
```

## 3.2 — Docker Deployment (Private)

- Install Docker — `apt install docker.io`, `usermod -aG docker deploy`
- Build image — `docker build -t myapp:1.0.0 .`, Dockerfile với multi-stage build
- Run container — `docker run -d --name myapp -p 8080:8080 -e DB_HOST=10.0.3.10 myapp:1.0.0`
- Docker Compose — Define app + dependencies, `docker-compose up -d`, restart policy: `restart: unless-stopped`
- Private registry — Harbor, Nexus, hoặc simple `docker save/load` cho air-gapped network
- Volume — `-v /opt/myapp/logs:/app/logs`, persist data outside container
- Use case: Air-gapped network (không có internet): build Docker image ở máy có internet → `docker save myapp:1.0.0 > myapp.tar` → copy qua USB/SCP → `docker load < myapp.tar` → `docker run`

## 3.3 — Multi-Server Setup

- App servers — 2+ instances chạy cùng app, Nginx upstream load balance
- Database server — Dedicated server cho PostgreSQL, backup cron job
- Shared storage — NFS mount cho shared files (uploads), hoặc MinIO (S3-compatible)
- Monitoring — Prometheus + Grafana trên dedicated server, scrape metrics từ app servers
- Backup strategy — DB: `pg_dump` daily + WAL archiving. App: artifact versioning, rollback = deploy old jar
- Use case: Trường học A production:

```text
Nginx (10.0.1.10) → upstream { 10.0.2.10:8080; 10.0.2.11:8080; }
PostgreSQL (10.0.3.10) + Redis (10.0.3.11)
Prometheus + Grafana (10.0.1.11) → monitoring dashboard
```

---

# TOPIC 4: AWS Core Services (~5-6 services)

> Chỉ cần 5-6 services là đủ deploy production app. Không cần học hết 200+ services.

## 4.1 — AWS Overview & Account Setup

- Region & Availability Zone — Region (ap-southeast-1 = Singapore), AZ (ap-southeast-1a, 1b, 1c), multi-AZ cho HA
- IAM basics — User, Group, Role, Policy. Root account KHÔNG dùng daily, tạo IAM user với MFA
- IAM Policy — JSON document: Effect (Allow/Deny) + Action (`s3:GetObject`) + Resource (`arn:aws:s3:::my-bucket/*`)
- IAM Role — Gắn cho EC2/ECS thay vì dùng access key, temporary credentials, auto-rotate
- AWS CLI — `aws configure`, `~/.aws/credentials`, `aws sts get-caller-identity` (verify identity)
- Cost awareness — Free tier limits, aws ce `get-cost-and-usage`, set billing alerts, tag resources
- Use case: Team setup: 1 root account (locked, MFA) → IAM group `developers` (EC2 + S3 + RDS read) → IAM group `devops` (full EC2/ECS/RDS) → mỗi developer 1 IAM user

## 4.2 — EC2 (Elastic Compute Cloud)

- Instance là gì — Virtual machine trên AWS, chọn OS (Ubuntu, Amazon Linux), instance type (CPU/RAM)
- Instance types — `t3.micro` (free tier, 1vCPU, 1GB), `t3.small` (2GB), `m5.large` (2 vCPU, 8GB production)
- Key pair — SSH key để access instance, tạo khi launch, download `.pem` file, `chmod 400 key.pem`
- Security Group — Firewall cho EC2, inbound rules (allow SSH 22, HTTP 80, HTTPS 443), stateful (response tự allow)
- Elastic IP — Static public IP, gắn cho EC2, tránh IP đổi khi stop/start instance
- EBS (Elastic Block Store) — Disk cho EC2, `gp3` (general purpose SSD), snapshot cho backup
- User Data — Script chạy khi instance launch lần đầu, dùng install JDK, Docker, pull code
- Use case: Deploy Spring Boot: launch `t3.small` Ubuntu → SSH vào → install JDK 17 → upload jar → systemd service → Security Group allow 8080 → Nginx reverse proxy on same instance

## 4.3 — RDS (Relational Database Service)

- Managed database — AWS quản lý patching, backup, failover. Bạn chỉ cần config + connect
- Engine — PostgreSQL, MySQL, MariaDB, Oracle, SQL Server. Chọn PostgreSQL cho project mới
- Instance class — `db.t3.micro` (free tier, dev), `db.t3.medium` (staging), `db.r5.large` (production)
- Multi-AZ — Active-standby ở 2 AZ, automatic failover khi primary fail, bạn không cần config gì thêm
- Read Replica — Async replica cho read queries, cross-region possible, promote thành standalone DB
- Backup — Automated daily snapshot, retention 7-35 days, point-in-time recovery
- Connection — Endpoint hostname (không phải IP, vì IP có thể đổi khi failover), port 5432, Security Group control access
- Use case: Production: `db.t3.medium` PostgreSQL, Multi-AZ enabled, backup retention 14 days, Security Group: chỉ allow từ app server Security Group. Connection string: `jdbc:postgresql://mydb.xxx.ap-southeast-1.rds.amazonaws.com:5432/garage`

## 4.4 — S3 (Simple Storage Service)

- Object storage — Lưu files (images, documents, backups, logs), không phải file system
- Bucket — Container cho objects, globally unique name, region-specific
- Access control — Bucket policy (resource-based), IAM policy (identity-based), Block Public Access (default on)
- Storage classes — Standard (frequent access), IA (infrequent), Glacier (archive, cheap, slow retrieval)
- Pre-signed URL — Temporary URL cho upload/download, expire after N minutes, dùng cho user uploads
- Static website hosting — Host React/Angular build, S3 + CloudFront (CDN)
- Use case: App upload avatar: client → API get pre-signed URL → client upload trực tiếp lên S3 → API save S3 key vào DB. Tránh file đi qua server.

## 4.5 — ECS (Elastic Container Service)

- Container orchestration — Chạy Docker containers trên AWS, alternative nhẹ hơn Kubernetes
- Task Definition — Blueprint cho container: image, CPU, memory, port mappings, env vars, log config
- Service — Desired count (ví dụ: 3 tasks), auto-replace nếu task die, integrate với ALB
- Fargate vs EC2 launch type — Fargate: serverless (không quản lý server, trả theo vCPU/memory), EC2: bạn quản lý instances
- ECR (Elastic Container Registry) — Private Docker registry trên AWS, `docker push` image lên đây
- Deploy flow — Build image → Push ECR → Update Task Definition → ECS Service rolling update
- Use case: Deploy Spring Boot:

```text
1. docker build -t myapp:1.0.0 .
2. docker tag myapp:1.0.0 123456.dkr.ecr.ap-southeast-1.amazonaws.com/myapp:1.0.0
3. docker push ...
4. Update Task Definition (new image tag)
5. ECS Service detect change → rolling deploy (start new tasks → health check pass → drain old tasks)
```

## 4.6 — ALB (Application Load Balancer)

- Layer 7 load balancer — Route HTTP/HTTPS traffic, path-based routing, host-based routing
- Target Group — Group of targets (EC2 instances hoặc ECS tasks), health check endpoint
- Listener — Port + protocol (HTTP:80, HTTPS:443), rules route tới target groups
- SSL/TLS — ACM (AWS Certificate Manager) free SSL cert, attach vào ALB, SSL termination tại ALB
- Health check — ALB ping `/actuator/health` mỗi 30s, unhealthy → remove khỏi rotation
- Path-based routing — `/api/*` → backend target group, `/admin/*` → admin target group
- Use case: ALB (HTTPS:443, cert from ACM) → Target Group (ECS tasks port 8080) → Health check `/actuator/health`. User truy cập `https://api.example.com` → ALB → healthy ECS task

---

# TOPIC 5: AWS Networking & Security

> VPC là foundation. Config sai VPC = app không connect được DB, hoặc DB bị expose ra internet.

## 5.1 — VPC (Virtual Private Cloud)

- VPC là gì — Private network riêng của bạn trên AWS, bạn control IP range, subnets, routing
- CIDR block — VPC CIDR: `10.0.0.0/16` (65536 IPs), đủ cho hầu hết use cases
- Default VPC — AWS tạo sẵn, public subnets, ok cho learning nhưng production nên tạo custom VPC
- DNS trong VPC — `enableDnsSupport`, `enableDnsHostnames`, RDS endpoint resolve qua VPC DNS
- Use case: Custom VPC `10.0.0.0/16` cho production, tách biệt default VPC (dev/testing)

## 5.2 — Subnets: Public vs Private

- Public subnet — Có route tới Internet Gateway, instances có thể có public IP, dùng cho: ALB, bastion host, NAT Gateway
- Private subnet — KHÔNG có route tới Internet Gateway, instances chỉ có private IP, dùng cho: App servers, DB
- Multi-AZ subnets — Mỗi AZ cần 1 public + 1 private subnet, ALB cần ít nhất 2 AZ
- Subnet sizing — `/24` (254 IPs) cho mỗi subnet thường đủ, public subnet nhỏ hơn private
- Use case:

```text
VPC: 10.0.0.0/16
├── Public subnet AZ-a:  10.0.1.0/24   (ALB, NAT Gateway)
├── Public subnet AZ-b:  10.0.2.0/24   (ALB)
├── Private subnet AZ-a: 10.0.10.0/24  (ECS tasks, RDS primary)
└── Private subnet AZ-b: 10.0.11.0/24  (ECS tasks, RDS standby)
```

## 5.3 — Internet Gateway, NAT Gateway & Routing

- Internet Gateway (IGW) — Cho phép public subnet access internet (2-way: inbound + outbound)
- NAT Gateway — Cho phép private subnet access internet (outbound only: download packages, call external APIs), đặt trong public subnet
- Route table — Rules: `0.0.0.0/0 → igw` (public subnet), `0.0.0.0/0 → nat-gw` (private subnet), `10.0.0.0/16 → local`
- Tại sao cần NAT — App ở private subnet cần `apt update`, pull Docker image, call payment API → cần outbound internet
- Use case: ECS task ở private subnet cần gọi Stripe API → traffic: ECS → NAT Gateway (public subnet) → Internet Gateway → Stripe. Response đi ngược lại. Stripe KHÔNG thể initiate connection vào ECS (private).

## 5.4 — Security Groups & NACLs

- Security Group — Instance-level firewall, stateful (allow outbound response tự động), whitelist-only (no deny rules)
- Reference Security Group — Rule: “Allow inbound 5432 from `sg-app-servers`” thay vì hardcode IP, dynamic membership
- Network ACL (NACL) — Subnet-level firewall, stateless (phải allow cả inbound + outbound), có deny rules, processed in order
- Layers — NACL (subnet boundary) → Security Group (instance boundary), defense in depth
- Use case: Security Group setup:

```text
sg-alb:    Inbound: 443 from 0.0.0.0/0
sg-app:    Inbound: 8080 from sg-alb
sg-db:     Inbound: 5432 from sg-app
sg-redis:  Inbound: 6379 from sg-app
```

DB chỉ accept connection từ app servers, không ai khác.

## 5.5 — Kết nối Private Network → AWS

- VPN (Site-to-Site) — Kết nối on-premise network (trường học A) tới AWS VPC qua encrypted tunnel
- VPC Peering — Kết nối 2 VPCs (ví dụ: dev VPC ↔ production VPC), no transitive peering
- PrivateLink / VPC Endpoint — Access AWS services (S3, RDS, ECR) mà không cần đi qua internet
- Use case: Trường học A muốn migrate lên AWS từ từ: Site-to-Site VPN giữa on-premise → AWS VPC. App trên AWS connect DB on-premise qua VPN tunnel. Dần dần migrate DB lên RDS.

---

# TOPIC 6: CI/CD & Production Deployment

> Deploy tay = chậm + lỗi. CI/CD = push code → tự động test → tự động deploy.

## 6.1 — CI/CD Concepts

- Continuous Integration — Merge code thường xuyên, auto-build + auto-test mỗi push/PR
- Continuous Delivery — Code luôn ở trạng thái deployable, deploy = 1 click (manual trigger)
- Continuous Deployment — Auto-deploy mỗi commit pass pipeline, không cần manual approval (mature teams)
- Pipeline stages — Source → Build → Test → Security Scan → Build Image → Deploy Staging → Deploy Production
- Artifact — Build output: `.jar` file, Docker image, stored in registry (ECR, Nexus)
- Use case: Developer push code → GitHub Actions run tests → build Docker image → push ECR → deploy staging → manual approval → deploy production

## 6.2 — GitHub Actions (CI/CD Tool)

- Workflow file — `.github/workflows/deploy.yml`, trigger on push/PR/manual
- Jobs & Steps — Job chạy trên runner (Ubuntu VM), steps = sequence of commands
- Secrets — `${{ secrets.AWS_ACCESS_KEY_ID }}`, store trong GitHub Settings → Secrets
- Caching — Cache Gradle/Maven dependencies, Docker layers → build nhanh hơn
- Environment — GitHub Environments: `staging`, `production`, require approval cho production
- Use case:

```text
on push to main:
→ Job: test (./gradlew test)
→ Job: build-image (docker build + push ECR)
→ Job: deploy-staging (update ECS service, staging env)
→ Job: deploy-production (manual approval → update ECS service, prod env)
```

## 6.3 — Docker Build Best Practices

- Multi-stage build — Stage 1: build (JDK + Gradle) → Stage 2: runtime (JRE only), image nhỏ hơn 50-70%
- Layer caching — Copy `build.gradle` trước → `RUN gradle dependencies` → Copy source → `RUN gradle build`. Dependencies chỉ re-download khi build.gradle đổi
- Non-root user — `RUN adduser --system appuser` + `USER appuser`, không chạy container bằng root
- `.dockerignore` — Exclude `.git`, `build/`, `node_modules/`, `.env` → build context nhỏ hơn
- Image tagging — `myapp:1.0.0` (release), `myapp:latest` (rolling), `myapp:abc123` (git commit hash cho traceability)
- Health check — `HEALTHCHECK CMD curl -f http://localhost:8080/actuator/health || exit 1`
- Use case: Spring Boot Dockerfile:

```Dockerfile
FROM eclipse-temurin:17-jdk AS build
COPY build.gradle settings.gradle ./
RUN gradle dependencies
COPY src ./src
RUN gradle bootJar

FROM eclipse-temurin:17-jre
RUN adduser --system appuser
COPY --from=build /app/build/libs/*.jar app.jar
USER appuser
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## 6.4 — Deployment Strategies

- Rolling update — Thay từng instance 1, zero downtime, default trong ECS/K8s
- Blue-Green — 2 môi trường, switch traffic 100%, instant rollback (switch lại), tốn double resources
- Canary — Route 5% traffic → new version → monitor → tăng dần → 100%, detect bugs sớm
- Recreate — Stop all old → start all new, có downtime, dùng cho dev/staging
- Feature flags — Deploy code mới nhưng feature off, toggle on khi ready, rollback = toggle off
- Use case: Production deploy: ECS rolling update (min healthy 50%, max 200%). Bắt đầu 3 tasks: stop 1 old → start 1 new → health check pass → stop next old → repeat. Zero downtime.

## 6.5 — Environment Management

- Environment parity — Dev ≈ Staging ≈ Production, dùng Docker cho consistency
- Environment variables — DB credentials, API keys, feature flags → khác nhau per environment
- AWS Parameter Store — Lưu config (non-secret), free, hierarchical: `/myapp/prod/DB_HOST`
- AWS Secrets Manager — Lưu secrets (passwords, API keys), auto-rotation, $0.40/secret/month
- Config per environment — ECS Task Definition reference Parameter Store / Secrets Manager, không hardcode
- Use case: ECS Task Definition:

```yaml
environment:
  - name: SPRING_PROFILES_ACTIVE
    value: prod
secrets:
  - name: DB_PASSWORD
    valueFrom: arn:aws:secretsmanager:...:db-password
  - name: DB_HOST
    valueFrom: arn:aws:ssm:...:parameter/myapp/prod/DB_HOST
```

## 6.6 — Production Checklist

- Monitoring — CloudWatch logs (ECS log driver `awslogs`), CloudWatch alarms (CPU > 80%, 5xx errors)
- Backup — RDS automated backup enabled, S3 versioning cho important data
- SSL/HTTPS — ACM certificate trên ALB, redirect HTTP → HTTPS
- Auto-scaling — ECS service auto-scaling: min 2 tasks, max 10, target CPU 60%
- Health checks — ALB health check `/actuator/health`, ECS task health check
- Alerts — CloudWatch Alarm → SNS → Email/Slack khi error rate tăng hoặc instance unhealthy
- Rollback plan — ECS: revert Task Definition tới previous revision. Docker: pull previous image tag
- Use case: Production architecture tổng hợp:

```text
Route 53 (DNS) → ALB (HTTPS, ACM cert)
  → ECS Fargate (2-10 tasks, auto-scale)
  → RDS PostgreSQL (Multi-AZ, private subnet)
  → ElastiCache Redis (private subnet)
  → S3 (user uploads, static assets)

Monitoring: CloudWatch Logs + Alarms → SNS → Slack
CI/CD: GitHub Actions → ECR → ECS rolling deploy
Secrets: AWS Secrets Manager (DB password, JWT secret)
```
