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
| F01-C1 | **HP:** Cài extension lần đầu → mở wizard | Đúng 5 bước theo thứ tự: Đăng nhập → API key (bắt buộc) → Provider mặc định → Tùy chọn → Hoàn tất | | | - [ ] | | - [ ] | - [ ] | |
| F01-C2 | **HP:** Hoàn thành mỗi bước → đóng popup/panel → mở lại | Tiến trình giữ đúng chỗ đã làm xong, không quay về từ đầu | | | | | - [ ] | - [ ] | |
| F01-C3 | **HP:** Chỉ đi đến bước Hoàn tất (với key hợp lệ) → mở extension lần sau | Wizard KHÔNG hiện lại nữa | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F01-C4 | **HP:** Ở bước API key chưa nhập gì → cố bấm "Tiếp tục"; thử "Bỏ qua" ở bước Tùy chọn | Bước API key KHÔNG cho qua khi chưa có key; bước Tùy chọn bỏ qua được | | | - [ ] | | - [ ] | - [ ] | |
| F01-C5 | **BD:** Đóng hẳn trình duyệt giữa wizard → mở lại | Đúng bước dang dở, không mất tiến trình | | | | | - [ ] | - [ ] | |
| F01-C6 | **BD:** Bấm Back về bước trước (nếu wizard có) | Dữ liệu đã nhập không mất, không gửi trùng | | | | | - [ ] | - [ ] | ⚠︎ chốt: wizard có back không |
| F01-C7 | **QA:** Cài lại extension (dữ liệu wizard bị xóa) | Wizard chạy lại nhưng **tự bỏ qua** các bước đã hoàn thành (đã đăng nhập, đã có key hợp lệ) | | | | | - [ ] | - [ ] | |
| F01-C8 | **UI:** Nhìn thanh tiến trình; đổi ngôn ngữ vi/en + theme | Thanh chỉ đúng bước hiện tại/5; đúng ngôn ngữ + theme | | | - [ ] | | - [ ] | - [ ] | |

## F02 · Wizard — bước Đăng nhập (kết nối qua portal)

**Trace:** FE `extension-surfaces.md` §5 · `web-dashboard.md` §2.6 · chỉ nhận kết nối từ origin portal.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Ở bước Đăng nhập, bấm nút đăng nhập/ký | Trang Web Portal mở (tab mới) để đăng nhập — KHÔNG phải form nhúng trong extension | - [ ] | | - [ ] | | - [ ] | - [ ] | ADR-19 |
| F02-C2 | **HP:** Đăng nhập thành công trên portal → quay lại extension | Wizard **tự động** chuyển sang bước kế; trạng thái đã đăng nhập hiển thị rõ trong wizard | - [ ] | | | - [ ] | - [ ] | - [ ] | |
| F02-C3 | **HP:** Trường hợp kết nối qua tab phụ (fallback `/connect-extension`) | Tab phụ tự xử lý rồi **tự đóng**; wizard tiếp tục bình thường | - [ ] | | | - [ ] | - [ ] | - [ ] | |
| F02-C4 | **HP:** Đã đăng nhập web trước khi cài → bấm "Kết nối với extension" trên Trang chủ | Wizard nhận kết nối và tiếp tục như đăng nhập trực tiếp | | | - [ ] | | - [ ] | - [ ] | |
| F02-C5 | **SEC:** Một website lạ cố gửi yêu cầu "kết nối" tới extension (không phải portal) | Extension từ chối — không nhận phiên từ nguồn lạ, không có phản hồi gì trên UI | | | | - [ ] | - [ ] | - [ ] | |
| F02-C6 | **SEC:** Theo dõi màn hình + console trong suốt quá trình kết nối | Token không bao giờ hiển thị ở bất kỳ đâu trên giao diện hay console | | | | - [ ] | - [ ] | - [ ] | |
| F02-C7 | **SEC:** Mở tab portal mà KHÔNG đăng nhập, để yên | KHÔNG có gì tự kết nối sang extension — kết nối chỉ xảy ra sau hành động đăng nhập thành công của user | | | | - [ ] | - [ ] | - [ ] | |
| F02-C8 | **BD:** Yêu cầu kết nối đến khi wizard đang ở bước khác (không phải Đăng nhập) | ⚠︎ Xử lý đúng hay bỏ qua? — chốt + test | | | | | - [ ] | - [ ] | |
| F02-C9 | **BD:** Kết nối với phiên đã hết hạn | Thông báo lỗi thân thiện; wizard đứng bước Đăng nhập cho thử lại; không kẹt | | | | - [ ] | - [ ] | - [ ] | |
| F02-C10 | **BD:** Đăng nhập portal bằng Google/GitHub (OAuth) | Kết nối sang extension hoạt động y như đăng nhập mật khẩu | | | - [ ] | | - [ ] | - [ ] | |
| F02-C11 | **BD:** Đóng tab portal ngay sau khi đăng nhập (trước khi kết nối hoàn tất) | Wizard đứng yên bước Đăng nhập, bấm lại được, không kẹt spinner | | | | | - [ ] | - [ ] | |
| F02-C12 | **NET:** Offline → bấm đăng nhập từ wizard | Portal mở với banner offline; wizard KHÔNG tự chuyển bước | | | - [ ] | | - [ ] | - [ ] | |
| F02-C13 | **SYNC:** Kết nối trên máy B khi máy A đã có phiên riêng | 2 máy giữ 2 phiên độc lập cùng account; máy A không bị ảnh hưởng | - [ ] | | | - [ ] | - [ ] | - [ ] | |
| F02-C14 | **QA:** E2E: cài mới → đăng nhập trên portal → nhìn wizard | Wizard tự chuyển bước trong ~2 giây — đo thời gian cảm nhận | | | | | - [ ] | - [ ] | |
| F02-C15 | **QA:** Sau khi kết nối xong, tắt máy → mở lại sau vài ngày | Extension vẫn giữ đăng nhập (tự gia hạn nền), không bắt đăng nhập lại mỗi lần mở | - [ ] | | | - [ ] | - [ ] | - [ ] | |

## F03 · Wizard — bước API key (bắt buộc)

**Trace:** FE `extension-surfaces.md` §5 · xác thực key bắt buộc khi lưu; "Test Key" chỉ thử không lưu.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Nhập key hợp lệ (Gemini/OpenAI/Claude) → bấm lưu/xác thực | Báo thành công, chuyển bước; key hiển thị dạng che (chỉ vài ký tự cuối) | - [ ] | | | - [ ] | - [ ] | - [ ] | |
| F03-C2 | **HP:** Bấm "Test Key" trước khi lưu | Hiện kết quả thử (thành công/thất bại) ngay trên form; key đang lưu KHÔNG bị thay đổi | | | - [ ] | | - [ ] | - [ ] | |
| F03-C3 | **ER:** Nhập key sai → bấm xác thực | Lỗi hiện inline dưới ô nhập; đứng nguyên bước; không cho qua | | | - [ ] | | - [ ] | - [ ] | |
| F03-C4 | **ER:** Provider tạm thời không truy cập được lúc xác thực | Thông báo dạng "tạm thời, thử lại"; KHÔNG kết luận key sai — user không bị hiểu nhầm key hỏng | | | - [ ] | | - [ ] | - [ ] | |
| F03-C5 | **ER:** Chọn provider Custom nhưng thiếu địa chỉ máy chủ (base_url) → bấm xác thực; rồi điền hợp lệ | Lỗi chỉ đúng ô base_url; điền hợp lệ thì qua được | | | - [ ] | | - [ ] | - [ ] | |
| F03-C6 | **BD:** Nhập key sai định dạng đặc thù từng provider (sk-…, AIza…, sk-ant-…) | Vẫn cho gửi xác thực và trả lỗi rõ ràng — giao diện không tự chặn sai quy tắc riêng | | | | | - [ ] | - [ ] | |
| F03-C7 | **BD:** Dán key có khoảng trắng đầu/cuối; rồi dán key chỉ toàn khoảng trắng | Tự làm sạch khoảng trắng 2 đầu; toàn khoảng trắng bị chặn với thông báo | | | | | - [ ] | - [ ] | |
| F03-C8 | **BD:** Nhập key rất dài chứa ký tự đặc biệt | Báo lỗi rõ ràng, không crash | | | | | - [ ] | - [ ] | |
| F03-C9 | **BD:** Key ĐÚNG nhưng tài khoản provider đã cạn hạn mức | Xác thực vẫn qua (không phải lỗi key); lỗi hạn mức chỉ gặp khi dùng sau này | | | - [ ] | | - [ ] | - [ ] | |
| F03-C10 | **BD:** Sau khi có lỗi, đổi provider trên dropdown | Lỗi cũ xóa sạch + GIỮ key đã nhập + focus ô key (fix `ByokSection.tsx`: `setFormError(null)` + `keyInputRef.focus()` khi change provider). **PASS live 14/12** (probe batch2 T7: OpenAI key sai → alert "Key không hợp lệ…" → đổi sang gemini → alert=0, key giữ nguyên, focus ô password). Form BYOK duy nhất nằm ở Web Portal — extension không có form key riêng | | | - [x] | | - [x] | | | ✅ quyết định #18 |
| F03-C11 | **BD:** Cài lại extension khi account đã có key hợp lệ | Bước API key tự bỏ qua | - [ ] | | | | - [ ] | - [ ] | |
| F03-C12 | **SEC:** Sau khi lưu, tìm key ở mọi nơi hiển thị (form, danh sách, console) | Key KHÔNG bao giờ hiện đầy đủ — luôn dạng che | | | | - [ ] | - [ ] | - [ ] | |
| F03-C13 | **SEC:** Bấm vào ô key với password manager bật | Password manager KHÔNG tự điền nhầm vào ô key | | | | - [ ] | - [ ] | - [ ] | |
| F03-C14 | **NET:** Server sập → bấm xác thực | Thông báo lỗi mạng; đứng nguyên bước; bấm lại được | | - [ ] | | | - [ ] | - [ ] | |
| F03-C15 | **NET:** Bấm xác thực liên tục nhiều lần | Có giới hạn tần suất; khi bị chặn, hiện đếm ngược và nút bị khóa | | - [ ] | | | - [ ] | - [ ] | |

## F04 · Wizard — Provider mặc định, Tùy chọn & Hoàn tất

**Trace:** FE `extension-surfaces.md` §5 · mặc định nếu bỏ qua: dwell bật, privacy bật, consent tắt.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Mở dropdown provider mặc định | Chỉ liệt kê provider ĐÃ có key hợp lệ; provider chưa cấu hình mờ/không chọn được | | | - [ ] | | - [ ] | - [ ] | |
| F04-C2 | **HP:** Bước Tùy chọn: bật/tắt gợi ý chủ động + chọn mức độ | Lưu hoạt động như settings thường | | | - [ ] | | - [ ] | - [ ] | |
| F04-C3 | **HP:** Bước Tùy chọn: đọc 2 thẻ Privacy Mode + Consent cá nhân hóa | Thẻ consent có checkbox **mặc định không chọn** + mô tả đủ 2 mục đích sử dụng | | | - [ ] | - [ ] | - [ ] | - [ ] | |
| F04-C4 | **HP:** Bấm Hoàn tất → mở extension lần sau | Wizard không hiện lại | | | | | - [ ] | - [ ] | |
| F04-C5 | **BD:** Bấm "Bỏ qua" bước Tùy chọn | Các thiết lập về đúng mặc định: dwell bật, privacy bật, consent tắt | | | - [ ] | | - [ ] | - [ ] | |
| F04-C6 | **BD:** Ở dropdown mặc định, nhìn provider vừa thêm ở bước trước | Provider mới xuất hiện ngay trong danh sách | | | | | - [ ] | - [ ] | |
| F04-C7 | **BD:** Bấm Hoàn tất 2 lần thật nhanh | Chỉ ghi nhận 1 lần, không lỗi | | | | | - [ ] | - [ ] | |
| F04-C8 | **NET:** Offline → bấm Hoàn tất | Wizard vẫn đóng; thiết lập lưu trên máy; đồng bộ lên cloud khi có mạng lại | | | | | - [ ] | - [ ] | |

## F05 · Wizard — tình huống bất thường

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **NET:** Offline ở từng bước | Không qua được các bước cần server (đăng nhập, xác thực key); thông báo rõ, không treo | | | - [ ] | | - [ ] | - [ ] | |
| F05-C2 | **HP:** Phiên đăng nhập hết hạn giữa wizard | Giữ nguyên tiến trình; yêu cầu đăng nhập lại; sau đó quay đúng bước cũ | | | | | - [ ] | - [ ] | |
| F05-C3 | **HP:** Đóng tab portal giữa quá trình kết nối | Wizard đứng bước Đăng nhập, không kẹt, thử lại được | | | | | - [ ] | - [ ] | |
| F05-C4 | **HP:** Extension update giữa chừng khi đang làm wizard | Tiến trình còn nguyên sau update | | | | | - [ ] | - [ ] | |
| F05-C5 | **BD:** Đang ở wizard (sau bước đăng nhập) → đăng xuất trên web | Wizard nhận ra phiên chết → quay về bước Đăng nhập | | | | - [ ] | - [ ] | - [ ] | |
| F05-C6 | **BD:** Kết nối lần 1 bằng account A, lần 2 bằng account B | Wizard theo account B (sau cùng); không trộn dữ liệu 2 account | | | | - [ ] | - [ ] | - [ ] | |
| F05-C7 | **QA:** Wizard chưa hoàn tất → bấm "Đi tới trang chủ" từ popup → quay lại extension | Wizard mở lại đúng chỗ dang dở | | | | | - [ ] | - [ ] | |

## F06 · Trích xuất PDF

**Trace:** FE `extension-surfaces.md` §6 (FE-08) · ADR-11 — không upload file, xử lý trên máy, giới hạn 100 KB văn bản.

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
