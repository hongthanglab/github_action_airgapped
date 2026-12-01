# `paypaycomvn/ci-workflows` — Central Reusable Workflows (Phase 1)

Repository trung tâm chứa các **Reusable Workflows** chuẩn hóa cho tổ chức `https://github.com/paypaycomvn`, chạy trên **Kubernetes Self-Hosted Runners (`self-hosted`)**.

## Kiến trúc

- **Central Reusable Workflows** (`.github/workflows/`): Tập trung toàn bộ logic build Java, build PHP và build/push Docker image tại một nơi duy nhất.
- **Minimal Caller Workflows** (`templates/`): Mỗi repository ứng dụng chỉ cần ~20 dòng YAML gọi `@v1`, không lặp lại logic CI.

## Cấu trúc thư mục

```text
.
├── .github/
│   ├── CODEOWNERS
│   └── workflows/
│       ├── ci-java.yml          # Java Build (Maven/Gradle) + Docker Build & Push
│       ├── ci-php.yml           # PHP Build (Composer + php -l) + Docker Build & Push
│       ├── ci-docker.yml        # Shared Docker Build & Push (GHCR / Harbor / ECR)
│       └── lint-workflows.yml   # Tự kiểm tra cú pháp workflow bằng actionlint
├── templates/
│   ├── caller-java-ci.yml       # Mẫu Caller cho repo Java
│   └── caller-php-ci.yml        # Mẫu Caller cho repo PHP
└── README.md
```

## Hướng dẫn tích hợp nhanh (Onboarding Repo mới)

### 1. Bật quyền truy cập Org (làm 1 lần)
Trong GitHub Org `paypaycomvn` -> **Settings -> Actions -> General -> Access**, bật cho phép các repository trong tổ chức truy cập workflows của `paypaycomvn/ci-workflows`.

### 2. Gắn tag phát hành trên `ci-workflows`
```bash
git tag -a v1.0.0 -m "Phase 1: Java & PHP build + Docker push"
git tag -f v1
git push origin main --tags
```

### 3. Copy Caller Workflow vào repo ứng dụng
- **Repo Java**: Copy `templates/caller-java-ci.yml` vào `.github/workflows/ci.yml` của repo ứng dụng.
- **Repo PHP**: Copy `templates/caller-php-ci.yml` vào `.github/workflows/ci.yml` của repo ứng dụng.

## Hành vi Docker Build & Push
- Trên **Pull Request**: Workflow chỉ chạy `docker build` để kiểm tra `Dockerfile` hợp lệ, **không push** lên Registry.
- Trên **Push vào `main` / `develop` / Tag**: Tự động build và push image lên `ghcr.io/<org>/<repo>` (hoặc custom `registry` nếu khai báo `REGISTRY_USERNAME` / `REGISTRY_PASSWORD`).

## Bảo mật & Vận hành trên K8s
- Tất cả third-party actions đều được pin theo **commit SHA**.
- Sử dụng **explicit `permissions`** tối thiểu (`contents: read`, `packages: write`) và **explicit `secrets`** (không dùng `secrets: inherit`).
- Đảm bảo K8s runner chạy chế độ **ephemeral** và **tắt** tự động chạy Fork PRs.

## Lộ trình Phase 2 (Sắp tới)
Khi mở rộng sang Phase 2, chỉ cần bổ sung job `test` và `security-scan` (Gitleaks, Trivy, Composer Audit) trực tiếp trong `ci-java.yml` / `ci-php.yml` và cập nhật tag `v1` — **toàn bộ Caller repos sẽ tự động thừa hưởng mà không cần sửa file**.
