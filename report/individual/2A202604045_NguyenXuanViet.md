# Báo cáo Day 13 — Nguyễn Xuân Việt, 2A202604045

> **Cách dùng mẫu này:** đổi tên file thành `<MSSV>_<HoTen>.md` (họ tên không dấu, viết liền), ví dụ `2A202600123_NguyenVanAn.md`. Đổi tên, đừng chép thành file thứ hai.
>
> Xoá mọi dấu TODO và dòng gợi ý (dòng bắt đầu bằng `>`). Mỗi con số lấy từ **bảng A** hoặc **phiếu tự kiểm** trong `submission/`, kèm đơn vị (m, °). Ảnh để trong `report/individual/images/` (nộp LMS trong file zip, không commit); trong báo cáo chỉ ghi **tên file ảnh**. Báo cáo này nằm trên repo public: không chép biển số, chữ trên biển hiệu hay biển chỉ đường, tên đường, địa danh; nhắc tới bạn khác thì ghi MSSV, không ghi họ tên. Cả báo cáo ~2 trang.

## 1. Kết luận trước
Mã số 2A202604045; task `D13-2A202604045`; 10 frame: s01f00, s01f25, s02f16, s02f41, s03f07, s03f25, s04f21, s04f53, s05f24, s05f45. Windows 11, Chrome, CVAT 2.81.0 (chạy local bằng Docker). Bạn ngồi cạnh: TODO(học viên): MSSV.

Tổng 98 cuboid; frame ít nhất là s04f53 (5 cuboid), vì TODO(học viên): lý do. `selfcheck` còn cờ 14/98 cuboid. TODO(học viên): phần tin nhất và phần yếu nhất (hướng, đáy, kích thước, class, vật xa).

Cách dùng CVAT:
- Góc nhìn: kéo chuột trái để xoay (xoay tới khi nhìn thẳng xuống để có góc từ trên), kéo chuột phải để dời, lăn con lăn để thu phóng; nháy đúp chỗ trống để về góc mặc định.
- Cuboid: chọn label → **Shape** → nháy đúp để đặt; chỉnh tâm, dài, rộng, yaw ở Top; chỉnh đáy và chiều cao ở Side, Front (không xoay ở hai khung này).
- Hướng: bật **Appearance → Cuboid orientation** (vạch đỏ là +X); xem cuboid trên ảnh camera bằng `python scripts/lab.py preview`.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: `t1-<frame>-3d`, `t1-<frame>-top` (ảnh nhìn từ trên xuống, có đánh dấu phía trước, +x, +y).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f00 | TODO(học viên) | | | | | |
| s01f25 | TODO(học viên) | | | | | |

TODO(học viên): 3 điều **chỉ camera** cho biết và 3 điều **chỉ LiDAR** cho biết, lấy từ chính hai frame trên.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f16 | TODO(học viên) | |
| s02f41 | TODO(học viên) | |
| s03f07 | TODO(học viên) | |
| s03f25 | TODO(học viên) | |
| s04f21 | TODO(học viên) | |
| s04f53 | TODO(học viên) | |
| s05f24 | TODO(học viên) | |
| s05f45 | TODO(học viên) | |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | TODO(học viên) | | | | | |
| (b) xe buýt hoặc xe tải | TODO(học viên) | | | | | |
| (c) người đi bộ hoặc xe hai bánh | TODO(học viên) | | | | | |

TODO(học viên): vòng hiệu chuẩn: cuboid của bạn lệch so với các bạn ở điểm nào, cả lớp chốt cách hiểu guideline nào? Và các vật bạn **bỏ qua vì không đủ cơ sở** (frame, vị trí, mô tả, loại nghi vấn như UNCERTAIN_CLASS / LOW_VISIBILITY), hoặc ghi "không có".

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Frame mượn thì ghi rõ nguồn: task chung, hoặc MSSV của bạn cho mượn.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | TODO(học viên): frame, ảnh, nguồn | Giả thuyết: vật ở gần chặn tia laser nên vùng phía sau không có điểm. | TODO(học viên) | Vật bị che một phần: bật occluded, cuboid vẫn bao trọn phần suy luận được. |
| 2. Thưa ở xa | TODO(học viên): frame, ảnh, nguồn | Giả thuyết: góc giữa các tia không đổi nên càng xa, khoảng cách giữa các điểm càng lớn. | TODO(học viên) | Thấy khoảng 15–20% thể tích cuboid thì vẽ; ít hơn chỉ vẽ khi đủ cơ sở, không thì bỏ qua và ghi lại (LOW_VISIBILITY). |
| 3. Phản xạ thấp / ít điểm bất thường | TODO(học viên): frame, ảnh, nguồn | Giả thuyết: bề mặt tối, bóng hoặc kính phản xạ ít tia trở về cảm biến. | TODO(học viên) | Dựa thêm vào camera và bảng 4.3; không đủ cơ sở thì ghi nghi vấn LOW_VISIBILITY. |
| 4. Điểm lạ | TODO(học viên): frame, ảnh, nguồn | Giả thuyết: phản xạ qua bề mặt bóng hoặc nhiễu (bụi, nước) tạo điểm không ứng với vật thật. | TODO(học viên) | Không gán điểm lạ thành vật. |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-<MÃ SỐ>-bangA.csv`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s01f00, 1, Car | −1,010 m | 1,476 m | −1,748 m | 3,32 m | 3,47 m | 270,4° | Chạm đường (lệch 0,05 m so với −1,7 m) |
| s01f25, 6, Car | −1,372 m | 1,546 m | −2,145 m | 23,68 m | 23,72 m | 66,9° | Thấp hơn −1,7 m là 0,45 m; `ground_gap_m` chỉ 0,02 m nên có thể mặt đường tại chỗ thấp hơn |
| s05f45, 8, Truck | 0,761 m | 3,660 m | −1,069 m | 34,50 m | 34,51 m | 12,6° | Cao hơn −1,7 m là 0,63 m; `ground_gap_m` là 0,24 m nên có thể đường tại chỗ cao hơn, phần còn lại cần xem ở Side |

(a) Gần nhất: s01f00, 1, Car: `dist_m` = 3,32 m, r = 3,47 m. Xa nhất: s05f45, 10, Car: `dist_m` = 40,75 m, r = 40,76 m. r lớn hơn vì tính cả z.

(b) So với bảng 4.3:
- Pedestrian (s04f21, 9): l = 0,572 m, w = 0,187 m, h = 1,807 m. l và h trong khoảng người lớn (0,4–0,9 m; 1,50–1,95 m); w dưới khoảng 0,5–0,9 m. TODO(học viên): vì sao.
- Car (s01f00, 3): l = 5,551 m, w = 2,332 m, h = 1,611 m. So với dòng SUV/minivan (4,4–5,3; 1,80–2,10; 1,65–2,10 m): l, w lớn hơn, h thấp hơn. TODO(học viên): vì sao.

(c) Hai xe ở phía trước (y âm): s02f16, 7 có `yaw_deg` = 270,5° (gần 270°, hướng cùng chiều); s02f16, 6 có `yaw_deg` = 89,6° (gần 90°, hướng ngược chiều).

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| s01f00, 1, Car | 3,32 m | 3080 |
| s01f00, 3, Car | 13,17 m | 709 |
| s01f00, 5, Car | 22,38 m | 299 |
| s05f45, 11, Car | 36,62 m | 122 |

Quy luật trên bốn cuboid này: từ 13,17 m lên 36,62 m (xa gấp khoảng 2,8 lần), số điểm còn khoảng 1/6 (709 → 122). Xu hướng giảm giống đường cong ở slide; ở 30–40 m cuboid của tôi có 122 điểm so với 72 điểm trên slide (chỉ là một xe, không phải trung bình).


## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
(a) Nhãn 3D đo bằng mét vì model cần học kích thước và vị trí thật của vật: số đo này không co lại khi vật ở xa, còn kích thước pixel đổi theo khoảng cách và camera. Vật thưa điểm cần quy tắc riêng vì nếu mỗi người tự đoán một kiểu thì model học từ nhãn không nhất quán, dễ báo vật không có thật hoặc bỏ sót vật ở xa.
