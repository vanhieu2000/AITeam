# Hồ sơ yêu cầu chuẩn — BẮT BUỘC KHI NHẬN YÊU CẦU MỚI (chủ dự án chốt 04/12/2026, MyControls R-028)

Áp dụng cho mọi dự án, mọi AI. Bổ sung cho v6; chỗ nào v6 ghi "không mở kế hoạch riêng" thì hiểu là: `docs/KE-HOACH-DU-AN.md` vẫn là kế hoạch tổng, còn mỗi yêu cầu có một hồ sơ làm việc được trỏ tới từ đó.

## Trước khi sửa code
1. **Đọc và kiểm tra hiện trạng** (tài liệu, code, chạy thử khi được). Ghi rõ điều nào đã chạy, điều nào mới đọc code.
2. **Lập hồ sơ** `requests/R-xxx-<tên>.md` trong dự án theo mẫu `templates/HO-SO-YEU-CAU.md`: yêu cầu nguyên văn, quy định, bảng công việc, tiêu chuẩn nghiệm thu, bàn giao.
3. **Đối chiếu hai chiều:** mỗi ý của chủ dự án có mã công việc; mỗi công việc có tiêu chí "Đạt khi" kiểm được và phạm vi file. Một AI chưa biết gì về cuộc trò chuyện đọc hồ sơ phải làm được.
4. **Chủ dự án duyệt một lần.** Câu hỏi về chức năng, giao diện, lỗi thì tự kiểm tra và tự quyết (ghi vào mục Quyết định); chỉ hỏi quyết định sản phẩm, bảo mật, hành động không hoàn tác.

## Bộ hồ sơ bắt buộc của mỗi dự án
- **Tạo dự án mới là tạo ngay đủ bộ** theo `templates/BO-HO-SO-DU-AN.md`; dự án cũ thiếu file thì bổ sung khi nhận yêu cầu tiếp theo.
- Mỗi yêu cầu có đủ: hồ sơ `requests/R-xxx`, task `tasks/U-xxx`, kế hoạch test `docs/test/R-xxx-ke-hoach-test.md`, bảng nghiệm thu `docs/nghiem-thu/R-xxx.md`.
- File phải **có thật trong thư mục dự án trên máy** và nằm trong git. Mới nằm ở worktree / nhánh thì ghi rõ và báo chủ dự án.

## Trong khi làm
- Bắt đầu việc nào thì chuyển 🟡; xong thì 🔵; chỉ ghi ✅ khi có bằng chứng (lệnh đã chạy và kết quả thật). Cập nhật ngay, commit cùng code.
- Yêu cầu bổ sung hoặc đổi ý: thêm vào hồ sơ, đối chiếu lại bảng công việc, rồi mới làm tiếp.
- Chức năng, giao diện, độ ổn định do AI làm việc **tự nghiệm thu** và ghi vào `docs/nghiem-thu/R-xxx.md`. Chủ dự án chỉ test thực tế và đối chiếu.
- Không ghi "đã xong" cho mục chưa kiểm; ghi "Chưa kiểm được" kèm lý do.

## Trước khi dừng phiên
Cập nhật mục "Bàn giao" của hồ sơ: đang làm gì, việc tiếp theo, nhánh, file chưa commit, lệnh build / test.

---

# Quy trình v6 — ĐANG ÁP DỤNG CHO MỌI DỰ ÁN (chủ dự án chốt 19/11/2026, R-018)

Mục v6 này THẮNG mọi mục cũ bên dưới, kể cả v5.2 (Claude tự code giao diện) và luật chạy toàn bộ test 10 lần.

## Phân vai
| Việc | Ai làm | Dự phòng | Không được làm |
|---|---|---|---|
| Nhận yêu cầu, viết kế hoạch, mockup, phân công, nghiệm thu, merge | **Claude** | Không | Không làm thay phần của AI khác khi họ còn hạn mức |
| Giao diện theo mockup (task **UI**) | **Codex** | Claude khi Codex hết hạn mức | Viết logic nghiệp vụ |
| Viết và chạy test theo kế hoạch (task **TEST**) | **Codex** | Claude khi Codex hết hạn mức | Thêm ca ngoài kế hoạch |
| Backend và tự nối chức năng vào giao diện (task **BE**) | **Antigravity** | Dừng chờ và báo chủ dự án | Thiết kế, sửa bố cục, sửa test nghiệm thu |
| Test giao diện bước cuối | **Chủ dự án** | Không | Không |

OpenCode không nằm trong phân công v6. Việc công cụ, tài liệu không có giao diện dùng **Loại: KT**.

## File kế hoạch chung: `docs/KE-HOACH-DU-AN.md`
Mỗi dự án có đúng một file (mẫu `templates/KE-HOACH-DU-AN.md`). Claude viết ngay khi nhận yêu cầu, gồm yêu cầu, mockup đã duyệt, danh sách chức năng `CN-xx`, phân công, kế hoạch test, tiến độ và lịch sử thay đổi. Yêu cầu mới hoặc sửa đổi đều cập nhật vào file này rồi làm tiếp, không mở kế hoạch riêng. AI khác chỉ đọc.

## Thứ tự làm mỗi yêu cầu
1. **Claude** cập nhật kế hoạch và mockup. **Chủ dự án duyệt một lần.**
2. **Codex** làm giao diện đúng mockup, đặt tên control và tạo hàm xử lý rỗng cho từng thao tác.
3. **Codex** viết test theo kế hoạch, lúc này test đang đỏ.
4. **Antigravity** làm backend, điền hàm xử lý để nối vào giao diện, làm đến khi test xanh.
5. **Codex** review phần backend một lần và tự nối phần Antigravity chưa nối vào giao diện.
6. **Claude** đối chiếu kế hoạch rồi merge. **Chủ dự án** test giao diện.

## Khai báo trong file task
- `- **Loại:** UI`, `BE`, `TEST` hoặc `KT`
- `- **Chức năng:** CN-01, CN-02` (mã phải có trong `docs/KE-HOACH-DU-AN.md`)
- `- **Test vùng:** `FullyQualifiedName~TenLopTest`` (bộ lọc test của task)

## Chuẩn test
Chi tiết ở `docs/TEST-CHUAN.md`.
- Chỉ test ca đã ghi trong kế hoạch.
- Agent chỉ chạy test của task. Cổng kiểm tra chạy build và **Test vùng**. Toàn bộ test chạy **1 lần khi merge**.
- Chỉ chạy lặp khi có test sập ngẫu nhiên.
- Review tối đa 2 lượt. Lượt 2 chỉ kiểm tra phần đã sửa; chỉ lỗi mất dữ liệu, bảo mật hoặc hỏng chức năng chính mới được trả lại, lỗi nhỏ đưa vào hàng chờ.

---

# Quy trình v5.5 — ĐANG ÁP DỤNG (v5.5 10/11 sau đánh giá R-016: chạy đúng lệnh bước TN trước khi push khung; test toàn bộ 10 lần trên clone sạch cuối mỗi giai đoạn; chủ dự án chốt 02/11/2026, R-012; v5.1 sau đánh giá R-012; v5.2 03/11 R-014: giao diện do Claude; v5.3 04/11 sau đánh giá R-014; v5.4 04/11 sau đánh giá R-015)

Mục v5 này THẮNG mọi mục cũ bên dưới (v3 / v4 chỉ còn để tra cứu).
Hệ thống là gì, mục đích, vai trò, trạng thái task, dữ liệu, chức năng F1–F14, phân loại nguyên nhân lỗi: **`docs/MO-TA-HE-THONG.md`** (đọc trước khi thiết kế / viết task).

## Vai trò
| Ai | Làm | KHÔNG làm |
|---|---|---|
| Chủ dự án | Đưa yêu cầu; có thể giao thẳng cho Codex bằng `plans/R-xxx/YEU-CAU-CODEX.md` | — |
| **Codex** (ChatGPT, CLI) | Viết code, việc khó / sửa `team.ps1` / nhiều file | **Không QC nữa** |
| **OpenCode** (CHỈ DeepSeek) | Viết code, việc vừa / nhỏ, chạy song song với Codex | Không dùng model khác |
| Antigravity | **Gemini 3.8** (`gemini-3.8-flash-high`, chủ dự án 04/11 — không cần Argon 4). **CHỈ làm chức năng lõi, KHÔNG sửa giao diện** (`hub/Pages/**`, `hub/wwwroot/**`) | — |
| Claude | Chẩn đoán khi AI tắc, review, sửa nhỏ ≤ 50 dòng, **chốt + merge**, ghi phiếu. **Tự code toàn bộ giao diện + thao tác Hub** (`hub/Pages/**`, `hub/wwwroot/**`) theo thiết kế đã duyệt (v5.2, chủ dự án 03/11) | Không giao lại cùng một lỗi lần 3 mà chưa tự tìm gốc |

- **v5.2 (R-014):** AI khác (Codex, OpenCode, Antigravity) chỉ làm lõi / chạy ngầm (Core, CLI, `team.ps1`, service, dữ liệu) và KHÔNG được sửa giao diện; Phạm vi task lõi luôn ghi cấm `hub/Pages/**`, `hub/wwwroot/**`. Chủ dự án chỉ duyệt: bí mật & dữ liệu nhạy cảm, thay đổi bảo mật, hành động ra ngoài, quyết định sản phẩm; còn lại Claude tự quyết, có nhật ký.
- **v5.3 (đánh giá R-014):** (1) Hành vi môi trường (PowerShell 5.1, git, CLI AI) ghi vào thiết kế / test nghiệm thu phải THỬ THẬT trước (K1-03 vòng 1 sai vì đoán). (2) Sau `git merge --no-ff` dùng `git pull --no-rebase`; mọi AI chạy ngầm phải có bộ canh treo (OpenCode: K1-02; Codex: K1-04).

- Chia task cho nhiều người cùng lúc, **khác file**; 2 task cùng sửa `team.ps1` hoặc cùng file test ⇒ tuần tự.
- Cùng một lỗi đỏ sau 2 lượt AI ⇒ Claude tự đọc stack trace tìm gốc trước (02/11: H7-06 đỏ 10 lượt chỉ vì bộ test dựng trang sai, tìm ra trong 5 phút).

## Chạy OpenCode (đã kiểm chứng 02/11, bản 1.19.5)
- Cài: `npm install -g opencode-ai@1.19.5`. Khóa DeepSeek ở `%USERPROFILE%\.config\opencode\opencode.jsonc` (mẫu: `templates/opencode-config.jsonc`). Không tạo `opencode.json` trong repo.
- Quyền hẹp cho mỗi lần chạy: `$env:OPENCODE_CONFIG = <bản sao templates/opencode-quyen-han.json>` (chỉ sửa file + `git`/`dotnet`; cấm webfetch, websearch, đọc ngoài thư mục). **KHÔNG dùng `--auto`** (bị chặn, và nguy hiểm).
- Lệnh: `opencode run "Lam dung theo file dinh kem." -f <prompt.md> --dir <worktree> --format json --title <Mã> < NUL`. Lời nhắn PHẢI đứng trước `-f` (`-f` là mảng, nuốt mọi thứ phía sau).
- Kết quả: dòng `type=text` cuối trong JSON. Bị từ chối quyền ⇒ OpenCode dừng luôn (không báo lỗi) ⇒ đọc sự kiện `tool_use` có `status=error`.

## Chạy Codex CLI (đã kiểm chứng 02/11, bản 0.166.0)
- Cài: `npm install -g @openai/codex@0.166.0`; dùng đăng nhập ChatGPT sẵn có (`codex login status`).
- **Luôn ghi đè theo lần gọi, KHÔNG sửa `~/.codex/config.toml`:** `-c openai_base_url="https://chatgpt.com/backend-api/codex"` (config máy công ty trỏ cầu nối 127.0.0.1:17841; cầu nối tắt ⇒ Codex treo vô hạn) và `-c windows.sandbox="unelevated"` (sandbox mặc định cần UAC ⇒ lỗi 1223, không chạy được lệnh nào).
- Lệnh: `codex exec --cd <worktree> --skip-git-repo-check --sandbox workspace-write -c windows.sandbox="unelevated" -c notify=[] -c openai_base_url="…" - < prompt.md`.
- Sandbox unelevated **không ghi được metadata git** của worktree ⇒ người điều phối tự `git fetch` + `git merge origin/main` TRƯỚC khi giao, và tự commit + push SAU khi Codex xong. Test có fixture git / ghi file có thể đỏ giả trong sandbox ⇒ chạy lại test ngoài sandbox trước khi kết luận.
- Sau mỗi lần Codex build: `dotnet build-server shutdown`. MSBuild giữ tiến trình build ngầm mang quyền hạn chế của sandbox ⇒ lần build sau báo "Access to the path … is denied". Build tay dùng `-nodeReuse:false`.

## Worktree, cổng kiểm tra, merge
- Thư mục: `<workDir>\<a|b>-<mã viết thường>` (vd. `a-h7-06`), nếu không `team.ps1 verify/qc` báo "Chưa có thư mục làm việc". Tạo: `git worktree add <thư mục> -B <nhánh> origin/<nhánh>`; tên git riêng bằng `git config --worktree user.name`.
- Không chạy nhiều `dotnet build` / `verify` song song trên máy (khóa file `obj`).
- Cổng KT báo "sửa test nghiệm thu" khi quản lý đã CHO PHÉP sửa phần dựng môi trường ⇒ ghi rõ trong "### Vòng N — ĐẠT" (file, dòng, vì sao) rồi `team.ps1 merge`.
- `merge` xung đột (thường `hub.css` khi 2 task cùng thêm style cuối file) ⇒ giữ cả hai khối, build + toàn bộ test + clone sạch, rồi mới push.

## Đổi hợp đồng và viết task (v5.1, sau R-012)
- **Đổi hợp đồng** (route, status code, mã lỗi, giới hạn, định dạng file trạng thái) ⇒ trong CÙNG commit: `git grep -n "<chuỗi / giá trị cũ>" -- "*Tests.cs"` và sửa mọi test còn đòi hợp đồng cũ. R-012: bỏ bước này ⇒ 2 đợt Codex dừng hàng loạt (8 nhánh).
- Task có trang / lệnh mới thay chỗ cái cũ ⇒ ghi rõ "giữ route / tab / lệnh cũ nào" (R-012 H8-12 mất tab Nhân viên).
- Logic đã có trong C# (CLI `AITeam.exe`) ⇒ task ghi "`team.ps1` chỉ gọi CLI, không viết lại bằng PowerShell" (R-012 V9-15 viết hai lần).

---

# Quy trình v3 — chốt từ đầu, agent chỉ code, Claude review (cũ, tra cứu)

Áp dụng từ 21/10/2026 (sau đánh giá R-001). `CLAUDE.md` chỉ để tra cứu chi tiết.

## Vai trò (cố định, không đổi giữa chừng)
| Ai | Làm | KHÔNG làm |
|---|---|---|
| **Claude** | Phân tích → thiết kế → **chốt task đầy đủ một lần** (khung code, test nghiệm thu, bố cục, file cần đọc, ngân sách, thời gian) → giao → review → tự sửa lỗi nhỏ → merge → chụp ảnh / chạy app → báo cáo | Không giao task mơ hồ để agent tự nghĩ |
| **Agent (Minh A, Lan B)** | **Chỉ viết code** trong file được giao cho test nghiệm thu pass; commit sớm; báo cáo ≤ 15 dòng | Không tự thiết kế, không lục tài liệu, không chụp ảnh, không chạy app, không làm thêm ngoài task |

## Các bước (mỗi yêu cầu của chủ dự án)
1. `team.ps1 new-request -Title "…"` → phiếu `requests/R-xxx`, ghi giờ nhận.
2. **Chốt task một lần** (`templates/task.md`), đủ các mục:
   - **Tóm tắt** cho chủ dự án;
   - **Đọc** (chỉ những file này);
   - **Ngân sách** dòng code; **Thời gian tối đa** (mặc định 25–30 phút, quá thì agy tự dừng);
   - khung code + **test nghiệm thu** commit trước lên nhánh — **thứ tự: file task lên `main` trước, rồi mới tạo nhánh từ `origin/main`** (ngược lại sẽ xung đột file task khi merge; `merge` tự xử lý nhưng tránh được thì hơn);
   - **Bố cục giao diện** cụ thể nếu có UI (chạy `tools/UiSnapshot` trước, liệt kê lỗi hiện có);
   - việc đơn giản ghi `Model: gemini-3.8-flash-medium`.
   - Việc ≤ ~100 dòng: giao thẳng Codex (`assign -Dev codex`), Claude chỉ theo dõi + nghiệm thu.
3. `team.ps1 assign -Project X -Task T-xxx` (nền). Cổng kiểm tra tự chạy: commit, BOM, build 0 warning, test (chặn treo 3 phút), phạm vi; vượt ngân sách chỉ cảnh báo.
4. `team.ps1 review -Project X -Task T-xxx` → đọc gói review. **Claude sửa code (dù 1 dòng) ⇒ chạy build + TOÀN BỘ test trước khi commit; test và commit là 2 lệnh riêng — đọc kết quả test rồi mới commit** (IMP-001, IMP-005; Hub đang chạy khóa `hub\bin` ⇒ tạm dừng Hub, test, bật lại). Chụp ảnh bằng `tools/UiSnapshot` nếu có UI.
   - Lỗi nhỏ: **giao Codex sửa** (`-Dev codex -Resume -Feedback`), Claude không tự sửa.
   - Còn sót nhưng phần chính đạt: merge, tách **task nhỏ mới**.
   - Chỉ trả agent khi phải làm lại nhiều (`assign -Resume -Feedback`).
   - Lỗi ghi `- [AG|TK|CK] (loại) …`.
5. Ghi "### Vòng N — ĐẠT" + "## Kết quả" (cho chủ dự án) → (việc cần chủ dự án quyết: `team.ps1 approval-request -Kind merge|decision|improvement …` ⇒ chủ dự án bấm trên Hub trang Cần duyệt; `merge` tự chặn nếu chờ / từ chối / nhánh đổi sau khi duyệt) → `team.ps1 merge -Project X -Task T-xxx`: merge, bảng ✅, clone sạch, dọn worktree, làm mới `ban-chay-thu\`.
6. Dừng task: `team.ps1 stop -Task T-xxx` (dừng cả lệnh assign, không bị tự giao lại).
6b. **Sau MỖI task (ngay khi merge):** điền mục "## Đánh giá quy trình" trong file task — 7 giai đoạn (tiếp nhận & quản lý · ý tưởng · plan · giao việc · code · review/QC · đánh giá & bàn giao), điểm 1–5, thời gian, vấn đề, nguyên nhân (TK/AG/CK/NV/HT), đề xuất.
6c. **Cứ 3 task merge:** tạo `improvements/IMP-xxx-*.md` (mẫu `templates/improvement.md`): điểm TB từng giai đoạn so chu kỳ trước, vấn đề lặp lại, tối đa 3 giải pháp kèm chỉ số đo. Nhỏ ⇒ áp dụng ngay; lớn (quy trình / kiến trúc) ⇒ chờ chủ dự án duyệt. Chu kỳ sau điền mục "Kết quả" (có tác dụng không ⇒ giữ / bỏ).
7. Xong yêu cầu: `team.ps1 request-report -Request R-xxx` + `staff-report` → đánh giá trong phiếu → 1 dòng `docs/HIEU-SUAT-LOG.md` → tối đa 2 cải tiến, sửa ngay vào công cụ / mẫu → tăng phiên bản quy trình.
8. Báo chủ dự án **ngắn, gạch đầu dòng**: sửa gì · làm được gì · kiểm chứng · cần cải tiến · cách test (`CHAY-THU.cmd`). Cuối phiên cập nhật `BAN-GIAO.md`.

## Quy trình v4 — ĐANG THỬ (R-006, chủ dự án chọn 25/10): mỗi AI 1 việc nhỏ, tiết kiệm token Claude
| # | Bước | Ai | Lệnh / đầu ra |
|---|---|---|---|
| 1 | Nhận yêu cầu + ý tưởng | Claude | `plans/R-xxx/brief.md` ≤ 20 dòng: mục tiêu, phạm vi, ràng buộc, tiêu chí xong, tiền tố mã task |
| 2 | Research + kế hoạch | Codex (ChatGPT), CHỈ ĐỌC | `.\team.ps1 plan -Request R-xxx -Name V6` ⇒ `plans/R-xxx/plan.md` |
| 3 | Duyệt kế hoạch | Claude | đọc 1 trang, sửa trực tiếp plan.md (không viết lại) |
| 4 | Chia việc | Codex | `.\team.ps1 prep -Request R-xxx -Task V6-01` ⇒ file task + khung + test nghiệm thu, build 0 lỗi, tự giao |
| 5 | Code | Antigravity (Minh / Lan) | như cũ; cổng KT tự động (0 token AI) |
| 6 | QC | Codex | `Review AI: có` trong mọi task do `prep` tạo ⇒ CẦN SỬA tự giao lại |
| 7 | Kiểm cuối | Claude | `.\team.ps1 review …` (gói gọn) + kiểm test nghiệm thu có thật sự kiểm hành vi + bấm thử nếu có UI ⇒ `merge` |
- **Chia đều Minh / Lan** (chủ dự án 25/10): cùng 1 tài khoản Antigravity, đều code chính, không chia vùng. `prep` / `assign` tự giao người đang ít task 🟡 hơn; Agent trong kế hoạch chỉ là gợi ý.
- Codex nghỉ / lỗi ở bước 2 hoặc 4 ⇒ bước đó Claude làm (v3). Bước 6 Codex nghỉ ⇒ BLOCKED ⇒ Claude review (Antigravity không tự duyệt code của mình).
- Thử trên 1 yêu cầu nhỏ, đo: phút + token Claude / Codex / Antigravity, vòng review, lỗi lọt tới bước 7 — rồi mới áp dụng cho mọi việc.

## Tiết kiệm token / thời gian — đã cài vào công cụ
- Agent: giới hạn thời gian theo task; chỉ đọc file liệt kê; không ảnh / không chạy app; báo cáo ≤ 15 dòng; commit sớm; test có `--blame-hang-timeout`.
- Claude sửa `team.ps1` ⇒ chạy `tools\test-verify.ps1` (test hồi quy cổng kiểm tra, IMP-001) trước khi commit. **Không để `team.ps1` sửa dở khi giao việc** — `assign` chạy đúng file trên đĩa (R-002: bảng việc ghi nhầm "AI review PASS").
- **Codex viết code** (R-004): `assign -Dev codex` (việc NHỎ — hạn mức Codex nhỏ); agy hết hạn mức ⇒ tự chuyển Codex (`-Dev agy` để tắt). Codex không ghi được .git ⇒ team.ps1 commit + push thay; task do Codex code ⇒ reviewer AI không có ⇒ Claude review. Mỗi lệnh assign tối đa 2 lượt agent.
- **Thêm tham số / nhánh mới cho `assign`** ⇒ chạy thử cả lệnh với 1 task nhỏ trước khi dùng thật; `tools\test-verify.ps1` có kiểm tra tĩnh biến cục bộ đè tham số (R-004: `$dev` đè `-Dev`).
- **Review AI tự động** (R-002): sau cổng KT, `assign` gọi `aiteam review --auto` cho task `Độ khó: L` hoặc có `- **Review AI:** có`; reviewer luôn khác agy; CẦN SỬA ⇒ tự giao lại 1 lần; BLOCKED ⇒ Claude review. Kết quả: `<workDir>\logs\<Task>.review-n.json`, Hub tab Báo cáo & review. Tắt: `-NoReview`.
- Claude: đọc trang này thay vì sổ tay 167 dòng; `review` / `merge` thay chuỗi lệnh tay; tự sửa nhỏ thay vòng agent 20–30 phút; số đo tự ghi (`metrics/runs`).

## Mục tiêu đo ở R-002 (so với R-001)
| Chỉ số | R-001 | Mục tiêu R-002 |
|---|---|---|
| Phút agent / task | 124 (gồm treo) | ≤ 30 |
| Token / task | ~2,4 triệu | ≤ 800 nghìn |
| Đạt vòng 1 | 1/3 | ≥ 2/3 |
| Thời gian treo | ~120 phút | 0 |
