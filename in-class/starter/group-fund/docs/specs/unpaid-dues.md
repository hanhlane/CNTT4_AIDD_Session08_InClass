# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng, kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → kết quả in ra đúng từng chữ → mã thoát.
1. Tháng có người chưa nộp đủ (cộng dồn nhiều lần nộp, so tên bỏ khoảng trắng và không phân biệt hoa thường, bỏ qua khoản chi và người đã rời nhóm, giữ thứ tự thành viên trong sổ): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Tháng mọi người đang trong nhóm đã nộp đủ (khoản chi không trừ vào phần đã nộp): `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ quỹ: `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Tháng gõ sai dạng (in lỗi ra stderr): `node src/app.js unpaid 11/2026` → `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Thiếu đối số tháng (in lỗi ra stderr): `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
6. Không ảnh hưởng phần cũ: `npm test` qua hết → mã thoát 0; `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0.
7. Chỉ đọc, không ghi hay sửa dữ liệu sổ quỹ: sau khi chạy các lệnh trên, `git diff data/` không in dòng nào → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc tự động (chị Linh tự nhắn từ danh sách in ra).
- Ghi hay sửa sổ quỹ (`data/ledger.json`, `data/members.json`).
- Chuyển tiền nộp dư sang tháng sau (tiền nộp dư ở một tháng không cấn trừ cho tháng khác).
- Tính nghĩa vụ nộp theo ngày vào nhóm hoặc ngày rời nhóm (chỉ xét `active: true` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` và `MONTHLY_DUES`, `loadEntries`, `loadMembers`, `entriesOfMonth` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; chạy `npm test` qua hết; agent không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid <YYYY-MM>` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
