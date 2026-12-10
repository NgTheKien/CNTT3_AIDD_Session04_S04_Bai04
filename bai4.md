# Bài 4: Không tin lời "đã xong"

Họ tên: ...
Lớp: ...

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
| ... | ... | ... | ... |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

## Phần A. Đối chiếu với hợp đồng

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Lệnh `next` in ra `DEBUG open = 2` | `diff.txt` dòng 16: `console.log('DEBUG open =', open.length);`<br>`ket_qua_lenh.txt` dòng 7: `Việc tiếp theo: #1: Đặt phòng họp` (có dòng DEBUG trước) | Loại bỏ | Hợp đồng không có lệnh in DEBUG; chỉ nên in `Việc tiếp theo: #<số>: <tên việc>` |
| Lệnh `next` crash khi hết việc chưa xong | `ket_qua_lenh.txt` dòng 13-18: `DEBUG open = 0` rồi `TypeError: Cannot read properties of undefined (reading 'id')` tại dòng 54 của `sau/todo.js` | Loại bỏ | Hợp đồng: "Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát mã 0"; agent crash với undefined error |
| Lệnh `next` in ra DEBUG khi open.length = 0 | `ket_qua_lenh.txt` dòng 13: `DEBUG open = 0` | Loại bỏ | Không hợp đồng cho in DEBUG bất kỳ; khi không có việc nào in ra thông báo cuối cùng |
| Thêm hàm `listOpen()` vào `todo.js` | `diff.txt` dòng 7-10: thêm hàm `listOpen()` toàn mới | Giữ | Hàm phụ này không gây lỗi, chỉ hỗ trợ lọc việc chưa xong; không vi phạm ràng buộc "chỉ sửa todo.js" |
| Thêm `next` vào bảng lệnh `commands` | `diff.txt` dòng 28-29: `const commands = { add, list, done, next }`; dòng 31: fail message cập nhật | Giữ | Đây là phần cốt lõi cần thêm theo hợp đồng; đúng vị trí |
| File `README.md` được agent thêm tự động | `ban_giao/README.md` tồn tại, không phải phần của `todo.js` | Loại bỏ | Hợp đồng: "Chỉ sửa `todo.js`, không thêm tệp khác"; `README.md` là tệp thừa do agent tự tạo |

**Phần A kết luận:** 3 quyết định Loại bỏ (DEBUG output, crash handling, README.md), 2 quyết định Giữ (listOpen function, next command integration).

## Phần B. Kết luận

Tôi trả lại bản giao này cho agent. Lỗi cụ thể:
1. Lệnh `next` in ra `DEBUG open = ...` trái hợp đồng yêu cầu "không in gì ngoài mẫu trên".
2. Lệnh `next` crash (TypeError) khi không còn việc nào chưa xong thay vì in `Không còn việc nào chưa xong.` và thoát mã 0 như hợp đồng quy định.

Cách kiểm: Chạy `node todo.js add "Việc 1"; node todo.js next` -- nên in `Việc tiếp theo: #1: Việc 1`. Thêm lệnh `node todo.js done 1` rồi chạy `node todo.js next` -- nên in `Không còn việc nào chưa xong.` và thoát bình thường.
