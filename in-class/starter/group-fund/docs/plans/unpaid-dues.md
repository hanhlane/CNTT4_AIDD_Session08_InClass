# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff và tự commit, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người đang trong nhóm chưa nộp đủ quỹ của một tháng, kèm số tiền còn thiếu, để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa phần tính toán (`unpaidMembers`, `unpaidLines`) và unit test `test/dues.test.js`. Sau đó sửa `src/app.js` để chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát. Dữ liệu `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`).
- Lệnh mới tính toán trong tệp riêng `src/dues.js`; `src/app.js` chỉ nối lệnh (đọc đối số, gọi hàm, in kết quả, đặt mã thoát).
- Dùng hàm và hằng có sẵn: `parseMonth`, `monthLabel` (`src/month.js`); `MONTHLY_DUES`, `loadEntries`, `loadMembers`, `entriesOfMonth` (`src/ledger.js`); `vnd` (`src/format.js`); `samePerson` (`src/people.js`). Không viết hàm thay thế.
- Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/` (kể cả khi chạy thử); không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task.
- Agent không tự commit: xong mỗi task thì dừng để Nam đọc diff và tự quyết định commit.

---

### Task 1: Tạo `src/dues.js` tính người chưa nộp đủ và trường hợp mọi người nộp đủ

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`); `monthLabel` (`src/month.js`); `vnd` (`src/format.js`); `samePerson` (`src/people.js`).
- Produces: `unpaidMembers(entries, members, month) -> Array<{ name: string, missing: number }>`, `unpaidLines(entries, members, month) -> string[]` trong `src/dues.js`.

- [ ] **Step 1: Viết `src/dues.js`**

Viết theo CommonJS:
- `unpaidMembers(entries, members, month)`: lọc khoản của tháng bằng `entriesOfMonth(entries, month)`, chỉ giữ khoản nộp (`amount > 0`, không tính khoản chi số âm). Duyệt `members` theo đúng thứ tự hiện có, bỏ qua thành viên có `active !== true`. Với mỗi thành viên đang hoạt động, cộng dồn `amount` của các khoản nộp khớp tên bằng `samePerson(entry.name, member.name)`. Nếu tổng nộp `< MONTHLY_DUES`, thêm `{ name: member.name, missing: MONTHLY_DUES - paid }`.
- `unpaidLines(entries, members, month)`: gọi `unpaidMembers(entries, members, month)`. Nếu rỗng thì trả về `[\`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.\`]`. Ngược lại trả về mảng gồm dòng đầu `Tháng ${monthLabel(month)}: ${unpaid.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` và mỗi người một dòng `- ${u.name}: còn thiếu ${vnd(u.missing)}`.

- [ ] **Step 2: Viết unit test trong `test/dues.test.js`**

Dùng `node:test` và `node:assert` kiểm `unpaidLines` với `loadEntries()` và `loadMembers()`:
- Tháng `2026-11`: trả về đúng 3 dòng (`Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`), kiểm chứng cộng dồn của Bình (`"bình "` + `"Bình"`), khoản chi của Linh không trừ phần đã nộp, và An (`active: false`) bị bỏ qua.
- Tháng `2026-10`: trả về đúng 1 dòng (`Tháng 10/2026: mọi người đã nộp đủ.`).

- [ ] **Step 3: Kiểm tra unit test và dữ liệu**

Run: `npm test`
Expected (mã thoát 0): toàn bộ test cũ và test mới đều pass (0 fail).

Run: `git diff data/`
Expected (mã thoát 0): không in dòng nào (dữ liệu sổ quỹ giữ nguyên).

(Dừng lại để Nam đọc diff.)

---

### Task 2: Xử lý tháng chưa có khoản nộp nào trong `src/dues.js`

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `entriesOfMonth` (`src/ledger.js`), `monthLabel` (`src/month.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]` trả về dòng thông báo riêng khi tháng chưa có khoản nộp (`amount > 0`).

- [ ] **Step 1: Cập nhật `unpaidLines` trong `src/dues.js`**

Trước khi tính danh sách chưa nộp, lọc khoản nộp của tháng (`entriesOfMonth(entries, month).filter((e) => e.amount > 0)`). Nếu không có khoản nộp nào (tháng trống hoặc chỉ có khoản chi số âm), trả ngay `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`.

- [ ] **Step 2: Bổ sung test trong `test/dues.test.js`**

Thêm test kiểm:
- Tháng `2026-12` trên sổ thật: trả về `['Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.']`.
- Dữ liệu mẫu trong bộ nhớ có tháng chỉ chứa khoản chi (số âm, không có khoản nộp dương): vẫn trả về dòng báo chưa có khoản nộp nào.

- [ ] **Step 3: Kiểm tra unit test**

Run: `npm test`
Expected (mã thoát 0): toàn bộ test cũ và test mới đều pass (0 fail).

(Dừng lại để Nam đọc diff.)

---

### Task 3: Nối lệnh `unpaid` vào `src/app.js` cho tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`); `loadEntries`, `loadMembers` (`src/ledger.js`); `unpaidLines` (`src/dues.js`).
- Produces: lệnh dòng lệnh `node src/app.js unpaid <YYYY-MM>` in từng dòng kết quả và trả mã thoát 0.

- [ ] **Step 1: Nối nhánh `unpaid` trong `src/app.js`**

Import thêm `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Trong `main(args)`, thêm nhánh `if (command === 'unpaid')`: đọc tháng bằng `parseMonth(monthText)`, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log`, trả về `0`. Không viết logic tính toán trong `src/app.js`.

- [ ] **Step 2: Kiểm tra lệnh `unpaid` trên dữ liệu thật**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0):
```text
Tháng 10/2026: mọi người đã nộp đủ.
```

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0):
```text
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```

Run: `npm test`
Expected (mã thoát 0): toàn bộ test cũ và test mới đều pass (0 fail).

(Dừng lại để Nam đọc diff.)

---

### Task 4: Xử lý lỗi thiếu tháng hoặc tháng sai dạng và kiểm tra phần cũ không đổi

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`).
- Produces: thông báo lỗi qua `console.error` và mã thoát 1 khi thiếu đối số tháng hoặc tháng sai dạng `YYYY-MM`.

- [ ] **Step 1: Thêm kiểm tra đối số tháng cho nhánh `unpaid` trong `src/app.js`**

Làm giống nhánh `total`:
- Nếu `monthText === undefined`: gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả về `1`.
- Nếu `parseMonth(monthText)` trả `null`: gọi `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả về `1`.

- [ ] **Step 2: Kiểm tra báo lỗi đầu vào**

Run: `node src/app.js unpaid 11/2026`
Expected (mã thoát 1):
```text
Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)
```

Run: `node src/app.js unpaid`
Expected (mã thoát 1):
```text
Cách dùng: node src/app.js unpaid <YYYY-MM>
```

- [ ] **Step 3: Kiểm tra hồi quy lệnh cũ, test và dữ liệu**

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0):
```text
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
```

Run: `npm test`
Expected (mã thoát 0): toàn bộ test cũ và test mới đều pass (0 fail).

Run: `git diff data/`
Expected (mã thoát 0): không in dòng nào (dữ liệu sổ quỹ giữ nguyên).

(Dừng lại để Nam đọc diff.)
