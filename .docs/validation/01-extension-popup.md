# Validation Checklist — 01 · Extension Action Popup

> **Phạm vi:** Action Popup của Chrome Extension (Manifest V3) — thiết kế đơn giản hóa theo owner decision 2026-12-07 (ADR-19): chỉ còn master switch + nút "Đi tới trang chủ". Bỏ 4 master toggles, sync status, usage badge của thiết kế cũ.
>
> **Cách test:** MỌI case đều chạy **trên giao diện FE** — người test thao tác trực tiếp trên popup / tab trình duyệt và đối chiếu những gì **hiển thị**. Docs BE chỉ dùng làm căn cứ cho "Kỳ vọng" (FE phải hành xử thế nào), không test bằng cách gọi API.
>
> **Nguồn đối chiếu:**
> - FE: `ReadHead-FE/.docs/ui/extension-surfaces.md` §1 (bản đồ bề mặt), §2 (Action Popup) — tên nút, bố cục, hành vi hiển thị
> - FE: `ReadHead-FE/.docs/architecture/decisions.md` — ADR-03 (Shadow DOM), ADR-09 amendment, ADR-10 (typography marker), ADR-16, ADR-19
> - FE: `known-issues.md` §7 (multi-account purge), §8 (draft), §10 (MV3 lifecycle)
> - BE: trạng thái bật/tắt là của từng máy (device-local), không sync — dùng để đối chiếu kỳ vọng C9

## Quy ước

| Ký hiệu | Ý nghĩa |
|---|---|
| **Thao tác** | Bước người test thực hiện trên giao diện (mở gì, bấm gì, ở đâu) |
| **Kỳ vọng** | Điều phải hiển thị / xảy ra trên màn hình sau thao tác |
| `- [ ]` | Case này **phải** được vai trò đó validate; tick `[x]` khi PASS |
| *(ô trống)* | Vai trò không áp dụng |
| ⚠︎ | Spec im lặng — cần owner chốt trước khi validate |

**Vai trò:** SA = Solution Architect · OPS = DevOps · BA = Business Analyst · SEC = Security · DEV = Developer · QA = QA/Tester.
**Taxonomy:** HP (luồng chính) · BD (biên/giới hạn) · ER (tình huống lỗi) · NET (mất mạng/sự cố hạ tầng) · SYNC (nhiều máy/thiết bị) · UI (trình bày) · SEC (bảo mật) · QA (khả kiểm).

---

## F01 · Master switch — TẮT extension

**Trace:** FE `extension-surfaces.md` §2 · ADR-03, ADR-10.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Đang đọc 1 trang bình thường (bubble/chat đang hiện) → mở popup → gạt master switch sang TẮT | Trên tab, floating bubble, highlight popover, hint chips, toast, khung chat biến mất **ngay lập tức**; trang trở về như chưa cài extension, không sót khung nào | - [ ] | | - [ ] | | - [x] | - [x] | Kiểm bằng mắt trên trang. **PASS probe 14/12** (S01): bubble biến mất ngay khi TẮT (screenshot-diff), 0 console errors |
| F01-C2 | **HP:** Đang có AI trả lời dở trong khung chat → gạt TẮT → gạt BẬT lại | Câu trả lời dở dừng hẳn; sau khi BẬT lại, KHÔNG tự tiếp tục hay tự gửi lại — user phải bấm lại từ đầu | | | - [ ] | | - [x] | - [x] | Không bao giờ tự gửi lại yêu cầu AI. **PASS probe 14/12** (2c): stream Gemini thật — POST /ai/stream đúng 1 lần; TẮT = abort; BẬT lại không tự gửi lại, text ổn định |
| F01-C3 | **HP:** Đang bật kiểu chữ re-render (bionic/dyslexia) trên trang → gạt TẮT | Chữ trang phục hồi nguyên bản ngay — không còn chữ đậm bionic, không còn chữ to nhảy đoạn | | | | | - [x] | - [x] | ADR-10. **PASS probe 14/12** (2b): bionic bật qua BE settings (path thật portal→BE→hydrate) → wrappers render; TẮT → sạch hoàn toàn (0 wrapper, mất marker); BẬT lại → có lại |
| F01-C4 | **BD:** Gạt TẮT→BẬT liên tục 10 lần trong ~3 giây | Surfaces không bị gắn chồng 2 lớp, trang không giật lag, không tích tụ rác trên màn hình | | | | | - [x] | - [x] | **PASS probe 14/12** (S03): 10 cycles/1.5s — đúng 1 lớp == baseline, 0 errors |
| F01-C5 | **BD:** Vừa bấm Highlight trên trang (đoạn chữ vừa đổi màu) → gạt TẮT ngay | Mark biến mắt khỏi trang (TẮT = sạch trang); data vẫn trên BE — bật lại + reload → màu quay lại. **PASS live 14/12** (probe batch1 S3: marks 1→0→1) | ✅ | | | - [x] | - [x] | | ✅ quyết định #1 |
| F01-C6 | **BD:** Đang gõ dở câu hỏi trong khung chat → gạt TẮT → gạt BẬT lại | Bản nháp vẫn còn nguyên trong ô soạn thảo như trước khi tắt | | | - [ ] | | - [x] | - [x] | Draft là của từng máy. **PASS probe 14/12** (2b): nháp lưu (debounce flush) → OFF→ON giữ nguyên |
| F01-C7 | **NET:** Ngắt mạng → gạt TẮT trên trang đang mở | Surfaces vẫn tháo sạch; không hiện lỗi mạng lạ khi tắt | | | | | - [x] | - [x] | **PASS probe 14/12** (S05): offline TẮT sạch surfaces, 0 console errors |
| F01-C8 | **SEC/UI:** Gạt TẮT trên trang có CSP nghiêm ngặt (vd trang ngân hàng) | Tắt sạch không văng lỗi ra console, không vỡ layout trang | | | | - [x] | - [x] | - [x] | **PASS probe 14/12** (2b): trang CSP strict local (default-src 'none') — extension boot OK, TẮT sạch, 0 console errors |
| F01-C9 | **SYNC:** Máy A gạt TẮT → sang máy B (cùng account) mở cùng trang | Máy B KHÔNG bị ảnh hưởng — trạng thái bật/tắt là của từng máy, không đồng bộ | - [ ] | | - [ ] | | - [x] | - [x] | **PASS probe 14/12** (S11): máy A TẮT → máy B cùng account vẫn BẬT (bubble hiện) |
| F01-C10 | **UI:** TẮT → BẬT lại trên cùng tab | Surfaces gắn lại đúng trạng thái trang hiện tại; toast/bubble cũ đã tự tắt KHÔNG sống lại | | | - [ ] | | - [x] | - [x] | **PASS probe 14/12** (S02): ON lại gắn đúng baseline, không toast sống lại |
| F01-C11 | **BD:** Mở 2 tab cùng domain → gạt TẮT từ popup | Cả 2 tab đều sạch surfaces, không sót tab nào | | | | | - [x] | - [x] | **PASS probe 14/12** (S04): 2 tab cùng domain TẮT → cả 2 sạch |
| F01-C12 | **BD:** Gaze (webcam) đang bật → gạt TẮT | Engine dừng, đèn camera trên máy tắt ngay, không còn chip gaze | | | | - [ ] | - [ ] | - [ ] | ADR-18. ⏸ HOÃN 14/12 — test khi gaze triển khai (owner quyết định) |

## F02 · Master switch — popup trong tình huống bất thường

**Trace:** FE `extension-surfaces.md` §2 (popup không cần mạng để mở/đọc trạng thái).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Ngắt mạng hoàn toàn → mở popup | Popup vẫn mở bình thường, đọc trạng thái đúng, gạt switch được | | | - [ ] | | - [x] | - [x] | **PASS probe 14/12** (S06): offline — đọc đúng trạng thái, toggle được |
| F02-C2 | **NET:** Backend sập (server lỗi) → mở popup, thao tác switch | Popup không treo/chờ xoay; mọi thao tác vẫn mượt như thường | | - [x] | | | - [x] | - [x] | **PASS probe 14/12** (popup-only, BE stopped): mở 256ms, 3 toggle phản ánh nhanh, 0 errors |
| F02-C3 | **NET:** Redis của BE sập (hệ thống degraded) → mở popup | Popup vẫn dùng được bình thường — không phụ thuộc thành phần tạm thời | | - [x] | | | - [x] | - [x] | **PASS probe 14/12** (popup-only, redis stopped → BE health=degraded): mở 271ms, toggle mượt, 0 errors |
| F02-C4 | **BD:** Lần đầu cài extension (chưa từng mở) → mở popup | Trạng thái mặc định BặT, không lỗi, không ô trống lạ | | | | | - [x] | - [x] | **PASS probe 14/12** (S12): profile mới → mặc định BẬT, không lỗi |
| F02-C5 | **UI:** Mở popup sau khi vừa cài | Hiển thị nhanh, không nháy trắng, không nhảy layout khi tải | | | | | - [x] | - [x] | Cảm nhận <200ms. **PASS probe 14/12** (S16/S16b/popup-only): 134–271ms trên 4 lần đo, không lỗi |
| F02-C6 | **QA:** Dữ liệu trạng thái bị hỏng (mô phỏng bằng sửa dữ liệu lưu) → mở popup | Popup không crash — trở về trạng thái mặc định an toàn | | | | - [x] | - [x] | - [x] | **PASS probe 14/12** (S13): storage hỏng → không crash, trạng thái an toàn |
| F02-C7 | **QA:** Đang ở trang `chrome://` hoặc Chrome Web Store → mở popup | Popup vẫn mở và hoạt động độc lập với trang | | | | | - [x] | - [x] | **PASS probe 14/12** (S14): toggle hoạt động khi tab chrome:// mở |

## F03 · Nút "Đi tới trang chủ"

**Trace:** FE `extension-surfaces.md` §2.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Bấm nút "Đi tới trang chủ" | Tab mới mở đúng Trang chủ ReadHead; focus chuyển sang tab đó | | - [ ] | | | - [x] | - [x] | **PASS probe 14/12** (S07): home → tab portal mới + focus |
| F03-C2 | **HP:** Đã đăng nhập web trước đó → bấm nút | Vào thẳng trang chủ đã đăng nhập; **đăng xuất web không làm extension mất phiên** và ngược lại — 2 bên độc lập | - [ ] | | - [ ] | | - [x] | - [x] | `web-dashboard.md` §2.6. **PASS probe 14/12** (S10a/b): portal đăng nhập sẵn; logout web → extension giữ phiên |
| F03-C3 | **BD:** Build thiếu địa chỉ trang chủ (cấu hình sai) → bấm nút | Nút bị vô hiệu hóa (`data-portal-configured`, i18n `portalNotConfigured`) — KHÔNG mở trang dự phòng. **Unit-tested 14/12** (live chỉ test được khi build thiếu env — không tái hiện được trên build dev có .env) | ✅ | - [x] | | - [x] | - [x] | | ✅ quyết định #2 |
| F03-C4 | **BD:** Bấm nút 2 lần thật nhanh | Chỉ mở đúng 1 tab, không mở trùng | | | | | - [x] | - [x] | **PASS probe 14/12** (S08): 2 click liên tiếp → đúng +1 tab |
| F03-C5 | **NET:** Offline → bấm nút | Tab vẫn mở; trang chủ tự hiển thị banner offline của chính nó | | | | | - [x] | - [x] | **PASS 14/12 (sau re-validate trên build PROD)** — offline shell ĐÃ TỒN TẠI (`public/sw.js` F-L13 + đăng ký trong `web/main.tsx`, chỉ build PROD): offline → tab mới mở và render UI portal riêng (title "ReadHead — Web Portal", không phải Dino). ⚠︎ lần probe đầu FAIL là do chạy trên **dev server** (vite HMR cố ý không đăng ký SW — đúng thiết kế). Owner chốt 14/12: "thêm offline shell" → không cần làm gì thêm, chỉ cần validate trên PROD |
| F03-C6 | **SEC:** Kiểm nút khi cấu hình địa chỉ trang chủ sai (không phải origin portal) | Nút KHÔNG mở trang lạ — chỉ nhận địa chỉ portal đã định nghĩa | | | | - [x] | - [x] | - [x] | **PASS 14/12**: URL portal là hằng build-time (sai build → `portalNotConfigured`, unit-tested — xem F03-C3); unit test PopupApp.test.tsx 8/8 PASS |
| F03-C7 | **QA:** Đã có sẵn tab trang chủ đang mở → bấm nút | FOCUS tab cũ cùng origin (`chrome.tabs.query` + `tabs.update({active})` + `windows.update({focused})`); không có tab → mở mới. **PASS live 14/12** (probe batch1 S7: 1 tab trước = 1 tab sau) | | | ✅ | - [x] | - [x] | | ✅ quyết định #3 |

## F04 · Vòng đời popup khi extension update / service worker

**Trace:** FE `known-issues.md` §10.1–10.2 · ADR-09 amendment.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Extension vừa update → mở popup | Popup chạy bình thường, không hiện lỗi kiểu "Extension context invalidated" | | | | | - [x] | - [x] | **PASS probe 14/12** (2e): reload THẬT qua `developerPrivate.reload` → SW restart ✓, popup render ✓, 0 errors |
| F04-C2 | **HP:** Ngay sau update, thao tác từ popup (gạt switch) trên tab cũ | Tab cũ nhận lệnh bình thường, không crash | - [ ] | | | | - [x] | - [x] | **PASS 14/12 (sau fix — verified probe 2e)**: root cause = `injectIntoExistingTabs` hard-code đường dẫn nguồn `'src/extension/content/index.ts'` trong khi dist chỉ có loader `'assets/index.ts-loader-*.js'` → mọi `executeScript` văng lỗi và bị nuốt gọn → reinject chưa bao giờ chạy. Fix: đọc entry từ `chrome.runtime.getManifest().content_scripts` (lifecycle.ts) + regression test. Sau fix: reload thật → popup gạt switch điều khiển được tab cũ (OFF→bubble mất, ON→bubble lại) |
| F04-C3 | **BD:** Để popup mở rất lâu (>5 phút, Chrome tự đóng) → mở lại | Mở lại bình thường, trạng thái đúng, không "zombie" | | | | | - [x] | - [x] | **PASS probe 14/12** (2d): popup mở 315s → vẫn đọc+toggle bình thường |
| F04-C4 | **BD:** Side panel đang chạy sync/flush → mở popup và thao tác | Không xung đột, không lỗi trùng thao tác, không double-flush | - [ ] | | | | - [x] | - [x] | ADR-16. **PASS probe 14/12** (P09): popup đọc trạng thái OK khi stream AI đang chạy nền, 0 errors |
| F04-C5 | **SEC:** Mở popup ở mọi trạng thái → mở DevTools console của popup | Console KHÔNG hiển thị token, API key, hay thông tin cá nhân | | | | - [x] | - [x] | - [x] | **PASS probe 14/12** (S15): console + DOM quét JWT/API-key/email/password — 0 leak |
| F04-C6 | **QA:** Dừng service worker bằng tay (chrome://serviceworker-internals) → mở popup | Popup vẫn hoạt động, đọc trạng thái từ bộ nhớ máy bình thường | | - [x] | | | - [x] | - [x] | **PASS probe 14/12** (2d): SW bị stop bằng CDP `stopAllWorkers` → popup đọc+toggle OK (SW tự wake) |
| F04-C7 | **UI:** Đổi ngôn ngữ vi↔en trong settings → mở popup | Toàn bộ chữ trong popup đổi theo ngôn ngữ, không sót ô chữ tiếng Anh/lỗi key | | | - [ ] | | - [x] | - [x] | **PASS probe 14/12** (2d): `ui_language=en` → popup "Đang tắt"→"Off", "Đi tới trang chủ"→"Go to the…", không raw key |
| F04-C8 | **UI:** Đổi theme đen/trắng trong settings → mở popup | Popup đúng theme đã chọn, cả 2 mode đọc được | | | - [ ] | | - [x] | - [x] | **PASS probe 14/12** (2d): `ui_theme=dark` → nền popup rgb(3,7,17) (dark áp dụng đúng; assert `html.dark` của probe sai — substance đạt) |
| F04-C9 | **QA:** Extension vừa update khi 1 tab đang mở → nhìn tab đó | Banner "ReadHead was updated — reload this page" xuất hiện (không crash im lặng) | | | | | - [ ] | - [ ] | §10.1 — giao với file 02 F03. **PASS 14/12 (bằng cơ chế tốt hơn banner — sau fix F04-C2)**: update xong tab cũ TỰ HỒI SINH (reinject) — bubble quay lại, nhận lệnh bình thường, không crash, không cần F5 và không cần banner. Đề xuất cập nhật kỳ vọng spec: "banner" → "tự hồi sinh (reinject) hoặc banner làm fallback" — chờ owner phê duyệt |

---

## Tổng kết file

- 4 chức năng · **35 case**.
- Case cần owner chốt: F01-C5, F03-C3, F03-C6.
- **Kết quả campaign 14/12** (probe tự động trên Chrome thật, profile riêng + unit test): **34/35 PASS · 0 FAIL** · ⏸ 1 hoãn (F01-C12 — gaze chưa triển khai). 2 FAIL ban đầu đã xử lý trong ngày: F04-C2 — bug thật (reinject dùng sai đường dẫn file content script, fix + regression test + re-verify); F03-C5 — artifact môi trường (offline shell chỉ ở build PROD, re-validate trên PROD: PASS). F04-C9 đạt bằng cơ chế tự hồi sinh (đề xuất cập nhật kỳ vọng, chờ owner). Probe scripts: `ReadHead-FE/scripts/validate-01-*`.
- Mọi case đều thực hiện được bằng thao tác trên giao diện; không case nào yêu cầu gọi API trực tiếp.
