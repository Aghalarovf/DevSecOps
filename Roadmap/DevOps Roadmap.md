# DevSecOps Yol Xəritəsi: 1-ci Mərhələ (DevOps Təməli)

**Müddət:** 2-3 ay
**Seçimlər:** Cloud: **AWS** | CI/CD: **GitHub Actions**
**İş qaydası:** Hər addım üçün qısa qeyd və ya mini-lab et. Addımları sadəcə oxumaqla keçmə, bu mərhələdə əsas qazanc əl təcrübəsidir.

---

## A. Linux administrasiyası (1-20)

1. Lab qurmaq: VM və ya WSL, Ubuntu Server və Rocky/Alma Linux
2. Fayl sistemi iyerarxiyası (FHS) və naviqasiya əmrləri
3. Fayl əməliyyatları, hard/soft link-lər, `find`, `locate`
4. Mətn emalı: `grep`, `sed`, `awk`, `cut`, `sort`, `uniq`, pipe və redirect
5. İstifadəçi və qrup idarəsi: `useradd`, `/etc/passwd`, `/etc/shadow`
6. Fayl icazələri: `chmod`, `chown`, `umask`, SUID/SGID/sticky bit
7. ACL və Linux capabilities
8. `sudo` və `sudoers` konfiqurasiyası
9. Paket idarəsi: `apt`, `dnf`, repository və GPG imzaları
10. Proseslər: `ps`, `top`, siqnallar, `nice`, job idarəsi
11. systemd: unit fayllar, service yazmaq, timer, `journalctl`
12. Disk idarəsi: `lsblk`, `fdisk`, `mkfs`, `mount`, `fstab`, LVM
13. Şəbəkə konfiqurasiyası: `ip`, `ss`, netplan/NetworkManager, DNS resolver
14. Firewall: nftables/iptables, `ufw`, `firewalld`
15. SSH: açar əsaslı giriş, `sshd_config` hardening, tunneling, bastion host
16. Logging: rsyslog, journald, logrotate, auditd
17. SELinux və AppArmor
18. Kernel hardening: `sysctl`, kernel modulları, namespaces və cgroups-a giriş
19. CIS Benchmark ilə hardening, Lynis, OpenSCAP ilə audit
20. Bash scripting: dəyişənlər, şərtlər, dövrlər, funksiyalar, `set -euo pipefail`, cron

## B. Git workflow və code review (21-30)

21. Git modeli: commit, tree, blob, SHA, `.git` qovluğunun daxili quruluşu
22. Əsas əmrlər: `add`, `commit`, `status`, `diff`, `log`, `.gitignore`
23. Branch, merge, fast-forward və conflict həlli
24. `rebase`, interactive rebase, `cherry-pick`, `reset` vs `revert`, `reflog`
25. Remote işi: `fetch`, `pull`, `push`, SSH autentifikasiyası, commit imzalama (GPG/SSH)
26. Workflow modelləri: GitHub Flow, GitFlow, trunk-based development
27. Pull request prosesi və code review praktikası
28. Branch protection, CODEOWNERS, məcburi review və status check-lər
29. Git hooks və `pre-commit` framework
30. Conventional commits, semantic versioning, tag/release, tarixdən secret silmək (`git filter-repo`)

## C. Docker (31-45)

31. Konteyner vs VM, namespaces, cgroups, OCI standartı
32. Docker qurulumu və əsas əmrlər: `run`, `ps`, `exec`, `logs`, `stop`, `rm`
33. Image layer-ləri, tag və digest fərqi, registry anlayışı
34. Dockerfile əsasları: `FROM`, `RUN`, `COPY`, `CMD` vs `ENTRYPOINT`
35. Build cache, `.dockerignore`, layer optimallaşdırması
36. Multi-stage build
37. Minimal base image-lər: alpine, slim, distroless, scratch
38. Non-root istifadəçi, `USER`, read-only filesystem
39. Volumes, bind mount, tmpfs
40. Docker şəbəkəsi: bridge, host, overlay, port publishing
41. Docker Compose ilə çoxkonteynerli tətbiq
42. Environment dəyişənləri, build args, secret-lərin düzgün ötürülməsi
43. Registry-lər: Docker Hub, GHCR, ECR, private registry
44. Resource limitləri, `HEALTHCHECK`, restart policy
45. Hadolint, Trivy ilə ilkin skan, capability drop, rootless Docker/Podman

## D. CI/CD: GitHub Actions (46-60)

46. CI/CD konsepsiyaları: CI, Continuous Delivery vs Deployment, pipeline mərhələləri
47. GitHub Actions arxitekturası: workflow, job, step, runner, event
48. YAML sintaksisi və ilk workflow
49. Trigger-lər: `push`, `pull_request`, `schedule`, `workflow_dispatch`
50. Matrix build, paralel job-lar, `needs` ilə asılılıqlar
51. Marketplace action-ları, reusable workflow-lar, composite action-lar
52. Cache və artifact-lar
53. Secrets, variables, environments və manual approval
54. `GITHUB_TOKEN` icazələri və least privilege (`permissions:`)
55. OIDC ilə AWS-ə parolsuz giriş
56. Docker image build və registry-yə push pipeline-ı
57. Test, lint və code coverage pipeline-ı
58. Self-hosted runner-lər və onların təhlükəsizlik riskləri
59. Deploy strategiyaları: rolling, blue-green, canary, rollback
60. Action-ları commit SHA ilə pin etmək, Dependabot, pipeline debug, GitLab CI ilə müqayisə

## E. Terraform və AWS (61-80)

61. IaC konsepsiyası: deklarativ vs imperativ yanaşma
62. Cloud əsasları: region, availability zone, shared responsibility model
63. AWS hesab təhlükəsizliyi: Organizations, root hesab, MFA, billing alarm
64. IAM: user, group, role, policy, least privilege
65. VPC: subnet, route table, IGW, NAT, security group, NACL
66. EC2: AMI, instance tipləri, user data, SSM Session Manager
67. S3: bucket policy, şifrələmə, versioning, public access block
68. EBS, RDS, EFS-ə qısa baxış
69. Load balancer (ALB), Route 53, ACM sertifikatları
70. CloudTrail, CloudWatch, AWS Config, budgets
71. Terraform qurulumu, provider, `init`/`plan`/`apply`/`destroy`
72. HCL əsasları: resource, variable, output, locals
73. Data source-lar, `count`, `for_each`, expression-lar, dynamic block
74. State: `terraform.tfstate`, remote backend (S3), state locking
75. Terraform modulları yazmaq və istifadə etmək
76. Mühit strukturu: dev/stage/prod, workspaces və qovluq əsaslı ayrılma
77. Praktika: VPC + EC2 + security group-u tam Terraform ilə qurmaq
78. Terraform CI/CD: PR-də `plan`, approval ilə `apply`
79. Sensitive dəyişənlər, state faylının təhlükəsizliyi, secret-lərdən qaçmaq
80. `fmt`, `validate`, `tflint`, drift detection, `import`, Azure ekvivalentlərinə (Bicep/AzureRM) baxış

## F. Kubernetes, CKA səviyyəsi (81-100)

81. Kubernetes arxitekturası: control plane, etcd, kubelet, kube-proxy
82. Lokal klaster (kind/minikube), `kubectl`, kubeconfig, context
83. Pod və YAML manifest strukturu
84. ReplicaSet, Deployment, rolling update, rollback
85. Service tipləri: ClusterIP, NodePort, LoadBalancer
86. Ingress, Ingress Controller və Gateway API
87. ConfigMap və Secret
88. Volume-lar, PV, PVC, StorageClass
89. StatefulSet, DaemonSet, Job, CronJob
90. Resource requests/limits, QoS sinifləri, LimitRange, ResourceQuota
91. Liveness, readiness və startup probe-lar
92. Scheduling: nodeSelector, affinity, taints/tolerations
93. Namespace-lər, label və selector-lar
94. RBAC: Role, ClusterRole, ServiceAccount, binding-lər
95. NetworkPolicy, CoreDNS, CNI əsasları
96. SecurityContext və Pod Security Standards
97. Helm və Kustomize
98. Troubleshooting (`describe`, `logs`, `events`, `debug`), `kubeadm` ilə klaster qurmaq, upgrade, etcd backup/restore
99. EKS-i Terraform ilə qurmaq, GitHub Actions ilə deploy, Argo CD ilə GitOps-a giriş
100. **Kapstone layihə**: tətbiqi konteynerləşdir, Terraform ilə AWS-də EKS qur, GitHub Actions ilə deploy et, sonra CKA imtahanına hazırlıq (killer.sh simulyasiyası)

---

## Qeyd

CPTS təcrübən Linux icazələri, SSH və şəbəkə addımlarında səni sürətləndirəcək. Hər addım üçün mini-lab et və qeydlərini GitHub-da saxla, bu, sonradan portfolio kimi də işə yarayacaq.
