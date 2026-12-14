# Coverage Matrix — Đối chiếu bản đồ trang FE ↔ Validation Checklist

> **Mục đích:** chứng minh bộ validation **phủ 100%** bản đồ giao diện đã phê duyệt (FE Spec v2): từng route/bề mặt trong `ui/web-dashboard.md` §7 (route map) và `ui/extension-surfaces.md` §1 ánh xạ tới file + F-ID tương ứng. Dùng để rà sót trước khi kết thúc validate.

---

## 1. Chrome Extension — 4 bề mặt (`extension-surfaces.md` §1)

| Bề mặt spec | Section spec | File validation | F-ID | Ghi chú |
|---|---|---|---|---|
| 1. Action Popup | §2 | 01-extension-popup.md | F01–F04 | Chỉ master switch + "Đi tới trang chủ" |
| 2. In-page — domain gate & lifecycle | §3.1 | 02-extension-inpage.md | F01–F03 | |
| 2. In-page — floating action bubble | §3.2 | 02-extension-inpage.md | F04 | 5 action |
| 2. In-page — toast kết quả | §3.3 | 02-extension-inpage.md | F05 | |
| 2. In-page — highlight popover | §3.4 | 02-extension-inpage.md | F06 | |
| 2. In-page — hint chips (dwell + gaze) | §3.5 | 02-extension-inpage.md | F07–F09 | dwell / gaze / insight chip |
| 2. In-page — chat surface 2 chế độ | §3.6 | 02-extension-inpage.md | F10 | bubble / side panel |
| 2. In-page — session chat & hỏi đáp | §4.1–4.2 | 02-extension-inpage.md | F11–F12 | rebind + context payload |
| 2. In-page — preflight sensitive | §4.2 | 02-extension-inpage.md | F13 | |
| 2. In-page — message feed & streaming | §4.3 | 02-extension-inpage.md | F14–F15 | SSE + feedback |
| 2. In-page — quiz trong chat | §4.4 | 02-extension-inpage.md | F16 | |
| 2. In-page — quản lý hội thoại tối giản | §4.5 | 02-extension-inpage.md | F17 | |
| 2. In-page — shared states | §4.6 | 02-extension-inpage.md | F18 | |
| 3. Onboarding wizard | §5 | 03-extension-onboarding-pdf.md | F01–F05 | + token handoff |
| 4. PDF extraction path | §6 | 03-extension-onboarding-pdf.md | F06 | |

## 2. Web Portal — 19 routes (`web-dashboard.md` §7 route map)

| Route | Auth | Section spec | File validation | F-ID |
|---|---|---|---|---|
| `/register` | Public | §2.1 | 04-portal-public-auth.md | F01 |
| `/login` (+ handoff) | Public | §2.2, §2.6 | 04-portal-public-auth.md | F02, F07 |
| `/forgot-password` | Public | §2.3 | 04-portal-public-auth.md | F04 |
| `/reset-password` | Public | §2.3 | 04-portal-public-auth.md | F04 |
| `/verify-email` | Public | §2.4 | 04-portal-public-auth.md | F05 |
| `/goodbye` | Public | §2.5 | 04-portal-public-auth.md | F06 |
| `/connect-extension` | Public (handoff) | §2.6 | 04-portal-public-auth.md | F07 |
| `/` (Trang chủ = Help Center) | User | §3 | 05-portal-home-help.md | F01–F06 |
| `/account` | User | §4.1 | 06-portal-account-dashboard.md | F01–F05 |
| `/dashboard` | User | §4.2 | 06-portal-account-dashboard.md | F06–F11 |
| `/settings` | User | §4.3 | 07-portal-settings-preferences.md | F01–F15 |
| `/preferences` | User | §4.4 | 07-portal-settings-preferences.md | F16–F17 |
| `/highlights` | User | §4.5 | 08-portal-data-pages.md | F01–F02 |
| `/conversations` | User | §4.6 | 08-portal-data-pages.md | F03–F04 |
| `/quiz` | User | §4.7 | 08-portal-data-pages.md | F05–F07 |
| `/admin` (guard) | Admin | §5 | 09-portal-admin.md | F01 |
| `/admin/users` | Admin | §5.1 | 09-portal-admin.md | F02–F04 |
| `/admin/telemetry` | Admin | §5.2 | 09-portal-admin.md | F05 |
| `/admin/feedback` | Admin | §5.3 | 09-portal-admin.md | F06 |

## 3. Shared web states (`web-dashboard.md` §6) + BE cross-cutting

| Hạng mục | Section spec | File validation | F-ID |
|---|---|---|---|
| Skeleton loaders / splash / bfcache / suspended | §6 | 10-cross-cutting.md | F01–F02, F08 |
| Auth refresh & logout lifecycle | BE `endpoints.md` §2.5–2.6 | 10-cross-cutting.md | F03 |
| Offline draft / anti-auto-retry | `known-issues.md` §8 | 10-cross-cutting.md | F04 |
| Outbox & single-writer sync (ADR-07/16) | BE `endpoints.md` §8 | 10-cross-cutting.md | F05 |
| Sync conflict & cursor (ADR-13) | BE `endpoints.md` §8.1 | 10-cross-cutting.md | F06 |
| Multi-account purge | `known-issues.md` §7 | 10-cross-cutting.md | F07 |
| i18n / theme / telemetry / MV3 lifecycle | `i18n.md`, FE-31, `known-issues.md` §10 | 10-cross-cutting.md | F08–F09 |

## 4. Rà soát chống sót (audit trail)

- ✅ 19/19 route portal được phủ (khớp bảng §7 của `web-dashboard.md`).
- ✅ 4/4 bề mặt extension được phủ.
- ✅ 13/13 nhóm setting §4.3 được phủ trong file 07 (BYOK → Privacy Center + rules PATCH).
- ✅ 10/10 nhóm known-issues được tham chiếu (§1 SPA → file 02 F02; §2 paywall → 02 F12; §3 side panel → 02 F10; §4 dwell → 02 F07; §5–6 typography → 02 F03 + 07 F09; §7 multi-account → 10 F07; §8 offline → 10 F04; §9 iframe → 02 F04; §10 MV3 → 02 F03 + 10 F09).
- ✅ 8/8 GAP đã chốt được phản ánh: GAP-01 (02 F12-C2), GAP-02 (08 F01), GAP-03 (02 F11 — explicit rebind only), GAP-04 (02 F16-C3), GAP-05 (07 F06 — chat follow-up + personalization), GAP-06 (04 F04–F05), GAP-07 (phân trang portal↔extension), GAP-08 (07 F05).
- ⚠️ ~50 case cần owner chốt trước validate (nhóm theo chủ đề tại README §6).

## 5. Nguồn chưa đưa vào checklist (cố ý)

- SRS/HCI (`ReadHead/.docs/HCI*.md`) — theo yêu cầu owner, trace chỉ dùng BE + FE.
- `ReadHead-BE/.docs/development/e2e-scenarios.md` (G0–G10) — dùng như nguồn cross-check khi validate, không nhân bản vào checklist.

---

## 6. Trạng thái validate campaign (đợt 12/2026)

Số liệu đếm tự động trên role-cells (`- [x]` / `- [ ]`) — 1 case có thể có nhiều role-cell.

| File | Phạm vi | Tick / tổng cells | Trạng thái |
|---|---|---|---|
| 01-extension-popup | Extension popup (MV3) | 0 / 96 | chờ owner — cần extension thật trong Chrome |
| 02-extension-inpage | In-page (bubble, chips, chat, quiz) | 0 / 599 | chờ owner — cần extension thật; 6 case gaze chờ feature work getUserMedia |
| 03-extension-onboarding | Wizard + PDF + token handoff | 0 / 197 | chờ owner — handoff portal→extension cần retest 5 phút (đang chờ owner) |
| 04-portal-public-auth | Public auth (register/login/reset/verify/handoff) | 504 / 505 | ✅ đã validate đợt trước (bugs #11–#15 đã fix) |
| 05-portal-home-help | Help center | 80 / 81 | ✅ đã validate đợt trước |
| 06-portal-account-dashboard | Account + dashboard | 264 / 265 | ✅ đã validate đợt trước |
| 07-portal-settings-preferences | Settings + preferences (BYOK, privacy) | 288 / 323 | phần API/logic đã tick; 35 cells UI-thuần + 6 gaze → owner |
| 08-portal-data-pages | Highlights/conversations/quiz | 168 / 179 | ✅ có section Trạng thái riêng (11 cells còn lại UI-thuần) |
| 09-portal-admin | Admin portal | 108 / 141 | 30/52 case tick tầng BE/API (probe 65/65); REAL BUG #17/#18 đã fix (PR #60 — **đã merge**, main @ `f8140ac`) |
| 10-cross-cutting | Shared states portal + extension | 84 / 208 | 31 case portal-side tick qua 5 probe (69/69 checks); 3 finding ĐÃ xử lý theo owner-chốt (12/2026) + REAL BUG #19 đã fix; extension/2-máy → owner |

**Probe real-stack đã chạy (tất cả PASS, self-cleaning):** file 08 (`probe-f08a/b`), file 09 (`probe-f09a` 33/33 + `probe-f09b` 32/32), file 10 (`probe-f10a` 23/23, `f10b` 7/7, `f10c` 6/6, `f10d` 15/15, `f10e` 18/18 — probe mới cho các fix owner-chốt).

**Bugs đã fix trong campaign:** #11–#15 (FE: wizard heal, retry đọc, portal i18n/logout, master-switch, model selector + handoff heal), #16 + ADR-01 dual delivery (BE PR #59 — đã merge), #17 (telemetry poisoned bucket) + #18 (PII phone pattern) (BE PR #60 — **đã merge**, main @ `f8140ac`), #19 (FE: logout portal thiếu Bearer → phiên không được thu hồi phía server — đã fix + probe-f10e xác nhận; phát hiện khi triển khai fix F07-C3).

**Owner đã chốt (12/2026) — 3 finding file 10:** F02-C6 = behavior-detect qua `visibilitychange` (không polling nền); F03-C3/C4 = giữ banner + Thử lại, thêm auto-retry 1 nhịp khi `online`, spec `web-dashboard.md` §6 đã sửa theo; F07-C3 = sid guard trong `tokenStore` (từ chối adopt phiên khác + notice riêng → `/login`).

**Chờ owner:**
1. Retest extension 5 phút (reload → login portal → "Kết nối với extension" → model Gemini hiện, hết lag) để chốt file 03 handoff + file 09 rows UI.
2. Test extension-side cho file 01/02/03 + các row extension của file 10 (F04/F05/F06/F09) với 2 máy thật.
3. Email thật qua SMTP (file 09 F04-C6).

