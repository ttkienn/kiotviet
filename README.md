# TÀI LIỆU HƯỚNG DẪN SỬ DỤNG PHẦN MỀM QUẢN LÝ SPA & SALON
*(Bản dành cho người sử dụng: Giao diện trực quan, không dùng từ ngữ chuyên môn máy tính)*

Chào mừng bạn đến với ứng dụng Quản lý Spa. Tài liệu này sẽ hướng dẫn bạn các nghiệp vụ hằng ngày một cách chi tiết và dễ hiểu nhất.

---

## 🌻 1. DÀNH CHO LỄ TÂN / THU NGÂN

### A. Làm thế nào để bán hàng/dịch vụ cho khách?
1. Từ cột menu bên trái, nhấn vào **Giao dịch (POS)**.
2. Ở phần thông tin Khách hàng (bên trái): 
   - Nhập Tên hoặc Số điện thoại để tìm khách cũ.
   - Nếu là khách vãng lai, lười đọc số điện thoại thì bạn cứ **để trống**.
3. Ở khung giữa màn hình, tìm và nhấn vào **Sản phẩm / Dịch vụ** mà khách muốn làm. 
   - Có thể dùng thanh tìm kiếm hoặc bấm qua lại giữa 2 thẻ "Bán lẻ" (bán mỹ phẩm mang về) hay "Dịch vụ" (làm mặt, gội đầu,...).
   - Sản phẩm được chọn sẽ tự động nhảy vào hóa đơn tạm tính ở góc phải.
4. **Thanh toán:**
   - Hệ thống tự động giảm giá luôn nếu khách hàng này đang có thẻ VIP / Khách quen.
   - Nếu khách muốn đổi điểm tích lũy lấy tiền mặt, bạn nhập số điểm vào ô giảm giá (Hệ thống mặc định quy tụ điểm 30 điểm = 100k).
   - Nhập "Tiền khách đưa", hệ thống sẽ tự tính số tiền cần thối lại.
5. Kiểm tra hóa đơn, sau đó bấm nút màu xanh **HOÀN TẤT BÁN HÀNG**. 
6. Một cửa sổ hiện lên, nhấn nút **In Hóa Đơn** để in bill giao cho khách.

### B. Nếu tính nhầm, làm sao để hủy hóa đơn?
1. Từ cột menu, nhấn vào **Hóa đơn Bán hàng** (Sales Invoices).
2. Danh sách tất cả hóa đơn hiện ra, tìm tới hóa đơn bị lập sai. (Có thể gõ mã đơn vào ô tìm kiếm).
3. Bấm vào chữ **Hủy** (biểu tượng cấm) ở cuối hàng để xóa hóa đơn đỏ.
4. Chọn OK. Ngay lập tức phần mềm sẽ tự "sát trùng" các số liệu:
   - Tuýp mỹ phẩm hoặc các lọ hóa chất lỡ trừ kho sẽ được trả lại vào kho cũ.
   - Tiền nợ của vị khách lúc nhảy số sai sẽ mất đi.
   - Điểm đánh mất sẽ được trả về nguyên trạng.

---

## 🏢 2. DÀNH CHO QUẢN LÝ / CHỦ SPA

### A. Xem báo cáo kinh doanh tổng cục
1. Đăng nhập vào phần mềm. Màn hình đầu tiên hiện ra luôn là **Trung tâm Điều hành (Dashboard)**.
2. Để xem tình hình, bấm vào thanh **Thời gian** góc phải trên cùng (Ví dụ: Tuần này, Tháng này,...).
3. Các thông số tiền bạc sẽ nhảy lên lập tức:
   - **Doanh thu bán hàng:** Tổng số tiền kiếm được hiện tại.
   - **Công nợ phải thu:** Số tiền mà khách hàng đang nợ mình chưa trả.
4. Kéo màn hình nhẹ xuống dưới, bạn sẽ thấy cột thống kê **Nhân viên xuất sắc nhất** và **Dịch vụ được đặt nhiều nhất** để biết bên mình thế mạnh làm cái gì nhất.
*Mẹo: Nếu bạn mở nhiều chi nhánh, bấm vào cái thanh chọn chi nhánh ở góc trên để soi cụ thể chỉ 1 Spa ở quận của bạn mong muốn.*

### B. Quản lý rủi ro Hết hàng trong kho
Hệ thống phân biệt rạch ròi 2 loại mặt hàng lúc bạn kinh doanh:
- Nhóm "**Dịch vụ**": Bạn tha hồ bán tới vô tận, hệ thống không đòi trừ chai lọ nào.
- Nhóm "**Hàng hóa**": (ví dụ Sữa rửa mặt trị mụn, Serum), Hệ thống buộc phải trừ kho lúc bán. Nếu trong kho đã bằng 0, lễ tân không thể nào bán khống được!

> 🚨 Cảnh báo thông minh: Khi số lượng một chiếc Sữa rửa mặt trong kho vơi đi sắp cạn. Trên màn hình trang chủ của Chủ Spa sẽ hiện Cờ Đỏ thông báo "Cảnh báo Vật Tư" để bạn nhấc máy lên gọi mối đặt thêm hàng.

### C. Khách hàng thân thiết lên VIP bằng cách nào?
- Bạn không cần đau đầu kiểm tra hóa đơn tính nhẩm. **Phần mềm sẽ tự hoạt động ban đêm!** 
- Khi 12h đêm trôi qua, nếu ngày hôm nay khách A lỡ tiêu đủ mốc 50 triệu và trở thành kim cương, phần mềm sẽ tự đưa thẻ của vị khách này lên Kim Cương. 
- Sáng ngày mai nếu vị khách đó tới tiệm, lễ tân đọc số điện thoại sẽ tự động nhảy qua hưởng chiết khấu ưu đãi của người giàu mà không cần ai nhớ hộ.

---

## 🔒 3. THIẾT LẬP BẢO MẬT & PHÂN QUYỀN
Quản lý tiền nong thì không muốn Lễ tân / Tạp vụ thấy. Bạn làm như sau:
1. Vào mục **Quản lý Phân quyền (Roles)**.
2. Tạo 1 nhóm chức vụ tên là "Nhân viên Lễ Tân". Trong bảng này danh sách quyền hạn rất dài, bạn chỉ tick vào ô "*Danh sách khách hàng*", "*Dùng POS*". Tuyệt đối **KHÔNG** tick vào ô "*Báo cáo tổng kết*".
3. Gán loại thẻ "Nhân viên Lễ Tân" cho người mới vào. Từ lúc này, Lễ tân chỉ xài được máy tính xem đúng cửa sổ POS của mình, còn lại tất cả các cột bảng tài chính hay lãi suất đều tàng hình khỏi mắt nhân viên này.

