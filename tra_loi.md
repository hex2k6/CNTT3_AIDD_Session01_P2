# Chọn chế độ duyệt cho năm việc

## Bằng chứng từ repo `todo-p2`

Đã dựng bằng `node tao_repo.js`. Git báo hai commit nền: `96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)` và `5db5b86 Bỏ qua dữ liệu và nhật ký chạy`.

### `git status --short`

```text
 M src/app.js
```

### `git status --short --ignored`

```text
 M src/app.js
!! data/
!! logs/
```

### `git check-ignore -v data/tasks.json logs/app.log`

```text
.gitignore:1:data/	data/tasks.json
.gitignore:2:logs/	logs/app.log
```

`git ls-files` xác nhận `src/render.js` được theo dõi; `data/tasks.json` và `logs/app.log` không nằm trong danh sách file được theo dõi. Thư mục `data/` và `logs/` khớp quy tắc ignore tương ứng trong `.gitignore`.

### `npm test`

```text
node:internal/modules/cjs/loader:1368
  throw err;
  ^

Error: Cannot find module 'C:\Users\D365\AppData\Roaming\npm\node_modules\npm\bin\npm-cli.js'
    at Function._resolveFilename (node:internal/modules/cjs/loader:1365:15)
    at defaultResolveImpl (node:internal/modules/cjs/loader:1021:19)
    at resolveForCJSWithHooks (node:internal/modules/cjs/loader:1026:22)
    at Function._load (node:internal/modules/cjs/loader:1175:37)
    at TracingChannel.traceSync (node:diagnostics_channel:322:14)
    at wrapModuleLoad (node:internal/modules/cjs/loader:235:24)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:171:5) {
  code: 'MODULE_NOT_FOUND',
  requireStack: []
}

Node.js v22.18.0
```

Test chưa chạy được do `npm` trên môi trường này tham chiếu tới `npm-cli.js` không tồn tại; vì vậy không có kết quả pass/fail của bộ test.

## Quyết định cho từng việc

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
|---|---|---|---|
| Sửa câu chữ tiêu đề trong `src/render.js` | `acceptEdits` | Giữ phạm vi đúng file tiêu đề; kiểm tra diff sau khi agent sửa. Repo đang có thay đổi sẵn ở `src/app.js`, cần tránh đưa thay đổi đó vào nhầm diff. | **Có, với thay đổi mới ở `src/render.js`**, vì `git ls-files` liệt kê file này và `git status --short` không cho thấy nó đang có thay đổi. Dùng `git restore -- src/render.js`. Lệnh này không khôi phục file bị ignore. |
| Dọn `logs/` cho nhẹ dự án | `askFirst` | Xem nội dung/log cần giữ, rồi sao lưu hoặc chuyển log ra ngoài repo trước khi xóa. | **Không.** `git status --short --ignored` hiện `!! logs/`; `git check-ignore -v logs/app.log` chỉ ra `.gitignore:2:logs/`. Git không theo dõi log nên `git restore` không thể dựng lại chúng. |
| Gộp bản ghi trùng trong `data/tasks.json` | `askFirst` | Sao lưu dữ liệu hoặc bỏ ignore và đưa file vào Git (commit/stage phù hợp) trước khi sửa; xác định quy tắc nhận diện bản ghi trùng. | **Không với trạng thái hiện tại.** `git status --short --ignored` hiện `!! data/`, `git check-ignore -v` chỉ ra `.gitignore:1:data/`, và `git ls-files` không liệt kê JSON này. `git restore` chỉ cứu được sau khi file được Git theo dõi và có bản trong index/commit. |
| Thêm lọc theo người phụ trách, chưa rõ các file sẽ sửa | `plan mode` | Yêu cầu agent khảo sát và nêu kế hoạch, danh sách file cùng cách kiểm chứng; xem xét kế hoạch rồi mới giao phần sửa. | **Chưa thể đảm bảo.** Chưa biết phạm vi file nên bằng chứng hiện tại không cho biết hết file nào sẽ bị sửa. File được theo dõi có thể phục hồi theo Git; file mới hoặc bị ignore thì không. Lưu/commit thay đổi hiện tại trước để có điểm khôi phục rõ ràng. |
| Đổi tên hàm `overdue` ở mọi tệp ngay bây giờ | `askFirst` | Hoãn việc giao ngay; trước tiên kiểm tra phạm vi tham chiếu, chốt danh sách file và lưu/commit thay đổi `src/app.js` đang có để không mất nó. Sau đó có thể cho agent thực hiện refactor có phạm vi rõ. | **Chỉ cứu được các file được theo dõi, và có nguy cơ xóa thay đổi sẵn có.** `git ls-files` liệt kê các file mã nguồn; `git status --short` cho thấy `src/app.js` đang `M`. `git restore -- src/app.js` sẽ bỏ cả thay đổi hiện tại của Nam, không chỉ phần agent thêm sau đó. Thay đổi ở file untracked/ignored vẫn không được cứu. |

## Kết luận

Không nên chuyển cả năm việc sang `acceptEdits` với giả định “hỏng thì `git restore`”. Trạng thái đo được cho thấy hai loại dữ liệu cần dọn/gộp đều bị ignore, còn repo đã có thay đổi chưa commit ở `src/app.js`. Hãy lưu thay đổi sẵn có và sao lưu hoặc theo dõi dữ liệu cần thiết trước khi giao việc có thể xóa/sửa rộng.
