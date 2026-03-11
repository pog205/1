# VFi Meet My Client

## Giới thiệu
VFi Meet My Client là hệ thống quản lý và tổ chức phòng họp, lớp học, cộng tác tài liệu trực tuyến dành cho doanh nghiệp và tổ chức giáo dục. Ứng dụng được phát triển với React, TypeScript, Redux, hỗ trợ nhiều tính năng mạnh mẽ như chia sẻ tài liệu, bảng trắng, lịch biểu, phân quyền, và tích hợp nhiều dịch vụ hiện đại.

## Tính năng chính
- Quản lý phòng họp, lớp học trực tuyến
- Chia sẻ, chỉnh sửa tài liệu realtime
- Bảng trắng (Whiteboard) tương tác
- Lịch biểu, quản lý sự kiện
- Phân quyền người dùng, quản lý tenant
- Tích hợp chat, video call, thông báo
- Hỗ trợ đa ngôn ngữ (i18n)
- Tích hợp các dịch vụ bên ngoài (SignalR, Syncfusion, v.v.)

## Cấu trúc thư mục chính
- `src/` - Mã nguồn chính của ứng dụng
  - `@core/` - Thành phần cốt lõi, layout, assets
  - `@fake-db/` - Dữ liệu giả lập cho phát triển
  - `@types/` - Định nghĩa TypeScript mở rộng
  - `components/` - Các component dùng chung
  - `configs/` - Cấu hình ứng dụng, theme, i18n
  - `contexts/` - React context cho state toàn cục
  - `domain/` - Định nghĩa domain, models, enums
  - `features/` - Các module chức năng (document, whiteboard, schedule...)
  - `hooks/` - Custom hooks
  - `infra/` - Tầng giao tiếp API, services
  - `layouts/` - Các layout chính
  - `redux/` - State management với Redux
  - `router/` - Định tuyến ứng dụng
  - `shared/`, `utils/`, `views/` - Tiện ích, giao diện, trang
- `public/` - Tài nguyên tĩnh, index.html
- `build/` - Thư mục build production
- `plans/` - Tài liệu kế hoạch, báo cáo phát triển
- `certs/` - Chứng chỉ SSL (nếu dùng HTTPS)

## Cài đặt
1. Clone repository:
   ```bash
   git clone <repo-url>
   cd vfi-meet-my-client
   ```
2. Cài đặt dependencies:
   ```bash
   npm install
   # hoặc
   yarn install
   ```

## Chạy ứng dụng (Development)
```bash
npm run dev
# hoặc
npm start
```

## Build production
```bash
npm run build
```
Kết quả sẽ nằm trong thư mục `build/`.

## Test & Lint
```bash
npm test        # Chạy unit test
npm run lint    # Kiểm tra lint
npm run lint:fix # Sửa lỗi lint tự động
```

## Chạy bằng Docker
```bash
docker build -t vfi-meet-my-client .
docker run -p 3000:3000 vfi-meet-my-client
```

## Cấu hình môi trường
- Các file `.env`, `.env.development`, `.env.production` dùng để cấu hình biến môi trường.
- Tham khảo thêm trong `configs/appsettings.*`.

## Đóng góp & Liên hệ
- Đóng góp: Vui lòng tạo pull request hoặc issue.
- Liên hệ: team@vfisoft.com

---
© 2026 VFiSoft. All rights reserved.

