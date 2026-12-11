# Validation Checklist — ReadHead (BE + FE)

> **Mục đích:** liệt kê ĐẦY ĐỦ các case/kịch bản có thể xảy ra với **từng chức năng** của từng trang giao diện hệ thống, dưới **6 góc nhìn vai trò**, làm đầu vào cho bước **validate**.
>
> **Phạm vi:** toàn bộ hệ thống — 4 bề mặt Chrome Extension + 19 route Web Portal + trạng thái dùng chung (cross-cutting).
>
> **Tổng:** **92 chức năng · 885 case** (số liệu đếm tự động từ các file con).

---

## 1. Cấu trúc bộ docs

| File | Khu vực | Chức năng | Case |
|---|---|---|---|
| [01-extension-popup.md](01-extension-popup.md) | Extension — Action Popup | 4 | 35 |
| [02-extension-inpage.md](02-extension-inpage.md) | Extension — In-page content script (bubble, toast, highlight, chips, chat 2 chế độ, rebind, preflight, SSE, quiz) | 18 | 235 |
| [03-extension-onboarding-pdf.md](03-extension-onboarding-pdf.md) | Extension — Onboarding wizard + token handoff + PDF | 6 | 71 |
| [04-portal-public-auth.md](04-portal-public-auth.md) | Portal — 7 route public + OAuth + handoff | 8 | 89 |
| [05-portal-home-help.md](05-portal-home-help.md) | Portal — Trang chủ (Help Center) | 6 | 29 |
| [06-portal-account-dashboard.md](06-portal-account-dashboard.md) | Portal — `/account`, `/dashboard` | 11 | 102 |
| [07-portal-settings-preferences.md](07-portal-settings-preferences.md) | Portal — `/settings` (13 nhóm), `/preferences` | 17 | 121 |
| [08-portal-data-pages.md](08-portal-data-pages.md) | Portal — `/highlights`, `/conversations`, `/quiz` | 7 | 71 |
| [09-portal-admin.md](09-portal-admin.md) | Portal — Admin (users, telemetry, feedback) | 6 | 52 |
| [10-cross-cutting.md](10-cross-cutting.md) | Dùng chung — auth lifecycle, offline/outbox, sync conflict, i18n/theme, MV3 lifecycle | 9 | 80 |
| [11-coverage-matrix.md](11-coverage-matrix.md) | Ma trận phủ: ánh xạ 100% trang FE ↔ F-ID + audit chống sót | — | — |

## 2. Sáu góc nhìn vai trò

| Vai trò | Lăng kính validate — những gì vai trò này tìm trong từng case |
|---|---|
| **SA** (Solution Architect) | Ranh giới component & contract, nhất quán state/kiến trúc, single source of truth, luồng dữ liệu đa ngữ cảnh (multi-tab/multi-device), coupling FE↔BE |
| **OPS** (DevOps) | Config/env build, deployment, monitoring/telemetry, service degraded (Redis/BE down), rate limit & cooldown, version drift, backup/restore |
| **BA** (Business Analyst) | Luật nghiệp vụ đúng với spec owner, copy thông điệp (anti-enumeration, disclosure), consent flow, scope MVP vs post-MVP, user value từng luồng |
| **SEC** (Security) | AuthN/AuthZ, token & session lifecycle, PII/masking, BYOK key leakage, XSS/injection/sandbox, override có audit, anti-enumeration, open-redirect |
| **DEV** (Developer) | Xử lý đúng từng mã lỗi, edge case, race condition, optimistic rollback, hydration/loading skeleton, tombstone, empty state |
| **QA** (Tester) | Tính khả thi chạy test: dữ liệu/môi trường, boundary values, kịch bản E2E thật, regression, determinism, mock/stub |

## 3. Quy ước checklist

### 3.1 Định dạng

Mỗi chức năng là một mục `## F## · Tên`, kèm **trace** (nguồn FE/BE) và bảng case. **Mọi case chạy bằng thao tác trên giao diện FE** — bảng tách bạch bước thao tác và điều hiển thị:

```markdown
| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Mở popup → gạt master switch TẮT | Bubble/chat/highlight biến mất ngay trên tab; DOM trang sạch | - [ ] | | - [ ] | | - [ ] | - [ ] | |
```

- **Thao tác trên FE** = bước người test thực hiện trên giao diện (mở trang nào, bấm nút nào, nhập gì) — bắt đầu bằng tag taxonomy (HP/BD/ER/NET/SYNC/UI/SEC/QA).
- **Kỳ vọng hiển thị** = điều phải hiện ra trên màn hình sau thao tác (copy, trạng thái, element), diễn đạt bằng ngôn ngữ UI. Mã lỗi BE chỉ xuất hiện dạng "khi hệ thống trả lỗi X, màn hình hiện Y" hoặc trong dòng Trace.
- **Không có case nào yêu cầu gọi API trực tiếp / kiểm payload / inspect network làm phương pháp test.** DevTools console chỉ dùng ở case SEC để kiểm không lộ token/PII.
- Ô chứa `- [ ]` ở cột vai trò = case **phải được vai trò đó validate**. Tick thành `[x]` khi PASS.
- Ô trống = vai trò không áp dụng.
- Cột **Ghi chú**: fail/blocked/điểm cần chú ý khi validate. Ký hiệu đề xuất: `❌ FAIL — lý do` · `⏸ BLOCKED — thiếu gì` · `⚠︎` = spec im lặng, cần owner chốt trước khi validate.

### 3.2 Trace (nguồn đối chiếu — chỉ BE + FE, không dùng tài liệu SRS/HCI)

Mỗi chức năng truy vết về:

**FE** (`ReadHead-FE/.docs/`):
- `ui/web-dashboard.md` — bản đồ 19 route portal (§2 public, §3 trang chủ, §4 trang cá nhân 7 sub-page, §5 admin, §6 shared states) — **nguồn liệt kê chức năng chính theo từng trang**
- `ui/extension-surfaces.md` — bản đồ 4 bề mặt extension (§2 popup, §3 in-page, §4 session chat, §5 wizard, §6 PDF)
- `api/backend-contract.md`, `api/extension-backend-contract.md`, `api/sse-streaming.md`
- `technical/auth-flow.md`, `technical/state-management.md`, `technical/i18n.md`
- `architecture/decisions.md` — ADR-01…20 (mỗi ADR được trích ở đúng case)
- `knowledge/known-issues.md` (10 nhóm edge case), `knowledge/spec-gaps.md` (GAP-01…08 đã chốt)

**BE** (`ReadHead-BE/.docs/`):
- `api/endpoints.md` — 58 API JWT mode (BE-35); endpoint cụ thể trích ở từng chức năng
- `api/error-codes.md` — registry mã lỗi + **Error → Client Action Matrix** (§3) là quy tắc ứng xử chung
- `technical/auth-flow.md`, `database/schema.md`, `architecture/decisions.md`
- `development/implementation-status.md` (Live BE-xx), `development/e2e-scenarios.md` (G0–G10), `knowledge/known-issues.md`, `knowledge/constraints.md`

### 3.3 Quy tắc ứng xử toàn cục (trích `error-codes.md` §3 — áp cho mọi case)

1. **Không bao giờ auto-resubmit** yêu cầu AI thất bại — retry có giới hạn, user-visible, giữ draft.
2. **`TOKEN_EXPIRED`** là mã duy nhất được refresh-then-retry tự động; các mã auth khác → đăng nhập lại.
3. **Honor `Retry-After`** — không bao giờ tự đặt giá trị.
4. **Privacy check fail-closed** — không có code path gửi khi check không chạy được.
5. **Sync conflict không bao giờ ghi đè im lặng** — luôn UI quyết định của user.
6. **5xx** → giữ local state/drafts; retry idempotent reads có delay; `PERSISTENCE_FAILED` → "Not saved" + Copy.

## 4. Môi trường & dữ liệu test bắt buộc

| Hạng mục | Yêu cầu |
|---|---|
| BE auth mode | **JWT mode** (58 API, BE-35) — KHÔNG validate auth trên X-User-ID dev mode; nếu dev mode bật, các case auth chỉ chạy được phần đọc |
| Tài khoản | 1 user thường (có dữ liệu đọc), 1 admin, 1 user suspended, 1 user chưa verify email, 1 tài khoản OAuth-only (không password), 2 user để test sync/isolation |
| Provider AI | ≥2 provider hợp lệ (đổi provider, quota test); 1 key invalid (validate fail); 1 key stale >30 ngày |
| Hạ tầng | Redis chạy (test cả stop → `503 SERVICE_DEGRADED`); Resend API key (email verify/reset); OAuth credentials Google + GitHub (test cả trường hợp chưa config) |
| Trình duyệt | Chrome ≥116 (sidePanel API); profile thứ 2 cho multi-account; network throttle/offline qua DevTools |
| Dữ liệu trang | Trang tĩnh thường, SPA (Medium/Substack), paywall/obfuscated, iframe cross-origin, strict-CSP, PDF text + PDF scanned, domain blacklist |

## 5. Thứ tự validate đề xuất

1. **10-cross-cutting** — hợp đồng chung; fail ở đây làm sai lệch mọi trang.
2. **04-portal-public-auth** — cửa vào hệ thống; không auth đúng thì không validate sâu được.
3. **02-extension-inpage** + **07-portal-settings-preferences** — 2 khu vực rủi ro nhất (235 + 121 case).
4. **01, 03** (extension còn lại) → **05, 06, 08** (portal còn lại) → **09** (admin, cần bộ tài khoản admin riêng).
5. Rà soát chéo: các case trùng (ghi chú trong file) chỉ cần PASS một lần.

## 6. Quản lý kết quả validate

- Mỗi file con có phần **Tổng kết** cuối file: cập nhật số case PASS/FAIL sau đợt validate.
- Case `⚠︎` cần owner chốt trước khi validate (~50 case, liệt kê đầy đủ trong từng file; nhóm chính):
  - **Mâu thuẫn spec nội tại (ưu tiên chốt nhất):** `02` F06-C15 (highlight offline: outbox ADR-07 vs "KHÔNG queue" §3.4).
  - **`LAST_ADMIN_LOCKOUT` status:** `09` F03-C3 — xác nhận đã Live (BE-27) trước khi validate.
  - **Auth/security behavior:** `04` F01-C8 (password hint theo byte), F02-C9 (banned copy), F04-C6/C7/C8 (reset policy), F05-C6; `06` F02-C11, F03-C4, F05-C7; `07` F08-C6 (consent gaze per-device), F13-C7.
  - **URL/session semantics:** `02` F01-C6 (domain normalization), F02-C4/C5 (hash/query change), F11-C9 (URL normalization); `05` F01-C6; `01` F03-C3 (URL config thiếu).
  - **Behavior trong lúc stream chạy:** `02` F04-C15, F16-C12, F17-C5; `07` F12-C6, F14-C7; `08` F04-C7/C8; `06` F05-C6.
  - **Sync/consent semantics:** `02` F06-C16, F07-C14, F09-C5; `07` F07-C3, F11-C5, F12-C4/C5/C9, F16-C5; `08` F01-C9, F01-C12, F02-C10, F03-C9/C10, F05-C6, F07-C6; `10` F03-C8 (logout với outbox pending), F08-C8 (telemetry offline).
- Sau validate, kết quả tổng hợp được dùng để: (a) lập bug list, (b) cập nhật `knowledge/known-issues.md`, (c) bổ sung RTM/audit nếu cần.
