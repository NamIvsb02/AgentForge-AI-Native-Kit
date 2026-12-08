---
status: draft
updated: 2026-12-08
---

# Triển khai

Nơi chạy từng phần của hệ thống, biến môi trường theo môi trường, và cách deploy. Nền tảng lấy theo `STACK.md`. Preset React + Express + Prisma dùng Vercel cho FE, Render cho BE, PostgreSQL trên Supabase.

<!--
Hướng dẫn điền:
- Chỉ ghi URL khi đã có thật. Chưa deploy thì để trống, không đoán tên miền.
- Không ghi giá trị bí mật vào đây. Chỉ ghi tên biến và nơi đặt nó.
- Sửa Docker, CI/CD, cấu hình deploy phải xin phép người dùng trước.
-->

## 1. Môi trường

| Môi trường | FE | BE | CSDL | URL | Deploy khi |
| --- | --- | --- | --- | --- | --- |
| Local | `npm run dev` | `npm run dev` | | `http://localhost:...` | Chạy tay |
| Production | | | | | |

<!-- Thêm dòng Preview hoặc Staging nếu dự án có. Vercel tự tạo bản preview cho mỗi PR khi đã nối repo. -->

## 2. Biến môi trường

| Biến | Dùng ở | Local | Production đặt ở |
| --- | --- | --- | --- |
| | | | |

<!-- Danh sách biến lấy từ .env.example. Cột cuối ghi nơi đặt, ví dụ Vercel Project Settings, Render Environment, GitHub Secrets. -->

## 3. Cách deploy

<!--
Ghi từng bước theo nền tảng đã chọn. Với preset:
- FE: nối repo vào Vercel, Root Directory là FE_<Tên>, đặt biến VITE_*.
- BE: tạo Web Service trên Render, Root Directory là BE_<Tên>, lệnh build có prisma generate, đặt biến môi trường.
- Migration production chạy tay theo docs/database/database-design.md, không tự chạy trong lệnh build.
-->

_Chưa có._

## 4. Hiện link trên GitHub

`.github/workflows/deployments.yml` gắn môi trường `Production` vào mục **Deployments** của repo sau mỗi lần push lên `main`.

- Đặt biến repo `PRODUCTION_URL` ở **Settings > Secrets and variables > Actions > Variables**. Chưa đặt thì workflow bỏ qua.
- Chỉ cần secret `RENDER_DEPLOY_HOOK` khi đã tắt tự động deploy trên Render và muốn GitHub kích hoạt deploy.

## 5. Sau khi deploy

- Mở URL production, đi qua luồng chính bằng `playwright-cli`.
- Kiểm tra log BE không có lỗi khi khởi động.

## Chưa chốt

_Chưa có._
