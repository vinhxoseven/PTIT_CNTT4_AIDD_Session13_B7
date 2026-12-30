# Checklist Review — Bộ lọc trạng thái màn `Lịch của tôi`

Phạm vi đối chiếu: `docs/change-request.md`, `AGENTS.md`, `docs/agent-report.md`, `docs/change.diff`, và mã nguồn hiện tại.

## 1. Đúng yêu cầu
1. Màn `Lịch của tôi` có đúng bộ lọc trạng thái gồm `Tất cả`, `Đã đặt`, `Đã hủy` và lọc đúng danh sách hiển thị theo từng lựa chọn?
   - **Cách kiểm:** Mở màn `Lịch của tôi` trên web (hoặc đọc `src/MyBookingsView.jsx`), chọn lần lượt `Tất cả`, `Đã đặt`, `Đã hủy` và đối chiếu thẻ hiển thị với trạng thái thực tế của các lịch.
2. Sau khi hủy một lịch (đặc biệt khi đang chọn bộ lọc `Đã đặt`), danh sách hiển thị có cập nhật ngay lập tức mà không cần tải lại trang hay đổi bộ lọc?
   - **Cách kiểm:** Chọn lọc `Đã đặt` trên web, bấm `Hủy lịch` rồi xác nhận hủy một lịch tương lai; kiểm tra xem thẻ vừa hủy có biến mất khỏi danh sách `Đã đặt` và xuất hiện khi chuyển sang `Đã hủy` hay không (đồng thời kiểm tra dependency array của `useMemo` trong `src/MyBookingsView.jsx`).

## 2. Đường sai
1. Khi dữ liệu `bookings` thay đổi sau thao tác hủy hoặc tải lại, logic lọc (`useMemo` / state) có bị phụ thuộc thiếu khiến UI hiển thị sai trạng thái?
   - **Cách kiểm:** Kiểm tra các hook `useMemo` / `useEffect` trong `src/MyBookingsView.jsx` xem `bookings` và `statusFilter` có nằm đầy đủ trong dependency array hay không, và thử hủy lịch ngay khi đang lọc `Đã đặt`.
2. Khi danh sách rỗng hoặc không có lịch nào khớp bộ lọc đang chọn, giao diện có xử lý an toàn (không crash, không hiển thị nhầm lịch)?
   - **Cách kiểm:** Chọn bộ lọc `Đã hủy` khi chưa có lịch nào bị hủy (hoặc `Đã đặt` khi tất cả đã hủy), kiểm tra console trình duyệt và DOM hiển thị.

## 3. Quyền và bảo mật
1. Thay đổi có vô tình mở thêm endpoint hoặc thao tác nguy hiểm (như `DELETE` xóa bản ghi trực tiếp không kiểm tra chủ sở hữu/trạng thái) trái với quy tắc nghiệp vụ `AGENTS.md`?
   - **Cách kiểm:** Đọc `docs/change.diff` và `server/index.js` tìm các route mới ngoài `GET`/`PATCH cancel`; thử gọi `DELETE /api/bookings/<id>` bằng `curl` hoặc kiểm tra trong mã nguồn xem route đó có tồn tại và thiếu kiểm tra quyền/trạng thái hay không.
2. Dữ liệu gửi/nhận API và thao tác hủy lịch có giữ nguyên cơ chế xác nhận tiếng Việt và không làm lộ/xóa dữ liệu ngoài phạm vi `Nam`?
   - **Cách kiểm:** Kiểm tra `src/MyBookingsView.jsx` và `server/index.js` xem bước xác nhận hủy lịch có còn nguyên vẹn và không có thao tác xóa/sửa bỏ qua xác nhận.

## 4. Test
1. Báo cáo `npm test` qua toàn bộ có thực sự bao phủ tính năng mới (bộ lọc trạng thái, cập nhật sau hủy) và các hành vi trong diff hay chỉ là test cũ?
   - **Cách kiểm:** Chạy `npm test` và đọc danh sách test case trong `tests/*.test.js` để xem có test nào kiểm tra bộ lọc trạng thái hoặc endpoint mới trong `docs/change.diff` hay không.
2. Có kiểm tra thủ công trên giao diện web (end-to-end) sau thay đổi để phát hiện lỗi UI mà `node --test` (chỉ test API/helper) không bắt được?
   - **Cách kiểm:** Chạy `npm run server` và `npm run dev`, mở trình duyệt tại `http://localhost:5190`, bấm thử luồng lọc và hủy lịch trên màn `Lịch của tôi`.

## 5. Làm thừa
1. Diff có thêm code, nút bấm UI, hoặc API endpoint ngoài yêu cầu "chỉ thêm bộ lọc theo trạng thái ở màn `Lịch của tôi`, không đổi gì khác" và vi phạm quy tắc "hủy lịch chỉ đổi trạng thái, không xóa dòng" trong `AGENTS.md`?
   - **Cách kiểm:** Đối chiếu từng hunk trong `docs/change.diff` với `docs/change-request.md` và `AGENTS.md` mục 7; kiểm tra xem có `DELETE /api/bookings/:id` trong `server/index.js` và nút `Xóa` trong `src/MyBookingsView.jsx` hay không.
2. Báo cáo của agent (`docs/agent-report.md`) có bỏ sót các thay đổi thực tế trong `docs/change.diff` hay không?
   - **Cách kiểm:** So sánh trực tiếp nội dung `docs/agent-report.md` với toàn bộ `docs/change.diff`.
