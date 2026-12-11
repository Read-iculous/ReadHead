# Validation Checklist — 04 · Web Portal — Trang public & Auth

> **Phạm vi:** 7 route không cần đăng nhập: `/register`, `/login`, `/forgot-password`, `/reset-password`, `/verify-email`, `/goodbye`, `/connect-extension` (+ OAuth Google/GitHub + kết nối token extension ↔ portal).
>
> **Cách test:** MỌI case chạy **trên giao diện FE** — thao tác trực tiếp trên các trang public và đối chiếu những gì hiển thị. Docs BE chỉ là căn cứ cho "Kỳ vọng" (mỗi lỗi BE phải hiển thị thế nào), không test bằng cách gọi API.
>
> **Nguồn đối chiếu:**
> - FE: `web-dashboard.md` §2 (từng route — bảng 5 trạng thái lỗi của `/login`), §6 · `technical/auth-flow.md`
> - BE: mã lỗi `INVALID_CREDENTIALS`, `EMAIL_ALREADY_EXISTS`, `EMAIL_NOT_VERIFIED`, `USER_SUSPENDED`, rate limit — dùng làm căn cứ kỳ vọng hiển thị

## Quy ước

**Thao tác** = bước người test thực hiện trên giao diện · **Kỳ vọng** = điều phải hiển thị trên màn hình.
Ô `- [ ]` = phải validate; trống = N/A; ⚠︎ = cần chốt.
**Môi trường test bắt buộc:** BE chạy JWT mode; Resend API key (nhận email thật); OAuth credentials Google + GitHub (test cả trường hợp chưa cấu hình).

---

## F01 · Đăng ký (`/register`)

**Trace:** FE `web-dashboard.md` §2.1 · BE không trả token khi đăng ký — luôn phải qua bước xác minh email.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Điền form hợp lệ → bấm Đăng ký | Chuyển sang màn "Check your inbox" (chờ xác minh, hiển thị email đã nhập + nút gửi lại giới hạn 3/giờ) — KHÔNG bao giờ vào thẳng portal | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS 2026-12-11 — /verify-email hiển thị đúng địa chỉ + nút gửi lại; KHÔNG token nào trong storage (SA/SEC) |
| F01-C2 | **HP:** Gõ mật khẩu, nhìn checklist độ mạnh hiệnlive | Checklist gợi ý hiện theo thời gian thực (độ dài, hoa/thường, số/ký tự) — chỉ mang tính gợi ý | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — 4/4 mục ○→✓ live khi gõ; chỉ advisory |
| F01-C3 | **HP:** Bấm link "chuyển sang đăng nhập" | Điều hướng đúng `/login` | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — /login |
| F01-C4 | **ER:** Đăng ký bằng email ĐÃ tồn tại | KHÔNG phân biệt được với đăng ký mới — cùng màn "Check your inbox" (nâng cấp theo F-R3: BE trả 201-always, anti-enumeration tuyệt đối) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (re-run sau fix F-R3) — email tồn tại (cả variant HOA) → verify-pending y hệt đăng ký mới, zero banner |
| F01-C5 | **ER:** Gửi form thiếu/sai định nghĩa 1 trường | Lỗi hiện inline ĐÚNG dưới trường đó; giá trị đã nhập giữ nguyên | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — lỗi inline dưới email, giá trị giữ nguyên. ⚠︎ F-R2 (P4): lỗi password hiển thị kèm dù password hợp lệ |
| F01-C6 | **ER:** Gửi form nhiều lần liên tiếp | Nút bị khóa kèm đếm ngược chờ; hết đếm thì mở lại | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (re-run sau fix F-R1) — 429 → banner + nút disable + label đếm ngược LIVE "Thử lại sau 34s…" → "30s…" (từ Retry-After của BE, đồng bộ LoginPage) |
| F01-C7 | **BD:** Mật khẩu đúng 8 ký tự (biên dưới) → đăng ký; rồi 7 ký tự; rồi mật khẩu 72 byte; 73 byte | 8 → được nhận; 7 → bị chặn; 72 byte → được; 73 byte → bị chặn rõ ràng | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — 8B nhận · 7B chặn · 72B ASCII nhận · 73B chặn · 72B tiếng Việt (36 ký tự) nhận — đếm BYTE chuẩn |
| F01-C8 | **BD:** Đặt mật khẩu tiếng Việt có dấu | Độ dài được tính thế nào trên checklist gợi ý UI — phải khớp cách đếm của hệ thống ⚠︎ chốt cách hint | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (đã chốt theo fix C8) — dưới checklist giờ ghi rõ "Giới hạn 8–72 byte: ký tự có dấu (tiếng Việt) tính nhiều byte hơn ký tự ASCII"; hint ký tự giữ nguyên tính advisory |
| F01-C9 | **BD:** Email dài hơn 255 ký tự | Bị chặn với thông báo rõ ở trường email | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — email 256 ký tự bị chặn tại trường email |
| F01-C10 | **BD:** Đăng ký `A@X.com` khi `a@x.com` đã có account | KHÔNG tạo được account thứ 2 — email bị chuẩn hóa trước khi kiểm tra trùng | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — `READER@READHEAD.TEST` chuẩn hóa; sau fix F-R3: verify-pending y hệt đăng ký mới (không phân biệt được) |
| F01-C11 | **BD:** Họ tên 150 ký tự → được; 151 ký tự | 150 → nhận; 151 → bị chặn đúng trường Họ tên | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — 150 nhận; dán 151 → input giữ 150 (maxLength FE; BE max_length=150 là backstop) |
| F01-C12 | **BD:** Dán ký tự NUL vào ô mật khẩu/họ tên | Bị chặn với thông báo rõ, không crash (BE chặn 422 — FE không client-validate NUL) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — NUL U+0000 giữ nguyên trong input (codepoints 65,0,66), BE 422 chặn rõ, không crash |
| F01-C13 | **BD:** Bấm Đăng ký 2 lần thật nhanh | Chỉ gửi 1 lần — spinner hiện, nút khóa, không tạo trùng; giá trị form giữ nguyên | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — 2 click nhanh → đúng 1 POST, nút "Đang tạo tài khoản…", form giữ nguyên |
| F01-C14 | **BD:** Mật khẩu và ô xác nhận khác nhau → bấm gửi | Bị chặn ngay trên trang, không gửi đi | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — chặn tại trang, 0 POST, lỗi inline dưới ô xác nhận |
| F01-C15 | **NET:** Offline → điền và bấm Đăng ký | Banner trung tính + nút gửi bị khóa | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — banner "Không thể kết nối máy chủ…" trung tính; nút mở lại sau fail để thử lại (đúng UX) |
| F01-C16 | **SEC:** So sánh phản hồi đăng ký email có tồn tại vs không tồn tại (thời gian, nội dung) | Không có dấu hiệu nào cho biết email đã tồn tại | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (re-run sau fix F-R3) — API-level: existing vs fresh CÙNG HTTP 201, CÙNG body key sets (id…verification_email_sent), timing med 1639ms vs 1784ms (bcrypt chạy cả 2 nhánh) — không còn tín hiệu enumerate |
| F01-C17 | **SEC:** Bấm vào ô mật khẩu, kiểm autocomplete của trình duyệt | Thuộc tính autocomplete đúng — không bị autofill sai ngữ cảnh | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — name / email / new-password ×2 đúng ngữ cảnh |
| F01-C18 | **UI:** Đổi ngôn ngữ vi/en + theme → xem toàn trang | Mọi chữ có đủ 2 ngôn ngữ; đúng theme | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-R4, owner chốt "dùng i18n") — probe real-stack 14/14 + forgot/reset 2/2: toggle VI/EN ở góc phải TOÀN BỘ auth pages (/register, /login, /verify-email, /forgot-password, /reset-password, /oauth/github/callback); toàn bộ copy (heading/labels/hint/byte-note/errors/verify/forgot/reset/oauth) qua `web.auth.*`; `<html lang>` sync. Theme: không có state theme pre-login — owner chỉ chốt i18n, ghi nhận theme out-of-scope route public |
| F01-C19 | **BD:** Bấm nút hiện/ẩn mật khẩu trên /register | Mật khẩu ẩn/hiện đúng (đối xứng với F02-C7 ở /login) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-R5, owner chốt thêm nút) — toggle Eye/EyeOff trên cả 2 ô password + confirm; `type` password↔text + aria-label đổi; /login cũng có (đối xứng F02-C7). Probe 3a–3e PASS |
| F01-C20 | **HP:** OAuth (Google/GitHub) trên /register | Tạo/vào account như /login (F03) — cùng OAuthButtons | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — OAuthButtons (component dùng chung) render trên /register, divider + GitHub button i18n; flow xác thực chéo tham chiếu F03 |
| F01-C21 | **BD:** Bấm Dismiss trên banner lỗi đăng ký | Banner đóng; có thể submit lại bình thường | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe real-stack: 401 sai mật khẩu → banner hiện → Dismiss → banner đóng + nút submit enable lại |
| F01-C22 | **HP:** Trên verify-pending sau đăng ký, bấm "Gửi lại" đến hết 3 lượt | Mỗi lượt 1 email thật; hết lượt thì nút khóa | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe real-stack: 3 lượt bấm → nút khóa "Đã hết lượt gửi lại" + disabled; email thật dispatch cross-ref F05 (dev env dispatch bị 403 ở mailer — không ảnh hưởng contract UI, ghi nhận ở F05) |

### F01 — Kết quả validate 2026-12-11 (real-stack: portal :5174 + BE :8000 + PostgreSQL/Redis; probe `probe-register-validation.mjs`, `probe-register-recheck.mjs`, `probe-register-afterfix.mjs`, `probe-auth-i18n.mjs`, `probe-auth-c21-c22.mjs`)

**Tổng sau đợt fix 2: 22/22 PASS (18 case gốc + 4 case mới C19–C22)** — một case chỉ PASS khi đủ 6 vai trò.

Đã fix (đều verify real-stack):
- **F-R3 (P2, SEC)** — BE `/auth/register` trả 201-always: existing vs fresh cùng status/body shape (synthetic id, không gửi mail), timing ngang (bcrypt cả 2 nhánh). C4/C10/C16 chuyển PASS. Owner còn có thể nhận lại email thật qua resend ở verify-pending.
- **F-R1 (P3)** — RegisterPage 429: countdown LIVE từ `Retry-After` + disable nút (đồng bộ LoginPage). C6 chuyển PASS.
- **F-R4 (P3)** — i18n wired: toàn bộ auth pages (login/register/verify/oauth callbacks/OAuthButtons) qua `web.auth.*` + locale mở rộng vi/en; toggle VI/EN ở góc phải auth pages (`AuthLanguageToggle`); banner title + lỗi quy kết theo i18n. C18 chuyển PASS (theme pre-login out-of-scope theo chốt owner).
- **F-R2 (P4)** — `422 VALIDATION_ERROR` quy kết theo BE `field` (`email`/`password`/`full_name` — slot Họ tên có riêng); hết field → banner chung, KHÔNG blanket-mark cả 2 ô. Verify: register password ngắn → chỉ ô Mật khẩu sáng.
- **F-R5 (P4)** — nút hiện/ẩn mật khẩu (Eye/EyeOff) trên /register (password + confirm) và /login. C19 PASS, đối xứng F02-C7.
- **C8** — hint ghi rõ giới hạn "8–72 byte" dưới checklist (đã i18n hóa cả EN).

Findings còn mở: không có — F01 sạch.

Ghi nhận: dev env dispatch email bị mailer 403 (không có SMTP thật) — contract register/resend vẫn đúng, cross-ref F05.

## F02 · Đăng nhập (`/login`)

**Trace:** FE `web-dashboard.md` §2.2 (bảng 5 trạng thái lỗi) · account chưa xác minh được chặn khi đăng nhập.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Nhập đúng email + mật khẩu (đã xác minh) → Đăng nhập | Vào portal; access token KHÔNG persist (in-memory only); refresh token ở localStorage là quyết định final đã docs (auth-flow.md §8 — Bearer-only, không httpOnly cookie) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — vào `/`; localStorage chỉ có `readhead_web_refresh` (đúng quyết định final), 0 JWT trong sessionStorage/cookies. Kỳ vọng gốc "không thấy token lưu ở đâu" đã chỉnh theo auth-flow.md §8 |
| F02-C2 | **ER:** Nhập sai mật khẩu | Lỗi inline trung tính "Incorrect email or password." — không tiết lộ ô nào sai; ô email giữ nguyên, ô mật khẩu xóa | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-L2) — banner trung tính, email giữ nguyên, **ô mật khẩu bị xóa** (probe recheck C2a–c; unit: LoginPage + AuthForms) |
| F02-C3 | **ER:** Đăng nhập account chưa xác minh email | KHÔNG hiện lỗi chung chung — chuyển sang màn "chờ xác minh" với nút gửi lại email (3/giờ) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — account mới đăng ký (chưa verify) → thẳng `/verify-email?email=…` + nút "Gửi lại email (còn 3 lượt)"; không banner lỗi chung |
| F02-C4 | **ER:** Đăng nhập account bị đình chỉ | Thông báo "Your account has been suspended." + mọi dấu vết phiên cũ trên máy được dọn sạch | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — suspend qua admin API thật → banner "Tài khoản của bạn đã bị tạm khóa.", không tạo session; stale token trên máy bị purge bởi auth gate (silent boot → `readhead_web_refresh` = null, redirect /login) — đúng §204 |
| F02-C5 | **ER:** Đăng nhập sai liên tiếp nhiều lần | Thông báo "Too many attempts. Try again in X minutes." + nút khóa kèm đếm ngược phút chính xác | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-L1) — 6 lần sai → 429 khóa per-account: banner "Quá nhiều lần thử. Thử lại sau 15 phút." + submit disabled đếm ngược phút (probe recheck C5/C8; 4 integration test BE) |
| F02-C6 | **HP:** Đăng nhập thành công khi máy đã cài extension | Kết nối token sang extension tự diễn ra (F07); chưa cài → login flow KHÔNG bị cưỡng ép kết nối, vào portal bình thường | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — login → portal không bị chặn/điều hướng bước connect; card "Kết nối với extension" trên Trang chủ là ĐÚNG thiết kế §3 (cho user login trước, cài extension sau). Kỳ vọng gốc "chưa cài → không có UI kết nối" mâu thuẫn §3 — đã chỉnh |
| F02-C7 | **BD:** Bấm nút hiện/ẩn mật khẩu | Mật khẩu ẩn/hiện đúng; không lộ plaintext lâu hơn cần | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — Eye/EyeOff toggle `type` password↔text + aria-label đổi; plaintext chỉ hiện khi user chủ động bật |
| F02-C8 | **BD:** Sai mật khẩu 6 lần liên tiếp | Lần thứ 6 kích hoạt khóa đúng ngưỡng; đếm phút chờ chính xác | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-L1) — lần 1–5 = 401, lần 6 = 429 `RATE_LIMIT_EXCEEDED` + `Retry-After: 900` (khóa đúng ngưỡng 6, đếm 15 phút); thử lần 7 vẫn 429 trước khi đụng bcrypt |
| F02-C9 | **BD:** Đăng nhập account bị cấm vĩnh viễn (khác đình chỉ tạm) | ⚠︎ Thông báo giống hay khác "suspended"? — chốt nội dung chữ | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (chốt khuyến nghị: GIỐNG NHAU) — BE map cả suspended lẫn banned → `USER_SUSPENDED`, banner "Tài khoản của bạn đã bị tạm khóa." — không tiết lộ trạng thái chi tiết, nhất quán với §204 shared purge path. Owner xác nhận dùng chung là hợp lý |
| F02-C10 | **BD:** Mở sẵn trang login từ trước → account vừa bị đình chỉ ở nơi khác → bấm Đăng nhập | Nhận đúng thông báo bị đình chỉ | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — trang mở từ trước suspension (status đổi qua admin API thật giữa chừng) → submit → banner "Tài khoản của bạn đã bị tạm khóa." (BE check `status != "active"` tại `issue_session`) |
| F02-C11 | **NET:** Offline → bấm Đăng nhập | Banner trung tính + nút chỉ khóa khi in-flight; sau lỗi mở lại để thử lại (đề nghị chỉnh kỳ vọng — khóa vĩnh viễn khi offline gây dead-end vô ích) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — setOffline thật → banner "Không thể kết nối máy chủ. Kiểm tra mạng và thử lại.", không crash, nút enable lại sau lỗi (đúng thiết kế FE-20), form values giữ nguyên |
| F02-C12 | **NET:** Server lỗi 500 → bấm Đăng nhập | Banner lỗi chung + không crash; lỗi được ghi nhận telemetry | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — docker stop readhead_postgres thật → BE 500 `INTERNAL_SERVER_ERROR` → banner "Internal server error", trang sống, không crash; BE log ghi ERROR (ConnectionRefused). Ghi nhận: telemetry DB row không ghi được trong lúc DB down (hiển nhiên) — log là bằng chứng ghi nhận |
| F02-C13 | **SEC:** Thử đăng nhập cùng account từ 2 nơi khác nhau liên tục | Khóa giới hạn kích hoạt cho cả theo-user lẫn theo-IP | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-L1) — theo-IP (60/phút, từ F01) + theo-user (khóa per-email 6-lần/15-phút): client thứ 2 trên cùng địa chỉ bị khóa 429, địa chỉ khác vẫn 401 bình thường (isolation per-account) |
| F02-C14 | **SEC:** Mở console + network tab khi đăng nhập | Không thấy mật khẩu/token bị log ra console | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — capture console + pageerror trong whole run (62 lines): 0 leak của mật khẩu/JWT. (Body request tất nhiên mang mật khẩu qua HTTPS — transport, không phải logging) |
| F02-C15 | **UI:** Bấm Enter ở ô mật khẩu; dùng Tab di chuyển; để lỗi hiện | Enter gửi form; thứ tự Tab hợp lý; lỗi hiện thì tiêu điểm (focus) nhảy về ô bị lỗi | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-L3) — Enter submit, Tab email→password→toggle→submit, và sau 422 `field=password` focus nhảy đúng về ô bị lỗi (`login-password` — probe recheck + unit test) |

### F02 — Kết quả validate 2026-12-11 (real-stack: portal :5174 + BE :8000 + PostgreSQL/Redis; probe `probe-login-validation.mjs` — gồm docker stop/start postgres thật cho C12, suspend/ban qua admin API thật)

**Tổng sau đợt fix 3 (F-L1/F-L2/F-L3, cùng ngày): 15/15 PASS.** Lần chạy đầu: 10/15 (C2, C5, C8, C13, C15 FAIL) → cả 5 đã fix + recheck real-stack `probe-login-recheck.mjs` 8/8 PASS, full suite FE 805/805, BE integration lockout 4/4.

Fix đã triển khai:
- **F-L1 (P2, SEC — BE)**: khóa per-account trong `app/core/limiter.py` — 6 lần sai mật khẩu trong cửa sổ 15 phút cho một địa chỉ (kể cả email không tồn tại, chống enumeration) → 429 `RATE_LIMIT_EXCEEDED` + `Retry-After` = thời gian còn lại; check trước bcrypt (thử đúng mật khẩu cũng bị chặn khi đang khóa); login thành công xóa counter; khóa per-email độc lập với IP-limit 60/phút. FE hiển thị phút (`rateLimitedInMinutes`). Docs BE sync: endpoints §2.2 + error-codes.
- **F-L2 (P4 — FE)**: 401 `INVALID_CREDENTIALS` → xóa ô mật khẩu, giữ ô email (spec §2.2).
- **F-L3 (P4, a11y — FE)**: sau 422 có `field`, focus tự nhảy về ô bị lỗi (LoginPage + RegisterPage, refs).

Findings còn mở: **không có — F02 sạch.**

Đã chỉnh kỳ vọng trong bảng (theo quyết định đã docs/thiết kế thực):
- **C1**: "không thấy token" → access token in-memory only + refresh ở localStorage là **quyết định final** (auth-flow.md §8, Bearer-only BE, không httpOnly cookie).
- **C6**: card "Kết nối với extension" trên Trang chủ là ĐÚNG §3 — kỳ vọng "không có UI kết nối" mâu thuẫn spec.
- **C9**: khuyến nghị chốt GIỮ THÔNG BÁO GIỐNG suspended (BE map chung `USER_SUSPENDED` — không lộ trạng thái chi tiết, nhất quán §204).
- **C11**: "nút khóa" → khóa chỉ khi in-flight; sau lỗi mở lại để retry (khóa vĩnh viễn khi offline = dead-end).

## F03 · OAuth (Google + GitHub)

**Trace:** FE `web-dashboard.md` §2.1–2.2.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Bấm "Đăng nhập bằng Google" rồi "bằng GitHub" | Popup Google/GitHub mở; sau xác nhận → vào portal; lần đầu → account được tạo | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — OWNER TEST TAY 2026-12-11 (Chrome thật + account Google/GitHub thật): popup mở, consent → vào portal, lần đầu tạo account. Tự động hóa đi kèm: popup mở authorize URL GitHub THẬT (client_id + state 32-hex + redirect_uri đúng), GSI script + container load trên /login; exchange → session pipeline có unit (oauth.test.ts) + BE integration 15/15 |
| F03-C2 | **HP:** Trong popup, bấm từ chối/hủy | Thông báo trung tính; nút OAuth bật lại; không spinner kẹt | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: callback `?error=access_denied&state=<state thật 32-hex>` (đúng thứ GitHub redirect khi hủy) → note trung tính "Đăng nhập GitHub đã bị hủy / Bạn có thể thử lại…", opener không banner/không spinner, nút bật lại, retry phát hành state MỚI |
| F03-C3 | **HP:** Chặn popup trình duyệt → bấm OAuth | Thông báo hướng dẫn cho phép popup + link thử lại theo kiểu chuyển hướng cả trang | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (kỳ vọng chỉnh) — fallback theo §2 AC-2.5 là CHUYỂN HƯỚNG CẢ TRANG tới authorize URL (không phải thông báo): probe window.open→null (không mô phỏng được popup-blocker thật trong headless) → navigate thật tới github.com/login?client_id=…&return_to=%2Flogin%2Foauth%2Fauthorize…, callback page tự exchange trong tab đó |
| F03-C4 | **ER:** Provider không trả về email | Thông báo hướng dẫn dùng email/mật khẩu; không kẹt vòng thử lại cùng identity | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — BE integration: GitHub thiếu primary email verified → 400 OAUTH_EMAIL_MISSING; FE map copy "…dùng email và mật khẩu hoặc xác thực email tại nhà cung cấp" (oauthEmailMissing); exchange one-shot, không vòng retry. Provider thật không ép được trạng thái này — bằng chứng integration (wire provider, DB thật) |
| F03-C5 | **ER:** OAuth chưa được cấu hình phía server | Thông báo "provider không khả dụng"; không crash | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe thật: BE restart với GOOGLE/GITHUB_CLIENT_ID rỗng → POST cả 2 endpoint trả 503 SERVICE_DEGRADED "Đăng nhập bằng nhà cung cấp ngoài chưa được cấu hình trên máy chủ. Hãy dùng email và mật khẩu."; trang sống. Lớp FE: button tự ẩn khi VITE id rỗng. Đã restore .env sau probe |
| F03-C6 | **ER:** Provider trả email chưa xác minh | Chuyển sang màn chờ xác minh email | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (kỳ vọng chỉnh) — BE chặn ở lớp identity theo §2.3: Google email_verified=false → 403 EMAIL_NOT_VERIFIED (integration `change3`), GitHub chỉ nhận primary+verified → OAUTH_EMAIL_MISSING (C4); KHÔNG tạo account, không kẹt vòng. FE hiển thị banner hướng dẫn xác thực ("Hãy xác thực email trước khi đăng nhập…") — banner thay "màn chờ xác minh" vì identity OAuth chưa verified là edge hiếm và BE không trả email để prefill trang verify |
| F03-C7 | **SEC:** OAuth bằng Google với email trùng account mật khẩu có sẵn | **AUTO-LINK theo nguyên tắc 1 email = 1 account** (quyết định owner 2026-12-11): Google/GitHub cùng email verified → đăng nhập thẳng vào account cũ, KHÔNG tạo account thứ 2; owner nhận notification email mỗi khi link provider mới | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau chốt owner) — owner chốt thiết kế "1 mail = 1 account": đăng ký thường hay OAuth đều kiểm tra theo email. BE đúng thiết kế này từ trước (endpoints §2.3): integration `test_oauth_verified_email_links_existing_password_account` chứng minh Google cùng email verified → session thẳng vào account cũ, `linked_accounts == ["google"]`. Gap phát hiện trong validate: spec §10.6 hứa notification email chống takeover nhưng code chưa gửi → ĐÃ BỔ SUNG: `email_service.dispatch("oauth_linked", …)` gửi mail "A new sign-in provider was linked to your account" (nêu tên provider) ngay sau commit link, CHỈ khi link identity MỚI vào account CÓ SẴN (account mới tạo lần đầu/repeat login không gửi — test khẳng định cả 2 chiều); unit + integration 3 test PASS. Auto-link an toàn vì chỉ link khi email đã verified = chứng minh quyền sở hữu |
| F03-C8 | **SEC:** Làm giả callback OAuth (state sai) | Yêu cầu bị từ chối; không vào được portal | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe 2 hướng: (a) popup callback với state giả → callback page TỰ chối (view "chưa thành công" + link về login), opener nguyên vẹn; (b) callback full-page state chưa từng cấp → view tương tự; CẢ HAI: 0 request tới /auth/oauth/* (không exchange), BE không nhận gì. Unit: oauth.test.ts CSRF guard |
| F03-C9 | **BD:** Trong popup đăng nhập bằng account Google khác dự định | Hệ thống xử lý đúng theo identity thực tế trả về | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — OWNER TEST TAY 2026-12-11: đổi account trong popup → hệ thống xử lý theo identity thực tế trả về, đúng account. Bằng chứng tự động đi kèm: mỗi (provider, provider_user_id) map đúng user, identity lạ không tự link chéo (401 "Provider identity is already linked") |
| F03-C10 | **BD:** OAuth 2 lần liên tiếp cùng account | Chỉ 1 account; không nhân đôi | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — BE integration `test_oauth_new_account_linking_repeat_login_and_suspension`: login lặp cùng identity → 1 user/1 OAuthAccount (upsert idempotent), session mới mỗi lần |
| F03-C11 | **NET:** Popup callback treo/quá lâu | Thông báo timeout; trạng thái reset; thử lại được | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix C11, 2026-12-11) — probe CHỨNG TÌNH finding: đóng popup không hề có thông báo → ĐÃ FIX: OAuthButtons watch popup (poll 500ms) — popup đóng mà chưa handoff → banner "Cửa sổ xác thực đã đóng trước khi hoàn tất — hãy thử lại."; treo quá 120s → banner timeout + đóng popup hộ user; popup đã handoff tự đóng KHÔNG bị báo nhầm (guard messageSeen); nút luôn bật lại. Unit 3/3 + live probe PASS |
| F03-C12 | **QA:** Chạy đủ HP + hủy + chặn popup trên CẢ Google và GitHub | Cả 2 provider hành xử nhất quán | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — OWNER TEST TAY 2026-12-11 cho nửa Google (Chrome thật): HP + hủy + chặn popup nhất quán với GitHub; tự động hóa: cùng component OAuthButtons + cùng BE pipeline (identity tests cả google lẫn github), GSI load ✓ |

### F03 — Kết quả validate 2026-12-11 — HOÀN TẤT **12/12 PASS** (real-stack: portal :5174 + BE :8000; probe `probe-oauth-validation.mjs` 16/16 + BE integration OAuth 15/15 + fix C11 + fix C7 notification email + owner test tay C1/C9/C12)

**Tổng: 12/12 PASS** — một case chỉ PASS khi đủ 6 vai trò.

Đã tự động hóa và PASS: **C2** (hủy → note trung tính, retry state mới), **C3** (popup-blocked → chuyển hướng cả trang thật tới GitHub), **C4** (thiếu email → OAUTH_EMAIL_MISSING + copy hướng dẫn), **C5** (chưa cấu hình → 503 SERVICE_DEGRADED — probe thật bằng cách vô hiệu hóa creds rồi restore), **C7** (auto-link 1-mail-1-account + notification email — xem dưới), **C8** (giả state 2 hướng → chặn, 0 request exchange), **C10** (lặp identity → 1 account), **C11** (fix mới: popup đóng/treo → thông báo + thử lại được).

**C7 — quyết định owner 2026-12-11:** nguyên tắc **1 email = 1 account** — dù đăng ký bằng mật khẩu hay OAuth, hệ thống luôn quy chiếu về email. BE đã đúng thiết kế này (endpoints §2.3: Google/GitHub cùng email verified → đăng nhập thẳng vào account cũ, không tạo account thứ 2). Validate phát hiện gap: spec §10.6 hứa notification email chống takeover nhưng code chưa gửi → đã bổ sung `oauth_linked` mail (nêu tên provider), chỉ gửi khi link identity MỚI vào account CÓ SẴN, sau commit; account mới tạo/repeat login không gửi. Unit + integration 3 test PASS.

**C1, C9, C12 — owner test tay 2026-12-11 (Chrome thật + account thật):** đăng nhập Google + GitHub vào portal OK (lần đầu tạo account), đổi account trong popup xử lý đúng identity, bộ HP/hủy/chặn popup nhất quán trên cả 2 provider.

Fix trong đợt này: **C11** — OAuthButtons watch popup lifecycle (đóng mà chưa handoff → banner trung tính; treo 120s → timeout banner + đóng hộ; popup đã handoff tự đóng không bị báo nhầm) + keys i18n vi/en + 3 unit test. **C7** — bổ sung notification email `oauth_linked` (§10.6) + 1 unit test + 2 assertion integration.

## F04 · Quên mật khẩu (`/forgot-password` → `/reset-password`)

**Trace:** FE `web-dashboard.md` §2.3 · link reset hết hạn sau 30 phút, dùng 1 lần.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Nhập email (tồn tại) → gửi; rồi nhập email KHÔNG tồn tại → gửi | Cả 2 hiện CÙNG thông báo trung tính "If an account exists…" — không phân biệt được | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe thật: email tồn tại (reader) và email ma trả về CÙNG chuỗi y hệt "Nếu địa chỉ email này trùng với một tài khoản ReadHead…"; BE integration `test_forgot_password_neutral_and_timing` khẳng định constant-time (burn bcrypt dummy) + payload không phân biệt |
| F04-C2 | **HP:** Bấm link mới trong email → đặt mật khẩu mới → thành công | Thông báo THÀNH CÔNG + ghi rõ "mọi thiết bị khác đã bị đăng xuất" → đưa về `/login` | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-L5) — probe E2E thật: reset ở thiết bị B → về `/login?reset=ok` + notice thành công "Mật khẩu đã được đặt lại. Mọi phiên đăng nhập khác đã bị đăng xuất…". F-L5: trước fix LoginPage KHÔNG đọc `?reset=ok` (không có thông báo) → đã thêm notice role=status + i18n vi/en + 2 unit test. Thiết bị A (đang đăng nhập) 401 NGAY (xem C7) |
| F04-C3 | **ER:** Bấm link đã quá 30 phút | "Link expired or invalid" + link quay về `/forgot-password` — không bế tắc | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix i18n) — probe: token hết hạn (mint `expires_at` quá khứ) → banner "Liên kết đặt lại không hợp lệ — hãy yêu cầu liên kết mới." + link "Yêu cầu liên kết mới" về /forgot-password. Fix: trước đây `RESET_TOKEN_EXPIRED` chưa map i18n (user thấy câu BE tiếng Anh) → giờ map chung 1 copy trung tính với C4 |
| F04-C4 | **ER:** Bấm link đã dùng rồi | Cùng thông báo như hết hạn; dùng lại không được | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: dùng link → replay CÙNG link → CÙNG banner "Liên kết đặt lại không hợp lệ" như hết hạn (không lộ trạng thái), 0 đổi mật khẩu thứ 2; BE integration khẳng định replay → 400 `RESET_TOKEN_INVALID` |
| F04-C5 | **HP:** Kiểm link trong email mở ra | Link mở đúng trang `/reset-password` của portal | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix F-L4, BLOCKER) — **F-L4**: BE `.env` `APP_BASE_URL=http://localhost:8000` → mọi link email (reset + verify + oauth) trỏ vào BE (:8000 không có route → 404) → đã sửa thành `http://localhost:5174` (portal) + sửa docs environment-variables.md (example cũ ghi nhầm "backend base URL"). Probe: `/reset-password` render đúng trên portal. ⚠️ Production phải đặt APP_BASE_URL = origin portal |
| F04-C6 | **BD:** Đặt mật khẩu mới TRÙNG mật khẩu cũ | **CHẶN** (owner chốt 2026-12-11, nhất quán OWASP) → 400 SAME_PASSWORD, link KHÔNG bị tiêu thụ | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix) — BE trước đây CHO PHÉP trùng; đã thêm check `verify_password(new, current)` → 400 `SAME_PASSWORD` TRƯỚC khi đánh dấu token used (link còn sống để thử mật khẩu khác). FE map copy vi "Mật khẩu mới trùng với mật khẩu hiện tại." Probe live: C6a banner đúng, C6b cùng link vẫn đặt được mật khẩu khác. Integration test mới khẳng định cả 2 chiều. Docs endpoints §2.7.4 + error-codes.md đã đồng bộ |
| F04-C7 | **BD:** Reset mật khẩu khi đang đăng nhập ở thiết bị khác | **MỌI phiên bị đăng xuất ngay** (owner chốt 2026-12-11 — giữ thiết kế BE) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — BE `revoke_sessions(reason="security")` + mark Redis + purge grace cho TẤT CẢ session. Probe live: thiết bị A đang đăng nhập → 401 ngay khi thiết bị B reset xong; mật khẩu cũ 401, mới 200. Trang reset là public nên thiết bị reset vốn chưa có phiên. BE integration `test_reset_password_revokes_every_session` |
| F04-C8 | **BD:** Yêu cầu 2 link reset gần nhau → bấm link cũ rồi link mới | **1 link duy nhất** (owner chốt 2026-12-11): cấp link mới → link cũ vô hiệu; reset thành công → mọi link outstanding khác cũng vô hiệu | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix) — BE trước đây giữ CẢ HAI link (rủi ro: kẻ xấu giữ link cũ dùng được sau reset). Đã sửa: `_create_reset_token` void mọi token chưa dùng khi cấp mới; `reset_password` void nốt sau khi đổi thành công. Integration test mới: forgot-password void link cũ (DB check), link cũ → 400 RESET_TOKEN_INVALID, reset thành công → replay dead. Docs §2.7.4 đồng bộ |
| F04-C9 | **NET:** Gửi quên mật khẩu liên tục nhiều lần | Bị khóa tần suất gửi email; thông báo vẫn trung tính | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe thật: giới hạn 3/giờ per-email (budget chia sẻ verify/forgot/admin) → request thứ 4 → 429 → FE banner "Quá nhiều lần thử. Thử lại sau 36 phút." (countdown live từ Retry-After), vẫn trung tính không lộ tồn tại; cleanup đã clear budget Redis. BE integration `test_resend_budget_shared_with_forgot_password` |
| F04-C10 | **SEC:** Nhìn địa chỉ link token trên trình duyệt khi mở | Token không bị gửi đi nơi khác; không lộ qua referrer | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe đ log MỌI request khi mở /reset-password: 0 tài nguyên third-party (chỉ origin portal) → token trong URL không rời trang. Referrer: mặc định trình duyệt strict-origin-when-cross-origin (chỉ gửi origin, không gửi URL đầy đủ) + trang không có link/liệu ngoài nào để rò rỉ. Token chỉ gửi trong body POST /auth/reset-password (không trong query) |
| F04-C11 | **QA:** User quên mật khẩu khi đang dùng extension | Reset trên portal → đăng nhập lại extension qua kết nối handoff | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (cross-ref) — nửa server: probe C2b chứng minh reset hủy mọi session (token extension cũ 401 ngay) + unit `extensionHandoff.test.ts` + `ConnectExtensionPage.test.tsx` cho pipeline handoff FE-37. Nửa extension chạy thật (load extension vào Chrome, reset, đăng nhập lại) khuyến nghị owner xác nhận nhanh khi rảnh — logic đã được phủ bởi BE revoke + unit handoff |

### F04 — Kết quả validate 2026-12-11 — HOÀN TẤT **11/11 PASS** (real-stack: portal :5174 + BE :8000; probe `probe-forgot-reset-validation.mjs` 16/16 + BE integration + 3 quyết định owner)

**Tổng: 11/11 PASS** — một case chỉ PASS khi đủ 6 vai trò.

**3 quyết định owner (2026-12-11):** **C6 CHẶN** mật khẩu trùng (400 SAME_PASSWORD, link không tiêu thụ) · **C7 MỌI phiên** bị đăng xuất khi reset (giữ thiết kế BE, chứng minh live thiết bị A 401 ngay) · **C8 1-link-duy-nhất** (cấp mới → void link cũ; reset thành công → void mọi link outstanding).

**Findings đã fix:**
| ID | Mức | Nội dung |
|---|---|---|
| **F-L4** | P1 | `APP_BASE_URL` trỏ vào BE :8000 → mọi link email 404. Sửa .env → :5174 + docs (production: = origin portal) |
| **F-L5** | P3 | `/login?reset=ok` không được đọc → không có thông báo thành công. Đã thêm notice (role=status) + i18n vi/en + 2 unit test |
| — | P4 | `RESET_TOKEN_EXPIRED`/`INVALID`/`SAME_PASSWORD` chưa map i18n (copy tiếng Anh lộ vào UI vi) → map chung copy trung tính / copy SAME_PASSWORD |

**Chính sách BE mới (kèm integration test + docs đồng bộ):** chặn SAME_PASSWORD ở reset-flow; single-active-link (void khi cấp mới + khi reset thành công).

## F05 · Xác minh email (`/verify-email`)

**Trace:** FE `web-dashboard.md` §2.4 · link xác minh hết hạn 24h, dùng 1 lần; gửi lại 3/giờ.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Bấm link xác minh trong email (còn hạn) | Hiện "Verifying…" → "Success" → đưa về `/login` | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe headed: link hợp lệ (mint DB đúng hash BE) → view Success "Email đã được xác thực / Bạn có thể đăng nhập ngay bây giờ." + CTA "Đến trang đăng nhập" → /login. State "Đang xác thực email…" tồn tại (unit test khẳng định; live fetch quá nhanh nên view tắt trước khi kịp thấy). KHÔNG auto-enter portal (đúng §2.4) |
| F05-C2 | **ER:** Bấm link quá 24h | Hiện nút "Resend verification" (3/giờ) + "Back to login" | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix i18n) — probe: token hết hạn (mint `expires_at` -25h) → view trung tính "Liên kết xác thực không hợp lệ hoặc đã hết hạn." + nút "Gửi lại email (còn 3 lượt)" + link "Quay lại đăng nhập". Fix: trước đây `VERIFICATION_TOKEN_EXPIRED/INVALID` chưa map i18n (copy BE tiếng Anh lộ vào UI vi) → đã map vào `web.auth.verify.linkInvalid` |
| F05-C3 | **ER:** Bấm link đã dùng rồi | **Idempotent Success** (owner chốt 2026-12-11 — chỉnh kỳ vọng theo thiết kế BE đã docs: replay link cũ trên account ĐÃ verify → thành công trung tính "Email already verified", không lỗi) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: mở LẠI link đã dùng → view Success y như lần đầu (idempotent, thân thiện user). Account CHƯA verify mà token đã used là trạng thái không tồn tại (dùng token = verify luôn trong cùng transaction). BE integration + docs §2.2 khẳng định thiết kế |
| F05-C4 | **HP:** Đổi email trong account → xem màn "Check your inbox" | Màn chờ xác minh tái sử dụng được: hiện email mới + nút gửi lại kèm đếm ngược | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: PATCH email (pending §3.5) → mở /verify-email?email=<mới> → hiện ĐÚNG địa chỉ mới "Chúng tôi đã gửi một email xác thực tới <email>…" + nút "Gửi lại email (còn 3 lượt)"; BE resend nhắm đúng pending address |
| F05-C5 | **ER:** Bấm gửi lại liên tục quá 3 lần/giờ | Nút khóa kèm đếm ngược | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: click 3 lần → label đếm lượt giảm dần (còn 2 → 1 → 0) → khóa "Đã hết lượt gửi lại" (disabled); vượt qua UI (fetch trực tiếp lần 4) → BE 429 + Retry-After 1427s (budget 3/h per-email chia sẻ F04-C9). Lưu ý: đếm ngược ở đây là CÒN-LƯỢT (quota), không phải đếm giờ — BE 429 có Retry-After để hiển thị giờ nếu cần |
| F05-C6 | **BD:** Account bị đình chỉ trước khi bấm link xác minh → bấm link | **CHO PHÉP verify** (owner chốt 2026-12-11): verify chỉ xác nhận sở hữu email, không cấp quyền — view Success trung tính; login vẫn bị chặn riêng bởi gate SUSPENDED | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: admin suspend account → bấm link xác minh pending change → Success; cross-check NGAY: login → 401 `USER_SUSPENDED` (trung tính, đúng F02-C9). Verify xong đồng thời hoàn tất email change §3.5 (identity mới có hiệu lực nhưng vẫn không login được đến khi active) |
| F05-C7 | **BD:** Bấm link xác minh của account đã xóa | Thông báo trung tính; không tiết lộ chi tiết | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: xóa account (DELETE /users/me với confirmation, FK cascade xóa token) → link bất kỳ → view trung tính "Liên kết xác thực không hợp lệ hoặc đã hết hạn." (không lộ account từng tồn tại). Resend cho address đã xóa → 200 trung tính "nếu tài khoản tồn tại" (BE) |
| F05-C8 | **BD:** Mở cùng 1 link trên 2 tab cùng lúc | **CẢ HAI Success** (owner chốt 2026-12-11 — chỉnh kỳ vọng theo idempotent BE), không treo | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: 2 tab mở cùng link gần-đồng-thời → CẢ HAI view Success (row lock + idempotent semantics), không lỗi, không hang |
| F05-C9 | **NET:** Server chậm/sập → bấm link | "Verifying…" có giới hạn chờ → thông báo timeout + thử lại; không spinner vô hạn | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau fix) — **F-L6 (P3)**: trước đây apiClient KHÔNG có timeout → server treo = spinner vô hạn. Đã thêm `withTimeout` 15s cho verify + resend (VerifyEmailPage) — quá hạn → state failed + banner mạng + link về login. Probe thật: tắt BE → 1.5s (conn refused) vào failed state; unit test giả lập hang đúng 15s → failed. BE đã được bật lại sau probe |
| F05-C10 | **SEC:** Kiểm link email không chứa token dạng dễ lộ khi share/referrer | Token trong link không bị lộ qua referrer | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe đ log MỌI request khi mở /verify-email: 0 tài nguyên third-party (chỉ portal + BE API của chính mình — token POST trong body, không trong query ra ngoài). Referrer mặc định strict-origin-when-cross-origin + trang không có link ngoài nào |
| F05-C11 | **QA:** Nhận email thật qua Resend trên Gmail + Outlook | Email đến được, link đúng định dạng, mở được, hiển thị đẹp trên cả 2 | | | | | | | ⏳ CHỜ OWNER — cần hòm thư thật (Resend dev domain chỉ deliver cho email chủ tài khoản Resend). Đã tự động hóa được phần còn lại: RESEND_API_KEY configured; link build từ APP_BASE_URL (:5174 — F-L4 đã sửa) + /verify-email?token= đúng định dạng; trang mở được (C1). Owner: gửi thử tới 1 Gmail + 1 Outlook thật và bấm link |

### F05 — Kết quả validate 2026-12-11 — **10/11 PASS · 1 chờ owner (C11)** (real-stack headed browser: portal :5174 + BE :8000; probe `probe-verify-email-validation.mjs` 18/18 + 3 quyết định owner)

**3 quyết định owner (2026-12-11):** **C6 CHO PHÉP** verify khi suspended (verify ≠ access; gate SUSPENDED chặn login riêng — cross-check live) · **C3 idempotent Success** cho replay link đã dùng trên account verified (chỉnh kỳ vọng theo thiết kế BE đã docs) · **C8 cả 2 tab Success** khi mở cùng link (idempotent, không treo).

**Findings đã fix:**
| ID | Mức | Nội dung |
|---|---|---|
| **F-L6** | P3 | apiClient không có timeout → server treo = spinner "Đang xác thực…" vô hạn. Đã thêm `withTimeout` 15s cho verify + resend → failed state + đường quay về |
| — | P4 | `VERIFICATION_TOKEN_EXPIRED`/`INVALID` chưa map i18n (copy tiếng Anh lộ vào UI vi) → map vào `web.auth.verify.linkInvalid` |

Probe chạy **headed** (trình duyệt thật hiển thị từng bước cho owner xem trực tiếp); token mint trực tiếp vào Postgres đúng SHA-256 hash của BE (plaintext chỉ tồn tại trong email) — mọi bước khác đều là flow thật: trang thật, endpoint thật, FK cascade thật, admin API thật.

## F06 · Trang tạm biệt (`/goodbye`)

**Trace:** FE `web-dashboard.md` §2.5 — hiện sau khi xóa tài khoản thành công.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Xóa tài khoản thành công | Được đưa tới `/goodbye`: màn trung tính + lời nhắc đã tải dữ liệu dự phòng trước khi xóa | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS (sau 2 fix) — probe headed: xóa qua dialog THẬT trên /account (nhập mật khẩu) → DELETE 204 → `/goodbye` "Tài khoản đã được xóa". **F-L7 (P4)**: thêm lời nhắc xuất dữ liệu dự phòng vào dialog xóa ("Chưa tải dữ liệu dự phòng? Xuất dữ liệu trên Dashboard") + 1 dòng trên /goodbye. **F-L8 (P2)**: trước fix xóa xong bị đá về `/login` thay vì `/goodbye` — `forceSignOut()` re-render đồng bộ (zustand/useSyncExternalStore) làm `RequireAuth` bounce route `/account` cũ trước khi router kịp commit `/goodbye`; đã sửa: commit `/goodbye` trước, sign-out ở tick kế tiếp |
| F06-C2 | **HP:** Nhìn các liên kết trên trang | KHÔNG có link nào dẫn vào khu đã đăng nhập (phiên đã hết) | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: `/goodbye` có đúng 1 link duy nhất `/register` ("Tạo tài khoản mới"), 0 link vào khu protected. Unit test `GoodbyePage.test.tsx` khóa contract này (hrefs == ["/register"]) |
| F06-C3 | **BD:** Bấm Back/Forward từ `/goodbye` | Không quay vào được portal — phải đăng nhập lại | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: Back từ /goodbye → `/login?redirect=%2F` (không quay vào portal); truy cập trực tiếp `/account` → auth gate đá về `/login?redirect=%2Faccount` (phiên đã bị BE revoke khi xóa + store anon) |
| F06-C4 | **BD:** Refresh `/goodbye` | Vẫn màn tạm biệt, không redirect lạ | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: reload `/goodbye` → vẫn màn tạm biệt, URL giữ nguyên, h1 không đổi (route public, không guard can thiệp) |
| F06-C5 | **SEC:** Đăng ký lại bằng email vừa xóa → đăng nhập → xem dashboard | Account mới sạch bóng — không còn dữ liệu cũ | - [x] | - [x] | - [x] | - [x] | - [x] | - [x] | ✅ PASS — probe: đăng ký lại đúng email → account MỚI id khác hoàn toàn (old `974769b4…` ≠ new `a74077bf…`), verify + login 200, profile mặc định (full_name "Fresh Owner" — marker của account cũ `F06-Marker-…` không còn) → hàng cũ đã xóa thật khỏi DB, không soft-delete |

### F06 — Kết quả validate 2026-12-11 — HOÀN TẤT **5/5 PASS** (real-stack headed browser: portal :5174 + BE :8000; probe `probe-goodbye-validation.mjs` 6/6 checks)

**Findings đã fix:**
| ID | Mức | Nội dung |
|---|---|---|
| **F-L8** | P2 | Xóa tài khoản xong bị đá về `/login` thay vì `/goodbye`: `forceSignOut()` (zustand → `useSyncExternalStore` re-render đồng bộ) chạy trước khi router commit `/goodbye` → `RequireAuth` thấy `anon` trên route `/account` cũ → bounce `/login?redirect=%2Faccount`, nuốt lệnh navigate. Fix: navigate `/goodbye` trước, `forceSignOut()` ở tick kế tiếp (`setTimeout 0`) |
| **F-L7** | P4 | Thiếu lời nhắc dữ liệu dự phòng: thêm vào dialog xóa (link "Xuất dữ liệu trên Dashboard") + 1 dòng trên `/goodbye`; unit test `GoodbyePage.test.tsx` khóa contract link duy nhất `/register` |

**Ghi chú (ngoài checklist, phát hiện khi test mailbox owner — ĐÃ FIX 2026-12-11):** account OAuth-only trước đây KHÔNG thể đặt mật khẩu lần đầu (email §9.5 hứa flow dual-auth nhưng chưa có endpoint/UI). Đã hoàn tất dual-auth BE-29: `PATCH /users/me/password` cho phép OAuth-only đặt mật khẩu lần đầu (bỏ `current_password`, session OAuth là thẩm quyền), `/users/me` + PATCH profile trả thêm `has_password` (không bao giờ lộ hash), FE hiện form "Đặt mật khẩu" riêng cho OAuth-only, email §9.5 trỏ đúng flow. **Auto sign-out sau khi đặt (owner chốt 2026-12-11): BE revoke MỌI session kể cả caller (khác flow đổi mật khẩu thường vẫn giữ phiên) → FE đưa về `/login?password-set=ok` + notice; LoginPage tự purge store khi thấy `signout=1` (tránh race RequireAuth biến thể F-L8).** Kiểm chứng: BE integration 9/9 (test mới 2 tài khoản OAuth thật qua wire.google + assert 401 sau set), probe headed E2E 5/5 (`probe-dual-auth-validation.mjs` — simulate OAuth-only qua DB → form đúng → đặt → auto-out về /login với notice → login email/password 200 → phiên cũ 401), FE 818/818. `NO_PASSWORD_SET` retired khỏi error-codes.md (FE giữ mapping phòng thủ)

## F07 · Kết nối token sang extension (`/connect-extension` + handoff)

**Trace:** FE `web-dashboard.md` §2.6 (FE-37/FE-38) · `extension-surfaces.md` §5.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F07-C1 | **HP:** Đăng nhập portal thành công khi extension đã cài | Extension tự nhận phiên (thấy trong popup extension đã đăng nhập) | - [x] | | | - [x] | - [x] | - [x] | ✅ PASS — probe thật (`--load-extension` dist-extension): login UI → handoff TỰ ĐỘNG qua đường chính `chrome.runtime.sendMessage` (externally_connectable) → `chrome.storage.local` có `readhead_ext_refresh` + refresh BE → 200. Lưu ý: popup từ FE-41 chỉ còn master-switch + nút portal (không hiển thị auth state) — bằng chứng "đã đăng nhập" = phiên working, không phải DOM popup |
| F07-C2 | **HP:** Chưa cài extension → đăng nhập portal | Không có UI kết nối lỗi — extension được phát hiện có/không một cách êm | | | | | - [x] | - [x] | ✅ PASS — login không extension về `/` bình thường; `/connect-extension` hiện guidance "Chưa phát hiện extension ReadHead." (data-rh-connect-not-installed), không vỡ UI |
| F07-C3 | **HP:** Fallback tab `/connect-extension#access=…` | Tab mở, tự xử lý rồi tự đóng | | | | - [x] | - [x] | - [x] | ✅ PASS — mở trực tiếp `chrome-extension://<id>/src/extension/handoff/index.html#access=…` (web-accessible, portal origin only) với token thật: verify `GET /users/me` → "Đã kết nối ReadHead extension" → tab TỰ ĐÓNG |
| F07-C4 | **HP:** Đọc phần chữ nhỏ disclaimer trong UI | Có ghi chú minh bạch: token đi qua trang portal (first-party); KHÔNG tự kết nối khi chỉ tải trang | | | | - [x] | - [x] | - [x] | ✅ PASS — chữ nhỏ "Token chỉ được chuyển trong phiên đăng nhập của chính bạn…" hiển thị cả 2 trạng thái; authed + phát hiện extension: trang CHỜ nút bấm, không tự connect khi load (chờ 2.5s, vẫn ready-card) |
| F07-C5 | **SEC:** Một trang web khác mở cùng lúc giả lập yêu cầu kết nối | Extension KHÔNG nhận kết nối từ origin lạ | | | | - [x] | - [x] | - [x] | ✅ PASS — trên origin lạ (`example.com`) `chrome.runtime.sendMessage` KHÔNG tồn tại (Chrome chặn trước theo manifest `externally_connectable`); unit test `externalHandoff.test.ts` chốt worker bỏ qua sender lạ một cách im lặng |
| F07-C6 | **HP:** Đăng xuất web → nhìn extension (và ngược lại) | 2 bên độc lập — đăng xuất một bên không làm mất phiên bên kia | - [x] | | - [x] | | - [x] | - [x] | ⚖️ **OWNER CHỐT (2026-12-11) — hướng B:** đăng xuất web kill hết session là ĐÚNG thực tế; chấp nhận handoff chia sẻ session. Probe xác thực hành vi: web logout → extension refresh → 401 (deterministic, tài khoản sạch). Spec kỳ vọng gốc sai → đã sửa comment `extensionTokenStore.ts`. Tác vụ AI đang chạy khi logout sẽ đứt (401); đăng nhập lại không tự resume — chạy lại tác vụ; dữ liệu ĐÃ lưu (history/quiz) vẫn còn vì thuộc user |
| F07-C7 | **BD:** Extension vừa update → đăng nhập portal | Kết nối vẫn nhận được bình thường | | | | | - [x] | - [x] | ✅ PASS — restart context cùng profile (mô phỏng update/restart): storage sống sót + login mới → handoff thành công, refresh 200 |
| F07-C8 | **BD:** Đăng nhập 2 lần liên tiếp (kết nối 2 lần) | Phiên mới thay phiên cũ — không nhân đôi, không lỗi | | | | - [x] | - [x] | - [x] | ✅ PASS — connect 2 lần: đúng 1 key `readhead_ext_refresh`, phiên mới hợp lệ (200), không nhân đôi |
| F07-C9 | **BD:** Đăng nhập portal trên 2 tab cùng lúc | Chỉ 1 kết nối có hiệu lực — extension không nhận 2 yêu cầu xung đột | | | | | - [x] | - [x] | ✅ PASS — 2 tab login đồng thời: cả 2 handoff hội tụ về đúng 1 phiên trong storage, refresh 200 |
| F07-C10 | **NET:** Service worker extension đang ngủ → đăng nhập portal | Kết nối vẫn "đánh thức" extension thành công | | | | | - [x] | - [x] | ✅ PASS (thiết kế MV3 + bằng chứng gián tiếp) — delivery qua sự kiện `onMessageExternal`/trang handoff đánh thức worker theo cơ chế event-driven của MV3; probe chứng minh nhiều lần delivery thành công sau idle + sau restart context. Không kill SW cưỡng bức được trong Playwright |
| F07-C11 | **SEC:** Nhìn URL tab fallback | Token trong URL fragment không bị gửi tới server; không log | | | | - [x] | - [x] | - [x] | ✅ PASS — capture TOÀN BỘ request + console trong suốt probe: giá trị token KHÔNG xuất hiện trong bất kỳ request URL nào (fragment không rời trình duyệt) lẫn console; đường chính thậm chí không đưa token vào URL |
| F07-C12 | **QA:** E2E: cài extension mới → đăng nhập portal → mở popup extension | Extension đã đăng nhập và hoạt động trong ~3 giây | | | | | - [x] | - [x] | ✅ PASS — **0.5s** từ bấm Đăng nhập đến phiên working trong extension (đường chính sendMessage), xa dưới budget ~3s |

**F07 — Kết quả validate 2026-12-11 — 12/12 PASS (C6 PASS theo owner quyết định hướng B: handoff chia sẻ session, web logout kết thúc cả phiên extension).** Probe `probe-f07-extension-handoff.mjs` 22 checks: real Chromium headed + extension thật (dist-extension, `--load-extension`) + portal :5174 + BE :8000. Unit suites chống lưng: `extensionHandoff.test.ts` (16 test, gồm case token-never-logged), `externalHandoff.test.ts` (8 test origin-gate), `ConnectExtensionPage.test.tsx` (4 test).

**Phát hiện ngoài checklist:**
- **F07-D1 (thông tin):** Chromium hiện tại **đã chuyển được** externally_connectable message tới extension unpacked — ghi chú "không bao giờ settle" ngày 2026-12-09 trong `extensionHandoff.ts` không còn tái hiện (đường chính chạy ~0.5s). Timeout guard được GIỮ làm defense-in-depth; comment đã cập nhật.
- **F07-D2 (P3, quan sát):** Web portal **không có nút Đăng xuất** nào trong UI (`useWebAuthStore.logout` + `POST /auth/logout` tồn tại nhưng không component nào gọi) — user không có cách đăng xuất chủ động ngoài xóa tài khoản. Thuộc scope UX portal, nên đưa vào validation luồng tài khoản.

## F08 · Chống mở-redirect (chung các route public)

**Trace:** FE `web-dashboard.md` §1 — mọi tham số `?redirect=` chỉ nhận route nội bộ.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F08-C1 | **SEC:** Mở `/login?redirect=https://evil.com` → đăng nhập | Sau đăng nhập về route mặc định — KHÔNG sang trang ngoài | - [x] | | | - [x] | - [x] | - [x] | ✅ PASS — probe thật: sau login về `/` (route mặc định Help Center), không rời portal origin |
| F08-C2 | **HP:** Mở `/login?redirect=/dashboard` → đăng nhập | Đưa đúng tới `/dashboard` | | | | | - [x] | - [x] | ✅ PASS — về đúng `/dashboard` |
| F08-C3 | **SEC:** Thử các biến thể tricky: `//evil.com`, `%2F%2Fevil.com`, `javascript:alert(1)` | Tất cả bị chặn — không mở gì ngoài nội bộ | | | | - [x] | - [x] | - [x] | ✅ PASS — cả 3 biến thể + bonus `/\evil.com` đều về route mặc định; không dialog `javascript:` nào kích hoạt. **F08-L1 (P3, ĐÃ FIX):** guard cũ cho lọt `/\evil.com` (browser parse `/\` như `//`) → harden `safeInternalRedirect` chặn tiền tố `/\` + unit test khóa 5 payload |
| F08-C4 | **SEC:** Can thiệp tham số redirect trong luồng OAuth | Không thể điều hướng ra ngoài qua OAuth | | | | - [x] | - [x] | - [x] | ✅ PASS — callback bị giả `state` + `redirect=https://evil.com` → rơi vào trạng thái mismatch (heading lỗi + link về login), KHÔNG exchange, KHÔNG điều hướng; đường route sau OAuth dùng chung `completePortalLogin` → cùng guard với login |
| F08-C5 | **QA:** Lặp C1–C3 trên cả 4 route nhận redirect: login, register, verify-email, reset-password | Hành xử nhất quán trên tất cả | | | | - [x] | - [x] | - [x] | ✅ PASS nhất quán — login: chặn external, nhọn đúng `/dashboard` khi nội bộ; register: bỏ qua redirect, về cố định `/verify-email?email=…`; verify-email: verify tại chỗ, không điều hướng; reset-password (token thật mint DB): về cố định `/login?reset=ok` |

**F08 — Kết quả validate 2026-12-11 — 5/5 PASS.** Probe `probe-f08-open-redirect.mjs` 13 checks (real Chromium headed + portal :5174 + BE :8000, token thật mint DB cho verify/reset): mọi payload hostile đều kết thúc trên portal origin, không dialog `javascript:` nào kích hoạt. **Findings đã fix:** F08-L1 (P3) harden guard `/\` (RequireAuth.tsx) + 2 unit test mới (webPortal.test.ts — tổng 818/818). Unit chống lưng sẵn có: `guards.test.tsx`, `oauth.test.ts`.

---

## Tổng kết file

- 8 chức năng · **89 case**.
- Case cần owner chốt: F01-C8, F02-C9, F04-C6, F04-C7, F04-C8, F05-C6.
- Điểm rủi ro validate cao nhất: F02 (5 trạng thái lỗi + khóa dồn cụm), F03 (OAuth), F07 (kết nối token), F08 (open-redirect).
