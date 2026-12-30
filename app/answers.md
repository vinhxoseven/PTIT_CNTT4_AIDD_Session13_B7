# Trả lời và Tổng hợp Bài tập `ex07`

## 1. Các tệp tài liệu và bảng đã hoàn thành
- Checklist review (5 nhóm, tối đa 2 câu/nhóm, có cách kiểm): [`docs/reviews/review-checklist.md`](docs/reviews/review-checklist.md)
- Biên bản review (bảng đối chiếu phát hiện + so sánh `docs/agent-report.md` với `docs/change.diff`): [`docs/reviews/review-report.md`](docs/reviews/review-report.md)
- Nhật ký giao việc (chép và điền từ `templates/ai-log.md`): [`ai-log.md`](ai-log.md)
- Bằng chứng chạy lệnh & kiểm tra API trước/sau khi sửa: [`evidence/before-fix-check.txt`](evidence/before-fix-check.txt) và [`evidence/after-fix-check.txt`](evidence/after-fix-check.txt)

## 2. Tóm tắt phần đã gỡ bỏ và đã sửa
1. **Gỡ phần làm thừa (`server/index.js`, `src/MyBookingsView.jsx`):**
   - Xóa route `DELETE /api/bookings/:id` trong `server/index.js`.
   - Xóa `handleDelete` và nút `Xóa` trên thẻ `Đã hủy` trong `src/MyBookingsView.jsx`.
2. **Sửa phần làm sai (`src/MyBookingsView.jsx`):**
   - Sửa dependency array của `visibleBookings` trong `useMemo` từ `[statusFilter, loading]` thành `[bookings, statusFilter]` để danh sách lọc cập nhật ngay lập tức sau khi hủy lịch.

## 3. Lưu ý kiểm thử trình duyệt
- Đã kiểm tra API trực tiếp trên `http://localhost:5191`, chạy `npm test` (27/27 pass) và `npm run build` (thành công).
- Công cụ tự động Chrome DevTools MCP chưa kết nối được trong phiên này do Chrome trên máy chưa bật `remote-debugging` (`DevToolsActivePort` không tồn tại).
