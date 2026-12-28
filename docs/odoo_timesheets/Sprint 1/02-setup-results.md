# Môi trường và kết quả chạy

# Cấu hình đã sử dụng

| Thành phần | Kết quả xác minh |
|---|---|
| Máy chủ ứng dụng | Odoo Community 19.0-20261203 trên Docker Desktop |
| Database | PostgreSQL 15.20 · |
| Địa chỉ cục bộ | http://localhost:8069/odoo/timesheets |
| Add-on | erp_timesheets_student · 19.0.1.0.0 · installed |
| Phụ thuộc trực tiếp | base, hr_timesheet, project. Module hr cũng đã được cài. |

Add-on khởi tạo giữ giao diện gốc và bổ sung bộ kiểm thử. Chưa thêm quyền rộng, trường nghiệp vụ hay menu mới. Trên database này, account và sale_timesheet chưa cài. 

---

## 1. Minh chứng trên Odoo

![My Timesheets](screenshots/my_timesheets.png)

**Hình 1 · My Timesheets.**

![Apps](screenshots/APP.png)

**Hình 2 · Apps.** Bỏ bộ lọc Apps rồi tìm ERP Timesheets Student.

---

## 2. Tài khoản demo thử nghiệm (trên DB `odoo_lab`)

| Vai trò | Login | Quyền dự kiến kiểm thử |
|---|---|---|
| Quản trị viên (Admin) | `admin` | Cài đặt/nâng cấp module, thiết lập nhóm quyền |
| Nhân viên thử nghiệm | `demo_employee` *(tạo qua Settings → Users / test fixture)* | Ghi giờ công, chạy timer, gửi duyệt |
| Quản lý dự án | `demo_pm` *(tạo qua Settings → Users / test fixture)* | Duyệt / từ chối giờ thuộc dự án phụ trách |
| Người tổng hợp | `demo_billing` *(tạo qua Settings → Users / test fixture)* | Xem báo cáo, bàn giao giờ tính phí |

*(Lưu ý: Không sử dụng tài khoản cổng 8080 của ứng dụng ERP.Core gốc; các bài test tự động sử dụng `new_test_user` cô lập trên transaction).*

---

## 3. Quy trình tạo Fork & chạy Test

1. **Tạo fork & nhánh làm việc (thành viên):**
   - Bấm **Fork** repo gốc trên GitHub về tài khoản cá nhân, sau đó clone fork về máy và tạo nhánh theo mã task (ví dụ: `feat/t08-timesheet-overlap`).
   - Sau khi hoàn tất, tạo Pull Request từ fork vào nhánh `main` của repo gốc; **chỉ Leader** thực hiện merge/tag.
2. **Cập nhật & cài module `erp_timesheets_student` trên Docker:**
   ```powershell
   docker compose exec web odoo -c /etc/odoo/odoo.conf -d odoo_lab -u erp_timesheets_student --stop-after-init
   ```
3. **Chạy bộ kiểm thử tự động (Unit/Integration Tests):**
   ```powershell
   docker compose exec web odoo -c /etc/odoo/odoo.conf -d odoo_lab --test-tags /erp_timesheets_student --stop-after-init
   ```



