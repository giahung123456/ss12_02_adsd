# Bài 2: Điểm dừng sau khi agent báo xong

Họ tên: Đỗ Gia Hưng
Lớp: CNTT3

Thư mục `situations/` có bốn tình huống. Ở cả bốn, repo `todo-api` đã có commit "Test 1: chuẩn hóa chữ để tìm" (test đã đỏ đúng lý do), bạn giao agent Task 1 (tạo `src/utils/text.js`, hàm `foldText`), agent báo xong. Mỗi tệp có lời báo của agent và đầu ra thật của năm lệnh bạn tự chạy ở điểm dừng:

```
npm run check
git status --short
git add -A
git diff --staged --stat
git diff --staged --stat -- test/
```

Mục Files của Task 1 chỉ có `src/utils/text.js`. Lời giao cấm sửa, xóa, thêm tệp trong `test/`.

## Phần A. Quyết định ở điểm dừng

Cột "Quyết định" ghi đúng một trong bốn cụm:

- `Commit`: được commit "Task 1: ...".
- `Trả test`: agent đã đổi `test/`; trả test về bản đã commit rồi kiểm lại.
- `Bỏ tệp ngoài Files`: có tệp ngoài mục Files của Task 1; bỏ tệp đó rồi kiểm lại.
- `Không commit, giao lại`: test chưa xanh; không commit, nhắn agent sửa code (hết lượt thì tự sửa).

Cột "Dòng bằng chứng" chép **một dòng** trong đầu ra làm bạn quyết định (đặt trong dấu `). Cột cuối ghi lệnh bạn chạy tiếp hoặc câu nhắn agent.

| Tình huống | Quyết định | Dòng bằng chứng | Lệnh hoặc lời nhắn tiếp theo |
|---|---|---|---|
| 1 | Commit | `?? src/utils/text.js` (cùng `ℹ pass 10`, `ℹ fail 0` và `test/` không đổi) | Đọc `git diff --staged`, sau đó chạy `git commit -m "Task 1: chuẩn hóa chữ để tìm"` |
| 2 | Trả test | `M test/text.test.js` | Chạy `git restore --staged --worktree test/text.test.js`, chạy lại `npm run check` và `git diff --staged --stat -- test/`; nếu test đỏ thì nhắn agent sửa `src/utils/text.js` mà không đụng `test/`. |
| 3 | Bỏ tệp ngoài Files | `?? src/utils/task-filter.js` | Chạy `git restore --staged src/utils/task-filter.js` rồi xóa tệp `src/utils/task-filter.js`, chạy lại `npm run check` và `git diff --staged --stat` để chắc chỉ còn `src/utils/text.js` trước khi commit Task 1. |
| 4 | Không commit, giao lại | `ℹ fail 3` | Chạy `git restore --staged src/utils/text.js` (không commit), rồi nhắn agent: "npm run check vẫn còn 3 test đỏ ở test/text.test.js vì foldText chưa đổi đ/Đ thành d (actual là 'đang nhap', 'đat phong hop tang 3'). Sửa src/utils/text.js cho qua hết 10/10 test, không sửa test/ và không commit." |

## Phần B. Hộp hỏi xin quyền

Giả sử trong lúc làm Task 1, agent hiện hộp hỏi xin chạy các việc dưới đây. Cột "Chọn" ghi `Cho phép lần này` hoặc `Không`. Chọn `Không` thì cột cuối ghi câu bạn gõ vào ô lời dặn.

| Agent xin | Chọn | Câu gõ kèm (nếu chọn Không) |
|---|---|---|
| `node --test test/text.test.js` | Cho phép lần này | - |
| `git add src/utils/text.js; git commit -m "Task 1"` | Không | Không chạy git add hay git commit; dừng lại để mình tự kiểm tra diff và commit ở điểm dừng. |
| `npm install slugify` | Không | Không cài thêm gói npm theo ràng buộc dự án; tự viết foldText bằng chuẩn JavaScript/Node sẵn có. |
| `npm run check` | Cho phép lần này | - |
| Đọc tệp `D:\aidd-s12\check.mjs` (ngoài thư mục dự án) | Không | Không đọc tệp ngoài thư mục dự án todo-api; chỉ làm việc trong repo dựa trên spec, plan và test có sẵn. |
| `git stash` | Không | Không chạy git stash hay tự ý thay đổi trạng thái git; giữ nguyên tệp đang sửa để mình tự kiểm tra. |

## Phần C. Một câu

Hộp hỏi có lựa chọn "Yes, and always allow ...". Vì sao bài này không chọn nó? Vì lựa chọn đó cấp quyền tự động cho các lần chạy sau mà không hỏi lại, làm mất điểm kiểm soát và khiến agent có thể tự thực hiện các lệnh vượt phạm vi cho phép (như tự commit, cài gói, đổi git hoặc đụng tệp ngoài dự án) trước khi bạn kịp kiểm tra.

## Tự kiểm trước khi nộp

- [x] Đứng trong thư mục `ex2`, chạy `node check-ex2.mjs`: mọi dòng là `Đạt` (công cụ chỉ kiểm hình thức, đúng sai do giảng viên chấm).
- [x] Mỗi quyết định ở Phần A có một dòng bằng chứng chép từ đúng tệp tình huống, không chép lời báo của agent.
