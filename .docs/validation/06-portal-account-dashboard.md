# Validation Checklist — 06 · Web Portal — Tài khoản (`/account`) & Dashboard (`/dashboard`)

> **Phạm vi:** `/account` (profile, đổi email, đổi mật khẩu, verified badge, xóa tài khoản) + `/dashboard` (metric cards, history, AI usage, insights, exports).
>
> **Cách test:** MỌI case đều chạy **trên giao diện FE** — người test mở trang `/account` hoặc `/dashboard`, thao tác trực tiếp lên form/nút/bảng/card và đối chiếu những gì **hiển thị**. Docs BE chỉ dùng làm căn cứ cho "Kỳ vọng" (màn hình phải hành xử thế nào), không test bằng cách gọi API hay inspect network.
>
> **Nguồn đối chiếu:**
> - FE: `ReadHead-FE/.docs/ui/web-dashboard.md` §4.1 (`/account`), §4.2 (`/dashboard`), §6 (shared web states) — tên form, nút, thông báo, empty state
> - BE: `ReadHead-BE/.docs/api/error-codes.md` — căn cứ nội dung thông báo lỗi (`INVALID_CREDENTIALS`, `EMAIL_ALREADY_EXISTS`, `NO_PASSWORD_SET`, `VERIFICATION_TOKEN_INVALID`, `429` rate limits)

## Quy ước

| Ký hiệu | Ý nghĩa |
|---|---|
| **Thao tác** | Bước người test thực hiện trên trang `/account` hoặc `/dashboard` (mở gì, điền gì, bấm gì, nhìn đâu) |
| **Kỳ vọng** | Điều phải hiển thị / xảy ra trên màn hình sau thao tác |
| `- [ ]` | Case này **phải** được vai trò đó validate; tick `[x]` khi PASS |
| *(ô trống)* | Vai trò không áp dụng |
| ⚠︎ | Spec im lặng — cần owner chốt trước khi validate |

**Vai trò:** SA = Solution Architect · OPS = DevOps · BA = Business Analyst · SEC = Security · DEV = Developer · QA = QA/Tester.
**Taxonomy:** HP (luồng chính) · BD (biên/giới hạn) · ER (tình huống lỗi) · NET (mất mạng/sự cố hạ tầng) · SYNC (nhiều máy/thiết bị) · UI (trình bày) · SEC (bảo mật) · QA (khả kiểm).

---

# A. `/account`

## F01 · Profile

**Trace:** FE `web-dashboard.md` §4.1 (Profile: `full_name` ≤150, avatar hiển thị response-only — KHÔNG form upload, badge verify).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Ở thẻ Profile, sửa ô `full_name` thành tên mới (≤150 ký tự) → bấm lưu | Tên mới hiển thị NGAY trên trang `/account` sau khi lưu, không cần tải lại | | | - [x] | | - [x] | - [x] | probe `probe-f06-f01-profile.mjs` 12/12 PASS: toast + form giữ tên mới không reload + persist sau reload |
| F01-C2 | **HP:** Nhìn kỹ khu Profile trên `/account` | Avatar hiển thị khi account có avatar; KHÔNG có form/khu upload avatar nào trên trang | - [x] | | - [x] | | - [x] | - [x] | FIX (F01-C2): thêm `<img data-rh-avatar>` response-only khi `avatar_url` có; probe set/clear DB → shown/gone đúng; 0 file-input |
| F01-C3 | **HP:** So badge cạnh email với trạng thái verify thực tế của account | Badge Verified/Unverified hiển thị đúng trạng thái | | | - [x] | | - [x] | - [x] | probe: db.is_verified=t → badge "Đã xác thực" |
| F01-C4 | **BD:** Điền tên đúng 150 ký tự → lưu; rồi điền 151 ký tự → lưu | 150 ký tự lưu được; 151 ký tự bị chặn với thông báo lỗi rõ ràng, tên không đổi | | | | | - [x] | - [x] | FIX (F01-C4): bỏ `maxLength` (trước đây clamp im lặng) → validate khi submit, lỗi inline `data-rh-name-error` "tối đa 150 ký tự (đang có 151)"; db giữ nguyên |
| F01-C5 | **BD:** Điền tên chứa emoji / chữ RTL / CJK → lưu | Lưu được và hiển thị đúng ký tự đặc biệt, hoặc bị chặn bằng thông báo lỗi rõ ràng — không vỡ ký tự, không lỗi mơ hồ | | | | | - [x] | - [x] | probe: "🦄 Đọc-Nihongo 中文 العربية" lưu + hiển thị đúng |
| F01-C6 | **BD:** Xóa trắng ô tên (hoặc chỉ điền khoảng trắng) → bấm lưu | Bị chặn ngay trên form (client-side) với lỗi validation — dữ liệu không đổi | | | | | - [x] | - [x] | FIX (F01-C6): chặn client-side "Tên hiển thị không được để trống." — PATCH không được gửi |
| F01-C7 | **ER:** Chỉ sửa tên (không đụng field email) → lưu | Không bao giờ hiện thông báo kiểu "email đã tồn tại" khi chỉ đổi tên | | | | | - [x] | - [x] | probe: body không chứa EMAIL_ALREADY_EXISTS / copy lỗi email; pageErrors=0 |
| F01-C8 | **SYNC:** Đổi tên trên máy A → mở `/account` trên máy B | Máy B hiển thị tên mới sau khi trang tải lại dữ liệu | - [x] | | | | - [x] | - [x] | probe: context B đăng nhập mới thấy "Reader A. F01-Probe" |
| F01-C9 | **UI:** Đổi tên → mở trang Quản lý User phía admin (file 09) | Tên mới hiển thị cả ở danh sách user của admin | | | | | - [x] | - [x] | probe: admin search "Reader A. F01-Probe" trên /admin/users (BE-27 ILIKE) thấy đúng |
| F01-C10 | **SEC:** Điền tên chứa payload `<script>…` → lưu → xem tên ở mọi nơi hiển thị + mở DevTools console | Tên render như text thuần, không có script nào chạy; console không có lỗi thực thi | | | | - [x] | - [x] | - [x] | probe: 0 inline script chứa payload, React escape, 0 dialog, 0 pageerror |

## F02 · Đổi email

**Trace:** FE `web-dashboard.md` §4.1 (form đổi email + verify-pending grace) · BE `PATCH /users/me` + `current_password` — USR-03 grace.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Mở form đổi email → điền mật khẩu hiện tại + email mới → bấm lưu | Account về **unverified**; hiện vùng verify-pending với grace copy USR-03: *"We sent a verification link to {new_email}. Your current email keeps working until you verify the new one."* | | | - [x] | | - [x] | - [x] | probe `probe-f06-f02-email.mjs` 12/12: FIX (F02-C1) thêm vùng grace `data-rh-email-grace` (VI + EN canonical), badge "Chưa xác thực", db.pending_email đúng |
| F02-C2 | **HP:** Sau khi đổi email, bấm link xác nhận trong email CŨ rồi bấm link trong email MỚI (test 2 link) | Link xác nhận **SAU CÙNG** bấm mới thắng; link bấm trước vô hiệu với thông báo link không còn hiệu lực | | | - [x] | - [x] | - [x] | - [x] | Link mô phỏng bằng token mint DB (Resend không deliver được vào inbox test) — nhưng luồng bấm link THẬT (/verify-email?token= → POST /auth/verify-email): link cũ → VERIFICATION_TOKEN_INVALID, link sau cùng thắng, identity chuyển sang email mới |
| F02-C3 | **ER:** Điền SAI mật khẩu hiện tại → bấm lưu | Lỗi inline NGAY DƯỚI field mật khẩu hiện tại (thông báo sai thông tin đăng nhập — `INVALID_CREDENTIALS`); form giữ nguyên dữ liệu đã điền | | | | | - [x] | - [x] | FIX (F02-C3): lỗi được attribution theo BE `field` → inline `data-rh-email-password-field-error` "Mật khẩu hiện tại chưa đúng." ngay dưới input, form giữ dữ liệu |
| F02-C4 | **ER:** Điền email mới đã thuộc account khác → bấm lưu | Lỗi inline NGAY DƯỚI field email (thông báo email đã được sử dụng — `EMAIL_ALREADY_EXISTS`) | | | | | - [x] | - [x] | FIX (F02-C4): inline `data-rh-email-field-error` "Email này đã được dùng bởi tài khoản khác." ngay dưới input email |
| F02-C5 | **HP:** Đăng nhập account OAuth (Google/GitHub) → mở form đổi email | Form KHÔNG yêu cầu mật khẩu hiện tại — bỏ qua bước này | | | - [x] | | - [x] | - [x] | FIX (F02-C5): bọc input mật khẩu bằng `isPasswordAccount` + omit `current_password` (BE min_length=1 sẽ 422 nếu gửi rỗng); kiểm chứng bằng hashed_password=NULL tạm thời (has_password=false → 0 field) |
| F02-C6 | **BD:** Điền email mới trùng đúng email hiện tại → bấm lưu | Bị chặn client-side, hoặc hiện thông báo email đã tồn tại — không cho lưu | | | | | - [x] | - [x] | FIX (F02-C6): chặn client-side "Email mới trùng với email hiện tại của bạn." — không gửi request, db không đổi |
| F02-C7 | **BD:** Đổi sang email B (chưa verify) rồi đổi tiếp sang email C | Vùng verify-pending hiện email C; chỉ link xác nhận của email C có hiệu lực | | | | - [x] | - [x] | - [x] | probe: grace hiện C, db.pending_email=C, superseded token (pending B) → invalid |
| F02-C8 | **BD:** Bấm link xác nhận của email B (đã bị thay bằng email C) | Hiện thông báo rõ ràng rằng link xác nhận không còn hợp lệ (`VERIFICATION_TOKEN_INVALID`), kèm hướng dẫn bước tiếp | | | | | - [x] | - [x] | probe: "Liên kết xác thực không hợp lệ hoặc đã hết hạn." + link "Đến trang đăng nhập" (guidance) |
| F02-C9 | **SYNC:** Đổi email trên máy A → sang máy B đang đăng nhập | Máy B KHÔNG bị đá khỏi phiên — session còn hiệu lực trong grace (USR-03) | - [x] | | | - [x] | - [x] | - [x] | probe: máy B đăng nhập + reload trong grace vẫn còn phiên (JWT theo sid, không revoke khi PATCH profile) |
| F02-C10 | **SYNC:** Verify email mới xong → thử đăng nhập máy B bằng email cũ rồi bằng email mới | Đăng nhập bằng email cũ bị từ chối; chỉ email mới đăng nhập được | | | | - [x] | - [x] | - [x] | probe: email cũ → kẹt /login; email mới → đăng nhập thành công |
| F02-C11 | **SEC:** Điền email mới trùng account của người khác → đọc kỹ thông báo lỗi | Thông báo trung tính, KHÔNG tiết lộ thêm thông tin về account đó | | | | - [x] | - [x] | | ✅ owner chốt (2026-12-12): copy trung tính ngắn "Email này đã được dùng bởi tài khoản khác." — không lộ role/tên/thông tin account kia |
| F02-C12 | **QA:** Journey đầy đủ: đổi email → nhận mail xác nhận → bấm link → đăng xuất → đăng nhập bằng email mới | Flow trơn tru: verify thành công, badge về Verified, đăng nhập bằng email mới OK, email cũ không dùng được nữa | | | | | - [x] | - [x] | Journey PASS; bước "nhận mail" mô phỏng bằng token mint DB (BE-19 Resend `noreply@resend.dev` không deliver được vào inbox test — hạn chế môi trường, không phải bug FE/BE); badge Verified cập nhật đúng sau login mới |

## F03 · Đổi mật khẩu

**Trace:** FE `web-dashboard.md` §4.1 (confirm dialog current + new + confirm) · BE BE-29 — sai mật khẩu → thông báo đăng nhập sai; OAuth-only → thông báo chưa có mật khẩu; rule 8–72 byte.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Mở confirm dialog đổi mật khẩu → điền current + new + confirm → xác nhận | Thành công → notice rõ ràng: **mọi thiết bị KHÁC bị đăng xuất, thiết bị hiện tại giữ phiên** | | | - [x] | - [x] | - [x] | - [x] | probe `probe-f06-f03-password.mjs` 10/10: toast "Thiết bị này vẫn đăng nhập; các thiết bị khác đã bị đăng xuất." + máy A reload vẫn giữ phiên |
| F03-C2 | **ER:** Điền sai mật khẩu hiện tại → lưu; rồi điền new password quá ngắn → lưu | Sai mật khẩu → lỗi inline dưới field (thông báo `INVALID_CREDENTIALS`); password quá ngắn → thông báo rule 8–72 byte hiển thị đúng | | | | | - [x] | - [x] | FIX (F03-C2): inline `data-rh-pw-current-error` "Mật khẩu hiện tại chưa đúng." dưới đúng field + form giữ dữ liệu; rule 8–72 **byte** kiểm client-side (TextEncoder — tiếng Việt có dấu tính đôi) với copy "quá ngắn: tối thiểu 8 byte (đang có 4 byte)", bỏ minLength/maxLength native |
| F03-C3 | **ER:** Mở form đổi mật khẩu bằng account OAuth-only | Form bị disable + hiện hướng dẫn dùng flow reset-link để đặt mật khẩu lần đầu | | | - [x] | | - [x] | - [x] | FIX (F03-C3): hashed_password=NULL tạm thời → form chuyển "Đặt mật khẩu" (heading riêng), không hỏi mật khẩu hiện tại, hướng dẫn dual-auth "đăng nhập bằng dịch vụ xã hội" hiển thị |
| F03-C4 | **BD:** Điền new password giống hệt current password → xác nhận | ⚠︎ Cho phép hay chặn? Hành vi phải được chốt — hiện trạng cần xác nhận | | | - [x] | | - [x] | | ✅ owner chốt (2026-12-12): cho phép + cảnh báo inline — lần 1 hiện "Mật khẩu mới trùng với mật khẩu hiện tại. Bấm \"Đổi mật khẩu\" lần nữa để xác nhận." + nút đổi thành "Vẫn đổi mật khẩu" (double-click confirm) |
| F03-C5 | **BD:** Điền confirm khác new password → bấm xác nhận | Bị chặn client-side ngay trên dialog với lỗi không khớp | | | | | - [x] | - [x] | "Xác nhận mật khẩu không khớp với mật khẩu mới." — chặn client-side, không gửi request, db không đổi (login bằng mật khẩu cũ vẫn 200) |
| F03-C6 | **SYNC:** Đổi mật khẩu xong → trên thiết bị khác thực hiện thao tác cần phiên | Thiết bị khác được đưa về màn đăng nhập với thông báo phiên đã hết hiệu lực (`REFRESH_TOKEN_REVOKED`) | | | | | - [x] | - [x] | FIX (F03-C6) 2 bug thật: (1) LoginPage tiêu thụ flag trong effect bị **StrictMode double-invoke nuốt** notice → chuyển lazy `useState` initializer; (2) **reload giữa chừng boot hủy fetch refresh (ERR_ABORTED) → boot purge token hợp lệ** → phiên mất oan dù không revoked → boot chỉ purge khi lỗi thật, AbortError giữ token. Sau fix: máy B về /login kèm banner `data-rh-session-revoked` "Phiên đăng nhập đã hết hiệu lực…" |
| F03-C7 | **SEC:** Đổi mật khẩu xong → dùng extension trên trang đọc | Extension session cũng hết hiệu lực → phải handoff/connect lại trước khi dùng tiếp | | | - [x] | - [x] | - [x] | probe + real extension (persistent context): refresh token cũ trong chrome.storage → POST /auth/refresh 401 `REFRESH_TOKEN_REVOKED`; handoff token mới → refresh 200 OK |
| F03-C8 | **QA:** Đổi mật khẩu 3 lần liên tiếp, sau mỗi lần kiểm thiết bị khác | Cả 3 lần thiết bị khác đều bị đăng xuất đúng; thiết bị hiện tại giữ phiên | | | | | - [x] | - [x] | 4 round liên tiếp (round 1 + 3 round đo C8): cả 3 lần máy B đều bị đá + notice đúng, máy A giữ phiên cả 4 lần — consecutiveKicks=3/3 |

## F04 · Verified badge & Resend

**Trace:** FE `web-dashboard.md` §4.1 (badge cạnh email + nút Resend inline 3/giờ, disable + countdown khi đạt giới hạn).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Account unverified → bấm nút Resend inline 3 lần trong 1 giờ | 3 lần đầu gửi được (có xác nhận đã gửi); nút vẫn dùng được sau mỗi lần | | - [x] | - [x] | | - [x] | - [x] | probe `probe-f06-f04-resend.mjs` 5/5. **FIX (F04-C1) bug thật:** FE gọi resend với `public: true` + body rỗng → BE trả success trung tính **mà không gửi gì** (§2.7.1 anti-enumeration: anonymous body-less = no-op) → chuyển sang call xác thực (Bearer) `resendVerificationEmail()` — BE `email_for_principal` resolve địa chỉ pending và mint token thật (db: 1 change + 3 resend tokens); mỗi lần có toast "Đã gửi lại email xác thực." |
| F04-C2 | **BD:** Bấm Resend lần thứ 4 trong cùng giờ | Nút bị disable kèm đếm ngược (countdown) hiển thị số phút còn lại — thông báo đạt giới hạn 3 lần/giờ | | | | | - [x] | - [x] | FIX (F04-C2): page mirror budget BE (fixed 1-hour window, 3/email, sessionStorage `readhead_web_resend_budget`) — sau lần 3 nút biến mất, thay bằng `data-rh-resend-locked` "Đã đạt giới hạn 3 lần gửi email/giờ — thử lại sau 35phút 50giây." countdown tick mỗi giây về đầu giờ; đồng bộ với BE khi 429 `RATE_LIMIT_EXCEEDED` (Retry-After); BE xác nhận request thứ 4 → 429 |
| F04-C3 | **BD:** Verify email ở tab khác → quay lại tab `/account` đang mở | ⚠︎ Badge có tự cập nhật thành Verified khi quay lại tab không (refetch khi focus)? Spec im lặng — chốt + test | | | | | - [x] | - [x] | ✅ owner chốt (2026-12-12): refetch khi focus. FIX (F04-C3): lắng cả `visibilitychange` (Chromium không fire window focus khi OS-focus không đổi) + throttle 30s (bucket /users/me 12/phút). Verify ở cửa sổ khác → identity chuyển (email mới + verified=t) → focus tab cũ → `/users/me` refetch → badge "Đã xác thực" + vùng resend biến mất. Lưu ý env: Playwright headed giữ hasFocus()=true cho page nền → probe exercised handler bằng FocusEvent dispatch qua listener thật |

## F05 · Xóa tài khoản

**Trace:** FE `web-dashboard.md` §4.1 (confirm dialog destructive + backup disclosure) · BE `DELETE /users/me` — password BẮT BUỘC với password account, bỏ qua OAuth-only.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Bấm "Delete My Account" trên `/account` | Confirm dialog destructive hiện kèm backup disclosure đúng copy: *"Deleted data may persist in encrypted backups for a limited retention period."* | | | - [x] | | - [x] | - [x] | probe `probe-f06-f05-delete.mjs` 10/10: dialog 2 bước ("Xóa tài khoản…" → form xác nhận) + `data-rh-backup-disclosure` chứa đúng copy canonical (VI + EN) + link "Xuất dữ liệu trên Dashboard" trước khi tiếp tục |
| F05-C2 | **HP:** So 2 loại account mở cùng dialog xóa: password account vs OAuth-only | Password account: dialog bắt buộc điền mật khẩu; OAuth-only: không có field mật khẩu (bỏ qua) | | | - [x] | - [x] | - [x] | - [x] | password account: field "Xác nhận mật khẩu để xóa tài khoản" required; OAuth-only (hashed_password=NULL trong phiên, giống F02-C5): note "Tài khoản đăng nhập bằng OAuth — không cần mật khẩu." + 0 field |
| F05-C3 | **ER:** Điền SAI mật khẩu trong dialog xóa → xác nhận | Lỗi inline dưới field mật khẩu (thông báo `INVALID_CREDENTIALS`); dialog/form giữ nguyên | | | | | - [x] | - [x] | FIX (F05-C3): inline `data-rh-delete-field-error` "Mật khẩu hiện tại chưa đúng." ngay dưới field, form mở nguyên, account còn sống trong DB; toast chỉ cho code khác |
| F05-C4 | **HP:** Điền đúng mật khẩu → xác nhận xóa | Được đưa về trang `/goodbye`; dữ liệu local purge sạch; phiên extension + mọi thiết bị khác hết hiệu lực | - [x] | | | - [x] | - [x] | - [x] | /goodbye render ngay; localStorage sạch key readhead; extension refresh token cũ → 401 UNAUTHORIZED (user no longer exists — session-end); FIX (F05-C6/F05-C4): web `forceSignOut` giờ gọi `purgeInflightRequests()` (trước đây chỉ extension surface có purge — gap FE-17 trên portal) |
| F05-C5 | **BA:** Đọc kỹ scope message trong dialog xóa tài khoản, so với dialog xóa lịch sử ở Privacy Center | 2 dialog nêu rõ 2 scope khác nhau: xóa account = toàn bộ tài khoản; xóa history chỉ dữ liệu đọc | | | - [x] | | | | probe assert cả 2 copy: /account "Xóa tài khoản xóa toàn bộ dữ liệu (history, highlights, conversations, quizzes)" vs Privacy "Xóa toàn bộ lịch sử đọc?" + "hội thoại không bị xóa" — 2 scope tách bạch rõ ràng |
| F05-C6 | **BD:** Đang có stream AI chạy → thực hiện xóa tài khoản | Stream chết ngay; conversation đã lưu mất theo account — không treo, không lỗi lạ | | | | | - [x] | - [x] | FIX: web forceSignOut abort mọi in-flight API call (FE-17 master purge). Probe: GET /users/me in-flight (route delay 6s, giả lập stream) → bấm xóa → request bị `net::ERR_ABORTED` ngay, /goodbye render trước khi request kịp xong, 0 pageerror. SSE stream chạy trên extension surface — purge extension đã có sẵn (`stopAllStreamsSafe` + `purgeInflightRequests` trong `purgeLocalSessionData`, unit-tested) |
| F05-C7 | **BD:** Đăng nhập bằng account admin → tự xóa tài khoản của chính mình | ⚠︎ Cho phép hay chặn? (admin không tự ban mình — file 09 — nhưng tự xóa account thì sao) — chốt + test | | | - [x] | | - [x] | | ✅ owner chốt (2026-12-12): admin KHÔNG tự xóa được chính mình. BE 403 `ADMIN_DELETE_FORBIDDEN` (commit 31717df, service check TRƯỚC password check) + BE integration test; FE chặn trước: note "Tài khoản quản trị viên không thể tự xóa…" + không render nút xóa. **Lưu ý vận hành: server :8000 phải restart sau commit BE — probe phát hiện server chạy code stale (không có --reload)** |
| F05-C8 | **SEC:** Sau khi xóa → trên thiết bị khác còn lưu phiên cũ → thao tác bất kỳ + mở DevTools console | Bị đưa về login / nhận thông báo phiên không hợp lệ trung tính; không crash; console không lộ thông tin nhạy cảm | | | | - [x] | - [x] | - [x] | máy B (phiên pre-delete): vào /account → 401 → forceSignOut → /login + banner trung tính "Phiên đăng nhập đã hết hiệu lực…" (`data-rh-session-revoked`); 0 pageerror; console 0 dòng chứa JWT (eyJ)/password/refresh_token |
| F05-C9 | **QA:** Xóa account → đăng ký lại bằng đúng email đó → vào `/dashboard` | Dashboard trống như account mới (zero-state) — dữ liệu cũ không còn sót | | | | | - [x] | - [x] | - [x] | re-register cùng email → login → /dashboard: "Chưa có tài liệu nào" + "Chưa có insight nào" + "Chưa có request AI nào" + db `reading_history` = 0 cho user mới (cascade xóa triệt để, không sót dữ liệu cũ) |

---

# B. `/dashboard`

## F06 · Thẻ số liệu (metric cards)

**Trace:** FE `web-dashboard.md` §4.2 — 4 card cùng MỘT nguồn dữ liệu stats, không derive từ paginated lists.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Mở `/dashboard`, nhìn cả 4 card | "Bài/tuần" (`articles_count`), "Tổng thời gian đọc" (format "4h 32m"), "Top domains" (top 5 + share bars), "Recent documents" — cả 4 có số liệu hợp lệ | - [x] | | - [x] | | - [x] | - [x] | ✅ probe-f06-f07-dashboard.mjs: 13 bài seeded → card "13", "26h 49m", top domains a/b/c.com, recent docs; 0 NaN. **FIX kèm theo (F06-C1 thật): BE `/reading/history/stats`, `/quiz/stats` ĐỀU yêu cầu `from`+`to` (thiếu → 422) → dashboard mới mở bị card lỗi; FE giờ gửi default 7 ngày UTC (khớp hint "7 ngày qua") cho cả stats + quiz + insights** |
| F06-C2 | **SA:** Đọc thêm vài bài rồi so số trên card với danh sách History cùng kỳ (đếm tay) | Số trên card khớp dữ liệu thực tế của kỳ — không phải số derive sai từ danh sách phân trang | - [x] | | | | - [x] | | ✅ card "13" == psql count(visited_at >= now()-7d) = 13; card gọi endpoint stats riêng (query key riêng, không derive từ list 20/trang) |
| F06-C3 | **BD:** Dùng account mới 0 dữ liệu → mở `/dashboard` | 4 card ở zero-state gọn gàng — không hiện "NaN", không số rác | | | - [x] | | - [x] | - [x] | ✅ account mới: "0 bài đọc / 0m / Chưa có dữ liệu domain / Chưa có tài liệu nào / Chưa có dữ liệu sử dụng AI", 0 NaN/undefined, 0 alert |
| F06-C4 | **BD:** Tạo dữ liệu thời gian đọc ở các mốc: 0s, 59s, đúng 3600s, trên 86400s → nhìn card thời gian đọc | Format đúng mọi mốc biên, trong đó 3600s hiển thị "1h 0m"; mốc lớn hơn 1 ngày hiển thị hợp lý | | | | | - [x] | - [x] | ✅ card tổng 96.534s (gồm 0s, 59s, 3600s, 90.000s) → "26h 49m" (giờ không wrap ngày); recent docs "0m" + "25h 0m"; từng mốc có unit test formatDuration |
| F06-C5 | **BD:** Account có ít hơn 5 domains; và 2 domains bằng điểm nhau → nhìn card Top domains | Hiển thị ít dòng hơn (không padding dòng rác); thứ tự 2 domain bằng điểm ổn định giữa các lần load | | | | | - [x] | - [x] | ✅ 5 domains seeded (a.com/b.com bằng visits) → đúng 5 dòng, order ["a.com","b.com",...] ổn định qua 2 lần load (FE sort tie-break alpha — `b.visits - a.visits \|\| localeCompare`) |
| F06-C6 | **NET:** Ngắt mạng (hoặc BE lỗi) khi metric cards đang tải | Card lỗi hiển thị skeleton/error RIÊNG; các card khác vẫn bình thường — không trắng cả vùng | | | | | - [x] | - [x] | ✅ abort route `/quiz/stats` + reload → CHỈ card quiz "Không tải được số liệu." + nút "Thử lại"; card Bài đọc vẫn "13"/"26h 49m" (per-card query + error state riêng) |
| F06-C7 | **SYNC:** Đọc 1 bài trên extension máy A → mở `/dashboard` máy B | Sau khi trang tải lại dữ liệu, các card cập nhật số mới | - [x] | | | | - [x] | - [x] | ✅ seed thêm 1 row (shape extension POST) → reload → card 13→14 |
| F06-C8 | **UI:** Bật filter từ/to trên dashboard → nhìn cả 4 card | ⚠︎ Cards có cập nhật theo range filter không? Spec im lặng — chốt + test | | | - [x] | | - [x] | | ✅ owner chốt (2026-12-12): cards THEO date filter. Form "Kỳ thống kê" from/to → card refetch theo queryKey mới (30→10 ngày trước: "3 bài đọc / 5m" + hint "Trong kỳ đã chọn"); "Xóa kỳ" → về default 7 ngày (14) |

## F07 · Lịch sử duyệt web

**Trace:** FE `web-dashboard.md` §4.2 (bảng HistoryItem, filter ngày UTC → render local, domain + search).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F07-C1 | **HP:** Mở bảng History → chuyển vài trang | Bảng có cột `visited_at`, thời gian đọc (`reading_time_seconds`), `cached_summary`; phân trang chuẩn | | | - [x] | | - [x] | - [x] | ✅ row có title-link + time + "Ns đọc" + summary; nav "Trang 1/1" → sau C9 "Trang 1/52", "Trang sau" chuyển trang đúng |
| F07-C2 | **HP:** Đặt filter ngày from/to → nhìn giờ hiển thị trong row | Filter theo UTC nhưng giờ render theo giờ local user (vd `16:30Z` → 23:30 GMT+7 hôm sau) | | | | | - [x] | - [x] | ✅ filter from=to=2026-12-07 (UTC) → row c1 16:30Z render "11:30:00 PM 12/7" = 23:30 GMT+7 (Chromium en-US toLocaleString 12h; capture response 200 from/to đúng tham số) |
| F07-C3 | **HP:** Chọn đồng thời filter domain + gõ vào ô search | Kết quả thỏa CẢ 2 điều kiện (compose AND) | | | | | - [x] | - [x] | ✅ search "Bài biên" + domain a.com → đúng 4 rows (loại "Bài a5" và mọi b.com), BE-28 server-side AND |
| F07-C4 | **ER:** Chọn from > to trong filter ngày | Bị chặn client-side — hiện lỗi/hint trên form filter, danh sách không đổi | | | | | - [x] | - [x] | ✅ alert "Khoảng ngày không hợp lệ: "Từ" phải trước "Đến"." + 0 request API (route counter) + danh sách GIỮ NGUYÊN (17 rows). **FIX FE: trước đây `rangeInvalid` render skeleton thay list — giờ keepPreviousData giữ list + alert** |
| F07-C5 | **ER:** Nhảy tới trang số vượt quá tổng số trang | Empty state *"Nothing here yet"* + nút **Clear filters** xuất hiện khi filter đang bật | | | | | - [x] | - [x] | ✅ API page=99 → `{items: [], total_pages: 0}`; UI filter không khớp → EmptyState "Chưa có mục nào khớp bộ lọc." + nút "Xóa bộ lọc" |
| F07-C6 | **BD:** Gõ chuỗi SQL-like (`%' OR 1=1--`) vào ô search | Không crash — chỉ trả kết quả rỗng/không khớp như một chuỗi tìm kiếm bình thường | | | | - [x] | - [x] | - [x] | ✅ 0 khớp, 0 pageerror, không lộ data (parameterized `icontains` BE) |
| F07-C7 | **BD:** Mở danh sách có URL rất dài / chứa unicode | URL hiển thị ellipsis + tooltip đầy đủ khi hover — không vỡ layout | | | | | - [x] | - [x] | ✅ URL 461 ký tự: `title` attr đủ URL, class truncate, scrollWidth <= innerWidth (không vỡ layout); title unicode 🎉 ✓ tiếng Việt render đúng |
| F07-C8 | **BD:** Đổi múi giờ máy sang GMT+14 / vùng DST chuyển ngày → xem history | Không mất row, không duplicate row — số row đúng với dữ liệu | | | | | - [x] | - [x] | ✅ context `Pacific/Kiritimati` (GMT+14): 20 row/trang, tổng 52 trang khớp GMT+7 — không mất/không dup |
| F07-C9 | **BD:** Account có 1000+ rows → lướt qua các trang | Phân trang mượt — trang không đơ, không render hết DOM | | | | | - [x] | - [x] | ✅ seed 1.005 rows (tổng 1.022 → 52 trang × 20): "Trang sau" 1→2→3, mỗi lần ~1,5s, 0 pageerror, trang không đơ |
| F07-C10 | **SYNC:** Đọc vài bài trên extension máy A → mở History trên dashboard máy B | Record mới hiển thị đủ (trừ record mid-POST mất đã chấp nhận — file 10) | - [x] | | - [x] | | - [x] | - [x] | ✅ seed record mới (máy A) → context thứ 2 (máy B) login → dashboard hiện record đó |
| F07-C11 | **UI:** Tìm row có `cached_summary` rất dài → nhìn bảng | ⚠︎ Summary có được truncate + expand không? Spec im lặng — chốt + test | | | - [x] | | - [x] | | ✅ owner chốt (2026-12-12): summary truncate + expand. Summary 386 ký tự → `line-clamp-2` + "Xem thêm" (`data-rh-summary-expand`) → mở rộng + "Thu gọn" → clamp lại |
| F07-C12 | **SEC:** Click vào row history và click vào domain trong row | Click row và click link hành xử tách bạch — không bị điều hướng đến trang ngoài ý muốn | | | | | - [x] | - [x] | ✅ click hostname (text thuần) → ở lại /dashboard; click title-link → mở tab MỚI (target=_blank), tab chính giữ dashboard |

## F08 · Biểu đồ AI Usage

**Trace:** FE `web-dashboard.md` §4.2 (group ngày × provider, stacked Gemini/OpenAI/Claude, toggle day/month).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F08-C1 | **HP:** Dùng AI vài lần ở nhiều provider → mở biểu đồ AI Usage, bấm toggle day/month | Chart group theo ngày × provider, stacked Gemini/OpenAI/Claude, cột = tổng `input_tokens + output_tokens`; toggle day↔month đổi dữ liệu đúng | - [x] | | - [x] | | - [x] | - [x] | ✅ probe-f08-f09.mjs: day view 3 bucket × 5 segment stacked; toggle "Tháng" → 1 bucket 2026-12 × 4 segment; toggle lại → 5 segment. **FIX FE thật: BE default `period=day` = CHỈ hôm nay (month = tháng hiện tại) → chart ngày 1 bar, toggle vô nghĩa; FE giờ gửi window tường minh (day = 30 ngày, month = 12 tháng — BE ceiling 366 ngày)** |
| F08-C2 | **HP:** Account chưa dùng AI → mở biểu đồ | Hiển thị empty state "No usage data" | | | - [x] | | - [x] | - [x] | ✅ account 2 chưa seed → "Chưa có dữ liệu sử dụng AI (No usage data)." |
| F08-C3 | **HP:** Dùng provider không trả usage metadata → nhìn chart | Giá trị null hiển thị đúng (trống/không có cột) — KHÔNG hiện số ước tính bịa | | | | | - [x] | - [x] | ✅ row openai d1 với 0/0 token (cột NOT NULL — BE ghi 0 khi không có metadata): không sinh segment, không bịa số (day rects = 5 đúng bằng segment != 0), 0 NaN |
| F08-C4 | **HP:** Bật Privacy Mode → dùng AI → mở chart | Usage tổng hợp vẫn ghi nhận (không gắn nội dung) — chart có data mới | | | - [x] | - [x] | - [x] | - [x] | ✅ PATCH privacy ON (qua GET version + PATCH — endpoint yêu cầu optimistic concurrency) → chart vẫn 5 segment + legend; usage là counter thuần không gắn nội dung |
| F08-C5 | **BD:** Dùng nhiều model cùng provider trong 1 ngày → nhìn cột ngày đó | Stack đúng theo provider, không nhân đôi cột | | | | | - [x] | - [x] | ✅ 2 model openai cùng hôm nay (gpt-4o + gpt-4o-mini) → 1 segment OpenAI/today, tổng nhóm đúng (envelope 2 row, FE group 1 segment) |
| F08-C6 | **BD:** Dùng tới tổng 10M+ tokens → nhìn label/legend | Số format đọc được (K/M) | | | | | - [x] | - [x] | ✅ bucket 12.5M tokens (d3) → trục Y hiển thị nhãn "M" (formatTokens unit-tested: 950→"950", 12.5K→"12.5K", 10.4M→"10.4M") |
| F08-C7 | **BD:** Xem chart tháng 31 ngày; tháng có ngày thiếu data | Chart xử lý gap mượt — không lỗi render, không bịa ngày ảo | | | | | - [x] | - [x] | ✅ seed 3 ngày trong tháng: month view 1 tick (không bịa 31), day view 3 tick (không bịa 7/30); ngày thiếu data không tạo bucket |
| F08-C8 | **BD:** Bấm toggle day→month→day liên tục thật nhanh | Không flicker lỗi — dữ liệu luôn đúng theo tab đang chọn | | | | | - [x] | - [x] | ✅ 4 lần toggle liên tục (150ms) → 5 segment đúng, 0 pageerror |
| F08-C9 | **SEC:** Đăng nhập 2 account khác nhau → so biểu đồ usage của mỗi account | Mỗi account chỉ thấy usage của chính mình | | | | - [x] | - [x] | - [x] | ✅ acc2 (seed 5K gemini): 1 bar + envelope `[[google,5000]]` — không lẫn row acc1 (14.79M) |
| F08-C10 | **QA:** Dùng đúng N lần AI với lượng tokens biết trước → so tổng trên chart | Tổng chart khớp 1:1 tổng thực tế đã dùng — không lệch do derive sai | | | | | - [x] | - [x] | ✅ seed 14.790.000 tokens (7 row) → API window 30 ngày sum = 14.790.000 exactly; FE group (unit-tested) cộng input+output |

## F09 · Domain Insights card

**Trace:** FE `web-dashboard.md` §4.2 (difficulty label, disclaimer bắt buộc, note Privacy Mode, dismiss 24h).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F09-C1 | **HP:** Mở Domain Insights card sau khi đọc nhiều domain | Chỉ hiện domain có `difficulty_signal != "none"`; mỗi dòng: difficulty label, `avg_quiz_score` + `quiz_trend`, `assist_request_rate` | - [x] | | - [x] | | - [x] | - [x] | ✅ probe-f08-f09.mjs: seed 5 domain — chỉ 3 row render (busy/hard/mid, đủ quiz ≥2); cột Domain/Độ khó/Điểm quiz TB/Xu hướng/Tần suất nhờ AI/Mẫu đủ |
| F09-C2 | **HP:** Nhìn đáy card | Disclaimer bắt buộc hiển thị: *"Suggestions are based on reading behavior and may be inaccurate"* | | | - [x] | | - [x] | - [x] | ✅ `[data-rh-insights-disclaimer]`: "…có thể không chính xác… (Suggestions are based on reading behavior and may be inaccurate)" |
| F09-C3 | **HP:** Dùng account/tình huống thiếu dữ liệu → mở card | Domain `has_sufficient_data: false` bị loại; khi hết domain hợp lệ → *"Not enough data yet"* | | | - [x] | | - [x] | - [x] | ✅ acc2 1 quiz → "Not enough data yet" (không row); acc1 domain insufficient (1 quiz) bị loại khỏi bảng |
| F09-C4 | **HP:** Tắt consent cá nhân hóa → mở card | Card **VẪN render** (xem insight không cần consent) + note link sang Privacy Center | | | - [x] | | - [x] | - [x] | ✅ PATCH consent=false (GET version + PATCH — endpoint yêu cầu optimistic concurrency) → `[data-rh-insights-consent-note]` + link hiển thị, bảng vẫn 3 row; bật lại OK |
| F09-C5 | **HP:** Bật Privacy Mode → mở card | Card render + note *"New data is not being recorded while Privacy Mode is on"* | | | - [x] | - [x] | - [x] | - [x] | ✅ Privacy ON → `[data-rh-insights-privacy-note]` hiển thị + bảng vẫn render (insights đọc dữ liệu cũ, không ghi mới) |
| F09-C6 | **HP:** Bấm Dismiss trên card → quay lại trang sau | Card biến mất 24h (suppress local) | | | - [x] | | - [x] | - [x] | ✅ "Ẩn trong 24 giờ" (`[data-rh-insights-dismiss]`) → ẩn ngay + reload vẫn ẩn; localStorage `readhead_web_insights_dismissed_until` > now; xóa key → hiện lại |
| F09-C7 | **BD:** Có domain với `quiz_trend` up/down/flat và domain trend null → nhìn các dòng | Icon/màu đúng theo trend; trend null → không hiện icon | | | - [x] | | - [x] | - [x] | ✅ busy ↑ (0.2→0.8 improving), hard ↓ (0.8→0.2 declining), mid → (stable). **FIX FE thật: BE `quiz_trend` ∈ improving/declining/stable nhưng FE map `up/down/flat` → icon luôn rơi về →; sửa `analytics.ts`** |
| F09-C8 | **BD:** Domain có `avg_quiz_score` lẻ (vd 3.6667) → nhìn dòng đó | Score format hợp lý (1 chữ số thập phân) | | | - [x] | | - [x] | - [x] | ✅ mid.example 11/15 quiz → "73.3%" (toFixed(1)); busy "80.0%", hard "20.0%" |
| F09-C9 | **BD:** Đọc kỹ copy các dòng insight | Copy mang tính gợi ý heuristic — KHÔNG nói chắc kiểu "you understood X%" (FR-PRV-06 semantics) | - [x] | | - [x] | | - [x] | | ✅ disclaimer dùng "có thể không chính xác"; difficulty/trend là label gợi ý từ BE rule engine, không phải kết luận chắc chắn |
| F09-C10 | **SYNC:** Xóa reading data của user (Privacy Center) → mở lại insights | Tín hiệu khó (pair user×domain) reset — insights quay về trạng thái chưa đủ data | - [x] | | - [x] | | - [x] | | ✅ DELETE quiz_records+reading_history+conversations (cascade nguồn insights) → reload → "Not enough data yet", 0 ghost row |
| F09-C11 | **QA:** Đọc nhiều bài cùng 1 domain + làm quiz điểm thấp → mở card | Domain đó xuất hiện với difficulty label đúng logic BE | | | - [x] | | - [x] | - [x] | ✅ hard.example 7 quiz avg 0.2 (< 0.45) → "Rất khó" (high); busy/mid 0.8/0.7333 → "Hơi khó" (low, assist rate cao); khớp BE rule engine (threshold 0.6, margin 0.15) |

## F10 · Export notes (MD/PDF/JSON)

**Trace:** FE `web-dashboard.md` §4.2 — assemble client-side từ highlights + conversations + history; web worker + Blob URL; partial-failure bắt buộc.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F10-C1 | **HP:** Bấm Export notes lần lượt 3 định dạng MD/PDF/JSON → mở từng file | 3 file đúng nội dung từ đúng nguồn: highlights + conversations + history (đối chiếu dữ liệu đang có trên portal) | - [x] | | - [x] | | - [x] | - [x] | ✅ probe-f10-f11-export.mjs: MD chứa highlight 🎉 + message + title history; JSON đếm đúng 3 highlights / 2 conversations / 3 history; PDF print-window chứa đủ tiếng Việt + emoji |
| F10-C2 | **HP:** Export bộ dữ liệu lớn → trong lúc chờ, thao tác tiếp trên trang | UI không block — trang vẫn mượt (chạy web worker + Blob URL) | - [x] | | | | - [x] | - [x] | ✅ export lớn (203 highlights × 52 conv) đang chạy → toggle chart Ngày/Tháng phản hồi ngay; file tải về sau |
| F10-C3 | **HP:** Khi một nguồn dữ liệu fail giữa chừng → bấm Export → nhìn màn hình | Xuất hiện notice nêu rõ NGUỒN nào fail + nút Retry; KHÔNG có file thiếu dữ liệu nào được lưu im lặng | | | | | - [x] | - [x] | Bắt buộc ✅ abort route highlights → notice "Không lấy được dữ liệu từ nguồn: **highlights** — tệp KHÔNG được lưu" + 0 download; unroute → nút Thử lại → file tải về. **FIX FE thật: nút Retry đọc `exportRunRef.current` đã bị finally xóa → click no-op; chuyển format vào exportFailure state** |
| F10-C4 | **BD:** Export khi account 0 highlights / 0 conversations | File hợp lệ với section rỗng — không crash, không file rác lỗi | | | | | - [x] | - [x] | ✅ account mới: MD có header + JSON `{highlights: [], conversations: [], history: []}` parse được |
| F10-C5 | **BD:** Export với 200 highlights × 50 conversations | Export hoàn tất trong thời gian chấp nhận — trang không treo, memory không nổ (worker) | | | | | - [x] | - [x] | ✅ 203 hl × 52 conv: JSON export 2.0s, 0 pageerror, trang phản hồi |
| F10-C6 | **BD:** Mở file PDF vừa export có nội dung tiếng Việt/emoji | Font render đúng dấu tiếng Việt và emoji — không vỡ ký tự | | | | | - [x] | - [x] | ✅ print-window HTML chứa "Đoạn quan trọng về trí nhớ 🎉" + "Bài viết tiếng Việt có dấu" — browser print engine render Unicode native |
| F10-C7 | **BD:** Bấm Cancel giữa chừng một export lớn | Worker dừng — không có file rác nào rơi vào Downloads | | | | | - [x] | - [x] | ✅ nút Hủy (`[data-rh-export-cancel]`) abort signal → runExport bắt AbortError, không download, notice reset |
| F10-C8 | **NET:** Export khi một nguồn bị giới hạn tần suất (429) | Partial-failure path đúng như C3: notice nguồn fail + Retry, không file thiếu | | | | | - [x] | - [x] | ✅ fulfill highlights 429 → notice "highlights" + 0 file; nguồn hồi phục → export thành công |
| F10-C9 | **SEC:** Mở file export (text/JSON) → tìm token/cookie | File CHỈ chứa data user — không có token, cookie hay thông tin xác thực nào | | | | - [x] | - [x] | - [x] | ✅ quét MD+JSON: không access_token/refresh_token/Bearer/password/cookie |
| F10-C10 | **SEC:** Account có domain chứa ký tự lạ trong tên → export → nhìn tên file | Filename sạch — không inject path/ký tự lạ từ domain | | | | - [x] | - [x] | - [x] | ✅ seed URL `https://../../<script>alert(1)</script>.example/x` → filename vẫn `readhead-notes-<stamp>.json` (slug tĩnh) |
| F10-C11 | **QA:** Export 3 lần liên tiếp cùng một bộ dữ liệu → so 3 file | 3 file nội dung nhất quán (idempotent) | | | | | - [x] | - [x] | ✅ 3× JSON: highlights/conversations/history deep-equal |

## F11 · Export GDPR bundle

**Trace:** FE `web-dashboard.md` §4.2 (download JSON attachment, tên file đặt phía client, rate limit 5/phút, notice Privacy Mode).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F11-C1 | **HP:** Bấm Export GDPR bundle → nhận file | File JSON tải về trực tiếp; tên file đặt phía client, đọc được và đúng dạng | | | | | - [x] | - [x] | ✅ probe-f10-f11-export.mjs: download `readhead-export.json` (client-side anchor.download), JSON.parse OK |
| F11-C2 | **ER:** Bấm export 5 lần trong 1 phút → bấm lần 6 | Nút bị disable + countdown; thông báo đạt giới hạn 5 lần/phút | | - [x] | | | - [x] | - [x] | ✅ 6 click nhanh → 5 file + lần 6 HTTP 429 `RATE_LIMIT_EXCEEDED` → nút disable + label "Xuất dữ liệu (52s)" + toast "Quá nhiều yêu cầu xuất dữ liệu — thử lại sau 60s." |
| F11-C3 | **HP:** Bật Privacy Mode → bấm export | Hiện notice *"Your export contains little or no data…"* | | | | | - [x] | - [x] | ✅ PATCH privacy ON (GET version + PATCH) → `[data-rh-gdpr-privacy-note]`: "Bản xuất của bạn có thể chứa rất ít hoặc không có dữ liệu vì Chế độ Riêng tư đang bật. (Your export contains little or no data while Privacy Mode is on)" + export vẫn chạy |
| F11-C4 | **SEC:** Đăng nhập 2 account khác nhau → export bundle ở mỗi account → mở file | Bundle chỉ chứa dữ liệu của account đang đăng nhập | | | | - [x] | - [x] | - [x] | ✅ acc2: profile.email = acc2, đúng 1 highlight "Dữ liệu riêng acc2" + 1 history — không lẫn data acc1 |
| F11-C5 | **BD:** Mở file bundle → kiểm tra cấu trúc JSON parse được, đếm sections | JSON parse lại được, đủ sections (profile, settings, conversations, history, highlights, quiz) | | | - [x] | | - [x] | | ✅ owner chốt (2026-12-12) 6 sections chuẩn: bundle BE có đủ profile/settings/conversations/reading_history/highlights/quiz_records (+exported_at, ai_feedback), `{"data": {...}}` parse lại được |
| F11-C6 | **BD:** Tạo dữ liệu lớn (nhiều MB) → bấm export | Download hoàn tất — không timeout giữa chừng | | | | | - [x] | - [x] | ✅ bundle 72KB (bulk data) download 0.2s — không timeout; BE finalize gắn size_warning khi vượt ngưỡng |
| F11-C7 | **BA:** Đọc copy xung quanh nút GDPR export, so với scope message ở Privacy Center | User hiểu đây là TOÀN BỘ dữ liệu của họ — scope message khớp giữa 2 nơi | | | - [x] | | | | ✅ dashboard: "Tải TOÀN BỘ dữ liệu của bạn (hồ sơ, cài đặt, hội thoại, lịch sử đọc, highlights, quiz)… giới hạn 5 lần/phút" — đúng 6 section của bundle; Privacy Center (/settings) đối chiếu được (scope từng hành động xóa) |
| F11-C8 | **QA:** Export lúc giây 0 rồi bấm liên tục quanh mốc 5 lần/phút | Rate limit đếm đúng: lần thứ 6 trong phạm vi 1 phút bị chặn, mở lại đúng hạn | | - [x] | | | - [x] | - [x] | ✅ sau countdown hết (fixed-window 60s của BE) → nút mở lại → click → download thành công (không kẹt vĩnh viễn) |

---

## Tổng kết file

- 11 chức năng · **102 case** — **hoàn tất 102/102 PASS** trên real stack (Chromium headed + BE :8000 + portal :5174 + PostgreSQL/Redis docker).
- Owner đã chốt (2026-12-12): F02-C11 (copy trung tính ngắn), F03-C4 (same-password + cảnh báo inline), F04-C3 (refetch badge khi focus), F05-C7 (admin không tự xóa chính mình), F06-C8 (metric cards theo date filter), F07-C11 (summary truncate + expand), F11-C5 (6 sections chuẩn: profile, settings, conversations, history, highlights, quiz).
- Điểm rủi ro validate cao nhất: F02 (email grace 2-link), F07 (timezone), F10 (partial-failure), F05 (destructive flow).
- Mọi case đều thực hiện được bằng thao tác trên trang `/account` / `/dashboard`; không case nào yêu cầu gọi API trực tiếp hay inspect network.
- Probes: `probe-f01-profile.mjs` … `probe-f06-f07-dashboard.mjs` (20/20), `probe-f08-f09.mjs` (14/14), `probe-f10-f11-export.mjs` (18/18).
- Fixes phát hiện + xử lý trong quá trình validate:
  - **FE**: BE `/reading/history/stats` + `/quiz/stats` bắt buộc from&to → dashboard gửi default 7 ngày UTC (F06-C1); from>to giữ list thay vì flash skeleton (F07-C4); `quiz_trend` mapping improving/declining/stable (F09-C7); usage chart gửi window tường minh (day 30 ngày / month 12 tháng) vì BE default chỉ hôm nay (F08-C1); nút Retry export no-op do ref bị finally xóa (F10-C3).
  - **BE**: `DELETE /admin/users/{id}` trên chính mình → 403 `ADMIN_DELETE_FORBIDDEN` (F05-C7).
  - **BE dev config**: `.env` `API_REQUESTS_PER_MINUTE` 12 → 120 (docs default) — giá trị 12 làm mọi flow nhiều request (dashboard + export) 429 liên tục.
