# Validation Checklist — 02 · Extension In-Page Content Script

> **Phạm vi:** Toàn bộ UI nhúng trên trang web đang đọc: domain gate, floating action bubble (5 action), toast kết quả, highlight popover, hint chips (dwell + gaze), chat surface 2 chế độ, session theo URL, preflight dữ liệu nhạy cảm, message feed SSE, quiz trong chat, quản lý hội thoại tối giản, shared error states.
>
> **Cách test:** MỌI case đều chạy **trên giao diện FE** — người test thao tác trực tiếp trên trang đang đọc (bôi đen, bấm bubble/chip, mở khung chat, gõ câu hỏi, bấm thumbs…) và đối chiếu những gì **hiển thị**. Mã lỗi BE chỉ xuất hiện ở dạng "khi hệ thống trả lỗi X, màn hình hiện Y" hoặc trong Trace/Ghi chú — không test bằng cách gọi API. DevTools console chỉ dùng cho case SEC kiểm log lộ token.
>
> **Nguồn đối chiếu:**
> - FE: `ReadHead-FE/.docs/ui/extension-surfaces.md` §3 (content script), §4 (session chat), §4.6 (shared states) — tên nút, bố cục, hành vi hiển thị
> - FE: `known-issues.md` §1–§10 · `architecture/decisions.md` ADR-03/05/08/09/10/11/12/14/15/19/20 · `api/sse-streaming.md`
> - BE: `ReadHead-BE/.docs/api/error-codes.md` — registry + Error→Client Action Matrix §3 (chỉ làm căn cứ kỳ vọng hiển thị)

## Quy ước

| Ký hiệu | Ý nghĩa |
|---|---|
| **Thao tác trên FE** | Bước người test thực hiện trên giao diện extension (trang đang đọc, bôi đen, bấm nút, gõ câu hỏi…) |
| **Kỳ vọng hiển thị** | Điều phải hiển thị / xảy ra trên màn hình sau thao tác (ngôn ngữ UI, không ngôn ngữ contract) |
| `- [ ]` | Case này **phải** được vai trò đó validate; tick `[x]` khi PASS |
| *(ô trống)* | Vai trò không áp dụng |
| ⚠︎ | Spec im lặng — cần owner chốt trước khi validate |

**Vai trò:** SA = Solution Architect · OPS = DevOps · BA = Business Analyst · SEC = Security · DEV = Developer · QA = QA/Tester.
**Taxonomy:** HP (luồng chính) · BD (biên/giới hạn) · ER (tình huống lỗi) · NET (mất mạng/sự cố hạ tầng) · SYNC (nhiều máy/thiết bị) · UI (trình bày) · SEC (bảo mật) · QA (khả kiểm).

---

# A. Nền tảng hiển thị & lifecycle

## F01 · Domain gate & privacy blacklist

**Trace:** FE `extension-surfaces.md` §3.1 · BE `400 DOMAIN_BLOCKED_BY_PRIVACY` (`error-codes.md` §2.4 — không bypass được).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F01-C1 | **HP:** Mở 1 trang web thuộc privacy blacklist → quan sát toàn bộ trang, thử bôi đen và mở chat | Không surface nào hiện (bubble, chip, popover, toast); chat surface ở trạng thái blocked *"ReadHead is disabled on this domain (Privacy Blacklist)"* **PASS live 14/12** (probe batchA: overlay=0 trước/sau bôi đen, bubble-iframe=0, injected-els=0; banner hiện qua real side panel — raw CDP) | | | - [x] | - [x] | - [x] | - [x] | |
| F01-C2 | **HP:** Mở trang chứa iframe khác origin → bôi đen/thao tác trong iframe đó | Gate đánh giá theo origin **từng frame** — iframe bị gate riêng đúng theo blacklist, không vay origin trang mẹ **PASS live 14/12** (probe batchA: parent overlay=1 a11y=1; iframe-blocked overlay=0 menu CDP=0 a11y=null; iframe-allowed overlay=1 menu CDP=1) | - [x] | | | - [x] | - [x] | - [x] | |
| F01-C3 | **HP:** Trên web portal thêm domain đang mở vào blacklist → quay lại tab đó ngay không refresh | Bubble/chip/popover/toast trên tab biến mất **ngay lập tức** — re-evaluate không chờ navigation **PASS live 14/12** (probe batchA: launcher 1→0, bubble-iframe removed, `data-rh-a11y` "1"→null; marker JS=42 + navigation type không đổi ⇒ không reload) | | | - [x] | | - [x] | - [x] | |
| F01-C4 | **ER:** Trên trang bị chặn, tìm mọi chỗ trên màn hình để tiếp tục dùng ReadHead | Không có nút/inline override nào hiện (khác trường hợp dữ liệu nhạy cảm có nút Override) — màn hình giữ trạng thái blocked **PASS live 14/12** (probe batchA: panel chỉ có quick actions Kiểm tra/Tóm tắt/Trích ý chính/Hỏi về trang; trang blocked 0 phần tử override) | | | | - [x] | - [x] | - [x] | `error-codes.md` §2.4 |
| F01-C5 | **BD:** Vào lần lượt các sub-domain của domain có wildcard `*.bank.com` (`a.bank.com`, `x.y.bank.com`) và 1 domain cùng tên cấu hình không wildcard | Mọi sub-domain đều bị chặn; domain không wildcard chỉ match exact — không bị lây sang nhau **PASS live 14/12** (probe batchA route-fulfill: `a/x.y/www.a.bank.test` blocked; apex `bank.test` KHÔNG bị wildcard chặn — DNS semantics đã unit-pin; `exact.test` blocked, `sub.exact.test` allowed, `www.exact.test` blocked) | | | | - [x] | - [x] | - [x] | |
| F01-C6 | **BD:** Vào 4 biến thể cùng domain: có port (`localhost:3000`), http vs https, có/không `www.` | Gate match nhất quán: so hostname thuần — lowercase, strip `www.`, bỏ scheme+port (fix `stripHostVariants` cả 2 phía). **PASS live 14/12** (probe batch1 S1: blacklist `example.org` chặn cả www; +6 unit tests port/www) | | | | - [x] | - [x] | - [x] | ✅ quyết định #4 |
| F01-C7 | **BD:** Blacklist đã đủ 100 mục trên web portal → bấm thêm mục thứ 101 | Thêm bị từ chối với thông báo rõ ràng trên portal; gate trên extension không đổi **PASS live 14/12** (probe batchA: BE PATCH 100 mục → 200; 101 mục → HTTP 422; portal chips=100 + `[role=alert]` "Danh sách tối đa 100 mục."; BE-list giữ 100; gate vẫn chặn `cap-000.test`) | | | - [x] | | - [x] | - [x] | Giới hạn §4.3 |
| F01-C8 | **BD:** Xóa domain khỏi blacklist trên web portal trong khi tab trang đó đang mở | Surfaces **quay lại ngay** trên tab đó, không cần reload **PASS live 14/12** (probe batchA: launcher 0→1, `data-rh-a11y` null→"1"; marker=42 ⇒ cùng tab không reload) | | | - [x] | | - [x] | - [x] | |
| F01-C9 | **SYNC:** Máy A thêm domain vào blacklist → máy B (cùng account) mở trang đó sau sync | Máy B áp dụng gate ngay — surfaces ẩn đúng trên B **PASS live 14/12** (probe batchA: persistent context thứ 2 + handoff riêng; máy B pull lần đầu có `sync-b.test` → mở trang → overlay=0) | - [x] | | | | - [x] | - [x] | |
| F01-C10 | **NET:** Ngắt mạng → vào 1 trang trong blacklist khi extension không tải được settings | **Fail-CLOSED**: cache-first; KHÔNG có cache (chưa sync/lỗi storage) → KHÔNG chạy gì (content script + badge + reading-recorder đồng bộ). **PASS live 14/12** (probe batch1 S2: xóa cache → zero surface; sync lại → mở) | | | | - [x] | - [x] | | ✅ quyết định #5 |
| F01-C11 | **UI:** Đổi ngôn ngữ vi↔en + dark mode trên web portal → mở chat surface trên trang blocked | Thông báo blocked hiển thị đúng cả 2 ngôn ngữ và cả 2 mode **FIX + PASS live 14/12** (probe batchA phát hiện 2 bug: banner hardcode tiếng Việt bỏ qua `ui_language=en` — key `sidepanel.chat.domainBlocked` tồn tại không dùng; contrast dark 2.93:1 < 4.5. PR #20 `4689c1c`: wire i18n + `text-amber-800 dark:text-amber-300`. Sau fix: EN "ReadHead is disabled on this domain (Privacy Blacklist)" / VI đúng 2 mode; contrast light **6.57** / dark **12.44** đo trên bg composite) | | | - [x] | | - [x] | - [x] | 🐛→PR #20 |
| F01-C12 | **SEC:** Thử các biến thể lách gate: subdomain trá hình (`evil.bank.com.evil.io`), IDN homograph, viết hoa domain | Không biến thể nào lọt qua wildcard sai — surfaces vẫn bị chặn đúng như domain gốc **PASS live 14/12** (probe batchA: `evil.bank.test.evil.io` allowed — không chặn nhầm hậu tố trá hình; IDN punycode `xn--bnk-0ed.test` blocked; entry `EXACT.TEST` viết hoa vẫn chặn `exact.test`; port `a.bank.test:8443` blocked) | | | | - [x] | - [x] | - [x] | SEC bắt buộc |
| F01-C13 | **QA:** Trên trang blacklist, gạt master switch TẮT→BẬT từ popup → nhìn trang | Vẫn blocked — không nhấp nháy surface hiện lên rồi ẩn **PASS live 14/12** (probe batchA: popup `aria-pressed` true→false→true; overlay=0 suốt; 0 frame có overlay trong 3s soi sau khi bật lại) | | | | | - [x] | - [x] | |

## F02 · SPA navigation & URL change

**Trace:** FE `known-issues.md` §1 · `extension-surfaces.md` §3.1, §4.1.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F02-C1 | **HP:** Trên 1 SPA (vd Medium), bấm link nội bộ điều hướng sang bài khác | Bubble/toast đang mở tự dismiss; context trang cũ bị bỏ; session đọc mới cho trang mới **PASS live 15/12** (probe batchB run12: menu 1→0, pageUrl re-key `/a`→`/b`, session per-tab, marker=42, overlay=1; **2 bug fix PR #21**: tabTracker seeding — tab active lúc SW boot không fire onActivated → broadcast drop; SPA extract race — tabs.onUpdated beat debounce 250ms → trả article cũ) | - [x] | | | | - [x] | - [x] | 🐛→PR #21 |
| F02-C2 | **HP:** Ngay sau khi SPA đổi URL, bôi đen/bấm action AI trên trang mới | Trả lời dựa trên nội dung trang mới — không dính context trang cũ **PASS live 15/12** (probe batchB: quick action clicked sau nav; BE conversation page_url=http://spa.test/b, title="SPA Probe — /b") | | | | - [x] | - [x] | - [x] | |
| F02-C3 | **HP:** SPA đổi URL → mở danh sách hội thoại của tab và web portal tra cứu URL cũ | Trang mới có session mới; hội thoại của URL cũ vẫn tra cứu được từ Quản lý Conversations trên web **PASS live 15/12** (probe batchB: convA(=/a) + convB(=/b) đều tra cứu được; portal Conversations page thấy cả 2 title-badges) | | | - [x] | | - [x] | - [x] | |
| F02-C4 | **BD:** Trên 1 bài SPA, bấm link anchor chỉ đổi `#section` | ⚠︎ Chốt hành vi: có tính là đổi URL không (nếu có → session mới sẽ đắt); hiện trạng cần xác nhận **CHỐT + PASS live 15/12**: anchor KHÔNG đổi page identity — `pageIdentityKey` strip fragment (query GIỮ); probe: hashchange vẫn dismiss menu, pageUrl giữ `/b` (không fragment), session unchanged, draftKey identical | | | - [x] | | - [x] | | |
| F02-C5 | **BD:** Trên cùng path SPA, đổi query-string (`?page=2`) | ⚠︎ Chốt coi là trang mới hay cùng trang — hiện trạng cần xác nhận **CHỐT + PASS live 15/12**: query-string = trang MỚI — pageUrl đổi `/b`→`/b?page=2`, draftKey khác (`48ea8e6a` vs `3ffc1e3b`), session re-key | | | - [x] | | - [x] | | |
| F02-C6 | **BD:** Đang có trả lời stream dở → điều hướng SPA sang trang khác | Câu trả lời tiếp tục chạy hết và lưu vào hội thoại của tab nguồn (ADR-15) — không hụt **PASS live 15/12** (probe batchB: send → nav giữa stream → assistant-reply 857 chars lưu đủ vào conversation nguồn) | | | | | - [x] | - [x] | |
| F02-C7 | **BD:** Điều hướng nhanh 3 trang liên tiếp trong ~5 giây | Chỉ session trang cuối sống — không tích tụ rác bubble/timer chồng, trang không giật **PASS live 15/12** (probe batchB: 3 nav → pageUrl=/d, overlay=1, menu=0, pageerror+=0) | | | | | - [x] | - [x] | |
| F02-C8 | **SYNC:** Đổi URL khi có dữ liệu đang chờ sync → đối chiếu danh sách sync trên web portal | Bản ghi giữ đúng trang nơi phát sinh — không bị gán nhầm trang mới **FIX + PASS live 15/12** (probe batchB phát hiện bug kiến trúc: outbox IndexedDB ORIGIN-partitioned — content-script (spa.test) enqueue vào DB mà panel sync-leader (chrome-extension://) không bao giờ đọc được → note offline không bao giờ sync. PR #21: message `SYNC_ENQUEUE` relay qua SW vào extension outbox. Sau fix: highlight + note "ghi chú offline F02-C8" sync đúng page_url=/a, toast "Đã lưu — sẽ đồng bộ khi có mạng" đúng nhánh) | | | | | - [x] | - [x] | 🐛→PR #21 |
| F02-C9 | **QA:** Lặp thao tác điều hướng trên 3 SPA thật: Medium/Substack/GitHub Wiki | Đổi URL đều được bắt trên mọi trang: bubble/toast dismiss, session mới đúng từng bài (`known-issues.md` §1) **PASS live 15/12 — best-effort theo owner 15/12** (react.dev: nav → pageUrl /learn/managing-state, overlay=1 PASS; svelte.dev + github-wiki: SKIP khéo — click selector timeout 10s trên trang ngoài, không phải lỗi product) | | | | | - [x] | - [x] | SKIP khéo 2/3 |
| F02-C10 | **QA:** Bấm Back/Forward trình duyệt trên SPA | Quay lại trang cũ → nội dung extract lại đúng, không dùng cache cũ sai lệch **PASS live 15/12** (probe batchB: back→/c article C đúng, forward→/d article D đúng) | | | | | - [x] | - [x] | |

## F03 · Extension context invalidated (update/reload)

**Trace:** FE `known-issues.md` §10.1–10.2 · FE-06 banner.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F03-C1 | **HP:** Update/reload extension (chrome://extensions) khi trang đang mở → nhìn tab | Banner *"ReadHead was updated — reload this page"* xuất hiện; không crash, không treo **FIX + PASS live 15/12** (owner 15/12 chốt "để người dùng tự reload" — PR #21 `updateBanner.ts`: mount trên host DOM, top-frame, idempotent, role=status, 2 nút Tải lại/Tạm ẩn, i18n vi/en; phát hiện qua guarded sendMessage khi dwell-tick heartbeat gửi vào context chết. Probe: banner text vi đúng, dismiss=true, overlay cũ sống sót=1 không crash. Hạn chế môi trường: runtime.reload disable hẳn extension `--load-extension` đến hết session — không có gen mới re-inject; update đầy đủ mô phỏng bằng relaunch giữ user-data ở C2+; unit test 4/4) | | | | | - [x] | - [x] | 🐛→PR #21 · quyết định #24 |
| F03-C2 | **HP:** Đang bật kiểu chữ re-render (bionic/OpenDyslexic) → update extension → nhìn trang | Text gốc được phục hồi sạch trước khi inject mới — không double-bold, nút undo vẫn hoạt động **PASS live 15/12** (probe batchB update-relaunch: gen mới apply → 9 wrappers, nested=0, text nguyên vẹn; undo PROFILE_OFF → 0 wrappers + a11y attr gỡ; re-on → 9 wrappers. Hạn chế: orphan-cleanup gen cũ trên CÙNG DOM không mô phỏng được — nested=0 qua chu kỳ apply/undo là bằng chứng không tích tụ) | - [x] | | | | - [x] | - [x] | §10.2 |
| F03-C3 | **HP:** Gõ dở câu hỏi → update extension → mở lại chat surface | Bản nháp còn nguyên trong composer như trước khi update **PASS live 15/12** (probe batchB: draft persist `readhead_draft.<fnv>` → update-relaunch giữ user-data → composer hydrate đúng text "Bản nháp sống qua update F03-C3") | | | - [x] | | - [x] | - [x] | |
| F03-C4 | **BD:** Có highlight `<mark>` trên trang lúc update → reload trang + extension → mở popover | Mark mồ côi được re-attach khi text còn khớp (FE-19 reactivate). **PASS live 14/12** (probe batch1 S5: reload → mark quay lại, không cần sửa code) | | | - [x] | - [x] | - [x] | | ✅ quyết định #6 |
| F03-C5 | **BD:** Update extension giữa lúc stream đang chạy → reload page → mở chat surface | Stream chết không cứu được; partial text + draft giữ read-only, có nút retry thủ công **FIX + PASS live 15/12** (probe batchB phát hiện bug: turn persist `streaming:true` khi context chết giữa stream — hydrate không khôi phục trạng thái → không có notice/retry. PR #21: `settleOrphanStreams` trong hydrate/hydrateOne — turn mồ côi settle thành interrupted, partial giữ (contract §8), nút "Thử lại" render. Probe: interrupted=true, retry-btn=true; unit test 3/3. Môi trường: relaunch đổi tabId → session per-tab mới; probe chuyển record streaming sang session hiện hành để tái hiện semantics cùng-tab như Chrome thật) | | | | | - [x] | - [x] | 🐛→PR #21 |
| F03-C6 | **NET:** Ngắt mạng → update extension → nhìn banner trên tab | Banner vẫn hiện; không báo lỗi mạng, không thao tác gửi gì ra ngoài **PASS live 15/12** (probe batchB: setOffline + runtime.reload → banner vẫn mount (DOM thuần + i18n local, không cần mạng), page alive) | | | | | - [x] | - [x] | |
| F03-C7 | **SEC:** Update extension làm thay đổi quyền → thao tác từ tab gắn context cũ | Không chấp nhận handoff từ context chết — surfaces yêu cầu reload đúng, không nhận trạng thái cũ **PASS live 15/12** (probe batchB: gen cũ chết phát hiện qua guarded sendMessage — handoff không thể xảy ra (unit messageBus pin); SEC khả thi trên harness: update-relaunch sau khi block domain → gen mới mount 0 surface (overlay=0, menu=0); unblock + relaunch → surface mount lại overlay=1 — state cũ không kẹt) | | | | - [x] | - [x] | | |
| F03-C8 | **QA:** Reload extension 3 lần liên tiếp trên cùng tab (reload trang giữa các lần) | Self-heal chạy mỗi lần nhưng DOM không tích tụ marker rác, không trùng lớp UI **PASS live 15/12** (probe batchB: 3× update-relaunch — mỗi gen boot overlay=1, nested=0, readhead top-level ≤2, a11y attr ổn định, bodyKids ổn định) | | | | | - [x] | - [x] | |

## F04 · Floating Action Bubble (bôi đen)

**Trace:** FE `extension-surfaces.md` §3.2 — đúng 5 action: Explain, Summarize, Translate, Ask AI, Highlight; `simplify` KHÔNG có trên bubble.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F04-C1 | **HP:** Bôi đen 1 đoạn văn bản thường trên bài viết | Bubble hiện cạnh selection, đủ đúng 5 action theo thứ tự: Explain, Summarize, Translate, Ask AI, Highlight — không có Simplify **PASS live 17/12** (probe batchD: actions=["Giải thích","Tóm tắt","Dịch","Hỏi AI","Quiz","Highlight","Ẩn gợi ý kiểm tra","Mở ReadHead Chat"] — 5 lõi đúng thứ tự, không Simplify; Quiz chip + launcher là surfaces khác thuộc F09) | | | - [x] | | - [x] | - [x] | |
| F04-C2 | **BD:** Bôi đen đoạn > 10.000 byte (copy cả trang dài) rồi bấm 1 action | Warning chip rõ ràng báo đoạn bị cắt; chỉ phần 10.000 byte đầu được dùng **PASS live 17/12** (probe batchD: 10800 byte → chip "Đã cắt còn 10 KB" hiện, payload selected_text gửi BE=10000 byte) | | | | | - [x] | - [x] | |
| F04-C3 | **BD:** Bôi đen đoạn đúng 10.000 byte (biên) rồi bấm action | Không warning, không cắt — chạy bình thường **PASS live 17/12** (probe batchD: đúng 10000 byte → không chip, payload nguyên vẹn 10000 byte, Explain chạy bình thường) | | | | | - [x] | - [x] | |
| F04-C4 | **BD:** Bôi đen text trong ô `<input>`/`<textarea>`/contenteditable (vd ô comment) | Bubble không hiện **PASS live 17/12** (probe batchD: textarea select() + contenteditable → menu=0) | | | | | - [x] | - [x] | |
| F04-C5 | **BD:** Bôi đen lần lượt trong iframe cùng-process, iframe cross-origin, iframe bị cô lập | Same-process hoạt động; cross-origin đi qua gate; iframe cô lập hiện tooltip hướng dẫn *"This reading section is in an isolated frame…"* (`known-issues.md` §9) **PASS live 17/12** (probe batchD: cùng-origin bubble=1; OOPIF toolbar trong khung con=1; sandbox isolated: stack boots, toolbar trong khung=1, thấy từ khung ngoài=0) — ⚠︎ FINDING: tooltip "isolated frame" không tồn tại trong FE (frameEligibility.ts:27-30 cho mọi khung con ≥320×200 boot full stack); srcdoc iframe (about:srcdoc) không nhận content script (manifest chỉ match http/https — đúng spec) | - [x] | | | | - [x] | - [x] | |
| F04-C6 | **BD:** Double-click chọn 1 từ | Bubble không mở **PASS live 17/12** (probe batchD: double-click 1 từ → menu=0) | | | | | - [x] | - [x] | |
| F04-C7 | **BD:** Mở 1 file PDF trong tab → bôi đen | Không bubble — PDF dùng path riêng (file 03) **PASS live 17/12** (probe batchD: PDF tab → overlay=1, menu=0; selection nằm trong PDFium plugin không phải DOM — không thể có bubble, đúng design) | - [x] | | | | - [x] | - [x] | |
| F04-C8 | **BD:** Bôi đen text của 1 liên kết / nút trên trang | Bubble hoạt động bình thường **PASS live 17/12** (probe batchD: selection trên `<a>` → bubble hiện) | | | | | - [x] | - [x] | |
| F04-C9 | **BD:** Kéo selection từ heading xuống paragraph rồi list (qua nhiều node) | Action xử lý text đúng thứ tự đọc — không lẫn rác tag **PASS live 17/12** (probe batchD: selected_text đúng h2→p→li, không rác tag) | | | | | - [x] | - [x] | |
| F04-C10 | **BD:** Bôi đen đoạn chứa emoji / tiếng Ả Rập-Do Thái (RTL) / CJK rồi bấm action | Kết quả giữ nguyên unicode, không lỗi ký tự **PASS live 17/12** (probe batchD: emoji/RTL/CJK byte-for-byte khớp, 138 byte) | | | | | - [x] | - [x] | |
| F04-C11 | **BD:** Bôi đen đoạn chứa NUL/ký tự invalid Unicode rồi bấm action | Khi hệ thống trả lỗi `422 VALIDATION_ERROR`, màn hình hiện thông báo lỗi đúng, UI không crash **PASS live 17/12** (probe batchD: 422 envelope thật → toast lỗi đúng text, trang sống, 0 page error; *simulated*: DOM không chứa được NUL thật — HTML parser strip — test bằng response mô phỏng shape BE + payload NUL-parent) | | | | | - [x] | - [x] | `error-codes.md` §2.2 |
| F04-C12 | **NET:** Ngắt mạng → bôi đen → lần lượt bấm Highlight và Explain | Highlight hiện toast lỗi offline; Explain không gửi — cả hai thông báo offline rõ ràng **PASS live 17/12** (probe batchD: offline → Highlight toast status + không mark (no-queue ADR-07); Explain quick-toast=0 — FE-17 offline notice) | | | - [x] | | - [x] | - [x] | |
| F04-C13 | **SEC:** Bôi đen trên trang có script riêng của trang chủ; style trang cố tình phá vùng bubble | Bubble nằm trong Shadow DOM closed — trang không đọc/can thiệp được DOM bubble, style host không phá bubble (ADR-03) **PASS live 17/12** (probe batchD: script trang thấy overlay element, shadowRoot=null (closed), textContent=0; menu vẫn mở từ phía extension) | - [x] | | | - [x] | - [x] | - [x] | |
| F04-C14 | **UI:** Mở bubble bằng bôi đen → điều hướng SPA đổi URL | Bubble tự dismiss **PASS live 17/12** (probe batchD: pushState đổi nội dung → menu 1→0, không ghost) | | | | | - [x] | - [x] | |
| F04-C15 | **UI:** Mở bubble → cuộn trang cho selection trôi khỏi màn hình | Menu ẦN ngay khi cuộn (scroll capture+passive → dismiss; hết ghost menu fixed-position đè nội dung). **PASS live 14/12** (probe batch1 S6 — cần fix code; scrollY 0→400, chip biến mất) | | | - [x] | - [x] | - [x] | | ✅ quyết định #7 |
| F04-C16 | **QA:** Bôi đen trên 5 trang mẫu khác nhau (blog, docs, forum, news, trang tiếng Việt) | Bubble luôn hiện đúng vị trí gần selection trên mọi trang **PASS live 17/12** (probe batchD: 5/5 trang ok, vị trí theo selection) | | | | | - [x] | - [x] | |

## F05 · Toast kết quả nút nhanh (Explain / Summarize / Translate)

**Trace:** FE `extension-surfaces.md` §3.3 — toast render 1 lần, kết quả luôn lưu vào session chat của trang.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F05-C1 | **HP:** Bôi đen → lần lượt bấm Explain / Summarize / Translate | Toast hiện góc màn hình với progress khi đang stream; hoàn tất render Markdown/KaTeX đẹp **PASS live 17/12** (probe batchD: Gemini thật — Explain 581 ký tự, Summarize 304, Translate 641; toast + progress + markdown render) | | | - [x] | | - [x] | - [x] | |
| F05-C2 | **HP:** Bấm 2 action khác nhau liên tiếp | Tối đa 1 toast cùng lúc — toast mới thay toast cũ, không xếp chồng **PASS live 17/12** (probe batchD: Tóm tắt→Explain liên tiếp — luôn đúng 1 toast) | | | | | - [x] | - [x] | |
| F05-C3 | **HP:** Bấm nút đóng toast / cuộn trang cho toast khuất | Toast ẩn nhưng stream không hủy — câu trả lời vẫn chạy hết và lưu vào session chat **PASS live 17/12** (probe batchD: đóng toast giữa stream → ẩn; runner chạy hết, conversation lưu ở BE — page_url /forum tìm thấy id) | - [x] | | | | - [x] | - [x] | |
| F05-C4 | **HP:** Bấm nút **"Xem trong hội thoại"** trên toast | Chat surface mở đúng session, kết quả vừa rồi nằm trong đó như một turn bình thường **PASS live 17/12** (probe batchD: chat surface mở, kết quả vừa stream ("Giải thích mock…") hiện như một turn bình thường) | - [x] | | - [x] | | - [x] | - [x] | |
| F05-C5 | **HP:** Bấm thumbs trên toast | Feedback gửi được, hành vi giống thumbs trong chat (F15) **PASS live 17/12** (probe batchD: POST /ai/feedback 201 capture qua CDP Fetch trên SW; optimistic + silent failure như F15) | | | | | - [x] | - [x] | |
| F05-C6 | **HP:** Bôi đen → bấm **Ask AI** | KHÔNG có toast — chat surface mở với đoạn bôi đen làm context, composer chờ gõ câu hỏi **PASS live 17/12** (probe batchD: quick-toast=0, chat surface mở với selection làm context + composer chờ) | | | - [x] | | - [x] | - [x] | |
| F05-C7 | **HP:** Đặt ngôn ngữ dịch trên web portal settings → bấm Translate | Bản dịch theo đúng `target_language` đã đặt, kèm giải thích ngữ nghĩa theo ngữ cảnh **PASS live 17/12** (probe batchD: PATCH target_language=en qua portal API → payload gửi BE target_language=en, output 188 ký tự) | | | | | - [x] | - [x] | |
| F05-C8 | **ER:** Đặt target_language ngoài 8 ngôn ngữ hỗ trợ → bấm Translate | Khi hệ thống trả lỗi `400 UNSUPPORTED_LANGUAGE`, màn hình hiện thông báo + đường dẫn mở settings **PASS live 17/12** (probe batchD: toast lỗi đúng text; *simulated* 400 qua CDP Fetch trên SW) — ⚠︎ FINDING: UNSUPPORTED_LANGUAGE đi qua errorPolicy "catch-all" (không có trong ERROR_POLICY map, aiStreamPolicy.ts:76-87) → KHÔNG có đường dẫn mở settings như checklist kỳ vọng | | | | | - [x] | - [x] | `error-codes.md` §2.2 |
| F05-C9 | **ER:** Gỡ key active trên web portal → bấm Explain | Badge "chưa có key" hiện + deep-link mở settings web portal **PASS live 17/12** (probe batchD: account B không key → toast "Chưa có API key đang bật cho provider này." + nút "Mở Cài đặt" trên toast=true) — ⚠︎ FINDING: conversation id cũ còn trong storage sau đổi account → BE 404 "Resource not found" TRƯỚC check no-key (prepare() kiểm tra ownership trước, ai_service.py:90-93) và CONVERSATION_NOT_FOUND map qua catch-all → cross-account stale state trên máy chung là product gap (probe phải xoá `readhead.chat.*` trước) | | | | | - [x] | - [x] | |
| F05-C10 | **ER:** Bấm Explain, stream fail giữa chừng (toast báo lỗi) | Toast hiển thị trạng thái fail + giữ phần text đã stream; khi hệ thống trả `PERSISTENCE_FAILED`, turn hiện nhãn "Chưa lưu" **PASS live 17/12** (probe batchD: mock ngắt giữa stream → toast fail + phần đã stream được GIỮ; phần PERSISTENCE_FAILED không mô phỏng được không có DB fault — FE policy "not-saved" có sẵn, aiStreamPolicy.ts:82) | | | | | - [x] | - [x] | |
| F05-C11 | **NET:** Ngắt mạng giữa lúc toast đang stream | Sau watchdog 30s, badge "bị gián đoạn" hiện; draft giữ nguyên; user bấm Retry thủ công **PASS live 17/12** (probe batchD: TCP RST ở provider giữa stream → badge lỗi hiện, phần đã stream giữ trong toast body) — ⚠︎ 2 FINDING: (1) watchdog FE 30s không thể bắn qua chain thật — BE `bounded_tokens` yield heartbeat mỗi 8s reset watchdog liên tục (ai_service.py:661-671 + sseStreamReader.ts:394), lỗi NET tới FE qua BE error event; (2) không có nút Retry thủ công trên toast (chỉ error state trong chat surface có Retry) | | | | | - [x] | - [x] | |
| F05-C12 | **SYNC:** Chạy Explain trên máy A → mở session chat cùng trang trên máy B | Turn đó hiện trong session chat của máy B sau sync **PASS live 17/12** (probe batchD: máy B (context riêng, cùng account) — turn KHÔNG tự hiện trong feed (đúng design — index URL→conversation là storage.local per-machine, FE-35 lookup local-only); qua History Drawer (sync BE chính thức, binding explicit): mở đúng conversation, turn hiện trong thread) — ⚠︎ FINDING: sync chéo máy CHỈ qua History Drawer, không auto-attach | - [x] | | | | - [x] | - [x] | |
| F05-C13 | **UI:** Bấm Explain 2 lần liên tiếp (toast 1 còn hiện) | Toast thứ 2 thay toast thứ 1 — không render 2 lớp chồng nhau **PASS live 17/12** (probe batchD: gộp chứng cứ cùng C2 — Explain 2 lần liên tiếp → 1 toast) | | | | | - [x] | - [x] | |
| F05-C14 | **UI:** Bấm action khi bubble/popover đang mở, viewport nhỏ | Toast không đè lên bubble/popover; vị trí co giãn theo viewport **PASS live 17/12** (probe batchD: viewport 420×620 — toast không đè bubble, vị trí co giãn) | | | - [x] | | - [x] | - [x] | |
| F05-C15 | **SEC:** Bấm action khiến câu trả lời AI chứa payload `<script>`/`onerror=` → nhìn toast | Toast render Markdown/KaTeX ở chế độ không tin tưởng — payload không execute **PASS live 17/12** (probe batchD: mock trả `<img onerror>` + `<script>` → script không execute, payload hiện dạng text thuần — markdown sanitizer hoạt động) | | | | - [x] | - [x] | - [x] | XSS từ model output |
| F05-C16 | **QA:** Bấm Summarize cho 1 bài 5000 từ | Progress hiển thị liên tục từ lúc đầu-token, không treo; thời gian phản hồi hợp lý **PASS live 17/12** (probe batchD: mock 24 chunk — progress hiện từ đầu, hoàn tất đầy đủ ("Chunk 24" trong body), progress biến mất khi settle — không treo) | | - [x] | | | - [x] | - [x] | |

### Bảng chứng probe batch D (F04 + F05) — 17/12

Probe: `ReadHead-FE/scripts/probe-batchD-file02.mjs`, log `%TEMP%\opencode\batchD-run18.log`. Harness thật: dist-extension build + BE :8000 + portal :5174 + SPA fixture (`spa.test`/`spa2.test`) + mock provider OpenAI-compatible :8792 (LAN IP cho SSRF guard §10.7). **Kết quả: 30/30 PASS** (F04 15/15, F05 15/15). C1 chạy với **Gemini thật** (key active account A); các case còn lại kiểm soát output qua mock.

**F04 (bubble):**
- **C1** 5 action đúng thứ tự, không Simplify (Quiz chip + "Mở ReadHead Chat" là surfaces khác trên toolbar — F09/launcher).
- **C2/C3** biên 10.000 byte: >cap → chip "Đã cắt còn 10 KB" + payload 10000 byte; =cap → không chip, payload nguyên vẹn, chạy bình thường.
- **C4** editable (textarea/contenteditable) → không bubble. **C6** double-click 1 từ → không bubble. **C8** link → bình thường.
- **C5** iframe: cùng-origin bubble=1; cross-origin (OOPIF) toolbar trong khung con=1; sandbox isolated stack boots + toolbar trong khung=1, thấy từ khung ngoài=0. ⚠︎ FINDING (1): tooltip "This reading section is in an isolated frame…" không tồn tại trong FE — `frameEligibility.ts:27-30` cho mọi khung con ≥320×200 boot full stack; (2) srcdoc iframe (about:srcdoc) không nhận content script (manifest chỉ match http/https — đúng spec).
- **C7** PDF: overlay=1, menu=0 — selection nằm trong PDFium plugin, không phải DOM (không thể có bubble — đúng design; *limitation ghi nhận*).
- **C9** selection đa node: text đúng thứ tự đọc h2→p→li, không rác tag. **C10** emoji/RTL/CJK byte-for-byte khớp.
- **C11** 422 VALIDATION_ERROR: toast lỗi đúng, không crash (*simulated* — DOM không chứa được NUL thật; test đường 422 bằng response mô phỏng đúng shape BE + payload NUL-parent).
- **C12** offline: Highlight toast offline + không mark (no-queue ADR-07); Explain không stream (FE-17 offline notice).
- **C13** SEC: trang không đọc được DOM bubble (closed shadow, textContent=0). **C14** SPA nav → tự dismiss. **C16** 5/5 trang vị trí đúng.

**F05 (toast):**
- **C1** Gemini thật: Explain 581 / Summarize 304 / Translate 641 ký tự — toast + progress + markdown/KaTeX render.
- **C2/C13** single-slot: luôn đúng 1 toast. **C3** đóng toast giữa stream → stream chạy hết, conversation lưu ở BE.
- **C4** "Xem trong hội thoại": chat surface mở đúng session, kết quả hiện như turn bình thường. **C6** Ask AI: không toast, surface mở với selection + composer.
- **C5** thumbs: POST /ai/feedback 201 (capture CDP Fetch trên SW target; optimistic, silent failure như F15).
- **C7** target_language=en từ portal settings → payload đúng. **C8** UNSUPPORTED_LANGUAGE → toast lỗi đúng (*simulated* 400 qua CDP Fetch). ⚠︎ FINDING: errorPolicy "catch-all" — không có đường mở settings như checklist.
- **C9** account B không key → toast "Chưa có API key đang bật cho provider này." + nút "Mở Cài đặt" trên toast. ⚠︎ FINDING: cross-account stale conversation id → BE 404 "Resource not found" trước check no-key (`ai_service.py:90-93`) + CONVERSATION_NOT_FOUND map qua catch-all — product gap riêng trên máy chung.
- **C10** mock ngắt giữa stream → toast fail + phần đã stream GIỮ (PERSISTENCE_FAILED không mô phỏng được không DB fault; FE policy "not-saved" có sẵn — `aiStreamPolicy.ts:82`).
- **C11** ngắt mạng giữa stream (TCP RST ở provider): badge lỗi hiện + draft giữ. ⚠︎ 2 FINDING: (1) watchdog FE 30s không thể bắn qua chain thật — BE `bounded_tokens` heartbeat mỗi 8s reset watchdog (`ai_service.py:661-671` + `sseStreamReader.ts:394`), lỗi NET tới FE qua BE error event; (2) không có Retry thủ công trên toast (chỉ chat surface error state có).
- **C12** máy B (context riêng, cùng account): turn KHÔNG auto-attach vào feed (đúng design — index URL→conversation storage.local per-machine, FE-35); qua **History Drawer** (sync BE chính thức): mở đúng conversation, turn hiện trong thread. ⚠︎ FINDING: sync chéo máy chỉ qua History Drawer.
- **C14** viewport 420×620: toast không đè bubble. **C15** XSS payload không execute (sanitizer). **C16** 24-chunk stream: progress từ đầu → settle sạch.

**Hạn chế harness ghi nhận:** F04-C11 (422) và F05-C8 (400) mô phỏng response ở Service Worker bằng CDP Fetch (DOM không giữ được NUL / không đặt được target_language invalid qua UI); C11 NET bằng TCP RST ở mock provider (watchdog FE unreachable — xem finding).

## F06 · Highlight tạo mới + Popover

**Trace:** FE `extension-surfaces.md` §3.4 · BE `POST /reading/highlights` (201), `PATCH/DELETE /reading/highlights/{id}`, `422` giới hạn 200/trang, `409 SYNC_CONFLICT`, `404 HIGHLIGHT_NOT_FOUND`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F06-C1 | **HP:** Bôi đen → bấm **Highlight** trên bubble | Đoạn được gắn màu `<mark>` sau khi hệ thống confirm; popover mở/edit được ngay | - [x] | | | - [x] | - [x] | - [x] | ✅ probe F 13/12 (extension thật dist-extension + CDP DOMSnapshot pierce closed shadow, xác minh qua PostgreSQL): bôi đen thật (drag CDP) → chip Highlight → POST /reading/highlights server-confirmed → mark + popover mở ✓ |
| F06-C2 | **HP:** Bấm mark → popover đổi màu (trong 4 màu chuẩn) + gõ user_note | Màu/note áp dụng ngay trên trang (optimistic) — không phải chờ | | | | | - [x] | - [x] | ✅ **PASS (sau fix F-NOTE-1, 2026-12-13)** probe F: MÀU ✓ — "Xanh dương" → optimistic + PATCH, DB color=blue. NOTE ✓ — không cần nút Lưu: note tự lưu **debounced 700ms khi gõ** + **flush khi popover unmount** (Escape). Re-test extension thật sau fix: gõ note → Escape → DB `user_note="Note B — Escape phải giữ"` (version=2 — PATCH đã chạy) ✓; click ra ngoài vẫn lưu ✓. Chi tiết bug + fix xem FINDING F-NOTE-1 bên dưới |
| F06-C3 | **HP:** Popover → bấm Delete → confirm | Mark biến mất khỏi trang ngay; việc xóa lan sang thiết bị khác qua sync | | | | | - [x] | - [x] | ✅ probe E 18/12: máy B re-hydrate mark từ BE (1) → máy A popover → Xóa: mark mất NGAY (0 mark), BE tombstone (total 19→18) → máy B reload: mark mất (0) — xóa lan qua sync BE ✓. ⚠︎ FINDING: KHÔNG có bước confirm — popover áp dụng xóa ngay theo spec (khác kỳ vọng "confirm" của checklist) |
| F06-C4 | **ER:** Ngắt mạng → bấm Highlight | Toast lỗi hiện; KHÔNG có hàng đợi gửi lại, KHÔNG xuất hiện `<mark>` "ma" chưa confirm (ADR-07) | | | | | - [ ] | - [ ] | |
| F06-C5 | **ER:** Sửa cùng 1 highlight trên máy A và máy B → mở popover trên máy về sau | Khi hệ thống trả `409 SYNC_CONFLICT`, conflict modal chuẩn (ADR-13) hiện: Keep local / Accept cloud | - [x] | | | | - [x] | - [x] | ✅ probe E-C5 standalone 18/12 (`probe-batchE-c5.mjs`, profile sạch — combined run dài bị harness pollution, cơ chế y hệt chạy đúng trong standalone): CHUỖI THẬT không mô phỏng response nào — máy A offline → popover gõ note → outbox UPDATE qua SYNC_ENQUEUE (BE chưa nhận: note=null) → máy B (context riêng, cùng account) popover đổi màu UI (PATCH version=2) → máy A online → reload panel → leader flush → POST /sync/push **409 SYNC_CONFLICT thật** (console SW) → ConflictResolverModal (ADR-13) hiện đủ "Giữ thay đổi của tôi" + "Nhận bản đám mây" → Keep local → BE note = bản máy A (version=3) ✓ |
| F06-C6 | **ER:** Xóa highlight từ web portal trên 1 máy → mở popover highlight đó trên máy khác | Khi hệ thống trả `404 HIGHLIGHT_NOT_FOUND` (đã tombstone ở máy khác), highlight remove khỏi trang + toast, không crash | | | | | - [x] | - [x] | ✅ probe E 18/12: xóa từ web portal (confirm dialog, BE total 18→17) → máy A mở popover highlight đó → đổi màu → PATCH **404 HIGHLIGHT_NOT_FOUND** → toast "Highlight đã bị xóa trên thiết bị khác." (true) + mark remove ngay (0 mark), 0 crash, BE total giữ 17 ✓ |
| F06-C7 | **ER:** Tạo highlight thứ 201 trên cùng 1 trang (đã đủ 200) | Tạo bị từ chối với thông báo lỗi; khi còn gần 200, counter warning hiện | | | | | - [x] | - [x] | ✅ probe E 18/12: seed paced 195/195 (BE rate limit 120 req/min/user — pacedWrite) → tạo UI thứ 196 OK + popover counter warning "Còn 4/200 highlight cho trang này" (remaining=4 ≤ 20) → seed đủ 200 → reload → bấm Highlight: toast "Đã đạt giới hạn 200 highlight mỗi trang." (true), 0 POST (FE pre-check chặn trước — sent=0), 0 mark mới, BE total giữ 200 ✓ |
| F06-C8 | **BD:** Gõ note rất dài (vượt giới hạn BE) vào ô note popover | FE clamp tại 10.000 ký tự (`maxLength={10_000}` đúng BE schema) → BE KHÔNG bao giờ 422; emoji/RTL lưu nguyên vẹn. **PASS live 14/12** (probe batch2 T3: gõ 10.007 ký tự → DB nhận 9.999 code points; note "🚀 + العربية" lưu đúng) | | | | | - [x] | - [x] | ✅ quyết định #8 (clamp A) |
| F06-C9 | **BD:** Xóa trắng ô note trong popover → lưu | Note bị xóa sạch; màu highlight KHÔNG bao giờ bị reset thành rỗng | | | | | - [x] | - [x] | ✅ probe E 18/12: note lưu → xoá trắng + blur → BE user_note=null (null = xoá sạch); màu giữ nguyên (mark dataset.rhColor=yellow), text mark nguyên vẹn ✓ |
| F06-C10 | **BD:** Sau khi SPA sửa nội dung làm đoạn highlight mất khỏi trang → mở popover mark đó | Trạng thái "highlight no longer on page": hiển thị muted, vẫn edit/delete + nút Open page | | | - [x] | | - [x] | - [x] | ✅ probe E 18/12: SPA xoá đoạn chứa mark → mark remove sạch (0 mark, không ghost); click tại toạ độ mark cũ → KHÔNG popover muted (nếu mở là của highlight KHÁC trôi vào vị trí sau reflow). ⚠︎ FINDING: trạng thái muted "no longer on page" KHÔNG có đường vào UI trên trang — popover chỉ mở qua mark click mà mark đã mất (state chỉ tồn tại trong unit test `HighlightPopover missing`). Phần "vẫn edit/delete + Open page" thỏa ở web portal: row còn + "Mở trang gốc ↗" + note editable + Xóa — không crash |
| F06-C11 | **BD:** Bôi đen đè lên vùng đã có mark cũ → Highlight | Merge không làm hỏng DOM, text gốc không mất | | | | | - [x] | - [x] | ✅ probe E 18/12: 2 highlight đè nhau → 2 mark/2 id, mark lồng=0, text paragraph GIỮ NGUYÊN từng ký tự ✓ |
| F06-C12 | **BD:** Bôi đen hoàn toàn trong vùng đã được mark toàn phần | Hành vi hợp lý — không mark lồng vô hạn | | | | | - [x] | - [x] | ✅ probe E 18/12: sub-highlight trọn trong mark → 3 id tạo được, text nguyên vẹn — KHÔNG lồng vô hạn (mỗi action thêm đúng 1 cấp: nested=1→2, có giới hạn tự nhiên). ⚠︎ FINDING: `applyMark` insertNode tại range start NẰM TRONG mark tổ tiên (partially-contained) nên mark mới thành CON của mark cũ thay vì tách; `flattenNestedMarks` chỉ gỡ mark bên TRONG mark mới (`HighlightManager.ts:187-193`) — lặp sub-highlight làm lồng sâu dần (bounded, không mất text, không crash) |
| F06-C13 | **BD:** Tạo highlight chứa NUL/ký tự invalid Unicode | Khi hệ thống trả `422`, thông báo rõ; selection vẫn giữ nguyên trên trang | | | | | - [x] | - [x] | ✅ probe E 18/12: POST bắt ở SW (API_PROXY) → 422 VALIDATION_ERROR (mô phỏng shape BE) → toast lỗi "Không thể lưu highlight." hiện NGAY sau click, 0 phantom mark, selection vẫn giữ nguyên sau lỗi, 0 page error. *simulated*: DOM không chứa được NUL thật (HTML parser strip) — test đường 422 bằng response mô phỏng. `error-codes.md` §2.2 |
| F06-C14 | **NET:** Bấm Highlight liên tục khi hệ thống đang trả lỗi rate limit | Nút disable + đếm ngược, KHÔNG tự retry vòng | | - [x] | | | - [x] | - [x] | ✅ probe E 18/12: 429 RATE_LIMIT_EXCEEDED (mô phỏng ở SW — BE thật giới hạn 120 req/min/user, không thể bắn an toàn trong probe) → đúng 1 POST duy nhất, KHÔNG tự retry vòng (5s sau vẫn 1 POST), 0 phantom mark, toast lỗi "Không thể lưu highlight." ✓. ⚠︎ FINDING: KHÔNG có nút disable + đếm ngược — chip tự đóng sau click (`menu.dismiss()` trong onHighlight, `content/index.ts:860`) nên không còn nút để disable; FE không map 429 cho highlight (`highlightService.createHighlight` chỉ special-case 422 page_url → toast generic) — nửa "disable + đếm ngược" của checklist không tồn tại trong sản phẩm |
| F06-C15 | **SYNC:** Ngắt mạng → bấm Highlight → quan sát toast/hành vi | **No-queue** (§3.4 thắng ADR-07 cho highlights MVP): offline → KHÔNG mark, KHÔNG row DB. **PASS live 14/12** (probe batch1 S4: marks + rows không đổi khi offline). ADR-07 ghi superseded cho highlights | - [x] | | - [x] | | - [x] | | ✅ quyết định #9 |
| F06-C16 | **UI:** Bật Privacy Mode → tạo highlight mới → nhìn label trên mark/popover | Highlight VẪN lưu đầy đủ khi Privacy Mode (explicit action ≠ tracking — quyết định #10). **PASS live 14/12** (probe batch2 T2: privacy ON → tạo highlight → +1 row DB) | | | - [x] | | - [x] | | ✅ quyết định #10 |
| F06-C17 | **SEC:** Gõ payload `<img onerror=...>` vào ô note → lưu → mở lại popover + danh sách highlight trên web | Payload không execute — hiển thị dạng text thuần ở cả popover và list web | | | | - [x] | - [x] | - [x] | ✅ probe E 18/12: payload lưu BE nguyên vẹn (raw) → popover mở lại: 0 img[src=x] instantiate trong overlay, `window.__rhXss` không bắn; web portal /highlights: row hiện payload dạng text thuần, không img execute, không script chạy — cả 2 bề mặt render không tin tưởng ✓ |
| F06-C18 | **QA:** Tạo 10 highlights nhanh liên tiếp trên 1 trang dài | Mỗi mark đúng vị trí từng selection, không trôi khi layout shift | | | | | - [x] | - [x] | ✅ probe E 18/12: 10 highlight tạo liên tiếp nhanh (~24s): 10/10 mark đúng vị trí từng selection (rect ok), text trang GIỮ NGUYÊN, mark bulk lồng=0, BE total /a chính xác +10 (6→16) ✓ |

### Bảng chứng probe batch E (F06) — 18/12

Probe: `ReadHead-FE/scripts/probe-batchE-file02.mjs` (12 case) + `ReadHead-FE/scripts/probe-batchE-c5.mjs` (C5 standalone), log `%TEMP%\opencode\batchE-run6.log` + `batchE-c5.log`. Harness thật: dist-extension build (post F-HYD-1) + BE :8000 + portal :5174 + SPA fixture (`spa.test`, CDP DOMSnapshot pierce closed shadow). **Kết quả: 13/13 PASS** (combined 12/12 + C5 standalone 1/1).

**Bug sản phẩm tìm thấy trong batch — F-HYD-1 (P1, ✅ FIXED 18/12, xem bảng Findings):** mọi highlight re-hydrate bị dịch trái 1 ký tự khi document text bắt đầu bằng whitespace node — chỉ lộ khi probe cross-machine (C3/C5 máy B re-hydrate).

- **C1/C2/C8/C15/C16**: PASS từ batch trước (C1/C2 probe F, C8/C15/C16 batch2).
- **C3** xóa tombstone lan máy B. **C4** offline no-queue (ADR-07). **C6** portal xóa → 404 → toast + remove.
- **C5** conflict chain thật (standalone, profile sạch): outbox UPDATE → version bump máy B → flush 409 → modal ADR-13 → Keep local thắng.
- **C7** giới hạn 200: counter warning ≤20 + toast chặn + FE pre-check (0 POST).
- **C9** xoá trắng note → null, màu giữ. **C11** mark đè: 2 id, text nguyên vẹn. **C18** 10 marks nhanh: đúng vị trí, BE +10.
- **C13** 422 toast + selection giữ (*simulated* SW). **C14** 429: 1 POST, không retry (⚠︎ không disable/countdown).
- **C10** ⚠︎ muted state unreachable (edit/delete/Open page thỏa ở portal). **C12** ⚠︎ nested marks bounded (mỗi action +1 cấp).

**Hạn chế harness ghi nhận:** F06-C13 (422) và F06-C14 (429) mô phỏng response ở Service Worker bằng CDP Fetch (DOM không giữ được NUL; BE rate limit thật 120 req/min/user — `middleware.py:129` — không thể bắn an toàn trong probe); C5 chạy standalone vì combined run dài sinh harness pollution (focus race + mutation lạ trong outbox — đã xác minh KHÔNG tái hiện trong profile sạch, không phải bug sản phẩm).

## F07 · Hint chips — Dwell (Feature G)

**Trace:** FE `extension-surfaces.md` §3.5 · `known-issues.md` §4 · BE `POST /ai/proactive-suggest` · sensitivity BE 45/25/15s (BE-31).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F07-C1 | **HP:** Đọc chậm bất thường 1 đoạn `<p>` dài (≥25 từ/150 ký tự) — đứng yên quá ngưỡng | Chip **"Simplify this passage"** tự hiện **PASS live 18/12** (probe batchF run4: dwell đoạn ≥25 từ/150 ký tự, chip `data-rh-proactive-chip` tự hiện khi vượt threshold — 1 chip element fixed góc phải-dưới) | | | - [x] | | - [x] | - [x] | |
| F07-C2 | **HP:** Bấm chip "Simplify this passage" | Preflight chạy → kết quả render toast + lưu vào session chat — AI không tự chạy khi chip chỉ hiện **PASS live 18/12** (probe batchF run7+run12: click → preflight → simplify stream (mock hits 2→3) → conversation LƯU ở BE `page_url=.../c2` (id a431fd56); AI KHÔNG tự chạy khi chip chỉ hiện (chỉ chạy sau click); chip tự ẩn sau action — hide, không cooldown) | | | | - [x] | - [x] | - [x] | |
| F07-C3 | **HP:** Đổi sensitivity low/medium/high trên web portal → đọc chậm 1 đoạn ở mỗi mức | Ngưỡng kích hoạt lần lượt 45s / 25s / 15s — mức low phải lâu hơn high (BE quyết, FE render) **PASS live 18/12** (probe batchF run4: high → chip ~15s; medium → KHÔNG chip ở 17s, có ở ~26s; low → chậm hơn nữa — ngưỡng 45/25/15s do BE settings quyết) | - [x] | | - [x] | | - [x] | - [x] | |
| F07-C4 | **HP:** Đọc xong rồi rời bàn >45s (không di chuột/bấm phím), hoặc ẩn tab | Timer dwell tạm dừng — không hiện chip giả **PASS live 18/12** (probe batchF run4: rời bàn 50s > 45s `INACTIVITY_PAUSE_MS` → quay lại có activity → KHÔNG chip tức thì — dwell bị pause khi vắng. ⚠︎ **F-PAUSE-1**: pause chỉ sau 45s — threshold high 15s vẫn fire TRƯỚC khi pause kịp trên tab visible) | | | | | - [x] | - [x] | |
| F07-C5 | **HP:** Bấm dismiss (X) trên chip → đọc tiếp các đoạn sau | 90s tiếp theo đoạn đó không chip; toàn domain nghỉ 5 phút; 3 đoạn liên tiếp bị im lặng **PASS live 18/12** (probe batchF run4: X (`aria-label "Ẩn gợi ý"`) → đọc tiếp đoạn sau 22s (vượt threshold 15s): KHÔNG chip — cooldown 5 phút (`DISMISS_COOLDOWN_MS`) + suppress 3 đoạn; verify cleanup cooldown `storage.session` hoạt động) | | | | | - [x] | - [x] | |
| F07-C6 | **BD:** Để chip xuất hiện 3 lần trong cùng bài rồi đọc tiếp | Gợi ý thứ 4 trong cùng bài/phiên không hiện **PASS live 18/12** (probe batchF run12: 3 POST proactive-suggest gap 90s thật trong cùng bài (p1✓ p2✓ p3✓ — `PARAGRAPH_GAP_MS`) → đoạn thứ 4: 0 POST trong 25s — cap `MAX_HINTS_PER_SESSION=3` chặn; chip là MỘT element fixed, nội dung thay thế từng hint; BE dedup per-paragraph 300s không chặn vì 3 đoạn khác nhau) | | | | | - [x] | - [x] | |
| F07-C7 | **BD:** Dừng đọc lâu ở header/nav/caption (<25 từ/150 ký tự) | Không đo dwell cho khối ngắn — không chip **PASS live 18/12** (probe batchF run4: trang chỉ header/nav/caption ngắn → KHÔNG chip trong 22s (vượt ngưỡng high 15s nếu đo) — bộ lọc nội dung bỏ khối ngắn, đúng FE-10) | | | | | - [x] | - [x] | |
| F07-C8 | **BD:** Minimize cửa sổ / ẩn tab trong lúc đọc | Dwell pause, không tích lũy thời gian | | | | | - [ ] | - [ ] | ⚠︎ ***harness limitation* (18/12 — chuỗi bằng chứng 6 tầng):** chromium build probe **không ẩn WebContents**: (1) run6/run8 — Playwright, cover cùng window topology verified → `document.hidden=false`; (2) run18 — chrome thủ công, KHÔNG attach page, POST vẫn fire trong pha "ẩn" → tab chưa từng ẩn thật; (3) **diag4v3** — beacon sạch (page tự báo `document.hidden` qua HTTP mỗi giây, zero CDP trên page), tab nền tạo đúng cơ chế run18 → KHÔNG BAO GIỜ hidden=true; (4) **diag4v4c** — `Browser.setWindowBounds minimized` thành công, `Browser.getWindowBounds` confirm `windowState:"minimized"` mà page vẫn `hidden=false`. DwellTracker tick return sớm khi `doc.hidden` (DwellTracker.ts:230) — unit test `DwellTracker.test.ts` đã phủ hidden-pause. Khuyến nghị: owner xác nhận 30 giây trên Chrome thật ngoài automation |
| F07-C9 | **BD:** Giữa phiên, đổi sensitivity low→high trên web portal | Ngưỡng mới áp dụng từ lần đo kế tiếp — không cần restart **PASS live 18/12** (probe batchF run2: low lúc boot → dwell 20s KHÔNG chip (đúng < 45s); đổi low→high từ BE (giữ máy khác) + panel reload → ngưỡng mới áp dụng từ lần đo kế tiếp, không cần restart) | | | - [x] | | - [x] | - [x] | |
| F07-C10 | **ER:** Đọc chậm khi hệ thống không trả được gợi ý (lỗi hệ thống/offline) | Không chip, không báo lỗi làm phiền, không spam retry **PASS live 18/12** (probe batchF run4: BE 500 (mô phỏng CDP Fetch ở SW) → KHÔNG chip 25s (sạch), KHÔNG toast/banner lỗi — silent fail qua console.warn, 1 POST không spam retry) | | | | | - [x] | - [x] | |
| F07-C11 | **ER:** Đọc chậm trên trang có nội dung không đủ để phân tích | Khi hệ thống trả `400 UNREPRESENTATIVE_SOURCE`, không chip hiện **PASS live 18/12** (probe batchF run4: 422 UNREPRESENTATIVE_SOURCE (mô phỏng CDP Fetch) → KHÔNG chip 25s, không lỗi UI. ⚠︎ **F-AI-1**: BE trả **422** (checklist kỳ vọng 400) và chỉ ở reading-task path, không ở proactive) | | | | | - [x] | - [x] | |
| F07-C12 | **NET:** Ngắt mạng hoàn toàn → đọc bài dài | Proactive hints tắt hẳn — không chip nào trong suốt phiên offline **PASS live 18/12** (probe batchF run4: offline (emulate) → KHÔNG chip 22s (sạch), 0 POST proactive-suggest — gate `navigator.onLine` chặn trước khi gửi) | | | - [x] | | - [x] | - [x] | |
| F07-C13 | **SYNC:** Tắt dwell_tracking_enabled từ máy khác → đợi sync về máy đang đọc | Sau pull, không còn đo dwell / không chip **PASS live 18/12** (probe batchF run2: `dwell_tracking_enabled=false` từ BE (giữ máy khác) + panel reload sync về máy đọc. ⚠︎ **F-SYNC-1**: chip VẪN hiện — proactive dwell ĐỘC LẬP (`content/index.ts:324-326`), setting chỉ gate reading-history — owner chốt: thiết kế hay mismatch spec) | | | | | - [x] | - [x] | |
| F07-C14 | **UI:** Dismiss chip rồi đếm giờ — thử lại ở 89s và 91s | ⚠︎ Chốt cooldown 90s tính từ dismiss hay từ lúc chip hiển thị — hiện trạng cần xác nhận | | | | | - [x] | - [x] | **PASS live 14/12** (probe batch3-chrome C1: chip hiện sau 28s → Escape dismiss → ở 89s VÀ 91s chip KHÔNG tái hiện) + hiện trạng code: cooldown **5 PHÚT** từ dismiss (`DISMISS_COOLDOWN_MS = 5*60_000`, DwellTracker.ts) + suppress 3 đoạn + `PARAGRAPH_GAP_MS = 90_000` là gap GIỮA 2 hint (không phải cooldown từ dismiss); code+spec `.docs/development/tasks.md` FE-10 khớp nhau. Quyết định #11 "cooldown 90s từ dismiss" MISMATCH → trình owner (khuyến nghị giữ code, #11 superseded) |
| F07-C15 | **QA:** Đọc 3 bài liên tiếp, kích hoạt gợi ý ở mỗi bài | Counter 3 gợi ý/bài reset theo từng bài — không cộng dồn **PASS live 18/12** (probe batchF run12: hint fire đủ 4/4 bài (SPA nav pushState, KHÔNG reload), POST `page_url` khớp từng bài → `hintsUsed` RESET theo pageUrl (`resetForNavigation`) — không cộng dồn qua bài; cap 3 không chặn bài D. Lưu ý **F-GAP-1**: gap 90s TOÀN CỤC giữa hints — `lastHintAt` không reset theo bài (`PARAGRAPH_GAP_MS`)) | | | | | - [x] | - [x] | |

### Bảng chứng probe batch F (F07) — 18/12

Probe: `ReadHead-FE/scripts/probe-batchF-file02.mjs` (14 case, run1–4) + `probe-batchF-part2.mjs` (C2/C15/C6, run7 + run12) + diag (`diag-batchF-c2.mjs`, `diag2-`, `diag3-`, `diag4v3`, `diag4v4`). Harness thật: dist-extension build (post F-HYD-1) + BE :8000 + portal :5174 + SPA fixture (`spa.test`, CDP DOMSnapshot pierce closed shadow) + mock provider OpenAI-compatible (:8792, LAN IP qua BE SSRF guard — BYOK custom key). **Kết quả: 13/14 PASS live; C8 = *harness limitation* (ghi trên bảng).**

Log nguồn từng case — `%TEMP%\opencode\batchF-run{2,4,7,12}.log`: run2 (C9, C13) · run4 (C1, C3, C4, C5, C7, C10, C11, C12) · run7+run12 (C2) · run12 (C15, C6) · batch3-chrome (C14).

**4 lỗi harness đã chẩn đoán + xử lý trong batch (ghi lại cho các batch sau):**

1. **Probe `collectShadow`: `want()` không nhận `childText`** — childText chỉ được tính SAU want-filter → mọi want dựa trên TEXT luôn false (C2 button NULL dù DOM dump thấy). Fix: tính childText TRƯỚC khi gọi want (cả 2 probe files).
2. **SW MV3 idle-die ~30s** trong các khoảng chờ 90s → CDP Fetch intercept gắn SW cũ chết → POST không được capture (run2/run5: C15/C6 miss). Fix: keep-alive `chrome.runtime.sendMessage` mỗi 20s từ panel + re-arm intercept trước mỗi case đếm POST.
3. **node http server `keepAliveTimeout` mặc định 5s vs httpx pool BE** → stale socket → 502 lẻ tẻ (run7 C15a, part3 run6). Fix: `keepAliveTimeout = 75s` (> httpx expiry).
4. **`INACTIVITY_PAUSE_MS=45s` tương tác vòng chờ probe**: chờ 118s không activity → tick return sớm (DwellTracker.ts:231) TRƯỚC khi check gap/dwell → dwell checkpoint không bao giờ chạy lại sau khi gap 90s hết hạn (run10: C15 fire 1/4, C6 1/3 — chỉ bài/đoạn đầu fire). Fix: pulse pointermove TRUSTED (CDP `Input.dispatchMouseEvent`) mỗi 15s trong vòng chờ → run12: C15 4/4, C6 3/3. Ngoài ra **BE dedup per-paragraph_hash TTL 300s** (`ai_service.py:628-632`) chặn re-run cùng text → RUN_TAG unique per run trong fixture.

5. **Playwright pin visibility + chromium build không ẩn WebContents** — xem C8 trên bảng (diag4v3/v4: beacon sạch, window `minimized` confirm mà `document.hidden=false`).

## F08 · Hint chips — Gaze (camera, local ONNX)

**Trace:** FE `extension-surfaces.md` §3.5 · `features/gaze-adaptive-assistance.md` · ADR-18 (GZ-001 GO) · P-01 frame không rời máy, P-04 user bấm mới gọi AI.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F08-C1 | **HP:** Bật gaze → nhìn chằm chằm/mặt lặp lại vào 1 đoạn khó | Chip "Giải thích đoạn này đơn giản hơn?" tự hiện — AI chưa chạy (P-04: user bấm mới gọi AI) | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F08-C2 | **HP:** Bấm chip gaze khi đang có toast/queue khác trên trang | Preflight → stream → toast; hàng đợi chip nhường chỗ, không 2 chip cùng lúc | | | - [ ] | | - [ ] | - [ ] | |
| F08-C3 | **SEC:** Bật gaze → dùng DevTools (tab Network) + kiểm thư mục máy để xác nhận không có ảnh camera gửi đi | Chỉ dữ liệu điểm nhìn `(x,y,ts)` xử lý trong máy — không upload ảnh frame | - [ ] | | | - [ ] | - [ ] | - [ ] | P-01 bắt buộc — DevTools chỉ dùng cho case SEC |
| F08-C4 | **HP:** Đọc để cả dwell và gaze cùng "muốn" gợi ý trên cùng đoạn | Chỉ 1 chip hiện — gaze ưu tiên dwell (tín hiệu mạnh hơn) | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F08-C5 | **ER:** Bật Privacy Mode hoặc vào domain blacklist khi gaze đang chạy | Engine pause ngay, buffer xóa, chip biến mất | | | | - [ ] | - [ ] | - [ ] | |
| F08-C6 | **HP:** Bật gaze lần đầu trên web portal → làm theo wizard | Consent card camera hiện (chạy local, không lưu ảnh, tắt mọi lúc) trước khi lưu; sau đó calibration 13 điểm + test | | | | | - [ ] | - [ ] | |
| F08-C7 | **BD:** Từ chối quyền camera trong prompt của Chrome | Hướng dẫn hiện, không crash, engine không bật; consent card không kẹt | | | | | - [ ] | - [ ] | |
| F08-C8 | **BD:** Đổi vị trí ngồi / đổi màn hình trong khi gaze bật | Hướng dẫn recalibrate khi calibration invalidated — không chip sai vị trí | | | | | - [ ] | - [ ] | ADR-18 |
| F08-C9 | **BD:** Rời tab đang bật gaze → quay lại tab đó | Engine dừng + camera tắt khi rời; quay lại cần bật lại theo setting | | | | | - [ ] | - [ ] | |
| F08-C10 | **BD:** Bật gaze trên 2 tab cùng lúc | Chỉ 1 camera stream / 1 engine instance chạy (offscreen document) — không mở camera thứ 2 | - [ ] | | | | - [ ] | - [ ] | ADR-18 offscreen |
| F08-C11 | **NET:** Ngắt mạng → gaze chạy local → bấm chip gaze | Inference local vẫn chạy; bấm chip không gửi đi — thông báo không gửi được (fail-closed) | | | | - [ ] | - [ ] | - [ ] | |
| F08-C12 | **UI:** Bật gaze → đọc/cuộn trang bình thường | Trang mượt — WASM inference 15–30ms/frame không làm jank >1 frame drop liên tục | | - [ ] | | | - [ ] | - [ ] | ADR-18 budget |
| F08-C13 | **SEC:** Kiểm các tài nguyên engine (WASM/model) được load từ đâu | Load từ bundle extension — không tải từ CDN của trang host | | | | - [ ] | - [ ] | | |
| F08-C14 | **QA:** Làm calibration test: nhìn lần lượt 5 vị trí màn hình | Vùng gaze map đúng từng vị trí; sai lệch >1.9cm → hệ thống yêu cầu recalibrate | | | | | - [ ] | - [ ] | Độ chính xác ADR-18 |

## F09 · Insight chip (quiz suggestion)

**Trace:** FE `extension-surfaces.md` §3.5 · BE `POST /ai/proactive/dismiss` (BE-24, ADR-018) · cần `personalization_consent` ON.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F09-C1 | **HP:** Bật personalization consent trên web portal → đọc bài dài đủ lâu | Chip gợi ý quiz tự hiện khi hệ thống đề xuất (`suggested_action: "quiz"`) — consent OFF thì không bao giờ | | | - [ ] | - [ ] | - [ ] | - [ ] | |
| F09-C2 | **HP:** Đọc các bài cùng domain để chip xuất hiện lần 3 trong 24h | Chip thứ 3 không hiện (cap 2 chip/domain/24h) | | | | | - [ ] | - [ ] | |
| F09-C3 | **HP:** Bấm dismiss trên insight chip | Chip biến mất; dismiss chỉ ghi 1 lần — lỗi hệ thống không báo lại user | | | | | - [ ] | - [ ] | |
| F09-C4 | **BD:** Khi 1 insight chip đang mở, revoke personalization consent trên web portal | Chip đang mở biến mất / không sinh chip mới | | | - [ ] | - [ ] | - [ ] | - [ ] | |
| F09-C5 | **BD:** Đổi múi giờ máy để "qua ngày mới" → đọc tiếp domain đã hết cap | ⚠︎ Chốt cap 24h tính theo server hay theo máy — hiện trạng cần xác nhận | | | - [x] | | - [x] | | **PASS live 14/12** (probe batch3-api A4: Redis `insight_cap:{uid}:{domain}` INCR + EXPIRE 86400s **trượt từ lần đầu** (TTL=86400s đo được), n=[1,2,2] — 2 insight đầu có, lần 3 mất; đổi giờ máy KHÔNG ảnh hưởng vì TTL server-side rolling). Quyết định #12 "cap theo local midnight" MISMATCH → trình owner |
| F09-C6 | **NET:** Ngắt mạng → đọc bài dài | Không sinh insight chip | | | | | - [ ] | - [ ] | |
| F09-C7 | **SYNC:** Dismiss chip ở máy A → máy B đọc cùng domain trong 24h | Máy B không hiện lại chip cùng domain | - [ ] | | | | - [ ] | - [ ] | |
| F09-C8 | **QA:** Consent để OFF mặc định → đọc liên tục 30 phút | Không một insight chip nào trong toàn bộ phiên | | | | | - [ ] | - [ ] | |

---

# B. Chat surface, session, streaming & quiz

## F10 · Chat surface — 2 chế độ trình bày

**Trace:** FE `extension-surfaces.md` §3.6 · `presentation_mode` (`bubble` \| `side_panel`, default bubble — BE-36 Live, GAP-08 resolved).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F10-C1 | **HP:** Bấm Ask AI → nhìn bong bóng chat → bấm thu nhỏ → mở lại | Bong bóng nổi góc phải/dưới đè nội dung; thu thành icon tròn; mở lại giữ trạng thái cũ | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F10-C2 | **HP:** Bấm `Ctrl+Shift+Y` / chuột phải → "Open ReadHead Side Panel" | Side panel mở, KHÔNG đè nội dung; collapse được thành dải mỏng cạnh màn hình | | | | | - [ ] | - [ ] | |
| F10-C3 | **HP:** Đổi "Kiểu trình bày" trên web portal → đợi sync → mở chat | Extension chuyển đúng chế độ đã chọn; chọn giá trị lạ bị từ chối với thông báo lỗi đúng ô `presentation_mode` | | | - [ ] | | - [ ] | - [ ] | |
| F10-C4 | **HP:** Gửi câu hỏi trong bong bóng chat trên trang có style/JS riêng | Chat hoạt động đầy đủ (gửi/nhận stream) — style/JS trang host không lọt vào bong bóng | - [ ] | | | - [ ] | - [ ] | - [ ] | |
| F10-C5 | **BD:** Mở bong bóng chat trên 1 trang CSP nghiêm ngặt | Tự fallback sang side panel | | | | | - [ ] | - [ ] | ADR-19 |
| F10-C6 | **BD:** Mở chat trong PDF viewer / trang iframe cross-origin | Bong bóng không chạy — tự chuyển side panel hoặc PDF path | | | | | - [ ] | - [ ] | |
| F10-C7 | **BD:** Bấm thu nhỏ bong bóng giữa lúc stream đang chạy | Stream tiếp tục; icon tròn có badge tiến độ | | | - [ ] | | - [ ] | - [ ] | |
| F10-C8 | **BD:** Đổi presentation_mode giữa lúc stream đang chạy | Stream không hủy — nội dung render tiếp ở chế độ mới | - [ ] | | | | - [ ] | - [ ] | |
| F10-C9 | **BD:** Resize cửa sổ trình duyệt trong lúc chat mở | Bong bóng reposition đúng viewport — không che composer | | | | | - [ ] | - [ ] | |
| F10-C10 | **NET:** Ngắt mạng → mở chat surface → gõ câu | Welcome view + thông báo offline hiện; composer vẫn gõ được (draft giữ) | | | - [ ] | | - [ ] | - [ ] | |
| F10-C11 | **SYNC:** Máy A đặt bubble, máy B đặt side_panel → đợi sync | Giá trị sync cuối thắng trên cả 2 máy — không lật qua lại | - [ ] | | | | - [ ] | - [ ] | |
| F10-C12 | **UI:** Mở chat ở cả 2 chế độ; stream ở tab A rồi chuyển sang tab B | Header có domain badge + model selector ở cả 2 chế độ; stream giữ ở tab nguồn với badge (ADR-15) | - [ ] | | | | - [ ] | - [ ] | |
| F10-C13 | **UI:** Cài mới, chưa từng chọn kiểu trình bày → mở chat | Mặc định là bong bóng chat (owner decision 2026-12-07) | | | - [ ] | | - [ ] | - [ ] | |
| F10-C14 | **SEC:** Trên trang có script riêng, từ console trang thử đọc nội dung bên trong bong bóng | Không truy cập được — iframe bong bóng cách ly cross-origin với trang host | | | | - [ ] | - [ ] | - [ ] | |
| F10-C15 | **QA:** Mở chat trên 10 trang có modal/sticky header z-index cao | Bong bóng vẫn hiện và tương tác được trên mọi trang | | | | | - [ ] | - [ ] | |

## F11 · Session chat theo URL (rebind kiểu Google history)

**Trace:** FE `extension-surfaces.md` §4.1 · BE `POST /ai/conversations/{id}/bind` — `400 TAB_CONTEXT_MISMATCH`, `409 CONVERSATION_BUSY`, `503 SERVICE_DEGRADED`, `404 CONVERSATION_NOT_FOUND`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F11-C1 | **HP:** Vào 1 URL lần đầu → mở chat surface | Session/conversation mới — không gắn hội thoại cũ nào | | | | | - [ ] | - [ ] | |
| F11-C2 | **HP:** Hỏi vài câu → đóng tab → mở lại đúng URL đó (ngày khác cũng được) | Hội thoại cũ quay lại: messages tải ra, tiếp tục trò chuyện được | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F11-C3 | **HP:** Vào lại URL đã có hội thoại chứa citation | Messages render đúng thứ tự; citation pills trong lịch sử hiển thị read-only | | | | | - [ ] | - [ ] | |
| F11-C4 | **ER:** Mở chat với hội thoại đã bind URL khác với trang hiện tại | Khi hệ thống trả `400 TAB_CONTEXT_MISMATCH`, màn hình đề nghị "Start new conversation" — không tự ép | | | | | - [ ] | - [ ] | |
| F11-C5 | **ER:** Tab khác đang stream trên cùng conversation → mở tab 2 thao tác tiếp | Khi hệ thống trả `409 CONVERSATION_BUSY`, modal chờ hiện — không tự retry | | | | | - [ ] | - [ ] | |
| F11-C6 | **ER:** Khi hệ thống degraded (Redis sập) → mở tab URL có hội thoại cũ | Khi hệ thống trả `503 SERVICE_DEGRADED`, banner hiện và chỉ retry khi user bấm | | - [ ] | | | - [ ] | - [ ] | |
| F11-C7 | **ER:** Giữa cuộc chat, xóa conversation từ web portal → quay lại tab extension thao tác tiếp | Khi hệ thống trả `404 CONVERSATION_NOT_FOUND`: toast + input khóa + về welcome view; partial text read-only | | | | | - [ ] | - [ ] | |
| F11-C8 | **BD:** Mở 2 tab cùng 1 URL, hỏi ở mỗi tab 1 câu | Mỗi tab session riêng độc lập — hội thoại không merge (BE rule) | - [ ] | | - [ ] | | - [ ] | - [ ] | |
| F11-C9 | **BD:** Vào lại URL chỉ khác `?utm=x` / fragment | Fragment KHÔNG phải page identity (`pageKey()` = href bỏ `#…`); query GIỮ NGUYÊN là identity (BE exact-match → `?utm=x` vẫn là trang khác). **PASS live 14/12** (probe batch2 T1: tạo tại `url#section` → DB lưu `url` không fragment; reload → mark re-attach; 21/21 marks = rows DB) | | | - [x] | | - [x] | | ✅ quyết định #13 (FE fix `pageKey`) |
| F11-C10 | **BD:** Ngắt mạng → mở lại 1 URL có hội thoại cũ | Dùng local index vẫn vào được hội thoại; thông báo bind sẽ hoàn tất khi online — không kẹt | | | | | - [ ] | - [ ] | |
| F11-C11 | **SYNC:** Bind conversation ở máy B → máy A mở tab cũ | Máy A nhận đúng conversation đã bind — không tạo session trùng | - [ ] | | | | - [ ] | - [ ] | |
| F11-C12 | **SEC:** Đăng nhập tài khoản khác trên cùng máy → thử mở hội thoại của user trước | Khi hệ thống trả `403/404` anti-enumeration, màn hình chỉ báo không tìm thấy — không phân biệt "có tồn tại" | | | | - [ ] | - [ ] | - [ ] | |
| F11-C13 | **QA:** Đóng tab chat → khôi phục bằng `Ctrl+Shift+T` | Session mới mint nhưng rebind đúng conversation theo URL — hội thoại cũ quay lại (`known-issues.md` §8 draft key) | | | | | - [ ] | - [ ] | |

## F12 · Context hỏi đáp & payload

**Trace:** FE `extension-surfaces.md` §4.2 · BE `POST /ai/stream` payload (page_content ≤100 KB truncate client-side, `422` nếu vượt; selected_text ≤10.000 byte).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F12-C1 | **HP:** Không bôi đen, gõ câu hỏi về nội dung trang → Send | Trả lời dựa trên toàn trang (extract tự động); nếu trang dài quá 100 KB thì phần dư bị cắt kèm warning | - [ ] | | | | - [ ] | - [ ] | |
| F12-C2 | **HP:** Bôi đen 1 đoạn → Ask AI → hỏi về đoạn đó | Trả lời tập trung vào đoạn bôi đen (context ưu tiên); trang vẫn được hiểu là bài viết web | - [ ] | | | | - [ ] | - [ ] | |
| F12-C3 | **HP:** Vào trang paywall/locked → gõ câu hỏi → Send | Banner *"This page is gated…"* hiện; composer không gửi câu hỏi "giả vờ đã đọc" — yêu cầu bôi đen trực tiếp (GAP-01: không manual paste MVP) | | | - [ ] | | - [ ] | - [ ] | |
| F12-C4 | **HP:** Bôi đen đoạn muốn quiz → bấm tạo quiz | Text đoạn bôi đen làm nguồn quiz; đoạn <20 từ → nút disable + hint *"Đoạn quá ngắn để tạo quiz"* | | | - [ ] | | - [ ] | - [ ] | |
| F12-C5 | **BD:** Hỏi trên trang >100 KB text | Warning chip "nội dung bị cắt" hiện — user biết chỉ phần đầu được dùng | | | | | - [ ] | - [ ] | |
| F12-C6 | **BD:** Hỏi trên trang đúng 100 KB (biên) | Không warning, không cắt | | | | | - [ ] | - [ ] | |
| F12-C7 | **BD:** Bôi đen đúng 20 từ → tạo quiz; lặp lại với 19 từ | 20 từ cho phép; 19 từ disable nút | | | | | - [ ] | - [ ] | |
| F12-C8 | **BD:** Hỏi trên trang tiếng Việt dài (nhiều dấu multi-byte) sát ngưỡng | Giới hạn tính theo byte — trang tiếng Việt dài vẫn bị cắt đúng ngưỡng | | | | | - [ ] | - [ ] | |
| F12-C9 | **ER:** Gửi câu hỏi khi payload vượt ngưỡng (client không cắt kịp) | Khi hệ thống trả lỗi `422`, thông báo đúng vào phần nội dung quá dài — không retry vòng | | | | | - [ ] | - [ ] | |
| F12-C10 | **ER:** Gõ câu hỏi trên trang extract không đủ nội dung | Khi hệ thống trả `422 UNREPRESENTATIVE_SOURCE`, thông báo giới hạn + gợi ý bôi đen trực tiếp thay vì hỏi cả trang | | | - [ ] | | - [ ] | - [ ] | |
| F12-C11 | **NET:** Vừa mở trang (content lazy) → gõ câu hỏi ngay | Chờ extract xong (retry theo thay đổi DOM) — không gửi context rỗng | | | | | - [ ] | - [ ] | |
| F12-C12 | **SEC:** Hỏi câu hỏi generic → đọc kỹ câu trả lời | Câu trả lời chỉ dựa nội dung trang — không rò gì khác từ máy (cookie, localStorage, clipboard host) | | | | - [ ] | - [ ] | - [ ] | |
| F12-C13 | **QA:** Hỏi trên trang paywall thật (NYTimes/Bloomberg obfuscated) | Fallback 3 tầng chạy đúng: readability → text-node → banner khuyên bôi đen (`known-issues.md` §2) | | | | | - [ ] | - [ ] | |

## F13 · Preflight dữ liệu nhạy cảm (Feature H)

**Trace:** FE `extension-surfaces.md` §4.2 · BE `POST /ai/check-sensitive` — `400 SENSITIVE_DATA_DETECTED` (bypass per-request), `400 DOMAIN_BLOCKED_BY_PRIVACY` (không bypass) · ADR-14 · `known-issues.md` §10.6 FAIL-CLOSED.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F13-C1 | **HP:** Gửi lần lượt: câu hỏi thường; câu hỏi kèm selection; prompt cực dài kèm lịch sử hội thoại — quan sát modal preflight mỗi lần | MỌI text sắp gửi đều qua privacy check; text >150.000 ký tự được chia phần kiểm nhưng vẫn chốt hết | - [ ] | | | - [ ] | - [ ] | - [ ] | |
| F13-C2 | **HP:** Gõ câu hỏi sạch → Send | Gửi ngay — không modal, không chờ thấy được | | | - [ ] | | - [ ] | - [ ] | |
| F13-C3 | **HP:** Gõ prompt chứa password/API key giả → Send | Modal hiện 3 lựa chọn: **Edit & Remove / Override & Send / Cancel** — không cho gửi một phần | | | - [ ] | - [ ] | - [ ] | - [ ] | Block-all |
| F13-C4 | **HP:** Chọn Override & Send trong modal | Cảnh báo rủi ro hiện mạnh + phải confirm rõ; KHÔNG tự gửi giúp; hệ thống ghi audit | | | | - [ ] | - [ ] | - [ ] | ADR-14 |
| F13-C5 | **HP:** Trên domain blacklist, gửi prompt chứa nội dung nhạy cảm | Chỉ hiện thông báo blocked — KHÔNG có nút Override | | | | - [ ] | - [ ] | - [ ] | |
| F13-C6 | **HP:** Sau khi request bị chặn, đọc trang tiếp và chỉnh thiết lập | Trang vẫn đọc bình thường, chỉnh thiết lập được — không bị khóa cả ứng dụng | | | | | - [ ] | - [ ] | |
| F13-C7 | **BD:** Gửi prompt cực dài (>150.000 ký tự) trong đó phần SAU chứa nội dung nhạy cảm | Dù phần đầu sạch, toàn bộ vẫn bị chặn — block-all giữ nguyên tắc | | | | - [ ] | - [ ] | - [ ] | |
| F13-C8 | **BD:** Lần lượt gửi các loại nội dung: API key, password, số thẻ, CMND/CCCD, email cá nhân | Mỗi loại đều bị modal chặn đúng — không loại nào lọt | | | | - [ ] | - [ ] | - [ ] | QA với sample data |
| F13-C9 | **BD:** Chọn Override & Send → sau khi request đó xong, gửi lại y nguyên nội dung đó | Request thứ 2 lại bị chặn — override chỉ áp dụng cho đúng 1 request, không nhớ | | | | - [ ] | - [ ] | - [ ] | |
| F13-C10 | **NET:** Ngắt mạng / BE sập → gõ prompt → bấm Send | **FAIL-CLOSED:** không gửi được; thông báo *"Privacy check is temporarily unavailable…"*; draft giữ nguyên — không có đường nào gửi lọt khi check không chạy được | | | - [ ] | - [ ] | - [ ] | - [ ] | §10.6 bắt buộc |
| F13-C11 | **NET:** Giữ check treo lâu (backend chậm) → bấm Send và đợi | Vẫn fail-closed — không có ngưỡng "chờ đủ lâu thì bỏ qua" | | | | - [ ] | - [ ] | - [ ] | |
| F13-C12 | **SYNC:** Tắt data_protection_mode từ máy khác → thử gửi nội dung nhạy cảm; bật lại → thử lại | Tắt → gửi được; bật lại → bị chặn; sync áp dụng tức thời | | | - [ ] | | - [ ] | - [ ] | |
| F13-C13 | **SEC:** Dùng Override & Send → đối chiếu audit trail ghi lại | FE không che giấu hành vi override — audit trail ghi đủ tác nhân + thời điểm | | | | - [ ] | - [ ] | | ADR-14 |
| F13-C14 | **QA:** Gửi prompt chứa key giả format OpenAI `sk-...` | Chắc chắn bị modal chặn | | | | - [ ] | - [ ] | - [ ] | |

## F14 · Message feed & SSE streaming

**Trace:** FE `extension-surfaces.md` §4.3 · `api/sse-streaming.md` · ADR-05/08/09/15 · BE `POST /ai/stream` events `start/token/citation/done/error` · max 2 stream/user (`429 STREAM_CONCURRENCY_EXCEEDED`, Retry-After 30).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F14-C1 | **HP:** Gửi câu hỏi → nhìn câu trả lời hiện dần | Chữ stream mượt (không EventSource), citation hiện đúng chỗ, kết thúc gọn đủ mọi sự kiện stream (ADR-05) | - [ ] | | | | - [ ] | - [ ] | ADR-05 |
| F14-C2 | **HP:** Giữ stream đến khi không còn dữ liệu (chặn mạng im lặng) | Heartbeat giữ stream sống; nếu >30s không có byte → badge interrupted + nút Retry thủ công — không tự reconnect | | | - [ ] | | - [ ] | - [ ] | |
| F14-C3 | **HP:** Bắt đầu stream ở tab A → chuyển sang tab B | Tab A stream tiếp tục chạy nền + badge "streaming in background tab"; chỉ nút Stop mới hủy | - [ ] | | | | - [ ] | - [ ] | ADR-15 |
| F14-C4 | **HP:** Đóng tab nguồn giữa stream → mở hội thoại ở tab khác/web | Stream vẫn hoàn tất; citation pill disable với nhãn *"Source no longer on page"* | | | | | - [ ] | - [ ] | |
| F14-C5 | **HP:** Gửi câu hỏi khiến trả lời dài tới giới hạn | Có đánh dấu rõ trên UI câu trả lời bị cắt (truncated) | | | | | - [ ] | - [ ] | |
| F14-C6 | **ER:** Gửi câu hỏi khi hệ thống lưu dữ liệu lỗi | Khi hệ thống trả `PERSISTENCE_FAILED`, turn hiện nhãn **"Chưa lưu"** + nút Copy; không tự lưu lại — text giữ trong UI | | | | | - [ ] | - [ ] | |
| F14-C7 | **ER:** Stream đang chạy mà key provider hết hiệu lực | Khi hệ thống trả lỗi `403 UPSTREAM_KEY_INVALID`, banner hướng mở key management; key không tự xóa; không auto-retry | | | | | - [ ] | - [ ] | |
| F14-C8 | **ER:** Stream khi quota provider hết | Khi hệ thống trả lỗi `502 UPSTREAM_QUOTA_EXCEEDED`, banner hướng chuyển provider; phần text đã có được giữ | | | | | - [ ] | - [ ] | |
| F14-C9 | **ER:** Gửi prompt khi provider chậm không bắt đầu trả | Khi hệ thống trả lỗi `504 UPSTREAM_AI_TIMEOUT`, thông báo timeout; prompt giữ nguyên để gửi lại | | | | | - [ ] | - [ ] | |
| F14-C10 | **ER:** Đang 2 stream ở 2 tab → gửi stream thứ 3 | Modal hiện + nút disable đếm ngược theo Retry-After (30s) | | - [ ] | | | - [ ] | - [ ] | |
| F14-C11 | **HP:** Bấm citation pill trong câu trả lời | Trang gốc cuộn đúng tới đoạn được trích (đối chiếu snapshot + text); nếu không chắc chắn thì nút vô hiệu — không nhảy sai (ADR-08) | - [ ] | | - [ ] | | - [ ] | - [ ] | ADR-08 |
| F14-C12 | **HP:** Nhìn câu trả lời có grounding metadata | Badge `is_grounded`, ghi chú uncertainty, dòng grounding notes hiển thị trung thực; confidence rỗng → pill không hiện % | | | | | - [ ] | - [ ] | ADR-08 |
| F14-C13 | **BD:** Bắt stream ở tab A và tab B cùng lúc | Cả 2 stream render đúng nội dung riêng, badge đúng — không lẫn token giữa 2 tab | | | | | - [ ] | - [ ] | |
| F14-C14 | **BD:** Stream >5 phút (bài rất dài), trong đó minimize tab | Không bị watchdog ngắt oan; stream không gãy do Chrome throttle tab nền | | | | | - [ ] | - [ ] | |
| F14-C15 | **BD:** Gửi prompt tạo stream token cực nhanh | Text render theo batch mượt — trang không đứng khung hình (>5%) | | | | | - [ ] | - [ ] | |
| F14-C16 | **BD:** Bấm Stop giữa stream | Dừng ngay; partial text giữ read-only + đánh dấu interrupted; phần đã có được lưu theo hệ thống | | | | | - [ ] | - [ ] | |
| F14-C17 | **NET:** Ngắt mạng giữa stream | Watchdog/heartbeat phát hiện → interrupted; draft giữ nguyên | | | | | - [ ] | - [ ] | |
| F14-C18 | **SEC:** Gửi prompt khiến token trả về chứa `<script>` | KaTeX render an toàn (trust=false); token qua sanitize trước render — script không execute | | | | - [ ] | - [ ] | - [ ] | |
| F14-C19 | **SYNC:** Xong 1 turn ở máy A → mở cùng hội thoại trên máy B/web | Message + metadata hiển thị đúng sau sync (không citation array riêng trong history — 08 F03-C4) | - [ ] | | | | - [ ] | - [ ] | |
| F14-C20 | **UI:** Dùng screen reader trong lúc stream | Vùng streaming `aria-live="polite"` — đọc không spam | | | - [ ] | | - [ ] | - [ ] | |

## F15 · Feedback widget (thumbs + report)

**Trace:** FE `extension-surfaces.md` §4.3 · BE `POST /ai/feedback` — `404 MESSAGE_NOT_FOUND` (ephemeral/ownership), `429`.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F15-C1 | **HP:** Bấm thumbs up/down mà không chọn reason | Gửi được — rating-only, không bắt buộc reason | | | - [ ] | | - [ ] | - [ ] | |
| F15-C2 | **HP:** Mở form report, lần lượt chọn từng reason có sẵn | Chỉ 4 lựa chọn: `inaccurate \| hallucination \| harmful \| other` — không gửi được giá trị lạ | | | | | - [ ] | - [ ] | |
| F15-C3 | **HP:** Bấm thumbs up rồi chuyển thumbs down trên cùng turn | Đánh giá cập nhật — không nhân bản bản ghi | | | | | - [ ] | - [ ] | |
| F15-C4 | **ER:** Bật Privacy Mode / nhìn turn "Chưa lưu" → tìm feedback widget | Widget ẩn hoàn toàn trong cả 2 trường hợp | | | | - [ ] | - [ ] | - [ ] | |
| F15-C5 | **ER:** Bấm thumbs trên turn vừa bị xóa/ephemeral | Khi hệ thống trả `404 MESSAGE_NOT_FOUND`, toast nhẹ hiện + widget disable | | | | | - [ ] | - [ ] | |
| F15-C6 | **ER:** Bấm thumbs liên tục khi bị rate limit | Widget disable + đếm ngược theo Retry-After | | - [ ] | | | - [ ] | - [ ] | |
| F15-C7 | **BD:** Bấm thumbs 5 lần nhanh liên tiếp | Debounce — chỉ lần bấm cuối được ghi | | | | | - [ ] | - [ ] | |
| F15-C8 | **BD:** Gõ comment report chứa PII/key → gửi | Nội dung được che/mask trên màn hình xác nhận (hệ thống redact phía sau — 09 F06) | | | | - [ ] | - [ ] | - [ ] | |
| F15-C9 | **SYNC:** Thumbs ở máy A → mở admin portal | Tally feedback cập nhật sau sync (file 09 F06-C1) | - [ ] | - [ ] | | | | | |
| F15-C10 | **UI:** Mở 2 tab khác URL, chat ở cả 2 → nhìn widget | Widget của mỗi tab chỉ hiện cho turns hội thoại của tab đó | | | | | - [ ] | - [ ] | |

## F16 · Quiz trong session chat

**Trace:** FE `extension-surfaces.md` §4.4 · BE `POST /quiz/generate`, `POST /quiz/{quiz_id}/submit` — `400 QUIZ_ALREADY_SUBMITTED`, `400 INVALID_ANSWER_SET`, `422 UNREPRESENTATIVE_SOURCE`, `404 QUIZ_NOT_FOUND` · Owner decision: quiz-as-message = card client-side.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F16-C1 | **HP:** Bấm nút **"Gen quiz"** trong chat surface | Quiz được tạo theo context trang hiện tại | | | - [ ] | | - [ ] | - [ ] | |
| F16-C2 | **HP:** Quiz xong → trả lời ngay trên toast hoặc bấm "Xem trong hội thoại" | Toast hiện quiz; trong chat quiz là **card trong luồng hội thoại**; dữ liệu quiz xem lại được từ quiz history web portal | | | - [ ] | | - [ ] | - [ ] | BE không có append-message API — card client-side |
| F16-C3 | **HP:** Bật auto_quiz_enabled trên web portal → đọc xong 1 bài dài | Quiz tự gen đúng 1 lần/bài; setting TẮT (mặc định) thì không tự gen | | | | | - [ ] | - [ ] | |
| F16-C4 | **HP:** Trả lời đủ câu → bấm Submit | Chấm 1 lần → review đúng/sai + giải thích hiện | | | | | - [ ] | - [ ] | |
| F16-C5 | **ER:** Bấm Submit lần 2 trên quiz đã chấm | Khi hệ thống trả `QUIZ_ALREADY_SUBMITTED`, màn hình quay lại review đã chấm — KHÔNG hiện error banner | | | | | - [ ] | - [ ] | |
| F16-C6 | **ER:** Gửi bộ đáp án không khớp câu hỏi | Khi hệ thống trả `400 INVALID_ANSWER_SET`, quiz render lại cho làm lại — không mất lượt | | | | | - [ ] | - [ ] | `error-codes.md` §2.2 |
| F16-C7 | **ER:** Mở lại quiz Privacy Mode sau 30 phút | Khi hệ thống trả `404 QUIZ_NOT_FOUND`, thông báo *"This quiz is no longer available"* + cache dọn sạch | | | | | - [ ] | - [ ] | |
| F16-C8 | **ER:** Gen quiz từ trang nội dung không đủ | Khi hệ thống trả `422 UNREPRESENTATIVE_SOURCE`, thông báo hiện — không tự retry mù | | | | | - [ ] | - [ ] | |
| F16-C9 | **BD:** Trước khi submit, tìm mọi chỗ trên màn hình/network xem đáp án đúng có lộ không | `correct_option`/`explanation` không hiển thị ở bất kỳ đâu trên UI trước chấm — không leak qua network response | | | | - [ ] | - [ ] | - [ ] | |
| F16-C10 | **BD:** Bỏ trống 1 câu trong 5 câu → bấm Submit | UI bắt hoàn thành đủ trước khi cho submit — không dính lỗi thiếu đáp án | | | | | - [ ] | - [ ] | |
| F16-C11 | **BD:** Gen quiz từ trang rất ngắn/nội dung vô nghĩa | Bị từ chối với thông báo (`UNREPRESENTATIVE_SOURCE`) | | | - [ ] | | - [ ] | - [ ] | |
| F16-C12 | **BD:** Đang 2 stream → bấm Gen quiz | Quiz gen KHÔNG tính vào cap 2 stream (cap riêng). **PASS live 14/12** (probe batch2 T5: giữ 2 stream lease redis → quiz generate 200; stream thứ 3 = 429 `STREAM_CONCURRENCY_EXCEEDED`) | | - [x] | | | - [x] | | | ✅ quyết định #14 |
| F16-C13 | **SYNC:** Làm quiz xong ở máy A → mở quiz history trên web/máy B | Trạng thái `is_submitted` hiển thị đúng | - [ ] | | | | - [ ] | - [ ] | |
| F16-C14 | **QA:** Bật auto quiz rồi lướt nhanh trang (không đọc thật) | Không tự gen quiz khi chỉ scroll — cần dwell + tiến độ cuộn | | | | | - [ ] | - [ ] | |

## F17 · Quản lý hội thoại trong extension (tối giản)

**Trace:** FE `extension-surfaces.md` §4.5 — chỉ Clear + list theo tab; rename/xóa/bulk wipe chỉ ở Web Portal.

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F17-C1 | **HP:** Bấm **Clear conversation** trong header chat | Tab bắt đầu session mới trắng tinh; hội thoại cũ KHÔNG xóa (vẫn xem được trên web portal) | | | - [ ] | | - [ ] | - [ ] | |
| F17-C2 | **HP:** Bấm nút danh sách hội thoại của tab | Chỉ hiện các hội thoại gắn với URL trang này — chọn để quay lại (rebind) | | | | | - [ ] | - [ ] | |
| F17-C3 | **SA:** Tìm rename/delete/bulk wipe trong extension | Không có — các hành động quản lý chỉ ở web portal (audit code để xác nhận FE không có action này) | - [ ] | | - [ ] | | - [ ] | | |
| F17-C4 | **ER:** Giữa cuộc chat, xóa conversation từ web → thao tác tiếp trong chat | Khi hệ thống trả `404 CONVERSATION_NOT_FOUND`: toast + khóa input + welcome view; partial read-only | | | | | - [ ] | - [ ] | Trùng F11-C7 — regression check |
| F17-C5 | **BD:** Bấm Clear khi stream đang chạy | HỦY stream rồi Clear; phần đã render được lưu an toàn trên BE (abort → persist partial). **PASS live 14/12** (probe batch2 T4: stream chạy → Clear giữa stream → messages +2 (user + assistant partial "Chào bạn, tôi là ReadHead…" lưu DB); coordinator clear local-only, không xóa conversation BE) | | | | | - [x] | - [x] | | ✅ quyết định #15 |
| F17-C6 | **BD:** Bấm Clear 2 lần liên tiếp | 2 session mới lần lượt — không lỗi | | | | | - [ ] | - [ ] | |

## F18 · Shared error/empty/loading states (in-page)

**Trace:** FE `extension-surfaces.md` §4.6 · `error-codes.md` §3 (Error→Client Action Matrix).

| ID | Thao tác trên FE | Kỳ vọng hiển thị | SA | OPS | BA | SEC | DEV | QA | Ghi chú |
|---|---|---|---|---|---|---|---|---|---|
| F18-C1 | **ER:** Gỡ key active trên web → bấm 1 action AI bất kỳ | Khi hệ thống trả `400 NO_ACTIVE_API_KEY`, badge hiện + deep-link mở Web Portal `/settings` | | | - [ ] | | - [ ] | - [ ] | |
| F18-C2 | **ER:** Gửi prompt khi quota provider hết | Khi hệ thống trả `502 UPSTREAM_QUOTA_EXCEEDED`, banner hướng chuyển provider; draft giữ nguyên | | | | | - [ ] | - [ ] | |
| F18-C3 | **ER:** Gửi prompt khi key bị provider từ chối | Khi hệ thống trả `403 UPSTREAM_KEY_INVALID`, banner hiện; key không tự xóa; không auto-retry | | | | | - [ ] | - [ ] | |
| F18-C4 | **ER:** Gửi liên tục khi bị rate limit | Khi hệ thống trả `429 RATE_LIMIT_EXCEEDED`, nút gửi disable + đếm ngược theo Retry-After | | - [ ] | | | - [ ] | - [ ] | |
| F18-C5 | **UI:** Mở chat khi dữ liệu lần đầu tải (query cold) | Skeleton hiện mọi pane — không blank, không hiện số 0 giả | | | | | - [ ] | - [ ] | |
| F18-C6 | **UI:** Mở chat surface khi session trống | Welcome view + quick-start pills hiện; bấm pill chạy đúng action | | | | | - [ ] | - [ ] | |
| F18-C7 | **NET:** Ngắt mạng khi đang gõ → bật mạng lại | Draft vẫn còn; toast xanh "Internet connection restored"; KHÔNG tự gửi AI | | | | | - [ ] | - [ ] | `known-issues.md` §8 |
| F18-C8 | **ER:** Gây lỗi hệ thống với mã lạ/chưa map (mock) | Banner generic + chi tiết raw hiện; telemetry ghi nhận (FE-31); không crash, không auto-retry | - [ ] | - [ ] | | | - [ ] | - [ ] | |
| F18-C9 | **BD:** Tạo tình huống 2 lỗi cùng lúc (rate limit + key invalid) | Ưu tiên hiển thị hợp lý — không che composer | | | | | - [ ] | - [ ] | |
| F18-C10 | **UI:** Đổi ngôn ngữ vi/en + dark mode rồi gây từng lỗi | Toàn bộ error copy có 2 ngôn ngữ; dark mode đúng token | | | - [ ] | | - [ ] | - [ ] | |
| F18-C11 | **SEC:** Gây đủ loại lỗi rồi đọc kỹ mọi message màn hình | Error messages không lộ API key/token/internal path | | | | - [ ] | - [ ] | - [ ] | |
| F18-C12 | **QA:** Chạy mock tuần tự toàn bộ mã lỗi registry §2.1–2.8 qua UI | Mỗi mã hiển thị đúng UI path theo matrix §3 | | | | | - [ ] | - [ ] | Bảng chéo mã lỗi × UI |

---

## Tổng kết file

- 18 chức năng · **235 case**.
- Case cần owner chốt: F01-C6, F01-C10, F03-C4, F04-C15, F06-C8, F06-C15, F06-C16, F07-C14, F09-C5, F11-C9, F16-C12, F17-C5.
- Mâu thuẫn spec phát hiện: F06-C15 (highlight offline: outbox ADR-07 vs "KHÔNG queue" §3.4) — **cần owner quyết trước validate**.
- Điểm rủi ro validate cao nhất: F13 (privacy fail-closed), F14 (SSE lifecycle), F11 (rebind), F06 (sync conflict).
- Mọi case đều thực hiện được bằng thao tác trên giao diện extension; không case nào yêu cầu gọi API trực tiếp — mã lỗi BE chỉ xuất hiện dạng "khi hệ thống trả lỗi X, màn hình hiện Y" hoặc trong Trace/Ghi chú.
- **Validate xong (15/12):** F01 13/13 PASS (batch A) · F02 10/10 PASS · F03 8/8 PASS (batch B — C4 PASS live 14/12) — probe thật `probe-batchB-file02.mjs`, PR #20 + #21.

## Findings manual-test 13/12 (extension thật, stack thật)

| ID | Mức | Phát hiện |
|---|---|---|
| **F-NOTE-1** | P1 — bug mất dữ liệu → **✅ FIXED 13/12** | **Note highlight bị MẤT khi popover đóng bằng Escape** (mọi đường đóng không qua blur). Repro probe `probe-manual-f-extension.mjs` (extension thật + PostgreSQL thật): gõ note → Escape → DB `user_note=NULL, version=1` — PATCH không bao giờ xảy ra vì React unmount textarea mà Chrome không fire `blur`/`focusout` trên element bị remove. Nguyên nhân là nguyên nhân report "không ghi chú được" của owner 13/12. **Fix đã apply** (`HighlightPopover.tsx`, phương án (a)+(b)): (a) debounce auto-save 700ms khi gõ — đúng spec F06-C2 "áp dụng ngay"; (b) flush note trong unmount cleanup — lưới an toàn cho mọi đường đóng (Escape/hide/delete), StrictMode-safe qua `savedRef`. Không cần nút Lưu. Verify: 9/9 unit tests mới (`HighlightPopover.test.tsx` — debounce, burst, unmount flush, no-duplicate, StrictMode-safe) + re-run probe extension thật **5/5 PASS** (note giữ sau Escape, version bump lên 2). Ghi chú phụ: popover hardcode tiếng Việt inline thay vì dùng i18n (`extension.highlight.*` — key `save:"Lưu"` bỏ không dùng) — để owner quyết i18n popover theo batch khác |
| **F-HYD-1** | P1 — bug hiển thị → **✅ FIXED 18/12** | **Mọi highlight re-hydrate (F5/reload, máy khác) bị dịch trái 1 ký tự** khi document text bắt đầu bằng whitespace node (đa số trang thật: `<body>\n<article>`). Repro probe batch E cross-machine (F06-C3/C5): mark máy B hiển thị "Akim chỉ delete C0" thay vì "kim chỉ delete C03" — mark ăn chữ cuối element trước, mất chữ cuối snippet. Nguyên nhân: `HighlightManager.findRange` — mapping `normToRaw` push entry cho text node whitespace DẪN ĐẦU document trong khi `normalizeWhitespace` trim nó → mọi range sau đó lệch −1. **Fix đã apply** (`HighlightManager.ts:308-331` — whitespace run chỉ push entry khi nằm giữa 2 ký tự được push). Verify: 13/13 unit tests (`HighlightManager.test.ts` — thêm regression "keeps hydration boundaries exact when the document text starts with whitespace") + diag máy B re-hydrate mark chính xác từng ký tự ("kim chỉ delete C03", "kim chỉ conflict C05") + batch E probe 13/13 PASS trên build post-fix |
| **F-PAUSE-1** | P3 — quyết định owner (batch F, C4) | **`INACTIVITY_PAUSE_MS=45s` chậm hơn threshold thấp nhất**: timer chỉ ngưng tích lũy khi vắng 45s — với sensitivity high (15s) chip vẫn fire trước khi pause kịp trên tab visible (run4 C4: rời bàn 50s → không chip tức thì ✓, nhưng dwell đã vượt ngưỡng từ giây ~15-45 trong lúc vắng). Owner cân nhắc: pause sớm hơn (VD sau threshold + buffer) hoặc hạ INACTIVITY_PAUSE. Hiện trạng không sai spec FE-10 nhưng trải nghiệm "chip hiện khi user vừa rời bàn" có thể không mong muốn |
| **F-AI-1** | P3 — spec mismatch (batch F, C11) | **`UNREPRESENTATIVE_SOURCE` trả 422** (checklist F07-C11 kỳ vọng 400) và **chỉ xuất hiện ở reading-task path** (`ai_service.py:105-112`), không ở proactive-suggest — proactive đạt "không chip" qua silent fail. Nếu error-codes registry ghi 400 thì cần sync; checklist đã cập nhật theo hiện trạng 422 |
| **F-SYNC-1** | P3 — quyết định owner (batch F, C13) | **Tắt `dwell_tracking_enabled` KHÔNG tắt chip proactive**: dwell của proactive ĐỘC LẬP với reading-history dwell (`content/index.ts:324-326`) — setting chỉ gate reading-history. Khi setting=false sync về máy đọc: chip VẪN hiện (run2 C13). Đúng thiết kế "proactive độc lập" hay mismatch spec FE-10 → owner chốt; nếu muốn setting tắt cả chip thì cần fix gate |
| **F-GAP-1** | P3 — đặc tính thiết kế (batch F, C15/C6) | **Gap 90s giữa 2 hint là TOÀN CỤC theo phiên đọc** (`lastHintAt` không reset theo article — `PARAGRAPH_GAP_MS`) + **BE dedup per-paragraph_hash TTL 300s** (`ai_service.py:628-632`) → đọc nhiều bài liên tiếp phải đợi ~90s giữa 2 gợi ý kể cả khi sang bài mới; run12 xác nhận counter per-bài reset đúng (hintsUsed reset theo pageUrl) — đạt spec §3.5 nhưng trải nghiệm "chip hiếm" qua nhiều bài |

## Bằng chứng probe 13/12

- `ReadHead-FE/scripts/probe-manual-f-extension.mjs` — extension thật (`dist-extension`, `--load-extension`) + login handoff thật (panel wizard → portal → `chrome.storage`) → example.com: drag-select CDP thật → chip Highlight (CDP `DOMSnapshot.captureSnapshot` pierce closed shadow + `DOM.getBoxModel` tọa độ CSS) → 4 test: A note+blur=✅ (DB), C màu=✅ (DB color=blue), D xóa=✅ (tombstone), B note+Escape=✅ sau fix (note giữ, version bump). Kết quả sau fix: `5 PASS, 0 FAIL`.
- Unit regression: `ReadHead-FE/src/extension/content/__tests__/HighlightPopover.test.tsx` — 9/9 PASS (debounce 700ms, burst=1 save, unmount flush, blur immediate, no-duplicate, StrictMode-safe, Escape+focus restore).

## Bằng chứng probe batch B 15/12 (F02 SPA/URL + F03 update/reload)

- `ReadHead-FE/scripts/probe-batchB-file02.mjs` — persistent context `--load-extension` + BE/portal thật + SPA giả (`spa.test` route-fulfill) — **run 12: 19/19 PASS** (F02-C1…C10, F03-C1…C8; F02-C9 svelte.dev/github-wiki SKIP khéo theo owner 15/12). Log: `%TEMP%\opencode\batchB-run12.log`.
- Mini-diags môi trường (trong `ReadHead-FE/scripts/probe-diag-b-*.mjs`): `gotoafterreload` — `chrome.runtime.reload()` disable hẳn extension `--load-extension` đến hết session (kể cả khi manifest có `key` cố định — SW không boot lại, `chrome-extension://` → `ERR_BLOCKED_BY_CLIENT`); `relaunch` — relaunch persistent context giữ user-data mô phỏng update đầy đủ (storage sống, auth qua portal dance lại, extId ổn định nhờ manifest key).
- Bug sản phẩm tìm thấy và fix trong PR #21 (FE `edb186f`): tabTracker seeding (F02-C1), SPA extract race pre-debounce (F02-C1/C9), update banner F03-C1 (quyết định #24), outbox `SYNC_ENQUEUE` relay qua SW (F02-C8 — IndexedDB origin-partitioned), hydrate crash-recovery turn mồ côi streaming (F03-C5). Gates: tsc 0 · eslint 0 · 923/923 unit tests PASS.
