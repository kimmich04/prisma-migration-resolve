# README - 2 hướng xử lý Prisma broken migration history

## Bối cảnh

Tham khảo chính thức của Prisma về chủ đề này: [Baselining](https://www.prisma.io/docs/orm/prisma-migrate/workflows/baselining), [Migration histories](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate/migration-histories), [Troubleshooting Prisma Migrate](https://www.prisma.io/docs/orm/prisma-migrate/workflows/troubleshooting).

Khi Prisma báo các lỗi như:
- migration history conflict
- migration was modified after it was applied
- drift detected
- một migration cũ replay trên shadow database bị lỗi

thì nguyên nhân thường là **thư mục migration trong source** và **trạng thái migration trong database (`_prisma_migrations`)** không còn khớp nhau.

Tài liệu này mô tả 2 hướng xử lý chính:
1. **Xóa thẳng migration trong source và dọn log trong DB**
2. **Tạo baseline mới (`0_init`)**

---

## Hướng 1 - Xóa thẳng migration trong source và log trong DB

### Ý tưởng
Loại bỏ migration bị hỏng ra khỏi history hiện tại:
- xóa folder migration trong `prisma/.../migrations`
- nếu migration đó đã có record trong DB thì xóa record tương ứng trong bảng `_prisma_migrations`
- sau đó tiếp tục từ history còn lại

### Khi nào có thể dùng
Phù hợp hơn cho:
- **local/dev**
- migration lỗi **chưa apply trên target DB**
- hoặc team đã xác định rõ migration đó là lịch sử sai và chấp nhận dọn tay

### Quy trình tổng quát
1. Xác định **migration hỏng sớm nhất**
2. Kiểm tra migration nào **phụ thuộc** vào migration đó
3. Nếu migration lỗi **chưa có record** trong `_prisma_migrations` của target DB:
   - chỉ cần xóa trong source
4. Nếu migration lỗi **đã có record** trong `_prisma_migrations`:
   - phải xóa record trong DB
   - và phải chắc chắn schema DB thực tế vẫn khớp với history còn lại
5. Chạy lại `prisma migrate status` rồi `prisma migrate dev` hoặc `prisma migrate deploy` tùy môi trường

### Rủi ro
Đây là hướng **rủi ro hơn**.

#### 1. Dễ làm lệch history giữa các môi trường
Ví dụ:
- local đã xóa migration
- shared dev chưa xóa
- prod vẫn còn migration cũ

Khi đó mỗi môi trường sẽ có một lịch sử khác nhau.

#### 2. Dễ gây drift
Nếu migration đã từng tạo bảng/cột/index trong DB, mà chỉ xóa file và xóa log nhưng **không dọn schema thực tế**, Prisma sẽ thấy DB không còn khớp với history.

#### 3. Nguy hiểm trên shared/prod
Nếu migration đã từng apply ở shared dev hoặc prod, việc xóa file cũ khỏi source có thể làm các môi trường sau này khó deploy, khó audit, khó rollback.

#### 4. Dễ phá các migration phụ thuộc
Nếu migration B dùng object được tạo bởi migration A, mà xóa A nhưng vẫn giữ B, thì B sẽ fail khi replay.

### Docs cho hướng 1
- Prisma ghi rõ **`migrations` folder là source of truth** cho migration history, và `_prisma_migrations` được dùng để kiểm tra migration nào đã chạy, migration nào bị xóa, migration nào bị sửa: [About migration histories](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate/migration-histories)
- Prisma có hẳn phần **Troubleshooting Prisma Migrate** cho các case migration history conflict, drift, modified migration, và nhấn mạnh phải xử lý root cause thay vì chỉ bỏ qua trạng thái lệch: [Troubleshooting Prisma Migrate](https://www.prisma.io/docs/orm/prisma-migrate/workflows/troubleshooting)
- Prisma giải thích `migrate dev` dùng **shadow database** để replay migration history và phát hiện drift/history conflict; vì vậy nếu xóa migration trong source nhưng schema thật không khớp, lỗi vẫn có thể quay lại: [About the shadow database](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate/shadow-database)
- Prisma CLI docs cho `migrate status` và `migrate deploy` giúp kiểm tra migration nào đã apply, migration nào pending trước khi quyết định dọn tay history: [migrate status](https://www.prisma.io/docs/cli/migrate/status), [migrate deploy](https://www.prisma.io/docs/cli/migrate/deploy)

### Kết luận cho hướng 1
- **Nhanh**
- Có thể cứu local/dev trong một số case
- Nhưng **không phải hướng an toàn dài hạn**
- Cần cực kỳ cẩn thận nếu migration đã từng apply ở shared dev hoặc prod

---

## Hướng 2 - Tạo baseline mới (`0_init`)

### Ý tưởng
Thay vì cố vá history cũ, tạo một **mốc lịch sử mới** đại diện cho trạng thái schema hiện tại.

`0_init` được xem như:
- điểm bắt đầu mới của migration history
- mô tả trạng thái schema hiện tại
- nền để các migration sau tiếp tục phát triển

### Vì sao baseline không chạy lại SQL và không làm mất data
Điểm quan trọng nhất:
- `0_init` **không bắt buộc phải chạy SQL trên DB đã có sẵn dữ liệu**
- thay vào đó, dùng `prisma migrate resolve --applied 0_init`
- lệnh này chỉ **đánh dấu** `0_init` là đã apply trong `_prisma_migrations`
- vì chỉ đánh dấu nên Prisma **không chạy lại** SQL tạo bảng/cột/index của `0_init`
- vì không chạy lại SQL nên **không tạo lại bảng đã có** và **không làm mất data hiện có**

Nói ngắn gọn:
- `resolve --applied` = ghi log vào `_prisma_migrations`
- **không phải** execute file `migration.sql`

### Baseline mới được tạo ra dựa trên cái gì
Trong flow bạn đã làm, baseline mới được tạo bằng lệnh:

```bash
npx prisma migrate diff --from-empty --to-schema-datamodel .\prisma\sc_processing\schema.prisma --script --output .\prisma\sc_processing\migrations\0_init\migration.sql
```

Nghĩa là:
- Prisma sinh ra file SQL từ **schema hiện tại trong `schema.prisma`**
- không phải đọc trực tiếp từ DB để tạo file SQL
- vì vậy điều kiện quan trọng là: **`schema.prisma` phải phản ánh đúng trạng thái schema mà team muốn lấy làm mốc chuẩn mới**

Nếu `schema.prisma` lệch DB thật, baseline tạo ra cũng sẽ lệch.

### Docs cho hướng 2
- Prisma định nghĩa **baselining** là khởi tạo lại migration history cho một database đã tồn tại và có dữ liệu cần giữ lại; mục đích là để Prisma **assume** một hoặc nhiều migration đã được apply sẵn: [Baselining a database](https://www.prisma.io/docs/orm/prisma-migrate/workflows/baselining)
- Prisma docs về `migrate resolve` ghi rõ lệnh này dùng để **mark migration là already applied hoặc rolled back** trong database đích; đó là cơ chế chính khiến `0_init` được ghi log mà không phải chạy lại SQL trên DB đã có sẵn bảng: [prisma migrate resolve](https://www.prisma.io/docs/cli/migrate/resolve)
- Prisma docs về thêm Prisma Migrate vào PostgreSQL project hiện có cũng mô tả flow tạo baseline migration rồi mark là applied cho database hiện hữu: [Add Prisma ORM to an existing PostgreSQL project](https://www.prisma.io/docs/prisma-orm/add-to-existing-project/postgresql)
- Prisma docs về deploy nói rõ production/staging dùng `migrate deploy` để apply **pending migrations**; vì vậy nếu `0_init` đã được mark applied trước, nó sẽ không còn là pending migration trên DB đó nữa: [Deploying database changes with Prisma Migrate](https://www.prisma.io/docs/orm/prisma-client/deployment/deploy-database-changes-with-prisma-migrate), [prisma migrate deploy](https://www.prisma.io/docs/cli/migrate/deploy)

---

## Các bước baseline mới đã làm

### 1) Backup thư mục migration cũ
```powershell
Rename-Item -Path .\prisma\sc_processing\migrations -NewName migrations_backup
```

### 2) Tạo lại thư mục migration mới
```powershell
New-Item -ItemType Directory -Force -Path .\prisma\sc_processing\migrations\0_init
```

### 3) Sinh file baseline SQL từ schema hiện tại
```powershell
npx prisma migrate diff --from-empty --to-schema-datamodel .\prisma\sc_processing\schema.prisma --script --output .\prisma\sc_processing\migrations\0_init\migration.sql
```

### 4) Đánh dấu baseline là đã apply
```powershell
npx prisma migrate resolve --applied 0_init --schema=./prisma/sc_processing/schema.prisma
```

### Ý nghĩa của chuỗi bước này
- Toàn bộ history cũ được đưa sang `migrations_backup`
- History mới bắt đầu từ `0_init`
- `0_init` mô tả schema hiện tại theo `schema.prisma`
- `resolve --applied` ghi nhận rằng DB này **được coi như đã ở trạng thái của `0_init` rồi**
- từ đó về sau Prisma sẽ chỉ chạy các migration mới phía sau

---

## So sánh 2 hướng

| Tiêu chí | Xóa migration + xóa log | Tạo baseline mới |
|---|---|---|
| Tốc độ xử lý ngắn hạn | Nhanh | Trung bình |
| Độ an toàn | Thấp hơn | Cao hơn |
| Rủi ro lệch history giữa môi trường | Cao | Thấp hơn |
| Phù hợp local/dev | Có thể | Rất phù hợp |
| Phù hợp shared dev | Cần rất cẩn thận | Phù hợp hơn nếu làm có kiểm soát |
| Phù hợp prod | Rủi ro cao nếu làm trực tiếp | An toàn hơn khi rollout đúng quy trình |
| Khả năng giải quyết broken history hàng loạt | Kém | Tốt hơn |
| Dễ audit / maintain về sau | Kém hơn | Tốt hơn |

---

## Đánh giá an toàn cho dev và prod

### Với local dev
- Nếu chỉ đang cứu một nhánh local và migration lỗi **chưa từng apply** trên DB đó, hướng xóa migration trong source có thể chấp nhận được
- Nhưng nếu broken history đã kéo dài nhiều migration, baseline mới thường sạch hơn

### Với shared dev
- Không nên xóa bừa migration đã từng được các thành viên khác dùng
- Baseline mới có kế hoạch rõ ràng sẽ an toàn hơn

### Với production
- Không nên xem hướng xóa migration cũ trong source là giải pháp chuẩn
- Nếu prod đã có data và history cũ lộn xộn, baseline mới thường là hướng đáng tin cậy hơn
- Trên prod, chỉ nên để Prisma chạy các migration mới thật sự cần apply

### Docs cho phần đánh giá an toàn
- Prisma tách workflow **development** và **production** khá rõ; `migrate dev` được thiết kế cho môi trường phát triển, còn production/staging dùng `migrate deploy`: [Development and production](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production), [prisma migrate deploy](https://www.prisma.io/docs/cli/migrate/deploy)
- Prisma mô tả baselining là hướng dành cho database đã tồn tại sẵn và không thể reset, đặc biệt phù hợp khi cần giữ dữ liệu quan trọng như production: [Baselining a database](https://www.prisma.io/docs/orm/prisma-migrate/workflows/baselining)
- Prisma nói việc patch tay hoặc làm schema/history lệch nhau sẽ gây drift và cần reconcile migration history đúng cách: [Patching & hotfixing](https://www.prisma.io/docs/orm/prisma-migrate/workflows/patching-and-hotfixing), [Troubleshooting Prisma Migrate](https://www.prisma.io/docs/orm/prisma-migrate/workflows/troubleshooting)

---

## Kết luận cuối cùng

### Hướng 1 - Xóa migration + xóa log
Chỉ nên xem là:
- một cách xử lý tình huống
- phù hợp hơn cho local/dev
- dùng khi hiểu rất rõ migration nào đã apply, migration nào chưa, và dependency giữa chúng

**Rủi ro có thật**:
- lệch history giữa local / shared dev / prod
- sinh drift
- làm vỡ các migration phụ thuộc
- khó maintain về sau

### Hướng 2 - Baseline mới
Đây là hướng:
- có cấu trúc hơn
- an toàn hơn về dài hạn
- dễ giải thích với team hơn
- phù hợp hơn khi cần đồng bộ lại cả dev và prod

### Khuyến nghị
Nếu mục tiêu là **ổn định lại migration history cho cả dev và prod**, thì:
- **Baseline mới an toàn hơn**
- Hướng xóa migration chỉ nên dùng cho case nhỏ, cục bộ, và có kiểm soát

---

## Gợi ý thực hành

### Nếu chỉ fix local nhanh
- xác định migration lỗi đầu tiên
- xác định migration phụ thuộc
- chỉ xóa những migration chưa apply trên DB đó
- tránh động vào migration đã apply ở shared/prod

### Nếu muốn chốt một lịch sử mới ổn định cho team
- backup history cũ
- tạo `0_init`
- review kỹ `schema.prisma`
- `resolve --applied 0_init` trên từng DB cần baseline
- từ đó chỉ phát sinh migration mới trên history mới

---

## Ghi chú quan trọng
- `prisma migrate dev` dùng shadow database để replay migration history và phát hiện drift/history conflict
- `prisma migrate deploy` dùng để apply các migration pending ở môi trường non-development
- `resolve --applied` chỉ đánh dấu migration là đã apply, **không chạy SQL của migration đó**
- Nếu baseline trên một DB có sẵn data, cần đảm bảo `schema.prisma` thật sự phản ánh đúng trạng thái mong muốn

---

## Tài liệu tham khảo
- [Prisma Docs - Baselining a database](https://www.prisma.io/docs/orm/prisma-migrate/workflows/baselining)
- [Prisma Docs - prisma migrate resolve](https://www.prisma.io/docs/cli/migrate/resolve)
- [Prisma Docs - About migration histories](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate/migration-histories)
- [Prisma Docs - prisma migrate deploy](https://www.prisma.io/docs/cli/migrate/deploy)
- [Prisma Docs - Deploying database changes with Prisma Migrate](https://www.prisma.io/docs/orm/prisma-client/deployment/deploy-database-changes-with-prisma-migrate)
- [Prisma Docs - Troubleshooting Prisma Migrate](https://www.prisma.io/docs/orm/prisma-migrate/workflows/troubleshooting)
- [Prisma Docs - Shadow database](https://www.prisma.io/docs/orm/prisma-migrate/understanding-prisma-migrate/shadow-database)
- [Prisma Docs - Check migration status](https://www.prisma.io/docs/cli/migrate/status)
- [Prisma Docs - Development and production](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production)
- [Prisma Docs - Patching & hotfixing](https://www.prisma.io/docs/orm/prisma-migrate/workflows/patching-and-hotfixing)
- [Prisma Docs - Add Prisma ORM to an existing PostgreSQL project](https://www.prisma.io/docs/prisma-orm/add-to-existing-project/postgresql)
