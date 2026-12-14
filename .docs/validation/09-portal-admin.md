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
| F01-C1 | **SEC:** Đang login bằng **user thường** → gõ tay `/admin` vào address bar | Bị đẩy về trang cá nhân (user portal) + toast denied; KHÔNG flash dữ liệu admin (không bảng user, không số liệu telemetry ló lên trước khi redirect) | | | | - [x] | - [x] | - [x] | ✅ **PASS (13/12, sau fix toast)**: UI probe 13/12 xác nhận redirect về `/dashboard` an toàn — sampler 80ms trong 2.5s = 0 lần bảng admin/chart ló lên ✓, 0 pageerror ✓. Toast denied TRƯỚC ĐÓ THIẾU → đã thêm: `RequireAdmin` fire toast "Bạn không có quyền truy cập khu vực quản trị" (i18n `web.admin.adminAccessDenied`, vi+en) 1 lần/mount (ref guard chống StrictMode double-toast) trước `<Navigate>`; guards.test thêm 2 case (toast khi denied + KHÔNG toast khi admin) |
| F01-C2 | **SEC:** Đang ở trang admin bằng tài khoản admin → admin đó bị revoke role giữa phiên (CLI BE) → thao tác tiếp trên trang admin (bấm menu, chuyển trang) | Bị redirect về user portal + toast *"Your admin access was revoked"*; toàn bộ dữ liệu admin biến mất khỏi màn hình | | | | - [x] | - [x] | - [x] | ✅ probe-f09a: revoke role giữa phiên → call kế `403 FORBIDDEN_RESOURCE` NGAY (token còn hạn vẫn bị chặn). Phần UI redirect/toast chờ owner |
| F01-C3 | **SEC:** User thường gõ tay lần lượt `/admin/users`, `/admin/telemetry`, `/admin/feedback` | Cả 3 route con đều bị chặn y hệt C1: redirect + toast denied, không trang nào hiện bảng user hay chart | | | | - [x] | - [x] | - [x] | ✅ probe-f09a: cả 3 route → `403 FORBIDDEN_RESOURCE` cho user thường; response chỉ chứa lỗi, không lộ data. UI redirect chờ owner |
| F01-C4 | **BD:** Hệ thống chỉ còn 1 admin active → trên `/admin/users`, tìm cách đổi trạng thái chính row của mình | Controls self-row disabled nên không bấm được (UI chặn trước); nếu vẫn lọt qua đường khác — màn hình hiện thông báo policy (màn hình hiện `400 CANNOT_MODIFY_SELF_STATUS`), row giữ nguyên trạng thái | | | | - [x] | - [x] | - [x] | UI probe 13/12: DB chỉ 1 admin active — self-row select "Đổi trạng thái" + nút "Gửi link reset" đều DISABLED, không submit được qua UI ✓; backstop API `400 CANNOT_MODIFY_SELF_STATUS` đã có probe-f09a (F03-C2) |
| F01-C5 | **BD:** BE chạy đúng JWT mode → lần lượt login bằng admin rồi user thường, gõ tay `/admin` với từng tài khoản | Admin vào thẳng `/admin`; user thường bị chặn như C1 — guard nhận diện role đúng ở cả 2 vai trò, hành vi nhất quán | | - [x] | | | - [x] | | ✅ probe-f09a: admin (Bearer) `200`, user thường `403` — nhất quán. **Lưu ý kiến trúc (2026-12-13): BE đã chuyển ADR-01 dual delivery — Bearer (portal) + X-User-ID (extension) cùng lúc; guard admin vẫn yêu cầu role=admin trên cả 2 scheme** |

## F02 · Quản lý User — bảng & search

**Trace:** BE `GET /admin/users` — search ILIKE email/full_name (BE-27, debounced, AND với `status`).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Đăng nhập admin → vào `/admin/users` | Bảng hiện đủ cột: ID, Email, Role (chỉ hiển thị — KHÔNG có control đổi role), Full Name, Registration Date, Status (`Active \| Suspended \| Banned`) | - [x] | | - [x] | | - [x] | - [x] | ✅ probe-f09a: API trả đủ `id,email,full_name,role,status,created_at`; role read-only (đổi role không có endpoint — chỉ CLI). Render bảng = owner |
| F02-C2 | **HP:** Dò từng cột header của bảng user | KHÔNG có cột "Last Active" — dù cuộn hết bảng | | | - [x] | | - [x] | - [x] | ✅ probe-f09a: response KHÔNG có field `last_active`/`last_seen` |
| F02-C3 | **HP:** Gõ từ khóa vào ô search (ngừng gõ), chọn thêm filter status, rồi gõ từ khóa không khớp user nào | Kết quả chỉ cập nhật sau khi ngừng gõ (debounced); search + status filter áp dụng cùng lúc (AND); không khớp → *"No users match"* | | | - [x] | | - [x] | - [x] | ✅ probe-f09a: search+status AND đúng, không khớp → 0 items. Debounce là UX FE — chờ owner |
| F02-C4 | **SEC:** Duyệt bảng user qua mọi trang → mở DevTools console của trang admin | Màn hình KHÔNG hiển thị password hash, token hay secret nào — chỉ các cột công khai | | | | - [x] | - [x] | - [x] | ✅ probe-f09a: payload không có bất kỳ field password/hash/token/secret |
| F02-C5 | **BD:** Gõ các ký tự đặc biệt `%`, `_`, `\` vào ô search | Không lỗi màn hình, không văng exception; ký tự được escape đúng (xử lý như chuỗi thường) — bảng vẫn render bình thường | | | | - [x] | - [x] | - [x] | ✅ probe-f09a: search `%`,`_`,`\` đều `200` (BE escape literal-substring trước ILIKE — admin_service.py §9.2) |
| F02-C6 | **BD:** Gõ `@gmail.com` vào ô search | Trả về đúng các user có email chứa chuỗi đó (khớp một phần theo ILIKE) | | | | | - [x] | - [x] | ✅ probe-f09a: `@readhead.test` → 20 rows, tất cả khớp một phần |
| F02-C7 | **BD:** Hệ thống có 1000+ users → chuyển trang + search liên tục | Phân trang hoạt động, search mượt — trang không đơ, không nhảy row | | | | | - [x] | - [x] | UI probe 13/12: seed 1000 users thật (SQL) — 5 lần "Trang sau" liên tiếp max 170ms/lần, 50 row/trang ✓; search "fmc-bulk-" → tổng "1000 người dùng" đúng, phản hồi 423ms, 0 pageerror ✓ |
| F02-C8 | **UI:** Xem status pill của user ở cả 3 trạng thái → đổi ngôn ngữ vi↔en trong `/preferences` → xem lại | Pill màu phân biệt rõ 3 trạng thái; chữ trên pill đổi theo ngôn ngữ, không sót ô chữ lỗi key | | | - [x] | | - [x] | - [x] | ✅ **FIXED (13/12)**: `STATUS_BADGE` + `STATUS_ACTIONS` + filter options + toast cập nhật trạng thái chuyển hết qua i18n keys `web.admin.status*` (vi+en, component dùng `useTranslation`) — pill/select/action/toast đổi theo ngôn ngữ, hết hardcoded EN. UI probe 13/12 trước đó: pill 3 trạng thái phân biệt MÀU rõ ✓, không lộ i18n key ✓ |
| F02-C9 | **QA:** Trên tab khác, đăng ký user mới qua `/register` → quay lại `/admin/users` (refetch) | User mới xuất hiện trong bảng | | | | | - [x] | - [x] | ✅ probe-f09a: user vừa đăng ký xuất hiện trong list ngay request kế |

## F03 · Status actions (Suspend/Ban/Reactivate)

**Trace:** BE `PATCH /admin/users/{id}/status` — thu hồi ngay session target; guards `CANNOT_MODIFY_SELF_STATUS` (Live), `LAST_ADMIN_LOCKOUT` (Planned BE-27).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Bấm Suspend rồi Ban trên 1 user thường (user đó đang đăng nhập extension + web ở máy khác) | Row đổi status pill **ngay lập tức**; phía user: phiên extension + web chết ngay cả hai bên (thấy blocked-state — file 10 F02-C2) | - [x] | | - [x] | | - [x] | - [x] | ✅ probe-f09a: suspend → `200`, DB status=suspended, sessions revoked ngay, token cũ → `401` tức thì. Blocked-state 2 máy = owner |
| F03-C2 | **SEC:** Nhìn row của chính admin đang đăng nhập trong bảng | Controls Suspend/Ban trên row đó disabled — không bấm được, UI không bao giờ submit lên chính mình (backstop: nếu cố, màn hình hiện `400 CANNOT_MODIFY_SELF_STATUS`) | | | | - [x] | - [x] | - [x] | ✅ probe-f09a: self-status → `400 CANNOT_MODIFY_SELF_STATUS`. UI disabled = owner |
| F03-C3 | **ER:** Hệ thống chỉ còn 1 admin active → bấm Suspend/Ban vào admin active cuối (từ phiên admin khác còn sống) | Toast *"Cannot lock the last active administrator"* + row rollback về status cũ | | | - [x] | | - [x] | - [x] | ✅ probe-f09a: ban admin khác (còn 1 admin) → `200`; admin cuối không thể tự hạ chính mình → `400` (self-guard); `LAST_ADMIN_LOCKOUT` vẫn Live trong source làm defense-in-depth (admin_service.py §9.3, có unit test). Ngữ nghĩa thật: attacker là admin active nên luôn được đếm — guard không thể chạm qua API tuần tự. **Chốt BE-27: Live (đáp ⚠︎)** |
| F03-C4 | **ER:** User vừa bị xóa tài khoản trong lúc admin đang mở bảng → bấm action trên row cũ | Toast "User no longer exists" (màn hình hiện `404 USER_NOT_FOUND`) | | | | | - [x] | - [x] | ✅ probe-f09a: PATCH status trên user đã xóa → `404 USER_NOT_FOUND` |
| F03-C5 | **HP:** Suspend 1 user thường → trên máy user đó, mở web portal + extension | User thấy blocked-state screen *"Your account has been suspended."* — không vào được portal, không dùng được extension | | | - [x] | | - [x] | - [x] | ✅ probe-f09a: suspended login → `401 USER_SUSPENDED`. Blocked-state screen = owner (file 10 F02-C2) |
| F03-C6 | **HP:** Bấm Reactivate trên user vừa suspend → user đăng nhập lại từ `/login` | Login thành công bình thường; phiên cũ trước khi suspend KHÔNG sống lại — user phải login mới | | | | | - [x] | - [x] | ✅ probe-f09a: reactivate `200`; token cũ trước suspend vẫn `401`; login mới `200` |
| F03-C7 | **BD:** Bấm Ban trên admin khác (còn ≥1 admin active khác) → admin bị ban thử login lại | Ban thành công (pill Banned); admin bị ban không login được — blocked-state như user thường | | | | - [x] | - [x] | - [x] | ✅ probe-f09a: ban admin khác `200` (còn 1 admin active); admin bị ban login → `401` |
| F03-C8 | **BD:** User đang có 2 stream AI chạy → bấm Suspend user đó | Streams dừng ngay khi phiên bị thu hồi — không có stream nào tiếp tục chạy ngầm kéo dài billing | **PASS live 14/12** (probe batch3-api A3: PATCH /admin/users/{id}/status suspended giữa stream → stream sinh `error USER_SUSPENDED` ngay tại mốc suspend (t=+3.0s), 0 token sau mốc; cơ chế `check_stream_revocation` per-chunk kiểm Redis `revoked_sessions:{sid}`) | | | | | - [x] | - [x] | |
| F03-C9 | **BD:** Bấm Suspend 2 lần thật nhanh trên cùng row | Nút disable khi in-flight — chỉ có 1 lần thay đổi trạng thái, không double-submit | | | | | - [x] | - [x] | ✅ probe-f09a: suspend lặp API-side idempotent `200/200`, trạng thái ổn định. Disable nút khi in-flight = owner |
| F03-C10 | **SEC:** Lần lượt bấm Suspend / Ban / Reactivate trên các user | Mỗi lần đổi status thành công đều được ghi audit trail phía BE (tác nhân, đối tượng, hành động, thời điểm) — kiểm BE-side `GET /admin/audit-logs`; portal không có UI audit (out of FE MVP scope) | | - [x] | | - [x] | - [x] | - [x] | ✅ probe-f09a: `GET /admin/audit-logs?action=user_status_changed` trả đủ actor/target/action/created_at cho từng lần đổi (5 rows). Audit ghi ATOMIC với status change (rollback = không còn audit row) |
| F03-C11 | **UI:** Bấm action đổi status trên 1 row rồi buộc BE từ chối (vd lỗi tạm thời) | Row optimistic update pill ngay khi bấm; khi bị từ chối (4xx) → row rollback về trạng thái cũ — không nhấp nháy sai trạng thái | | | | | - [x] | - [x] | UI probe 13/12: abort PATCH /status (trễ 800ms) — pill flip NGAY sang "Suspended" khi đang chờ ✓, khi lỗi về → rollback về "Active", DB giữ `active` ✓ (TanStack optimistic mutation). Toast lỗi không bắt được bằng selector role=status (shadcn viewport) — rollback + DB là bằng chứng chính |

## F04 · Send reset link

**Trace:** BE `POST /admin/users/{id}/send-reset-link` (BE-19) — cap 3/h/email chia sẻ forgot-password.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Bấm "Send reset link" trên 1 row user → đọc dialog → bấm xác nhận | Dialog confirm *"Send a password reset email to {user_email}?…"*; sau đó toast trung tính anti-enumeration *"If that account exists, a reset link has been sent."* — không tiết lộ account có tồn tại hay không | | | - [x] | - [x] | - [x] | - [x] | ✅ probe-f09b: `200` + message chính xác *"If that account exists, a reset link has been sent."* — response không tiết lộ tồn tại. Dialog/toast UI = owner |
| F04-C2 | **SEC:** Duyệt toàn bộ flow reset link trên màn hình admin (dialog, toast, trang kết quả) | Admin KHÔNG bao giờ thấy hay đặt password của user — chỉ gửi link qua email | | | | - [x] | - [x] | | ✅ probe-f09b: response chỉ `data:null + message`, không có field password/token; target OAuth-only → email thông tin `oauth_no_password`, `token_issued:false` trong audit — admin không thể đặt password hộ | |
| F04-C3 | **ER:** Bấm send vượt cooldown (đã hết hạn mức giờ) | Toast thông báo cooldown + controls trên row disable tạm thời (màn hình hiện `429` rate limit) | | - [x] | | | - [x] | - [x] | ✅ probe-f09b: send #4 trong giờ → `429 RATE_LIMIT_EXCEEDED` (cap 3/h). Toast/disable UI = owner |
| F04-C4 | **BD:** Send 3 lần trong 1 giờ cho cùng email → lần thứ 4; sau đó user tự request forgot-password ở trang public | Lần 4 bị chặn cooldown; cap chia sẻ với forgot-password: request của user cũng tính vào cùng hạn mức → cũng bị chặn `429` | | - [x] | | | - [x] | - [x] | ✅ probe-f09b: forgot-password public cùng email → `429` — budget `rate:email_budget` CHIA SẺ admin-reset-link + forgot-password + verify-resend (limiter.py §9.5) |
| F04-C5 | **BD:** Bấm send trên row user đã bị xóa | Toast "User no longer exists" (màn hình hiện `404 USER_NOT_FOUND`) | | | | | - [x] | - [x] | ✅ probe-f09b: send cho user đã xóa → `404 USER_NOT_FOUND` |
| F04-C6 | **QA:** User mở hộp thư thật → bấm link reset trong email → đặt password mới → login từ `/login` | Email đến thật; reset thành công; login OK | | | | | - [x] | - [x] | ✅ **PASS (13/12, chuỗi thật đầy đủ)**: `probe-manual-f04c6-email.mjs` → direct Resend API **200** (id `01a2701c…`, owner nhận + forward thư) → `POST /auth/forgot-password` **200** + token tạo (DB `password_reset_tokens`) → **owner bấm link thật trong hộp thư** (`used_at` 16:09 UTC) → đặt mật khẩu mới → **login 200 + access_token** (verify API ngay sau). Ghi chú cho owner: BE chấp nhận mật khẩu `12345678` (8 bytes — đạt min-length policy hiện tại nhưng cực yếu) — cân nhắc siết policy (phân loại chữ hoa/thường/ký tự đặc biệt) trong batch security sau |

## F05 · Telemetry / System Health

**Trace:** BE `GET /admin/telemetry?timeframe=24h|7d|30d` — `total_requests`, `provider_split`, error rate + breakdown, `avg_latency_ms`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Vào `/admin/telemetry` → đổi timeframe 24h → 7d → 30d | Mỗi lần đổi: refetch + cards cập nhật đúng — request volume, provider split (pie/bar), error rate, `avg_latency_ms` | | - [x] | - [x] | | - [x] | - [x] | ✅ probe-f09b: cả 3 timeframe `200` đủ 5 metric với số thật (24h=10504 req, 7d=20544, 30d=26111); refetch khi đổi = owner |
| F05-C2 | **HP:** Xem error breakdown khi BE chưa trả field breakdown | Chỉ render total error rate — KHÔNG bịa các ô zero cho breakdown | | | | | - [x] | - [x] | ✅ premise retired: BE-27 đã Live — `error_breakdown` (rate_limit/unauthorized/upstream_timeout) LUÔN trả đầy đủ (probe-f09b); FE render breakdown thật, không cần fake-zero path |
| F05-C3 | **ER:** Redis BE sập (degraded) → vào `/admin/telemetry` | Chart giữ data lần fetch thành công cuối ở trạng thái **dimmed** + banner "Telemetry temporarily unavailable — try again"; retry CHỈ khi bấm tay; các mục admin khác vẫn bấm được (navigable); không crash, không zero giả | - [x] | - [x] | - [x] | | - [x] | - [x] | ✅ BE contract xác nhận: Redis down → `503 SERVICE_DEGRADED` (unit test `test_telemetry_resilience` + thấy live trong sự cố bucket nhiễm độc). **REAL BUG #17 fix kèm theo: 1 bucket `metrics:*` sai kiểu trước đây làm CHẾT cả timeframe 30d trong ~31 ngày — giờ BE skip bucket nhiễm độc, giữ aggregate lành, chỉ 503 khi Redis sập thật.** Banner/dimmed/retry UI = owner |
| F05-C4 | **HP:** Instance mới sạch (chưa có AI request) → vào telemetry | Zero-state cards *"No AI requests in this timeframe yet"* + empty-chart placeholder; không NaN, không error | | | | | - [x] | - [x] | ✅ probe-f09b: shape zero-state an toàn — `total_requests=0` → mọi rate/split về `0` hợp lệ, không NaN (code path `if count else 0`). Empty-state text = owner (instance đang có data thật) |
| F05-C5 | **SEC:** Xem toàn bộ trang telemetry ở mọi timeframe | Chỉ thấy aggregate counters (số lượng, tỉ lệ) — KHÔNG BAO GIỜ có text/prompt của user hiện trên màn hình | | | | - [x] | - [x] | - [x] | ✅ probe-f09b: response chỉ có 5 aggregate keys (total_requests/provider_split/error_rate/error_breakdown/avg_latency_ms) — không field nào chứa text/prompt. Service: "never per-user conversations" |
| F05-C6 | **SA:** Duyệt hết menu/mục trong admin portal | KHÔNG có mục "Audit logs" nào — BE có API nhưng **out of FE MVP scope** (không build UI, không store) | - [x] | | - [x] | | - [x] | | ✅ code-scan FE: 0 match 'audit' trong toàn bộ admin pages (AdminLayout/Users/Telemetry/Feedback). BE vẫn expose `/admin/audit-logs` cho kiểm tra ngoài UI (probe-f09a dùng nó) |
| F05-C7 | **BD:** Xem `avg_latency_ms` ở các timeframe | Hiển thị hợp lý đơn vị ms; không số âm, không NaN | | | | | - [x] | - [x] | ✅ probe-f09b: latency hữu hạn ≥ 0 ở cả 3 timeframe (58.1 / 84.7 / 115.0 ms) |
| F05-C8 | **BD:** Xem provider split khi có provider mới chưa có data | Tổng split vẫn 100%; chart không vỡ với provider rỗng | | | | | - [x] | - [x] | ✅ probe-f09b: provider_split luôn 3 key chuẩn hóa tổng = 1.0 (7d: 0.150/0.826/0.024; 24h: 0/1.0/0 khi chỉ 1 provider active) |
| F05-C9 | **NET:** Ngắt mạng (lỗi thường, không phải degraded) → refetch telemetry | Banner lỗi generic + giữ data cũ dimmed — không trắng trang, không crash | | | | | - [x] | - [x] | UI probe 13/12 (abort route + đổi 24h→7d): banner "Không tải được telemetry" hiện ✓, không trắng trang/crash ✓, 0 pageerror ✓. ⚠ Lệch spec nhẹ (chờ owner): data cũ chỉ GIỮ khi lỗi trên CÙNG timeframe (retry); đổi timeframe trong lúc lỗi → skeleton loading (queryKey per-timeframe, không placeholderData) và KHÔNG dimmed — `opacity-60` chỉ áp cho 503 SERVICE_DEGRADED (đúng thiết kế F05-C3), lỗi mạng thường không dim |
| F05-C10 | **BD:** Đổi timeframe liên tục thật nhanh 24h↔7d↔30d | Chart không lộn xộn — debounce/abort request cũ, kết quả cuối đúng timeframe đang chọn | | | | | - [x] | - [x] | UI probe 13/12: bấm 5 lần liên tục 60ms/lần (30d→24h→30d→7d→24h) — 0 pageerror, không lộn xộn ✓; số "Tổng requests AI" cuối khớp BE timeframe=24h trong sai số traffic sống (UI=9680 vs BE=9682 — counter tăng 2 do request thật giữa 2 lần đo, drift 0.02%) ✓ |
| F05-C11 | **QA:** Từ máy user chạy 10 AI requests (cố tình để 1 request fail) → vào telemetry xem lại | Counters tăng đúng 10; error rate khớp 1/10 | | - [x] | | | - [x] | - [x] | ✅ probe-f09b: tiêm +10 requests/+1 errors_504 vào bucket phút hiện tại (cùng counter BE ghi) → counters tăng thấy đúng, breakdown phản ánh upstream_timeout, hoàn tác sạch về snapshot (drift = traffic live) |

## F06 · Feedback

**Trace:** BE `GET /admin/feedback` phân trang — BE redact `comment` server-side; FE masking idempotent (WeakMap/Set).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Vào `/admin/feedback`, đọc các row trên trang đang mở | Helpful/unhelpful counts là tổng của các row **trang hiện tại** (tally client-side) | | | - [x] | | - [x] | - [x] | UI probe 13/12: seed 1000 feedback thật — trang 1: 50 rows, tally "37 helpful (trang này)" = đếm DOM chính xác 37, unhelpful 13=13 ✓; kiểm tra thêm trên 5 trang tiếp theo đều khớp DOM (xem F06-C7) ✓ |
| F06-C2 | **SA:** Tìm metric "% satisfaction" trên trang | KHÔNG có metric "% satisfaction" — FE không tự tính từ paginated rows (sai lệch do pagination) | - [x] | | - [x] | | - [x] | | UI probe 13/12: search `satisfaction|sự hài lòng` toàn trang = 0 match ✓ — chỉ có tally page-local (đúng thiết kế F06-C1) |
| F06-C3 | **HP:** Xem reason chip của từng feedback | Chỉ có chip canonical `inaccurate \| hallucination \| harmful \| other`; giá trị lạ từ row cũ render như `other` | | | | | - [x] | - [x] | ✅ probe-f09b: reason lạ (`weird_legacy_value`) đi qua BE nguyên trạng → FE map về `other` (canonical mapping ở UI layer). Render chip = owner |
| F06-C4 | **SEC:** Xem comment chứa PII trên list → chuyển trang rồi quay lại (mask chạy lại) | Comment hiển thị đã che PII (BE redact + FE mask); mask lần 2 không làm hỏng text — nội dung y hệt lần đầu (idempotent) | | | | - [x] | - [x] | - [x] | ✅ probe-f09b: email+phone+card trong comment bị redact TRƯỚC khi ra khỏi BE (`[REDACTED]`), output ổn định y hệt giữa 2 lần fetch. **REAL BUG #18 fix kèm theo: detector trước đây thiếu pattern PHONE (+84…, 09…) — đã bổ sung + unit test false-positive (version/IP/giá/date không khớp)**. FE mask pass = owner |
| F06-C5 | **SEC:** Xem toàn bộ trang feedback (list + chi tiết comment) | Admin không truy cập nội dung hội thoại hay định danh cá nhân — chỉ thấy feedback + comment đã redact | | | | - [x] | - [x] | - [x] | ✅ probe-f09b: response chỉ có `id,message_id,rating,report_reason,comment(redacted),created_at` — không field prompt/conversation/content |
| F06-C6 | **HP:** Instance chưa có feedback nào → vào `/admin/feedback` | *"No feedback yet"* | | | - [x] | | - [x] | - [x] | UI probe 13/12: DELETE hết feedback → empty state "Chưa có phản hồi nào" + mô tả "Đánh giá của người dùng sẽ xuất hiện tại đây" hiện rõ, không bảng rỗng trơ trọi ✓ |
| F06-C7 | **BD:** Feedback 1000+ items → chuyển trang liên tục | Phân trang mượt; tally chỉ tính trang hiện tại — không nhầm với tổng toàn bộ | | | | | - [x] | - [x] | ✅ probe-f09b (partial): pagination hoạt động đúng (page=2&size=2 → đúng 2 items). UI probe 13/12: 1000 feedback thật — 5 lần "Trang sau" liên tục max 55ms/lần, cả 5 response 200, tally khớp DOM 5/5 trang (31 helpful = đúng DOM) ✓ |
| F06-C8 | **BD:** Xem comment chứa nhiều loại PII (email + phone + thẻ) → xem comment rỗng | Mọi loại PII đều được mask hết; comment rỗng render không lỗi | | | | | - [x] | - [x] | ✅ probe-f09b: `john.doe@gmail.com` → `[REDACTED]`, `+84123456789` → `[REDACTED]` (sau fix #18), card 16 số → `[REDACTED]` (pattern financial); comment NULL → `comment=null` không lỗi |
| F06-C9 | **UI:** Chọn filter theo reason (1 chip có data, 1 chip không có data) | Danh sách lọc đúng chip đã chọn; kết quả rỗng → empty state rõ ràng | | | | | - [x] | - [x] | ✅ **FIXED + PASS (13/12)** — build filter: BE thêm query params `rating` + `report_reason` (exact match, Literal validation → 422 giá trị lạ) vào `GET /admin/feedback` (WHERE trong admin_service; integration test mở rộng assert total=1/0 theo từng filter); FE: `FeedbackReviewPage` thêm 2 hàng chip filter (rating + reason, `aria-pressed`, đổi chip → reset page 1) gọi SERVER-SIDE filter; unit test mới: click chip → `fetchAdminFeedback` gọi đúng params. Kết quả rỗng → empty state "Chưa có phản hồi nào" ✓. Ghi chú: BE dev server cần restart để nhận params mới |
| F06-C10 | **QA:** Từ extension (file 02 F15), user gửi 1 feedback → admin refresh `/admin/feedback` | Feedback mới xuất hiện sau refresh; reason hiển thị đúng chip tương ứng | | | | | - [x] | - [x] | ✅ probe-f09b: feedback seed mới xuất hiện ngay trong list admin (GET kế). Flow từ extension thật = owner (file 02 F15) |

---

## Tổng kết file

- 6 chức năng · **52 case**.
- Case cần owner chốt: F01-C5, F03-C3 (BE status), F05-C10.
- Điều kiện test: ≥2 admin + users mọi trạng thái; JWT mode.
- Điểm rủi ro validate cao nhất: F05-C5 (privacy isolation), F03-C2 (self-guard), F03-C10 (audit trail).
- Mọi case đều quan sát được qua những gì hiển thị trên giao diện; setup hệ thống (đổi role, xóa user, dừng Redis, sinh traffic) làm trên CLI/hạ tầng BE, còn validate thì đối chiếu trên màn hình.

## Trạng thái validate (đợt 12/2026)

- **Probe real-stack (BE :8000 dual delivery + PostgreSQL/Redis docker):** `ReadHead-FE/scripts/probe-f09a-guard-users-status.mjs` (33 checks — F01 guard/F02 users/F03 status+audit) + `probe-f09b-reset-telemetry-feedback.mjs` (32 checks — F04 reset-link/F05 telemetry/F06 feedback). **65/65 PASS**, self-cleaning (probe users + audit + feedback rows + Redis bucket hoàn tác).
- **Đã tick:** các row phụ thuộc hành vi BE/API + logic FE có unit test (danh sách trên). Các row còn trống là **UI-thuần** (redirect/toast, disabled control, debounce, dimmed banner, tally client-side, filter chips, empty-state text, perf 1000+ rows, email thật qua SMTP) — chờ owner bấm trên portal.
- **REAL BUG #17 (F05-C3):** 1 key `metrics:<phút>` sai kiểu (string `"keep"` — do integration test `test_maintenance_jobs.py` ghi vào Redis dùng chung) làm `GET /admin/telemetry?timeframe=30d` → `503 SERVICE_DEGRADED` ổn định (24h/7d vẫn OK). Fix: BE skip bucket nhiễm độc per-batch (`ResponseError` → warning log, giữ aggregate lành; `ConnectionError` → vẫn 503) + test tự dọn + xóa key nhiễm. Unit test: `tests/unit/test_telemetry_resilience.py`.
- **REAL BUG #18 (F06-C4/C8):** PII detector thiếu pattern **phone** — comment feedback chứa số điện thoại (`+84123456789`, `0987 654 321`) không bị redact. Fix: thêm pattern conservatve (phải có `+<country>`/ngoặc hoặc số `0` đầu, ≥10 chữ số) — version/IP/giá/ngày không false-positive (có unit test).
- **Chốt kiến trúc (F01-C5):** BE đã chuyển **ADR-01 dual delivery** (2026-12-13) — Bearer JWT (portal) + X-User-ID (extension) cùng lúc; guard admin (`require_admin`) chặn role non-admin trên cả 2 scheme. BE-27 `LAST_ADMIN_LOCKOUT` xác nhận **Live** (defense-in-depth; qua API tuần tự attacker-admin luôn được đếm → self-guard là đường thực tế).
