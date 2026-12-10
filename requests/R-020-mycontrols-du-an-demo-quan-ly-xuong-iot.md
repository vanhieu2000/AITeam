# R-020 · MyControls du an demo Quan ly xuong IoT dung du moi control

- **Nhận lúc:** 22:32 20/11/2026 · máy HIEUDV
- **Trạng thái:** ✅ Xong, chờ chủ dự án test
- **Lời chủ dự án:**
  > sửa phần mềm demo gồm tất cả các control để tôi mở desgin lên thiết kế thử . làm 1 dự án demo nhửo có dashboard . có quản lí CRUD, báo cáo , xem log, ... gồm tất cả các control sử dụng . vẽ ra nhiều form cũng được . giao cho AI khác làm demo rồi báo tôi. tôi sẽ mửo design lên cài đặt thử tets thử ,...

## 1. Phân tích (Claude)
- Mục tiêu hiểu được: dự án demo riêng MyControls.SampleApp (Quản lý xưởng IoT), 15 form phủ đủ 106 control + 4 component, mở được trên VS Designer.
- Dự án / phần bị ảnh hưởng: MyControls (dự án mới MyControls.SampleApp, tests/SampleApp)
- Quyết định đã tự chọn (không hỏi): dự án riêng thay vì sửa Demo cũ; khung MyAppShell; JSON trong LOCALAPPDATA; .Designer.cs bắt buộc đúng kiểu VS sinh.
- Điều cần chủ dự án quyết (nếu có):
- Thiết kế: `docs/design/R-020-thiet-ke.md`

## 2. Chia việc
| Task | Dự án | Ai | Ngân sách | Model | Vì sao giao / tự làm |
|---|---|---|---|---|---|
| U-137, U-138 | MyControls | Codex | ~1500 mỗi task | mặc định | UI theo v6 |
| U-139 | MyControls | Codex | ~600 | mặc định | TEST theo v6 |
| U-140 | MyControls | Antigravity | ~1200 | mặc định | BE và nối |
| U-141 | MyControls | Codex | ~400 | mặc định | Review, nối, kiểm Designer |

Mỗi file task phải có dòng `- **Yêu cầu:** R-020` để `team.ps1 request-report` gom số liệu.

## 3. Nhật ký (ghi ngay khi xảy ra, giờ:phút)
| Giờ | Sự kiện | Ghi chú |
|---|---|---|
| 22:32 | Nhận yêu cầu | |
| 22:50 | Xong thiết kế, kế hoạch dự án, 5 task | main 51c80ab |
| 22:52 | Giao U-137 cho Codex | |
| 23:18 | U-137 merge (sửa test ngày DateRangeTests trùng hôm nay) | lỗi TK: thiết kế ghi 14 trang |
| 23:40 | U-138 merge | |
| 23:50 | U-139 ĐẠT, Claude thêm MyFlowPanel (8 dòng) | lỗi TK: thiết kế mơ hồ |
| 00:44 | U-140 merge, 31/31 | lỗi CK: phạm vi báo nhầm do nhánh mang commit U-139 |
| 01:03 | U-141 merge, Claude sửa 3 dòng Designer | |
| 01:05 | Build Release/Debug 0 warning, báo chủ dự án | main 342d429 |

Sự kiện cần ghi:
- xong phân tích / thiết kế;
- giao task;
- agent xong (phút, cổng kiểm tra);
- review vòng N (ĐẠT / CẦN SỬA, lỗi + nguyên nhân gốc **TK** / **AG** / **CK**);
- Claude tự sửa (bao nhiêu dòng, mấy phút, vì sao);
- merge;
- báo chủ dự án.

| 23:34 20/11/2026 | Cờ tự động MyControls/U-138 lượt 1 | TO |
| 00:55 21/11/2026 | Cờ tự động MyControls/U-141 lượt 1 | TO |
## 4. Đánh giá sau khi xong (Claude)
Dán kết quả `.\team.ps1 request-report -Request R-020`, rồi điền:

| Chỉ số | Giá trị |
|---|---|
| Tổng thời gian (nhận → báo xong) | |
| Thời gian Claude (phân tích + thiết kế + review + tự sửa) | |
| Thời gian agent (cộng mọi lượt) | |
| Thời gian chờ không ai làm (vd. chờ hạn mức, chờ chủ dự án) | |
| Số lượt agent / số vòng review | |
| Dòng code / ngân sách | |
| Claude tự sửa: số lần / tổng dòng | |
| Lỗi theo nguyên nhân: TK / AG / CK | |

**Đánh giá nhân viên** (chi tiết ghi thêm vào `staff/<mã>-<tên>.md`):

| Nhân viên | Task | Lượt · phút | Vòng | Dòng / ngân sách | Làm tốt | Lỗi AG | Hướng cải thiện |
|---|---|---|---|---|---|---|---|

**Team đang bất ổn ở đâu** (mỗi mục ghi bằng chứng từ nhật ký):
- Kỹ thuật (công cụ, build, cổng kiểm tra, môi trường, model):
- Quy trình (thiết kế, chia task, giao việc, review, phối hợp 2 máy):
- Quản lý (Claude: lỗi TK, quyết định sai, chậm review):
- **Tốn thời gian nhất ở đâu:**
- **Cái gì làm tốt (giữ lại):**
- **Cải tiến quy trình áp dụng cho yêu cầu sau** (tối đa 2, cụ thể, sửa file nào):
  1.
- Đã ghi vào `docs/HIEU-SUAT-LOG.md`: có / chưa
