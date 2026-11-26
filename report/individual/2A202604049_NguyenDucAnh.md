# Báo cáo Day 13 — Nguyen Duc Anh, 2A202604049

## 1. Kết luận trước

- Mã số: `2A202604049`; task: `D13-2A202604049`.
- 10 frame: `s01f17`, `s01f36`, `s02f06`, `s02f35`, `s03f06`, `s03f46`, `s04f06`, `s04f52`, `s05f07`, `s05f44`.
- Môi trường: Windows, Chrome; CVAT server `2.81.0` (SDK báo `2.83.0`). Username CVAT hiển thị rút gọn là `nguyenanh1…`.
- MSSV bạn ngồi cạnh: không có trong thông tin lưu tại workspace.

Bảng A hiện có 56 cuboid Shape; CVAT còn báo 1 cuboid Track Bus ở `s04f52` bị bỏ qua khi xuất bảng. Hai frame ít cuboid nhất là `s04f06` và `s04f52`, mỗi frame có 4. Phiếu tự kiểm gắn cờ 23/56 cuboid. Từ số đo hiện có, tôi tin hơn vào tâm và đáy của một số xe gần có `ground_gap_m` nhỏ; phần yếu nhất hiện là chiều rộng và vật xa vì nhiều hộp bị cảnh báo.

Trong CVAT, tôi dùng kéo để xoay/dời góc nhìn và lăn chuột để phóng to. Tôi vẽ từng vật bằng **Shape** và nháy đúp để đặt hộp; sau đó chỉnh tâm, dài/rộng ở Top và đáy/chiều cao ở Side, Front. Bật **Cuboid orientation** để xem hướng; `preview` giúp đối chiếu hộp với ảnh camera.

## 2. Đọc frame (Bước 2)

Ảnh đọc kỹ: `t1-s01f17-3d.png`, `t1-s01f17-top.png`, `t1-s01f36-3d.png`, `t1-s01f36-top.png`.

| Frame | Trục trong ảnh từ trên xuống | Mặt đường | Vật xa nhất đọc được | Loại vật và vật ngoài cam01 | Cụm chưa đọc được |
|---|---|---|---|---|---|
| `s01f17` | Phía trước (−y) ở mép trên; +x sang trái, +y xuống dưới | Tương đối phẳng; mặt đường quanh z ≈ −1.7 m | Khoảng 48 m (cuboid xa nhất có `dist_m` 47.52 m) | Xe con và xe buýt; camera bên/rear cho thấy thêm xe ngoài hướng cam01 | Các điểm rất thưa xa và vật nhỏ sát lề |
| `s01f36` | Phía trước (−y) ở mép trên; +x sang trái, +y xuống dưới | Tương đối phẳng; mặt đường quanh z ≈ −1.7 m | Khoảng 45 m | Xe trên đường; camera bên cho thấy thêm xe hai bánh/người ở lề | Vật xa bị che bởi cây và các xe phía trước |

Ảnh camera cho biết màu, loại xe và chi tiết như đèn hoặc biển báo. LiDAR cho khoảng cách, kích thước theo mét và hình dạng không gian. Cam01 chỉ nhìn phía trước; cần xem các camera bên và phía sau để nhận ra vật ở hai bên/sau xe.

| Frame lướt | Hướng phía trước trong ảnh trên xuống | Điều lạ hoặc cần lưu ý |
|---|---|---|
| `s02f06` | Mép trên; +x trái, +y dưới | Bus, xe con và người/xe hai bánh ở giao lộ |
| `s02f35` | Mép trên; +x trái, +y dưới | Có cụm điểm thấp bất thường; mô tả ở §4 |
| `s03f06` | Mép trên; +x trái, +y dưới | Nhiều xe gần, có che khuất lẫn nhau |
| `s03f46` | Mép trên; +x trái, +y dưới | Vật xa thưa điểm |
| `s04f06` | Mép trên; +x trái, +y dưới | Xe gần và xe ở xa |
| `s04f52` | Mép trên; +x trái, +y dưới | Xe tải/xe con ở nhiều khoảng cách |
| `s05f07`, `s05f44` | Mép trên; +x trái, +y dưới | Mật độ điểm giảm ở xe xa |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh CVAT: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Hướng | Đáy | Kích thước và đối chiếu |
|---|---|---|---|---|---|
| Xe con gần | `s03f06`, #2 | Car | `yaw_deg` 269.8°, phù hợp hướng cùng chiều theo quy ước; cần đối chiếu ảnh CVAT | `z_bottom` −1.741 m; `ground_gap_m` 0.04 m | 4.389 × 1.920 × 1.546 m. Dài và cao trong khoảng sedan; rộng nhỉnh hơn khoảng sedan 0.02 m, hợp lý nếu là xe thân rộng hơn. |
| Xe buýt | `s02f06`, #1 | Bus | `yaw_deg` 84.9°; cần xác nhận đầu xe trên ảnh camera | `z_bottom` −1.992 m; `ground_gap_m` 0.08 m | 11.439 × 3.494 × 3.388 m. Dài/cao trong khoảng xe buýt thường; rộng lớn hơn mức 2.5–2.6 m ở Bảng 4.3, cần kiểm tra lại. |
| Xe hai bánh có người | `s02f06`, #5 | Cyclist | `yaw_deg` 272.1°; cần đối chiếu hướng với ảnh | `z_bottom` −1.683 m; `ground_gap_m` 0.08 m | 1.920 × 0.806 × 1.621 m; nằm trong khoảng tham chiếu xe máy có người. |

Vòng hiệu chuẩn và các vật bỏ qua do thiếu cơ sở: không có ghi chép trong workspace để xác nhận; không suy đoán MSSV bạn khác hoặc vật đã bỏ qua.

## 4. Bốn hiện tượng chất lượng (Bước 4)

Nguyên nhân dưới đây là giả thuyết. Các frame mượn đều thuộc task chung `D13-HC485087`.

| Hiện tượng | Frame / ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán |
|---|---|---|---|---|
| Bóng che | `s02f00`; `t4-1-bong-che.png`; task chung | Xe buýt bên trái chắn tia LiDAR | Sau xe buýt gần như không có điểm, trong khi hai bên vẫn có điểm | Không coi vùng khuất là đường trống; bật `occluded` và chỉ bao phần vật có thể suy luận. |
| Thưa ở xa | `s04f02`; `t4-2-thua-o-xa.png`; task chung | Khoảng cách và mật độ tia làm phản hồi thưa hơn | Xe còn nhận ra trên camera nhưng point cloud chỉ còn cụm điểm nhỏ, rời rạc | Vẽ khi thấy khoảng 15–20% thể tích hoặc ảnh đủ rõ; nếu không đủ cơ sở, bỏ qua và ghi `LOW_VISIBILITY`. |
| Phản xạ thấp / ít điểm | `s04f02`; `t4-3-phan-xa-thap.png`; task chung | Sơn tối hoặc kính có thể phản xạ yếu; góc quét/che khuất cũng có thể góp phần | Xe tối thấy ở cam07; số điểm trên xe thưa hơn vùng xe dễ thấy xung quanh | Dùng ảnh để xác nhận vật; không nới hộp theo điểm lẻ. |
| Điểm lạ | `s02f35`; `t4-4-diem-la.png`; task chung | Có thể là phản xạ đa đường, nhiễu cảm biến hoặc lỗi dữ liệu | Cụm điểm rời rạc nằm thấp bất thường, hướng dẫn frame nêu z khoảng −13.5 m | Không gán cụm điểm thành vật hay kéo cuboid theo nó; hỏi coach nếu cần. |

## 5. Số từ cuboid của tôi (Bước 5)

| Cuboid | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw (°) | Nhận xét |
|---|---:|---:|---:|---:|---:|---:|---|
| `s03f06` #2 Car, gần nhất | −0.968 | 1.546 | −1.741 | 3.11 | 3.26 | 269.8 | Chạm mặt đường theo `ground_gap_m` 0.04 m. |
| `s01f17` #8 Car, xa nhất | −0.465 | 2.201 | −1.565 | 47.52 | 47.53 | 272.0 | `ground_gap_m` −0.28 m và rộng 2.561 m; cần kiểm tra hộp xa này. |
| `s02f06` #6 Pedestrian | −1.177 | 1.658 | −2.007 | 24.56 | 24.58 | 66.2 | Có 44 điểm; `ground_gap_m` 0.17 m. |

Một xe cùng chiều phía trước là `s01f17` #1 Car (`y` −7.529 m, yaw 269.3°); một xe ngược chiều phía trước là `s02f35` #5 Car (yaw 90.2°). Hai góc gần các giá trị kiểm tra 270° và 90°.

| Cuboid Car | dist_m (m) | points_in |
|---|---:|---:|
| `s03f06` #2 | 3.11 | 2212 |
| `s01f36` #1 | 10.15 | 1628 |
| `s02f35` #4 | 20.05 | 403 |
| `s04f52` #4 | 33.16 | 126 |

Trong mẫu này, khoảng cách tăng từ 3.11 m lên 33.16 m (khoảng 10.7 lần) thì số điểm giảm từ 2212 xuống 126 (khoảng 17.6 lần). Xu hướng phù hợp với điểm thưa dần theo khoảng cách, nhưng số điểm cụ thể còn phụ thuộc góc quét và hình dạng xe. Mốc 0–10 m (2212) gần mức tham khảo 1968; mốc 30–40 m (126) cao hơn tham khảo 72.

Phiếu tự kiểm hiện có 23 cờ trên 56 cuboid; CVAT còn 1 Track không được xuất vào Bảng A. Từ các lần sync đã biết, số Shape tăng 49→56 và số cờ 19→23; log hiện có không xác định được hai cuboid nào đã được sửa, nên không ghi tên hoặc nội dung sửa thay học viên. Các cờ rộng của Bus/Truck/Car và cờ đáy của `s01f17` #7, #8 vẫn cần đối chiếu trực tiếp trong CVAT. Đổi kiểm với bạn: không có ghi chép để xác nhận.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Nhãn 3D dùng mét để model học vị trí và kích thước thật trong không gian; pixel thay đổi theo camera và khoảng cách. Vật thưa điểm cần quy tắc riêng vì thiếu điểm không đồng nghĩa vật nhỏ hoặc không tồn tại.

- Công cụ AI: OpenAI Codex/ChatGPT.
- Câu hỏi chính: hướng dẫn các bước sau khi gán cuboid và giúp đọc Bảng A/phiếu tự kiểm để điền báo cáo.
- Cách dùng: dùng để sắp thứ tự công việc, tính số liệu từ các CSV cục bộ và soạn bản nháp; các số trong báo cáo lấy từ file Bảng A/phiếu tự kiểm.

Ở trạng thái dữ liệu này, một Track vẫn còn; `s04f06` và `s04f52` mỗi frame có 4 cuboid; 23 cờ tự kiểm chưa có nhật ký xử lý đủ để nói cờ nào được giữ hay hai hộp nào đã sửa. Các chiều rộng lớn của một số hộp và xe xa ở `s01f17` #8 còn cần xem lại.
