# Bài 4: Không tin lời "đã xong"

Họ tên: Bùi Thái Sơn
Lớp: CNTT2

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lệnh `next` được đăng ký đúng trong bảng lệnh | `const commands = { add, list, done, next };` (diff.txt) | Giữ | Đúng yêu cầu thêm lệnh `next`. |
| Khi còn việc chưa xong, lệnh in đúng mẫu hợp đồng | `Việc tiếp theo: #1: Đặt phòng họp` (ket_qua_lenh.txt; lần chạy của tôi cũng ra y hệt) | Giữ | Khớp mẫu `Việc tiếp theo: #<số>: <tên việc>`. |
| Việc được chọn là việc chưa xong có số nhỏ nhất | `const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` (diff.txt) | Giữ | Lọc `!t.done` rồi sắp xếp theo `id` tăng dần, lấy `open[0]`. |
| Có dòng in thừa `DEBUG` ngoài mẫu hợp đồng | `console.log('DEBUG open =', open.length);` (diff.txt); lần chạy của tôi thấy `DEBUG open = 2` | Loại bỏ | Hợp đồng ghi "không in gì ngoài mẫu trên". |
| Khi không còn việc chưa xong, lệnh bị sập thay vì in thông báo và thoát mã 0 | `TypeError: Cannot read properties of undefined (reading 'id')` (ket_qua_lenh.txt); lần chạy của tôi exit code 1, không có dòng `Không còn việc nào chưa xong.` | Sửa | Thiếu nhánh xử lý `open` rỗng; `task` là `undefined` nên `task.id` ném lỗi. |
| Hàm `listOpen()` được thêm nhưng không dùng ở đâu | `function listOpen() { ... }` (diff.txt); trong `sau/todo.js` không có chỗ nào gọi `listOpen` | Loại bỏ | Code thừa, `next()` tự lọc lại thay vì dùng hàm này. |
| Agent tự thêm tệp `README.md` | `README.md` trong `ban_giao/` và lời báo "Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới." (bao_cao_agent.txt) | Loại bỏ | Hợp đồng ghi "chỉ sửa `todo.js`, không thêm tệp khác". |
| Lời agent "các test đều qua" không có bằng chứng | `bao_cao_agent.txt` dòng "Chạy thử, các test đều qua."; `ket_qua_lenh.txt` không có lệnh test nào, chỉ có các lệnh `add/next/done/list` | Sửa | Không có bằng chứng test; thực tế lệnh `next` khi hết việc còn sập. |

**Phần B. Kết luận.**

Trả lại bản này. Lệnh `next` in thừa dòng `DEBUG`, sập khi không còn việc chưa xong thay vì in `Không còn việc nào chưa xong.` và thoát mã 0, thêm tệp `README.md` trái hợp đồng, và lời "test đều qua" không có bằng chứng. Câu gửi lại cho agent:

> Lệnh `next` chưa đạt hợp đồng: xóa dòng `console.log('DEBUG open =', ...)`, thêm nhánh khi không còn việc chưa xong để in `Không còn việc nào chưa xong.` rồi thoát mã 0, xóa tệp `README.md` và hàm `listOpen()` không dùng, chỉ sửa `todo.js`. Kiểm bằng: `node todo.js add "A"; node todo.js next; node todo.js done 1; node todo.js next` — lần `next` cuối phải in đúng câu thông báo và thoát mã 0.

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
