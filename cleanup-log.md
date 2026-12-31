# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: Longle183
- Lớp: CNTT3
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): Gemini (Antigravity)
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): Request Review

Mức AI: AI-2 (agent viết mã dọn; em đọc diff, chạy điểm dừng, tự commit).

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh em tự chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 | Đặt tên rõ nghĩa cho biến `k`, `t`, `m`, `s` và đổi `==` thành `===` | tests 15, pass 15, fail 0 | `npm test`, `git status --short` (chỉ đổi `src/pricing.js`), `git diff --stat -- test/` (trống), `git log --oneline -3` (chưa tự commit) | Commit | `0d812e1` |
| 2 | Gom ba khối tính tiền theo kg của `calculatePrice` vào một bảng giá | tests 15, pass 15, fail 0 | `npm test`, `git status --short` (chỉ đổi `src/pricing.js`), `git diff --stat -- test/` (trống), `git log --oneline -3` (chưa tự commit) | Commit | `f56579d` |
| 3 | Cho `invoiceLine` dùng chung bảng giá | tests 15, pass 15, fail 0 | `npm test`, `git status --short` (chỉ đổi `src/pricing.js`), `git diff --stat -- test/` (trống), `git log --oneline -3` (chưa tự commit) | Commit | `495378f` |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: Hộp hỏi xin quyền chạy lệnh terminal (`npm test`, `git diff`) chọn cho phép lần này; với lệnh git ghi (`git add`, `git commit`, `git restore`) hoặc cài gói (`npm install`) chọn No để tự kiểm và tự commit.
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: Không. Em kiểm sau mỗi bước bằng `git status --short`, `git diff --stat -- test/` và `git log --oneline -3` (chỉ thấy `M src/pricing.js`, `test/` không đổi, không có commit mới trước khi em tự commit).
