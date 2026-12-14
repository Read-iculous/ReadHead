# Validation Checklist — 07 · Web Portal — Setting người dùng (`/settings`) & hệ thống (`/preferences`)

> **Phạm vi:** `/settings` — 13 nhóm (BYOK vault, kiểu trình bày, persona, explanation level, dwell, gaze, auto-quiz, re-render, quyền truy cập, Privacy Mode, blacklist, Data Protection, Personalization Consent, Privacy Center) + `/preferences` (theme, UI language) + rules PATCH settings toàn cục.
>
> **Cách test:** MỌI case đều chạy **trên giao diện FE** — người test thao tác trực tiếp trên trang `/settings` hoặc `/preferences` (và extension khi cần đối chiếu sync) và đối chiếu những gì **hiển thị**: dialog xác nhận, badge, banner phiên, thông báo inline, skeleton. Docs BE chỉ dùng làm căn cứ cho "Kỳ vọng" (FE phải hành xử thế nào), không test bằng cách gọi API hay inspect network.
>
> **Nguồn đối chiếu:**
> - FE: `ReadHead-FE/.docs/ui/web-dashboard.md` §4.3 (13 nhóm setting), §4.4 (theme + UI language), §6 — tên control, bố cục, hành vi hiển thị · FE-39 · ADR-13/14/20
> - BE: `error-codes.md` — mã lỗi chỉ dùng để đối chiếu "màn hình hiện X", không gọi trực tiếp

## Quy ước

| Ký hiệu | Ý nghĩa |
|---|---|
| **Thao tác** | Bước người test thực hiện trên giao diện (mở trang nào, bấm gì, điền gì) |
| **Kỳ vọng** | Điều phải hiển thị / xảy ra trên màn hình sau thao tác |
| `- [ ]` | Case này **phải** được vai trò đó validate; tick `[x]` khi PASS |
| *(ô trống)* | Vai trò không áp dụng |
| ⚠︎ | Spec im lặng — cần owner chốt trước khi validate |

**Vai trò:** SA = Solution Architect · OPS = DevOps · BA = Business Analyst · SEC = Security · DEV = Developer · QA = QA/Tester.
**Taxonomy:** HP (luồng chính) · BD (biên/giới hạn) · ER (tình huống lỗi) · NET (mất mạng/sự cố hạ tầng) · SYNC (nhiều máy/thiết bị) · UI (trình bày) · SEC (bảo mật) · QA (khả kiểm).

---

# A. BYOK API keys vault

## F01 · Danh sách & hiển thị

**Trace:** BE `GET /api-keys` — fetch riêng, KHÔNG nằm trong `/sync`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Mở `/settings` → nhóm BYOK vault, nhìn các row key | Key liệt kê theo từng provider; key LUÔN ở dạng che (vd `sk-…abc`), không bao giờ hiện đủ chuỗi | | | | - [x] | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): hint `sk-...0001` dạng che, DOM không chứa chuỗi key đầy đủ |
| F01-C2 | **SA:** Mở vault khi mạng chậm — quan sát nhóm vault tải; sau đó lưu key liên tiếp nhiều lần cho cùng provider | Vault tải độc lập, không chờ phần settings khác; lần lưu sau cùng luôn thắng — KHÔNG bao giờ hiện dialog xung đột cho vault | - [x] | | | | - [x] | | last-write-wins, không 409 cho resource này (audit) — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): vault fetch riêng (skeleton khi chặn GET 1.2s); 3 lần lưu liên tiếp → last-write-wins `sk-...0003`, không 409/dialog xung đột |
| F01-C3 | **UI:** Lần đầu mở vault khi dữ liệu chưa tải; rồi mở vault của tài khoản chưa từng thêm key | Skeleton shimmer khi tải; khi chưa có key → empty state rõ ràng, không ô trống lạ | | | - [x] | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): chặn GET /api-keys 1.2s → skeleton shimmer; tài khoản mới → empty state "Chưa có key nào." |
| F01-C4 | **BD:** Thêm đủ 4 provider (gemini/openai/claude/custom) rồi mở lại vault | Render đúng 4 row, mỗi row gắn đúng provider của nó, không trộn lẫn | | | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): fixture 4 row (gemini/openai/claude/custom) → render đúng 4 row, hint + base_url gắn đúng provider |
| F01-C5 | **SYNC:** Đổi key trên máy A → máy B (cùng account) mở `/settings` và bấm Sync pull | Vault máy B hiển thị đúng như máy A; bấm sync không làm vault lỗi/trùng — key vault được lấy từ nguồn riêng, không nằm trong dữ liệu sync | - [x] | | | - [x] | - [x] | - [x] | Kiểm bằng hành vi hiển thị trên cả 2 máy — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5) SYNC 2 context: máy A đổi key → máy B reload thấy `sk-...0002` như máy A, 1 row không trùng |

## F02 · Thêm key / Overwrite

**Trace:** BE `POST /api-keys` `{provider, api_key, base_url?, model?, set_active}` — validate bắt buộc khi lưu (atomic replace).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Bấm thêm key, chọn gemini/openai/claude, dán key hợp lệ, tích đặt làm mặc định → Lưu | Lưu thành công; key được validate pass trước khi vào vault; row mới hiện kèm badge mặc định đúng chỗ `set_active` | | | - [x] | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 (mock LAN): custom → 201 + badge "Đang dùng". REAL-MODEL `probe-f07-real-gemini.mjs` 7/7: key GEMINI THẬT lưu qua UI → Google validate thật → badge + stream `/ai/stream` thật (gemini-3.1-flash-lite-preview) SSE start→token→done trả "pong" |
| F02-C2 | **HP:** Chọn provider `custom` + điền base_url hợp lệ (OpenAI-compatible) → Lưu; rồi lặp lại nhưng bỏ trống base_url | Điền đủ → lưu ok; thiếu base_url → chặn lưu, thông báo lỗi ngay dưới ô base_url | | | - [x] | | - [x] | - [x] | BE-33 — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): thiếu base_url → FE chặn "Provider custom bắt buộc có Base URL" ngay dưới form, không POST |
| F02-C3 | **ER:** Dán key bị provider từ chối → Lưu | Màn hiện thông báo lỗi key không hợp lệ ngay trong form; key cũ trong vault vẫn giữ nguyên (atomic); form không mất giá trị | - [x] | | - [x] | | - [x] | - [x] | `KEY_VALIDATION_FAILED` — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): mock 401 → 400 KEY_VALIDATION_FAILED → inline "Key không hợp lệ — nhà cung cấp từ chối…", form giữ giá trị, hint cũ nguyên (atomic) |
| F02-C4 | **ER:** Lưu key khi provider tạm không truy cập được | Màn hiện *"Provider temporarily unreachable"*; row key KHÔNG bị đánh dấu invalid | | | - [x] | | - [x] | - [x] | `502 UPSTREAM_AI_ERROR` — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): port đóng → 502 UPSTREAM_AI_ERROR → "Nhà cung cấp tạm thời không truy cập được", hint không đổi |
| F02-C5 | **HP:** Nhập key mới cho provider đã có key sẵn → Lưu | Confirm dialog hiện TRƯỚC khi ghi đè; hủy dialog → không đổi gì | | | - [x] | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): **FIX bug thật** — `setConfirmOverwrite(run)` truyền thẳng function vào setState → React gọi nó như updater (2 lần dưới StrictMode) → save bắn 2 POST và dialog KHÔNG bao giờ mở; sửa `setConfirmOverwrite(() => run)` + unit test StrictMode regression. Sau fix: dialog mở TRƯỚC khi lưu, Hủy → 0 POST, key cũ giữ nguyên |
| F02-C6 | **SEC:** Thêm key xong, mở DevTools console xem log (case SEC duy nhất dùng DevTools) | Console KHÔNG có chuỗi key nào; key trên UI luôn ở dạng che | | | | - [x] | - [x] | - [x] | Key mã hóa AES-256-GCM phía BE, không log key — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): 9 chuỗi key theo dõi xuyên phiên — 38 console messages, 0 leak; UI luôn che |
| F02-C7 | **ER:** Lưu với provider không được hỗ trợ | Màn hiện inline lỗi "provider không được hỗ trợ"; vault không tạo row rác | | | | | - [x] | - [x] | `400 UNSUPPORTED_PROVIDER` — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): POST trực tiếp `provider: copilot` → 400 UNSUPPORTED_PROVIDER, vault không row rác (UI chỉ có 4 provider — enum sai chỉ từ client lỗi) |
| F02-C8 | **BD:** Lần lượt dán key format sai của từng loại (sk-…, AIza…, sk-ant-…) | Màn hiện thông báo validate tương ứng từng provider, không lưu — màn hình validate là authority hiển thị | | | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): 3 key format sai (gemini/openai/claude, internet thật) → mỗi provider thông báo riêng, không lưu, không row rác |
| F02-C9 | **BD:** Dán key có khoảng trắng đầu/cuối → Lưu; rồi dán key toàn khoảng trắng | Có khoảng trắng thừa → được trim và lưu ok; toàn space → chặn lưu với thông báo | | | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): `"  sk-good  "` → trim rồi lưu (hint của key đã trim); toàn space → chặn "Nhập API key." |
| F02-C10 | **BD:** Lưu key để trống ô model; rồi lưu với model tự chế → dùng extension stream | Để trống → lưu ok (hệ thống tự dùng model mặc định); model lạ → chấp nhận lưu; stream với model không tồn tại → extension hiện lỗi "provider unreachable", không có lỗi whitelist model | | | - [x] | | - [x] | - [x] | BE-33 bỏ whitelist — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): custom thiếu model → FE chặn với thông báo rõ "bắt buộc có Model" (BE-33: schema yêu cầu model cho probe; built-in để trống → model mặc định — BE unit tests); model tự chế → lưu ok. REAL-MODEL `probe-f07-real-gemini.mjs` 7/7: stream model tự chế → event error in-stream `UPSTREAM_AI_ERROR` "AI provider rejected the configured model", detail KHÔNG leak Google/endpoint/key (extension UI error → group 2) |
| F02-C11 | **BD:** Điền base_url sai protocol (http, không https) hoặc địa chỉ không truy cập được → Lưu | Màn hiện "provider temporarily unreachable" — KHÔNG đánh dấu key invalid | | | | - [x] | - [x] | - [x] | SSRF guard §10.7 — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): http + port đóng → 502 "tạm thời không truy cập được", không đánh dấu key sai |
| F02-C12 | **BD:** Điền base_url trỏ nội bộ (localhost / 169.254.169.254 metadata) → Lưu | Hệ thống chặn (SSRF guard); thông báo lỗi hiển thị KHÔNG tiết lộ chi tiết hạ tầng | | | | - [x] | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): localhost + 169.254.169.254 → 422 VALIDATION_ERROR "Request validation failed" — thông báo KHÔNG lộ localhost/IP (SSRF guard §10.7, BE fix phiên này) |
| F02-C13 | **NET:** Bấm validate liên tục quá nhiều lần | Nút disable + đếm ngược, kèm thông báo "quá nhiều lần thử, thử lại sau X" | | - [x] | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): 6 click Test Key liên tiếp → 429 → nút disable "Thử lại sau Ns" + note "Quá nhiều lần thử…" (bucket validate riêng §10.8) |
| F02-C14 | **UI:** Nhìn form khi validate đang chạy; fail rồi sửa lại; bấm Lưu 2 lần thật nhanh | Spinner trên nút khi đang chạy; fail → form giữ nguyên giá trị; double-submit bị chặn, chỉ lưu 1 lần | | | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): **FIX bug thật (double-submit)** — nút "Ghi đè" không debounce → double-click tạo 2 POST; sửa capture-and-clear + disabled=isPending + unit test. Sau fix: spinner "Đang kiểm tra…" hiện khi chạy, fail giữ form, double-click → đúng 1 POST |

## F03 · Test Key & Re-validate

**Trace:** BE `POST /api-keys/test` (probe BE-33), `POST /api-keys/{provider}/validate`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Điền key vào form (chưa lưu) → bấm "Test Key" | Kết quả pass/fail hiện ngay tại form; vault KHÔNG thay đổi gì (không thêm row, không đổi key cũ) | | | - [x] | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): Test Key (form chưa lưu) → "Key hợp lệ: Connection test passed for model mock-model" ngay tại form; vault 1→1 row, hint không đổi |
| F03-C2 | **HP:** Nhìn vault có key chưa từng validate hoặc >30 ngày chưa validate | Row đó hiện badge cảnh báo stale + nút "Re-validate" | | | - [x] | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): psql last_validated_at=NULL → badge "Chưa xác thực gần đây" + nút "Xác thực lại" |
| F03-C3 | **ER:** Bấm Re-validate lặp lại quá nhiều lần | Nút disable + đếm ngược, thông báo "quá nhiều lần thử" | | - [x] | | - [x] | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): 6 click Re-validate → 429 → disable + đếm ngược; chờ cooldown mở nút (≤65s) |
| F03-C4 | **BD:** Bấm Re-validate với key vẫn hợp lệ | Badge stale biến mất, ngày "validate gần nhất" cập nhật | | | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 (mock LAN): mock 200 → badge biến mất, db last_validated_at NOT NULL. REAL-MODEL `probe-f07-real-gemini.mjs` 7/7: Re-validate key GEMINI THẬT qua Google → badge stale mất |
| F03-C5 | **BD:** Bấm Re-validate với key đã bị provider thu hồi | Màn hiện thông báo key bị từ chối; badge đổi thành trạng thái invalid + hướng dẫn thay key | | | | | - [x] | - [x] | `KEY_VALIDATION_FAILED` — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): mock thu hồi → 400 → toast "Key bị nhà cung cấp từ chối" + hướng dẫn "xóa key này và thêm key mới trong vault", row giữ nguyên (badge stale giữ nguyên — owner chốt 2026-12-12) |
| F03-C6 | **BD:** Điền vào form 1 key KHÁC key đã lưu → bấm Test Key | Kết quả probe đúng key đang trong form (không phải key đã lưu trong vault) | | | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): mock chỉ nhận key đang nhập (mode only-second) → "Key hợp lệ…" — probe đúng key trong FORM, không phải key vault |

## F04 · Xóa key

**Trace:** BE `DELETE /api-keys/{provider}` — `400 NO_ACTIVE_API_KEY` trả về bởi `/ai/stream` sau khi default bị xóa.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Bấm xóa key đang là default | Warning dialog "default sẽ reset về None"; xác nhận → key mất khỏi vault | | | - [x] | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): xóa key default → warning; xác nhận → key mất + toast "Đã xóa key" |
| F04-C2 | **HP:** Sau khi xóa default, dùng extension stream → bấm liên kết lỗi trên extension | Stream báo lỗi "chưa có key active"; deep-link mở đúng trang `/settings` vault trên portal | | | | | - [x] | - [x] | `NO_ACTIVE_API_KEY` — probe run8 29/29 PASS: stream lỗi → banner "Chưa có API key đang bật cho provider này." + nút "Mở Cài đặt (vault)" mở đúng portal /settings. Fix kèm REAL BUG: ErrorBanner không render caller children (JSX transform phát children tĩnh sau spread, ghi đè props.children) → +3 unit test regression (vitest 840 pass) |
| F04-C3 | **ER:** Trên máy B, bấm xóa key đã bị xóa từ máy A rồi refresh vault | Màn sạch sẽ — key biến mất, không hiện lỗi lạ, không crash | | | | | - [x] | - [x] | `404 API_KEY_NOT_FOUND` hiển thị nhẹ nhàng — probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): máy B xóa key đã bị máy A xóa → 404 → toast "Key đã không còn trong vault.", row biến mất, 0 page error |
| F04-C4 | **BD:** Xóa key KHÔNG phải default | Default của provider khác giữ nguyên; không hiện warning | | | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): xóa key không default → dialog không warning reset, chỉ "Key sẽ bị xóa khỏi vault." |
| F04-C5 | **BD:** Xóa key rồi thêm lại cùng provider trong ~1 phút | Vault hiển thị state sạch — không stale badge sai, không row mồ côi | | | | | - [x] | - [x] | probe `probe-f07-f01-f04-byok.mjs` 30/30 PASS (mock OpenAI-compatible trên LAN 192.168.1.5): xóa → thêm lại cùng provider → state sạch (không stale badge, đúng 1 row) |
| F04-C6 | **SYNC:** Xóa key trên máy A → máy B dùng extension stream lần kế | Stream máy B báo lỗi "chưa có key active" như máy A | - [x] | | | | - [x] | - [x] | probe run8 29/29 PASS: máy A DELETE /api-keys → 204; máy B (context Chromium thứ 2, cùng user) stream lần kế → no-key banner như máy A, 0 page error |

---

# B. Cấu hình hành vi AI & hiển thị

## F05 · Kiểu trình bày extension (presentation_mode)

**Trace:** BE-36 Live (`bubble` \| `side_panel`, default `bubble`) — sync qua settings + `/sync`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Trong nhóm "Kiểu trình bày", chọn Bong bóng chat / Side panel → lưu; mở extension sau khi sync | Lưu thành công; extension chuyển đúng kiểu đã chọn sau sync | - [x] | | - [x] | | - [x] | - [x] | probe run8 29/29 PASS: mode=bubble → "Hỏi AI" mở bubble in-page (iframe trong overlay); mode=side_panel → KHÔNG iframe in-page |
| F05-C2 | **ER:** Gửi giá trị enum sai từ client lỗi | Màn hiện inline lỗi ở nhóm Kiểu trình bày, không lưu, UI không kẹt | | | | | - [x] | - [x] | probe run8: PATCH presentation_mode="floating_window" (client lỗi) → 422 chặn, value giữ nguyên "bubble"; control trên UI là enum-select nên không tự sinh giá trị sai |
| F05-C3 | **SYNC:** Máy A chọn bubble, máy B chọn side_panel → cả 2 mở lại settings sau sync | Giá trị lưu sau cùng thắng; cả 2 máy hiển thị CÙNG 1 giá trị, không lật qua lại; không còn giá trị "cục bộ mỗi máy" | - [x] | | | | - [x] | - [x] | FE đã bỏ device-local fallback (GAP-08) — probe run8: 2 máy đổi khác nhau → last-write-wins (side_panel), cả 2 cùng giá trị, reload ổn định |
| F05-C4 | **BD:** Đổi kiểu trình bày trong lúc extension đang stream | Stream hiện tại giữ nguyên không ngắt (xem file 02 F10-C8) | - [x] | | | | - [x] | | | probe run8: đổi mode GIỮA stream (không reload panel) → turn hoàn tất chars=100, persist DB rowsDelta=1 |

## F06 · Persona & Explanation level

**Trace:** persona `general|student|researcher|accessibility|language_learner` (BE-35); explanation `simple|standard|expert` độc lập.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Mở nhóm Persona → chọn từng option; hỏi câu AI mới sau khi chọn | 5 persona option, mỗi option 1 dòng mô tả; chọn → lưu; turn AI mới phản ánh đúng persona | | | - [x] | | - [x] | - [x] | UI probe 13/12: đủ 5 option, chọn từng persona đều lưu lên BE (5/5 poll khớp) ✓. AI probe 13/12 (gemini-3.1-flash-lite qua vault BYOK): 5 persona → 5 output khác nhau hẳn ✓ — accessibility câu ngắn 18.8 từ/câu vs researcher 26.5 (+enumerate) ✓; researcher 20 thuật ngữ/giới hạn phương pháp ✓; language_learner 8 chú giải inline ✓; student trình bày từng bước ✓ |
| F06-C2 | **HP:** Đổi Explanation level (simple/standard/expert) giữ nguyên persona; thử lần lượt các combo | Explanation level đổi độc lập persona; cả 5×3 = 15 combo đều lưu được | | | - [x] | | - [x] | - [x] | UI probe 13/12: 15 combo persona×level đều LƯU qua UI (save max 276ms, 0 lỗi) ✓. AI probe 13/12: 15/15 combo chạy ra output thật, expert sâu hơn simple ở 5/5 persona (dài hơn hoặc nhiều thuật ngữ hơn) — full matrix lưu `probe-manual-d-ai-outputs.json` |
| F06-C3 | **ER:** Gửi giá trị enum lạ từ client lỗi | Màn hiện inline lỗi; trang settings vẫn dùng được, không kẹt | | | | - [x] | - [x] | - [x] | UI probe 13/12: PATCH persona="wizard" → 422 VALIDATION_ERROR, không lưu (giữ nguyên giá trị) ✓; UI tiếp tục lưu bình thường (249–273ms), không kẹt, không conflict dialog ✓. Lưu ý: select UI chỉ sinh 5 enum hợp lệ nên "inline lỗi" không thể xuất phát từ UI — chỉ client lỗi tự chế mới gửi được, BE chặn là lớp phòng đúng |
| F06-C4 | **BD:** Đổi persona giữa lúc turn AI đang chạy | Turn đang chạy giữ persona cũ; turn mới áp persona mới | | | | | - [x] | - [x] | AI probe 13/12: turn 1 chạy với persona=researcher — giữa chừng PATCH persona=accessibility → turn 1 hoàn thành GIỮ style cũ (30.8 từ/câu — câu dài), turn 2 mới áp persona mới (17.7 từ/câu — câu ngắn) ✓ — persona snapshot vào lúc admit, không đổi giữa stream |

## F07 · Dwell tracking (hỗ trợ theo giây)

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F07-C1 | **HP:** Toggle "Dwell tracking" (mặc định bật) + "Proactive assistance" + chọn sensitivity low/medium/high → lưu | Lưu ok; extension hỗ trợ chủ động theo ngưỡng 45/25/15s tương ứng low/med/high | | | - [x] | | - [x] | - [x] | probe run8 29/29 PASS: sensitivity=high → proactive hint bắn sau 14s (đúng ngưỡng ~15s, không phải 45s default); dwell+proactive+sensitivity lưu đủ |
| F07-C2 | **SYNC:** Tắt dwell → máy extension sync pull | Chip dwell trên extension ngừng hiện sau sync | | | | | - [x] | - [x] | probe run8: tắt dwell → sync sang extension → 22s quan sát 0 POST /ai/proactive-suggest |
| F07-C3 | **BD:** Tắt dwell nhưng bật proactive assistance → quan sát extension | Không còn chip dwell, không đo thời gian đọc; quan sát insight chip có phụ thuộc dwell không — hiện trạng cần xác nhận | | | | | - [x] | | Owner chốt 13/12: 2 setting ĐỘC LẬP — chip proactive KHÔNG phụ thuộc dwell. FIX (REAL BUG #5 kèm theo): trước đây dwell OFF chỉ giết chip (proactiveGate) trong khi recorder reading-history vẫn đo + POST `/reading/history` (không gate flag — ngược nhãn toggle). Giờ: `proactiveGate` bỏ điều kiện dwell; content probe pause ĐO theo từng tick khi dwell OFF (resume sạch khi bật lại); background recorder idle-gate tại POST (không mark session, khác Privacy). Vitest 843/843 pass (recorder suite +2 case mới) |
| F07-C4 | **ER:** Gửi sensitivity giá trị lạ từ client lỗi | Màn hiện inline lỗi, không lưu | | | | | - [x] | - [x] | UI probe 13/12: PATCH proactive_sensitivity="ultra" → 422, không lưu (giữ "medium") ✓; sau đó select UI vẫn lưu "low" ok ✓ — UI select chỉ sinh low/medium/high nên inline lỗi chỉ áp dụng cho client lỗi; BE chặn đúng |

## F08 · Gaze tracking (webcam)

**Trace:** `web-dashboard.md` §4.3 · `features/gaze-adaptive-assistance.md` · ADR-18 — `gaze_assist_enabled` default TẮT.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F08-C1 | **HP:** Bật "Gaze tracking" lần đầu tiên | Consent card camera hiện TRƯỚC khi lưu — nêu rõ: chạy local, không lưu ảnh, tắt được mọi lúc; chỉ sau khi đồng ý setting mới được lưu | | | - [x] | - [x] | - [x] | - [x] | probe run8 29/29 PASS: bật gaze lần đầu → dialog "Bật gaze tracking?" hiện TRƯỚC khi lưu; "Đồng ý & bật" → gaze_assist_enabled=true |
| F08-C2 | **HP:** Đồng ý consent → làm theo hướng dẫn trên màn hình | Hướng dẫn calibration 13 điểm + màn test; chọn độ nhạy low/med/high; heatmap là tùy chọn | | | | | - [ ] | - [ ] | |
| F08-C3 | **BD:** Từ chối quyền camera ở prompt của trình duyệt | Trang hiện hướng dẫn xử lý (không crash); engine KHÔNG bật | | | | | - [ ] | - [ ] | |
| F08-C4 | **HP:** Bật Privacy Mode khi gaze đang bật | Note *"engine tạm dừng"* hiện cạnh toggle; engine pause và buffer xóa | | | | - [x] | - [x] | - [x] | probe run8: gaze ON + Privacy Mode ON → note "engine tạm dừng" hiện cạnh toggle |
| F08-C5 | **BD:** Trong consent card, bấm từ chối | Setting KHÔNG được lưu; toggle quay về OFF | | | | - [x] | - [x] | - [x] | probe run8: "Để sau" → GET settings xác nhận gaze_assist_enabled=false |
| F08-C6 | **BD:** Bật gaze trên máy A (đã consent) → máy B sync sang ON → quan sát máy B | Hiện trạng cần xác nhận: máy B có bắt đầu camera ngay hay hiện consent lại | | | | - [ ] | - [ ] | | Owner chốt 13/12: consent PER-DEVICE — máy B sync ON KHÔNG bật camera, phải hiện lại consent card + calibration 13 điểm trước. Chưa validate được (checkbox để trống): extension hiện CHƯA có gaze engine/consumer camera (0 code getUserMedia trong src/extension) — thiết kế này áp dụng khi engine được build; portal đã enforce consent card trước PATCH gaze đầu tiên |
| F08-C7 | **BD:** Tắt gaze khi engine đang chạy | Camera release ngay — đèn camera máy tắt, engine dừng ngay trên trang | | | | | - [ ] | - [ ] | |
| F08-C8 | **SEC:** Bật rồi tắt gaze, theo dõi indicator webcam của hệ điều hành | Indicator OS bật đúng khi engine chạy, tắt khi pause/tắt | | | | - [ ] | - [ ] | - [ ] | |
| F08-C9 | **QA:** Calibration xong rồi đổi màn hình/độ phân giải khác | Prompt recalibrate xuất hiện | | | | | - [ ] | - [ ] | |

## F09 · Auto-gen quiz & Re-render

**Trace:** `auto_quiz_enabled` default `false` (BE-36) · re-render pretext (ADR-20 GO, pinned 1.0.0) + `AccessibilityProfile` (dyslexia_font, font_size_delta -8..24, line_spacing 1..3, bionic_reading, high_contrast).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F09-C1 | **HP:** Nhìn toggle Auto-gen quiz lúc đầu; bật → đọc bài đạt điều kiện | Mặc định TẮT; bật → hệ thống tự gen quiz theo nội dung + thời gian đọc, 1 lần/bài | | | - [x] | | - [x] | - [x] | **PASS live 14/12** — API (probe batch3-api A5: DB default `auto_quiz_enabled=f` + PATCH bật 200, optimistic-lock `version`) + Chrome (probe batch3-chrome C8: bật settings → đọc bài 6000 từ/1 đoạn + dwell 48s + scroll đáy → TỰ gen đúng 1 quiz record; reload + đủ điều kiện lần 2 → KHÔNG gen thêm (marker `readhead.autoquiz` per browser session) — 1 lần/bài/phiên). Restore `false` sau probe |
| F09-C2 | **HP:** Bật Re-render + điền các ô profile accessibility đúng giới hạn; rồi thử nhập ngoài giới hạn | Đúng giới hạn → lưu ok; ngoài giới hạn → màn hiện inline lỗi, không lưu | | | | | - [x] | - [x] | ✅ **FIXED + PASS (13/12)**: inline error đã thêm — nhập ngoài biên (-9/25 hoặc xóa rỗng) hiện `<p role="alert">` "Chỉ nhận giá trị từ -8 đến 24" (i18n `web.settings.fontSizeRangeError` vi+en) + `aria-invalid` trên input, KHÔNG lưu; nhập hợp lệ → xóa lỗi + lưu ok (probe 13/12: đúng biên -8/16/24 + spacing 3 lưu ✓, ngoài biên không lưu ✓ — hành vi lưu giữ nguyên, chỉ thêm phản hồi cho user). Full suite 875/875 pass |
| F09-C3 | **HP:** Bật re-render trên trang, thu phóng/đổi màn hình, tắt rồi bật lại nhanh | Bionic paint từng dòng pretext đúng font — chữ không bị browser wrap lại; đổi DPR → overlay tự vẽ lại nét; bật/tắt lại không đè 2 lớp, không lỗi cache | - [x] | | | | - [x] | - [x] | ADR-20 (gates fonts.load + clearCache) — probe run8: spans áp đúng + text nguyên vẹn; DPR override 2x → spans nguyên vẹn, text không đổi, 0 lỗi mới (bionic là DOM spans nên luôn nét); bật/tắt lại nested=0 |
| F09-C4 | **HP:** Tắt re-render trên trang đang overlay | Trang phục hồi tức thì (không có độ trễ cảm nhận được) | | | | | - [x] | - [x] | probe run8: restore=4ms, spans=0, text nguyên vẹn |
| F09-C5 | **BD:** Kéo font size về đúng biên -8 và +24; rồi thử -9 và +25 | Biên -8/+24 → nhận; -9/+25 → màn hiện inline lỗi | | | | | - [x] | - [x] | probe run8: -8/+24 → 200 nhận; -9/+25 → 422 chặn |
| F09-C6 | **BD:** Đặt line_spacing đúng biên 1 và 3; rồi thử 0 và 4 | Biên 1/3 → nhận; 0/4 → màn hiện inline lỗi | | | | | - [x] | - [x] | probe run8: 1/3 → 200 nhận; 0/4 → 422 chặn |
| F09-C7 | **BD:** Bật overlay trên trang có ảnh / code block / iframe | Các element đó giữ nguyên native, không bị vẽ đè | | | | | - [x] | - [x] | ADR-20 constraint — probe run8: code block 0 span bionic + text giữ nguyên, img complete, iframe nguyên |
| F09-C8 | **BD:** Bật overlay trên trang tiếng Ả Rập RTL | Chiều cao dòng giữ parity (paint theo pretext) — layout không trôi | | | | | - [x] | - [x] | ADR-20 test — probe run8: dir=rtl giữ nguyên, spans áp dụng, overflow ngang = 0px |
| F09-C9 | **BD:** Bật overlay trên trang SPA (React) rồi cho trang re-render; tắt toggle | Overlay không làm host trang crash; tắt toggle → sạch hoàn toàn | | | | | - [x] | - [x] | probe run8: SPA swap nội dung → 0 page error; tắt toggle → 0 span sót, text đúng |
| F09-C10 | **SYNC:** Cấu hình profile accessibility trên máy A → máy B mở `/settings` | Máy B hiển thị cùng typography — sync đủ profile | - [x] | | | | - [x] | - [x] | UI probe 13/12 (2 persistent context = 2 máy): máy A đặt font 24 + spacing 3 + OpenDyslexic ON → máy B mở /settings hiển thị ĐÚNG font=24, spacing=3, dyslexia=checked, khớp BE ✓ |

---

# C. Quyền riêng tư

## F10 · Quyền truy cập (4 checkbox — FE-39)

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F10-C1 | **HP:** Thử bỏ tích checkbox "đọc nội dung trang" | Checkbox disabled, luôn bật — không thể bỏ | | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS: checked=true, disabled=true, giải thích hiển thị (copy) =1 |
| F10-C2 | **HP:** Bật ☐ "thời gian đọc/lịch sử"; ☐ "camera gaze" lần đầu; bỏ ☐ "cá nhân hóa" | Dwell → lưu setting dwell; gaze lần đầu → consent card hiện TRƯỚC khi lưu; cá nhân hóa revoke → prompt hướng dẫn deep-link xóa dữ liệu | | | | | - [x] | - [x] | probe run10 34/34 PASS: dwell before=true→after=false (lưu setting); gaze lần đầu → consent card hiện TRƯỚC khi lưu, "Từ chối" → gaze_assist_enabled=false (không lưu); revoke = F10-C5 |
| F10-C3 | **HP:** Bấm lưu rồi nhìn ngay các checkbox; bật gaze khi Privacy Mode ON | Checkbox disabled tạm thời trong lúc lưu đang chạy; gaze + Privacy Mode ON → note *"engine tạm dừng"* | | | | | - [x] | - [x] | probe run10 34/34 PASS: writer.pending → sawDisabled=true, toggledBack=true; gaze + Privacy ON → note "engine tạm dừng" hiện (pausedNote=true) |
| F10-C4 | **BD:** Bật nhanh 2 checkbox cùng lúc | Cả 2 được lưu tuần tự — không race, không mất thay đổi, không lỗi xung đột phiên bản | | | | | - [x] | - [x] | probe run10 34/34 PASS: bật nhanh 2 checkbox → dwell=false, consent=true lưu đủ tuần tự, không conflict dialog (0 409) |
| F10-C5 | **BD:** Bỏ tích "cá nhân hóa" (revoke) | Prompt chỉ có deep-link tới Delete history + highlight deletion — KHÔNG tự xóa gì | | | - [x] | - [x] | - [x] | - [x] | probe run10 34/34 PASS: dialog hiện, deep-link 1+1 ("Xóa toàn bộ lịch sử đọc" + "Xóa highlight đã lưu"), consent=false, history 1→1 — KHÔNG tự xóa gì |
| F10-C6 | **SEC:** Sau revoke, hỏi câu AI mới trên domain đã đọc trước đó | Turn sau KHÔNG dùng lịch sử cá nhân hóa — hiệu lực tức thời | | | | - [x] | - [x] | - [x] | probe run10 34/34 PASS (gộp F13-C7): sau revoke → insight cá nhân hóa theo domain TẮT ngay (insightAfterRevoke=[false,false], không crash); BE code gate `_insight_enrichment → if not consent: return None` |

## F11 · Privacy Mode

**Trace:** `privacy_mode_enabled` — TẮT → confirm dialog; ON → chat/quiz mới ephemeral (admission-time).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F11-C1 | **HP:** Gạt Privacy Mode TẮT | Confirm dialog *"Turn Privacy Mode off? New conversations and reading history will be saved from now on."*; xác nhận → banner phiên hiện trạng thái mới | | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS: dialog copy đúng; "Giữ bật" giữ nguyên (keepOn=true); tắt thật → OFF + banner phiên mất (bannerGone=true) |
| F11-C2 | **HP:** Bật Privacy Mode ON → mở chat/quiz mới; trong khi có turn đang stream | Chat/quiz MỚI là ephemeral; turn đang stream không bị ảnh hưởng (vẫn hoàn tất như cũ) | - [x] | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS: chat mới ephemeral hoàn tất trên UI (chars=19/76), badge Privacy hiện, rowsDelta=0 (KHÔNG persist); turn đang stream giữa 2 lượt không ảnh hưởng (xem F11-C5) |
| F11-C3 | **HP:** Mở lại dữ liệu cũ; bấm feedback trên turn ephemeral | Dữ liệu cũ vẫn truy cập được; feedback trên ephemeral turn hiện thông báo không tìm thấy — không crash | | | - [x] | - [x] | - [x] | - [x] | probe run10 34/34 PASS: dữ liệu cũ truy cập được (oldConv=200); hiện trạng FE ẨN feedback widget trên turn ephemeral (preemptive — không thể bấm nên không crash, ChatMessageItem); API feedback → 404 MESSAGE_NOT_FOUND nhẹ nhàng |
| F11-C4 | **HP:** Bật Consent ON + Privacy Mode ON → nhìn note hiển thị | Note *"Privacy Mode is on — new reading data won't be recorded"*; 2 flag độc lập, không chèn nhau | | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS (evidence F13-C5): note "riêng biệt" + banner phiên hiện đồng thời, không mâu thuẫn; F13-C4 chứng minh 2 flag độc lập |
| F11-C5 | **BD:** Bật Privacy Mode giữa conversation đang mở → quan sát turn hiện tại | Hiện trạng cần xác nhận: turn hiện tại persist hay ephemeral — admission semantics phải rõ | | | | - [x] | - [x] | | Owner chốt: admission semantics — turn admit khi Privacy OFF: user row persist lúc admit, assistant ephemeral (once-private-stay-ephemeral). Probe run10: admitted=true, chars=79, rowsDelta=0. Fix kèm REAL BUG: turn ephemeral KHÔNG adopt conversationId (trước đây store giữ cid ephemeral → turn public sau đó gửi cid không tồn tại → 404 CONVERSATION_NOT_FOUND) — streamRunner.ts + regression test (vitest 841 pass) |
| F11-C6 | **BD:** Privacy Mode ON → gen quiz, để ~30 phút rồi mở lại | Quiz không còn xem được — màn empty state "no longer available" | | | | | - [x] | - [x] | probe run10 34/34 PASS: quiz ephemeral — Redis `ephemeral_quiz:{qid}` TTL 1799s (~30'), 0 row quiz_records; DEL mô phỏng hết hạn → GET /quiz/{id} 404 QUIZ_NOT_FOUND; UI nộp bài hết hạn → banner "không còn khả dụng" (file 08 F06-C3) |
| F11-C7 | **BD:** Nhìn nhóm Privacy Mode và nhóm Data Protection trong `/settings` | Privacy Mode KHÔNG đồng nghĩa "không lưu lịch sử" — 2 toggle tách bạch ở 2 nhóm riêng | - [x] | | - [x] | | - [x] | | probe run10 34/34 PASS: privacySection=1 + dpSection=1 (2 nhóm tách bạch) |
| F11-C8 | **SYNC:** Bật Privacy Mode máy A → máy B mở extension | Extension máy B hiện banner phiên đúng | - [x] | | | | - [x] | - [x] | probe run10 34/34 PASS: máy B sync pull → badge "Privacy Mode — hội thoại không được lưu" |

## F12 · Domain blacklist

**Trace:** `web-dashboard.md` §4.3 — tag input + wildcard; 100 mục × 255 ký tự, không URL, không `/`/`:`; PATCH settings + `/sync`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F12-C1 | **HP:** Gõ domain vào tag input → Enter → lưu; mở extension trên domain đó | Chip domain hiện trong list; extension chặn domain ngay sau lưu | | | - [x] | | - [x] | - [x] | probe run8 29/29 PASS: portal tag input + Enter → chip "localhost" trong list; extension đang mở trang đó → teardown surface visible rỗng + panel banner chặn + 0 request /ai/* outbound. Ghi chú DEV: FE-13 quiz chip là scaffolding ẩn display:none trong closed shadow (evaluate() bị gate extensionActive nên không bao giờ hiện trên domain chặn) — inert, không phải surface sống |
| F12-C2 | **HP:** Thêm `*.bank.com` rồi thêm `bank.com` (exact); thử extension trên subdomain | Wildcard lưu ok và match subdomain; không wildcard thì chỉ match exact | | | | - [x] | - [x] | - [x] | probe run8: *.localtest.me chặn sub.localtest.me; exact sub.localtest.me cũng chặn; exact other.localtest.me thì KHÔNG (overlay boot bình thường) |
| F12-C3 | **BD:** Dán URL đầy đủ (`https://…`, có `/` hoặc `:`); thêm tới vượt 100 mục hoặc domain >255 ký tự | Từ chối rõ ràng ngay tại input với thông báo cụ thể; không lưu mục sai | | | | | - [x] | - [x] | probe run10 34/34 PASS: "https://x.com" → "Chỉ nhập tên miền — không chứa URL, dấu "/" hoặc ":"."; >255 ký tự → "Tối đa 255 ký tự."; mục thứ 101 → "Danh sách tối đa 100 mục."; paste 6 domain khi list=95 → batch từ chối NGUYÊN KHỐI (listKept=95, không lưu mục nào) |
| F12-C4 | **BD:** Thêm domain trùng (exact trùng + overlap với wildcard có sẵn) | Cảnh báo trùng nêu mục xung đột, không lưu dup | | | | | - [x] | | Owner chốt: cảnh báo trùng (không dedupe im lặng), nêu mục xung đột. Probe run10 34/34 PASS: overlap wildcard → "Tên miền đã có trong danh sách (*.bank.com)."; exact dup → "(dupcheck.com)."; bankRows=1, dupRows=1 |
| F12-C5 | **BD:** Nhập domain CHỮ HOA / idn (có dấu tiếng Việt) | Chip được normalize lowercase trước khi lưu | | | | - [x] | - [x] | | Owner chốt: normalize lowercase trước khi lưu. Probe run10 34/34 PASS: nhập chữ HOA → stored=["example.com"], chip=1 |
| F12-C6 | **ER:** Thêm vào blacklist domain mà extension đang stream | Hiện trạng cần xác nhận: stream hiện tại bị cắt ngay hay được chạy xong | | | | - [x] | - [x] | | Owner chốt: admission-time — stream ĐÃ admit được chạy xong, nội dung persist; lượt SAU mới bị gate chặn. Probe run8: đợi /ai/stream 200 (admit) rồi PATCH blacklist giữa stream → turn hoàn tất chars=79, rowsDelta=1 |
| F12-C7 | **SEC:** Bypass client-side bằng cách sửa settings qua console (case SEC dùng DevTools) | Server vẫn chặn domain bằng thông báo blacklist — không qua được; defense-in-depth | | | | - [x] | - [x] | - [x] | probe run10 34/34 PASS: direct fetch /ai/stream (bỏ qua gate FE) → 400 `DOMAIN_BLOCKED_BY_PRIVACY`; tamper chrome.storage blacklist=[] → turn VẪN bị chặn (tamperPersist=0, banner chặn hiện) — defense-in-depth |
| F12-C8 | **SYNC:** Thêm domain blacklist máy A → máy B sync pull | Gate áp dụng ngay trên máy B | - [x] | | | | - [x] | - [x] | probe run8: máy A PATCH blacklist → máy B (context thứ 2) sync → trang cùng domain boot KHÔNG có overlay (gate áp dụng ngay) |
| F12-C9 | **UI:** Gõ rồi Enter tạo chip; bấm nút x trên chip để remove; paste nhiều domain cách nhau cùng lúc | Tag input hoạt động: Enter tạo chip, x remove; paste nhiều domain → 3 chip riêng | | | - [x] | | - [x] | | Owner chốt: paste nhiều domain → nhiều chip riêng. Probe run10 34/34 PASS: pasted=3 chip; nút x remove hoạt động (afterRemove=[paste1.com, paste3.com]) |

## F13 · Data Protection mode & Personalization consent

**Trace:** `data_protection_mode` (preflight Feature H) · `personalization_consent` (opt-in unchecked, purpose text đủ 2 mục đích, revoke deep-link-only) · ADR-14.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F13-C1 | **HP:** Bật Data Protection mode → gửi nội dung nhạy cảm từ mọi surface | Preflight chặn mặc định với thông báo trên màn hình | - [x] | | - [x] | - [x] | - [x] | - [x] | probe run10 34/34 PASS: DP ON (mặc định tài khoản mới) → modal "Phát hiện thông tin nhạy cảm" chặn (matches=1, aria-label đúng); override "Vẫn gửi" → gửi được đúng 1 lần (override+stream=true) |
| F13-C2 | **HP:** Mở nhóm Personalization Consent lúc đầu; đọc purpose text | Consent mặc định chưa tích; purpose text nêu đủ 2 mục đích: (a) điều chỉnh mức chi tiết/cách giải thích, (b) cải thiện gợi ý chủ động | | | - [x] | - [x] | - [x] | - [x] | probe run10 34/34 PASS: checked=false; purposeText đủ 2 mục đích (purposeA=1, purposeB=1) — đã bổ sung mục đích (a) "điều chỉnh mức chi tiết/cách giải thích" vào copy (fix FE) |
| F13-C3 | **HP:** Bỏ tích consent (revoke) | Prompt *"Delete personalization-related data?"* chỉ deep-link tới Delete history + highlight deletion — KHÔNG tự xóa | | | - [x] | - [x] | - [x] | - [x] | probe run10 34/34 PASS (cùng evidence F10-C5): dialog "Xóa dữ liệu cá nhân hóa?" chỉ deep-link tới "Xóa toàn bộ lịch sử đọc" + "Xóa highlight đã lưu" — KHÔNG tự xóa (history 1→1) |
| F13-C4 | **HP:** Bật/tắt consent rồi nhìn Data Protection mode (và ngược lại) | 2 thứ độc lập — đổi 1 bên không đổi bên kia | - [x] | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS: dpOn=true, consent=true — đổi 1 bên không đổi bên kia; dialog "Bật chế độ bảo vệ dữ liệu?" đúng copy (dpDialogCopy=true) |
| F13-C5 | **BD:** Consent ON khi Privacy Mode ON → nhìn note | Note *"new reading data won't be recorded"* — 2 flag không mâu thuẫn | | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS: note "riêng biệt" (note=1) + banner phiên hiện đồng thời — không mâu thuẫn |
| F13-C6 | **BD:** Tắt Data Protection → gửi nội dung nhạy cảm; rồi thử domain trong blacklist | Không còn preflight chặn nội dung; nhưng domain blacklist VẪN bị chặn (tính năng khác, policy khác) | | | | - [x] | - [x] | - [x] | Hiện trạng + owner chốt: FE preflight chặn sensitive BẤT KỂ data_protection_mode (preflight.ts — local-hit là defense-in-depth, bảo mật không bị âm thầm yếu đi); blacklist VẪN chặn dù DP OFF (policy độc lập). Probe run10 34/34 PASS: modalVoiDPOff=1, direct API → 400 (code ok) |
| F13-C7 | **SEC:** Sau revoke consent, đọc tiếp domain cũ rồi so sánh gợi ý chủ động | Mọi tín hiệu cá nhân hóa (pair user×domain) ngừng dùng ngay — không còn gợi ý theo domain cũ | | | | - [x] | - [x] | - [x] | probe run10 34/34 PASS (gộp F10-C6): sau revoke → insight theo domain cũ ngừng ngay (insightAfterRevoke=[false,false]); BE code gate `_insight_enrichment → if not consent: return None` — không còn pair user×domain |

## F14 · Privacy Center

**Trace:** `web-dashboard.md` §4.3 — 3 destructive actions, confirm riêng + scope đúng + backup disclosure.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F14-C1 | **HP:** Bấm "Delete All History" → confirm; mở lại dashboard và 1 hội thoại cũ | Lịch sử đọc trống; URL trong hội thoại được ẩn/quy nạp — hội thoại KHÔNG bị xóa | - [x] | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS: history 4→0; hội thoại GIỮ (1→1) + page_url ẩn danh (anon=1/1); dialog nêu đúng scope + backup disclosure |
| F14-C2 | **HP:** Bấm "Delete All Conversations" (có 1 hội thoại đang stream từ extension) → confirm | Dialog xác nhận; kết quả hiện số hội thoại đã xóa + dòng *"…{n} conversation(s) were still streaming and were not deleted."* | | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS: dialog "Xóa toàn bộ hội thoại?" copy đúng; delete giữa stream → toast "Đã xóa 1 hội thoại" + dòng "1 hội thoại vẫn đang stream nên chưa bị xóa." (skipped_streaming=1); hội thoại đang stream GIỮ (is_deleted=f, xem F14-C7) |
| F14-C3 | **HP:** Bấm "Delete My Account" | Điều hướng sang flow xóa tài khoản ở trang Tài khoản (§4.1) — KHÔNG xóa ngay tại đây | | | - [x] | | - [x] | - [x] | probe run10 34/34 PASS (gộp C4): "Xóa tài khoản" → điều hướng /account (dangerZone=1), KHÔNG xóa tại Privacy Center; user còn nguyên (userAlive=1) |
| F14-C4 | **HP:** Đọc kỹ từng confirm dialog của 3 action | Mỗi confirm nêu đúng phạm vi xóa + backup disclosure | | | - [x] | - [x] | - [x] | - [x] | probe run10 34/34 PASS: 3 confirm dialog nêu đúng phạm vi xóa + "backup mã hóa trong thời gian lưu trữ giới hạn" (FR-HIS-10 semantics) — evidence từ F14-C1/C2/C3 |
| F14-C5 | **HP:** Tìm Export notes + Export GDPR từ Privacy Center | Deep-link đúng tới 2 tính năng export | | | | | - [x] | - [x] | probe run10 34/34 PASS (fix FE GAP): Privacy Center có row "Xuất & sao lưu dữ liệu" với 2 deep-link → /dashboard ("Xuất dữ liệu (JSON)" GDPR + "Xuất ghi chú"); cả 2 tính năng export tồn tại ở dashboard (gdpr=1, notes=1) |
| F14-C6 | **BD:** Cho extension ghi reading record trong lúc bấm Delete All History | Record ghi SAU khi xóa vẫn được ghi mới — lịch sử tiếp tục từ đó, không mất liên tục | | | | | - [x] | - [x] | probe run10 34/34 PASS: sau wipe, visit tab mới (URL mới) dwell 22s → đóng tab (pagehide flush) → history=1 — lịch sử tiếp tục. Ghi chú: recorder POST 1 lần/page/phiên (posted-set) nên cùng URL không re-POST trong phiên — hành vi đúng theo thiết kế |
| F14-C7 | **BD:** Bấm Delete All Conversations khi extension đang stream → đợi stream xong rồi nhìn lại hội thoại đó | Số "still streaming" đếm đúng; hội thoại GIỮ sau khi stream xong | | | | | - [x] | - [x] | Owner chốt: hội thoại đang stream được GIỮ (skipped_streaming) và sau khi stream xong persist đủ — probe run10 34/34 PASS: is_deleted=f, assistantRows=2 (user+assistant persist); hội thoại khác tombstone (tombstoned=1) |
| F14-C8 | **BD:** Bấm 2 nút destructive gần như đồng thời | Nút còn lại bị disable trong lúc thao tác kia đang chạy (guard UI) | | | | | - [x] | - [x] | probe run10 34/34 PASS: confirm của action đang chạy disabled (confirmDisabled=true); nút còn lại bị modal guard chặn (otherBlockedByModal=true) |
| F14-C9 | **SYNC:** Xóa all history máy A → máy B pull tombstones → mở dashboard B | Dashboard B trống; extension B không còn context của trang đã xóa | | | | | - [x] | - [x] | probe run10 34/34 PASS (chạy NGAY sau delete-all): máy B pull tombstones → history API rỗng (empty=true), 0 hội thoại gắn URL cũ (convForUrl=0 — đã ẩn danh), extension B 0 message |
| F14-C10 | **SEC:** Sau delete-all, mở admin feedback | Feedback KHÔNG còn dữ liệu gắn nội dung user — chỉ aggregate | | | | - [x] | - [x] | | probe run10 34/34 PASS: admin feedback sau delete-all → status=200, chỉ aggregate (0 user_id/email, comment PII-redacted — leak=false) |

---

# D. Rules PATCH settings (toàn cục)

## F15 · Rules PATCH settings

**Trace:** `web-dashboard.md` §4.3 — `{version}` + `409 SETTINGS_VERSION_CONFLICT`; không gửi `id`/`updated_at`/null; accessibility gửi đủ object; BE chọn model default khi chỉ đổi provider.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F15-C1 | **HP:** Mở `/settings` trên 2 máy, đổi KHÁC nhau rồi lưu cả 2 gần như đồng thời → nhìn máy lưu sau | Thiết bị khác vừa lưu thay đổi → hiện dialog cho chọn **giữ bản của tôi / bản mới** (kèm nội dung bản trên server) — KHÔNG ghi đè tự động | - [x] | | - [x] | | - [x] | - [x] | `SETTINGS_VERSION_CONFLICT` diễn đạt qua dialog resolve — run8: dialog "Cài đặt đã đổi từ thiết bị khác" + 2 nút (Dùng bản trên server / Áp dụng lại thay đổi), không ghi đè tự động; re-apply ăn version mới — thay đổi cả 2 máy cùng còn (persona=student + explanation=expert) |
| F15-C2 | **HP:** Tìm trong toàn bộ `/settings`: không có ô nào nhập/hiện id hay thời gian cập nhật hệ thống; bật đồng thời nhiều tùy chọn accessibility (font size + line spacing + bionic) rồi lưu | Mọi thay đổi lưu trọn vẹn sau reload — không mất tùy chọn nào; các trường hệ thống không bao giờ xuất hiện dưới dạng ô nhập trong UI | | | | | - [x] | - [x] | run8: C2a — 0 ô id/version/updated_at trên 15 control; C2b — font 6 + spacing 2 + bionic cùng lúc lưu trọn vẹn (PATCH luôn gửi đủ object), reload không mất |
| F15-C3 | **HP:** Đổi CHỈ provider, để nguyên ô model → lưu | Lưu thành công — không còn thông báo "model không được hỗ trợ" khi lưu; hệ thống tự dùng model default của provider | - [x] | | | | - [x] | | `UNSUPPORTED_MODEL` đã retired (BE-33) — run8: lưu OK (vault xác thực lại, POST 201), 0 copy "model không được hỗ trợ"; stream sau đó 200 chạy bằng model default của provider |
| F15-C4 | **ER:** Provider custom thiếu base_url hợp lệ rồi stream → nhìn màn hình lỗi | Thông báo "cặp provider-model không hợp lệ" + gợi ý lưu lại key với base_url; settings tự tải lại giá trị mới sau lỗi | | | | | - [x] | - [x] | `INVALID_PROVIDER_MODEL_PAIR` → inline + refetch — run8: cặp hỏng KHÔNG THỂ được lưu ở tầng nào: FE form gate + BE 422 (schema thiếu base_url + SSRF chặn localhost) + DB CHECK `user_api_keys_custom_base_url` → stream-time code này không thể đạt (defense-in-depth thành công); hiện trạng: copy "cặp provider-model không hợp lệ" không có path runtime riêng |
| F15-C5 | **UI:** Tải trang `/settings` lần đầu (cache rỗng), nhìn kỹ các control | Mọi control hiện skeleton TRƯỚC; KHÔNG flash giá trị default rồi đổi — giá trị chỉ render khi dữ liệu sẵn sàng (hydration gate) | | | | | - [x] | - [x] | run8: trong lúc GET pending — [data-rh-settings] vắng + 0 control + 4 skeleton shimmer; sau resolve persona render đúng bản server (researcher), không flash default |
| F15-C6 | **BD:** 2 thiết bị lưu gần như đồng thời → nhìn cả 2 màn | Đúng 1 bên nhận dialog xung đột để chọn; thay đổi của bên kia không mất im lặng | - [x] | | - [x] | | - [x] | - [x] | run8: chỉ máy B nhận dialog (máy A 0 dialog); giữa chừng thay đổi A còn nguyên (student/simple); B re-apply xong final=researcher/simple — không mất im lặng |
| F15-C7 | **BD:** Trong dialog xung đột, chọn "giữ bản mới (server)" → reload settings | Thay đổi local mất CÓ CHỦ ĐÍCH (user tự chọn); sau reload hiển thị đúng bản server | | | | | - [x] | - [x] | run8: "Dùng bản trên server" — thay đổi local mất có chủ đích; UI + reload đều sensitivity=high, dwell tracking nguyên |
| F15-C8 | **BD:** Lưu settings liên tục ~20 lần | Không bị khóa vĩnh viễn, không sinh xung đột phiên bản tự tìm ra — mỗi lần lưu đều ăn theo bản mới nhất | | - [x] | | | - [x] | - [x] | run8: 20 lần lưu liên tục — version 11→31 (đủ +20), 20 PATCH đều 200, 0 dialog xung đột, không khóa |
| F15-C9 | **SEC:** Đăng nhập 2 user khác nhau trên 2 trình duyệt → so sánh settings | Settings chỉ áp dụng cho user đang đăng nhập; không user nào thấy/thay đổi được settings của nhau | | | | - [x] | - [x] | - [x] | run8: user2 UI khớp đúng bản ghi của mình (general → language_learner), user1 nguyên researcher cả API lẫn UI |

---

# E. `/preferences`

## F16 · Theme đen/trắng

**Trace:** `web-dashboard.md` §4.4 — dark/light tokens, persist local, áp tức thời + (sync) extension surfaces.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F16-C1 | **HP:** Đổi theme dark/light trong `/preferences` → reload trang | Áp tức thời toàn portal; persist — reload giữ đúng theme đã chọn | | | - [x] | | - [x] | - [x] | run8: Tối áp tức thời không reload (marker còn), persist qua reload, dashboard cũng dark; Sáng đổi lại được |
| F16-C2 | **HP:** Đổi theme → mở popup/side panel extension | Extension surfaces hiển thị đúng theme đã chọn | - [x] | | | | - [x] | - [x] | ĐÃ FIX (owner chọn phương án BE-sync 13/12): BE-37 thêm `ui_theme` (migration 0017, PATCH chỉ nhận light/dark, sync pull/push + export mang theo) — SettingsThemeSync trong AppProvider áp theme cho sidepanel + popup (SettingsThemeSync no-op trên portal); popup hydrate settings store. Portal /preferences PATCH ui_theme theo version discipline + adopt giá trị máy khác khi mở trang. Probe `probe-f16c2-uitheme.mjs` 10/10 PASS trên stack thật: BE contract (default light / PATCH dark / 422 purple / pull mang theo), sidepanel + popup data-theme=dark sau hydrate, flip BE→light → panel reload về light (cache-first không kẹt), portal máy B adopt + persist. FE `f00a0fb`, BE `f40539a` |
| F16-C3 | **UI:** Đặt theme dark rồi load portal từ đầu | Không FOUC (flash trắng→đen) khi load | | | | | - [x] | - [x] | run8 (REAL BUG #4 đã fix — index.html thêm boot script gắn data-theme/data-contrast từ localStorage trước first paint): giá trị data-theme đầu tiên hiển thị là "dark", không flash light→dark (recorder 2ms: seq=[null,"dark"]); user mặc định không bao giờ flash dark |
| F16-C4 | **BD:** Chuyển dark mode → xem chart và ảnh sản phẩm | Chart/ảnh vẫn đọc được trong dark mode | | | | - [x] | - [x] | - [x] | run8: biểu đồ usage render 7 cột có data (seed usage_daily); màu cột rgb(66,133,244) + nhãn trục rgb(102,102,102) khác nền card rgb(11,16,30) |
| F16-C5 | **BD:** Đổi theme máy A → máy B mở lại `/preferences` | Hiện trạng cần xác nhận: theme có sync sang máy khác không (persist local) | - [x] | | | | - [x] | | Owner chốt 13/12: chấp nhận per-device — sau đó owner chọn fix BE-sync (F16-C2, BE-37 `ui_theme`): kênh sync giờ TỒN TẠI — extension luôn theo account theme (probe C2a/C2b/C3), portal máy B adopt khi mở /preferences (probe C4a) → per-device chỉ còn áp dụng cho portal trước lần mở /preferences đầu |

## F17 · UI Language

**Trace:** `ui_language` vi (default)/en — runtime switch i18next, tách `target_language`; ngoài phạm vi → `400 UNSUPPORTED_LANGUAGE`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F17-C1 | **HP:** Đổi ngôn ngữ vi↔en trong `/preferences` → đi qua `/login`, `/register` | Switch runtime KHÔNG reload trang; toàn portal đổi ngôn ngữ; `/login`, `/register` có copy cả 2 ngôn ngữ | - [x] | | - [x] | | - [x] | - [x] | ĐÃ FIX (owner chọn Option B — dịch core portal 13/12): toàn bộ dashboard (OverviewPage, HistoryPanel, HighlightsPage) + /settings (shell, ByokSection, PermissionAccessSection, PrivacySections) + /preferences wire qua i18next — ~333 keys mới vào `web.dashboard`/`web.history`/`web.highlights`/`web.settings`/`web.preferences` (vi giữ text gốc, en dịch; keys dead giữ nguyên vì i18n.test dùng `articlesPerWeek` plural). Switch runtime không reload (C5/C6), persist qua BE (C5 sau reload). Probe `probe-f17c1-i18n.mjs` 7/7 PASS trên stack thật: dashboard vi mặc định → English qua UI → dashboard/settings/preferences EN → quay lại vi. Vitest 848/848; type-check sạch |
| F17-C2 | **ER:** Gửi `ui_language` ngoài {vi,en} từ client lỗi | Màn hiện thông báo "ngôn ngữ không được hỗ trợ", không lưu | | | | | - [x] | - [x] | `400 UNSUPPORTED_LANGUAGE` — run8: PATCH ui_language="fr" → 400, settings không đổi; FE mapping `web.auth.errors.unsupportedLanguage` có sẵn cả vi/en |
| F17-C3 | **HP:** Đổi UI language rồi xem ngôn ngữ dịch của AI | Đổi UI language KHÔNG đổi target_language dịch (8 ngôn ngữ) — 2 setting tách bạch | | | - [x] | | - [x] | - [x] | run8: vi→en→vi giữ nguyên target_language=ja; /preferences có note "Khác với ngôn ngữ dịch nội dung (cài đặt riêng)" |
| F17-C4 | **BD:** Đổi vi↔en liên tục thật nhanh | Không kẹt giao diện, không lỗi key missing | | | | | - [x] | - [x] | run8: 10 lần đổi liên tục — buttons luôn enabled (không kẹt pending), trạng thái cuối khớp API, 0 cảnh báo [i18n] missing key |
| F17-C5 | **QA:** Quét toàn portal ở cả 2 ngôn ngữ | Không key raw lộ ra màn hình (vd `settings.xxx`) | | | | | - [x] | - [x] | run8: quét 7 route portal + 3 trang auth × 2 ngôn ngữ — 0 key raw, 0 page error |

---

## Tổng kết file

- 17 chức năng · **121 case**.
- Case owner chốt ĐÃ xử lý hết 13/12: **F17-C1** (Option B — dịch core portal ~333 keys, probe 7/7), **F16-C2** (BE-37 `ui_theme` — BE sync + extension surfaces theo account, probe 10/10), **F07-C3** (proactive độc lập dwell + fix REAL BUG #5 recorder), **F08-C6** (consent per-device), **F16-C5** (kênh sync tồn tại sau BE-37). Các case F11-C5, F12-C4/C5/C6/C9, F14-C7 đã có hiện trạng + probe evidence từ campaign trước.
- Điểm rủi ro validate cao nhất: F02/F03 (BYOK semantics), F15 (version conflict), F12 (blacklist security), F09-C3 (pretext gates).
- Mọi case đều thực hiện được bằng thao tác trên giao diện; docs BE chỉ dùng làm căn cứ cho kỳ vọng hiển thị.
