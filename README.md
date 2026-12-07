# 👗 Fashion Shop — Backend

Backend API cho hệ thống thương mại điện tử thời trang **Fashion Shop**, xây dựng bằng **NestJS** (TypeScript, ESM) và **PostgreSQL**. Frontend đi kèm được phát triển bằng **Next.js**.

![NestJS](https://img.shields.io/badge/NestJS-12-E0234E?logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?logo=postgresql&logoColor=white)
![Vitest](https://img.shields.io/badge/tests-Vitest-6E9F18?logo=vitest&logoColor=white)

> **Trạng thái:** đang phát triển — hiện đã khởi tạo bộ khung NestJS; các module nghiệp vụ bên dưới là thiết kế mục tiêu và sẽ được triển khai dần.

## Mục lục

- [Kiến trúc & Module](#kiến-trúc--module)
- [Mô hình dữ liệu](#mô-hình-dữ-liệu)
- [Công nghệ](#công-nghệ)
- [Bắt đầu nhanh](#bắt-đầu-nhanh)
- [Scripts](#scripts)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Kiểm thử](#kiểm-thử)
- [Quy ước đóng góp](#quy-ước-đóng-góp)

## Kiến trúc & Module

Hệ thống được chia thành **6 module nghiệp vụ** độc lập. Các module giao tiếp với nhau bất đồng bộ thông qua mô hình **Transactional Outbox** (`OutboxEvent`) và đảm bảo xử lý **idempotent** (`ProcessedEvent`).

| Module | Trách nhiệm | Thực thể chính |
| --- | --- | --- |
| **Identity** | Người dùng, phân quyền, xác thực | `User`, `Role`, `Permission`, `UserAddress`, `RefreshToken`, `AuditLog` |
| **Catalog** | Danh mục & sản phẩm | `Category`, `Attribute`, `AttributeValue`, `CategoryAttribute`, `Collection`, `Product`, `ProductVariant`, `VariantOption`, `ProductImage`, `ProductSpecification`, `WishlistItem` |
| **Inventory** | Tồn kho, nhà cung cấp, nhập kho | `InventoryItem`, `Supplier`, `StockReceipt`, `StockReceiptItem`, `StockReservation`, `StockMovement` |
| **Order** | Giỏ hàng, đơn hàng, đổi trả | `Cart`, `CartItem`, `Order`, `OrderItem`, `OrderStatusHistory`, `ReturnRequest`, `ReturnItem`, `ReturnStatusHistory` |
| **Shipping** | Vận chuyển & theo dõi | `ShippingCarrier`, `Shipment`, `TrackingLog` |
| **Finance** | Thanh toán, hoàn tiền, đối soát COD, doanh thu | `PaymentTransaction`, `RefundTransaction`, `CodReconciliation`, `CodReconciliationItem`, `RevenueRecord` |

Mỗi module đều sở hữu cặp bảng `OutboxEvent` và `ProcessedEvent` riêng để phát/nhận sự kiện tin cậy giữa các module.

## Mô hình dữ liệu

- 📐 ERD (mô hình khái niệm): <https://dbdiagram.io/d/fashion-shop-erd-6ad81e40f65bbc60f6e776a2>
- 🗄️ Ánh xạ sang PostgreSQL: <https://dbdiagram.io/d/fashion-shop-db-68592d0bf039ec6d367282ac>

## Công nghệ

- **Framework:** [NestJS](https://nestjs.com) 12 (ESM) trên Express
- **Ngôn ngữ:** TypeScript
- **Cơ sở dữ liệu:** PostgreSQL
- **Quan sát hệ thống:** NestJS Observe (traces, errors, logs, metrics)
- **Kiểm thử:** Vitest + Supertest
- **Chất lượng mã:** oxlint, Prettier

## Bắt đầu nhanh

### Yêu cầu

- Node.js ≥ 20 (khuyến nghị bản LTS mới nhất)
- npm
- PostgreSQL (khi triển khai tầng dữ liệu)

### Cài đặt & chạy

```bash
git clone https://github.com/MaiAnhKhoi/fashion-shop-be.git
cd fashion-shop-be
npm install
npm run start:dev
```

API mặc định lắng nghe tại `http://localhost:3000` (đổi bằng biến môi trường `PORT`).

### Biến môi trường

Tạo file `.env` ở thư mục gốc (file này đã được `.gitignore`, **không commit**):

```env
PORT=3000

# NestJS Observe (tuỳ chọn) — tạo bằng: npx @nestjs/observe link
OBSERVE_APP_KEY=
OBSERVE_APP_SECRET=
```

Khi `OBSERVE_APP_KEY` chưa được đặt, ứng dụng không gửi telemetry.

## Scripts

| Lệnh | Mô tả |
| --- | --- |
| `npm run start:dev` | Chạy chế độ watch (phát triển) |
| `npm run start:debug` | Chạy chế độ debug + watch |
| `npm run build` | Build ra thư mục `dist/` |
| `npm run start:prod` | Chạy bản build production |
| `npm run lint` | Kiểm tra mã bằng oxlint |
| `npm run format` | Định dạng mã bằng Prettier |
| `npm test` | Chạy unit test |
| `npm run test:watch` | Unit test ở chế độ watch |
| `npm run test:cov` | Unit test kèm coverage |
| `npm run test:e2e` | Chạy e2e test |

## Cấu trúc thư mục

```text
fashion-shop-be/
├── src/
│   ├── main.ts            # Điểm khởi chạy ứng dụng
│   ├── app.module.ts      # Root module
│   └── ...                # Các module nghiệp vụ (identity, catalog, ...)
├── test/                  # e2e tests
├── vitest.config.ts
├── vitest.config.e2e.ts
└── nest-cli.json
```

Khi triển khai, mỗi module nghiệp vụ nằm trong `src/<module>/` với controller, service, entity và test đặt cạnh mã nguồn (`*.spec.ts`).

## Kiểm thử

```bash
npm test          # unit test
npm run test:e2e  # end-to-end
```

Unit test đặt cạnh mã nguồn (`*.spec.ts`); mỗi thay đổi hành vi nên đi kèm test tập trung thay vì các bộ e2e rộng.

## Quy ước đóng góp

1. Tạo nhánh từ `main`: `feat/<tên>` hoặc `fix/<tên>`.
2. Commit theo [Conventional Commits](https://www.conventionalcommits.org) (`feat:`, `fix:`, `docs:`, `refactor:`, `test:` …).
3. Chạy `npm run lint` và `npm test` trước khi mở Pull Request.

## Giấy phép

Dự án riêng tư, chưa công bố giấy phép (`UNLICENSED`).
