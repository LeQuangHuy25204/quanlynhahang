# Hướng dẫn Backup, Khôi phục và Bảo vệ Dữ liệu (BBQ Huy Bảo)

## 1. Kiến trúc lưu trữ hiện tại
- **Production Database:** MySQL trên Railway (Project `noble-imagination`, kết nối tự động qua `MYSQLHOST`, `MYSQLPORT`, `MYSQLUSER`, `MYSQLPASSWORD`, `MYSQLDATABASE`).
- **Local / Development Database:** Cấu hình tách biệt hoàn toàn qua `backend/.env` (`DB_HOST=localhost`, `DB_NAME=quanlynhahang`), không trỏ vào Production.
- **Bảo mật kết nối:** File `.env` và thư mục `sql/backups/` đã được đưa vào `backend/.gitignore` để tuyệt đối không đẩy thông tin kết nối hoặc bản dump dữ liệu lên GitHub.

---

## 2. Cơ chế chống mất dữ liệu khi Deploy
1. Lệnh Pre-deploy `node sql/run_migration.js` chỉ nạp `quanlynhahang.sql` **duy nhất 1 lần** khi bảng `schema_migrations` chưa ghi nhận, không tự động `DROP` hay `RESET` dữ liệu.
2. Cờ `--force` trên `run_migration.js` bị **khóa mặc định trên môi trường `NODE_ENV=production`** (chỉ chạy khi truyền thêm `--allow-prod-force`).
3. Các cột mở rộng (như `area.MaxStaff`, `restaurant.MinStaffPerDay`...) được kiểm tra và bổ sung an toàn bằng `SHOW COLUMNS` + `ALTER TABLE ... ADD COLUMN` thay vì tạo lại bảng.

---

## 3. Cách Backup & Restore bằng tay

### Tạo bản sao lưu (Backup)
Chạy trong thư mục `backend/`:
```bash
npm run db:backup
```
File sao lưu có dạng `backend/sql/backups/backup_<db>_<YYYYMMDD_HHmmss>.sql` (đã loại trừ khỏi Git).

### Khôi phục từ bản sao lưu (Restore)
> **Cảnh báo:** Nên chạy `npm run db:backup` trước khi khôi phục để giữ bản dự phòng hiện tại.

```bash
npm run db:restore -- sql/backups/backup_quanlynhahang_20261216_145000.sql --confirm
```
*(Bắt buộc có cờ `--confirm` để tránh ghi đè nhầm.)*

---

## 4. Backup tự động trên Railway
Trong Dashboard Railway → Project `noble-imagination` → chọn service **`MySQL`** → tab **Backups**:
- Bật lịch **Daily / Weekly Volume Backup** để Railway tự tạo snapshot cho ổ đĩa `/var/lib/mysql` định kỳ.
- Khi chuyển GitHub Account hoặc tạo service App mới, **không tạo MySQL mới** nếu muốn giữ dữ liệu cũ — chỉ cần nối 5 biến tham chiếu (`MYSQLHOST`, `MYSQLPORT`, `MYSQLUSER`, `MYSQLPASSWORD`, `MYSQLDATABASE`) trỏ về service `MySQL` hiện có.
