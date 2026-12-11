# Validation Checklist — 08 · Web Portal — Highlights, Conversations, Quiz

> **Phạm vi:** 3 trang dữ liệu của portal: `/highlights`, `/conversations`, `/quiz`.
>
> **Cách test:** MỌI case đều chạy **trên giao diện FE** — người test đăng nhập portal, thao tác trực tiếp trên 3 trang (mở danh sách, sửa note, bấm Open page, đổi màu, xoá conversation, bulk wipe, mở review quiz, đổi filter…) và đối chiếu những gì **hiển thị**. Docs BE chỉ dùng làm căn cứ cho "Kỳ vọng" (màn hình phải hành xử thế nào), không test bằng cách gọi API hay inspect network.
>
> **Nguồn đối chiếu:**
> - FE: `ReadHead-FE/.docs/ui/web-dashboard.md` §4.5 (`/highlights`), §4.6 (`/conversations`), §4.7 (`/quiz`) — tên nút, bố cục, copy empty state, hành vi hiển thị
> - FE: `ReadHead-FE/.docs/ui/web-dashboard.md` §4.5–4.7 · FE-18/19/20 · ADR-07/13/16
> - BE: `error-codes.md` — dùng làm căn cứ kỳ vọng "màn hình hiện X": `SYNC_CONFLICT`, `HIGHLIGHT_NOT_FOUND`, `CONVERSATION_NOT_FOUND`, `CONVERSATION_BUSY`, `QUIZ_ALREADY_SUBMITTED`, `QUIZ_NOT_FOUND`, `INVALID_ANSWER_SET`, `CURSOR_EXPIRED`

## Quy ước

| Ký hiệu | Ý nghĩa |
|---|---|
| **Thao tác** | Bước người test thực hiện trên giao diện (mở trang nào, bấm gì, đổi filter gì) |
| **Kỳ vọng** | Điều phải hiển thị / xảy ra trên màn hình sau thao tác |
| `- [ ]` | Case này **phải** được vai trò đó validate; tick `[x]` khi PASS |
| *(ô trống)* | Vai trò không áp dụng |
| ⚠︎ | Spec im lặng — cần owner chốt trước khi validate |

**Vai trò:** SA = Solution Architect · OPS = DevOps · BA = Business Analyst · SEC = Security · DEV = Developer · QA = QA/Tester.
**Taxonomy:** HP (luồng chính) · BD (biên/giới hạn) · ER (tình huống lỗi) · NET (mất mạng/sự cố hạ tầng) · SYNC (nhiều máy/thiết bị) · UI (trình bày) · SEC (bảo mật) · QA (khả kiểm).

---

# A. `/highlights`

## F01 · Danh sách & filter

**Trace:** FE `web-dashboard.md` §4.5 (row: highlighted text, page title/URL, color chip, `user_note` preview, `created_at`; phân trang chuẩn 200/page; BE không hỗ trợ filter `from`/`to` — date filter client-side; `page_url` filter server-backed).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Mở trang `/highlights`, xem từng row và chuyển trang | Mỗi row hiển thị đủ: highlighted text, page title/URL, color chip, `user_note` preview, `created_at`; phân trang chuẩn (200/page) — chuyển trang thấy dữ liệu mới, không row trống lạ | | | - [ ] | | - [ ] | - [ ] | |
| F01-C2 | **SA:** Nhập filter `page_url` rồi dùng date filter (from/to) trên trang | Filter `page_url` cho danh sách lọc đúng (lọc phía server, phân trang vẫn chuẩn); date filter chỉ lọc trên các page đã fetch — không hiện kết quả "ảo" ngoài dữ liệu đang tải, không broken UI | - [ ] | | | | - [ ] | - [ ] | |
| F01-C3 | **HP:** Xoá 1 highlight ở máy khác → quay lại `/highlights` trên máy này sau khi sync | Trong danh sách KHÔNG BAO GIỜ hiện tombstone (row mờ "đã xoá" hay placeholder xám) — highlight đã xoá biến mất hẳn khỏi list | | | | | - [ ] | - [ ] | |
| F01-C4 | **UI:** Dùng tài khoản chưa có highlight nào → mở `/highlights` | Hiện đúng empty state: *"No highlights yet. Select text on any page and choose Highlight in the extension."* — không blank pane, không spinner treo | | | - [ ] | | - [ ] | - [ ] | |
| F01-C5 | **BD:** Chuẩn bị 1 highlight có màu lạ (không thuộc 4 màu chuẩn) từ extension → mở `/highlights` | Chip màu render an toàn theo fallback, row vẫn hiện đủ thông tin — trang không crash, không vỡ layout | | | | | - [ ] | - [ ] | Màu canonical: `yellow \| green \| blue \| pink` |
| F01-C6 | **SEC:** Đăng nhập tài khoản B → mở `/highlights` (kể cả thử deep-link ID highlight của tài khoản A) | Danh sách chỉ chứa highlights của B; highlight của A không hiện anywhere — vào ID người khác chỉ nhận màn "không tìm thấy", không lộ dữ liệu | | | | - [ ] | - [ ] | - [ ] | `403/404` chỉ là căn cứ: màn hình phải là không có data |
| F01-C7 | **BD:** Có đúng 200 highlights → mở `/highlights` → chuyển sang trang 2 | Trang 1 đủ 200 row; trang 2 hiện đúng 1 row cuối; các trang sau → empty state, không lỗi | | | | | - [ ] | - [ ] | |
| F01-C8 | **BD:** Mở list chứa highlighted text rất dài và text chứa mã HTML (vd `<b>`, `&amp;`) | Text dài bị truncate kèm tooltip xem đầy đủ; mã HTML hiển thị dưới dạng CHỮ nguyên văn (hiện literal `<b>`), không in đậm/manipulate — không execute gì | | | | - [ ] | - [ ] | - [ ] | |
| F01-C9 | **BD:** Chọn date filter from/to nằm ngoài phạm vi các page đã fetch → xem kết quả | ⚠︎ Kết quả thiếu hay ứng xử thế nào? UX phải được chốt (fetch thêm hay giới hạn phạm vi) — hiện trạng cần owner xác nhận trước khi PASS | | | - [ ] | | - [ ] | | ⚠︎ cần owner chốt |
| F01-C10 | **NET:** Ngắt mạng → mở `/highlights` (hoặc bấm Retry khi đang offline) | Hiện error state với nút Retry; KHÔNG blank pane, không spinner vô hạn; bấm Retry sau khi có mạng → danh sách load lại bình thường | | | | | - [ ] | - [ ] | |
| F01-C11 | **SYNC:** Tạo highlight mới ở máy A (extension) → chờ sync → mở `/highlights` máy B | Highlight mới xuất hiện trong list máy B sau sync pull — đúng nội dung, đúng màu, đúng thời gian | - [ ] | | | | - [ ] | - [ ] | |
| F01-C12 | **UI:** Mở `/highlights` và quan sát thứ tự các row | Mặc định sort theo `created_at` mới nhất lên đầu (desc); ⚠︎ có công cụ đổi sort hay không — cần owner chốt | | | - [ ] | | - [ ] | | ⚠︎ cần owner chốt |

## F02 · Edit / Delete / Jump-to-source

**Trace:** FE `web-dashboard.md` §4.5 (Edit optimistic; conflict flow chuẩn FE-18/ADR-13; xóa note bằng note rỗng; Delete confirm đơn; Jump-to-source CHỈ navigation; flag "no longer on page" → row muted).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Sửa note 1 highlight ở máy B (bản cũ) trong khi máy A vừa sửa xong cùng highlight → lưu ở máy B | Máy B hiện ngay bản sửa của mình (optimistic); sau đó modal conflict hiển thị rõ 2 lựa chọn: **giữ bản của tôi** (Keep local) / **nhận bản mới** (Accept cloud) — không tự ghi đè, không silent overwrite | - [ ] | | - [ ] | | - [ ] | - [ ] | Conflict flow FE-18 |
| F02-C2 | **HP:** Mở editor note → xoá trắng toàn bộ note → lưu; sau đó đổi màu highlight | Note xoá trắng → lưu xong ô `user_note` preview trên row trống hẳn (không hiện chữ "null" hay ghi chú rác); đổi màu → chip màu row đổi ngay thành màu mới | | | | | - [ ] | - [ ] | |
| F02-C3 | **ER:** Bấm lưu edit trên 1 highlight vừa bị xoá ở thiết bị khác | Row highlight biến mất khỏi danh sách + hiện toast thông báo (nội dung kiểu "highlight không còn tồn tại") — không lỗi đỏ, không crash | | | | | - [ ] | - [ ] | Màn hình tương ứng `HIGHLIGHT_NOT_FOUND` |
| F02-C4 | **HP:** Bấm xoá 1 highlight → xác nhận ở confirm dialog | Confirm đơn giản (1 bước); xác nhận xong row biến mất ngay khỏi list; máy khác cũng mất highlight này sau sync | | | - [ ] | | - [ ] | - [ ] | |
| F02-C5 | **HP:** Bấm "Open page" trên 1 row | Tab mới mở đúng `page_url` nguồn; trang chỉ được mở — web KHÔNG tự vẽ lại highlight, KHÔNG quét/re-check DOM, không hiện spinner "đang khôi phục" | - [ ] | | - [ ] | | - [ ] | - [ ] | Re-attachment là việc extension (FE-19) |
| F02-C6 | **HP:** Mở list chứa highlight có flag "no longer on page" (extension báo không còn trên trang) | Row hiển thị muted (mờ nhạt); vẫn bấm được edit, delete và "Open page"; web không tự verify lại trang — không badge "đang kiểm tra" | | | - [ ] | | - [ ] | - [ ] | |
| F02-C7 | **BD:** Mở 2 tab, gần như đồng thời edit 2 highlight khác nhau (cả 2 đều conflict) | Mỗi highlight hiện đúng 1 modal conflict riêng, nội dung không trộn lẫn giữa 2 row; resolve cái này không ảnh hưởng modal cái kia | | | | | - [ ] | - [ ] | |
| F02-C8 | **BD:** Sửa note khi offline (màn hình vẫn cập nhật optimistic) → mạng vẫn fail | Sau khi mạng lỗi, giá trị hiển thị rollback về đúng giá trị cũ + hiện toast lỗi; không có row nào kẹt trạng thái "đang lưu" vĩnh viễn | | | | | - [ ] | - [ ] | |
| F02-C9 | **BD:** Nhập note dài vượt giới hạn → lưu | Màn hình hiện lỗi validation ngay dưới ô note (không hiện mã lỗi trần), form giữ nguyên giá trị đã gõ | | | | | - [ ] | - [ ] | |
| F02-C10 | **BD:** Đổi màu cùng 1 highlight liên tục 10 lần thật nhanh | ⚠︎ Màu cuối cùng trên màn hình là màu chọn lần cuối và không rối màu/nhảy qua lại; cơ chế gom thao tác (debounce) hay gửi từng lần — cần owner chốt + không rơi vào conflict phiên bản | | | | | - [ ] | - [ ] | ⚠︎ cần owner chốt |
| F02-C11 | **SEC:** Lưu note chứa mã XSS (vd `<script>alert(1)</script>`) → xem lại ở list web VÀ popover extension | Note hiển thị như CHỮ thuần (literal), không hộp thoại nào bật ra, không script chạy; console sạch, không có dấu hiệu execute | | | | - [ ] | - [ ] | - [ ] | SEC — được phép mở DevTools console để xác nhận không execute |
| F02-C12 | **SYNC:** Máy B xoá 1 highlight; máy A đang giữ bản cũ và sửa note rồi lưu → xem modal conflict máy A | Modal nhận biết bản gốc đã bị xoá (tombstone-aware): mặc định chọn **Discard local** — xác nhận xong highlight KHÔNG sống lại trong danh sách | | | - [ ] | - [ ] | - [ ] | - [ ] | ADR-13 |
| F02-C13 | **QA:** Sửa note khi offline (optimistic local) → bật mạng lại để flush → nếu phát sinh conflict | Modal conflict hiện đúng và đầy đủ như case online; bản nháp không mất; không tự vứt bỏ bản sửa | | | | | - [ ] | - [ ] | Outbox ADR-07 |

---

# B. `/conversations`

## F03 · Danh sách & xem lại

**Trace:** FE `web-dashboard.md` §4.6 (list phân trang + `search`, đủ PageData counters; `ConversationSummary` không có `message_count`; xem lại infinite scroll lên trên; history không có citation array riêng; "Open page" theo `page_url`).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Mở `/conversations`, xem header/counter và gõ từ khoá vào ô search | Danh sách hiển thị đủ thông tin phân trang (tổng số, trang hiện tại, tổng trang); search lọc đúng theo từ khoá, kết quả cập nhật ngay trên màn hình | | | - [ ] | | - [ ] | - [ ] | |
| F03-C2 | **SA:** Quan sát từng row conversation trên list | Row KHÔNG hiển thị cột/chỉ số "số tin nhắn" — thông tin này không có trong dữ liệu danh sách và UI không bịa ra | - [ ] | | | | - [ ] | | |
| F03-C3 | **HP:** Mở 1 hội thoại dài → cuộn lên trên cùng | Tin nhắn cũ hơn được nạp thêm dần khi cuộn lên (fetch theo trang, giữ nguyên phần đã xem); KHÔNG tải toàn bộ hội thoại 1 lần, không nhảy vị trí cuộn | - [ ] | | | | - [ ] | - [ ] | `order=asc` + `keepPreviousData` |
| F03-C4 | **SA:** Mở lại hội thoại có câu trả lời AI từng trích nguồn khi chat trực tiếp | Phần hiển thị đúng nội dung đã lưu; KHÔNG có khối "citation metadata" bịa thêm như lúc live SSE — không render nguồn không tồn tại | | | | | - [ ] | | |
| F03-C5 | **HP:** Bấm "Open page" ở hội thoại CÓ nguồn; rồi ở hội thoại KHÔNG có nguồn | Có nguồn → tab mới mở đúng `page_url`; không có nguồn → nút ẩn hoặc mờ không bấm được (không mở trang trắng/lỗi) | | | | | - [ ] | - [ ] | |
| F03-C6 | **SEC:** Dùng tài khoản B dán deep-link tới 1 conversation của tài khoản A | Màn hình chỉ hiện thông báo "không tìm thấy" (giống hệt khi hội thoại thật sự không tồn tại); không lộ nội dung của A, không phân biệt "không thuộc về bạn" vs "không tồn tại" | | | | - [ ] | - [ ] | - [ ] | Anti-enumeration — màn hình tương ứng `CONVERSATION_NOT_FOUND` |
| F03-C7 | **BD:** Mở hội thoại có 1000+ tin nhắn → cuộn lên xuống liên tục | Cuộn mượt, nạp theo cửa sổ trang hợp lý; trang không chậm dần, không đứng hình, không tiêu RAM biến chứng (quan sát cảm giác máy) | | | | | - [ ] | - [ ] | |
| F03-C8 | **BD:** Search 1 tên trùng nhiều conversation → chuyển trang kết quả; rồi search chuỗi ký tự lạ (`%`, `'`, emoji) | Kết quả trùng chia trang đúng, không mất row; chuỗi ký tự lạ không làm trang crash — hiện empty state hoặc kết quả hợp lệ | | | | | - [ ] | - [ ] | |
| F03-C9 | **BD:** Mở lại hội thoại từng phát sinh quiz card bên trong (client-side) | ⚠︎ Quiz card có hiển thị trong history hay không? Cần owner chốt (dữ liệu quiz nằm ở trang `/quiz`, không phải trong messages) | | | - [ ] | | - [ ] | | ⚠︎ cần owner chốt |
| F03-C10 | **BD:** Mở lại hội thoại có tin nhắn ephemeral (Privacy Mode) đã hết TTL | ⚠︎ Hội thoại vẫn hiển thị nhưng turn đã biến mất ra sao? Copy/UX cần owner chốt — hiện trạng cần xác nhận | | | - [ ] | | - [ ] | | ⚠︎ cần owner chốt |
| F03-C11 | **NET:** Giữa lúc cuộn infinite scroll → ngắt mạng → bấm Retry khi có mạng lại | Vị trí cuộn được giữ nguyên (không nhảy về đầu trang); nạp lại thành công phần tin đang chờ; không duplicate tin nhắn | | | | | - [ ] | - [ ] | |
| F03-C12 | **SYNC:** Xoá 1 conversation ở máy A → máy B mở `/conversations` sau sync pull | Conversation đã xoá biến mất khỏi list máy B — không tombstone, không row mờ | - [ ] | | | | - [ ] | - [ ] | |

## F04 · Rename / Delete / Bulk wipe

**Trace:** FE `web-dashboard.md` §4.6 (Rename `{title}` 1–255, không version · Delete đang stream → thông báo "đang phát", không auto-retry (ADR-09) · Bulk wipe confirm destructive verbatim + backup disclosure, kết quả báo `skipped_streaming` · Mid-view tombstone).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Đổi tên 1 conversation (tên hợp lệ) → lưu; thử tên rỗng/quá dài → lưu | Tên mới cập nhật ngay trên list; tên rỗng/quá dài → lỗi validation hiện inline dưới ô nhập, không lưu, không vỡ form; rename không yêu cầu resolve phiên bản | - [ ] | | - [ ] | | - [ ] | - [ ] | 1–255 ký tự, KHÔNG version |
| F04-C2 | **ER:** Máy A đang stream trả lời trong 1 conversation → máy B bấm Delete conversation đó | Màn hình hiện modal/toast chờ thông báo conversation đang phát (streaming) — KHÔNG tự xoá, KHÔNG tự thử xoá lại (không auto-retry); user chờ stream xong rồi bấm lại | | | - [ ] | | - [ ] | - [ ] | Màn hình tương ứng `CONVERSATION_BUSY` — ADR-09 |
| F04-C3 | **HP:** Bấm "Delete all conversations" → ĐỌC kỹ confirm dialog | Confirm hiển thị đúng nguyên văn phạm vi: *"This permanently deletes all conversations across all your devices. Reading history is not affected."* + dòng backup disclosure; khẳng định mới xoá được | | | - [ ] | - [ ] | - [ ] | - [ ] | Copy verbatim bắt buộc |
| F04-C4 | **HP:** Chuẩn bị 1 conversation đang stream ở máy khác → chạy bulk wipe → đọc kết quả | Kết quả hiện đúng số conversation còn đang stream bị bỏ qua: *"...{n} conversation(s) were still streaming and were not deleted."* — số liệu khớp thực tế trên màn hình | | | | | - [ ] | - [ ] | `skipped_streaming` |
| F04-C5 | **HP:** Đang mở 1 conversation ở máy B → máy A xoá conversation đó → máy B sync pull | Row biến mất khỏi list; hội thoại đang mở bị khoá (không thao tác được), hiện toast, tự đưa user về danh sách | | | | | - [ ] | - [ ] | Mid-view tombstone |
| F04-C6 | **BD:** Đổi tên lần lượt: 1 ký tự → lưu; 255 ký tự → lưu; 0 ký tự → lưu; 256 ký tự → lưu | 1 và 255 ký tự được chấp nhận (tên cập nhật); 0 và 256 bị chặn bằng lỗi inline ngay trên form | | | | | - [ ] | - [ ] | Biên 1–255 |
| F04-C7 | **BD:** Trong khi 1 conversation đang stream → thử đổi tên conversation đó | ⚠︎ Cho phép hay chặn? Spec im lặng — cần owner chốt hành vi trước khi validate | | | | | - [ ] | - [ ] | ⚠︎ cần owner chốt |
| F04-C8 | **BD:** Dùng tài khoản KHÔNG có conversation nào → bấm "Delete all conversations" | ⚠︎ Confirm dialog vẫn hiện hay bị ẩn? Kết quả 0 conversation bị xoá phải xử lý sạch (không lỗi, không toast rác) — UX cần owner chốt | | | - [ ] | | - [ ] | | ⚠︎ cần owner chốt |
| F04-C9 | **BD:** Khi bulk wipe đang chạy → đồng thời xoá tay 1 conversation trong danh sách | Không hiện lỗi "xoá trùng"/double-delete; conversation bị xử lý đúng 1 lần; trạng thái cuối nhất quán giữa list và kết quả bulk | | | | | - [ ] | - [ ] | Idempotent |
| F04-C10 | **SEC:** Đổi tên conversation thành chuỗi chứa mã XSS → xem list web VÀ danh sách hội thoại trong extension | Tên hiển thị như CHỮ thuần, không script chạy, không hộp thoại lạ bật ra cả trên web lẫn extension | | | | - [ ] | - [ ] | - [ ] | SEC — được phép mở DevTools console để xác nhận không execute |
| F04-C11 | **SYNC:** Chạy bulk wipe ở máy A → máy B extension đang mở chat giữa hội thoại | Extension máy B nhận tombstone và xử lý đúng logic (khớp file 02 F11-C7); portal máy B cũng cập nhật list — 2 bên nhất quán | - [ ] | | | | - [ ] | - [ ] | |
| F04-C12 | **QA:** Chờ 1 conversation stream XONG → xoá ngay conversation đó | Không còn thông báo "đang phát"; xoá thành công, row biến mất sạch khỏi list | | | | | - [ ] | - [ ] | |

---

# C. `/quiz`

## F05 · Lịch sử quiz

**Trace:** FE `web-dashboard.md` §4.7 (row: `page_url`, `page_title`, `total_questions`, `score` — số câu đúng KHÔNG phải %, `is_submitted`, `created_at`, `submitted_at`; bài chưa làm → "Not taken"; filters `from/to/domain/status`).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Làm 1 quiz được 3/4 câu đúng → mở `/quiz` xem row đó | `score` hiển thị dạng SỐ CÂU ĐÚNG (3/4 hay 3, theo format chung của trang) — KHÔNG tự quy đổi thành phần trăm (không hiện "75%") | | | - [ ] | | - [ ] | - [ ] | |
| F05-C2 | **HP:** Mở `/quiz` chứa bài CHƯA làm (chưa submit) | Row hiện **"Not taken"**; mở vào chỉ xem được ở chế độ read-only; KHÔNG có nút retry/làm lại trên row hay trong review | | | | | - [ ] | - [ ] | |
| F05-C3 | **HP:** Đổi lần lượt filter from/to, domain, status (submitted/unsubmitted/all) → compose nhiều filter cùng lúc; rồi chọn bộ filter không có kết quả | Mỗi filter và tổ hợp filter cho danh sách đúng như mong đợi; tổ hợp rỗng → hiện đúng empty state: *"No quizzes yet. Generate one from any page in the extension."* — không blank | | | - [ ] | | - [ ] | - [ ] | |
| F05-C4 | **BD:** Chọn date filter with `from` SAU `to` | Trang chặn ngay trên máy (client-side) — không cho áp filter vô lý, hiện cảnh báo hoặc không áp dụng; không hiện kết quả sai | | | | | - [ ] | - [ ] | Như history F07-C4 file 06 |
| F05-C5 | **BD:** Xem list mặc định → rồi đổi status sang `all` | Cả hai trường hợp đều hiển thị đủ cả bài đã làm lẫn chưa làm; không tự lọc mất nhóm nào một cách âm thầm | | | | | - [ ] | - [ ] | |
| F05-C6 | **BD:** Xoá 1 domain khỏi reading history (anonymize) → mở `/quiz` xem bài của domain đó | ⚠︎ `page_title`/`page_url` được giữ nguyên hay ẩn/anonymize? Cần chốt với Delete All History anonymize semantics — hiện trạng cần owner xác nhận | | | - [ ] | | - [ ] | | ⚠︎ cần owner chốt |
| F05-C7 | **SEC:** Dùng tài khoản B dán deep-link tới 1 quiz của tài khoản A | Màn hình hiện thông báo không khả dụng — GIỐNG HỆT thông báo khi quiz hết hạn (không phân biệt được "của người khác" và "không tồn tại"); không lộ nội dung quiz của A | | | | - [ ] | - [ ] | - [ ] | Màn hình tương ứng `QUIZ_NOT_FOUND` — expiry indistinguishable |
| F05-C8 | **UI:** Mở `/quiz` với 1000+ bài → chuyển trang liên tục | Phân trang mượt, mỗi trang render nhanh, không giật lag, không treo tab | | | | | - [ ] | - [ ] | |

## F06 · Review / Resume

**Trace:** FE `web-dashboard.md` §4.7 (trước submit ẩn `correct_option`/`explanation`; sau submit có đủ `selected_option`/`is_correct`/`explanation`; bài đã nộp không làm lại; Privacy TTL 30 phút → "This quiz is no longer available").

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Từ list mở 1 quiz CHƯA submit để resume làm tiếp | Vào lại màn làm bài; trên màn hình CHỈ có câu hỏi + các lựa chọn — KHÔNG có đáp án đúng hay phần giải thích nào hiện anywhere trên trang trước khi nộp | | | | - [ ] | - [ ] | - [ ] | |
| F06-C2 | **ER:** Mở lại (hoặc nộp 2 lần) 1 quiz ĐÃ submit | Màn hình hiển thị chế độ review ĐÃ CHẤM (đáp án đã chọn, đúng/sai, giải thích) — KHÔNG hiện error banner đỏ, không chặn vào xem | | | - [ ] | | - [ ] | - [ ] | Màn hình tương ứng `QUIZ_ALREADY_SUBMITTED` — không hiện như lỗi |
| F06-C3 | **ER:** Chờ 1 quiz Privacy Mode quá 30 phút (hết TTL) → mở quiz đó từ list | Màn hình hiện đúng empty state: *"This quiz is no longer available"*; mở lại lần nữa không còn bản cũ (cache được dọn, không hiện quiz zombie) | | | | | - [ ] | - [ ] | Màn hình tương ứng `QUIZ_NOT_FOUND` |
| F06-C4 | **BD:** Nộp quiz ở máy A → máy B mở review cùng quiz sau sync | Máy B thấy bài đã chấm đầy đủ (đáp án chọn, đúng/sai, giải thích) — trạng thái submit đồng bộ giữa 2 máy | - [ ] | | | | - [ ] | - [ ] | |
| F06-C5 | **BD:** Mở 1 quiz cũ nhiều ngày (đã submit) | Vào thẳng chế độ review — chỉ đọc; mọi ô chọn đáp án khoá/không tương tác được, không cho sửa lại bài | | | | | - [ ] | - [ ] | |
| F06-C6 | **SEC:** Mở 1 quiz CHƯA nộp → nhìn kỹ toàn bộ nội dung trang hiện ra TRƯỚC KHI nộp (được phép mở DevTools console xem có log gì lạ) | Trên màn hình và console: mọi lựa chọn hiển thị như nhau, không có dấu tích đúng/sai, không có đoạn giải thích, không log nào in ra đáp án — đáp án không lộ trước khi nộp | | | | - [ ] | - [ ] | - [ ] | SEC — kiểm bằng mắt nội dung trang + console, KHÔNG inspect network |
| F06-C7 | **UI:** Mở review 1 quiz đã chấm | Hiển thị rõ ràng 3 lớp: đáp án ĐÃ CHỌN của user, đáp án ĐÚNG, và GIẢI THÍCH — phân biệt được bằng mắt, không chồng chữ, không thiếu khối nào | | | - [ ] | | - [ ] | - [ ] | |

## F07 · Biểu đồ accuracy

**Trace:** FE `web-dashboard.md` §4.7 (`/quiz/stats` cần cả `from`&`to`; `days[]` + `overall`; ngày không attempt có thể omit hoặc zero-entry — chart xử lý CẢ HAI shape; empty → "No quiz data").

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F07-C1 | **HP:** Đổi filter from/to qua các khoảng có ngày trống xen kẽ (làm quiz ngày 1, nghỉ ngày 2, làm ngày 3) | Chart vẽ đúng các ngày có attempt; ngày trống hiển thị như khoảng trống thật — KHÔNG vẽ thành lỗi gap, KHÔNG bịa cột 0 nhét ngoài trục; hành vi nhất quán dù ngày trống bị gửi kèm hay bị bỏ hẳn | - [ ] | | | | - [ ] | - [ ] | Xử lý cả 2 shape |
| F07-C2 | **HP:** Mở tab biểu đồ khi có dữ liệu; rồi dùng tài khoản chưa có quiz nào | Có data → khối `overall` (điểm tổng) hiển thị; không data → hiện đúng *"No quiz data"* — không chart rỗng méo mó, không lỗi | | | - [ ] | | - [ ] | - [ ] | |
| F07-C3 | **SA:** Bật filter theo phiên đọc/tab trên trang quiz | Lọc diễn ra ngay trên dữ liệu đã tải (theo `reading_session_id`) — danh sách lọc đúng mà không reload phân trang server; không gửi tham số tab lên server | - [ ] | | | | - [ ] | | Spec-gap decision §2 |
| F07-C4 | **BD:** Mở biểu đồ với 0 quiz (tài khoản mới) → xem khối `overall` | `overall` hiển thị trống/ẩn — KHÔNG hiện "NaN", "Infinity" hay số 0 bịa ra; vùng chart xử lý sạch | | | | | - [ ] | - [ ] | |
| F07-C5 | **BD:** Chọn filter from/to rộng 1 năm → xem chart | Chart với ~365 điểm vẫn render được — không treo, không vỡ layout, có thể đọc được (các điểm co cụm hợp lý) | | | | | - [ ] | - [ ] | |
| F07-C6 | **BD:** Mở chart sau khi làm các quiz có tỉ lệ lẻ (3/4 = 0.75) | Giá trị hiển thị trên chart nhất quán với list (số câu đúng); ⚠︎ format số trên chart (thập phân hay gì) — cần owner chốt | | | - [ ] | | - [ ] | | ⚠︎ cần owner chốt |
| F07-C7 | **SYNC:** Nộp 1 quiz ở máy A → máy B mở trang `/quiz` và tải lại biểu đồ | Biểu đồ máy B cập nhật điểm sau refetch — số ngày/điểm khớp với bài vừa nộp ở máy A | | | | | - [ ] | - [ ] | |

---

## Tổng kết file

- 7 chức năng · **71 case** (F01: 12 · F02: 13 · F03: 12 · F04: 12 · F05: 8 · F06: 7 · F07: 7).
- Case cần owner chốt: F01-C9, F01-C12, F02-C10, F03-C9, F03-C10, F04-C7, F04-C8, F05-C6, F07-C6.
- Điểm rủi ro validate cao nhất: F02 (conflict/tombstone), F04 (busy + bulk), F06 (leak pre-submit).
- Mọi case đều thực hiện được bằng thao tác trên giao diện 3 trang `/highlights`, `/conversations`, `/quiz`; không case nào yêu cầu gọi API trực tiếp hay inspect network (DevTools console chỉ dùng cho case SEC).
