# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng quyết định từng tệp

| Tệp | Trạng thái ban đầu | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|---|
| `src/filters.js` | `M` | **Giữ** | Đổi `t.due` thành `t.dueDate` trong hàm `overdue`, đúng phạm vi yêu cầu. | `git add src/filters.js` |
| `src/tasks.js` | `M` | **Giữ** | Đổi trường `due` thành `dueDate` trong danh sách `tasks`, đúng phạm vi yêu cầu. | `git add src/tasks.js` |
| `src/app.js` | `M` | **Bỏ** | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, nằm ngoài phạm vi đổi tên trường. | `git restore src/app.js` |
| `package.json` | `M` | **Bỏ** | Agent tự ý thêm `"version": "1.0.1"`, nằm ngoài phạm vi đổi tên trường. | `git restore package.json` |
| `src/tasks.backup.js` | `??` | **Bỏ** | Tệp sao lưu thừa do agent tự tạo thêm, không thuộc yêu cầu và không nên để lại trong repo. | `rm src/tasks.backup.js` |
| `data/tasks.json` | `!! data/` | **Giữ nguyên (ngoài git)** | Dữ liệu thật của nhóm, đã được `.gitignore` bỏ qua; không đưa vào git và không dùng `git clean -fdx` để tránh xóa nhầm. | *(không đụng tới)* |

## Commit và kiểm tra sau cùng

- **Tạo commit đúng phạm vi:**
  ```bash
  git commit -m "Đổi tên trường ngày hạn thành dueDate"
  ```
- **Kiểm tra lại:**
  - `git show --stat HEAD`: chỉ gồm 2 tệp `src/filters.js` và `src/tasks.js`.
  - `git status --short --ignored`: chỉ còn `!! data/`.
  - `npm test`: `tests 4`, `pass 4`, `fail 0`.
