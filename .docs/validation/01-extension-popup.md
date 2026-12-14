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
| F01-C1 | **HP:** Đang đọc 1 trang bình thường (bubble/chat đang hiện) → mở popup → gạt master switch sang TẮT | Trên tab, floating bubble, highlight popover, hint chips, toast, khung chat biến mất **ngay lập tức**; trang trở về như chưa cài extension, không sót khung nào | - [ ] | | - [ ] | | - [ ] | - [ ] | Kiểm bằng mắt trên trang |
| F01-C2 | **HP:** Đang có AI trả lời dở trong khung chat → gạt TẮT → gạt BẬT lại | Câu trả lời dở dừng hẳn; sau khi BẬT lại, KHÔNG tự tiếp tục hay tự gửi lại — user phải bấm lại từ đầu | | | - [ ] | | - [ ] | - [ ] | Không bao giờ tự gửi lại yêu cầu AI |
| F01-C3 | **HP:** Đang bật kiểu chữ re-render (bionic/dyslexia) trên trang → gạt TẮT | Chữ trang phục hồi nguyên bản ngay — không còn chữ đậm bionic, không còn chữ to nhảy đoạn | | | | | - [ ] | - [ ] | ADR-10 |
| F01-C4 | **BD:** Gạt TẮT→BẬT liên tục 10 lần trong ~3 giây | Surfaces không bị gắn chồng 2 lớp, trang không giật lag, không tích tụ rác trên màn hình | | | | | - [ ] | - [ ] | |
| F01-C5 | **BD:** Vừa bấm Highlight trên trang (đoạn chữ vừa đổi màu) → gạt TẮT ngay | Mark biến mắt khỏi trang (TẮT = sạch trang); data vẫn trên BE — bật lại + reload → màu quay lại. **PASS live 14/12** (probe batch1 S3: marks 1→0→1) | ✅ | | | - [x] | - [x] | | ✅ quyết định #1 |
| F01-C6 | **BD:** Đang gõ dở câu hỏi trong khung chat → gạt TẮT → gạt BẬT lại | Bản nháp vẫn còn nguyên trong ô soạn thảo như trước khi tắt | | | - [ ] | | - [ ] | - [ ] | Draft là của từng máy |
| F01-C7 | **NET:** Ngắt mạng → gạt TẮT trên trang đang mở | Surfaces vẫn tháo sạch; không hiện lỗi mạng lạ khi tắt | | | | | - [ ] | - [ ] | |
| F01-C8 | **SEC/UI:** Gạt TẮT trên trang có CSP nghiêm ngặt (vd trang ngân hàng) | Tắt sạch không văng lỗi ra console, không vỡ layout trang | | | | - [ ] | - [ ] | - [ ] | |
| F01-C9 | **SYNC:** Máy A gạt TẮT → sang máy B (cùng account) mở cùng trang | Máy B KHÔNG bị ảnh hưởng — trạng thái bật/tắt là của từng máy, không đồng bộ | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F01-C10 | **UI:** TẮT → BẬT lại trên cùng tab | Surfaces gắn lại đúng trạng thái trang hiện tại; toast/bubble cũ đã tự tắt KHÔNG sống lại | | | - [ ] | | - [ ] | - [ ] | |
| F01-C11 | **BD:** Mở 2 tab cùng domain → gạt TẮT từ popup | Cả 2 tab đều sạch surfaces, không sót tab nào | | | | | - [ ] | - [ ] | |
| F01-C12 | **BD:** Gaze (webcam) đang bật → gạt TẮT | Engine dừng, đèn camera trên máy tắt ngay, không còn chip gaze | | | | - [ ] | - [ ] | - [ ] | ADR-18 |

## F02 · Master switch — popup trong tình huống bất thường

**Trace:** FE `extension-surfaces.md` §2 (popup không cần mạng để mở/đọc trạng thái).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Ngắt mạng hoàn toàn → mở popup | Popup vẫn mở bình thường, đọc trạng thái đúng, gạt switch được | | | - [ ] | | - [ ] | - [ ] | |
| F02-C2 | **NET:** Backend sập (server lỗi) → mở popup, thao tác switch | Popup không treo/chờ xoay; mọi thao tác vẫn mượt như thường | | - [ ] | | | - [ ] | - [ ] | |
| F02-C3 | **NET:** Redis của BE sập (hệ thống degraded) → mở popup | Popup vẫn dùng được bình thường — không phụ thuộc thành phần tạm thời | | - [ ] | | | - [ ] | - [ ] | |
| F02-C4 | **BD:** Lần đầu cài extension (chưa từng mở) → mở popup | Trạng thái mặc định BặT, không lỗi, không ô trống lạ | | | | | - [ ] | - [ ] | |
| F02-C5 | **UI:** Mở popup sau khi vừa cài | Hiển thị nhanh, không nháy trắng, không nhảy layout khi tải | | | | | - [ ] | - [ ] | Cảm nhận <200ms |
| F02-C6 | **QA:** Dữ liệu trạng thái bị hỏng (mô phỏng bằng sửa dữ liệu lưu) → mở popup | Popup không crash — trở về trạng thái mặc định an toàn | | | | - [ ] | - [ ] | - [ ] | |
| F02-C7 | **QA:** Đang ở trang `chrome://` hoặc Chrome Web Store → mở popup | Popup vẫn mở và hoạt động độc lập với trang | | | | | - [ ] | - [ ] | |

## F03 · Nút "Đi tới trang chủ"

**Trace:** FE `extension-surfaces.md` §2.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Bấm nút "Đi tới trang chủ" | Tab mới mở đúng Trang chủ ReadHead; focus chuyển sang tab đó | | - [ ] | | | - [ ] | - [ ] | |
| F03-C2 | **HP:** Đã đăng nhập web trước đó → bấm nút | Vào thẳng trang chủ đã đăng nhập; **đăng xuất web không làm extension mất phiên** và ngược lại — 2 bên độc lập | - [ ] | | - [ ] | | - [ ] | - [ ] | `web-dashboard.md` §2.6 |
| F03-C3 | **BD:** Build thiếu địa chỉ trang chủ (cấu hình sai) → bấm nút | Nút bị vô hiệu hóa (`data-portal-configured`, i18n `portalNotConfigured`) — KHÔNG mở trang dự phòng. **Unit-tested 14/12** (live chỉ test được khi build thiếu env — không tái hiện được trên build dev có .env) | ✅ | - [x] | | - [x] | - [x] | | ✅ quyết định #2 |
| F03-C4 | **BD:** Bấm nút 2 lần thật nhanh | Chỉ mở đúng 1 tab, không mở trùng | | | | | - [ ] | - [ ] | |
| F03-C5 | **NET:** Offline → bấm nút | Tab vẫn mở; trang chủ tự hiển thị banner offline của chính nó | | | | | - [ ] | - [ ] | |
| F03-C6 | **SEC:** Kiểm nút khi cấu hình địa chỉ trang chủ sai (không phải origin portal) | Nút KHÔNG mở trang lạ — chỉ nhận địa chỉ portal đã định nghĩa | | | | - [ ] | - [ ] | - [ ] | |
| F03-C7 | **QA:** Đã có sẵn tab trang chủ đang mở → bấm nút | FOCUS tab cũ cùng origin (`chrome.tabs.query` + `tabs.update({active})` + `windows.update({focused})`); không có tab → mở mới. **PASS live 14/12** (probe batch1 S7: 1 tab trước = 1 tab sau) | | | ✅ | - [x] | - [x] | | ✅ quyết định #3 |

## F04 · Vòng đời popup khi extension update / service worker

**Trace:** FE `known-issues.md` §10.1–10.2 · ADR-09 amendment.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Extension vừa update → mở popup | Popup chạy bình thường, không hiện lỗi kiểu "Extension context invalidated" | | | | | - [ ] | - [ ] | |
| F04-C2 | **HP:** Ngay sau update, thao tác từ popup (gạt switch) trên tab cũ | Tab cũ nhận lệnh bình thường, không crash | - [ ] | | | | - [ ] | - [ ] | |
| F04-C3 | **BD:** Để popup mở rất lâu (>5 phút, Chrome tự đóng) → mở lại | Mở lại bình thường, trạng thái đúng, không "zombie" | | | | | - [ ] | - [ ] | |
| F04-C4 | **BD:** Side panel đang chạy sync/flush → mở popup và thao tác | Không xung đột, không lỗi trùng thao tác, không double-flush | - [ ] | | | | - [ ] | - [ ] | ADR-16 |
| F04-C5 | **SEC:** Mở popup ở mọi trạng thái → mở DevTools console của popup | Console KHÔNG hiển thị token, API key, hay thông tin cá nhân | | | | - [ ] | - [ ] | - [ ] | |
| F04-C6 | **QA:** Dừng service worker bằng tay (chrome://serviceworker-internals) → mở popup | Popup vẫn hoạt động, đọc trạng thái từ bộ nhớ máy bình thường | | - [ ] | | | - [ ] | - [ ] | |
| F04-C7 | **UI:** Đổi ngôn ngữ vi↔en trong settings → mở popup | Toàn bộ chữ trong popup đổi theo ngôn ngữ, không sót ô chữ tiếng Anh/lỗi key | | | - [ ] | | - [ ] | - [ ] | |
| F04-C8 | **UI:** Đổi theme đen/trắng trong settings → mở popup | Popup đúng theme đã chọn, cả 2 mode đọc được | | | - [ ] | | - [ ] | - [ ] | |
| F04-C9 | **QA:** Extension vừa update khi 1 tab đang mở → nhìn tab đó | Banner "ReadHead was updated — reload this page" xuất hiện (không crash im lặng) | | | | | - [ ] | - [ ] | §10.1 — giao với file 02 F03 |

---

## Tổng kết file

- 4 chức năng · **35 case**.
- Case cần owner chốt: F01-C5, F03-C3, F03-C6.
- Mọi case đều thực hiện được bằng thao tác trên giao diện; không case nào yêu cầu gọi API trực tiếp.
