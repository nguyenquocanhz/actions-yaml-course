# Giáo trình: YAML GitHub Actions — Từ A → Z (6 buổi)

**Mục tiêu chung:** Đọc/viết YAML đúng chuẩn trong GitHub Actions, thiết kế workflow CI/CD an toàn và tái sử dụng cho nhiều repo.

## Buổi 1 — YAML & Anatomy của Workflow
- YAML cơ bản: mapping, sequence, scalar, indent 2 spaces.
- Cấu trúc tối thiểu: `name`, `on`, `jobs`, `runs-on`, `steps`.
- Action types: composite / JS / Docker.

## Buổi 2 — Triggers, Expressions, Conditionals
- `on`: push, pull_request, workflow_dispatch, schedule (cron).
- Context: `github`, `env`, `secrets`, `vars`, `runner`, `steps`.
- Biểu thức `${{ ... }}`, `if:` ở job/step.

## Buổi 3 — Bảo mật & Quyền hạn
- `permissions` ở workflow/job; least-privilege.
- Secrets vs Vars; Environments & protection rules.

## Buổi 4 — Artifacts & Cache & Build
- Artifact vs Cache; `upload-pages-artifact`.
- Cache npm; build Node (Vite/Next) vs static site.

## Buổi 5 — Matrix, Needs, Concurrency
- `strategy.matrix`, `needs`, `concurrency`.
- Split build → deploy.

## Buổi 6 — Reusable Workflows
- `workflow_call` và caller.
