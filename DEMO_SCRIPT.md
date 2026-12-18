# 🎬 Kịch bản Demo ReadHead (5–7 phút)

> Demo 1 người nói, chia 7 cảnh. Thời gian gợi ý tính theo phút:giây.
> Nguyên tắc: **mỗi cảnh chỉ làm đúng 1 luồng chính**, tính năng phụ chỉ "liệt kê miệng" cho nhanh.

---

## ✅ Checklist trước khi demo (chuẩn bị lúc chưa bật bấm giờ)

| # | Việc | Trạng thái cần đạt |
|---|------|--------------------|
| 1 | Backend chạy | `uvicorn` tại `http://127.0.0.1:8000` — mở sẵn `/docs` ở tab ẩn |
| 2 | Web portal chạy | `http://localhost:5174` — **đã đăng nhập sẵn**, đang đứng ở Dashboard |
| 3 | Extension | đã load `dist-extension`, **đã đăng nhập**, Side Panel mở sẵn |
| 4 | Tab Wikipedia | mở sẵn 1 bài dài tiếng Việt (vd. *Học sâu*) — **chưa scroll** |
| 5 | Quiz | tạo sẵn 1 quiz từ lần trước (để có cache, khỏi chờ AI) |
| 6 | Tắt thông báo | đóng hết banner "ReadHead đã được cập nhật" trên các tab |
| 7 | Màn hình | zoom 100–110%, tắt bookmark bar cho sạch |

**Dự phòng rủi ro AI chậm:** các bước sinh nội dung bằng AI đều có bản cache từ lần chạy trước — nếu live gen quá chậm (>20s) thì nói "hệ thống đang gọi model — tôi có kết quả mẫu như sau" và chuyển sang kết quả có sẵn.

---

## Cảnh 1 — Mở đầu & vấn đề (0:00–0:40)

**Thao tác:** đứng ở tab Wikipedia, chưa đụng gì.

**Nói:**
> "Khi đọc tài liệu dài trên mạng, người học gặp 3 rào cản: khó hiểu thuật ngữ chuyên ngành, khó tập trung với người có rối loạn đọc viết, và không có cách kiểm tra mình đã hiểu bài hay chưa. ReadHead là trợ lý đọc thông minh chạy ngay trong Chrome — đọc cùng bạn, giải thích, hỗ trợ tiếp cận nội dung, và kiểm tra hiểu bài — mà bạn không phải rời khỏi trang đang đọc."

---

## Cảnh 2 — Kiến trúc tổng quan (0:40–1:30)

**Thao tác:** chuyển nhanh qua 3 cửa sổ/tile: tab Wikipedia (extension) → Web Portal → `/docs` của BE.

**Nói:**
> "Hệ thống gồm 3 phần. **Một**, Chrome Extension Manifest V3: content script bơm lớp trợ giúp lên trang, Side Panel là chỗ trò chuyện với AI. **Hai**, Web Portal quản lý: thống kê đọc, lịch sử, highlight, cấu hình. **Ba**, Backend FastAPI: xác thực JWT, kho API key mã hóa AES-256, điều phối đa nhà cung cấp AI — OpenAI, Gemini, Claude và endpoint tùy chỉnh — qua SSE streaming, dữ liệu nằm trong PostgreSQL và Redis. Người dùng **tự mang key của mình** — BYOK — nên chi phí và quyền kiểm soát thuộc về người dùng."

---

## Cảnh 3 — Trợ lý đọc: chọn văn bản & hỏi AI (1:30–2:45)

**Thao tác:**
1. Trong tab Wikipedia, **bôi đen một đoạn** có thuật ngữ (vd. "mạng nơ-ron tích chập").
2. Menu nổi hiện ra → click **"Giải thích"** → toast kết quả trôi nổi trên trang.
3. Bôi đen một đoạn khác → click **"Hỏi AI"** → Side Panel mở, câu hỏi đã được nhập sẵn → Enter.

**Nói:**
> "Luồng chính của sản phẩm: tôi bôi đen đoạn khó — ReadHead chộp ngay vùng chọn, đưa ra các hành động nhanh. Giải thích đoạn này… kết quả trả về **ngay trên trang**, không cần rời đi. Tiếp theo tôi hỏi AI theo ngữ cảnh: câu hỏi được gắn sẵn nội dung đang chọn, hội thoại diễn ra trong Side Panel với **streaming thời gian thực**, và AI luôn được ràng buộc vào **ngữ cảnh trang** — nó trích dẫn đoạn nguồn, không bịa."

*(Điểm nhấn kỹ thuật nếu bị hỏi: ngữ cảnh được đóng gói thành `untrusted_web_context`, prompt chống prompt-injection, có trích dẫn `[p-N]`.)*

---

## Cảnh 4 — Hỗ trợ tiếp cận (Accessibility) (2:45–3:45)

**Thao tác:**
1. Side Panel / popup → bật **OpenDyslexic** + tăng giãn dòng → trang đổi phông tức thì.
2. Bật **đọc tiếp sinh học (bionic reading)** → vài giây → tắt, trả lại trang nguyên trạng.

**Nói:**
> "Dành cho người khó đọc: ReadHead re-render toàn trang sang phông OpenDyslexic, tăng giãn dòng, và chế độ bionic — in đậm đầu từ để mắt bám dễ hơn. Toàn bộ chạy **cục bộ**, không gửi nội dung đi đâu, và tắt một cái là trang về nguyên trạng tuyệt đối — chúng tôi coi nguyên trạng DOM của trang web là ràng buộc bất di bất dịch."

---

## Cảnh 5 — Highlight + ghi chú + Quiz (3:45–4:45)

**Thao tác:**
1. Bôi đen 1 câu → **Highlight** → popover mở → chọn màu xanh → gõ nhanh 1 ghi chú → **click ra vùng trống** (popover tự đóng — vừa fix).
2. Click vào highlight vừa tạo → popover mở lại, note còn nguyên.
3. **Cuộn xuống cuối bài** → chip đề xuất góc trái: *"Tạo bài kiểm tra?"* → click → quiz 5 câu hiện trong trang (dùng cache nếu chậm) → trả lời 2–3 câu → nộp → điểm + giải thích từng câu.

**Nói:**
> "ReadHead lưu trải nghiệm đọc lại được: highlight 4 màu kèm ghi chú, đồng bộ qua thiết bị, hoạt động cả khi offline nhờ hàng đợi đồng bộ. Và quan trọng nhất — **kiểm tra hiểu bài**: khi đọc gần hết bài, hệ thống chủ động đề xuất tạo trắc nghiệm từ chính nội dung trang. Mỗi câu có giải thích dựa trên nguồn, điểm lưu vào lịch sử để theo dõi tiến bộ. AI được ràng buộc: chỉ được ra đề từ nội dung trang, không thêm kiến thức ngoài."

---

## Cảnh 6 — Web Portal: số liệu & quản trị (4:45–5:45)

**Thao tác:** chuyển sang tab Portal.
1. **Dashboard**: chỉ vào biểu đồ theo giờ/ngày/tuần + điểm quiz.
2. Menu **Reading History** (lịch sử đọc) → chỉ vào 1 dòng.
3. Menu **Highlights** → thấy highlight + note vừa tạo trên Wikipedia.
4. **Settings**: chỉ nhanh mục API Keys (key đã mã hóa, hiện chỉ 4 ký tự cuối), model mặc định, Privacy Mode.

**Nói:**
> "Mọi thứ phản ánh về Portal. Dashboard thống kê thời lượng đọc theo giờ-ngày-tuần và điểm số các bài kiểm tra. Lịch sử đọc, highlight, hội thoại đều xem lại được. Trong Settings: BYOK vault — key được **mã hóa AES-256 trước khi chạm vào database**, giao diện chỉ bao giờ hiện hint 4 ký tự cuối. Privacy Mode: vẫn dùng được đầy đủ tính năng nhưng **không lưu nội dung hội thoại** — chỉ giữ metadata để thống kê. Kèm theo là trang quản trị cho admin: health check, tỷ lệ lỗi, phân bổ nhà cung cấp AI, quản lý người dùng."

---

## Cảnh 7 — Kỹ thuật nổi bật & kết (5:45–6:45)

**Thao tác:** quay lại tab Wikipedia, thu gọn Side Panel — nói trong khi màn hình đứng yên.

**Nói:**
> "Vài điểm kỹ thuật tôi muốn nhấn: **cô lập theo tab** — hội thoại và ngữ cảnh không trộn lẫn giữa các tab; **bền vững offline** — chỉnh sửa highlight xếp hàng đồng bộ khi có mạng; **đa nhà cung cấp AI** thống nhất qua một lớp adapter — OpenAI, Gemini, Claude hay endpoint tùy chỉnh như GLM đều dùng chung một hợp đồng; và **độ bền**: extension cập nhật giữa chừng thì tab cũ được chủ động phục hồi, có banner hướng dẫn thay vì chết âm thầm.
>
> ReadHead biến việc đọc web thụ động thành vòng lặp chủ động: đọc — hiểu — ghi nhớ — kiểm tra. Đó là toàn bộ demo. Cảm ơn thầy/cô và các bạn — tôi sẵn sàng trả lời câu hỏi."

---

## ⏱️ Bảng thời gian gộp

| Cảnh | Nội dung | Thời lượng | Cộng dồn |
|------|----------|-----------|----------|
| 1 | Mở đầu & vấn đề | 40s | 0:40 |
| 2 | Kiến trúc 3 lớp | 50s | 1:30 |
| 3 | Bôi đen → quick actions → chat | 75s | 2:45 |
| 4 | Accessibility | 60s | 3:45 |
| 5 | Highlight + Quiz | 60s | 4:45 |
| 6 | Portal dashboard → settings | 60s | 5:45 |
| 7 | Kết + điểm nhấn kỹ thuật | 60s | 6:45 |

*Cần rút còn 5:30 → cắt bớt cảnh 4 (chỉ nói, không thao tác) và lướt nhanh cảnh 6. Cần kéo dài → mở `/docs` của BE hoặc Quiz History trong portal.*

---

## 🛟 Cứu cảnh nhanh (khi demo dở)

| Sự cố | Cứu |
|-------|-----|
| AI sinh chậm / lỗi provider | "Model đang xử lý — đây là kết quả mẫu từ lần chạy trước" → dùng cache/ảnh chụp |
| Banner "đã được cập nhật" hiện | Nhấn ✕ (đã fix: không tự hiện lại) — hoặc F5 tab trước giờ G |
| Quiz chờ quá lâu | Dùng quiz có sẵn trong **Quiz History** của portal, nói "tôi demo lại phần nộp bài" |
| Side Panel trắng | Đóng/mở lại panel; nếu vẫn lỗi → portal thay thế luồng đó |
| Sai tab/lạc đường | Luôn quay về 1 "trạm an toàn": tab Wikipedia ở đầu trang |
