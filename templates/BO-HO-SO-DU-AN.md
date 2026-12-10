# Bộ hồ sơ bắt buộc của mỗi dự án

Chủ dự án chốt 04/12/2026: **tạo dự án mới (hoặc nhận một dự án chưa có đủ) thì tạo ngay bộ này**, nằm trong thư mục dự án trên máy (local) và đưa vào git. Một AI bất kỳ (Claude, Codex, Antigravity, AI khác) mở thư mục dự án đọc là làm việc được.

## Danh sách file
| File trong dự án | Mẫu (`templates/`) | Tạo khi | Ai tạo / cập nhật | Dùng để |
|---|---|---|---|---|
| `AGENTS.md` | `AGENTS.md` | Tạo dự án | `add-project`, Claude | Cửa vào của mọi AI: đọc gì, quy định, lệnh |
| `CLAUDE.md` | `CLAUDE-du-an.md` | Tạo dự án | AI quản lý | Dẫn Claude Code tới `AGENTS.md` |
| `docs/KE-HOACH-DU-AN.md` | `KE-HOACH-DU-AN.md` | Tạo dự án, mỗi yêu cầu | Claude | Kế hoạch tổng: yêu cầu, mockup, `CN-xx`, phân công, test, tiến độ |
| `requests/README.md` | `requests-README.md` | Tạo dự án, mỗi yêu cầu | AI quản lý | Mục lục yêu cầu và trạng thái |
| `requests/R-xxx-<tên>.md` | `HO-SO-YEU-CAU.md` | Nhận yêu cầu | AI quản lý, người làm | Hồ sơ yêu cầu: quy định, bảng việc, bàn giao |
| `tasks/README.md` | `board.md` | Tạo dự án | `add-project`, AI quản lý | Bảng việc |
| `tasks/U-xxx-<tên>.md` | `task.md` | Lập kế hoạch yêu cầu | AI quản lý, người làm | Một việc: đọc gì, sửa gì, tiêu chí, báo cáo |
| `docs/test/R-xxx-ke-hoach-test.md` | `KE-HOACH-TEST.md` | Lập kế hoạch yêu cầu | AI quản lý / TEST | Ca test, file test, cách chạy, kết quả |
| `docs/nghiem-thu/R-xxx.md` | `NGHIEM-THU.md` | Lập kế hoạch yêu cầu | Người nghiệm thu | Kết quả kiểm từng mục, bằng chứng, phần chủ dự án test |
| `docs/design/` | (theo yêu cầu) | Khi có thiết kế | Claude | Thiết kế, mockup |
| `.gitignore`, `.editorconfig` | `gitignore.txt`, `editorconfig.txt` | Tạo dự án | `add-project` | Chặn bí mật, định dạng file |

## Cách tạo
1. `team.ps1 add-project …` tự tạo: `AGENTS.md`, `docs/KE-HOACH-DU-AN.md`, `tasks/README.md`, `.gitignore`, `.editorconfig`.
2. **Ngay sau đó AI quản lý tự chép** `CLAUDE.md` và `requests/README.md` từ mẫu, tạo thư mục `docs/test/`, `docs/nghiem-thu/`, `docs/design/` khi có file đầu tiên.
3. Dự án làm không qua `team.ps1`: chép tay toàn bộ theo bảng trên, thay các chỗ `{{…}}`.
4. Dự án cũ thiếu file: bổ sung khi nhận yêu cầu tiếp theo; không ghi đè file đã có.

## Trình tự cho mỗi yêu cầu (đủ file rồi mới sửa code)
Hồ sơ `requests/R-xxx` → mã `CN` trong kế hoạch tổng → file task `tasks/U-xxx` → kế hoạch test → bảng nghiệm thu → chủ dự án duyệt → làm → cập nhật trạng thái và bằng chứng → bàn giao.

## Kiểm tra trước khi báo đã lập kế hoạch xong
- [ ] Các file trên có thật trong thư mục dự án trên máy (không chỉ ở nhánh hay worktree khác). Nếu mới nằm ở nhánh làm việc thì ghi rõ nhánh, thư mục và báo chủ dự án.
- [ ] Mỗi ý của chủ dự án có mã công việc; mỗi công việc có file task; mỗi task có ca test và dòng nghiệm thu.
- [ ] Đường dẫn trỏ giữa các file mở được.
- [ ] Mục "Bàn giao" ghi đúng hiện trạng, gồm file chưa commit.
- [ ] Không có mật khẩu, khóa API, chuỗi kết nối trong bất kỳ file nào.
