# Biên bản quyết định owner — 14/12/2026

Owner **ACCEPT ALL** 23 quyết định theo khuyến nghị (bảng decision sheet gửi 14/12).
Các quyết định này là cơ sở để batch-test extension trên Chrome thật (files 01/02/03/10)
và sửa code chỗ hiện trạng lệch quyết định. Khi tick từng case trong checklist, ghi
referencing về biên bản này.

## Kết quả test batch-1 (14/12, probe `probe-batch1-decisions.mjs` — 9/9 PASS live)

| # | Case | Kết quả trên stack thật | Hành động |
|---|---|---|---|
| 1 | F01-C5 | ✅ PASS (không cần sửa) — master OFF → mark biến mất, ON → quay lại | none |
| 2 | F03-C3 | ✅ implement + unit test (live không tái hiện được build-thiếu-env) | FE fix `isPortalConfigured` |
| 3 | F03-C7 | ✅ PASS sau fix — popup FOCUS tab portal cũ (1 tab trước = 1 tab sau) | FE fix `openPortal` |
| 4 | F01-C6 | ✅ PASS sau fix — blacklist `example.org` chặn cả `www.` (trước đó lọt) | FE fix `stripHostVariants` |
| 5 | F01-C10 | ✅ PASS sau fix — không có cache → zero surfaces (trước đó fail-OPEN ❌) | FE fix fail-closed ×3 chỗ |
| 6 | F03-C4 | ✅ PASS (không cần sửa) — reload → mark re-attach | none |
| 7 | F04-C15 | ✅ PASS sau fix — scroll → menu ẩn (trước đó menu thành ghost đè nội dung) | FE fix scroll listener |
| 9 | F06-C15 | ✅ PASS (không cần sửa) — offline highlight: không mark, không row DB | none (no-queue xác nhận) |
| 23 | F03-C1 | ✅ PASS live API — token cũ replay trong 30s → cùng pair (TTL redis `ex=30`) | none (grace xác nhận) |

FE commit `578c8b5` (877/877 tests, lint + type-check sạch).

## Kết quả test batch-2 (14/12, probe `probe-batch2-decisions.mjs` — 12/12 PASS live, AI key thật Gemini 3.1)

| # | Case | Kết quả trên stack thật | Hành động |
|---|---|---|---|
| 8 | F06-C8 | ✅ PASS (không cần sửa) — FE clamp 10.000 (`maxLength`), BE không 422; emoji/RTL nguyên vẹn | none |
| 10 | F06-C16 | ✅ PASS (không cần sửa) — Privacy Mode ON → highlight vẫn lưu (+1 row DB) | none |
| 13 | F11-C9 | ✅ PASS sau fix — highlight tại `url#section` lưu KHÔNG fragment; reload re-attach | FE fix `pageKey()` |
| 14 | F16-C12 | ✅ PASS (không cần sửa) — 2 stream giữ lease → quiz 200; stream thứ 3 = 429 | none |
| 15 | F17-C5 | ✅ PASS (không cần sửa) — Clear giữa stream → hủy + partial assistant LƯU trên BE | none |
| 18 | F03-C10 | ✅ PASS sau fix — đổi provider sau lỗi: alert xóa, key giữ, focus ô key | FE fix `ByokSection` |
| 21 | F04-C5 | ✅ PASS (không cần sửa) — offline Send vẫn bấm → preflight banner lỗi rõ, không lưu | none |
| — | F-MODEL-1 | ✅ E2E live: key thật vào vault → mirror `default_model=gemini-3.1-flash-lite-preview` → chat extension dùng đúng model 3.1 (`model_used` DB) | PR #62 |

Probe dùng tài khoản test `fb2-073124@readhead.test` (giữ lại — có key Gemini thật
trong vault để chạy lại). **Còn lại (batch-3, không cần AI key):** F07-C14 (cooldown
90s sau dismiss), F09-C5 (cap 2 chip/24h), file 03 (wizard Back, F02-C8, F06-C17),
file 10 (F03-C8 — N/A với no-queue, F08-C8).

## File 01 — Popup

| # | Case | Quyết định |
|---|---|---|
| 1 | F01-C5 | TẮT extension → mark highlight biến mất khỏi trang (data vẫn trên BE; bật lại + reload → màu quay lại) |
| 2 | F03-C3 | Config thiếu địa chỉ portal → nút bị vô hiệu hóa (KHÔNG mở trang dự phòng) |
| 3 | F03-C7 | Đã có tab portal cùng origin đang mở → FOCUS tab cũ, không mở tab mới |

## File 02 — In-page

| # | Case | Quyết định |
|---|---|---|
| 4 | F01-C6 | Domain gate normalize: hostname thuần (lowercase + strip `www.`, bỏ scheme + port) |
| 5 | F01-C10 | Gate offline: cache-first; KHÔNG có cache → KHÔNG chạy (fail-closed, đúng tinh thần privacy F13) |
| 6 | F03-C4 | Mark mồ côi: re-attach khi text còn khớp; không khớp → popover muted (FE-19) |
| 7 | F04-C15 | Bubble ẨN ngay khi selection trôi khỏi viewport vì scroll |
| 8 | F06-C8 | Note cap theo BE schema (10.000 ký tự); lỗi 422 hiển thị đúng vào ô note |
| 9 | F06-C15 | **No-queue** (§3.4 thắng): offline → toast lỗi, KHÔNG mark, KHÔNG outbox. ADR-07 ghi superseded cho highlights MVP — nhất quán F06-C4 |
| 10 | F06-C16 | Privacy Mode: highlight VẪN lưu đầy đủ; label chỉ là tag trạng thái (explicit action ≠ tracking) |
| 11 | F07-C14 | Cooldown 90s chip dwell tính từ lúc DISMISS |
| 12 | F09-C5 | Cap 2 chip/domain/24h theo GIỜ MÁY (local midnight) |
| 13 | F11-C9 | URL normalize: bỏ fragment, giữ nguyên query (`?utm=x` → KHÁC URL; `#frag` → CÙNG URL) |
| 14 | F16-C12 | Quiz gen KHÔNG tính vào giới hạn 2 stream (cap riêng của quiz) |
| 15 | F17-C5 | Clear khi đang stream → HỦY stream rồi Clear (phần đã render được lưu an toàn) |

## File 03 — Onboarding/PDF

| # | Case | Quyết định |
|---|---|---|
| 16 | F01-C6 | Wizard CÓ Back cho bước cấu hình (giữ dữ liệu); KHÔNG Back sau handoff-login |
| 17 | F02-C8 | Kết nối đến khi wizard ở bước khác → bỏ qua im lặng; user về bước Đăng nhập sẽ thấy đã-auth |
| 18 | F03-C10 | Sau lỗi BYOK đổi provider → xóa lỗi, GIỮ key đã nhập, focus ô key |
| 19 | F06-C17 | PDF chat: KHÔNG citation pills — chỉ badge nguồn "PDF: tên file" |

## File 10 — Cross-cutting + chính sách

| # | Case | Quyết định |
|---|---|---|
| 20 | F03-C8 | Offline có hàng đợi → Logout: XÓA queue có chủ đích (tokens đã revoke, không thể sync) + info rõ trong panel |
| 21 | F04-C5 | Offline composer: cho bấm Send → toast lỗi rõ (KHÔNG disable — `navigator.onLine` không đáng tin) |
| 22 | F08-C8 | Sự kiện portal khi offline: BỎ, không retry nền (best-effort; retry bounded 2 lần của F08-C2 là đủ) |
| 23 | F03-C1 | Refresh token: **sliding grace ~30s** — `cached_pair` trả cùng pair trong grace (chống race nhiều tab). Ghi ADR chốt |

## Bug báo kèm 14/12 — F-MODEL-1 (model trên key BYOK bị bỏ đi)

**Hiện tượng owner:** cấu hình key Gemini với model "flash 3.1" → extension vẫn hiện 3.5.

**Root cause (code-audit 14/12):** trường `model` trên form key BYOK chỉ là
**probe model** — dùng thử key lúc lưu rồi bị vứt (`UserApiKey` KHÔNG có cột
model). AI calls dùng `settings.default_model`, vốn bị seed sẵn
`gemini-3.5-flash-lite` khi tạo profile và KHÔNG có UI nào trên portal để đổi.

**Fix đã apply 14/12:**
- BE `api_key_service.store`: lưu key ACTIVE kèm `model` → mirror vào
  `settings.default_provider`/`default_model` (cùng transaction + lock như
  key removal). Key inactive hoặc không có model → không đụng default.
- FE `ByokSection`: label đổi thành "Model mặc định cho AI (tùy chọn)" + hint
  giải thích rõ.

**Verify:** BE integration tests mới `tests/integration/test_key_model_default.py`
(4 case — chạy khi Docker Desktop bật lại); FE type-check/lint/tests sạch.

**Việc còn lại cho owner:** bật Docker Desktop → stack lên → BE restart (nếu
không có `--reload`) → **lưu lại key Gemini với model 3.1** một lần → extension
(sau khi sync settings) sẽ hiện đúng model đó.
