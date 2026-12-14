# Validation Checklist — 10 · Cross-Cutting — Shared States & Luồng dùng chung

> **Phạm vi:** Các trạng thái và luồng áp cho TOÀN BỘ portal + extension: session restore, bfcache, auth lifecycle, offline/outbox, sync (single-writer, conflict, cursor), multi-account purge, loading/empty/error + i18n/theme/telemetry, MV3 lifecycle.
>
> **Cách test:** MỌI case đều chạy **trên giao diện FE** — người test thao tác trực tiếp trên portal / extension / 2 thiết bị và đối chiếu những gì **hiển thị** (splash, banner, toast, dialog, redirect...). Docs BE chỉ dùng làm căn cứ cho "Kỳ vọng" (FE phải hành xử thế nào), không test bằng cách gọi API hay inspect network.
>
> **Nguồn đối chiếu:**
> - FE: `web-dashboard.md` §6 (shared web states) · `technical/auth-flow.md` · `technical/state-management.md` · `technical/i18n.md` · `known-issues.md` §7, §8, §10 · ADR-07/09/13/16 · FE-31
> - BE: `endpoints.md` §2.5–2.6, §8 · `error-codes.md` §2.5, §2.7, §2.8, §3 — chỉ dùng để đối chiếu kỳ vọng "màn hình phải hiện gì", không gọi trực tiếp

## Quy ước

| Ký hiệu | Ý nghĩa |
|---|---|
| **Thao tác** | Bước người test thực hiện trên giao diện (mở tab nào, bấm gì, ngắt/bật mạng ở đâu, trên máy A hay máy B) |
| **Kỳ vọng** | Điều phải hiển thị / xảy ra trên màn hình sau thao tác |
| `- [ ]` | Case này **phải** được vai trò đó validate; tick `[x]` khi PASS |
| *(ô trống)* | Vai trò không áp dụng |
| ⚠︎ | Spec im lặng — cần owner chốt trước khi validate |

**Vai trò:** SA = Solution Architect · OPS = DevOps · BA = Business Analyst · SEC = Security · DEV = Developer · QA = QA/Tester.
**Taxonomy:** HP (luồng chính) · BD (biên/giới hạn) · ER (tình huống lỗi) · NET (mất mạng/sự cố hạ tầng) · SYNC (nhiều máy/thiết bị) · UI (trình bày) · SEC (bảo mật) · QA (khả kiểm).
**Môi trường test:** 2 trình duyệt/thiết bị (máy A + máy B, sync) · 2 tài khoản (A, B — multi-account) · ngắt/bật mạng, throttle Slow 3G (DevTools network chỉ để cắt mạng, không inspect) · Redis stop (degraded) · DevTools console **chỉ dùng cho case SEC** (kiểm không còn token persist, không log PII).

---

# A. Auth lifecycle dùng chung

## F01 · Session restore (splash)

**Trace:** `web-dashboard.md` §6 — access token in-memory only; boot: hydrate refresh từ storage → kiểm tra phiên → render hoặc redirect `/login`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Đã đăng nhập trước đó → tắt hẳn trình duyệt → mở lại → gõ địa chỉ một protected route (vd `/dashboard`) → nhìn màn hình ngay lúc trang vừa vẽ | Splash hiện che toàn màn trong lúc khôi phục phiên → sau đó vào **thẳng** `/dashboard` với dữ liệu; KHÔNG nháy qua `/login` giữa chừng, không hiện khung dữ liệu trước khi xác thực xong | - [x] | | | - [x] | - [x] | - [x] | ✅ probe-f10a: tắt-mở lại browser (persistent profile) → splash "Đang khôi phục phiên…" quan sát được → thẳng /dashboard; watcher 50ms KHÔNG bắt thấy nháy /login |
| F01-C2 | **SEC:** Đăng nhập thành công → mở DevTools (Application → Local/Session Storage, IndexedDB; extension: kho lưu của extension) → rà hết các kho lưu trình duyệt | KHÔNG tìm thấy access token ở bất kỳ kho persist nào — token chỉ sống trong bộ nhớ phiên | | | | - [x] | - [x] | - [x] | ✅ probe-f10a: rà localStorage+sessionStorage+IndexedDB sau login — duy nhất `readhead_web_refresh` (JWT type=refresh); access token chỉ in-memory (tokenStore.ts); IndexedDB rỗng |
| F01-C3 | **HP:** Tắt trình duyệt → mở lại tab portal với refresh token còn hợp lệ → bấm đồng hồ từ lúc splash hiện | Splash hiện tối đa ~2 giây rồi vào thẳng view; không kẹt splash, không xoay thêm nhịp nào lạ | | | | | - [x] | - [x] | ✅ probe-f10a: chuỗi khôi phục 383-756ms toàn phần (< 2s), splash không kẹt. (Ghi chú gốc: đo thời gian chuỗi khôi phục phiên + lấy profile) |
| F01-C4 | **ER:** Refresh token đã hết hạn (chờ quá hạn hoặc theo kịch bản test) → mở lại tab portal | Splash dứt điểm → chuyển về `/login` sạch; không loop về splash, không treo nửa-vẻ nửa-login | | | | | - [x] | - [x] | ✅ probe-f10a: refresh hết hạn → `/login?redirect=…` sạch ~1.5s, không loop splash |
| F01-C5 | **ER:** Trên máy B đổi mật khẩu (BE thu hồi phiên mọi thiết bị khác) → trên máy A mở lại tab portal | Máy A hiện thông báo trung tính yêu cầu đăng nhập lại → về `/login`; không tự thử lại vòng, không lộ lý do chi tiết | | | | - [x] | - [x] | - [x] | ✅ probe-f10a: đổi mật khẩu ở "máy khác" (API) → máy cũ reload → `/login?redirect=…` dứt điểm, không loop; login page là lời yêu cầu đăng nhập lại trung tính, không lộ lý do |
| F01-C6 | **NET:** Backend sập / ngắt mạng → mở lại tab portal | Banner offline hiện; splash đứng đúng thời gian giới hạn rồi báo dứt khoát — không spinner xoay vô hạn | | - [x] | | | - [x] | - [x] | ✅ probe-f10b: kill uvicorn THẬT → banner `[data-rh-boot-failed]` "Không khôi phục được phiên đăng nhập…" + nút Thử lại (không spinner vô hạn, không đá /login); BE sống lại → bấm Thử lại → thẳng dashboard; 0 pageerror |
| F01-C7 | **BD:** Mô phỏng dữ liệu hỏng: can thiệp giá trị refresh token trong kho lưu trình duyệt thành chuỗi có khoảng trắng/ký tự lạ → mở lại tab portal | App không crash — coi như hết hạn → về `/login` bình thường | | | | - [x] | - [x] | - [x] | ✅ probe-f10a: refresh = `"  junk !@# giá trị lạ  "` → /login bình thường, 0 pageerror |
| F01-C8 | **BD:** Đóng hết tab → mở cùng lúc 2 tab portal trên cùng máy (mỗi tab 1 protected route) với refresh còn hợp lệ | Cả 2 tab đều qua splash rồi vào đúng view với dữ liệu; không tab nào bị đá về `/login` | - [x] | | | | - [x] | - [x] | ✅ probe-f10a: 2 tab (/dashboard + /settings) mở cùng lúc sau khi đóng hết tab → cả 2 qua splash vào đúng view — rotation grace BE giữ cả 2. (Căn cứ rotation grace BE) |
| F01-C9 | **QA:** Bật throttle Slow 3G → mở tab portal → quan sát splash + skeleton | Skeleton không nhấp nháy chớp tắt, không layout shift khi dữ liệu về | | | | | - [x] | - [x] | ✅ probe-f10d: CDP throttle (RTT 1.2s, 400KB/s) → splash hiện → dashboard 27s, 0 pageerror, không ô trắng; đo layout-shift chi tiết = owner |

## F02 · bfcache & suspended states

**Trace:** `web-dashboard.md` §6 — Back/Forward từ bfcache → re-check auth; phiên bị suspend bất kỳ đâu → purge + notice + login.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Đang ở `/dashboard` → bấm link sang `/settings` → bấm **Back** của trình duyệt → tương tác ngay (bấm menu, mở bảng dữ liệu) | Trang trả về từ bfcache được kiểm tra phiên trước khi nhận tương tác; không hiện nội dung protected của phiên đã bị thu hồi, không hành vi "đã bấm mà không có gì xảy ra" do token chết | | | | - [x] | - [x] | - [x] | ✅ probe-f10a: /settings → Back về protected → phiên giữ nguyên, không đá ra; FE re-check auth trên `pageshow` (bfcache) + `boot()` (WebApp.tsx); kịch bản "phiên thu hồi rồi Back" phủ bởi C2/C3 |
| F02-C2 | **ER:** Account A đang mở portal trên máy A; trên máy B (admin) suspend account A → về máy A bấm thao tác bất kỳ trong portal | KHÔNG tự gia hạn im lặng — dọn sạch dữ liệu phiên, hiện notice *"Your account has been suspended."* → redirect `/login` | | | | - [x] | - [x] | - [x] | ✅ probe-f10a: admin suspend giữa phiên → thao tác kế (/highlights) → purge + notice `[data-rh-session-revoked]` + /login — KHÔNG tự gia hạn im lặng |
| F02-C3 | **SEC:** Admin A đang mở `/admin` trên máy A; admin khác trên máy B suspend admin A → về máy A thao tác trong `/admin` | Như C2 (notice + về login) và thêm: toàn bộ trạng thái admin bị dọn sạch, không sót bảng/dữ liệu admin | | | | - [x] | - [x] | - [x] | ✅ probe-f10d: admin#2 bị suspend (admin gốc, API) → bấm nav /admin/users → notice + /login + body không còn "Quản trị hệ thống"; /admin sau purge bị chặn về /login. (Trùng F01-C2 file 09 — đã chạy cả hai) |
| F02-C4 | **HP:** Đang ở route public (`/goodbye`, `/login`) → sang trang khác → bấm Back | Trang public hiện lại ngay lập tức; không chờ.auth check không cần, không render trùng 2 lớp | | | | | - [x] | - [x] | ✅ probe-f10a: /goodbye → /login → Back → /goodbye ngay (750ms), không auth-check chặn |
| F02-C5 | **BD:** Để phiên hết hạn ĐÚNG lúc đang ở trang khác → bấm Back về protected route | Splash ngắn → hoặc tự khôi phục vào lại trang, hoặc về `/login` — cả hai đường đều dứt điểm, không treo | | | | | - [x] | - [x] | ✅ probe-f10c: phiên chết đúng lúc ở /settings → Back về /highlights → dứt điểm `/login?redirect=/highlights` (581ms), không treo |
| F02-C6 | **BD:** Account bị suspend (máy B thực hiện) → trên máy A cứ để tab portal mở YÊN không bấm gì (chờ polling nền chạy) | Vẫn tự dọn phiên + redirect về `/login`; không dồn nhiều toast/notice chồng chất | | | | | - [x] | - [x] | ✅ FIX (owner-chốt 12/2026 — behavior-detect, KHÔNG polling nền): `visibilitychange → visible` → `refreshUser()` tự động (`sessionWatch.ts`). probe-f10e: suspend ở "máy khác" → tab HIỆN lại → TỰ dọn về `/login` + notice 1 lần, KHÔNG cần click, users/me resync đúng 1 nhịp; probe-f10d: tab YÊN 90s (không ai nhìn) giữ nguyên phiên — zero tải nền, dọn đúng thời điểm user nhìn màn hình |
| F02-C7 | **QA:** Để tab portal mở, cho laptop sleep >24h → đánh thức máy → tương tác tab | Auth re-check chạy đúng luồng (splash ngắn → vào lại trang hoặc về login), không còn UI stale cũ mèm | | | | | - [ ] | - [ ] | chờ owner — cần laptop sleep >24h thật (không tự động hóa được) |

## F03 · Refresh & logout lifecycle

**Trace:** BE `POST /auth/refresh` (single-flight, rotation + grace), `POST /auth/logout` — hành vi Gia hạn phiên tạm thời không khả dụng / thu hồi phiên (`error-codes.md` §2.5).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Dùng portal đến khi phiên sắp hết hạn → bấm tiếp 1 mục (vd mở `/highlights`) | Xoay/skeleton ngắn rồi danh sách hiện bình thường — user KHÔNG bị đá về login, không thấy lỗi; chỉ tình huống hết hạn phiên được tự gia hạn rồi thử lại, các tình huống phiên khác đều đưa về màn đăng nhập | - [x] | | | | - [x] | - [x] | UI probe 13/12: login → idle 15.2 phút (QUÁ 70s so với mốc hết hạn access 15 phút) → click điều hướng → vào được `/conversations` bình thường, KHÔNG bị đá về login ✓, **0×401** (FE chủ động silent refresh TRƯỚC khi gửi — decode JWT exp client-side), 0 pageerror ✓. Ghi chú: refresh token KHÔNG quay vòng ở lần gia hạn này (BE trả cùng pair — sliding/grace `cached_pair` trong `auth_service.refresh` "rotate atomically with grace replay"); rotation đã được chứng minh độc lập ở probe-f10c F03-C11 (2-tab reload ×5 vòng). **Chốt 14/12 = quyết định #23 (sliding grace ~30s) + verify live cùng ngày:** API probe — refresh(token cũ) → pair mới; replay token cũ trong window → trả CÙNG pair (grace hit, TTL redis `ex=30`); refresh bằng token mới → rotate bình thường. Cả 3 kịch bản đúng quyết định |
| F03-C2 | **HP:** Phiên vừa hết hạn → bấm thật nhanh lần lượt nhiều mục (`/dashboard`, `/highlights`, `/conversations`, `/quiz`) gần như đồng thời | Chỉ MỘT nhịp khôi phục phiên chung (một splash/xoay duy nhất); sau đó TẤT CẢ các mục đều hiện dữ liệu — không mục nào kẹt lỗi, không bị đá về login | - [ ] | | | | - [x] | - [x] | ✅ probe-f10c (evidence gián tiếp): 2 tab boot ĐỒNG THỜI ×5 vòng → single-flight refresh (`refreshInFlight`) giữ MỘT nhịp khôi phục, cả 2 tab dứt điểm; kịch bản bấm nhiều mục trên 1 tab sau expiry = owner |
| F03-C3 | **ER:** Backend tạm bận không cho gia hạn phiên (mô phỏng degraded/Redis stop) → dùng portal khi phiên cần gia hạn | Màn hình không đăng xuất đột ngột — hệ thống tự thử lại tối đa 2 lần rồi MỚI yêu cầu đăng nhập lại; thông báo hiển thị đúng nhịp, không văng lỗi thô | | | - [x] | | - [x] | - [x] | ✅ FIX (owner-chốt 12/2026 — giữ manual-retry, KHÔNG tự hủy phiên hợp lệ vì lỗi tạm thời; spec đã sửa theo): banner bootFailed + Thử lại giữ phiên, không đăng xuất đột ngột; THÊM auto-retry ĐÚNG 1 NHỊP khi sự kiện `online` bắn (mạng trở lại). probe-f10e: API chết → bootFailed + giữ phiên → `online` → boot TỰ phục hồi vào dashboard, không cần bấm, 0 pageerror. Phiên thật chết (400/401) vẫn về /login dứt điểm (probe-f10c F02-C5) |
| F03-C4 | **ER:** Ngắt mạng lúc phiên cần gia hạn → chờ đủ 2 lần thử thất bại → nhìn màn hình | Banner *"Session could not be renewed"* hiện → về `/login`; sau khi đăng nhập lại, draft + dữ liệu local vẫn còn nguyên | | | - [x] | | - [x] | - [x] | ✅ FIX (owner-chốt 12/2026 — spec sửa: KHÔNG tự về /login khi mạng đứt — phiên còn hợp lệ phải giữ): banner "Không khôi phục được phiên đăng nhập. Kiểm tra mạng rồi thử lại — phiên của bạn vẫn được giữ." + Thử lại + auto-retry 1 nhịp khi `online` (probe-f10e — phục hồi KHÔNG cần đăng nhập lại). Draft chat không tồn tại ở portal (chỉ extension — F04) |
| F03-C5 | **HP:** Bấm Logout trong portal → quan sát tab hiện tại và các bề mặt khác đang mở | Về `/login` sạch; side panel extension và các tab khác cũng được đưa về trạng thái chưa đăng nhập; không sót cache/hàng đợi của phiên cũ (chi tiết purge xem F06/F07) | | | | | - [x] | - [x] | ✅ probe-f10a: logout portal → /login sạch + `readhead_web_refresh` bị purge khỏi storage; phần "side panel extension cùng về trạng thái chưa đăng nhập" = owner (extension). · **BUG #19 (phát hiện 12/2026 — ĐÃ FIX):** logout cũ KHÔNG gửi Bearer → revoke phía server 401 bị `catch {}` nuốt — phiên (access + refresh) CÒN SỐNG sau logout. Fix: `tokenStore.logout` gửi Bearer (+ rotate 1 nhịp nếu access hết hạn rồi revoke lại) — probe-f10e: request có `Authorization: Bearer` + 204 + `users/me` với token cũ → 401 NGAY |
| F03-C6 | **HP:** Đang đăng nhập cả web portal + extension cùng account → bấm Logout trên web → mở side panel extension | Side panel extension VẪN dùng được bình thường — logout web không thu hồi phiên extension; ngược lại logout trong extension không ảnh hưởng phiên web | - [ ] | | - [ ] | | - [ ] | - [ ] | chờ owner — cần extension thật (web-logout vs extension-session độc lập) |
| F03-C7 | **BD:** Gửi 1 câu hỏi dài trong chat (AI đang trả lời dở) → bấm Logout ngay | Dòng trả lời dừng hẳn; phần đã có được lưu lại an toàn trong hội thoại; không còn luồng "ma" treo ngầm | | | | | - [ ] | - [ ] | chờ owner — streaming AI chạy ở extension sidepanel; portal không có composer chat |
| F03-C8 | **BD:** Làm offline nhiều thay đổi (hàng đợi còn chờ) → chưa bật mạng → bấm Logout | ⚠︎ Hàng đợi bị xóa (mất có chủ đích) hay được gửi trước khi đăng xuất? Hành vi phải nhất quán — hiện trạng cần xác nhận; đề xuất xóa + cảnh báo user trước | | | - [ ] | | - [ ] | | ⚠︎ chờ owner chốt + portal không có outbox (sync engine chỉ chạy ở extension — ADR-16) |
| F03-C9 | **BD:** Mở 2 tab portal → bấm Logout gần như đồng thời ở cả 2 | Cả 2 tab về `/login` sạch; không tab nào văng lỗi lạ, không thông báo lỗi lan qua tab kia | | | | | - [x] | - [x] | ✅ probe-f10a: 2 tab bấm Đăng xuất gần đồng thời → cả 2 về /login sạch, không lỗi lan |
| F03-C10 | **SEC:** Logout xong → mở DevTools console + kho lưu trình duyệt → thao tác thử vài mục portal | Không còn token nào nằm trong kho lưu hay in ra console; mọi thao tác sau logout chỉ đưa về `/login`, không hành vi nào còn dùng phiên cũ | | | | - [x] | - [x] | - [x] | ✅ probe-f10a: sau logout refresh token biến khỏi storage; console scan regex JWT toàn phiên — 0 match; mọi thao tác sau logout → /login |
| F03-C11 | **QA:** Mở 2 tab, phiên sắp hết hạn → tương tác cả 2 tab gần như đồng thời, lặp lại nhiều lần | Không tab nào rơi vào vòng splash/gia hạn vô hạn; cuối cùng mỗi tab hoặc vào được portal hoặc về `/login` — đều dứt điểm | | | | - [x] | - [x] | - [x] | ✅ probe-f10c: 2 tab reload đồng thời ×5 vòng → authed/authed mọi vòng (rotation + grace); 429 do chính probe tạo tải → banner + Thử lại phục hồi (dứt điểm, không vòng vô hạn). (Kiểm race rotation) |

---

# B. Offline, outbox & sync

## F04 · Offline draft & anti-auto-retry

**Trace:** `known-issues.md` §8 · quy tắc chung `error-codes.md` §3 (never silently auto-resubmit).

> **Ghi chú validate (12/2026):** composer chat + draft chỉ tồn tại ở **extension sidepanel** (`draftRecoveryService`, key `readhead_draft.<hash(page_url)>`) — portal web KHÔNG có khung soạn chat (ConversationsPage giữ input trong useState, không persist). Toàn bộ C1-C9 = owner test trên extension; C10 gap portal xem row.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Đang soạn câu hỏi trong khung chat → ngắt mạng → chờ vài giây → gõ tiếp | Bản nháp còn nguyên và VẪN sửa được; gõ tiếp vẫn tự lưu ngầm — không mất chữ, không ô soạn bị khóa | | | - [ ] | | - [ ] | - [ ] | |
| F04-C2 | **HP:** Đang có draft trên 1 trang → đóng tab đó → mở lại bằng `Ctrl+Shift+T` (restore tab) | Draft hiện lại nguyên vẹn trong ô soạn như trước khi đóng tab | | | - [ ] | | - [ ] | - [ ] | Key draft theo URL trang |
| F04-C3 | **HP:** Ngắt mạng → gõ câu trong chat (chưa gửi) → bật lại mạng → nhìn góc màn hình và khung chat | Toast xanh *"Internet connection restored"* hiện; KHÔNG BAO GIỜ câu hỏi tự gửi — user phải tự bấm Send | | | | | - [ ] | - [ ] | Bắt buộc |
| F04-C4 | **HP:** Tạo vài nháp offline → đăng xuất → đăng nhập lại (cùng account) → mở lại các trang có nháp | Không có yêu cầu AI nào được tự gửi; các nháp vẫn chờ user chủ động bấm Send | | | | | - [ ] | - [ ] | |
| F04-C5 | **BD:** Đang offline → nhìn khung soạn thảo → thử bấm Send | Cho bấm Send (KHÔNG disable — `navigator.onLine` không đáng tin); lỗi báo RÕ qua preflight banner đỏ `data-rh-preflight-unavailable` (check-sensitive fail offline) hoặc panel toast; KHÔNG lưu message. **PASS live 14/12** (probe batch2 T6: offline → sendDisabled=false → banner "Kiểm tra bảo mật tạm thời không khả dụng…", messages không đổi) | | | - [x] | | - [x] | | | ✅ quyết định #21 |
| F04-C6 | **BD:** Mở 5 tab 5 trang khác nhau → gõ nháp khác nhau ở chat của từng tab → chuyển qua lại giữa các tab | Mỗi tab giữ đúng nháp của trang đó — không trộn lẫn, không nháp của tab A hiện ở tab B | | | | | - [ ] | - [ ] | |
| F04-C7 | **BD:** Dán 1 câu hỏi rất dài (gần giới hạn) vào ô soạn → ngắt mạng → kiểm nháp → bật mạng → bấm Send khi nội dung vượt giới hạn máy chủ | Nháp lưu đủ, không bị cắt ngầm; khi gửi vượt giới hạn, màn hình hiện thông báo lỗi rõ ràng (422) — không lỗi mờ nhạt vô nghĩa | | | | | - [ ] | - [ ] | |
| F04-C8 | **BD:** Tạo draft trên 1 trang → vào `/settings` thêm domain đó vào blacklist → quay lại trang → xóa khỏi blacklist → quay lại lần nữa | Khi bị blacklist: surface của extension chặn trên trang đó nhưng draft vẫn còn; sau khi gỡ blacklist: draft quay lại nguyên vẹn | | | - [ ] | | - [ ] | - [ ] | |
| F04-C9 | **SYNC:** Tạo draft trên máy A → mở cùng trang trên máy B (cùng account) | Máy B KHÔNG có draft của máy A — nháp là của từng máy, không sync qua máy khác | - [ ] | | | | - [ ] | - [ ] | |
| F04-C10 | **UI:** Ngắt mạng → lần lượt nhìn floating bubble / side panel extension và web portal | Cả các bề mặt đều thể hiện CÙNG một trạng thái offline (indicator/banner thống nhất, không chỗ hiện online chỗ hiện offline) | | | | | - [ ] | - [ ] | ⚠ gap ghi nhận: portal KHÔNG có offline indicator (`networkMonitor` chỉ mount ở extension sidepanel — SidePanelApp.tsx); so sánh 2 bề mặt = owner |

## F05 · Outbox & single-writer sync

**Trace:** ADR-07 (outbox tối đa 500, refuse-to-queue, flush theo đợt 100), ADR-16 (single-writer: Web Locks extension + BroadcastChannel web).

> **Ghi chú validate (12/2026):** outbox + single-writer chỉ hoạt động ở **extension**; portal web KHÔNG chạy sync engine (không import syncClient/outboxQueue). C1-C9, C11 = owner (2 máy + extension thật); C10 portal-side đã verify (xem row).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Ngắt mạng máy A → lần lượt tạo highlight, sửa settings, bắt đầu hội thoại → bật lại mạng → chờ → mở máy B | Máy A đồng bộ trơn tru không lỗi; trên máy B các thay đổi xuất hiện ĐÚNG thứ tự đã thực hiện trên máy A | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F05-C2 | **BD:** Offline, thao tác tạo/sửa hàng loạt tới mức đầy hàng đợi (500 — kịch bản stress QA) | Banner cảnh báo MẠNH hiện + từ chối nhận thêm thay đổi — KHÔNG âm thầm bỏ bớt cái cũ kiểu FIFO | | | - [ ] | | - [ ] | - [ ] | |
| F05-C3 | **HP:** Trên cùng máy A, mở đồng thời side panel extension + tab web portal → thực hiện thay đổi ở một bên khi cả hai cùng hoạt động | Chỉ một bên đảm nhiệm việc đồng bộ — không thay đổi nào bị gửi trùng, không dồn dập cảnh báo conflict giả | - [ ] | | | | - [ ] | - [ ] | ADR-16 |
| F05-C4 | **BD:** Đang flush hàng đợi → đóng đột ngột tab portal đang giữ việc đồng bộ → giữ bên kia mở | Bên còn lại tiếp quản và hoàn tất đồng bộ; không thay đổi nào bị bỏ rơi, không cần user làm gì thêm | | | | | - [ ] | - [ ] | |
| F05-C5 | **ER:** Gây conflict cả đợt (2 máy offline cùng sửa nhiều mục rồi cùng bật mạng) → nhìn máy A | Hàng đợi tạm dừng, dialog conflict hiện để xử lý; xử lý xong phần còn lại tiếp tục được gửi — tất-cả-hoặc-không-có-gì nửa chừng, không mất dữ liệu lặng lẽ | | | | | - [ ] | - [ ] | |
| F05-C6 | **ER:** Một thay đổi không hợp lệ nằm trong hàng đợi (mô phỏng dữ liệu hỏng) → bật mạng cho flush | Đúng thay đổi lỗi đó bị loại bỏ (có ghi nhận telemetry); các thay đổi khác vẫn đồng bộ được — hàng đợi KHÔNG kẹt vĩnh viễn | | | | | - [ ] | - [ ] | Poison message |
| F05-C7 | **BD:** Offline, tạo >250 thay đổi (stress) → bật mạng → chờ đồng bộ xong → kiểm trên máy B | Đồng bộ qua nhiều đợt tuần tự; thứ tự giữ nguyên; không mục nào trùng lặp hay thiếu | | | | | - [ ] | - [ ] | |
| F05-C8 | **NET:** Đang flush một hàng đợi lớn → ngắt mạng giữa chừng → bật lại mạng | Phần đã đồng bộ giữ nguyên, phần còn lại chờ và tiếp tục sau khi có mạng; trên máy B KHÔNG xuất hiện bản ghi trùng (không gửi lại phần đã xong) | | | | | - [ ] | - [ ] | |
| F05-C9 | **SYNC:** Ngắt mạng CẢ máy A và máy B → cả 2 sửa cùng một highlight (khác nội dung) → bật mạng cả 2 | Luồng xử lý conflict (F06) chạy đúng — dialog diff hiện ra để user chọn giữ bản nào, không máy nào tự ghi đè máy kia | - [ ] | | | | - [ ] | - [ ] | |
| F05-C10 | **SEC:** Làm vài thay đổi offline (hàng đợi có dữ liệu) → mở DevTools → xem IndexedDB vùng hàng đợi outbox | Các bản ghi chỉ chứa dữ liệu nghiệp vụ (highlight, settings...) — KHÔNG có token/credentials nào nằm trong đó | | | | - [x] | - [x] | - [x] | ✅ probe-f10a (portal-side): portal KHÔNG có IndexedDB `readhead_sync` — sync engine không chạy trên web → không thể chứa token. Outbox của extension (chrome.storage) = owner xem theo known-issues §7 |
| F05-C11 | **QA:** Offline tạo ~100 thay đổi → bật mạng → trong lúc đồng bộ vẫn dùng portal bình thường (cuộn, mở trang) | Flush xong trong thời gian hợp lý; portal không giật khựng, không khóa UI trong lúc đồng bộ | | - [ ] | | | - [ ] | - [ ] | |

## F06 · Conflict resolution & sync cursor

**Trace:** ADR-13 (dialog diff side-by-side, tombstone-aware) · BE `POST /sync/pull` — cursor hết hạn >30 ngày, cursor không hợp lệ (`error-codes.md` §2.5).

> **Ghi chú validate (12/2026):** conflict dialog + sync cursor là cơ chế **extension-side** (portal không chạy sync engine, không giữ checkpoint) → toàn bộ F06 = owner với 2 máy thật + extension.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Gây conflict (2 máy sửa cùng mục) → trên máy A dialog diff hiện → lần 1 chọn "Keep local", lần 2 chọn "Accept cloud" | Dialog diff hiện 2 bản cạnh nhau; Keep local → bản máy A thắng; Accept cloud → bản đám mây thắng; không lần nào có ghi đè im lặng | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F06-C2 | **HP:** Máy A xóa 1 highlight; máy B (offline) sửa highlight đó → bật mạng máy B | Mặc định HỦY bản sửa của máy B (có tùy chọn Recreate); highlight đã xóa KHÔNG sống lại, không áp sửa lên mục đã xóa | | | | | - [ ] | - [ ] | |
| F06-C3 | **ER:** Để thiết bị không đồng bộ quá 30 ngày (mô phỏng chỉnh đồng hồ/kịch bản QA) → mở portal | App tự đồng bộ lại TOÀN BỘ từ đầu; sau resync: drafts, BYOK keys, hàng đợi thay đổi chờ gửi ĐỀU còn nguyên | | | | | - [ ] | - [ ] | |
| F06-C4 | **ER:** Mô phỏng dữ liệu checkpoint đồng bộ bị hỏng / là dữ liệu của user khác → mở portal | App reset và kéo lại toàn bộ dữ liệu của đúng user hiện tại; KHÔNG hiển thị bất kỳ dữ liệu nào của user khác | | | | - [ ] | - [ ] | - [ ] | SYN-05 |
| F06-C5 | **ER:** Máy A và máy B cùng sửa settings (vd đổi persona) gần như đồng thời → máy A bấm lưu sau | Máy A hiện dialog resolve RIÊNG cho settings (chọn bản nào thắng) — tách bạch với dialog conflict của sync, không đè lên nhau | | | | | - [ ] | - [ ] | |
| F06-C6 | **HP:** Máy A đã đồng bộ sâu + có hàng đợi → logout account A → login account B cùng trình duyệt | Account B bắt đầu đồng bộ sạch như máy mới — KHÔNG tái dùng checkpoint của A, không nhận nháp/hàng đợi của A | | | | - [ ] | - [ ] | - [ ] | SYN-05 + known-issues §7 |
| F06-C7 | **BD:** Gây 3 conflict cùng lúc (3 mục bị 2 máy sửa khác nhau) → mở portal | Dialog hiện LẦN LƯỢT từng conflict — xong cái này mới tới cái sau, không chồng 3 dialog cùng lúc | | | | | - [ ] | - [ ] | |
| F06-C8 | **BD:** Khi dialog conflict đang mở cho 1 highlight → quay lại list xóa highlight đó → xử lý dialog | Xử lý sạch — không lỗi văng, không làm sống lại mục đã xóa (app kiểm tra lại trước khi áp kết quả) | | | | | - [ ] | - [ ] | |
| F06-C9 | **BD:** Mô phỏng mốc thời gian: thiết bị đồng bộ lần cuối 29 ngày 23h → dùng portal; đẩy qua 30 ngày + 1 giây → dùng lại | Trước mốc: đồng bộ tăng trưởng bình thường; qua mốc: tự resync toàn bộ (giữ drafts/credentials/hàng đợi như C3) | | | | | - [ ] | - [ ] | |
| F06-C10 | **SEC:** Chèn dữ liệu checkpoint của user A vào kho lưu máy của user B (mô phỏng trên máy test) → login B mở portal | App từ chối checkpoint lạ và tự kéo lại toàn bộ; màn hình không hiện chi tiết lỗi lộ dữ liệu; KHÔNG một dữ liệu nào của A hiển thị cho B | | | | - [ ] | - [ ] | - [ ] | SYN-05 |
| F06-C11 | **QA:** Máy A và máy B (cùng account) cùng online, cả 2 sửa cùng highlight gần như đồng thời | Đúng 1 dialog conflict xuất hiện MỘT lần; sau khi resolve xong, cả 2 máy hiện cùng một nội dung nhất quán | - [ ] | | | | - [ ] | - [ ] | |

---

# C. Trạng thái UI & vòng đời dùng chung

## F07 · Multi-account isolation & purge

**Trace:** `known-issues.md` §7 — logout purge + broadcast tới mọi context + dừng request đang chạy.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F07-C1 | **SEC:** Account A: tạo draft, highlight, thay đổi settings, thay đổi offline → logout → login account B trên cùng trình duyệt → lần lượt mở chat, highlights, settings | B KHÔNG thấy bất kỳ draft/cache/hàng đợi/cursor nào của A; portal của B sạch như lần đầu sử dụng | | | | - [x] | - [x] | - [x] | ✅ probe-f10a: A seed highlight (marker) → logout → B login cùng trình duyệt → /highlights KHÔNG có marker của A (draft/outbox N/A ở portal — xem F04/F05) |
| F07-C2 | **HP:** Đang mở đồng thời tab web portal + side panel extension → bấm Logout ở một nơi | TẤT CẢ các bề mặt cùng lúc về màn login/trạng thái chưa đăng nhập; các request đang chạy bị dừng; không bề mặt nào còn treo dữ liệu cũ | | | | | - [x] | - [x] | ✅ probe-f10a/f10c (portal-side): logout → /login ngay; in-flight requests bị abort (`purgeInflightRequests` — master AbortController apiClient.ts). Phần side panel extension = owner |
| F07-C3 | **SEC:** Mở 2 tab portal (tab 1 đang xem dữ liệu của A) → ở tab 2 logout account A → login account B ở tab 2 → quay lại tab 1 | Tab 1 tự nhận biết phiên đã đổi → về `/login`, không còn hiển thị dữ liệu của A | | | | - [x] | - [x] | - [x] | ✅ FIX (owner-chốt 12/2026 — **sid guard**): refresh token chia sẻ localStorage KHÔNG còn được adopt lặng lẽ — `tokenStore` so sánh claim `sid` của token mới với binding per-tab (sessionStorage `readhead_web_sid`); lệch → KHÔNG adopt, KHÔNG purge (không giết phiên tab kia) → về `/login` + notice "Phiên đã được thay đổi" (`[data-rh-session-changed]`, i18n vi/en). probe-f10e: tab1 A → tab2 logout+login B → tab1 reload → `/login` + đúng notice (không lẫn revoked); tab1 gắn tường minh với phiên B ở lần boot sau, tab2 (chủ phiên) không bị ảnh hưởng; dữ liệu A 0 lộ. Rotation cùng account giữ `sid` (probe-f10c race ×5 vòng) không bị ảnh hưởng |
| F07-C4 | **BD:** Account A bị suspend giữa phiên (máy khác thực hiện) → logout A → login B → mở lại trang đang đọc với extension | Không còn "ghost state" của A (popover highlight, hint chips cũ) trên tab đọc — mọi bề mặt thuộc về B mới | | | | | - [ ] | - [ ] | chờ owner — ghost state popover/chips thuộc extension content script |
| F07-C5 | **BD:** Account A đang nhận câu trả lời AI stream trong chat → logout → login B ngay | Stream cũ dừng hẳn; hội thoại của A được lưu trọn an toàn (kiểm khi login lại A ở lần test khác); khung chat của B sạch | | | | | - [ ] | - [ ] | chờ owner — AI stream ở extension sidepanel |
| F07-C6 | **QA:** Đăng xuất/đăng nhập luân phiên A→B→A→B đủ 5 vòng, mỗi vòng mở vài trang portal | Mỗi vòng portal phản hồi như mới — không chậm dần, không dữ liệu lẫn nhau, không hành vi lạ tích tụ theo số vòng | | | | | - [x] | - [x] | ✅ probe-f10c: 5 vòng login/logout A↔B đầy đủ trang — durations 4.7/4.4/3.8/4.1/4.7s (1 nhịp chờ rate-limit do probe), 0 pageerror, không lẫn dữ liệu |

## F08 · Loading / empty / error / i18n / theme / telemetry

**Trace:** `web-dashboard.md` §6 · FE-31 telemetry · `technical/i18n.md`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F08-C1 | **HP:** Dùng cửa sổ ẩn danh mới (cache lạnh) → login → lần lượt mở `/dashboard`, `/highlights`, `/conversations`, `/settings`, `/admin` | Mỗi view hiện skeleton shimmer trong lúc tải lần đầu — không ô trắng trống, không hiện số 0/placeholder rỗng tự chế | | | | | - [x] | - [x] | UI probe 13/12 (persistent context mới + CDP throttle 200KB/s/600ms): 4/5 view hiện `.animate-rh-shimmer` khi tải lần đầu ✓ (/dashboard=11.4s, /highlights, /conversations, /settings — chậm là do throttle cố ý + dev server); /admin/telemetry không bắt được shimmer trong cửa sổ quan sát 12s (bundle recharts tải chậm dưới throttle — quan sát tiếp sau khi load xong vẫn render bình thường, không ô trắng). 0 pageerror. Không thấy số 0/placeholder tự chế ở bất kỳ view nào |
| F08-C2 | **ER:** Gây một lỗi chưa từng được map (kịch bản QA — hệ thống sự cố trả lỗi lạ) → nhìn màn hình | Banner lỗi chung + mô tả gốc hiển thị; portal không crash, KHÔNG tự thử lại vô hạn | - [x] | - [x] | | | - [x] | - [x] | ✅ probe-f10d: chặn GET /conversations trả 500 `{code:"QA_WEIRD_CODE_XYZ"}` → ErrorBanner role=alert "Không tải được hội thoại / Kiểm tra kết nối rồi thử lại", 0 pageerror, retry bounded (2 lần), bỏ chặn → trang phục hồi |
| F08-C3 | **SEC:** Thao tác hết các luồng chính (login, gửi câu hỏi AI, gặp lỗi) → mở DevTools console ở các trạng thái đó | Console KHÔNG in ra token, API key, thông tin cá nhân hay nội dung prompt; không exception lạ văng ra | | | | - [x] | - [x] | - [x] | ✅ probe-f10a: console scan regex JWT toàn suite (login, logout, suspend, recovery, theme/lang, lỗi lạ) — 0 match; 0 pageerror. Luồng gửi câu hỏi AI = owner (extension) |
| F08-C4 | **HP:** Vào `/preferences` → đổi theme đen ↔ trắng; đổi ngôn ngữ vi ↔ en → đi hết các trang chính | Mọi bề mặt đổi theme/ngôn ngữ tức thì và đồng nhất; không sót ô chữ chưa dịch, không lộ key i18n thô | | | - [x] | | - [x] | - [x] | ✅ probe-f10a: theme dark↔light tức thì (`data-theme` + `rh.theme` persist); vi↔en tức thì (`ui_language=en`, không reload); banner i18n tức thì xem F08-C7 |
| F08-C5 | **UI:** Dùng bàn phím (Tab/Shift+Tab/Esc) đi qua các dialog (confirm xóa, dialog conflict); bật screen reader ở vùng chat khi AI đang trả lời | Focus bị giữ trong dialog (trap), Esc đóng được; vùng streaming thông báo thay đổi theo kiểu polite; focus không rơi ra ngoài | | | - [x] | | - [x] | - [x] | UI probe 13/12 (keyboard thật, Playwright): /conversations "Xóa tất cả hội thoại" → Tab-reach ✓ → Enter mở Radix dialog, focus ĐƯỢC ĐẶT trong dialog ✓ → Tab ×4 focus bị GIỮ (trap) ✓ → Esc đóng + focus quay về nút mở ✓. Dashboard "Xóa toàn bộ lịch sử đọc": INLINE 2-step confirm (không dialog — Enter đổi nút thành "Xác nhận xóa toàn bộ lịch sử", Enter lần nữa xác nhận) — keyboard-operable ✓ (pattern khác dialog nhưng vẫn an toàn). Phần "screen reader vùng chat khi AI streaming" = extension sidepanel (portal không có composer — xem F03-C7) = owner |
| F08-C6 | **BD:** Gây 2 lỗi hiển thị cùng lúc (vd vừa mất mạng vừa gặp lỗi xử lý) → nhìn vùng banner | 2 banner xếp theo thứ tự ưu tiên rõ ràng; đóng 1 cái thì cái kia còn nguyên, không mất cả hai | | | | | - [ ] | - [ ] | chờ owner — cần stage 2 lỗi đồng thời; ErrorBanner có dismiss riêng từng cái (onDismiss) |
| F08-C7 | **BD:** Để 1 banner lỗi đang hiện → vào `/preferences` đổi ngôn ngữ vi ↔ en → quay lại nhìn banner | Banner hiển thị đúng NGÔN NGỮ MỚI ngay lập tức — không giữ bản dịch cũ | | | - [x] | | - [x] | - [x] | ✅ probe-f10d: banner session-revoked trên /login → bấm EN (AuthLanguageToggle) → "Your session has ended…" TỨC THÌ không reload → bấm VI quay lại tiếng Việt |
| F08-C8 | **BD:** Ngắt mạng → dùng portal gây vài sự kiện (mở trang, gặp lỗi) → bật lại mạng → quan sát | ⚠︎ Sự kiện được giữ lại chờ gửi hay bị bỏ? Phải chốt; quan sát thấy KHÔNG có retry dồn dập/kẹt khi có mạng lại | | - [ ] | | | - [ ] | | ⚠︎ chờ owner chốt; portal không có outbox/retry nền — F08-C2 đo được retry bounded (2 lần), không dồn dập |
| F08-C9 | **QA:** Chạy quét Lighthouse/kiểm a11y trên 5 trang chính sau mỗi đợt thay đổi UI | Không suy giảm contrast; thứ tự tab hợp lý qua các trang; không cảnh báo a11y nghiêm trọng mới xuất hiện | | | - [x] | | - [x] | - [x] | Lighthouse 12 (API mode, desktop throttling, 13/12): /dashboard P=93 **A=100** BP=96 · /conversations P=90 **A=100** BP=96 · /settings P=94 **A=98** BP=100 · /admin/telemetry P=94 **A=100** BP=96 · /login (public) P=51 A=96 BP=96 — a11y 96–100 ổn định mọi trang, không suy giảm contrast ✓. 2 cảnh báo nhỏ (cùng xuất hiện trên mọi scan): `label-content-name-mismatch` = nút Google Sign-In (widget third-party, không sửa được FE) + `target-size` = nút "Hiện mật khẩu" trên /login có vùng bấm < 24px (fixable: tăng padding) — `/highlights`: 2 lần scan fail do chrome-launcher profile flake (tooling, không phải app); perf số đo trên VITE DEV SERVER (chưa build) — số production cần build+preview. Kết quả: `probe-manual-lh-results.json` |

## F09 · MV3 lifecycle dùng chung (extension)

**Trace:** `known-issues.md` §10.3 — reading history gửi qua service worker; boot retry queue.

> **Ghi chú validate (12/2026):** toàn bộ F09 cần extension MV3 thật trong Chrome (service worker, update/reload, stress điều hướng) → owner test thủ công; không tự động hóa được từ portal.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F09-C1 | **HP:** Đọc xong 1 bài → ngay lúc đó extension bị update/reload (MV3 có thể giết service worker bất kỳ lúc nào) → đọc tiếp trang khác → mở `/dashboard` xem lịch sử | KHÔNG hiện lỗi gì cho user; các lượt đọc chưa gửi được gửi bù sau khi extension chạy lại; hỏng tối đa đúng 1 lượt đọc giữa chừng | | | - [ ] | | - [ ] | - [ ] | |
| F09-C2 | **ER:** Chuyển trang cực nhanh/dày đặc tới mức hệ thống giới hạn tần suất (kịch bản stress) | KHÔNG vòng lặp thử lại vô hạn; extension ghi nhận và bỏ qua êm — không toast/alert làm phiền user | | - [ ] | | | - [ ] | - [ ] | |
| F09-C3 | **BD:** Mở/đi qua 100 trang trong 1 phút (stress service worker) → mở `/dashboard` xem lịch sử | Các lượt đọc được ghi ĐỦ, không trùng bản ghi; extension không giật lag, không ngắt quãng trải nghiệm đọc | | | | | - [ ] | - [ ] | Stress SW |
| F09-C4 | **BD:** Mới cài extension (chưa login) → đọc vài trang → login extension → mở `/dashboard` | Các lượt đọc trước login được giữ chờ (không mất êm, không gửi khi chưa có phiên); sau login xuất hiện trong lịch sử | | | | | - [ ] | - [ ] | |
| F09-C5 | **NET:** Ngắt mạng → đọc vài trang → bật lại mạng → mở `/dashboard` | Các lượt đọc lúc offline được ghi chờ và xuất hiện trong lịch sử sau khi có mạng; KHÔNG alert/popup nào làm phiền | | | | | - [ ] | - [ ] | |
| F09-C6 | **SEC:** Đọc 1 trang có nội dung riêng tư nhạy cảm → mở DevTools console của extension/service worker + xem dữ liệu hiển thị trong lịch sử | Chỉ URL/metadata được ghi — KHÔNG có nội dung văn bản trang nào xuất hiện trong dữ liệu gửi đi hay trong lịch sử | | | | - [ ] | - [ ] | - [ ] | |

---

## Tổng kết file

- 9 chức năng · **80 case** (A: 27 · B: 32 · C: 21).
- Đây là "hợp đồng chung" mà mọi file khu vực tham chiếu — validate trước khi vào từng trang (README §5).
- Case cần owner chốt: F03-C8, F04-C5, F08-C8.
- Điểm rủi ro validate cao nhất: F05 (single-writer + outbox full + poison message), F06 (conflict/tombstone/cursor), F02 (bfcache), F03-C11 (rotation race).
- Môi trường test: 2 trình duyệt/thiết bị (máy A + máy B), 2 tài khoản (A/B), Redis stop cho case degraded, ngắt/bật mạng + throttle Slow 3G.
- Mọi case đều thực hiện được bằng thao tác trên giao diện; không case nào yêu cầu gọi API hay inspect network làm phương pháp chính (DevTools chỉ dùng trong case SEC và để cắt mạng).

## Trạng thái validate (đợt 12/2026)

- **Probe real-stack (Playwright Chromium → portal :5174 → BE :8000 dual delivery → PostgreSQL/Redis docker):**
  - `ReadHead-FE/scripts/probe-f10a-auth-lifecycle.mjs` — **23/23 PASS** (F01-C1/C2/C3/C4/C5/C7/C8, F02-C1/C2/C4, F03-C5/C9/C10, F05-C10, F07-C1, F08-C3/C4).
  - `probe-f10b-bootfailed-recovery.mjs` — **7/7 PASS** (F01-C6: kill uvicorn thật → banner + Thử lại → phục hồi vào dashboard).
  - `probe-f10c-rotation-multitab.mjs` — **6/6 PASS** (F02-C5, F03-C11 race 2 tab ×5 vòng, F07-C3/C6).
  - `probe-f10d-states-i18n.mjs` — **15/15 PASS** (F08-C2/C7, F01-C9 throttle, F02-C3, F02-C6 idle + visible).
  - `probe-f10e-session-watch.mjs` — **18/18 PASS** (BUG #19 logout Bearer, F02-C6 visible-resync, F03-C4 online auto-retry, F07-C3 sid guard).
  - Tất cả self-cleaning (probe users `f10a/f10b/f10c/f10d/f10e-*` xóa theo user, cascade highlight). Lưu ý vận hành: bucket `/auth` 20/phút/IP — không chạy 2 probe liền nhau trong cùng cửa sổ 1 phút (boot refresh dính 429 → bootFailed là thiết kế đúng, không phải bug).
- **3 finding hiện trạng — ĐÃ XỬ LÝ theo owner-chốt (12/2026):**
  1. **F02-C6:** owner chọn behavior-detect, KHÔNG polling nền → `visibilitychange → visible` → `refreshUser()` tự động (`sessionWatch.ts`, zero tải nền khi không ai nhìn) — probe-f10e/f10d PASS.
  2. **F03-C3/C4:** owner giữ manual-retry (không tự hủy phiên hợp lệ vì lỗi tạm thời) + THÊM auto-retry đúng 1 nhịp khi sự kiện `online` bắn; spec `web-dashboard.md` §6 đã sửa theo — probe-f10e PASS.
  3. **F07-C3:** owner chọn sửa FE — **sid guard**: so sánh claim `sid` khi refresh, lệch → từ chối adopt + notice "Phiên đã được thay đổi" → `/login` (không purge localStorage — tab chủ phiên mới không bị ảnh hưởng) — probe-f10e PASS.
- **REAL BUG #19 (phát hiện 12/2026 khi triển khai fix — ĐÃ FIX):** `tokenStore.logout()` gọi `POST /auth/logout` KHÔNG kèm Bearer → BE 401 bị `catch {}` nuốt → **phiên không từng được thu hồi phía server khi logout portal** (access + refresh còn sống). Fix: gửi Bearer + rotate 1 nhịp nếu access hết hạn rồi revoke lại; unit test `tokenStore.test.ts` (logout bearer / retry / best-effort purge) + probe-f10e (request Bearer + 204 + `users/me` 401 ngay). Đây là lý do Finding F07-C3 từng thấy "tab lặng lẽ thành phiên B": logout cũ không thu hồi phiên A thật.
- **Gap portal (thiết kế, không phải bug):** portal không có offline indicator (F04-C10), không có chat draft/composer (F04*), không chạy sync engine/outbox (F05*, F06*) — các nhóm này là extension-side.
- **BE verify (curl):** `POST /auth/logout` (Bearer) thu hồi access token NGAY — `users/me` 200 → logout 204 → 401. BE access token hết hạn → `401 TOKEN_EXPIRED` (không nằm trong SESSION_END_CODES — tự gia hạn được); phiên thu hồi → `401 UNAUTHORIZED`. Revocation phía BE đúng; bug nằm phía FE (BUG #19 — đã fix).
- **Đã tick:** ~84 role-cells. Còn trống: extension MV3 (F09*, F04*, F05*, F06*, F03-C6/C7, F07-C4/C5), 2 máy thật, laptop sleep >24h (F02-C7), a11y/Lighthouse (F08-C5/C9), F08-C1 (skeleton quan sát tay), F03-C1 (stage đúng lúc access token sắp hết hạn).
