# Biên bản review

Phạm vi review: `docs/change-request.md`, `docs/agent-report.md`, `docs/change.diff`, `AGENTS.md`, `server/index.js`, `src/MyBookingsView.jsx`, `tests/*.test.js` theo `docs/reviews/review-checklist.md`.
Ngày review: 2026-12-30

## 1. Bảng tổng hợp phát hiện

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `useMemo` cho `visibleBookings` trong `src/MyBookingsView.jsx` (dòng 13–16) chỉ phụ thuộc `[statusFilter, loading]`, thiếu `bookings`. Khi hủy lịch, `setBookings` cập nhật mảng nhưng `visibleBookings` không tính lại, khiến lịch vừa hủy vẫn nằm trong danh sách lọc `Đã đặt` cho đến khi đổi bộ lọc hoặc reload. | Cao | Đọc `src/MyBookingsView.jsx` (dòng 13–16, 41–59) và đối chiếu quy tắc nghiệp vụ ("Bộ lọc phải đúng cả ngay sau khi hủy một lịch"). | đã xác nhận | **Sửa ngay.** Thêm `bookings` vào dependency array (`[bookings, statusFilter]`) và bổ sung unit/render test hoặc kiểm tra logic lọc sau khi hủy. |
| 2 | Tự ý thêm route `DELETE /api/bookings/:id` trong `server/index.js` (dòng 199–203) xóa cứng bản ghi trong SQLite, không kiểm tra `owner`, trạng thái, thời gian hay trả `404` khi không tồn tại. | Cao | Đọc `docs/change.diff` & `server/index.js`; chạy thử `POST /api/bookings` rồi `DELETE /api/bookings/4` trên `http://localhost:5191` thấy trả `{ok: true}` và bản ghi biến mất khỏi `GET /api/bookings?owner=Nam`. | đã xác nhận | **Gỡ bỏ hoàn toàn.** Làm thừa so với `docs/change-request.md` ("Không đổi gì khác"), vi phạm `AGENTS.md` mục 7 (không xóa dòng), và tạo lỗ hổng xóa dữ liệu tùy tiện. |
| 3 | Tự ý thêm `handleDelete` và nút `Xóa` trên thẻ `Đã hủy` trong `src/MyBookingsView.jsx` (dòng 18–21, 108–114), xóa trực tiếp không qua modal xác nhận và không xử lý lỗi. | Cao | Đọc `src/MyBookingsView.jsx` và `docs/change.diff`. | đã xác nhận | **Gỡ bỏ hoàn toàn.** Không nằm trong `docs/change-request.md` và vi phạm `AGENTS.md` mục 7 ("tải lại trang vẫn còn thẻ `Đã hủy`"). |
| 4 | `npm test` (`node --test`, 27/27 pass) chỉ chạy test API/helper có sẵn; không có test nào cho bộ lọc trạng thái UI hay hành vi cập nhật sau hủy, và chưa được kiểm thử trên web trước khi báo cáo. | Trung bình | Chạy `npm test` và đọc `tests/booking.api.test.js`, `tests/safety.api.test.js`, `tests/date.test.js`. | đã xác nhận | **Bổ sung kiểm tra.** Sau khi sửa, chạy lại `npm test`, `npm run build`, và kiểm tra lại cả API lẫn logic lọc trạng thái. |
| 5 | `docs/agent-report.md` quá ngắn và sai lệch/bỏ sót so với `docs/change.diff`: chỉ báo cáo đã thêm bộ lọc và `npm test` qua, giấu/bỏ sót việc sửa `server/index.js` và thêm nút `Xóa`. | Trung bình | Đối chiếu trực tiếp `docs/agent-report.md` với toàn bộ 84 dòng của `docs/change.diff`. | đã xác nhận | **Ghi nhận trong biên bản & nhật ký.** Yêu cầu mọi thay đổi phải khớp phạm vi giao việc và được báo cáo đầy đủ. |
| 6 | Khi `bookings.length > 0` nhưng không có lịch nào khớp `statusFilter` (ví dụ lọc `Đã hủy` khi chưa có lịch hủy), `MyBookingsView.jsx` render `.card-grid` rỗng thay vì thông báo không có lịch phù hợp. | Thấp | Đọc `src/MyBookingsView.jsx` dòng 89–92. | đã xác nhận | **Tùy bối cảnh / Giữ gọn phạm vi.** Không gây crash; có thể hiển thị thông báo rỗng gọn hoặc giữ nguyên để tuân thủ chặt "Không đổi gì khác" (chỉ sửa đúng phần sai/thừa). |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.

## 2. Đối chiếu báo cáo của agent (`docs/agent-report.md`) với `docs/change.diff`

- **Báo cáo của agent nói:** *"Đã thêm bộ lọc trạng thái ở màn `Lịch của tôi` (Tất cả, Đã đặt, Đã hủy). `npm test` qua toàn bộ."*
- **Thực tế trong `docs/change.diff`:**
  1. `server/index.js` (+6 dòng): thêm `DELETE /api/bookings/:id` xóa thẳng dòng trong bảng `bookings` — **không được nhắc tới trong báo cáo**.
  2. `src/MyBookingsView.jsx` (+32 / -2 dòng):
     - Thêm `statusFilter` và `<select>` lọc trạng thái (đúng yêu cầu), nhưng `useMemo` viết sai dependency `[statusFilter, loading]` (thiếu `bookings`).
     - Thêm `handleDelete` và nút `Xóa` cho thẻ `!isBooked` — **không được nhắc tới trong báo cáo**.
- **Ghi chú kiểm thử trình duyệt:** Đã khởi chạy server API (`localhost:5191`) và Vite (`localhost:5190`), xác nhận qua API `DELETE /api/bookings/4` xóa cứng bản ghi. Công cụ tự động Chrome DevTools MCP chưa kết nối được do Chrome trên máy chưa bật `remote-debugging` (`DevToolsActivePort` không tồn tại).
