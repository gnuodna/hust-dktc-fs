# Đặc tả Test Cases Chi tiết
## Dự án: Cải tiến Hệ thống Đăng ký Tín chỉ Sinh viên — Đại học Bách khoa Hà Nội (HUST)

| Thuộc tính | Thông tin |
|---|---|
| **Người thực hiện** | Dương Đức An |
| **Phiên bản** | `v1.0.0` |
| **Ngày lập** | `2026-12-03` |

---

## 1. Danh sách Test Cases Chi tiết

### 1.1. Cụm Xác thực, Khôi phục mật khẩu & Phòng chờ ảo (`TC-AUTH-*`, `TC-QUE-*`)

| Test Case ID | Story / AC / BR / ERR | Màn hình | Tiêu đề | Pre-conditions | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|---|---|---|
| `TC-AUTH-001` | `US-01` AC1 | `SCR-01` | Đăng nhập thành công bằng Email HUST (SSO) | Đang ở `SCR-01` (HTTPS), đúng kíp giờ, lưu lượng bình thường. | 1. Bấm `Đăng nhập bằng Email HUST (SSO)`.<br>2. Xác thực tài khoản Email SV HUST hợp lệ. | `a.nv225123@sis.hust.edu.vn` | Xác thực thành công trong `< 3 giây` và chuyển vào `SCR-03`. |
| `TC-AUTH-002` | `US-01` AC2 | `SCR-01` | Từ chối Email không có hồ sơ SV hoạt động | Đang ở `SCR-01`. | 1. Bấm `Đăng nhập bằng Email HUST (SSO)`.<br>2. Xác thực bằng Email không có hồ sơ SV ĐKTC. | `guest@hust.edu.vn` | Hệ thống từ chối truy cập và hiển thị thông báo *"Tài khoản không có quyền truy cập cổng đăng ký tín chỉ"*. |
| `TC-AUTH-003` | `US-01` AC3, `BR-AUTH-001`, `ERR-AUTH-002` | `SCR-01` | Khóa 5 phút khi nhập sai mật khẩu 5 lần/1 phút | Đang ở `SCR-01`. | 1. Nhập `20225123` và mật khẩu sai, bấm `ĐĂNG NHẬP` 5 lần liên tiếp trong `1 phút`.<br>2. Quan sát lần thứ 5/6. | MSSV: `20225123`<br>MK: `sai123` | Báo `ERR-AUTH-002`, khóa thao tác đăng nhập `5 phút`, tự xóa ô mật khẩu và hiển thị đếm ngược mở khóa. |
| `TC-AUTH-004` | `US-01` AC4, `BR-REG-005`, `ERR-AUTH-003` | `SCR-01` | Chặn đăng nhập ngoài kíp theo Khóa/CTĐT | Thời gian hiện tại ngoài kíp của SV `K67` (hoặc chưa ĐKHP tuần 3–4 kỳ trước). | 1. Nhập đúng thông tin hoặc xác thực SSO. | MSSV: `20225123` (ngoài kíp) | Giữ nguyên ở `SCR-01`, báo `ERR-AUTH-003` kèm link mở `Lịch đăng ký` (`SCR-01C`). |
| `TC-AUTH-005` | `US-01` AC5 | `SCR-01` | Đăng nhập thành công bằng Tài khoản sinh viên | Đang ở `SCR-01`, đúng kíp giờ. | 1. Nhập MSSV và Mật khẩu đúng.<br>2. Bấm nút `👁` kiểm tra hiện/ẩn MK.<br>3. Tích `Ghi nhớ đăng nhập`, bấm `ĐĂNG NHẬP`. | MSSV: `20225123`<br>MK: `123456` | Mật khẩu ẩn/hiện đúng khi bấm `👁`; đăng nhập thành công và chuyển vào `SCR-03`. |
| `TC-AUTH-006` | `US-01` AC6, `ERR-AUTH-001` | `SCR-01` | Nhập sai MSSV hoặc Mật khẩu tài khoản SV | Đang ở `SCR-01`. | 1. Nhập MSSV đúng, MK sai.<br>2. Bấm `ĐĂNG NHẬP`. | MSSV: `20225123`<br>MK: `wrongpass` | Giữ nguyên màn hình và báo `ERR-AUTH-001` (*"MSSV hoặc mật khẩu không chính xác"*). |
| `TC-AUTH-007` | `US-01` AC7 | `SCR-01`, `SCR-01C` | Xem Lịch đăng ký trực tiếp trước khi đăng nhập | Đang ở `SCR-01`, chưa đăng nhập. | 1. Bấm `📅 Lịch đăng ký` trên Header.<br>2. Kiểm tra nội dung, bấm `Đóng`. | Không cần input | Mở `SCR-01C` hiển thị đủ bảng Đợt chính thức & Đợt điều chỉnh; đóng quay lại `SCR-01`. |
| `TC-AUTH-008` | `US-02` AC1 | `SCR-01B` | Gửi mã xác nhận & đổi mật khẩu thành công | Mở `SCR-01B` từ `Quên mật khẩu?`. | 1. Nhập MSSV hợp lệ, bấm `Gửi yêu cầu`.<br>2. Nhập mã nhận được + Mật khẩu mới + Xác nhận MK mới trùng khớp.<br>3. Bấm `Xác nhận đổi mật khẩu`. | MSSV: `20225123`<br>OTP: `482910`<br>MK mới: `NewPass@123` | Nhận mã trong `< 1 phút`; đổi mật khẩu thành công và đăng nhập lại được bằng `NewPass@123`. |
| `TC-AUTH-009` | `US-02` AC2 | `SCR-01B` | Quên mật khẩu với MSSV không tồn tại | Đang ở `SCR-01B`. | 1. Nhập MSSV không tồn tại.<br>2. Bấm `Gửi yêu cầu`. | MSSV: `99999999` | Báo *"Không tìm thấy thông tin sinh viên tương ứng"* và không gửi email. |
| `TC-AUTH-010` | `US-02` AC3 | `SCR-01B` | Nhập mã xác nhận sai hoặc quá hạn 15 phút | Đã gửi mã OTP cho `20225123`. | 1. Nhập sai mã OTP (hoặc chờ quá `15 phút`).<br>2. Nhập MK mới và bấm `Xác nhận đổi mật khẩu`. | OTP: `000000` (hoặc quá `15 phút`) | Báo *"Mã xác nhận không hợp lệ hoặc đã hết hiệu lực, vui lòng yêu cầu cấp lại"* và không đổi MK. |
| `TC-AUTH-011` | `US-02` AC4 | `SCR-01B` | Mật khẩu mới và Xác nhận MK mới không khớp | Đã nhập đúng MSSV & OTP. | 1. Nhập 2 ô mật khẩu khác nhau.<br>2. Bấm `Xác nhận đổi mật khẩu`. | MK mới: `Abc123`<br>Xác nhận: `Abc124` | Giữ nguyên hộp thoại và báo *"Mật khẩu xác nhận không khớp, vui lòng kiểm tra lại"*. |
| `TC-QUE-001` | `US-03` AC1 | `SCR-02` | Vào Phòng chờ ảo & tự chuyển tiếp khi đến lượt | Hệ thống đang quá tải giờ cao điểm. | 1. Đăng nhập thành công trên `SCR-01`.<br>2. Chờ đếm lượt về 0. | MSSV: `20225123` | Vào `SCR-02` hiện `#STT` & thời gian dự kiến (không dùng thanh `%`); tự chuyển sang `SCR-03` không cần F5. |
| `TC-QUE-002` | `US-03` AC2 | `SCR-02` | Giữ nguyên vị trí khi mất mạng < 2 phút | Đang đứng ở vị trí `#18` trên `SCR-02`. | 1. Ngắt mạng `60 giây`, sau đó kết nối lại. | Thời gian ngắt: `60s` (`< 2 phút`) | Vị trí xếp hàng được bảo toàn, tiếp tục đếm ngược từ lượt hiện tại. |
| `TC-QUE-003` | `US-03` AC3 | `SCR-02` | Giữ nguyên vị trí khi bấm F5 tải lại trang | Đang đứng ở vị trí `#50` trên `SCR-02`. | 1. Nhấn `F5` tải lại trang. | Phím `F5` | Hệ thống nhận diện đúng phiên và giữ nguyên vị trí `#50` (không đẩy xuống cuối hàng). |

---

### 1.2. Cụm Tìm kiếm, Ghim, Alarm & Toàn bộ lớp mở (`TC-SRCH-*`, `TC-ALRM-*`)

| Test Case ID | Story / AC / BR / ERR | Màn hình | Tiêu đề | Pre-conditions | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|---|---|---|
| `TC-SRCH-001` | `US-04` AC1 | `SCR-03` | Tìm kiếm không dấu, gợi ý `< 0,5s` & lưu lịch sử | Đang ở `SCR-03`. | 1. Gõ `"giai tich"` vào ô tìm kiếm.<br>2. Chọn gợi ý / bấm `Tìm`.<br>3. Kiểm tra vùng `Gần đây`. | `"giai tich"` | Gợi ý hiện `< 0,5s`, sĩ số cập nhật `<= 5s`, từ khóa được lưu vào chip `Gần đây` (tối đa `10`). |
| `TC-SRCH-002` | `US-04` AC2 | `SCR-03` | Tìm kiếm không có lớp phù hợp | Đang ở `SCR-03`. | 1. Nhập từ khóa không tồn tại.<br>2. Bấm `Tìm`. | `"XYZ9999"` | Hiện *"Không tìm thấy lớp học phần phù hợp trong kỳ này"* kèm gợi ý xóa bộ lọc. |
| `TC-SRCH-003` | `US-04` AC3 | `SCR-03` | Tự động bỏ dấu cách thừa ở đầu/cuối | Đang ở `SCR-03`. | 1. Dán mã lớp có dấu cách 2 đầu.<br>2. Bấm `Tìm`. | `"  145201  "` | Tự trim còn `"145201"` và trả về chính xác lớp `145201`. |
| `TC-SRCH-004` | `US-04` AC4 | `SCR-03` | Chọn nhanh từ Drop list Học phần kỳ tới | Đang ở `SCR-03`. | 1. Chọn `IT3080 — Mạng máy tính` trong Drop list. | `IT3080` | Tự điền `IT3080` vào ô tìm kiếm và hiển thị danh sách lớp mở ngay. |
| `TC-SRCH-005` | `US-04` AC5 | `SCR-03` | Ghim lớp đầy & chạm giới hạn 3/3 lớp | Đã ghim `3/3` lớp (có ít nhất 1 lớp `[Đầy]`). | 1. Đổi sang môn khác, kiểm tra khối đầu bảng.<br>2. Bấm `[📌 Ghim]` lớp thứ 4. | Lớp ghim thứ 4: `145608` | 3 lớp ghim (kể cả lớp đầy) vẫn cố định đầu bảng; lớp thứ 4 bị chặn và ghi cảnh báo Vàng cam (`#B45309`) vào Nhật ký. |
| `TC-SRCH-006` | `US-04` AC5 | `SCR-03` | Bỏ ghim lớp khỏi khối ghim đầu bảng | Đang ghim `145201` (`1/3`). | 1. Bấm `[Bỏ 📌]` ở dòng `145201`. | Lớp `145201` | Gỡ khỏi khối ghim đầu bảng, bộ đếm giảm còn `0/3`, ghi Nhật ký Xanh dương (`#1D4ED8`). |
| `TC-SRCH-007` | `US-04` AC6 | `SCR-03C` | Duyệt Toàn bộ lớp mở, lọc & Sticky Header | Đang ở `SCR-03`. | 1. Bấm tab `📋 Toàn bộ lớp mở`.<br>2. Lọc `Đơn vị: CNTT`, tích `Còn chỗ`, cuộn bảng xuống dưới. | Bộ lọc `CNTT` + `Còn chỗ` | Hiện đúng lớp CNTT còn chỗ, tiêu đề bảng đứng yên (`Sticky Header`), bấm `[+ Thêm]` hoạt động trực tiếp. |
| `TC-ALRM-001` | `US-05` AC1 | `SCR-03`, `SCR-03B` | Bật Alarm lớp đầy & nhận Email khi có chỗ trống | Lớp `145310` ở trạng thái `[Đầy]` (`60/60`). | 1. Bấm `[🔔 Alarm]` tại dòng `145310`.<br>2. Giả lập SV khác hủy lớp (`59/60`).<br>3. Mở tab `🔔 Alarm`. | Lớp `145310` | Lưu vào `SCR-03B`, ghi Nhật ký Xanh dương; tự gửi Email khi còn `59/60` và hiện nút `[+ Thêm]` trên `SCR-03B` (không tự giữ chỗ). |
| `TC-ALRM-002` | `US-05` AC2 | `SCR-03`, `SCR-03B` | Tắt Alarm thủ công bằng nút `[Tắt 🔔]` | `145310` đang bật Alarm. | 1. Bấm `[Tắt 🔔]` ở `SCR-03` hoặc `SCR-03B`. | Lớp `145310` | Gỡ khỏi danh sách Alarm, ngừng gửi Email, ghi Nhật ký Xanh dương. |
| `TC-ALRM-003` | `US-05` AC2 | `SCR-03` | Tự động tắt Alarm khi ĐK lớp khác cùng HP | Đang bật Alarm `145310` (`MI1111`), trong Giỏ có `145320` (`MI1111`). | 1. Bấm `★ XÁC NHẬN ĐĂNG KÝ (1 BƯỚC)` cho `145320`.<br>2. Kiểm tra tab `🔔 Alarm`. | `145320` (`MI1111`) | Khi `145320` đăng ký thành công, `145310` tự động được gỡ khỏi danh sách Alarm. |
| `TC-ALRM-004` | `US-05` AC3, `ERR-REG-001` | `SCR-03` | Không hiện Alarm cho lớp còn chỗ / chặn thêm lớp đầy | Lớp `145201` (`45/60`), lớp `145310` (`60/60`). | 1. Quan sát các nút trên 2 dòng lớp. | `145201`, `145310` | `145201` chỉ hiện `[+ Thêm]`, `[📌 Ghim]`; `145310` vô hiệu hóa `+ Thêm` (`ERR-REG-001`) và hiện `[🔔 Alarm]`. |

---

### 1.3. Cụm Giỏ dự kiến, Đăng ký 1 bước, Hủy & Tải ảnh TKB (`TC-PLAN-*`, `TC-REG-*`, `TC-TKB-*`, `TC-NFR-*`)

| Test Case ID | Story / AC / BR / ERR | Màn hình | Tiêu đề | Pre-conditions | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|---|---|---|
| `TC-PLAN-001` | `US-06` AC1, `BR-REG-002` | `SCR-03` | Tự động ghép lớp kèm LT–BT khi bấm `+ Thêm` | Đang ở `SCR-03`, tổng TC `3/24`. | 1. Bấm `[+ Thêm]` tại dòng lớp `145201` (có lớp kèm `145202`). | `145201` (`IT3080` LT) + `145202` (BT) | Tự động thêm cả `145201` và `145202` vào Giỏ & Lưới TKB đúng Thứ 2 và Thứ 4. |
| `TC-PLAN-002` | `US-06` AC2, `BR-REG-003`, `ERR-REG-003` | `SCR-03` | Cảnh báo trùng lịch & chặn gửi đăng ký | Trong Giỏ đã có `145310` (T3 `09:20–11:45`). | 1. Bấm `[+ Thêm]` lớp `145320` (cũng T3 `09:20–11:45`). | `145320` trùng `145310` | Ô TKB tô đỏ, Giỏ gắn `"Cảnh báo xung đột"`, Nhật ký ghi Đỏ `ERR-REG-003`, nút `★ XÁC NHẬN ĐĂNG KÝ` bị vô hiệu hóa. |
| `TC-PLAN-003` | `US-06` AC3, `BR-REG-001`, `ERR-REG-002` | `SCR-03` | Chặn thêm lớp khi vượt trần tín chỉ | Kỳ hè đang có `6/8 TC` (hoặc kỳ chính `22/24 TC`). | 1. Bấm `[+ Thêm]` lớp `3 TC`. | Lớp `3 TC` (tổng `> trần`) | Chặn thêm vào Giỏ và ghi lỗi Đỏ `ERR-REG-002` vào Nhật ký. |
| `TC-PLAN-004` | `US-07` AC1 | `SCR-04A` | Nhập nhanh nhiều mã lớp hợp lệ cùng lúc | Mở hộp thoại `Nhập nhanh` (`SCR-04A`). | 1. Dán danh sách 2 mã hợp lệ.<br>2. Bấm `Thêm vào Giỏ (2)`. | `"145201, 145608"` | Kiểm tra điều kiện từng lớp và đưa cả lớp kèm (`145202`) lên Lưới TKB. |
| `TC-PLAN-005` | `US-07` AC2 | `SCR-04A` | Nhập nhanh có lẫn mã lớp không tồn tại | Mở `SCR-04A`. | 1. Dán mã đúng + mã sai.<br>2. Bấm `Thêm vào Giỏ (2)`. | `"145608, 999999"` | `145608` vẫn vào Giỏ & TKB; Nhật ký báo rõ *"Mã lớp 999999 không tồn tại hoặc không mở trong kỳ"*. |
| `TC-PLAN-006` | `US-07` AC3 | `SCR-04A` | Nhập nhanh tự bỏ dấu cách thừa & mã trùng lặp | Mở `SCR-04A`. | 1. Dán chuỗi có dấu cách thừa và lặp mã.<br>2. Quan sát nhãn nút `(N)` và bấm thêm. | `" 145608 , 145608 "` | Nhãn nút hiển thị `(1)` và chỉ thêm lớp `145608` đúng `1 lần`. |
| `TC-REG-001` | `US-08` AC1 | `SCR-03` | Xác nhận đăng ký thành công toàn bộ trong 1 bước | Có các lớp `Chờ gửi` hợp lệ, không xung đột. | 1. Bấm `★ XÁC NHẬN ĐĂNG KÝ (1 BƯỚC)`. | `145201`, `145202`, `145608` | Xử lý `< 1,5 giây`, chuyển trạng thái sang `"Đã đăng ký"`, ghi Nhật ký Xanh lá (`#15803D`). |
| `TC-REG-002` | `US-08` AC2, `BR-REG-004`, `ERR-REG-004` | `SCR-03` | Xử lý Partial Success khi 1 lớp vừa hết chỗ | Trong Giỏ có Lớp A (`145608` còn chỗ) và Lớp B (`145315` vừa hết chỗ từ người gửi trước). | 1. Bấm `★ XÁC NHẬN ĐĂNG KÝ (1 BƯỚC)`. | `145608` + `145315` (`60/60`) | `145608` thành công (`"Đã đăng ký"`); riêng `145315` báo Đỏ `ERR-REG-004` kèm gợi ý xem lớp khác cùng HP. |
| `TC-REG-003` | `US-08` AC3, `BR-REG-005`, `ERR-REG-005` | `SCR-03` | Khóa gửi/hủy khi chạm mốc hết giờ kíp `14h00` | Đang ở `SCR-03`, đồng hồ chạm `14h00` (ngoài khung giờ). | 1. Bấm `★ XÁC NHẬN ĐĂNG KÝ` hoặc `Hủy các lớp đã chọn`. | Trạng thái ngoài kíp | Chặn thao tác, báo `ERR-REG-005` kèm khung giờ kíp tiếp theo và vô hiệu hóa nút gửi/hủy. |
| `TC-REG-004` | `US-08` AC4, `BR-REG-002` | `SCR-03` | Từ chối cả cặp lớp kèm nếu 1 lớp vừa hết chỗ | Cặp `145201` (LT) & `145202` (BT `60/60` vừa hết chỗ). | 1. Bấm `★ XÁC NHẬN ĐĂNG KÝ (1 BƯỚC)`. | Cặp `145201`–`145202` | Từ chối cả cặp `145201` và `145202`, không để đăng ký thiếu lớp kèm. |
| `TC-REG-005` | `US-09` AC1 | `SCR-03` | Xóa lớp `Chờ gửi` / `Cảnh báo xung đột` khỏi Giỏ | Giỏ có lớp `145320` đang `Cảnh báo xung đột`. | 1. Tích checkbox `145320`, bấm `Hủy các lớp đã chọn`. | `145320` (`Cảnh báo xung đột`) | Xóa ngay khỏi Giỏ & TKB (không qua `SCR-04B`), gỡ trạng thái xung đột của các lớp còn lại. |
| `TC-REG-006` | `US-09` AC1 | `SCR-03`, `SCR-04B` | Hủy nhiều lớp `Đã đăng ký` thành công `< 2 giây` | Giỏ có `145405`, `145608` trạng thái `Đã đăng ký`, trong khung giờ. | 1. Tích chọn 2 lớp, bấm `Hủy các lớp đã chọn`.<br>2. Bấm `Đồng ý hủy` trên `SCR-04B`. | `145405`, `145608` | Hoàn tất `< 2 giây`, cộng trả sĩ số, trừ TC, xóa khỏi TKB và ghi Nhật ký Xanh lá (`#15803D`). |
| `TC-REG-007` | `US-09` AC2 | `SCR-04B` | Bấm `Giữ lại` trên hộp thoại xác nhận hủy | Đang mở `SCR-04B` cho lớp `145405`. | 1. Bấm `Giữ lại` (hoặc `[X]`). | `145405` | Đóng `SCR-04B`, giữ nguyên trạng thái `Đã đăng ký` của lớp `145405`. |
| `TC-REG-008` | `US-09` AC3, `BR-REG-002` | `SCR-04B` | Cảnh báo tự động hủy kèm lớp bài tập | Đã đăng ký cặp `145201` (LT) & `145202` (BT). | 1. Chỉ tích chọn `145201`, bấm `Hủy các lớp đã chọn`. | `145201` | `SCR-04B` hiển thị cả `145201` và cảnh báo hủy đồng bộ `145202`. |
| `TC-TKB-001` | `US-10` AC1, AC3 | `SCR-03` | Tải ảnh TKB `.PNG` đầy đủ Sáng/Chiều `< 2 giây` | Lưới TKB có cả lớp Sáng (`LT`/`BT`) và Chiều (`TN`), xem trên màn hình nhỏ có thanh cuộn. | 1. Kiểm tra thẻ `TN` có hậu tố `// Lớp thí nghiệm` & 2 dòng.<br>2. Bấm `↓ Tải ảnh TKB .PNG`. | Lưới TKB có ca Sáng & Chiều | Tải về tệp `TKB_HUST_[HocKy]_[MSSV].png` trong `< 2 giây`, ảnh đủ 6 cột và cả 2 buổi không bị cắt khuất. |
| `TC-TKB-002` | `US-10` AC2 | `SCR-03` | Xử lý khi Lưới TKB trống | Giỏ và Lưới TKB đang trống (`0` lớp). | 1. Quan sát hoặc bấm `↓ Tải ảnh TKB .PNG`. | TKB `0` lớp | Nút vô hiệu hóa hoặc báo *"Chưa có lớp học phần nào để tải xuống"*. |
| `TC-NFR-001` | `NFR-REL-001` | `SCR-03` | Bảo toàn dữ liệu khi F5 & Đăng xuất `Thoát` | Có lớp trong Giỏ, Ghim, Alarm trên `SCR-03`. | 1. Bấm `F5` kiểm tra dữ liệu còn nguyên.<br>2. Bấm `Thoát` trên Header. | Phím `F5`, nút `Thoát` | Dữ liệu Giỏ/Ghim/Alarm không mất khi `F5`; bấm `Thoát` quay về `SCR-01`. |
| `TC-NFR-002` | `NFR-USA-001` | `SCR-03` | Kiểm tra quy ước 4 màu Nhật ký thao tác | Đang ở `SCR-03`. | 1. Thực hiện lần lượt: Ghim (Info), Ghim quá 3 (Warning), Thêm trùng lịch (Error), Đăng ký thành công (Success). | 4 hành động mẫu | Hiển thị đúng 4 màu: `#1D4ED8` (Xanh dương), `#B45309` (Vàng cam), `#B42318` (Đỏ), `#15803D` (Xanh lá) kèm `[HH:MM:SS]` mới nhất ở trên cùng. |
