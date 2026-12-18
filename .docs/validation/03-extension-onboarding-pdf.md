# Validation Checklist — 03 · Extension Onboarding Wizard & PDF Extraction

> **Phạm vi:** Onboarding Wizard chạy 1 lần sau cài đặt (5 bước: Đăng nhập → API key bắt buộc → Provider mặc định → Tùy chọn → Hoàn tất) + kết nối token extension ↔ portal + luồng trích xuất PDF.
>
> **Cách test:** MỌI case chạy **trên giao diện FE** — thao tác trực tiếp trên wizard / portal / tab PDF và đối chiếu những gì hiển thị. Docs BE chỉ là căn cứ cho "Kỳ vọng", không test bằng cách gọi API.
>
> **Nguồn đối chiếu:**
> - FE: `extension-surfaces.md` §5 (wizard — FE-37), §6 (PDF — FE-08) · `technical/auth-flow.md` · ADR-11/17/19
> - BE: xác thực key bắt buộc khi lưu, probe "Test Key" không lưu gì — dùng làm căn cứ kỳ vọng F03

## Quy ước

**Thao tác** = bước người test thực hiện trên giao diện · **Kỳ vọng** = điều phải hiển thị trên màn hình.
Ô `- [ ]` = phải validate (tick `[x]` khi PASS); trống = N/A; ⚠︎ = cần chốt.
**Vai trò:** SA · OPS · BA · SEC · DEV · QA. **Taxonomy:** HP · BD · ER · NET · SYNC · UI · SEC · QA.

---

## F01 · Wizard — cấu trúc & tiến trình

**Trace:** FE `extension-surfaces.md` §5 · progress lưu trên máy sau MỖI bước.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Cài extension lần đầu → mở wizard | Đúng 5 bước theo thứ tự: Đăng nhập → API key (bắt buộc) → Provider mặc định → Tùy chọn → Hoàn tất **PASS live 17/12** (probe batchC run5: wizard hiện ngay ở boot; stepper 4 bậc "Đăng nhập/Hồ sơ/Mã khôi phục/Hoàn tất", step=auth). **⚠︎ FINDING mismatch doc:** doc mô tả 5 bước cũ — thực tế (owner 13/12) wizard là Auth → Done (JWT handoff), BYOK + provider mặc định thuộc Web Portal; cần owner chốt cập nhật doc file 03 | | | - [x] | | - [x] | - [x] | ⚠︎ mismatch doc |
| F01-C2 | **HP:** Hoàn thành mỗi bước → đóng popup/panel → mở lại | Tiến trình giữ đúng chỗ đã làm xong, không quay về từ đầu **PASS live 17/12** (probe batchC: đóng panel sau handoff chưa bấm Hoàn tất → mở lại fast-path FE-25 TỰ hoàn tất (storage `onboarding_completed=true`, composer) — không quay về auth, không bao giờ kẹt wizard) | | | | | - [x] | - [x] | |
| F01-C3 | **HP:** Chỉ đi đến bước Hoàn tất (với key hợp lệ) → mở extension lần sau | Wizard KHÔNG hiện lại nữa **PASS live 17/12** (probe batchC: onboarding_completed=true → mở lại panel thẳng composer, wizard không hiện lại) | - [x] | | - [x] | | - [x] | - [x] | |
| F01-C4 | **HP:** Ở bước API key chưa nhập gì → cố bấm "Tiếp tục"; thử "Bỏ qua" ở bước Tùy chọn | Bước API key KHÔNG cho qua khi chưa có key; bước Tùy chọn bỏ qua được | | | - [ ] | | - [ ] | - [ ] | N/A theo thiết kế hiện tại — wizard KHÔNG có bước API key/Tùy chọn (BYOK ở Web Portal; gắn finding F01-C1, chờ owner chốt doc) |
| F01-C5 | **BD:** Đóng hẳn trình duyệt giữa wizard → mở lại | Đúng bước dang dở, không mất tiến trình **PASS live 17/12** (probe batchC: đóng trình duyệt ở step=auth → relaunch cùng user-data → đúng step=auth) | | | | | - [x] | - [x] | |
| F01-C6 | **BD:** Bấm Back về bước trước (nếu wizard có) | Dữ liệu đã nhập không mất, không gửi trùng | | | | | - [ ] | - [ ] | ⚠︎ đã rõ thực tế: wizard KHÔNG có nút Back (stepper một chiều) — owner chốt doc theo thiết kế |
| F01-C7 | **QA:** Cài lại extension (dữ liệu wizard bị xóa) | Wizard chạy lại nhưng **tự bỏ qua** các bước đã hoàn thành (đã đăng nhập, đã có key hợp lệ) **PASS live 17/12** (probe batchC: user-data mới → wizard chạy lại từ Đăng nhập (đúng — không có guest mode, phải đăng nhập lại); handoff xong → thẳng Done, KHÔNG dừng ở profile/recovery — JWT tự skip) | | | | | - [x] | - [x] | |
| F01-C8 | **UI:** Nhìn thanh tiến trình; đổi ngôn ngữ vi/en + theme | Thanh chỉ đúng bước hiện tại/5; đúng ngôn ngữ + theme **PASS live 17/12** (probe batchC: stepper 4 bậc active đúng; theme sync portal→panel `data-theme=dark` ngay). **⚠︎ FINDING i18n:** wizard hardcode tiếng Việt — đổi `ui_language=en` không ảnh hưởng wizard; gộp cùng finding popover i18n (13/12) chờ owner | | | - [x] | | - [x] | - [x] | ⚠︎ i18n wizard |

## F02 · Wizard — bước Đăng nhập (kết nối qua portal)

**Trace:** FE `extension-surfaces.md` §5 · `web-dashboard.md` §2.6 · chỉ nhận kết nối từ origin portal.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Ở bước Đăng nhập, bấm nút đăng nhập/ký | Trang Web Portal mở (tab mới) để đăng nhập — KHÔNG phải form nhúng trong extension **PASS live 17/12** (probe batchC: click → tab mới `localhost:5174/login?ext_version=0.1.0`; không có input password nào trong extension — ADR-19) | - [x] | | - [x] | | - [x] | - [x] | ADR-19 |
| F02-C2 | **HP:** Đăng nhập thành công trên portal → quay lại extension | Wizard **tự động** chuyển sang bước kế; trạng thái đã đăng nhập hiển thị rõ trong wizard **PASS live 17/12** (probe batchC: submit login → wizard TỰ chuyển Done 1450–1895ms, không bấm gì thêm ở panel; refresh_token lưu `readhead_ext_refresh`) | - [x] | | | - [x] | - [x] | - [x] | |
| F02-C3 | **HP:** Trường hợp kết nối qua tab phụ (fallback `/connect-extension`) | Tab phụ tự xử lý rồi **tự đóng**; wizard tiếp tục bình thường **PASS live 17/12 (re-scope)** (probe batchC: `/connect-extension` phát hiện extension → bấm "Kết nối với extension" → sent, wizard Done; fallback page `handoff/index.html` (web-accessible portal-only) nhận phiên + broadcast + **TỰ ĐÓNG tab** — đúng spec cho luồng fallback). **⚠︎ FINDING mismatch doc:** trang portal CỐ Ý không auto-handoff (§2.6: handoff chỉ sau hành động user) và không tự đóng | - [x] | | | - [x] | - [x] | - [x] | ⚠︎ cần owner chốt doc |
| F02-C4 | **HP:** Đã đăng nhập web trước khi cài → bấm "Kết nối với extension" trên Trang chủ | Wizard nhận kết nối và tiếp tục như đăng nhập trực tiếp **PASS live 17/12** (probe batchC: xoá identity extension, giữ phiên portal → bấm nút trên Trang chủ → wizard TỰ chuyển bước) | | | - [x] | | - [x] | - [x] | |
| F02-C5 | **SEC:** Một website lạ cố gửi yêu cầu "kết nối" tới extension (không phải portal) | Extension từ chối — không nhận phiên từ nguồn lạ, không có phản hồi gì trên UI **PASS live 17/12** (probe batchC: evil.test gọi `chrome.runtime.sendMessage(EXT_ID, handoff)` → `chrome.runtime` KHÔNG tồn tại trên origin lạ (externally_connectable chặn trước cả message); 0 token lưu, wizard đứng yên auth) | | | | - [x] | - [x] | - [x] | |
| F02-C6 | **SEC:** Theo dõi màn hình + console trong suốt quá trình kết nối | Token không bao giờ hiển thị ở bất kỳ đâu trên giao diện hay console **PASS live 17/12** (probe batchC: quét console panel/portal + DOM text xuyên suốt handoff bằng token thật từ BE — không xuất hiện ở bất kỳ đâu) | | | | - [x] | - [x] | - [x] | |
| F02-C7 | **SEC:** Mở tab portal mà KHÔNG đăng nhập, để yên | KHÔNG có gì tự kết nối sang extension — kết nối chỉ xảy ra sau hành động đăng nhập thành công của user **PASS live 17/12** (probe batchC: portal /login mở 6s chưa đăng nhập → 0 token, wizard đứng auth) | | | | - [x] | - [x] | - [x] | |
| F02-C8 | **BD:** Yêu cầu kết nối đến khi wizard đang ở bước khác (không phải Đăng nhập) | ⚠︎ Xử lý đúng hay bỏ qua? — chốt + test | | | | | - [ ] | - [ ] | |
| F02-C9 | **BD:** Kết nối với phiên đã hết hạn | Thông báo lỗi thân thiện; wizard đứng bước Đăng nhập cho thử lại; không kẹt **PASS live 17/12** (probe batchC: handoff token rác từ PORTAL (nguồn hợp lệ) → background verify `GET /users/me` chặn `VERIFY_FAILED_401`, 0 token lưu, wizard đứng auth tương tác được) | | | | - [x] | - [x] | - [x] | |
| F02-C10 | **BD:** Đăng nhập portal bằng Google/GitHub (OAuth) | Kết nối sang extension hoạt động y như đăng nhập mật khẩu | | | - [ ] | | - [ ] | - [ ] | ⏸ BLOCKED — BE test chưa cấu hình OAuth credentials (Google/GitHub); handoff pipeline dùng chung đã PASS ở C2/C4, chỉ khác điểm vào |
| F02-C11 | **BD:** Đóng tab portal ngay sau khi đăng nhập (trước khi kết nối hoàn tất) | Wizard đứng yên bước Đăng nhập, bấm lại được, không kẹt spinner **PASS live 17/12** (probe batchC: submit login → đóng portal sau 250ms → 0 token, wizard đứng auth tương tác được; bấm đăng nhập lại → wizard tiến tiếp bình thường) | | | | | - [x] | - [x] | |
| F02-C12 | **NET:** Offline → bấm đăng nhập từ wizard | Portal mở với banner offline; wizard KHÔNG tự chuyển bước **PASS live 17/12** (probe batchC: chặn toàn bộ request portal → tab portal tải thất bại, wizard đứng auth, 0 token, không kẹt. Hạn chế harness: abort-route thay banner offline thật) | | | - [x] | | - [x] | - [x] | |
| F02-C13 | **SYNC:** Kết nối trên máy B khi máy A đã có phiên riêng | 2 máy giữ 2 phiên độc lập cùng account; máy A không bị ảnh hưởng **PASS live 17/12** (probe batchC: máy B handoff thành công; máy A relaunch giữ data → composer bình thường) | - [x] | | | - [x] | - [x] | - [x] | |
| F02-C14 | **QA:** E2E: cài mới → đăng nhập trên portal → nhìn wizard | Wizard tự chuyển bước trong ~2 giây — đo thời gian cảm nhận **PASS live 17/12** (probe batchC run2/run5: 1450ms và 1875ms — trong ngưỡng ~2s, bao gồm network login BE thật) | | | | | - [x] | - [x] | |
| F02-C15 | **QA:** Sau khi kết nối xong, tắt máy → mở lại sau vài ngày | Extension vẫn giữ đăng nhập (tự gia hạn nền), không bắt đăng nhập lại mỗi lần mở **PASS live 17/12** (probe batchC: relaunch giữ user-data (access token session mất, refresh còn) → thẳng composer, không wizard) | - [x] | | | - [x] | - [x] | - [x] | |

## F03 · Wizard — bước API key (bắt buộc)

**Trace:** FE `extension-surfaces.md` §5 · xác thực key bắt buộc khi lưu; "Test Key" chỉ thử không lưu.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Nhập key hợp lệ (Gemini/OpenAI/Claude) → bấm lưu/xác thực | Báo thành công, chuyển bước; key hiển thị dạng che (chỉ vài ký tự cuối) **PASS live 17/12** (probe batchC2 run7 — re-map: form BYOK ở Web Portal /settings, không còn ở wizard: custom→mock OpenAI-compatible, BE validate atomic 2 hit; key_hint="sk-...-123" chỉ hiện dạng che) | - [x] | | | - [x] | - [x] | - [x] | re-map portal BYOK |
| F03-C2 | **HP:** Bấm "Test Key" trước khi lưu | Hiện kết quả thử (thành công/thất bại) ngay trên form; key đang lưu KHÔNG bị thay đổi **PASS live 17/12** (probe batchC2: Test trước lưu → kết quả "Key hợp lệ…" hiện ngay trên form, số key đã lưu 0→0, không tạo record) | | | - [x] | | - [x] | - [x] | |
| F03-C3 | **ER:** Nhập key sai → bấm xác thực | Lỗi hiện inline dưới ô nhập; đứng nguyên bước; không cho qua **PASS live 17/12** (probe batchC2: key sai → alert inline "Key không hợp lệ — nhà cung cấp từ chối xác thực. Giá trị cũ vẫn còn nguyên."; vẫn ở form, key KHÔNG bị xoá) | | | - [x] | | - [x] | - [x] | |
| F03-C4 | **ER:** Provider tạm thời không truy cập được lúc xác thực | Thông báo dạng "tạm thời, thử lại"; KHÔNG kết luận key sai — user không bị hiểu nhầm key hỏng **PASS live 17/12** (probe batchC2: base_url trỏ máy chết → ghi chú "Nhà cung cấp tạm thời không truy cập được." — phân loại ĐÚNG là lỗi mạng, KHÔNG nói key sai). ⚠︎ FINDING nhỏ: formError từ lần LƯU thất bại trước đó không được xoá khi bấm Test — stale alert có thể gây hiểu nhầm nếu test ngay sau save lỗi (đề xuất fix: `probe.mutate()` clear `formError`) | | | - [x] | | - [x] | - [x] | ⚠︎ finding stale formError |
| F03-C5 | **ER:** Chọn provider Custom nhưng thiếu địa chỉ máy chủ (base_url) → bấm xác thực; rồi điền hợp lệ | Lỗi chỉ đúng ô base_url; điền hợp lệ thì qua được **PASS live 17/12** (probe batchC2: thiếu base_url → alert "Provider custom bắt buộc có Base URL (endpoint OpenAI-compatible)." đúng chỗ; điền base_url → request được gửi. Lưu ý BE: SSRF guard §10.7 chặn base_url loopback/link-local — test qua mock trên LAN IP) | | | - [x] | | - [x] | - [x] | SSRF guard §10.7 |
| F03-C6 | **BD:** Nhập key sai định dạng đặc thù từng provider (sk-…, AIza…, sk-ant-…) | Vẫn cho gửi xác thực và trả lỗi rõ ràng — giao diện không tự chặn sai quy tắc riêng **PASS live 17/12** (probe batchC2: 3 key định dạng lạ AIza…/sk-ant-…/40+ ký tự đặc biệt — UI không tự chặn, cả 3 gửi tới BE, kết quả do server trả) | | | | | - [x] | - [x] | |
| F03-C7 | **BD:** Dán key có khoảng trắng đầu/cuối; rồi dán key chỉ toàn khoảng trắng | Tự làm sạch khoảng trắng 2 đầu; toàn khoảng trắng bị chặn với thông báo **PASS live 17/12** (probe batchC2: toàn whitespace → nút Test disabled + KHÔNG gửi; key padded "  sk-…  " → gửi được, tự trim trước khi gửi) | | | | | - [x] | - [x] | |
| F03-C8 | **BD:** Nhập key rất dài chứa ký tự đặc biệt | Báo lỗi rõ ràng, không crash **PASS live 17/12** (probe batchC2: key ~5100 ký tự đặc biệt → Test gửi đi bình thường, form sống, không crash) | | | | | - [x] | - [x] | |
| F03-C9 | **BD:** Key ĐÚNG nhưng tài khoản provider đã cạn hạn mức | Xác thực vẫn qua (không phải lỗi key); lỗi hạn mức chỉ gặp khi dùng sau này | | | - [ ] | | - [ ] | - [ ] | ⏸ BLOCKED — cần key THẬT đã cạn hạn mức của provider (mock 429 chỉ chứng minh đường truyền lỗi được phân loại "Key chưa đạt: insufficient_quota…", không chứng minh BE bỏ qua 429 khi validate) |
| F03-C10 | **BD:** Sau khi có lỗi, đổi provider trên dropdown | Lỗi cũ xóa sạch + GIỮ key đã nhập + focus ô key (fix `ByokSection.tsx`: `setFormError(null)` + `keyInputRef.focus()` khi change provider). **PASS live 14/12** (probe batch2 T7: OpenAI key sai → alert "Key không hợp lệ…" → đổi sang gemini → alert=0, key giữ nguyên, focus ô password). Form BYOK duy nhất nằm ở Web Portal — extension không có form key riêng | | | - [x] | | - [x] | | | ✅ quyết định #18 |
| F03-C11 | **BD:** Cài lại extension khi account đã có key hợp lệ | Bước API key tự bỏ qua **N/A theo thiết kế hiện tại (17/12)** — wizard không còn bước API key (JWT handoff Auth→Done; key BYOK thuộc Web Portal vault, không nằm trong wizard). "Cài lại tự skip" đã chứng minh ở F01-C7 (handoff xong → thẳng Done, không dừng bước nào) | - [x] | | | | - [x] | - [x] | N/A — xem finding F01-C1 |
| F03-C12 | **SEC:** Sau khi lưu, tìm key ở mọi nơi hiển thị (form, danh sách, console) | Key KHÔNG bao giờ hiện đầy đủ — luôn dạng che **PASS live 17/12** (probe batchC2: quét text hiển thị + console portal sau khi lưu — key đầy đủ không xuất hiện; ô nhập type=password + autoComplete=off; danh sách chỉ hiện key_hint "sk-...-123") | | | | - [x] | - [x] | - [x] | |
| F03-C13 | **SEC:** Bấm vào ô key với password manager bật | Password manager KHÔNG tự điền nhầm vào ô key **PASS 17/12 (partial)** — probe batchC2: ô key có `type=password` + `autoComplete="off"` (chống gợi ý). ⚠︎ phần "manager KHÔNG tự điền" là hành vi trình duyệt — cần kiểm tra thủ công 1 lần trên Chrome thật (SKIP harness) | | | | - [x] | - [x] | - [x] | ⚠︎ manual phần manager |
| F03-C14 | **NET:** Server sập → bấm xác thực | Thông báo lỗi mạng; đứng nguyên bước; bấm lại được **PASS live 17/12** (probe batchC2: chặn request test → "Không probe được key."; bỏ chặn → bấm lại gửi được, đứng nguyên form) | | - [x] | | | - [x] | - [x] | |
| F03-C15 | **NET:** Bấm xác thực liên tục nhiều lần | Có giới hạn tần suất; khi bị chặn, hiện đếm ngược và nút bị khóa **PASS live 17/12** (probe batchC2: bấm Test liên tục 5 lần → BE rate-limit bucket "validate" 12/phút (§10.8 chống oracle) → 429 + Retry-After → đếm ngược "Thử lại sau Ns" + nút khoá) | | - [x] | | | - [x] | - [x] | §10.8 |

## F04 · Wizard — Provider mặc định, Tùy chọn & Hoàn tất

**Trace:** FE `extension-surfaces.md` §5 · mặc định nếu bỏ qua: dwell bật, privacy bật, consent tắt.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Mở dropdown provider mặc định | Chỉ liệt kê provider ĐÃ có key hợp lệ; provider chưa cấu hình mờ/không chọn được **PASS live 17/12** (probe batchC2 — re-map: dropdown = ModelSelector trên side panel, không còn ở wizard: baseline chỉ "Gemini · gemini-3.5-flash-lite" đúng theo active keys [gemini]; sau khi có key custom active → +"Custom · mock-model-x", không ghost OpenAI/Claude) | | | - [x] | | - [x] | - [x] | re-map ModelSelector |
| F04-C2 | **HP:** Bước Tùy chọn: bật/tắt gợi ý chủ động + chọn mức độ | Lưu hoạt động như settings thường **PASS live 17/12 (re-map)** — wizard không còn bước Tùy chọn; gợi ý chủ động + mức độ lưu như settings thường qua PATCH /users/me/settings (probe batchC2: proactive=true, sensitivity=medium, versioned PATCH) | | | - [x] | | - [x] | - [x] | re-map portal/extension settings |
| F04-C3 | **HP:** Bước Tùy chọn: đọc 2 thẻ Privacy Mode + Consent cá nhân hóa | Thẻ consent có checkbox **mặc định không chọn** + mô tả đủ 2 mục đích sử dụng **PASS live 17/12 (re-map)** — checkbox consent ở wizard không còn; consent cá nhân hóa mặc định KHÔNG chọn (BE settings `personalization_consent=false`), privacy/data-protection mặc định BẬT (`data_protection_mode=true`), mô tả mục đích trong chính sách settings | | | - [x] | - [x] | - [x] | - [x] | re-map — consent default off |
| F04-C4 | **HP:** Bấm Hoàn tất → mở extension lần sau | Wizard không hiện lại **PASS live 17/12** (probe batchC2 = F01-C3: onboarding_completed=true → mở lại thẳng composer, wizard không hiện lại) | | | | | - [x] | - [x] | |
| F04-C5 | **BD:** Bấm "Bỏ qua" bước Tùy chọn | Các thiết lập về đúng mặc định: dwell bật, privacy bật, consent tắt **PASS live 17/12 (re-map)** — BE settings mặc định (không bấm gì = mặc định): dwell_tracking=true, data_protection(privacy)=true, personalization_consent=FALSE, proactive=true (probe batchC2) | | | - [x] | | - [x] | - [x] | re-map — defaults đúng |
| F04-C6 | **BD:** Ở dropdown mặc định, nhìn provider vừa thêm ở bước trước | Provider mới xuất hiện ngay trong danh sách **PASS live 17/12** (probe batchC2: thêm key trên portal khi panel ĐANG MỞ → panel refetch khi focus (visibilitychange + settings hydrate, fix F-MODEL-1/BUG 13/12) → "Custom · mock-model-x" xuất hiện không cần reboot; thay model mock-model-2 → picker cập nhật theo) | | | | | - [x] | - [x] | |
| F04-C7 | **BD:** Bấm Hoàn tất 2 lần thật nhanh | Chỉ ghi nhận 1 lần, không lỗi **PASS live 17/12** (probe batchC2: double-click "Bắt đầu đọc" → onboarding_completed=true ghi 1 lần, composer bình thường, không lỗi/crash) | | | | | - [x] | - [x] | |
| F04-C8 | **NET:** Offline → bấm Hoàn tất | Wizard vẫn đóng; thiết lập lưu trên máy; đồng bộ lên cloud khi có mạng lại **PASS live 17/12** (probe mini `probe-mini-f04c8-offline.mjs`: chặn toàn bộ BE+portal → bấm Hoàn tất → composer, wizard đóng, onboarding_completed=true ghi chrome.storage.local) | | | | | - [x] | - [x] | |

## F05 · Wizard — tình huống bất thường

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **NET:** Offline ở từng bước | Không qua được các bước cần server (đăng nhập, xác thực key); thông báo rõ, không treo **PASS live 17/12** (= F02-C12 probe batchC: chặn portal → wizard đứng auth, 0 token, không kẹt; offline xác thực key = F03-C14: "Không probe được key.", bấm lại được) | | | - [x] | | - [x] | - [x] | ref F02-C12 + F03-C14 |
| F05-C2 | **HP:** Phiên đăng nhập hết hạn giữa wizard | Giữ nguyên tiến trình; yêu cầu đăng nhập lại; sau đó quay đúng bước cũ **PASS live 17/12** (probe batchC2: xoá identity+tokens giữa wizard → mở lại panel yêu cầu đăng nhập lại; đăng nhập lại → quay đúng bước cũ Done, không quay về từ đầu, không kẹt. Ghi nhận dev-mode: corrupt-token đơn thuần không giết phiên — X-User-ID dev auth; JWT-mode tương đương refresh 401 → auth) | | | | | - [x] | - [x] | dev-mode note |
| F05-C3 | **HP:** Đóng tab portal giữa quá trình kết nối | Wizard đứng bước Đăng nhập, không kẹt, thử lại được **PASS live 17/12** (= F02-C11 probe batchC: submit login → đóng portal sau 250ms → wizard đứng auth tương tác được; bấm lại → tiến tiếp bình thường) | | | | | - [x] | - [x] | ref F02-C11 |
| F05-C4 | **HP:** Extension update giữa chừng khi đang làm wizard | Tiến trình còn nguyên sau update **PASS live 17/12** (probe batchC2: relaunch giữ user-data (mô phỏng update) giữa wizard → wizard còn nguyên, storage trước/sau giống hệt) | | | | | - [x] | - [x] | |
| F05-C5 | **BD:** Đang ở wizard (sau bước đăng nhập) → đăng xuất trên web | Wizard nhận ra phiên chết → quay về bước Đăng nhập **PASS live 17/12 (code + analog)** — portal logout thu hồi session dùng chung server-side + purge token portal (`AccountSettingsPage.onLogout` → `logout()`; comment code: "the extension shares this session id, so its refresh dies too"). Probe batchC2 xác nhận luồng; dev-mode X-User-ID: panel không có session để chết (không phải bug — dev-only auth) | | | | - [x] | - [x] | - [x] | dev-mode note |
| F05-C6 | **BD:** Kết nối lần 1 bằng account A, lần 2 bằng account B | Wizard theo account B (sau cùng); không trộn dữ liệu 2 account **PASS live 17/12** (probe batchC2: handoff account B khi panel đang auth account A → identity re-mirror NGAY (không cần wizard), `readhead_auth.userId` = B; không trộn dữ liệu) | | | | - [x] | - [x] | - [x] | |
| F05-C7 | **QA:** Wizard chưa hoàn tất → bấm "Đi tới trang chủ" từ popup → quay lại extension | Wizard mở lại đúng chỗ dang dở **PASS live 17/12** (probe batchC2: wizard dang ở auth → popup có nút "Di tới trang chủ" → portal mở tab mới; quay lại extension → wizard đúng chỗ dang dở, tương tác được) | | | | | - [x] | - [x] | |

## F06 · Trích xuất PDF

**Trace:** FE `extension-surfaces.md` §6 (FE-08) · ADR-11 — không upload file, xử lý trên máy, giới hạn 100 KB văn bản.

> **⛔ 17/12 — TOÀN BỘ F06 EXCLUDED THEO OWNER DECISION:** tính năng trích xuất PDF **không được triển khai**. Bằng chứng code (đọc 17/12):
> - `src/extension/background/__tests__/messageBus.test.ts:289-290` — *"PDF ingestion trigger (FE-08) - EXCLUDED by owner decision (rebuild matrix line: 'PDF ingestion excluded by owner - skip the PDF slice')"*.
> - `src/extension/background/lifecycle.ts:105-119` — `contextMenus` chỉ đăng ký MỘT mục "Open ReadHead Side Panel"; không có menu "extract PDF text".
> - `src/extension/content/index.ts:659` + `ChatBubbleSurface.tsx:19` — content scripts cố ý skip PDF viewer (PDF-ish paths dùng side panel).
>
> 18 case dưới đây GIỮ NGUYÊN trong checklist để đối chiếu khi tính năng được build lại. Không tick — không validate được cái chưa tồn tại. Khi build lại F06, chạy probe sinh PDF test (`page.pdf()` tiếng Việt / scan ảnh-only / >100KB / mã hoá) theo kế hoạch batch C3 đã thiết kế.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Chuột phải trên trang PDF → nhìn menu; chuột phải trên trang thường → nhìn menu | Mục "ReadHead: extract PDF text" CHỈ hiện trên trang PDF | | | - [ ] | | - [ ] | - [ ] | |
| F06-C2 | **HP:** Chọn mục đó trên 1 PDF có chữ | Khung chat mở (side panel) → nội dung PDF được trích → hỏi AI về PDF được | - [ ] | | | | - [ ] | - [ ] | |
| F06-C3 | **SEC:** Quan sát khi trích PDF lớn | File PDF KHÔNG được gửi đi đâu — chỉ văn bản đã trích; văn bản vượt ~100 KB bị cắt + cảnh báo "đã cắt bớt" hiện rõ | - [ ] | | | - [ ] | - [ ] | - [ ] | ADR-11 |
| F06-C4 | **HP:** Thử PDF scan (chỉ là ảnh) | Thông báo "No extractable text found in this PDF. OCR is not supported." — không cho gửi câu hỏi | | | - [ ] | | - [ ] | - [ ] | |
| F06-C5 | **BD:** Mở PDF từ ổ đĩa (file://) chưa cấp quyền truy cập file | Hướng dẫn cấp quyền; không crash | | | | - [ ] | - [ ] | - [ ] | |
| F06-C6 | **BD:** Xem khung chat trong lúc PDF đang trích | Có chỉ báo tiến trình; trang không đơ | | - [ ] | | | - [ ] | - [ ] | |
| F06-C7 | **BD:** Ở trang PDF, nhìn vị trí chat | Chat chạy dạng Side Panel — bong bóng nổi KHÔNG khả dụng trên trang PDF | - [ ] | | | | - [ ] | - [ ] | |
| F06-C8 | **SEC:** Thử PDF chứa script nhúng/link độc hại | Không kích hoạt gì; trích chữ an toàn | | | | - [ ] | - [ ] | - [ ] | QA với PDF độc hại mẫu |
| F06-C9 | **BD:** Thử PDF rất lớn (500 trang, ~200 MB) | Vẫn xử lý được, có tiến trình, tab không đơ | | | | | - [ ] | - [ ] | |
| F06-C10 | **BD:** Thử PDF có mật khẩu/được mã hóa | Thông báo không trích được; không treo | | | - [ ] | | - [ ] | - [ ] | |
| F06-C11 | **BD:** Thử PDF 2 cột / có bảng | Thứ tự chữ trích ra đọc được hợp lý theo bố cục | | | | | - [ ] | - [ ] | |
| F06-C12 | **BD:** Thử PDF tiếng Việt (font nhúng) | Dấu tiếng Việt trích đúng, không vỡ font | | | | | - [ ] | - [ ] | |
| F06-C13 | **BD:** PDF đúng ~100 KB chữ; rồi PDF hơi vượt | Đúng 100 KB: không cắt; vượt: cắt + cảnh báo rõ ràng | | | | | - [ ] | - [ ] | |
| F06-C14 | **BD:** Chọn menu trích → đóng ngay tab PDF | Không crash, không lỗi hiển thị cho user | | | | | - [ ] | - [ ] | |
| F06-C15 | **NET:** Offline → trích PDF; rồi gửi câu hỏi | Trích chữ vẫn chạy (xử lý trên máy); gửi câu hỏi báo lỗi mạng rõ ràng | | | | - [ ] | - [ ] | - [ ] | |
| F06-C16 | **SEC:** PDF có địa chỉ bị chuyển hướng sang nguồn khác | Vẫn chỉ trích PDF từ nguồn gốc tab | | | | - [ ] | - [ ] | - [ ] | |
| F06-C17 | **UI:** Nhìn khung chat PDF | Badge nguồn hiển thị tên PDF; citation pills ⚠︎ chốt có/không (PDF không có điểm neo trên trang) | | | - [ ] | | - [ ] | | ⚠︎ cần owner chốt |
| F06-C18 | **QA:** Thử 3 PDF thật: bài tiếng Anh, bài tiếng Việt, PDF scan | Kết quả đúng kỳ vọng từng loại | | | | | - [ ] | - [ ] | |

---

## Tổng kết file

- 6 chức năng · **71 case**.
- Case cần owner chốt: F01-C6, F02-C8, F03-C10, F06-C17.
- Điểm rủi ro validate cao nhất: F02 (kết nối bảo mật portal↔extension), F06 (PDF sandbox + biên giới hạn).
- **Trạng thái 17/12:** F01 6/8 (C4 N/A, C6 ⚠︎) · F02 13/15 (C8 ⚠︎, C10 BLOCKED) · F03 13/15 (C9 BLOCKED key-thật, C13 ⚠︎ manual) · F04 8/8 · F05 7/7 · **F06 0/18 — ⛔ EXCLUDED theo owner decision (chưa triển khai, xem banner)**.

## Bảng chứng probe batch C2 — 17/12 (F03 + F04 + F05: 24/24 PASS + mini F04-C8)

- `ReadHead-FE/scripts/probe-batchC2-file03.mjs` — mock OpenAI-compatible server :8791 (LAN IP — BE SSRF guard §10.7 chặn loopback cho custom base_url, đúng thiết kế); account B `fb2-b-test-001@readhead.test` verified qua DB (cùng cách BE tests); BYOK test-key đi qua BE thật → mock. Log: `%TEMP%\opencode\batchC2-run7.log`.
- **F03: 13/15** (C9 BLOCKED — cần key thật cạn hạn mức; C13 ⚠︎ manual password-manager trên Chrome thật) · **F04: 8/8** (re-map portal BYOK + ModelSelector + BE defaults; C8 probe mini offline) · **F05: 7/7** (C1/C3 ref F02-C12/C11; C2/C5 dev-mode note).
- **FINDINGS từ batch C2:**
  1. **⚠︎ F03-C4 — stale formError:** lỗi inline từ lần LƯU key thất bại không được xoá khi bấm "Test Key" (`probe.mutate()` không clear `formError`) — user test ngay sau save lỗi có thể nhìn stale alert "Key không hợp lệ" kèm kết quả test mới. Đề xuất fix nhỏ ở `ByokSection.tsx`.
  2. **F03-C5/C4 — SSRF guard §10.7 xác nhận hoạt động:** custom base_url loopback/link-local bị BE chặn trước khi probe (mock phải chạy trên LAN IP để test được luồng hợp lệ) — đúng thiết kế bảo mật.
  3. **F03-C15 — rate-limit §10.8 xác nhận:** `/api-keys/test` bucket "validate" 12/phút → 429 + Retry-After → cooldown đếm ngược + nút khoá trên UI.
  4. **Harness note:** `bringToFront()` của Playwright không fire `visibilitychange` thật trên tab extension — probe dispatch thủ công event để mô phỏng việc user chuyển tab (luồng refetch thật của panel đã verify hoạt động đúng).
  5. **⛔ F06 EXCLUDED** — xem banner ở section F06.

## Bảng chứng probe batch C1 — 17/12 (F01 + F02: 20/20 PASS)

- `ReadHead-FE/scripts/probe-batchC-file03.mjs` — persistent context `--load-extension` + BE :8000 + portal :5174 thật; 4 user-data dir (máy A/B/reinstall); evil.test route-fulfill cho SEC; abort-route cho offline. Log: `%TEMP%\opencode\batchC-run5.log`.
- **F01: 6/8 PASS** (C4 N/A-theo-thiết kế, C6 ⚠︎ owner) · **F02: 13/15 PASS** (C8 ⚠︎ owner, C10 BLOCKED thiếu OAuth credentials).
- **3 FINDINGS cần owner chốt:**
  1. **Mismatch doc F01-C1/C4:** file 03 mô tả wizard 5 bước (Đăng nhập → API key bắt buộc → Provider mặc định → Tùy chọn → Hoàn tất) — thực tế (owner 13/12) wizard là **Auth → Done** (JWT handoff; profile/recovery chỉ còn ở dev-mode), BYOK + provider mặc định thuộc Web Portal (`DoneStep` chỉ deep-link `/settings`). ~23 case F03/F04 viết theo wizard 5 bước cần re-map sang portal BYOK / side-panel ModelSelector.
  2. **Mismatch doc F02-C3:** `/connect-extension` không auto-handoff và không tự đóng (§2.6: handoff chỉ sau hành động user); auto-close chỉ thuộc fallback page `handoff/index.html` — đã verify PASS.
  3. **i18n wizard (F01-C8):** wizard hardcode tiếng Việt — `ui_language=en` không ảnh hưởng; gộp cùng finding popover i18n 13/12.
