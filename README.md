# ReadHead — Intelligent Reading Assistant

An AI-driven reading companion built according to ISO/IEC/IEEE 29148:2018 standards, designed to help readers comprehend, summarize, translate, and interact with web articles and digital reading materials in real time.

---

## 📁 Repository Structure

```
ReadHead/
├── ReadHead-BE/          # Backend API Service (FastAPI, PostgreSQL, Redis, SQLAlchemy)
└── ReadHead-FE/          # Frontend Clients (Chrome Extension Manifest V3 & Web Management Portal)
```

- **[ReadHead-BE](file:///c:/Users/Asus/Desktop/ReadHead/ReadHead-BE/README.md)**: Unified AI gateway, AES-256 BYOK vault, SSE streaming engine, multi-device sync, and platform admin telemetry.
- **[ReadHead-FE](file:///c:/Users/Asus/Desktop/ReadHead/ReadHead-FE/README.md)**: Chrome Side Panel, In-page Shadow DOM quick actions, Dyslexia typography re-rendering, User Dashboard, and Admin Portal.

---

## 📜 Specifications & Documentation
- **Core Requirements (ISO 29148)**: BRS, OpsCon, StRS, SyRS, RTM, and SRS Draft 0.1 located in `.docs/HCI*.md` (repository root).
- **Backend Technical Docs**: Located in `ReadHead-BE/.docs/`.
- **Frontend Technical Docs**: Located in `ReadHead-FE/.docs/`.

---

## 🚀 Hướng dẫn chạy dự án

Tài liệu này hướng dẫn chạy toàn bộ hệ thống local: **backend (FastAPI + PostgreSQL + Redis)** → **build extension Chrome** → **(tuỳ chọn) web portal** → **thiết lập lần đầu trong extension**.

> Hướng dẫn đầy đủ từng bước kèm xử lý lỗi: [`ReadHead-FE/.docs/huong-dan-cai-dat-va-su-dung.md`](./ReadHead-FE/.docs/huong-dan-cai-dat-va-su-dung.md). Các lệnh dưới đây viết cho PowerShell (Windows); trên Linux/macOS thay `.\.venv\Scripts\Activate.ps1` bằng `source .venv/bin/activate` và `Copy-Item` bằng `cp`.

### 1. Yêu cầu môi trường

| Thành phần | Phiên bản |
|---|---|
| Python | **3.12** |
| Node.js | **22.12+** (kèm npm, dùng lockfile) |
| Docker | Docker Desktop / Engine với `docker compose` |
| Chrome/Chromium | **116+** |
| API key | Gemini / OpenAI / Anthropic Claude (BYOK — nhập sau trong extension) |

```powershell
python --version; node --version; docker --version; docker compose version
```

### 2. Chạy backend (ReadHead-BE)

Mở terminal thứ nhất:

```powershell
cd ReadHead\ReadHead-BE

# 2.1. Môi trường Python + dependency
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-dev.txt

# 2.2. File cấu hình (chỉ khi CHƯA có .env — nếu có rồi thì giữ nguyên để không mất khóa mã hóa)
Copy-Item .env.example .env
# Tạo khóa mã hóa 32 byte (base64) rồi dán vào ENCRYPTION_MASTER_KEY trong .env:
python -c "import base64, secrets; print(base64.b64encode(secrets.token_bytes(32)).decode())"
```

Cấu hình tối thiểu trong `ReadHead-BE/.env`:

```dotenv
ENVIRONMENT=development
DEV_USER_ID_AUTH_ENABLED=true
PORT=8000
POSTGRES_PORT=5432
REDIS_PORT=6379
DATABASE_URL=postgresql+asyncpg://readhead_user:readhead_password@localhost:5432/readhead_db
REDIS_URL=redis://localhost:6379/0
ENCRYPTION_MASTER_KEY=<khóa base64 vừa tạo>
CURRENT_KEY_VERSION=v1
CORS_ORIGINS=chrome-extension://*,http://localhost:5173,http://127.0.0.1:5173,http://localhost:5174
```

Lưu ý:
- Nếu cổng 5432/6379 bận: đổi `POSTGRES_PORT`/`REDIS_PORT` **và** cổng trong `DATABASE_URL`/`REDIS_URL` cho khớp.
- `ENCRYPTION_MASTER_KEY` là khóa của **server** (mã hóa BYOK), khác API key provider. Khi đã lưu key trong DB, giữ nguyên khóa này.
- Chế độ mặc định là **User ID local** (không cần đăng nhập). Muốn dùng luồng **JWT + portal đăng nhập email/mật khẩu**: đặt `DEV_USER_ID_AUTH_ENABLED=false`, thêm `JWT_SECRET_KEY`, restart API.

```powershell
# 2.3. PostgreSQL + Redis (Docker)
docker compose up -d
docker compose ps        # chờ postgres + redis healthy

# 2.4. Khởi tạo schema (backend KHÔNG tự migrate khi khởi động)
alembic upgrade head

# 2.5. Chạy API
uvicorn app.main:app --host 127.0.0.1 --port 8000 --no-access-log
```

Kiểm tra backend đang chạy:

| Địa chỉ | Kết quả |
|---|---|
| `http://localhost:8000/api/v1/health/live` | `status: "alive"` |
| `http://localhost:8000/api/v1/health` | `status: "healthy"` (khi PostgreSQL + Redis ổn) |
| `http://localhost:8000/docs` | Swagger UI |

Tạo user dev (chế độ User ID):

```powershell
python -m app.cli.create_dev_user --email reader@readhead.local --name "Local Reader"
# → ghi lại user_id (UUID) để nhập vào extension
```

### 3. Build và cài extension Chrome (ReadHead-FE)

Mở terminal thứ hai:

```powershell
cd ReadHead\ReadHead-FE

# 3.1. Dependency + cấu hình
npm ci
Copy-Item .env.example .env   # chỉ khi chưa có .env
```

Kiểm tra `ReadHead-FE/.env`:

```dotenv
VITE_API_BASE_URL=http://localhost:8000
VITE_AI_STREAM_ENDPOINT=/api/v1/ai/stream
VITE_APP_ENV=development
```

> `VITE_API_BASE_URL` chỉ là origin — **không thêm** `/api/v1`. Đổi địa chỉ backend thì sửa ở đây rồi build lại.

```powershell
# 3.2. Build extension (bao gồm type-check)
npm run build
# → kết quả: ReadHead-FE/dist-extension/manifest.json
```

Nạp vào Chrome:

1. Mở `chrome://extensions`.
2. Bật **Developer mode**.
3. **Load unpacked** → chọn thư mục `ReadHead-FE/dist-extension` (thư mục chứa `manifest.json`).
4. Ghim ReadHead trên thanh Extensions.
5. Sau khi cài/reload extension, tải lại các tab bài viết đang mở để content script được inject.

### 4. (Tuỳ chọn) Web portal

```powershell
cd ReadHead\ReadHead-FE
npm run build:web
npm run preview:web
# → http://127.0.0.1:5174/portal/  và  /help/
```

Portal cần origin `5174` trong `CORS_ORIGINS` của backend (đã có trong cấu hình tối thiểu ở trên).

### 5. Thiết lập lần đầu trong extension

1. **Kết nối hồ sơ** — mở popup ReadHead:
   - *Chế độ User ID (mặc định)*: **Người dùng mới** → nhập tên hiển thị + địa chỉ máy chủ (`http://127.0.0.1:8000`) → **Tạo hồ sơ & bắt đầu**. Hoặc **Đã có hồ sơ** → dán UUID từ bước 2.5.
   - *Chế độ JWT*: mở Side Panel → đăng nhập qua portal (`http://localhost:5174`) bằng email/mật khẩu.
2. **Thêm API key (BYOK)**: Cài đặt & API key → chọn provider (Gemini/OpenAI/Claude) → dán key → **Xác thực & lưu key**. Key được mã hoá AES-256-GCM ở backend.
3. **Chọn model + ngôn ngữ dịch** ở mục Tùy chọn đọc → **Lưu tùy chọn**. *Lưu key và lưu tùy chọn là hai bước riêng.*
4. **Bật ReadHead** bằng công tắc trong popup.

### 6. Sử dụng hằng ngày

| Thao tác | Cách làm |
|---|---|
| Đọc toàn bài | Mở bài viết → Side Panel (`Ctrl+Shift+Y`, chuột phải → *Mở ReadHead Side Panel*, hoặc nút trong popup) → **Đọc nội dung trang này** → chọn tác vụ (Hỏi AI / Giải thích / Tóm tắt / Dịch) → Gửi |
| Hỏi theo đoạn | Bôi đen đoạn (≥2 từ) → menu nổi (Giải thích / Tóm tắt / Dịch / Hỏi AI) → đoạn được đưa vào Side Panel → Gửi |
| Quiz sau khi đọc | Đọc trang → tab **Quiz** → **Tạo quiz từ bài đang đọc** |
| Ghi chú highlight | Bôi đen → **Lưu đoạn** → thêm ghi chú/màu |
| Tắt/bật tạm thời | Công tắc **ReadHead** trong popup (trạng thái được nhớ qua lần khởi động Chrome sau) |
| Cuộc trò chuyện mới | Nút **+** trên thanh công cụ Side Panel |
| Dừng phản hồi | Nút **Dừng phản hồi** khi đang stream |

### 7. Lần chạy sau

```powershell
# Backend
cd ReadHead\ReadHead-BE
.\.venv\Scripts\Activate.ps1
docker compose up -d
# nếu mã mới có migration: alembic upgrade head
uvicorn app.main:app --host 127.0.0.1 --port 8000 --no-access-log

# Frontend (chỉ khi sửa mã hoặc đổi địa chỉ backend)
cd ReadHead\ReadHead-FE
npm run build
# → chrome://extensions → Reload ReadHead → tải lại tab bài viết
```

Dừng hệ thống: `Ctrl+C` terminal API; `docker compose stop` để dừng PostgreSQL/Redis **giữ dữ liệu** (tránh `docker compose down -v` — xóa volume).

### 8. Lệnh cho nhà phát triển

```powershell
# Frontend — trong ReadHead-FE
npm run type-check
npm run lint
npm test
npm run build

# Backend — trong ReadHead-BE (venv đang bật)
python -m pytest tests/ -q
```

Kiểm thử tích hợp full (PostgreSQL/Redis container dùng một lần rồi tự dọn):

```powershell
python tests/run_integration.py --report-dir $env:TEMP\readhead-integration-report
```

### 9. Lỗi thường gặp

| Hiện tượng | Xử lý |
|---|---|
| `port is already allocated` | Đổi `POSTGRES_PORT`/`REDIS_PORT` + cổng trong URL; cổng API thì đổi `--port` + `VITE_API_BASE_URL` rồi build lại |
| Lỗi `ENCRYPTION_MASTER_KEY` khi start | Thay placeholder bằng base64 đúng 32 byte (lệnh ở bước 2.2) |
| `DEV_USER_ID_AUTH_ENABLED is only allowed in development` | Đặt `ENVIRONMENT=development` |
| Backend 401 khi gọi bằng User ID | Kiểm tra UUID đúng, user active, flag đang bật; thử `GET /users/me` trong Swagger với header `X-User-ID` |
| Lỗi CORS | Thêm origin frontend/extension vào `CORS_ORIGINS`, restart API; đổi `.env` frontend phải build lại + reload extension |
| `npm ci`/build lỗi Node engine | Kiểm tra Node ≥ 22.12 |
| Không nạp được extension | Chọn đúng thư mục `dist-extension` (chứa `manifest.json`); xem tab Errors trong `chrome://extensions` |
| Menu nổi không hiện | Chọn ≥ 2 từ trong nội dung không editable; tải lại trang sau khi cài/reload extension |
| Nút gửi khoá / "Thêm API key" | Đọc nguồn trang trước; lưu key active; chọn provider/model + **Lưu tùy chọn** |
| `KEY_VALIDATION_FAILED` | Key đúng provider, còn hiệu lực, đủ quyền model; thay key trong Options |
| `UNSUPPORTED_MODEL` | Chọn model thuộc provider đang chọn và tài khoản được phép dùng |
| `RATE_LIMIT_EXCEEDED` | Đợi theo thời gian phản hồi; mặc định tối đa 2 stream đồng thời/user |
| health trả `degraded` | Kiểm tra Redis (`docker compose ps`, logs) |

### 10. Tài liệu liên quan

- Hướng dẫn chi tiết đầy đủ (kèm chia sẻ backend dùng chung, tunnel SSE): [`ReadHead-FE/.docs/huong-dan-cai-dat-va-su-dung.md`](./ReadHead-FE/.docs/huong-dan-cai-dat-va-su-dung.md)
- Backend — setup & lệnh vận hành: [`ReadHead-BE/.docs/development/setup.md`](./ReadHead-BE/.docs/development/setup.md) · [`commands.md`](./ReadHead-BE/.docs/development/commands.md) · [`environment-variables.md`](./ReadHead-BE/.docs/technical/environment-variables.md)
- Frontend — setup & commands: [`ReadHead-FE/.docs/development/setup.md`](./ReadHead-FE/.docs/development/setup.md) · [`commands.md`](./ReadHead-FE/.docs/development/commands.md)
- API contract: [`ReadHead-BE/.docs/api/endpoints.md`](./ReadHead-BE/.docs/api/endpoints.md) · [`ReadHead-FE/.docs/api/backend-contract.md`](./ReadHead-FE/.docs/api/backend-contract.md)
