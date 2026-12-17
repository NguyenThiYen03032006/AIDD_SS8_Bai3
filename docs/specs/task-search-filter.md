# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm (Hà làm app, chị Linh dùng khi họp sáng thứ Hai), mình muốn gõ một phần tên việc và bật các bộ lọc theo người phụ trách, trạng thái xong, khoảng hạn, để thấy ngay đúng những việc mình cần mà không phải cuộn cả danh sách.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự hiện nay trong danh sách (hoặc mã lỗi). Lệnh chạy trong Git Bash.
1. Tìm theo một phần tên: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
2. Không phân biệt hoa thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, việc #1, #5.
3. Không phân biệt dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Chữ đ gõ thành d: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc #4.
5. Khoảng trắng thừa ở đầu, cuối và giữa hai chữ: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20%20"` → HTTP 200, việc #1, #5.
6. Ô tìm rỗng (app gửi khi người dùng xóa ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6 như `GET /tasks`.
7. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`.
8. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5.
9. Kết hợp hai bộ lọc: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, việc #5.
10. Kết hợp ô tìm và hai bộ lọc: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, việc #3.
11. Khoảng hạn, tính cả hai đầu, bỏ việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5.
12. Chỉ có đầu cuối khoảng hạn, bỏ việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6.
13. Chỉ có đầu bắt đầu khoảng hạn, bỏ việc chưa đặt hạn: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13"` → HTTP 200, việc #3, #5, #6.
14. Kết hợp người phụ trách và khoảng hạn (người phụ trách chỉ có việc chưa đặt hạn): `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, `[]`.
15. Thành viên không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`.
16. Số thành viên sai dạng: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY`.
17. Ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY`.
18. Khoảng hạn ngược: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY`.
19. Tham số lọc rỗng (khác ô tìm): `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY` (tương tự với `done=`, `due_from=`, `due_to=`).
20. Tham số lạ (không hỗ trợ, gõ nhầm tên) phải báo lỗi: `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY`.
21. Không ảnh hưởng phần cũ: `node scripts/try-request.js GET /tasks` → HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY`; `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Sắp xếp và chia trang danh sách (lời chị Linh: lần này chưa cần; thứ tự giữ như danh sách hiện nay).
- Tìm theo tên người phụ trách hay trong trường khác ngoài tên việc (lời chị Linh: để lần sau).
- Tìm gần đúng khi gõ sai chính tả, xếp kết quả theo mức khớp.
- Endpoint mới hay đổi dạng phản hồi: vẫn là mảng việc đủ các trường như `GET /tasks` (lời Hà: app đang đọc đúng dạng đó).
- Giao diện ô tìm, nút lọc trên app (việc của Hà).

## Cách tìm và lọc đã chốt
- Thêm năm tham số query (`q`, `done`, `assignee_id`, `due_from`, `due_to`) vào `GET /tasks`, không thêm endpoint mới (cách 1, đề xuất của agent, Nam đồng ý); phản hồi giữ nguyên dạng mảng việc như hiện nay (lời Hà).
- Ô tìm (`q`) chỉ tìm trong tên việc (`title`), gõ một phần tên là ra (lời Hà, lời chị Linh). So tên không phân biệt hoa thường, dấu, và khoảng trắng thừa ở đầu, cuối, giữa hai chữ (lời Hà); đổi `đ`/`Đ` thành `d` để `d` khớp được `đ` (đề xuất của agent, Nam đồng ý).
- Bộ lọc gồm người phụ trách (`assignee_id`), trạng thái xong (`done` có sẵn), và khoảng hạn (`due_from`, `due_to`, tính cả hai đầu); nhiều bộ lọc (và ô tìm) cùng bật thì việc phải thỏa hết (lời Hà).
- Lọc theo hạn (`due_from`, `due_to`) bỏ các việc chưa đặt hạn (`due_date: null`), vì việc chưa đặt hạn không tính là việc có hạn trong tuần (lời chị Linh).
- Ô tìm rỗng (`q=`) là không tìm, trả danh sách như khi không truyền `q` (lời Hà); các tham số lọc khác (`done`, `assignee_id`, `due_from`, `due_to`) nếu truyền giá trị rỗng thì trả lỗi 400 mã `INVALID_QUERY`, giống `done=` hiện nay (Nam quyết).
- Tham số lạ (không hỗ trợ / gõ nhầm tên) trả lỗi 400 mã `INVALID_QUERY` thay vì bỏ qua (lời Hà).
- Không tìm thấy kết quả phù hợp trả HTTP 200 với mảng rỗng `[]` (lời Hà); `assignee_id` hợp lệ nhưng không có trong nhóm trả `[]`, không báo lỗi (đề xuất của agent, Nam đồng ý).
- Đầu vào sai dạng hoặc `due_from` sau `due_to` trả HTTP 400 mã `INVALID_QUERY` (rẽ nhánh theo `INVALID_QUERY` là lời Hà; quy tắc `due_from` sau `due_to` là đề xuất của agent, Nam đồng ý).

## Ràng buộc (từ AGENTS.md)
Tên tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn `INVALID_QUERY`, không thêm mã mới; dùng hàm có sẵn trong `src/utils/` (`parseId`, `parseFlag`, `isValidDate`, `cleanTitle`); cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm; `npm run check` sạch trước khi báo xong.

## Các cách đã cân nhắc
- Chọn: thêm tham số vào `GET /tasks`. App đang gọi đúng đường này, bộ lọc `done` cũng đã ở đây.
- Bỏ: endpoint mới `GET /tasks/search`. Hai chỗ cùng lọc `done`, app phải đổi đường gọi.
- Bỏ: app tải cả danh sách rồi tự lọc. Không bỏ dấu, không báo lỗi tham số giống nhau ở mọi nơi; danh sách dài dần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/utils/`; câu báo lỗi đi kèm mã `INVALID_QUERY`.
