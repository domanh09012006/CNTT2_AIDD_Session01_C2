# Bài tập C4: Quay lui mà giữ dòng của mình

## 1. Vì sao không được gõ `git restore .` ngay từ đầu?

Không được gõ `git restore .` ngay từ đầu vì lệnh này sẽ hoàn tác **toàn bộ** mọi thay đổi chưa được commit trong thư mục làm việc về trạng thái của commit gần nhất (`96ea9bb`).

Trong tình huống này, dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));` mà Nam vừa thêm vào `src/app.js` vẫn đang ở working tree (chưa commit). Nếu chạy `git restore .` ngay, Git không phân biệt đâu là code của Nam và đâu là code của agent nên sẽ xóa mất luôn cả dòng của Nam. Vì vậy cần xem `git status --short` và `git diff` trước để phân biệt thay đổi ở từng tệp, chỉ dùng `git restore` cho các phần agent sửa hỏng, rồi commit phần việc của Nam để có mốc an toàn.

---

## 2. Các lệnh đã thực hiện và kết quả thực tế

### Bước 1: Dựng repo luyện tập (trong thư mục `C4/starter`)

Lệnh:
```bash
node tao_repo.js
```

Kết quả:
```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

### Bước 2: Kiểm tra các tệp thay đổi (trong thư mục `C4/todo-c4`)

Lệnh:
```bash
git status --short
```

Kết quả:
```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Lệnh:
```bash
git diff
```

Kết quả:
```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
diff --git a/test/filters.test.js b/test/filters.test.js
index e466de8..2b73c30 100644
--- a/test/filters.test.js
+++ b/test/filters.test.js
@@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
 const { overdue } = require('../src/filters');
 const ids = r => r.map(t => t.id).join(',');
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
 });
 test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
   assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

Kiểm tra riêng `src/app.js`:
```bash
git diff src/app.js
```

Kết quả:
```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

Nhận xét từ `git diff`:
- `src/app.js`: chỉ chứa duy nhất dòng in thời điểm cập nhật mà Nam thêm vào, không bị agent sửa phần nào khác nên giữ nguyên.
- `src/tasks.js`: bị agent đổi tên trường `due` thành `dueDate`.
- `test/filters.test.js`: bị agent sửa kết quả mong đợi `'T1'` thành `''`.

### Bước 3: Khôi phục 2 tệp do agent sửa và kiểm tra lại

Lệnh:
```bash
git restore src/tasks.js test/filters.test.js
```

Kết quả:
*(Lệnh thực thi thành công, không in nội dung ra terminal, mã thoát `0`)*

Chạy test để kiểm tra:
```bash
npm test
```

Kết quả:
```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (4.56ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.285ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.991ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.6757ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 139.9375
```

Kiểm tra lại `git diff` và `git status --short`:
```bash
git diff
```

Kết quả:
```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

```bash
git status --short
```

Kết quả:
```text
 M src/app.js
```

### Bước 4: Stage và tạo commit mới cho phần việc của Nam

Lệnh:
```bash
git add src/app.js
```

Kết quả:
*(Không in nội dung ra terminal)*

Lệnh:
```bash
git commit -m "In thời điểm cập nhật"
```

Kết quả:
```text
[main 5e483c8] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

### Bước 5: Xác nhận trạng thái cuối cùng

Lệnh:
```bash
git log --oneline
```

Kết quả:
```text
5e483c8 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

Lệnh:
```bash
git status --short
```

Kết quả:
*(Không in gì — working tree sạch)*

Lệnh:
```bash
npm test
```

Kết quả:
```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.226ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.1734ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (2.7902ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.7518ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 136.225
```
