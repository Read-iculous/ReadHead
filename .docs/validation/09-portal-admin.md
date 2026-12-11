# Validation Checklist — 09 · Web Portal — Admin (`/admin/*`)

> **Phạm vi:** Route guard, Quản lý User (`/admin/users`), Telemetry (`/admin/telemetry`), Feedback (`/admin/feedback`).
>
> **Cách test:** MỌI case đều chạy **trên giao diện FE** — người test (lần lượt với các tài khoản: admin, user thường, suspended user khi cần) thao tác trực tiếp trên web portal và đối chiếu những gì **hiển thị**. Docs BE chỉ dùng làm căn cứ cho "Kỳ vọng" (FE phải hành xử thế nào); mã lỗi BE chỉ đọc dưới dạng "màn hình hiện X" (toast/banner), **không test bằng cách gọi API**. DevTools console/network chỉ dùng cho case SEC (kiểm minh bạch, không lộ secret).
>
> **Nguồn đối chiếu:**
> - FE: `ReadHead-FE/.docs/ui/web-dashboard.md` §5 (admin: guard + Users + Telemetry + Feedback), §6 (shared states) · FE-31
> - BE: `error-codes.md` — màn hình có thể hiện: `403 FORBIDDEN_RESOURCE`, `400 CANNOT_MODIFY_SELF_STATUS` (Live), `400 LAST_ADMIN_LOCKOUT` (Planned BE-27), `404 USER_NOT_FOUND`, `503 SERVICE_DEGRADED`, `429` rate limit
> - BE: `endpoints.md` §10 (attack scenarios), FR-OPS-11/12 semantics (CLI bootstrap, aggregate feedback)

## Quy ước

| Ký hiệu | Ý nghĩa |
|---|---|
| **Thao tác** | Bước người test thực hiện trên giao diện (gõ URL, bấm nút, đổi filter, ở trang nào) |
| **Kỳ vọng** | Điều phải hiển thị / xảy ra trên màn hình sau thao tác |
| `- [ ]` | Case này **phải** được vai trò đó validate; tick `[x]` khi PASS |
| *(ô trống)* | Vai trò không áp dụng |
| ⚠︎ | Spec im lặng — cần owner chốt trước khi validate |

**Vai trò:** SA = Solution Architect · OPS = DevOps · BA = Business Analyst · SEC = Security · DEV = Developer · QA = QA/Tester.
**Taxonomy:** HP (luồng chính) · BD (biên/giới hạn) · ER (tình huống lỗi) · NET (mất mạng/sự cố hạ tầng) · SYNC (nhiều máy/thiết bị) · UI (trình bày) · SEC (bảo mật) · QA (khả kiểm).
**Môi trường test:** ≥2 admin (last-admin guard), user thường, suspended user; role đổi chỉ qua CLI BE; validate trên **JWT mode**.

---

## F01 · Route guard & phân quyền

**Trace:** `web-dashboard.md` §5 — role `admin` → `/admin`; non-admin → user portal + toast; `403 FORBIDDEN_RESOURCE` giữa phiên → purge admin state.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **SEC:** Đang login bằng **user thường** → gõ tay `/admin` vào address bar | Bị đẩy về trang cá nhân (user portal) + toast denied; KHÔNG flash dữ liệu admin (không bảng user, không số liệu telemetry ló lên trước khi redirect) | | | | - [ ] | - [ ] | - [ ] | |
| F01-C2 | **SEC:** Đang ở trang admin bằng tài khoản admin → admin đó bị revoke role giữa phiên (CLI BE) → thao tác tiếp trên trang admin (bấm menu, chuyển trang) | Bị redirect về user portal + toast *"Your admin access was revoked"*; toàn bộ dữ liệu admin biến mất khỏi màn hình | | | | - [ ] | - [ ] | - [ ] | Màn hình hiện `403 FORBIDDEN_RESOURCE` dạng toast revoked |
| F01-C3 | **SEC:** User thường gõ tay lần lượt `/admin/users`, `/admin/telemetry`, `/admin/feedback` | Cả 3 route con đều bị chặn y hệt C1: redirect + toast denied, không trang nào hiện bảng user hay chart | | | | - [ ] | - [ ] | - [ ] | SEC: có thể kiểm DevTools console/network — không lộ dữ liệu user ở mọi mức |
| F01-C4 | **BD:** Hệ thống chỉ còn 1 admin active → trên `/admin/users`, tìm cách đổi trạng thái chính row của mình | Controls self-row disabled nên không bấm được (UI chặn trước); nếu vẫn lọt qua đường khác — màn hình hiện thông báo policy (màn hình hiện `400 CANNOT_MODIFY_SELF_STATUS`), row giữ nguyên trạng thái | | | | - [ ] | - [ ] | - [ ] | Hệ thống không bao giờ không có admin |
| F01-C5 | **BD:** BE chạy đúng JWT mode → lần lượt login bằng admin rồi user thường, gõ tay `/admin` với từng tài khoản | Admin vào thẳng `/admin`; user thường bị chặn như C1 — guard nhận diện role đúng ở cả 2 vai trò, hành vi nhất quán | | - [ ] | | | - [ ] | | ⚠︎ chỉ validate trên JWT mode |

## F02 · Quản lý User — bảng & search

**Trace:** BE `GET /admin/users` — search ILIKE email/full_name (BE-27, debounced, AND với `status`).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Đăng nhập admin → vào `/admin/users` | Bảng hiện đủ cột: ID, Email, Role (chỉ hiển thị — KHÔNG có control đổi role), Full Name, Registration Date, Status (`Active \| Suspended \| Banned`) | - [ ] | | - [ ] | | - [ ] | - [ ] | Role chỉ đổi bằng CLI BE |
| F02-C2 | **HP:** Dò từng cột header của bảng user | KHÔNG có cột "Last Active" — dù cuộn hết bảng | | | - [ ] | | - [ ] | - [ ] | BE không có data |
| F02-C3 | **HP:** Gõ từ khóa vào ô search (ngừng gõ), chọn thêm filter status, rồi gõ từ khóa không khớp user nào | Kết quả chỉ cập nhật sau khi ngừng gõ (debounced); search + status filter áp dụng cùng lúc (AND); không khớp → *"No users match"* | | | - [ ] | | - [ ] | - [ ] | |
| F02-C4 | **SEC:** Duyệt bảng user qua mọi trang → mở DevTools console của trang admin | Màn hình KHÔNG hiển thị password hash, token hay secret nào — chỉ các cột công khai | | | | - [ ] | - [ ] | - [ ] | SEC: kiểm console minh bạch |
| F02-C5 | **BD:** Gõ các ký tự đặc biệt `%`, `_`, `\` vào ô search | Không lỗi màn hình, không văng exception; ký tự được escape đúng (xử lý như chuỗi thường) — bảng vẫn render bình thường | | | | - [ ] | - [ ] | - [ ] | Không injection |
| F02-C6 | **BD:** Gõ `@gmail.com` vào ô search | Trả về đúng các user có email chứa chuỗi đó (khớp một phần theo ILIKE) | | | | | - [ ] | - [ ] | |
| F02-C7 | **BD:** Hệ thống có 1000+ users → chuyển trang + search liên tục | Phân trang hoạt động, search mượt — trang không đơ, không nhảy row | | | | | - [ ] | - [ ] | |
| F02-C8 | **UI:** Xem status pill của user ở cả 3 trạng thái → đổi ngôn ngữ vi↔en trong `/preferences` → xem lại | Pill màu phân biệt rõ 3 trạng thái; chữ trên pill đổi theo ngôn ngữ, không sót ô chữ lỗi key | | | - [ ] | | - [ ] | - [ ] | |
| F02-C9 | **QA:** Trên tab khác, đăng ký user mới qua `/register` → quay lại `/admin/users` (refetch) | User mới xuất hiện trong bảng | | | | | - [ ] | - [ ] | |

## F03 · Status actions (Suspend/Ban/Reactivate)

**Trace:** BE `PATCH /admin/users/{id}/status` — thu hồi ngay session target; guards `CANNOT_MODIFY_SELF_STATUS` (Live), `LAST_ADMIN_LOCKOUT` (Planned BE-27).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Bấm Suspend rồi Ban trên 1 user thường (user đó đang đăng nhập extension + web ở máy khác) | Row đổi status pill **ngay lập tức**; phía user: phiên extension + web chết ngay cả hai bên (thấy blocked-state — file 10 F02-C2) | - [ ] | | - [ ] | | - [ ] | - [ ] | Hiệu lực tức thời, KHÔNG có nút "revoke sessions" riêng |
| F03-C2 | **SEC:** Nhìn row của chính admin đang đăng nhập trong bảng | Controls Suspend/Ban trên row đó disabled — không bấm được, UI không bao giờ submit lên chính mình (backstop: nếu cố, màn hình hiện `400 CANNOT_MODIFY_SELF_STATUS`) | | | | - [ ] | - [ ] | - [ ] | |
| F03-C3 | **ER:** Hệ thống chỉ còn 1 admin active → bấm Suspend/Ban vào admin active cuối (từ phiên admin khác còn sống) | Toast *"Cannot lock the last active administrator"* + row rollback về status cũ | | | - [ ] | | - [ ] | - [ ] | ⚠︎ xác nhận BE-27 Live — màn hình hiện `400 LAST_ADMIN_LOCKOUT` |
| F03-C4 | **ER:** User vừa bị xóa tài khoản trong lúc admin đang mở bảng → bấm action trên row cũ | Toast "User no longer exists" (màn hình hiện `404 USER_NOT_FOUND`) | | | | | - [ ] | - [ ] | |
| F03-C5 | **HP:** Suspend 1 user thường → trên máy user đó, mở web portal + extension | User thấy blocked-state screen *"Your account has been suspended."* — không vào được portal, không dùng được extension | | | - [ ] | | - [ ] | - [ ] | Matrix `401 USER_SUSPENDED` — file 10 F02-C2 |
| F03-C6 | **HP:** Bấm Reactivate trên user vừa suspend → user đăng nhập lại từ `/login` | Login thành công bình thường; phiên cũ trước khi suspend KHÔNG sống lại — user phải login mới | | | | | - [ ] | - [ ] | |
| F03-C7 | **BD:** Bấm Ban trên admin khác (còn ≥1 admin active khác) → admin bị ban thử login lại | Ban thành công (pill Banned); admin bị ban không login được — blocked-state như user thường | | | | - [ ] | - [ ] | - [ ] | |
| F03-C8 | **BD:** User đang có 2 stream AI chạy → bấm Suspend user đó | Streams dừng ngay khi phiên bị thu hồi — không có stream nào tiếp tục chạy ngầm kéo dài billing | | | | | - [ ] | - [ ] | |
| F03-C9 | **BD:** Bấm Suspend 2 lần thật nhanh trên cùng row | Nút disable khi in-flight — chỉ có 1 lần thay đổi trạng thái, không double-submit | | | | | - [ ] | - [ ] | |
| F03-C10 | **SEC:** Lần lượt bấm Suspend / Ban / Reactivate trên các user | Mỗi lần đổi status thành công đều được ghi audit trail phía BE (tác nhân, đối tượng, hành động, thời điểm) — kiểm BE-side `GET /admin/audit-logs`; portal không có UI audit (out of FE MVP scope) | | - [ ] | | - [ ] | - [ ] | - [ ] | BE-side |
| F03-C11 | **UI:** Bấm action đổi status trên 1 row rồi buộc BE từ chối (vd lỗi tạm thời) | Row optimistic update pill ngay khi bấm; khi bị từ chối (4xx) → row rollback về trạng thái cũ — không nhấp nháy sai trạng thái | | | | | - [ ] | - [ ] | |

## F04 · Send reset link

**Trace:** BE `POST /admin/users/{id}/send-reset-link` (BE-19) — cap 3/h/email chia sẻ forgot-password.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Bấm "Send reset link" trên 1 row user → đọc dialog → bấm xác nhận | Dialog confirm *"Send a password reset email to {user_email}?…"*; sau đó toast trung tính anti-enumeration *"If that account exists, a reset link has been sent."* — không tiết lộ account có tồn tại hay không | | | - [ ] | - [ ] | - [ ] | - [ ] | |
| F04-C2 | **SEC:** Duyệt toàn bộ flow reset link trên màn hình admin (dialog, toast, trang kết quả) | Admin KHÔNG bao giờ thấy hay đặt password của user — chỉ gửi link qua email | | | | - [ ] | - [ ] | | |
| F04-C3 | **ER:** Bấm send vượt cooldown (đã hết hạn mức giờ) | Toast thông báo cooldown + controls trên row disable tạm thời (màn hình hiện `429` rate limit) | | - [ ] | | | - [ ] | - [ ] | |
| F04-C4 | **BD:** Send 3 lần trong 1 giờ cho cùng email → lần thứ 4; sau đó user tự request forgot-password ở trang public | Lần 4 bị chặn cooldown; cap chia sẻ với forgot-password: request của user cũng tính vào cùng hạn mức → cũng bị chặn `429` | | - [ ] | | | - [ ] | - [ ] | |
| F04-C5 | **BD:** Bấm send trên row user đã bị xóa | Toast "User no longer exists" (màn hình hiện `404 USER_NOT_FOUND`) | | | | | - [ ] | - [ ] | |
| F04-C6 | **QA:** User mở hộp thư thật → bấm link reset trong email → đặt password mới → login từ `/login` | Email đến thật; reset thành công; login OK | | | | | - [ ] | - [ ] | |

## F05 · Telemetry / System Health

**Trace:** BE `GET /admin/telemetry?timeframe=24h|7d|30d` — `total_requests`, `provider_split`, error rate + breakdown, `avg_latency_ms`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Vào `/admin/telemetry` → đổi timeframe 24h → 7d → 30d | Mỗi lần đổi: refetch + cards cập nhật đúng — request volume, provider split (pie/bar), error rate, `avg_latency_ms` | | - [ ] | - [ ] | | - [ ] | - [ ] | |
| F05-C2 | **HP:** Xem error breakdown khi BE chưa trả field breakdown | Chỉ render total error rate — KHÔNG bịa các ô zero cho breakdown | | | | | - [ ] | - [ ] | |
| F05-C3 | **ER:** Redis BE sập (degraded) → vào `/admin/telemetry` | Chart giữ data lần fetch thành công cuối ở trạng thái **dimmed** + banner "Telemetry temporarily unavailable — try again"; retry CHỈ khi bấm tay; các mục admin khác vẫn bấm được (navigable); không crash, không zero giả | - [ ] | - [ ] | - [ ] | | - [ ] | - [ ] | Màn hình hiện `503 SERVICE_DEGRADED` dạng banner |
| F05-C4 | **HP:** Instance mới sạch (chưa có AI request) → vào telemetry | Zero-state cards *"No AI requests in this timeframe yet"* + empty-chart placeholder; không NaN, không error | | | | | - [ ] | - [ ] | |
| F05-C5 | **SEC:** Xem toàn bộ trang telemetry ở mọi timeframe | Chỉ thấy aggregate counters (số lượng, tỉ lệ) — KHÔNG BAO GIỜ có text/prompt của user hiện trên màn hình | | | | - [ ] | - [ ] | - [ ] | SEC: kiểm DevTools console/network minh bạch — không lộ nội dung hội thoại |
| F05-C6 | **SA:** Duyệt hết menu/mục trong admin portal | KHÔNG có mục "Audit logs" nào — BE có API nhưng **out of FE MVP scope** (không build UI, không store) | - [ ] | | - [ ] | | - [ ] | | |
| F05-C7 | **BD:** Xem `avg_latency_ms` ở các timeframe | Hiển thị hợp lý đơn vị ms; không số âm, không NaN | | | | | - [ ] | - [ ] | |
| F05-C8 | **BD:** Xem provider split khi có provider mới chưa có data | Tổng split vẫn 100%; chart không vỡ với provider rỗng | | | | | - [ ] | - [ ] | |
| F05-C9 | **NET:** Ngắt mạng (lỗi thường, không phải degraded) → refetch telemetry | Banner lỗi generic + giữ data cũ dimmed — không trắng trang, không crash | | | | | - [ ] | - [ ] | |
| F05-C10 | **BD:** Đổi timeframe liên tục thật nhanh 24h↔7d↔30d | Chart không lộn xộn — debounce/abort request cũ, kết quả cuối đúng timeframe đang chọn | | | | | - [ ] | - [ ] | |
| F05-C11 | **QA:** Từ máy user chạy 10 AI requests (cố tình để 1 request fail) → vào telemetry xem lại | Counters tăng đúng 10; error rate khớp 1/10 | | - [ ] | | | - [ ] | - [ ] | |

## F06 · Feedback

**Trace:** BE `GET /admin/feedback` phân trang — BE redact `comment` server-side; FE masking idempotent (WeakMap/Set).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Vào `/admin/feedback`, đọc các row trên trang đang mở | Helpful/unhelpful counts là tổng của các row **trang hiện tại** (tally client-side) | | | - [ ] | | - [ ] | - [ ] | |
| F06-C2 | **SA:** Tìm metric "% satisfaction" trên trang | KHÔNG có metric "% satisfaction" — FE không tự tính từ paginated rows (sai lệch do pagination) | - [ ] | | - [ ] | | - [ ] | | |
| F06-C3 | **HP:** Xem reason chip của từng feedback | Chỉ có chip canonical `inaccurate \| hallucination \| harmful \| other`; giá trị lạ từ row cũ render như `other` | | | | | - [ ] | - [ ] | |
| F06-C4 | **SEC:** Xem comment chứa PII trên list → chuyển trang rồi quay lại (mask chạy lại) | Comment hiển thị đã che PII (BE redact + FE mask); mask lần 2 không làm hỏng text — nội dung y hệt lần đầu (idempotent) | | | | - [ ] | - [ ] | - [ ] | SEC: console không in raw comment |
| F06-C5 | **SEC:** Xem toàn bộ trang feedback (list + chi tiết comment) | Admin không truy cập nội dung hội thoại hay định danh cá nhân — chỉ thấy feedback + comment đã redact | | | | - [ ] | - [ ] | - [ ] | SEC: kiểm DevTools network/console minh bạch |
| F06-C6 | **HP:** Instance chưa có feedback nào → vào `/admin/feedback` | *"No feedback yet"* | | | - [ ] | | - [ ] | - [ ] | |
| F06-C7 | **BD:** Feedback 1000+ items → chuyển trang liên tục | Phân trang mượt; tally chỉ tính trang hiện tại — không nhầm với tổng toàn bộ | | | | | - [ ] | - [ ] | |
| F06-C8 | **BD:** Xem comment chứa nhiều loại PII (email + phone + thẻ) → xem comment rỗng | Mọi loại PII đều được mask hết; comment rỗng render không lỗi | | | | | - [ ] | - [ ] | - [ ] | |
| F06-C9 | **UI:** Chọn filter theo reason (1 chip có data, 1 chip không có data) | Danh sách lọc đúng chip đã chọn; kết quả rỗng → empty state rõ ràng | | | | | - [ ] | - [ ] | |
| F06-C10 | **QA:** Từ extension (file 02 F15), user gửi 1 feedback → admin refresh `/admin/feedback` | Feedback mới xuất hiện sau refresh; reason hiển thị đúng chip tương ứng | | | | | - [ ] | - [ ] | |

---

## Tổng kết file

- 6 chức năng · **52 case**.
- Case cần owner chốt: F01-C5, F03-C3 (BE status), F05-C10.
- Điều kiện test: ≥2 admin + users mọi trạng thái; JWT mode.
- Điểm rủi ro validate cao nhất: F05-C5 (privacy isolation), F03-C2 (self-guard), F03-C10 (audit trail).
- Mọi case đều quan sát được qua những gì hiển thị trên giao diện; setup hệ thống (đổi role, xóa user, dừng Redis, sinh traffic) làm trên CLI/hạ tầng BE, còn validate thì đối chiếu trên màn hình.
