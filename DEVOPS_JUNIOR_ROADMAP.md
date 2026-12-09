# Junior DevOps — Tam Detallı Yol Xəritəsi (Roadmap & Keywords)

Bu sənəd sıfırdan **Junior DevOps Engineer** səviyyəsinə çatmaq üçün bütün mərhələləri ən xırda detallarına, real əmrlərinə, texniki açar sözlərinə (**Keywords**) və praktiki tapşırıqlarına qədər əhatə edir.

```mermaid
flowchart LR
    P1["1. Linux & Bash"] --> P2["2. Networking & Nginx"]
    P2 --> P3["3. Git & Workflow"]
    P3 --> P4["4. Docker & Compose"]
    P4 --> P5["5. CI/CD Pipelines"]
    P5 --> P6["6. Monitoring & Backup"]
    P6 --> P7["7. Cloud & IaC"]
    P7 --> P8["8. DevSecOps & Interview"]
```

---

## Mərhələ 1 — Linux, Sistem İdarəetməsi və Bash Scripting (3–4 həftə)

> [!IMPORTANT]
> DevOps-da bütün serverlər, konteynerlər və CI/CD runner-lar Linux üzərində işləyir. Linux-u terminalsız (GUI ilə) yox, tam CLI ilə öyrənmək şərtdir.

### 1.1 Fayl Sistemi və Əsas İdarəetmə
- **Qovluq strukturu:** `/` (root), `/etc` (konfiqurasiyalar), `/var/log` (loglar), `/opt` (tətbiqlər), `/tmp`, `/home`, `/usr/local/bin`, `/proc` (kernel & proses məlumatları).
- **Naviqasiya və fayl əməliyyatları:** `ls -lah`, `cd`, `pwd`, `cp -r`, `mv`, `rm -rf`, `mkdir -p`, `touch`, `ln -s` (symlink), `find /path -name "*.log" -mtime +7 -delete`.
- **Mətn oxuma və axtarış:** `cat`, `less`, `head -n`, `tail -f`, `grep -rnE`, `awk`, `sed`, `cut`, `sort`, `uniq -c`, `wc -l`, `jq` (JSON parse).
- **Arxivləmə:** `tar -czvf`, `tar -xzvf`, `gzip`, `unzip`.

### 1.2 İstifadəçilər, Qruplar və İcazələr (Permissions)
- İstifadəçi idarəetməsi: `useradd`, `usermod -aG`, `passwd`, `id`, `whoami`, `su -`, `sudo`, `/etc/sudoers` (`visudo`).
- Fayl icazələri: `r (4)`, `w (2)`, `x (1)` — `chmod 600` (SSH açarları), `chmod 644` (fayllar), `chmod 755` (skript/qovluq), `chown -R user:group /path`.
- Xüsusi icazələr: `SUID`, `SGID`, `Sticky Bit`, `umask`.

### 1.3 Proseslər, Resurslar və Disk
- **Proseslər:** `ps aux`, `top`, `htop`, `pgrep`, `pkill`, `kill -15` (`SIGTERM` — səliqəli bağlama) vs `kill -9` (`SIGKILL` — məcburi bağlama), `nohup`, `&`, `jobs`, `bg`, `fg`.
- **Resurs analizi:** `free -h` (RAM & swap), `uptime` (Load Average: 1m / 5m / 15m), `vmstat`, `iostat`, `lscpu`.
- **Disk və Mount:** `df -h` (boş yer), `df -i` (inode doluluğu!), `du -sh *` (hansı qovluq böyükdür), `lsblk`, `mount`, `/etc/fstab`.

### 1.4 Servislər (`systemd`) və Loglar (`journald`)
- Servis idarəetməsi: `systemctl status/start/stop/restart/reload/enable/disable <service>`.
- Öz `.service` unit faylını yazmaq (`/etc/systemd/system/myapp.service` — `[Unit]`, `[Service]`, `Restart=always`, `User=`, `EnvironmentFile=`, `[Install]`, `systemctl daemon-reload`).
- Log oxuma: `journalctl -u nginx -f`, `journalctl -u myapp --since "1 hour ago"`, `/var/log/syslog`, `logrotate`.

### 1.5 Paket Meneceri və Bash Scripting
- `apt update && apt install -y`, `apt remove`, `dpkg -l` (Ubuntu/Debian).
- Bash skript əsasları: `#!/usr/bin/env bash`, `set -euo pipefail`, dəyişənlər (`$1`, `$?`, `$#`), `if [ -f ... ]`, `for`, `while`, funksiyalar, `cron` (`crontab -e`, 5 sahəli sintaksis: `30 2 * * *`).
- Redirection & Pipes: `>`, `>>`, `2>&1`, `|`, `/dev/null`, `xargs`, `tee`.

### Keywords (Mərhələ 1)
`Linux FHS`, `Shell`, `Bash`, `stdin/stdout/stderr`, `Exit Code`, `POSIX Permissions`, `chmod/chown`, `sudoers`, `PID`, `SIGTERM vs SIGKILL`, `Load Average`, `Inode`, `OOM Killer`, `systemd`, `Unit File`, `journalctl`, `logrotate`, `cron`, `symlink`, `set -euo pipefail`, `WSL2`.

### Praktiki Tapşırıqlar
- [ ] Ubuntu VM və ya WSL2 qurub yalnız terminalla 1 həftə işlə.
- [ ] `/var/log` içindən son 24 saatdakı `ERROR` sətirlərini tapan və sayan `bash` skript yaz.
- [ ] Sadə bir Python/FastAPI tətbiqini `systemd` servisi kimi qeydiyyatdan keçir, crash olanda avtomatik qalxmasını (`Restart=on-failure`) test et.

---

## Mərhələ 2 — Şəbəkə (Networking), SSH və Reverse Proxy / Nginx (2–3 həftə)

### 2.1 Şəbəkə Protokolları və Ünvanlama
- **OSI & TCP/IP modeli:** L3 (IP), L4 (TCP/UDP), L7 (HTTP/HTTPS, DNS, SSH).
- **IPv4 & Subnetting:** Public vs Private IP (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), `localhost` (`127.0.0.1`), `0.0.0.0` (bütün interfeyslər), CIDR (`/24`, `/16`), NAT, Gateway.
- **Portlar:** `22` (SSH), `53` (DNS), `80` (HTTP), `443` (HTTPS), `3000` (Next.js), `5432` (PostgreSQL), `6379` (Redis/Valkey), `8000` (FastAPI).
- **DNS:** `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, TTL, `/etc/hosts`, DNS propagation.

### 2.2 HTTP/HTTPS və TLS/SSL
- HTTP metodları (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`), status kodları (`2xx`, `3xx`, `400/401/403/404/413/429`, `500/502/503/504`).
- Başlıqlar (Headers): `Host`, `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Real-IP`, `Authorization`, `Cookie`, `Set-Cookie`, `Cache-Control`, `CORS`.
- TLS/SSL: Public/Private Key, Certificate Authority (CA), **Let's Encrypt** (`certbot`), HTTPS redirect (`301`), TLS termination.

### 2.3 Diaqnostika, Firewall və SSH
- Diaqnostika əmrləri: `ip a`, `ip r`, `ss -tulpn`, `curl -iLv`, `ping`, `traceroute`, `dig`, `nc -zv <host> <port>` (port açıqdırmı?), `tcpdump`.
- Firewall: `ufw allow 22/tcp`, `ufw allow 80,443/tcp`, `ufw enable`, `ufw status verbose`, `iptables` anlayışı.
- SSH təhlükəsizliyi: `ssh-keygen -t ed25519`, `ssh-copy-id`, `~/.ssh/authorized_keys`, `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `PermitRootLogin no`), SSH Tunneling (`-L`, `-R`).

### 2.4 Nginx (Reverse Proxy & Load Balancer)
- `server {}`, `location / {}`, `proxy_pass`, `upstream {}` (Round-Robin / Least-Conn).
- `client_max_body_size`, `proxy_read_timeout`, `gzip on`, statik fayl keşləmə (`/_next/static/`), WebSocket proxy (`Upgrade` / `Connection`).
- Təhlükəsizlik başlıqları: `X-Content-Type-Options`, `X-Frame-Options`, `Strict-Transport-Security (HSTS)`, `Content-Security-Policy (CSP)`.
- Yoxlama və reload: `nginx -t` → `systemctl reload nginx`.

### Keywords (Mərhələ 2)
`TCP/UDP`, `IPv4`, `CIDR`, `Subnet`, `NAT`, `0.0.0.0 vs 127.0.0.1`, `DNS Records`, `HTTP Status Codes`, `502 Bad Gateway`, `504 Gateway Timeout`, `TLS/SSL`, `HTTPS`, `Certbot`, `Let's Encrypt`, `Reverse Proxy`, `Load Balancer`, `Upstream`, `X-Forwarded-For`, `CORS`, `UFW`, `SSH Key Pair`, `Ed25519`, `Port Forwarding`, `HSTS`, `CSP`.

### Praktiki Tapşırıqlar
- [ ] `AgroDairy Docs`-dakı `nginx/nginx.conf` faylını sətir-sətir oxu, hər direktivin nə etdiyini izah et.
- [ ] İki ayrı backend portuna (`8001`, `8002`) Nginx `upstream` ilə Load Balancing qur və birini söndürüb failover-i yoxla.
- [ ] Serverdə parolla SSH girişini bağlayıb yalnız `ed25519` açarı ilə qoşul.

---

## Mərhələ 3 — Git və Komanda İş Axını (1–2 həftə)

### 3.1 Gündəlik və Peşəkar Git
- Əsas axın: `git init`, `clone`, `status`, `diff`, `add`, `commit`, `push`, `pull`, `fetch`.
- Branching: `git switch -c feature/...`, `merge` vs `rebase`, `cherry-pick`, `stash`, `reset --soft/--hard`, `revert` (prod-da təhlükəsiz geri qaytarma!).
- Tarixçə: `git log --oneline --graph --all`, `git blame`, `git bisect` (xətanı gətirən commit-i tapmaq).
- Release: Semantic Versioning (`v1.2.0` — `MAJOR.MINOR.PATCH`), `git tag -a v1.0.0`.
- Təhlükəsizlik: `.gitignore`, `.env` və açarları **heç vaxt** commit etməmək, Branch Protection Rules (main-ə birbaşa push qadağası, PR + CI check məcburiyyəti).

### Keywords (Mərhələ 3)
`GitFlow`, `Trunk-Based Development`, `Pull Request (PR)`, `Merge vs Rebase`, `Fast-Forward`, `Conflict Resolution`, `git revert vs reset`, `git cherry-pick`, `SemVer`, `Branch Protection`, `Signed Commits`, `.gitignore`.

---

## Mərhələ 4 — Docker və Docker Compose (3–4 həftə)

> [!TIP]
> Junior DevOps müsahibələrinin əsas hissəsi Docker + Linux + Networking üçlüyündən ibarətdir.

### 4.1 Docker Əsasları
- **Konseptlər:** VM vs Container, Linux Namespaces & cgroups, Image vs Container, UnionFS / Layer Caching.
- **Əmrlər:** `docker ps -a`, `docker images`, `docker run -d -p -v --env-file --name`, `docker logs -f --tail 100`, `docker exec -it <id> sh`, `docker inspect`, `docker stats`, `docker system prune`.

### 4.2 Peşəkar `Dockerfile` Yazmaq
- **Multi-stage builds:** `builder` mərhələsində kompilyasiya (`gcc`, `pip wheel`, `npm run build`), `runtime` mərhələsində yalnız işləmə faylları (image ölçüsünü 3–5x kiçildir).
- **Layer caching optimallaşdırması:** əvvəl `requirements.txt` / `package.json` kopyala → paketləri qur → sonra mənbə kodunu kopyala.
- **Image təhlükəsizliyi:**
  - Sabit bazalar (`python:3.12-slim-bookworm`, `node:22-alpine`), `:latest` istifadə etməmək.
  - Non-root istifadəçi (`USER appuser`).
  - `.dockerignore` (`.git`, `node_modules`, `.env`, `storage`).
  - `HEALTHCHECK` əlavə etmək.

### 4.3 Volumes, Networks və Docker Compose
- **Storage:** Named Volumes (`pg_data`, `pdf_storage`) vs Bind Mounts (`./nginx/nginx.conf:/etc/nginx/nginx.conf:ro`).
- **Networks:** Bridge network, daxili DNS (konteynerlər bir-birini servis adı ilə tapır: `postgres:5432`, `valkey:6379`), izolyasiya olunmuş daxili şəbəkə (`internal: true`).
- **Docker Compose:** `depends_on` + `condition: service_healthy`, `restart: unless-stopped`, `env_file`, `security_opt: [no-new-privileges:true]`, `cap_drop: [ALL]`, resource limits (`deploy.resources.limits`).
- **Container Registry:** Docker Hub, GitHub Container Registry (`ghcr.io`), `docker tag`, `docker login`, `docker push/pull`.

### Keywords (Mərhələ 4)
`Namespaces`, `cgroups`, `OCI Image`, `Layer Caching`, `Multi-Stage Build`, `Distroless / Alpine / Slim`, `Non-root Container`, `.dockerignore`, `Named Volume`, `Bind Mount`, `Bridge Network`, `Internal Network`, `Healthcheck`, `depends_on`, `cap_drop`, `no-new-privileges`, `Container Registry`, `GHCR`, `Image Digest / Tag`.

### Praktiki Tapşırıqlar
- [ ] `AgroDairy Docs`-un `backend/Dockerfile`, `frontend/Dockerfile` və `docker-compose.yml` fayllarını öyrən, `docker compose up -d --build` ilə qaldır.
- [ ] `docker exec` ilə `postgres` konteynerinə girib `psql` ilə cədvəllərə bax.
- [ ] `docker stats` ilə worker-lərin RAM/CPU istifadəsini izlə.

---

## Mərhələ 5 — CI/CD Pipelines (GitHub Actions / GitLab CI) (2–3 həftə)

### 5.1 CI (Continuous Integration)
- **Trigger-lər:** `push`, `pull_request`, `workflow_dispatch` (manual), `schedule` (cron).
- **Pipeline strukturu:** Workflow → Jobs (`needs:` ilə asılılıq) → Steps → Actions (`uses:`) / Commands (`run:`).
- **Keyfiyyət qapıları (Quality Gates):**
  - Lint & Format (`ruff`, `eslint`)
  - Type check (`tsc --noEmit`, `mypy`)
  - Unit & Integration tests (`pytest`)
  - Build yoxlaması (`npm run build`, `docker build`)
  - Dependency/Image scan (`pip-audit`, `npm audit`, `Trivy`).
- **Sürətləndirmə:** Dependency cache (`actions/cache`), Docker layer cache (`buildx` + GHA cache), `concurrency: cancel-in-progress: true`.

### 5.2 CD (Continuous Delivery / Deployment)
- **Secrets & Environments:** GitHub Secrets vs Variables, `staging` və `production` mühitləri (manual approval qapısı).
- **Deploy strategiyaları:**
  - **Recreate** (`docker compose up -d`) — sadə, qısa fasilə ola bilər.
  - **Rolling Update** — konteynerlər növbə ilə yenilənir.
  - **Blue-Green** — iki paralel mühit, trafik dərhal yeniyə çevrilir.
  - **Canary** — əvvəl istifadəçilərin 5–10%-i yeni versiyaya yönləndirilir.
- **Self-Hosted Runner:** İnternetə qapalı daxili korporativ serverlərə (on-prem) təhlükəsiz deploy üsulu.
- **Post-deploy yoxlama:** `/api/health` smoke test + uğursuz olduqda əvvəlki image teqinə **Rollback**.

### Keywords (Mərhələ 5)
`CI/CD`, `Pipeline`, `Workflow`, `Job`, `Step`, `Artifact`, `Runner (Hosted vs Self-Hosted)`, `Matrix Build`, `Quality Gate`, `Secrets Management`, `OIDC Deploy`, `Rolling Update`, `Blue-Green Deployment`, `Canary Release`, `Smoke Test`, `Healthcheck`, `Rollback`, `Trivy`, `SAST/DAST`.

### Praktiki Tapşırıqlar
- [ ] `AgroDairy Docs` reposundakı `.github/workflows/ci.yml` faylına `Trivy` ilə Docker image zəiflik skanı əlavə et.
- [ ] `docker-build` mərhələsində image-ları `ghcr.io`-ya commit SHA teqi ilə push etməyi öyrən.

---

## Mərhələ 6 — Monitorinq, Loglama və Backup / Disaster Recovery (2–3 həftə)

### 6.1 Observability (3 sütun: Metrics, Logs, Traces)
- **Metrics (Prometheus + Grafana):**
  - Pull modeli (`/metrics` endpointi), `prometheus.yml` (`scrape_configs`).
  - **Exporters:** `node_exporter` (Linux CPU/RAM/Disk), `cAdvisor` (Docker konteyner metrikləri), `postgres_exporter`.
  - **PromQL əsasları:** `rate()`, `up`, `node_memory_MemAvailable_bytes`, HTTP 5xx faizi, p95 latency.
  - **Grafana:** Dashboard qurmaq, **Alerting** (CPU > 85%, Disk > 80%, 5xx artımı → Telegram / Email / Slack).
- **Logs (Centralized Logging):**
  - JSON strukturlu loglar (məs. `AgroDairy Docs`-dakı `audit_logger.py` JSONL formatı).
  - **Grafana Loki + Promtail** (yüngül) və ya **ELK Stack** (Elasticsearch, Logstash, Kibana).

### 6.2 Backup və Bərpa (Disaster Recovery)
- **3-2-1 Backup Qaydası:** 3 nüsxə, 2 fərqli mühit, 1 off-site/kənar kopya.
- **PostgreSQL backup:** `pg_dump -Fc` + sıxışdırma + cron ilə gündəlik saxlama + köhnə backupların təmizlənməsi.
- **Ən vacib qayda:** *Bərpa (`pg_restore`) testi edilməmiş backup — backup deyil!*
- **RPO** (nə qədər məlumat itkisi qəbul ediləndir) və **RTO** (sistem nə qədər müddətə bərpa olunmalıdır).

### Keywords (Mərhələ 6)
`Observability`, `Metrics / Logs / Traces`, `Prometheus`, `PromQL`, `Grafana`, `Alertmanager`, `node_exporter`, `cAdvisor`, `Loki`, `Promtail`, `ELK`, `SLI / SLO / SLA`, `Golden Signals (Latency, Traffic, Errors, Saturation)`, `pg_dump / pg_restore`, `RPO`, `RTO`, `3-2-1 Rule`, `Incident Response`, `Postmortem`.

### Praktiki Tapşırıqlar
- [ ] `docker-compose.yml`-ə Prometheus + Grafana + `node_exporter` əlavə edib canlı CPU/RAM/Disk dashboard-u qur.
- [ ] PostgreSQL üçün avtomatik gündəlik backup bash skripti yaz və başqa boş bazaya `pg_restore` edib yoxla.

---

## Mərhələ 7 — Cloud və Infrastructure as Code (IaC) Giriş (3–4 həftə)

### 7.1 Cloud Əsasları (AWS və ya Microsoft Azure — birini seç)
- **Compute:** EC2 / Azure Virtual Machines.
- **Networking:** VPC / VNet, Subnets (Public vs Private), Security Groups / NSG, Load Balancer (ALB).
- **Storage & DB:** S3 / Azure Blob Storage, RDS / Azure Database for PostgreSQL.
- **Identity:** IAM Users, Roles, Policies, Least Privilege prinsipi (Root hesabdan gündəlik istifadə etməmək!).

### 7.2 Terraform (Provisioning — İnfrastruktur yaratmaq)
- Declarative konfiqurasiya (`HCL`): `provider`, `resource`, `variable`, `output`, `locals`, `module`.
- İş axını: `terraform init` → `terraform validate` → `terraform plan` → `terraform apply` → `terraform destroy`.
- **State idarəetməsi:** `terraform.tfstate` (heç vaxt Git-ə atılmır!), Remote Backend (S3 + DynamoDB / Azure Storage) və State Locking.

### 7.3 Ansible (Configuration Management — Serverin içini qurmaq)
- Agentless (SSH üzərindən işləyir), **Idempotency** (10 dəfə işlətsən də nəticə eynidir).
- `inventory.ini`, `playbook.yml`, `tasks`, `handlers`, `roles`, `ansible-vault` (gizli dəyərlər).

### 7.4 Kubernetes (Junior üçün yalnız əsas anlayışlar)
- Architecture: Control Plane (`kube-apiserver`, `etcd`, `scheduler`) & Worker Nodes (`kubelet`, `containerd`).
- Obyektlər: `Pod`, `Deployment`, `ReplicaSet`, `Service` (`ClusterIP`, `NodePort`, `LoadBalancer`), `Ingress`, `ConfigMap`, `Secret`, `PersistentVolumeClaim (PVC)`.
- Əmrlər: `kubectl get/describe/logs/exec/apply -f`.

### Keywords (Mərhələ 7)
`IaC`, `Terraform`, `HCL`, `tfstate`, `Remote State`, `State Locking`, `Drift Detection`, `Ansible`, `Playbook`, `Inventory`, `Idempotency`, `IAM`, `Least Privilege`, `VPC`, `Security Group`, `S3 / Blob`, `Kubernetes (K8s)`, `Pod`, `Deployment`, `Service`, `Ingress`, `ConfigMap`, `Secret`, `kubectl`, `Helm`.

---

## Mərhələ 8 — DevSecOps və Müsahibə Hazırlığı

### 8.1 Təhlükəsizlik (DevSecOps)
- **Secret idarəetməsi:** `.env` Git-dən kənarda, Vault / Azure Key Vault / GitHub Secrets, secret scanning (`gitleaks`).
- **Təchizat zənciri:** `pip-audit`, `npm audit`, `Trivy`, Dependabot.
- **Server & Konteyner sərtləşdirmə:** Non-root user, read-only rootfs, minimal base image, firewall (`ufw`), rate limiting, HTTPS + HSTS.

### 8.2 Junior DevOps Müsahibəsində Ən Çox Verilən Suallar
1. Brauzerə `https://example.com` yazanda arxada nə baş verir? *(DNS → TCP handshake → TLS handshake → HTTP request → Nginx → Backend → DB → Response)*
2. `Docker image` ilə `container` arasındakı fərq nədir? Multi-stage build niyə lazımdır?
3. Serverdə disk dolub (`No space left on device`), amma `df -h` boş yer göstərir — problem nə ola bilər? *(Inode doluluğu: `df -i` və ya silinmiş amma açıq qalmış fayl: `lsof +L1`)*
4. `Nginx` `502 Bad Gateway` və `504 Gateway Timeout` xətalarının fərqi nədir?
5. `SIGTERM` (`kill -15`) ilə `SIGKILL` (`kill -9`) fərqi nədir?
6. `CI` və `CD` arasındakı fərq nədir? Deploy uğursuz olarsa necə rollback edərsən?
7. `git merge` vs `git rebase` və `git revert` vs `git reset` fərqi nədir?
8. `Idempotency` nədir və Ansible/Terraform-da niyə vacibdir?

---

## Yekun Özünü-Yoxlama (Portfolio Layihəsi)

Öz **AgroDairy Docs** layihən üzərində bu 6 addımı tamamladıqda güclü Junior DevOps portfelin hazır olacaq:
- [ ] Linux VPS / VM-də `ufw` + SSH key-only giriş qurmaq
- [ ] `docker compose up -d --build` ilə bütün 7 servisi qaldırmaq
- [ ] Nginx + Let's Encrypt HTTPS (`certbot`) qoşmaq
- [ ] GitHub Actions CI/CD ilə `main`-ə push olanda avtomatik test + deploy + healthcheck işlətmək
- [ ] Prometheus + Grafana + `node_exporter` ilə canlı monitorinq & alert qurmaq
- [ ] Gündəlik `pg_dump` backup cron job-u yazıb bərpasını (`pg_restore`) test etmək
