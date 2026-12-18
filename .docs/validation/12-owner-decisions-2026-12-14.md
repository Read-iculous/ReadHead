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

## Kết quả test batch-3 — phần API (14/12, probe `probe-batch3-api.mjs` — 8/8 PASS live)

| # | Case | Kết quả trên stack thật | Hành động |
|---|---|---|---|
| — | F03-C6 | ✅ PASS (không cần sửa) — logout phiên A → A 401 + refresh 401; phiên B (extension) vẫn sống 200 | none |
| — | F03-C7 | ✅ PASS (không cần sửa) — client-abort giữa stream → partial assistant LƯU (~1.5k ký tự) + lease nhả ngay (bind + stream 2 = 200, không 429) | none |
| — | F03-C8 | ✅ PASS (không cần sửa) — admin suspend giữa stream → error `USER_SUSPENDED` ngay tại mốc (+3.0s), 0 token sau (per-chunk revocation) | none |
| — | F09-C5 (file 02) | ✅ PASS (không cần sửa) — cap 2 insight/domain: Redis `insight_cap:{uid}:{domain}` INCR + TTL 86400s **trượt từ lần đầu**; lần 3 mất insight | ⚠ MISMATCH #12 — xem bảng dưới |
| — | F09-C1 (file 07) | ✅ PASS API — `auto_quiz_enabled` default `false` (DB) + PATCH bật được qua settings (bật tạm để Chrome probe verify hành vi gen) | none |
| — | F04-C7 (BE) | ✅ PASS (không cần sửa) — prompt ~2200 UTF-8 bytes → HTTP 422 `VALIDATION_ERROR field=user_prompt` (giới hạn BE là 2000 **BYTE**, tiếng Việt 2 bytes/ký tự) | ⚠ ghi chú FE slice theo chars |

## Kết quả test batch-3 — Chrome (14/12, probe `probe-batch3-chrome.mjs` — 11/11 PASS live, Playwright + dist-extension)

| # | Case | Kết quả trên stack thật | Hành động |
|---|---|---|---|
| — | F07-C14 | ✅ PASS live (C1) — chip dwell hiện sau 28s → dismiss (Escape) → ở 89s VÀ 91s KHÔNG tái hiện | ⚠ MISMATCH #11 — cooldown thật là 5 phút từ dismiss |
| — | F04-C1 | ✅ PASS (không cần sửa) — offline đang soạn → nháp nguyên + autosave vẫn chạy ngầm | none |
| — | F04-C3 | ✅ PASS (không cần sửa) — online lại → KHÔNG auto-send (0 POST `/ai/stream`, 0 conversation) | none |
| — | F04-C6 | ✅ PASS (không cần sửa) — 2 tab 2 nháp → chuyển A↔B không trộn | none |
| — | F04-C7 | ✅ PASS **SAU FIX** (C5) — BE 422 BYTE-limit rõ ràng + composer GIỮ nguyên + 0 message lưu | **BUG mới F04-C7** — xem dưới |
| — | F09-C1 (file 07) | ✅ PASS live (C8) — auto-quiz TỰ gen đúng 1 lần/bài (dwell 48s + 6000 từ + scroll đáy); reload đủ điều kiện lần 2 → KHÔNG gen thêm | none |
| — | F09-C2 | ✅ PASS (không cần sửa) — 30 nav nhanh <10s: 0 row, 0 toast, bỏ qua êm theo ngưỡng | none |
| — | F09-C3 | ✅ PASS (không cần sửa) — 8 trang chậm liên tục → đúng 8 row unique, SW sống nguyên 120s stress | none |
| — | F09-C6 | ✅ PASS (không cần sửa) — payload `/reading/history` CHỈ `page_title,page_url,reading_time_seconds` | none |
| — | F04-C8 | ✅ PASS (không cần sửa) — blacklist → overlay fail-closed KHÔNG mount, draft còn; gỡ → mount lại + chip quay lại + draft nguyên | none |
| — | F04-C2 | ✅ PASS (không cần sửa) — đóng tab có nháp → mở lại cùng URL → draft khôi phục | none |

## Bug mới phát hiện batch-3 — F04-C7 (composer mất nháp trước khi biết stream start)

**Hiện tượng (probe C5, chạy 3 lần tái hiện):** gửi prompt vượt giới hạn BE
(2000 UTF-8 **BYTE** — tiếng Việt ~2 bytes/ký tự nên ~1500 ký tự là vượt) →
BE trả 422 `VALIDATION_ERROR field=user_prompt` đúng luật, NHƯNG ô soạn bị
XÓA SẠCH và nháp persistent đã bị `deleteDraft` — prompt mất hoàn toàn
(không message, không draft).

**Root cause:** `PromptInputBox.submit()` gọi `onSubmit(text)` rồi
`setDraft("")` + `deleteDraft(pageUrl)` NGAY LẬP TỨC, trước khi biết turn có
start. Mọi path "không gửi được" đều mất nháp: preflight block (sensitive /
offline / blacklist), master OFF, BE 422, busy (429). Lỗi còn phá luôn
FE-16 "Edit & Remove" (edit range trỏ vào composer đã rỗng).

**Fix đã apply 14/12:**
- `streamRunner.runTurn` giờ trả `boolean` — true CHỈ khi stream chấp nhận
  (event `start` từ BE); false cho master-off / preflight-block / handshake-error.
- `PromptInputBox.submit`: chỉ `setDraft("")` + `deleteDraft` khi `onSubmit`
  resolve true — turn bị chặn giữ nguyên composer + nháp để user sửa và gửi lại.
- `SidePanelApp.handleSubmit` trả kết quả `runTurn` cho composer.

**Verify:** +6 unit tests (3 return-contract `streamRunner.test.ts`, 3
draft-consumption `PromptInputBox.test.tsx` mới) — **892/892 PASS, lint +
type-check sạch**; live probe C5 sau fix: `422=true composerLen=1680
convRows=0`. dist-extension đã rebuild.

## 2 insight thiết kế ghi nhận từ batch-3 (không phải bug)

1. **Settings không lan real-time tới extension**: sync engine chỉ pull lúc
   boot (`initSyncEngine` chỉ mount ở SidePanelApp → `runLeaderCycle` chạy
   boot + online/offline). Thay đổi settings từ portal/API chỉ tới extension
   khi sidepanel boot lại hoặc online-event. Probe dùng helper reload-sidepanel
   để force pull. Owner có thể muốn periodic pull dài hạn — hiện trạng không
   vi phạm acceptance nào.
2. **Dwell là per-paragraph** (`DwellTracker.setActiveParagraph` reset
   `dwellSeconds=0` khi đổi đoạn) + auto-quiz evaluate chỉ chạy trên
   scroll-event + boot. Người đọc cuộn nhanh qua nhiều đoạn ngắn có thể khó
   đạt dwell ≥45s trên MỘT đoạn — đúng thiết kế FE-10/FE-36 (chống gợi ý ở
   đoạn chưa đọc kỹ), ghi lại để làm rõ khi cần.

## Bug mới sau merge PR #62 — F-MODEL-1 follow-up (14/12, owner report)

**Hiện tượng:** owner add key Gemini kèm model `gemini-3.1-flash-lite-preview`
trên portal (03:12) — BE mirror đúng (`settings.default_model`, DB xác nhận) —
nhưng side panel vẫn hiển thị VÀ gọi `gemini-3.5-flash-lite`.

**Root cause (3 tầng, toàn FE):**
1. `adoptServerDefault` thua MỌI pick đã persist — kể cả pick chỉ là bản sao
   của default CŨ hoặc factory initial; `hydrate()` mỗi lần mount panel khôi
   phục nó (persist vĩnh viễn).
2. Picker chỉ có catalog tĩnh 3 model: BE default không hiện, không chọn được;
   `onChange` chỉ tra `MODEL_CATALOG` nên option merged cũng không select được.
3. Settings chỉ boot-pull: key thêm trên portal không tới panel đang mở.

**Lưu ý:** turn 03:13:43 ĐÃ chạy đúng 3.1 (DB `messages.model_used`) — mirror
hoạt động ở session đó nhưng trạng thái không "dính"; các turn sau revert về
3.5 (payload model thắng BE default: `ai_service.py` `data.model or …`).

**Fix (FE commit `04a8964`, 5 file, +5 tests — 896/896, lint/type-check sạch):**
- `adoptServerDefault` change-detection (storage key mới
  `readhead_server_default_model`): pick trùng default cũ/factory initial
  KHÔNG được coi là lựa chọn → force-adopt default mới + persist; pick thật
  sự khác biệt vẫn thắng (giữ tinh thần FE-11).
- `ModelSelector`: offer BE default (nhãn "mặc định") khi provider có key;
  `onChange` tra danh sách merged; focus/visible revalidate cả settings.

Owner cần reload extension (dist đã rebuild). Turn mới phải badge
`gemini-3.1-flash-lite-preview`.

## TAB_CONTEXT_MISMATCH — không phải bug, nhưng đã sửa UX (14/12, owner report)

**Hiện tượng:** owner nhắn tin vào thread cũ và thấy banner thô
*"Page URL does not match the conversation / Mã: TAB_CONTEXT_MISMATCH"*.

**Chẩn đoán:** cơ chế BẢO VỆ theo thiết kế — mỗi hội thoại bị khóa vĩnh viễn
với URL của trang nơi nó bắt đầu (`ai_service.py:167`; DB xác nhận owner có
2 hội thoại Wikipedia cách nhau 19s: `Trang_Chính` 03:14:38 và `IShowSpeed`
03:14:19 → nhắn nhầm thread của trang khác). Mục đích: grounding/context
không bao giờ lẫn giữa 2 trang. Refresh trang KHÔNG giải quyết — đường đúng:
bắt đầu hội thoại mới, hoặc quay lại trang gốc của thread.

**UX gap đã sửa (FE commit `654d746`, +1 test — 897/897):** luồng stream giờ
match luồng history-drawer (đã có toast thân thiện từ trước):
- Banner được viết lại: *"Hội thoại này thuộc về một trang khác — hãy bắt đầu
  hội thoại mới trên trang này."*
- Thread lạ tự gỡ khỏi tab (conversationId → null) — tin nhắn KẾ TIẾP tạo
  hội thoại mới trên trang hiện tại; prompt + banner vẫn hiển thị.
- Header thread được gỡ + toast hướng dẫn (cả luồng Retry).

## Quiz history review trong extension — triển khai theo yêu cầu owner (14/12)

**Báo cáo owner:** làm bài kiểm tra, thoát ra, không xem lại được nữa.

**Chẩn đoán:** BE hoàn chỉnh từ trước (BE-22): `GET /quiz` (lịch sử phân trang)
+ `GET /quiz/{id}` (chi tiết kèm marked review: selected/correct/is_correct/
explanation) + bảng `quiz_records` giữ data vĩnh viễn (quiz thường; Privacy
Mode là Redis-ephemeral ~30 phút theo thiết kế riêng tư). DB xác nhận quiz
của owner còn nguyên (5 bài, có điểm). Hai chặn điểm nằm ở FE:
1. `QuizHistoryList` scope chặt theo trang hiện tại (FE-13) — quiz của trang
   khác không bao giờ hiện lại.
2. Row đã nộp KHÔNG bấm được — comment FE lạc hậu ("BE không trả review sau
   nộp") trong khi BE đã trả đủ từ BE-22.

**Triển khai (FE commit `30d6c06`, +4 tests — 901/901):** bubble + side panel
dùng chung stack nên một thay đổi phủ cả hai:
- Toggle phạm vi lịch sử: **"Tất cả"** (mặc định — owner decision 14/12,
  supersede FE-13 page-only) / **"Trang này"** (giữ nguyên filter FE-13).
- Row đã nộp mở **marked review** đầy đủ (điểm, đáp án đã chọn, đáp án đúng,
  giải thích) qua `openReviewFromHistory` — plain set, không đè cache quiz
  đang làm dở của tab.
- Row trở nên interactive đầy đủ (role/tabIndex/hover) cho cả 2 loại.

Đường dùng: nút quiz trên HeaderBar → "Xem lịch sử bài kiểm tra" → chọn bài.

**⚖️ Owner ruling 14/12 (CUỐI CÙNG, supersede mức "Tất cả" cùng ngày):**
lịch sử quiz ở panel/bubble = **CHỈ của trang hiện tại** (khôi phục filter
FE-13 làm mặc định, gỡ toggle "Tất cả"); lịch sử TỔNG HỢP theo tài khoản
nằm ở **web portal** (`/quiz`). Giữ nguyên giá trị cốt lõi: row đã nộp mở
marked review (FE commit `119a2d6`, trên nền `30d6c06`).

**Follow-up cùng ngày (FE commit `11cbc83`, +2 tests — 902/902):** báo cáo
owner "thoát mục bài kiểm tra thì phải về lịch sử chứ sao về conversation".
Root cause: nút thoát duy nhất ở màn review là **"Về trò chuyện"** (onClose)
và "Quay lại" ở preview cũng đóng cả mục; danh sách lịch sử chỉ render ở
trạng thái idle → từ màn graded KHÔNG có đường về lịch sử. Fix: nút thoát
review → **"Về lịch sử"** (reset + mở ngay danh sách lịch sử, ở lại trong
mục quiz); "Quay lại" preview → chỉ `closePreview` (card còn mở); sửa luôn
bug ngầm `closePreview` để lại trạng thái graded + result null → card
render trắng. Nút X trên header vẫn là đường đóng về chat.

## ⚠️ MISMATCH phát hiện batch-3 — cần owner chốt lại (không phải bug code)

| # gốc | Case | Quyết định owner | Hiện trạng code + bằng chứng live | Khuyến nghị |
|---|---|---|---|---|
| 11 | F07-C14 | Cooldown 90s chip dwell tính từ lúc DISMISS | **Xác nhận live (C1):** dismiss → 89s/91s chip không tái hiện + `DISMISS_COOLDOWN_MS = 5*60_000` — cooldown **5 phút từ dismiss**; `PARAGRAPH_GAP_MS = 90_000` là gap GIỮA 2 hint liên tiếp; + suppress 3 đoạn sau dismiss (DwellTracker.ts). Code khớp spec `.docs/development/tasks.md` FE-10 | Giữ code (5 phút từ dismiss); đánh dấu quyết định #11 superseded |
| 12 | F09-C5 (file 02) | Cap 2 chip/domain/24h theo GIỜ MÁY (local midnight) | Redis `insight_cap:{uid}:{domain}` TTL=86400s **trượt từ lần đầu** (probe A4: n=[1,2,2], TTL=86400s đo được) — server-side rolling 24h, đổi giờ máy không ảnh hưởng | Giữ code (rolling TTL); đánh dấu quyết định #12 superseded |
| — | F04-C4 | (kỳ vọng case) nháp vẫn chờ qua logout/login lại | Logout gọi `purgeLocalSessionData` → XÓA toàn bộ draft (`readhead_draft.<hash>`) — thiết kế chống leak account A/B, FR-ACC-04; KHÔNG có tự gửi (an toàn) | Owner chọn: gạch case, hoặc chốt giữ draft qua logout (cần thêm design) |
| — | F09-C4 (file 10) | Đọc trước login được giữ chờ, sau login xuất hiện | signed-out finalize BỎ record tĩnh (no-queue ADR-07) — không hold-until-login | Owner chọn: gạch case, hoặc chốt thêm hold pre-login |
| — | F09-C5 (file 10) | Đọc lúc offline xuất hiện trong lịch sử sau khi có mạng | offline finalize DROP tĩnh (no-queue ADR-07, nhất quán F06-C15) | Owner chọn: gạch case, hoặc chốt thêm offline queue |
| — | F04-C10 | Cả portal + extension cùng 1 trạng thái offline | portal KHÔNG có offline indicator (`networkMonitor` chỉ mount ở extension sidepanel) — gap thiết kế | Owner chọn: chấp nhận gap (portal read-only) hoặc bổ sung indicator |

Ghi chú thêm: F02-C6 — flag "polling nền" đã superseded bởi behavior-detect
(`visibilitychange → visible → refreshUser()`, owner-chốt batch-1); không có
khối lượng nền nào chạy khi tab ẩn.

### ✅ KẾT QUẢ CHỐT LẦN 2 (14/12, sau batch-3)

Owner **ACCEPT ALL 6 mismatch theo khuyến nghị** với điều kiện "đúng theo docs
gốc FE/BE" — điều kiện đã xác minh từng mục trước khi trình:

| # | Quyết định chốt | Căn cứ docs gốc |
|---|---|---|
| 11 | Giữ code (5 phút từ dismiss), #11 superseded | `tasks.md` FE-10: *"5-min domain cooldown + 90s inter-hint gap"* |
| 12 | Giữ code (Redis TTL rolling 24h), #12 superseded | FE-10: cap *"2/day/domain is BE-owned"* |
| F04-C4 | Gạch case — giữ purge nháp khi logout | FR-ACC-04 (chống leak account A/B) |
| F09-C4 | Gạch case — giữ no-queue pre-login | `extension-surfaces.md` §3.4 + precedent batch-1 #9 (F06-C15) |
| F09-C5 | Gạch case — giữ no-queue offline | §3.4, nhất quán F06-C15/F09-C4 |
| F04-C10 | Chấp nhận gap — portal read-only, không indicator | Thiết kế hiện hành (`networkMonitor` chỉ mount ở extension) |

Kèm theo owner duyệt cùng phiên:
- **F02-C6 (file 08)**: giữ hiện trạng sau FIX #7 (row biến mất + toast) —
  phần verify live còn, gộp batch 2-profile.
- **F04-C11 (file 08)**: test tombstone với 2 Chrome profile trong batch tới.
- **Batch 2-profile** (F05/F06 chọn lọc + F02-C6 + F04-C11 + Lighthouse
  `/highlights`): đã duyệt scope, chờ xếp lịch.
- **Housekeeping**: reload extension (dist mới chứa fix F04-C7); đổi mật khẩu
  account test `fb2-073124@...` + xóa `$env:TEMP\fb2-creds.txt`; xóa account
  test `b3-victim-*`/`b3-admin-*` khỏi DB khi dọn.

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
| 24 | F03-C1 | Update extension khi trang đang mở → **để người dùng tự reload**: banner "ReadHead đã được cập nhật — hãy tải lại trang này" trên host DOM (top-frame, idempotent, nút Tải lại + Tạm ẩn, i18n vi/en) — KHÔNG auto-reload trang (15/12, kèm PR #21) |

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
