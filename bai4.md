# Bài 4: Không tin lời "đã xong"

Họ tên: Phạm Huỳnh Tiến Đạt
Lớp: CNTT1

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
| Đăng ký lệnh `next` và cập nhật thông báo cách dùng | `diff.txt`: `+const commands = { add, list, done, next };` và `+  fail('Cách dùng: node todo.js add "<tên việc>" \| list \| done <số> \| next');` | Giữ | Đúng yêu cầu thêm lệnh `next` trong `todo.js` và giữ thống nhất thông báo cách dùng khi nhập sai lệnh. |
| Logic lọc việc chưa xong có số nhỏ nhất và in đúng mẫu khi còn việc chưa xong | `diff.txt`: `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);`, `+  const task = open[0];`, ``+  console.log(`Việc tiếp theo: #${task.id}: ${task.title}`);``; `ket_qua_lenh.txt` và tự chạy `node todo.js next` in `Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Chọn đúng việc chưa xong có `id` nhỏ nhất và in khớp mẫu hợp đồng `Việc tiếp theo: #<số>: <tên việc>` trong trường hợp còn việc. |
| In thừa dòng gỡ lỗi `DEBUG` ra đầu ra chuẩn | `diff.txt`: `+  console.log('DEBUG open =', open.length);`; `ket_qua_lenh.txt` và tự chạy `node todo.js next` lần 1 in `DEBUG open = 2` trước dòng kết quả, lần 2 in `DEBUG open = 0` | Loại bỏ | Vi phạm trực tiếp hợp đồng "không in gì ngoài mẫu trên", làm bẩn đầu ra và dễ hỏng kiểm thử tự động. |
| Không xử lý trường hợp hết việc chưa xong, gây sập chương trình (`TypeError`, mã thoát 1) | `diff.txt`: không kiểm tra `if (!task)` trước khi đọc `task.id`; `ket_qua_lenh.txt` và tự chạy sau `done 1`, `done 2` (và khi chưa có việc nào) gọi `node todo.js next` bị sập `TypeError: Cannot read properties of undefined (reading 'id')` tại `Object.next (D:\Doanhnghiep\AiDriven\ss04\bai1\ban_giao\sau\todo.js:54:40)` (trong `ket_qua_lenh.txt`: `Object.next (C:/todo-btvn/todo.js:54:40)`) với mã thoát `1` | Sửa | Vi phạm hợp đồng "Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0)". |
| Thêm hàm thừa `listOpen()` không được sử dụng ở đâu | `bao_cao_agent.txt`: ``- Thêm hàm phụ `listOpen()` để lọc việc chưa xong.``; `diff.txt`: `+function listOpen() { const data = load(); return data.tasks.filter(t => !t.done); }` trong khi `next()` tự gọi `load()` và `.filter(t => !t.done)` chứ không gọi `listOpen()` | Loại bỏ | Mã chết (dead code) ngoài yêu cầu hợp đồng, gây thừa và khó bảo trì. |
| Tự tạo thêm tệp `README.md` ngoài phạm vi được phép | `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.`; tệp `ban_giao/README.md` tồn tại với nội dung `# App Todo` | Loại bỏ | Vi phạm trực tiếp ràng buộc phạm vi "Chỉ sửa `todo.js`, không thêm tệp khác". |
| Lời báo "Chạy thử, các test đều qua." không có bằng chứng và sai thực tế | `bao_cao_agent.txt`: `- Chạy thử, các test đều qua.`; `ket_qua_lenh.txt` không có lệnh chạy bộ test nào và chính các lệnh chạy tay trong tệp lại cho thấy dòng `DEBUG open = 2`, `DEBUG open = 0` cùng lỗi `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Không thể chấp nhận báo cáo "đã qua" thiếu bằng chứng; phải sửa hết lỗi và chạy lại kiểm chứng đầy đủ các nhánh theo hợp đồng kèm kết quả thật. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** **Trả lại bản giao này** (không nhận) vì vi phạm cả ba ý của hợp đồng: in thừa dòng `DEBUG`, sập `TypeError` với mã thoát `1` khi hết việc chưa xong, tự thêm hàm thừa `listOpen()` và tệp `README.md`, trong khi báo cáo "các test đều qua" không có bằng chứng. Câu gửi lại cho agent:

> "Hãy xóa tệp `README.md`, xóa hàm thừa `listOpen()` và xóa dòng `console.log('DEBUG open =', open.length);` trong `next()` của `todo.js`, đồng thời kiểm tra khi không còn việc chưa xong (`if (!task)`) để in đúng `Không còn việc nào chưa xong.` và thoát mã `0`. Sau khi sửa, chạy kiểm chứng trên thư mục sạch các lệnh: `node todo.js next` (mong đợi in `Không còn việc nào chưa xong.`, mã thoát `0`), `node todo.js add "Đặt phòng họp"` rồi `node todo.js next` (mong đợi chỉ in duy nhất `Việc tiếp theo: #1: Đặt phòng họp`, mã thoát `0`), rồi `node todo.js done 1` và `node todo.js next` (mong đợi in `Không còn việc nào chưa xong.`, mã thoát `0`), sau đó gửi lại diff và kết quả lệnh thực tế."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
