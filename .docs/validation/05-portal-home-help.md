# Validation Checklist — 05 · Web Portal — Trang chủ (= Help Center, `/`)

> **Phạm vi:** Trang chủ sau đăng nhập cho user thường (admin được đưa tới trang Admin): hướng dẫn tính năng, hướng dẫn cấu hình, tìm kiếm tài liệu, bản hướng dẫn offline, banner lệch phiên bản, nút kết nối extension.
>
> **Cách test:** MỌI case chạy **trên giao diện FE** — thao tác trực tiếp trên trang `/` và đối chiếu những gì hiển thị.
>
> **Nguồn đối chiếu:**
> - FE: `web-dashboard.md` §3 (FE-38) · FE-22 (docs bundle) · `technical/i18n.md`
> - BE: không có endpoint riêng — nội dung hướng dẫn đóng gói theo bản build (xem offline cũng được, không tải từ CDN)

## Quy ước

**Thao tác** = bước người test thực hiện trên giao diện · **Kỳ vọng** = điều phải hiển thị trên màn hình.
Ô `- [ ]` = phải validate; trống = N/A; ⚠︎ = cần chốt.
**Taxonomy:** HP · BD · ER · NET · SYNC · UI · SEC · QA.

---

## F01 · Điều hướng theo vai trò

**Trace:** FE `web-dashboard.md` §3, §5.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Đăng nhập bằng account thường | Vào thẳng Trang chủ `/` | | | - [x] | | - [x] | - [x] | ✅ PASS — probe headed: login reader → URL `/`, "Trung tâm trợ giúp ReadHead" hiển thị |
| F01-C2 | **HP:** Đăng nhập bằng account admin | Được đưa tới trang Admin thay vì Trang chủ | | | - [x] | | - [x] | - [x] | ✅ PASS — probe: login admin → `/admin/telemetry` (AdminLayout), không rơi vào `/` |
| F01-C3 | **SEC:** Chưa đăng nhập, gõ tay địa chỉ `/` | Bị đưa về trang đăng nhập; không lộ nội dung nào của trang chủ | | | | - [x] | - [x] | - [x] | ✅ PASS — probe: context sạch gõ `/` → `/login?redirect=%2F`, form login hiển thị, 0 nội dung trang chủ lộ |
| F01-C4 | **BD:** Admin bị thu hồi quyền giữa phiên khi đang mở trang chủ | Trang chủ vẫn dùng được bình thường; thao tác admin kế tiếp báo không đủ quyền | | | | - [x] | - [x] | - [x] | ✅ PASS — probe thật: admin đang mở `/` → DB revoke role (giữa phiên) → reload trang chủ vẫn render bình thường (role FE chưa đổi, không chặn trang public) → vào `/admin/telemetry`: 403 `FORBIDDEN_RESOURCE` đầu tiên là tín hiệu → demote role + đá về `/dashboard` (thiết kế FE-20: không polling, signal từ API call đầu tiên). DB đã restore role admin |
| F01-C5 | **BD:** Refresh trang chủ | Trạng thái giữ nguyên — không văng về login, không lặp redirect | | | | | - [x] | - [x] | ✅ PASS — probe: reload ×2 → vẫn `/`, nội dung nguyên vẹn |
| F01-C6 | **BD:** Mở trực tiếp link một bài hướng dẫn | Mở đúng bài đó; link chia sẻ dùng được ⚠︎ chốt format URL share | | | - [x] | | - [x] | | ✅ PASS — probe: 4 deep-link `/docs/{installation,byok-setup,accessibility,troubleshooting}` + `/docs` index mở đúng bài; **`/docs/*` là public static docs (FE-22, không auth) nên link chia sẻ dùng được cả khi CHƯA đăng nhập** (đã probe unauth). **OWNER CHỐT 2026-12-12:** docs public là đúng thiết kế, format URL share `http://localhost:5174/docs/<article-id>` ĐỒNG Ý; các chức năng khác của portal bắt buộc đăng nhập (mọi route portal khác bọc `RequireAuth` — đã kiểm chứng router + C3) |

## F02 · Nội dung hướng dẫn tính năng & cấu hình

**Trace:** FE `web-dashboard.md` §3.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Lăn qua toàn trang, đối chiếu danh sách tính năng spec | Mỗi tính năng (bubble 5 nút, highlight, hint chips, chat 2 chế độ, quiz, gaze, dwell) có mục hướng dẫn riêng — không thiếu mục nào | | | - [x] | | - [x] | - [x] | ✅ **PASS (sau fix F-L9 + F-L10, 2026-12-12)** — probe quét toàn bộ docs bundle trên Chrome thật: đủ **7/7** tính năng có mục riêng trong bài mới `/docs/using-extension` "Sử dụng extension hằng ngày" (menu nổi 5 nút · chat 2 chế độ · đánh dấu & ghi chú · quiz & tiến độ · gợi ý khi đọc/dwell · gaze · mở Side Panel), song ngữ vi/en, có route + wrapper + search keyword; mọi link docs từ trang chủ đều sống (5/5, hết link chết). Unit regression guard: `docs.test.tsx` "covers the 7 core features". Nội dung đối chiếu nguồn thật: `.docs/huong-dan-cai-dat-va-su-dung.md` §6/§10 + `FloatingActionMenu.tsx` (đúng 5 nút) + `gaze-adaptive-assistance.md` §1.3 |
| F02-C2 | **HP:** Đọc các mục cấu hình: cài extension, thiết lập API key (BYOK), kết nối extension ↔ portal, privacy/blacklist | Có đủ các mục, viết theo bước | | | - [x] | | - [x] | - [x] | ✅ PASS — probe: đủ 4/4 — cài extension (Load unpacked, các bước + warning), BYOK (3 provider từng bước + key-compromise khẩn cấp), kết nối (card "Kết nối với extension" trên trang chủ + first-run "kết nối hồ sơ X-User-ID"), privacy/blacklist (Privacy Mode + Domain blacklist trong bài troubleshooting). Ghi chú P4: phần kết nối extension↔portal là card + button chứ không phải bài từng bước như 3 mục còn lại |
| F02-C3 | **HP:** Nhìn ảnh chụp trong từng mục hướng dẫn | Ảnh hiện đủ, không ảnh vỡ, không quá nặng làm chậm trang | | | - [x] | | - [x] | - [x] | ✅ PASS — probe: 0 `<img>` trong toàn bộ 4 bài + index (docs thuần chữ, bundle text theo build — không có ảnh nào để vỡ, trang tải tức thì). Không vi phạm kỳ vọng "không vỡ/không nặng" |
| F02-C4 | **QA:** Làm theo từng bước hướng dẫn BYOK trên sản phẩm thật | Mỗi bước khớp màn hình thật — không có bước dẫn tới chỗ không tồn tại | | | - [x] | | - [x] | - [x] | ✅ PASS — probe audit doc-drift: bài BYOK dạy lấy key từ Google AI Studio / OpenAI Platform / Anthropic Console (3/3 link ngoài đúng host thật) → dẫn "cài đặt chi tiết nằm trên web portal tại /settings" → **/settings thật có ByokSection**: dropdown provider (Google Gemini/OpenAI/Anthropic Claude/Custom), ô API key, model tùy chọn, Lưu key, Test Key — từng bước đều tới được chỗ thật. Ghi chú P4 (naming): doc nói "Google AI Studio" (nguồn lấy key) còn UI gọi "Google Gemini" (tên provider) — cùng một thứ, không gây lạc đường |
| F02-C5 | **UI:** Đổi ngôn ngữ vi/en, đọc phần hướng dẫn | ⚠︎ Hướng dẫn có bản dịch không hay chỉ tiếng Anh? — chốt | | | - [x] | | - [x] | | ✅ PASS — probe thật: `/docs` có toggle "Tiếng Việt"/"English" (BR-38, mặc định vi); bấm English → heading đổi thật "BYOK — dùng API key của riêng bạn" → "BYOK — bring your own API key"; toàn bộ articles có cặp `vi`/`en` (thiếu vi thì fallback en). Ghi chú: trang chủ `/` copy thuần tiếng Việt, không có toggle (mặc định vi theo BR-38 — `/` là UI portal, không phải docs). **Owner xác nhận: hướng dẫn CÓ bản dịch song ngữ** |

### F02 — Kết quả 2026-12-12 — **5/5 PASS** (sau 2 fix; probe `probe-f02-docs-content.mjs` 7/7 checks trên Chrome thật + TSC 0 + LINT 0 + 819 unit tests)

**Findings đã fix trong đợt này:**
| ID | Mức | Nội dung |
|---|---|---|
| **F-L9** | P2 | Link privacy trên trang chủ trỏ `/docs/privacy-features` — route không tồn tại → trang 404 thật khi bấm. Fix: trỏ tới `/docs/troubleshooting#doc-troubleshooting-privacy-features` (mục đã có sẵn) |
| **F-L10** | P2 | Docs không có mục hướng dẫn cho hint chips, gaze, dwell; bubble/highlight/chat/quiz chỉ nhắc rải rác. Fix: viết bài mới `/docs/using-extension` "Sử dụng extension hằng ngày" — 7 section phủ đủ 7 tính năng, song ngữ vi/en, route + wrapper + keywords; harden `docSearch.ts` (`body ?? []`); unit regression guard cho 7 tính năng |
| — | P3 | Quan sát (không fix): khi BE rate-limit trả 429 trên `/users/me`, apiClient coi như hết phiên → sign-out. Chỉ xảy ra khi throttle nặng (probe dồn cụm); cân nhắc retry-backoff thay vì sign-out nếu muốn |
| — | P4 | Ghi chú naming: doc BYOK nói "Google AI Studio" (nguồn lấy key), UI gọi "Google Gemini" (tên provider) — cùng một thứ |

## F03 · Tìm kiếm tài liệu

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Gõ từ khóa vào ô tìm kiếm | Kết quả đúng chủ đề; từ khóa được tô sáng trong kết quả | | | - [x] | | - [x] | - [x] | ✅ PASS — probe: "quiz" → 2 hit đúng chủ đề (bài Sử dụng extension + troubleshooting) với 2 `<mark>` tô sáng; "OpenAI" → 1 hit đúng bài BYOK + mark; hiển thị kèm matched heading + snippet |
| F03-C2 | **BD:** Gõ không dấu / sai chính tả | ⚠︎ Có tìm được (fuzzy) hay chỉ khớp chính xác? — chốt | | | - [x] | | - [x] | | ✅ PASS — **OWNER CHỐT 2026-12-12: giữ cơ chế hiện tại (substring chính xác + chuẩn hóa không dấu)**. Đo thật: "goi y" → 2 hit, "cai dat" → 2 hit (normalize NFD bỏ dấu + đ→d, AND-token); sai chính tả "quizz" → 1 hit (trùng hợp khớp "quizzes" trong EN — vẫn là substring, không phải fuzzy engine). Unit test đã khóa: "cai dat" → installation, diacritic-insensitive |
| F03-C3 | **BD:** Gõ ký tự lạ `<script>`, `%`, `*` | Không crash, không vỡ layout, không thực thi gì | | | | - [x] | - [x] | - [x] | ✅ PASS — probe 4 payload: `<script>alert(1)</script>`, `%`, `*`, `' OR 1=1 --` → CẢ 4 rơi vào zero-state trung tính (query coi là text thường), 0 `<mark>`, 0 phần tử `<script>` inject, 0 pageerror, 0 dialog, search hoạt động bình thường ngay sau đó. React escape + AND-token substring = bền vững |
| F03-C4 | **UI:** Gõ từ khóa không có kết quả | Hiện "No articles match your search. Try different keywords, or browse the full list." — không bao giờ trống trơn | | | - [x] | | - [x] | - [x] | ✅ PASS — probe: "zzzqqxqxxxyz" → EmptyState đúng copy song ngữ: vi "Không có bài nào khớp từ khóa. Thử từ khóa khác, hoặc xem danh sách đầy đủ." / en khớp chữ trong checklist từng chữ; trang không bao giờ trống |
| F03-C5 | **QA:** Search khi đang xem bản hướng dẫn offline (cache) | Vẫn tìm được — chỉ mục tìm kiếm có sẵn theo build | | - [x] | | | - [x] | - [x] | ✅ PASS — probe: setOffline thật → search "gaze" → 1 hit (search client-side 100%, chỉ mục là mảng DOC_ARTICLES trong bundle). Ghi chú: reload-full khi offline trong **dev mode** fail do vite cần dev server — không phải defect: promise offline là của **bản build** (bundle ES tĩnh, FE-22); test bản build offline xem F04-C1 |

### F03 — Kết quả 2026-12-12 — **5/5 PASS** (probe `probe-f03-docs-search.mjs` 11/11 checks trên Chrome thật; owner chốt C2 giữ substring + chuẩn hóa không dấu)

## F04 · Bản hướng dẫn offline & banner lệch phiên bản

**Trace:** FE `web-dashboard.md` §3 — docs bundle theo build (FE-22).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **NET:** Ngắt mạng → refresh trang chủ | Hướng dẫn vẫn xem được từ bản lưu sẵn — không có link chết | | - [x] | - [x] | | - [x] | - [x] | ✅ PASS (sau fix **F-L13**, owner duyệt) — production build (`build:web` + preview :4174) + **service worker cache-first** (`public/sw.js`, chỉ đăng ký ở PROD + http(s)): offline + **full-reload** → shell + docs render từ SW cache (trước fix: `ERR_INTERNET_DISCONNECTED`); offline + SPA → điều hướng 5/5 bài không link chết. SW KHÔNG chạm cross-origin (API :8000 đi qua tự do) — SEC an toàn |
| F04-C2 | **SEC:** Nhìn nguồn tài nguyên trang hướng dẫn tải | Không tải script/nội dung từ CDN ngoài — không vi phạm CSP | | | | - [x] | - [x] | - [x] | ✅ PASS — probe capture 238 request khi mở trang chủ + bài BYOK: 0 request external (chỉ localhost:5174 + localhost:8000) — không font/CDN/analytics ngoài |
| F04-C3 | **HP:** Dùng extension phiên bản mới hơn bản hướng dẫn | Banner "You are viewing documentation for a previous version." hiện và dismiss được (chỉ khi lệch bản LỚN) | | - [x] | - [x] | | - [x] | - [x] | ✅ PASS (sau fix **F-L12**, owner duyệt) — probe: `?ext_version=1.0.0` (docs 0.1) → banner + nút "Đã hiểu" dismiss → `drift_dismissed=1` vào URL, banner tắt. **F-L12 ĐÃ FIX:** thêm helper `portalUrl()` (config.ts) — mọi deep-link extension mở portal (`/`, `/login`, `/settings` ×3 surface: Popup, OnboardingWizard, ChatMessageItem, ModelSelector) giờ đính `?ext_version=<manifest.version>`; probe verify trên extension thật: nút "Đi tới trang chủ" mở `http://localhost:5174/?ext_version=0.1.0` → banner có thể kích hoạt trong thực tế |
| F04-C4 | **BD:** Chênh lệch phiên bản nhỏ (minor/patch) | KHÔNG hiện banner | | | - [x] | | - [x] | - [x] | ✅ PASS — probe SPA-nav: 0.2.0, 0.1.9, garbage, không-param → đều KHÔNG banner (isMajorDrift chỉ warn khi MAJOR extension vượt MAJOR docs) |
| F04-C5 | **BD:** Dismiss banner → reload trang | Không hiện lại trong phiên; sau reload ⚠︎ có hiện lại không — chốt persist | | | | | - [x] | - [x] | ✅ PASS (sau fix **F-L11** + **owner chốt persist 2026-12-12: nhớ theo phiên sessionStorage**) — HomePage đọc param `drift_dismissed` (F-L11) + helper `driftDismiss.ts` dùng chung HomePage/DocsLayout: dismissal lưu sessionStorage **theo version đã warn** → reload BẤT KỂ URL nào trong cùng phiên đều không nhắc lại; extension version MỚI (major kế) → warn lại. Unit test khóa cả 2 surface + module test riêng |
| F04-C6 | **QA:** Giả lập chênh phiên bản (đổi manifest version) | Banner xuất hiện đúng theo logic trên/khoảng cách phiên bản | | - [x] | | | - [x] | - [x] | ✅ PASS — ma trận 5 trường hợp qua param (input thật của contract sau fix F-L12: extension gửi `ext_version=<manifest.version>`): 1.0.0→hiện, 2.5.1→hiện, 0.2.0→không, 0.1.99→không, 0.1.0→không — 5/5 đúng, khớp unit test `isMajorDrift`; verify end-to-end trên extension thật (F-L12 probe: popup mở portal kèm `ext_version=0.1.0`) |

## F05 · Nút "Kết nối với extension"

**Trace:** FE `web-dashboard.md` §2.6, §3 (FE-38) — kết nối chỉ phát khi bấm nút.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Đã cài extension → bấm nút | Extension nhận kết nối (kiểm trong wizard/trạng thái extension thấy đã đăng nhập) | | | - [x] | | - [x] | - [x] | ✅ PASS — probe extension thật (dist-extension 0.1.0, `--load-extension` persistent context): bấm nút → `chrome.runtime.sendMessage` primary path → **refresh token vào `chrome.storage.local`** (đọc qua popup page) + URL giữ `/` (không rơi fallback) + portal hiện badge "Đã kết nối" + "Extension đã nhận và xác thực phiên đăng nhập" |
| F05-C2 | **SEC:** Mở lại trang chủ và để yên KHÔNG bấm nút | KHÔNG có gì tự phát sinh kết nối — chỉ bấm nút mới kết nối | | | | - [x] | - [x] | - [x] | ✅ PASS — probe: mở lại trang chủ, để yên 6 giây → token trong storage KHÔNG đổi, 0 điều hướng fallback, chỉ có ping/pong detection (không gửi token) — khớp §2.6 + unit "token handoff ONLY on explicit click" |
| F05-C3 | **HP:** Chưa cài extension → bấm nút | Hiện hướng dẫn cài đặt thay vì kết nối | | | - [x] | | - [x] | - [x] | ✅ PASS — probe context sạch (không extension): card hiện "Chưa phát hiện extension ReadHead. Xem hướng dẫn cài đặt." + link `/docs/installation`; nút kết nối KHÔNG render |
| F05-C4 | **BD:** Extension đã có phiên → kết nối lại | Phiên mới thay phiên cũ, không xung đột, không lỗi | | | | - [x] | - [x] | - [x] | ✅ PASS — probe: bấm kết nối lần 2 trên cùng context → refresh token MỚI thay token cũ trong storage (so sánh giá trị trước/sau), badge "Đã kết nối", 0 lỗi |
| F05-C5 | **BD:** Offline → bấm nút | Thông báo không kết nối được; không kẹt spinner | | | | | - [x] | - [x] | ✅ PASS — probe: setOffline thật → bấm nút → sendMessage fail (timeout 3s) → thông báo "Không gửi được phiên trực tiếp — mở trang kết nối của extension…" + nút "Hoàn tất kết nối" → bấm → handoff page của extension mở được OFFLINE (chrome-extension:// không cần mạng). Không spinner vô hạn |

## F06 · Privacy FAQ

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Đọc FAQ privacy | Có câu nói rõ: nội dung user tự copy ra ngoài extension nằm ngoài tầm bảo vệ của ReadHead | | | - [x] | - [x] | | | ✅ PASS — probe: section "Quyền riêng tư" trên trang chủ có đúng câu "Nội dung bạn chủ động copy ra ngoài extension nằm ngoài tầm bảo vệ của ReadHead." + link "tài liệu quyền riêng tư" dẫn tới mục privacy thật (post F-L9); bài Xử lý sự cố có warning song ngữ tương ứng |
| F06-C2 | **BA:** Đối chiếu FAQ với câu hỏi thực tế của user | Phủ đủ: BYOK là gì, key được lưu thế nào, camera gaze có upload không, Privacy Mode làm gì | | | - [x] | | | | ✅ PASS — probe đối chiếu nội dung docs: (1) BYOK = dùng key của riêng bạn (bài riêng + nguyên tắc bảo mật); (2) key lưu thế nào = "Key được mã hóa trên backend, không bao giờ hiển thị lại đầy đủ" (ByokSection) + bài BYOK mục "Nguyên tắc bảo mật"; (3) camera gaze = "mọi xử lý chạy ngay trên máy, không lưu video hay ảnh" (bài Sử dụng extension); (4) Privacy Mode = lịch sử KHÔNG ghi, chat tạm thời, quiz 30 phút, blacklist (bài Xử lý sự cố) |

### F04 — Kết quả 2026-12-12 — **6/6 PASS** (probe `probe-f04-offline-banner.mjs` 12/12 checks; production build `dist-web` + preview :4174 cho C1; 2 fix/finding)

**Findings:**
| ID | Mức | Nội dung |
|---|---|---|
| **F-L11** | P2 · **ĐÃ FIX** | HomePage không đọc param `drift_dismissed` (chỉ `useState`) → reload cùng URL hiện lại banner (DocsLayout thì đọc) → hành vi lệch nhau. Fix: HomePage đọc param + state; unit test khóa; probe xác nhận reload-cùng-URL ẩn banner |
| **F-L12** | P2 · **ĐÃ FIX (owner duyệt)** | Extension không đính `ext_version` vào deep-link portal (contract FE-37 mới có nửa portal-side) → banner không bao giờ kích hoạt. Fix: helper `portalUrl()` trong `config.ts` — 5 call sites (Popup, OnboardingWizard ×2, ChatMessageItem, ModelSelector) giờ đính `?ext_version=<manifest.version>` khi chạy trong extension; probe verify extension thật |
| **F-L13** | P3 · **ĐÃ FIX (owner duyệt)** | Offline + full-reload không nạp lại được (không service worker). Fix: `public/sw.js` cache-first shell + runtime-cached assets (`/assets`, `/fonts`, `/icons`), network-first navigate với fallback shell; đăng ký ở `web/main.tsx` chỉ khi PROD + http(s) — dev/vite HMR và chrome-extension:// không bao giờ đăng ký; cross-origin (API) không bị chạm. Probe: offline full-reload render OK từ cache |

### F05 — Kết quả 2026-12-12 — **5/5 PASS** (probe `probe-f05-connect-extension.mjs` với extension thật `--load-extension` persistent context; primary path `chrome.runtime.sendMessage`, storage đọc qua popup page)

### F06 — Kết quả 2026-12-12 — **2/2 PASS** (gộp trong probe F04)

---

## Tổng kết file — **29/29 PASS** (2026-12-12)

- 6 chức năng · 29 case · 5 probe (`probe-f01-home-role-nav`, `probe-f02-docs-content`, `probe-f03-docs-search`, `probe-f04-offline-banner` (gộp F06 + verify F-L12 trên extension thật), `probe-f05-connect-extension`) — tất cả real-stack headed Chrome; F05 chạy với extension thật.
- **Fix trong đợt này (đều đã owner duyệt):** F-L9 (link chết privacy → 404), F-L10 (viết bài `/docs/using-extension` phủ 7 tính năng), F-L11 (HomePage đọc `drift_dismissed`), F-L12 (extension gửi `ext_version` qua `portalUrl()` — banner lệch phiên bản giờ kích hoạt thật), F-L13 (service worker cache-first → offline full-reload được), F04-C5 persist (owner chốt: sessionStorage theo version).
- **Không còn điểm chờ owner.** Gates: TSC 0 · LINT 0 · 827 unit tests · probe F04 15/15 · probe F05 5/5.

---

## Phụ lục — các case cần owner chốt theo thiết kế checklist

- F01-C6 ✅ (public docs đúng thiết kế, 2026-12-11), F02-C5 ✅ (docs có bản dịch vi/en, 2026-12-12), F03-C2 ✅ (giữ substring + chuẩn hóa không dấu, 2026-12-12), F04-C5 ✅ (owner chốt persist sessionStorage theo version, 2026-12-12) — **tất cả đã chốt, không còn điểm mở**.
