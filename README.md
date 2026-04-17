# TÀI LIỆU HƯỚNG DẪN SỬ DỤNG PHẦN MỀM QUẢN LÝ SPA & BÁN HÀNG

Phần mềm được thiết kế tối ưu hệ sinh thái dành cho các cửa hàng Spa, Clinic và Salon. Tài liệu này sẽ hướng dẫn bạn các thao tác vận hành nghiệp vụ trên phần mềm.

---

## 1. Trung Tâm Điều Hành (Dashboard)
Màn hình đầu tiên sau khi đăng nhập là Dashboard - nơi giúp quản lý tổng quát toàn bộ tình hình kinh doanh trong nháy mắt.

- **Chỉ số Tóm tắt:** Theo dõi nhanh Doanh thu, Công nợ, Số lượng Hóa đơn, và Dòng tiền (Thu/Chi ròng).
- **Phân tích Doanh thu:** Cung cấp biểu đồ trực quan biến động doanh thu theo: Ngày, Tuần, Tháng.
- **Top Hàng hóa/Dịch vụ:** Hiển thị 10 mặt hàng hoặc dịch vụ bán chạy nhất kèm tag phân loại màu sắc (Xanh: Hàng hóa, Tím: Dịch vụ) để biết chủ lực kinh doanh hiện tại là gì.
- **Hiệu suất Nhân sự:** Xếp hạng doanh số do từng nhân viên tạo ra.
- **Cảnh báo Tồn kho:** Hệ thống sẽ liên tục quét các kho (Đặc biệt là Kho Tổng). Những vật tư có mức tồn chạm ngưỡng tối thiểu (min_stock) sẽ bị báo cờ đỏ lên bảng.
- **Bộ lọc đa năng (Cho Admin):** Nếu bạn là Admin, có thể tinh chỉnh góc nhìn toàn hệ thống thông qua Menu chọn riêng rẽ xem theo góc độ từng Chi Nhánh.

---

## 2. Quản Lý Bán Hàng Dịch Vụ - Thu Ngân Tại Quầy (POS)
> **Cách mở:** Bấm vào Màn hình Thu Ngân (Sales POS) từ Menu hoặc nhấn phím tắt Hóa Đơn Mới.

Quy trình lên đơn bán hàng được tự động hóa tại module này:
1. **Chọn Khách hàng:** Gõ Tên hoặc SĐT để tìm khách cũ. Nếu là khách chưa có hồ sơ, bạn có thể tạo nhanh hoặc để trống (Hệ thống tính là Khách Lẻ).
2. **Chọn Dịch Vụ / Hàng hóa:** 
   - Tab "Dịch vụ" liệt kê các loại thủ thuật Spa, Chăm sóc da (Không giới hạn Tồn kho - mua bao nhiêu cũng được).
   - Tab "Bán lẻ" sẽ bán các Vật lý, Mỹ phẩm về tay khách hàng (Bị kiểm soát Tồn Kho gắt gao - nếu Hết hàng sẽ chặn bổ sung).
   - *Lưu ý: Để tìm kiếm nhanh, hãy gõ từ khóa vào thanh Tìm kiếm (Hệ thống chống trôi giật nhờ tự động delay 400ms chờ gõ).*
3. **Thanh toán & Chiết khấu:**
   - Hệ thống tự động trừ % theo **Hạng Thành Viên** của khách hàng hiện tại (Đồng vàng, Bạch kim,...).
   - **Tích điểm hoặc Dùng điểm:** Quy đổi mặc định là 30 điểm = 100,000 Đồng.
   - **Dùng Ví trả trước:** Nếu khách có gói tài khoản trả trước, có thể chọn thanh toán bằng thẻ trả trước.
   - Khi có thối lại bằng tiền mặt, hệ thống tự động đo chênh lệch khoản nợ/thôi lại để cân đối tài khoản Thu Chi.
4. **In Chốt Khách:** Bấm nút HOÀN TẤT, máy sẽ hiện ra bản tóm tắt thu chi. Bấm "In Hóa Đơn" là máy in Bill nhiệt cắt giấy cho ra Hóa Đơn.

---

## 3. Lịch Sử Hóa Đơn (Sales Invoices)
Màn hình này để quản lý tình trạng các đơn hàng đã xuất. Đôi lúc thu ngân lên nhầm đơn, tính sai điểm, bạn hãy vào Menu: Quản lý Hóa Đơn Bán.

- **Xem lại:** Xem đầy đủ lượng điểm dư, tài khoản nợ, nhân viên làm kĩ thuật.
- **Hủy Hóa Đơn Khẩn Cấp:** Nếu ấn Hủy hóa đơn, hệ thống sẽ thực hiện luồng "Hồi Trạng Thái" 100% (Rollback):
  - Số lượng hàng hóa đã bán (Hàng bán lẻ, Không phải dịch vụ) sẽ được cộng lại về kho bằng 1 phiếu Nhập Trả (Sale Return).
  - Điểm của khách hàng bị trừ do quy đổi sẽ được back lại account. Tiền đã xài từ tài khoản Trả trước vào hóa đơn cũng được hoàn kim ngược lai.
  - Tổng Chi Tiêu khách hàng (Để lên hạng tự động) sẽ bị trừ.

---

## 4. Quản Lý Khách Hàng (Customer CRM)
Quản trị vòng đời khách hàng từ vãng lai sang thân thiết:
- **Tự động Thăng hạng (Cron Job):** Hệ thống có cơ chế kiểm duyệt chạy ngầm tự động mỗi ngày. Nếu Doanh số mua hàng tịnh tiến trong suốt 365 ngày vượt ngưỡng của thẻ Platinum hay VIP. Hồ sơ của họ sẽ tự động được gán quyền lợi VIP mà không cần ai nhúng tay vào.
- **Lọc Khách Lười:** Tính năng thiết lập tìm kiếm bằng lịch: Khách hàng nào có "Chi tiêu Tối thiểu 500k" rơi đoạn từ "năm ngoái" đến "Bây giờ" => Lập danh sách gửi tin nhắn.
- **Quản trị Tình Trạng Thẻ Điểm:** Tự chỉnh thủ công tăng giảm điểm để đền bù lỗi trải nghiệm. Bất kì thao tác nào đều bị lưu lại nhật ký Audit để chống trộm.

---

## 5. Quản Lý Kho Tiêu Hao & Vật Tư
Hệ thống quản lý vật tư vận hành: Kho Tổng và Kho Nội Bộ (Tại cửa hàng).

- Khi tạo danh mục Sản phẩm/Dịch vụ thiết yếu, hãy phân chia rạch ròi bằng trường **"Loại" (Product Type)**:
  - Nếu là Cấp `Dịch vụ` (Service): Hệ thống POS cho phép lên đơn không giới hạn.
  - Nếu là Đặc thù `Hàng Hóa` (Retail): Buộc phải còn ít nhất 1 Sản Phẩm ở kho.
  - Nếu là Hàng `Tiêu hao nội bộ` (Professional / Serum làm da): Hệ thống không bắt mua trên ứng dụng POS, nhưng khi xuất Kho để nhân viên lấy làm dịch vụ, nó sẽ khấu hao vào tiền Vốn Doanh Tuyến để cuối tháng trừ vào Lợi Nhuận Gộp của công ty.
  
---

## 6. Sơ đồ Phân Quyền (Roles & Users)

Bạn không cấp "từng quyền lắt nhắt" cho người dùng, hãy nhóm lên Role:
1. Bấm Quản lý Role: Tạo ví dụ Role "Kế Toán", tick check vào "Quản lý Khách Hàng", "Xem Tài Khoản Doanh Thu".
2. Hệ thống xác thực quyền này Caching RAM lưu tạm 60 giây và mã hóa chứng khoán bảo mật, sẽ tự văng lỗi nếu Nhân viên làm Da cố nhảy link đăng nhập xem Doanh Số của giám đốc.
3. Chỉ duy nhất `Admin` mới có thể lọc qua Chi Nhánh, Các chủ nhánh khác bị cô lập dữ liệu.

