# Trả lời bài S01-N1: Sắp xếp việc theo hạn, đọc kế hoạch trước

## 1. Bước nào không bấm `Proceed` mà phải gõ lời sửa kế hoạch, vì sao?

Không bấm `Proceed` ở **Bước 1** (*"Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi"*), vì:
- **Làm biến đổi danh sách gốc:** `Array.prototype.sort()` thay đổi trực tiếp mảng đang có (in-place). Yêu cầu của chị Linh là danh sách gốc phải được giữ nguyên cho màn hình lịch sử, nên cần tạo bản sao (ví dụ `[...list].sort(...)`) trước khi sắp xếp.
- **So sánh `due` bằng chuỗi không xử lý `due: null`:** Khi `due` là `null`, phép so sánh chuỗi trực tiếp sẽ ép kiểu hoặc cho kết quả sai, không đảm bảo việc chưa có hạn đứng sau mọi việc có hạn.

## 2. Trường hợp nào kế hoạch chưa nói tới?

- **Việc chưa có hạn (`due: null`):** Phải đứng sau mọi việc có hạn (áp dụng cho cả nhóm chưa xong và nhóm đã xong).
- **Sắp xếp trong nhóm đã xong (`done: true`):** Bước 2 chỉ nói đưa việc đã xong xuống cuối, chưa nêu rõ trong nhóm đã xong vẫn phải sắp xếp theo hạn (hạn sớm trước, `due: null` đứng sau).
- **Cùng hạn giữ thứ tự cũ:** Kế hoạch chưa đề cập việc giữ nguyên thứ tự ban đầu khi hai việc có cùng trạng thái và cùng hạn.

