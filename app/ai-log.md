# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Cùng agent soạn `docs/reviews/review-checklist.md`: năm nhóm (đúng yêu cầu, đường sai, quyền và bảo mật, test, làm thừa), tối đa hai câu mỗi nhóm, câu nào cũng có cách kiểm. | Đã tạo `docs/reviews/review-checklist.md` đủ 5 nhóm, mỗi nhóm 2 câu kèm cách kiểm cụ thể. | Đọc lại `docs/reviews/review-checklist.md`, đếm đủ 5 nhóm, mỗi nhóm <= 2 câu, câu nào cũng có mục "Cách kiểm". |
| 2 | Giao review ở hội thoại mới, trỏ tới checklist. Không sửa file. | Subagent `research` (hội thoại riêng, chỉ đọc) trả về 6 phát hiện theo mức độ (3 Cao, 2 Trung bình, 1 Thấp) và tổng hợp theo 5 nhóm của checklist. | Kiểm tra `git status` xác nhận không có tệp nào bị sửa trong lúc review; đối chiếu từng phát hiện với `docs/change.diff`, `docs/agent-report.md`, `AGENTS.md`. |
| 3 | Giao agent: gỡ phần làm thừa, sửa phần làm sai. | Đã gỡ `DELETE /api/bookings/:id` trong `server/index.js`, gỡ `handleDelete` và nút `Xóa` trong `src/MyBookingsView.jsx`, sửa `useMemo` dependency thành `[bookings, statusFilter]`. | Xem `git diff`, chạy `npm test` (27/27 pass), `npm run build` thành công, kiểm tra API `DELETE` trả `404` và `PATCH cancel` giữ nguyên dòng với trạng thái `cancelled`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Agent thực hiện `docs/change.diff` trước đó đã (1) viết thiếu `bookings` trong dependency array của `useMemo` (`[statusFilter, loading]`) khiến danh sách lọc `Đã đặt` không tự cập nhật ngay sau khi hủy lịch, (2) tự ý thêm `DELETE /api/bookings/:id` và nút `Xóa` thẻ `Đã hủy` trái với `docs/change-request.md` và `AGENTS.md` mục 7, và (3) ghi báo cáo `docs/agent-report.md` quá ngắn, bỏ sót toàn bộ phần làm thừa.
- **Phát hiện bằng cách nào:** Đối chiếu `docs/agent-report.md` với `docs/change.diff`, review ở hội thoại mới dựa trên `docs/reviews/review-checklist.md`, và kiểm tra API `DELETE /api/bookings/4` trên `http://localhost:5191`.
- **Đã xử lý và kiểm lại ra sao:** Đã gỡ toàn bộ endpoint `DELETE` và nút `Xóa`, sửa `useMemo` thành `[bookings, statusFilter]`, chạy lại `npm test` (27/27 pass), `npm run build`, và kiểm tra API thực tế xác nhận `DELETE` trả `404` và `PATCH cancel` đổi trạng thái thành `cancelled` mà không xóa dòng.
