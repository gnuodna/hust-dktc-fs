# Tài liệu Đặc tả Chức năng Agile (Agile Functional Specification — FS)

## Dự án: Cải tiến Hệ thống Đăng ký Tín chỉ Sinh viên — Đại học Bách khoa Hà Nội (HUST)


| Thuộc tính            | Thông tin       |
| ----------------------- | ---------------- |
| **Người thực hiện** | Dương Đức An |
| **Phiên bản**         | `v1.0.0`         |
| **Ngày lập**          | `2026-12-03`     |

---

## 1. Overview (Tổng quan)

### 1.1. Bối cảnh & Vấn đề hiện tại (AS-IS)

Cổng Đăng ký Tín chỉ (ĐKTC) hiện tại (`dk-sis.hust.edu.vn`) bộc lộ nhiều điểm nghẽn vào giờ cao điểm (giờ G):

- **Đăng nhập rời rạc:** Yêu cầu mật khẩu riêng độc lập với Email HUST và CAPTCHA 5 chữ số; không có `Quên mật khẩu?` hay `Ghi nhớ đăng nhập`; chưa hiển thị rõ lịch mở cổng theo kíp ngay trước khi đăng nhập.
- **Quá tải giờ G:** Không có cơ chế điều tiết lưu lượng (Phòng chờ ảo), dẫn đến treo/lỗi khi hàng nghìn sinh viên truy cập cùng lúc.
- **Thao tác phân mảnh (Context Switching):** Sinh viên phải mở tab riêng `Danh sách lớp mở` (chỉ đọc, không bộ lọc, sĩ số trễ `60 phút/lần`), tự copy-paste từng mã lớp sang tab đăng ký, tự dò bằng mắt `Mã lớp kèm`.
- **Xác nhận 2 bước rủi ro & TKB khó nhìn:** TKB dạng bảng chữ 5 cột khó phát hiện trùng lịch; cơ chế lưu bảng tạm rồi mới bấm `Gửi đăng ký` ở cuối trang dễ quên hoặc mất dữ liệu khi rớt mạng.

### 1.2. Mục tiêu & Phạm vi Giải pháp (TO-BE)

- **Trong phạm vi (In-Scope):**
  1. Xác thực qua **Email HUST (SSO)** và **Tài khoản sinh viên** (`SCR-01`, `SCR-01B`), tích hợp xem **Lịch đăng ký** (`SCR-01C`) và kiểm tra kíp giờ theo Khóa/CTĐT (`BR-REG-005`).
  2. **Phòng chờ ảo** (`SCR-02`) điều tiết lưu lượng giờ cao điểm, bảo toàn vị trí khi mất mạng `< 2 phút` hoặc F5.
  3. **Không gian Đăng ký Hợp nhất 2 cột** (`SCR-03`): Drop list *Học phần đã đăng ký kỳ tới*, Tìm kiếm thông minh (`< 0,5s`, lưu 10 từ khóa gần đây), **Ghim tối đa 3 lớp** (cả lớp còn chỗ lẫn lớp đầy), **Alarm lớp đầy** gửi Email HUST (`SCR-03B`), chế độ **`Toàn bộ lớp mở`** (`SCR-03C`), **Nhập nhanh nhiều mã lớp** (`SCR-04A`).
  4. **Lưới Thời khóa biểu 6 cột** (`Thứ 2`–`Thứ 7`, tách `Nghỉ trưa`), tự ghép lớp kèm (`BR-REG-002`), kiểm tra trùng lịch (`BR-REG-003`), **Xác nhận 1 bước (`Partial Success` — `BR-REG-004`)**, **Hủy hàng loạt** (`SCR-04B`), **Tải ảnh TKB `.PNG`**, và **Nhật ký thông báo & Lịch sử thao tác** phân biệt 4 màu.
- **Ngoài phạm vi (Out-of-Scope):**
  - Không thay đổi quy chế đào tạo của Trường, không tích hợp cổng quản trị nội bộ của Phòng Đào tạo, không tính/thanh toán học phí trực tuyến, không xây dựng ứng dụng di động native riêng trong giai đoạn này.
  - **Tính năng tự động sắp xếp thời khóa biểu theo thời khóa biểu dự kiến** (hệ thống chỉ hiển thị Lưới TKB và cảnh báo trùng lịch, không tự động xếp tối ưu tổ hợp lớp thay sinh viên).
  - **Tính năng nhường chỗ lớp học** (không hỗ trợ sinh viên hủy lớp để chỉ định nhường trực tiếp suất/vị trí đó cho một sinh viên cụ thể khác; chỗ trống khi hủy được hoàn trả công khai về quỹ sĩ số chung).
  - **Tính năng xin vào lớp đã đầy** (không hỗ trợ gửi đơn/yêu cầu đăng ký vượt sĩ số khi lớp đã `[Đầy]`; sinh viên chỉ có thể bật `Alarm` theo dõi khi có chỗ trống).

### 1.3. Đối tượng tham gia (Actors)


| Tác nhân                         | Vai trò trong hệ thống                                                                                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sinh viên HUST**                | Tác nhân chính: đăng nhập, tra cứu lớp mở, theo dõi sĩ số/Alarm, xếp TKB, gửi đăng ký, hủy lớp và tải ảnh TKB.                                               |
| **Hệ thống ĐKTC mới**          | Kiểm tra kíp giờ, điều phối Phòng chờ ảo, cập nhật sĩ số (`<= 5s`), kiểm tra tín chỉ/lớp kèm/trùng lịch, xử lý đăng ký 1 bước và ghi Nhật ký 4 màu. |
| **Email HUST (SSO & Thông báo)** | Tác nhân phụ: xác thực đăng nhập SSO, gửi mã xác nhận đặt lại mật khẩu (`SCR-01B`) và gửi Email cảnh báo `Alarm` khi lớp đầy có chỗ trống.              |

### 1.4. Quy trình nghiệp vụ tổng quan (BPMN)

#### Quy trình Hiện tại (AS-IS)

![Quy trình AS-IS ĐKTC HUST](assets/AS-IS.png)

#### Quy trình Cải tiến (TO-BE)

![Quy trình TO-BE ĐKTC HUST](assets/TO-BE.png)

---

## 2. Quy tắc Nghiệp vụ (`BR`), Yêu cầu Phi chức năng (`NFR`) & Ma trận Mã lỗi (`ERR`)

### 2.1. Bảng Quy tắc Nghiệp vụ (`BR-*`)


| Mã BR        | Tên quy tắc                    | Nội dung quy định                                                                                                                                                                                                               |
| ------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BR-AUTH-001` | Chống công cụ tự động      | Gửi yêu cầu đăng nhập sai liên tiếp (`5 lần/1 phút` hoặc bất thường `> 10 lần/phút`) sẽ tạm khóa thao tác `5 phút` (`ERR-AUTH-002`).                                                                          |
| `BR-REG-001`  | Giới hạn tín chỉ theo đợt  | Tổng tín chỉ đã ĐK + lớp thêm mới`<= Số tín chỉ tối đa` của đợt (VD: `8 TC` kỳ hè, `24 TC` kỳ chính `[Giả định]`), trừ trường hợp có quyết định vượt khung.                                      |
| `BR-REG-002`  | Ràng buộc Lớp kèm            | Lớp có`Mã lớp kèm` bắt buộc phải ghép cả cặp LT–BT/TN trong cùng lượt thêm/gửi/hủy; không đăng ký hoặc hủy lẻ 1 lớp.                                                                                     |
| `BR-REG-003`  | Kiểm tra trùng lịch           | Lớp giao nhau về`Thứ`, `Thời gian học` và `Tuần học` với lớp đã ĐK hoặc trong Giỏ bị đánh dấu cảnh báo đỏ (`ERR-REG-003`) và chặn gửi.                                                                   |
| `BR-REG-004`  | Công bằng & Partial Success    | Xử lý tranh suất theo thứ tự thời gian nhận yêu cầu; trong 1 lượt gửi, lớp còn chỗ vẫn thành công, lớp hết chỗ báo`ERR-REG-004` mà không làm rớt các lớp hợp lệ khác.                               |
| `BR-REG-005`  | Kíp đăng ký theo Khóa/CTĐT | Kiểm tra`Khóa học`, `CTĐT` (`SIE, Elitech, IPE, CT Chuẩn`) và `Trạng thái ĐKHP tuần 3–4 kỳ trước` (bắt buộc ở Đợt chính thức). Mở cổng `16h00`, đóng `14h00` sau 3 ngày (đệm `2 giờ` `14h00–16h00`). |

### 2.2. Yêu cầu Phi chức năng (`NFR-*`)


| Mã NFR        | Nhóm                  | Yêu cầu chi tiết                                                                                                                                                                                                                                                                                                                                            |
| -------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NFR-PERF-001` | Tốc độ & Chịu tải | Đăng nhập SSO`< 3 giây` (khi không vào phòng chờ); gợi ý tìm kiếm `< 0,5 giây`; xác nhận đăng ký `< 1,5 giây`; hủy lớp hàng loạt `< 2 giây`; xuất ảnh TKB `.PNG` `< 2 giây`; cập nhật sĩ số `<= 5 giây`; đáp ứng tối thiểu `15.000 sinh viên` truy cập đồng thời nhờ Phòng chờ ảo `[Giả định cho Portfolio]`. |
| `NFR-SEC-001`  | Bảo mật              | Toàn bộ trao đổi dữ liệu qua HTTPS; sinh viên chỉ xem/thao tác đúng dữ liệu MSSV của mình.                                                                                                                                                                                                                                                      |
| `NFR-REL-001`  | Độ ổn định        | Uptime`>= 99,9%` trong tuần mở cổng; Giỏ lớp dự kiến không bị mất khi rớt mạng tạm thời hoặc tải lại trang.                                                                                                                                                                                                                                   |
| `NFR-USA-001`  | Tính dễ dùng        | Giao diện co giãn phù hợp trên máy tính và điện thoại; bảng danh sách dùng`Sticky Header`; màu sắc thông báo/cảnh báo phân biệt rõ ràng.                                                                                                                                                                                               |

### 2.3. Ma trận Mã lỗi Hệ thống (`ERR-*`)


| Mã lỗi       | Thông báo / Ý nghĩa nghiệp vụ                                                                         | Ngữ cảnh kích hoạt                                                                         |
| -------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ERR-AUTH-001` | *"MSSV hoặc mật khẩu không chính xác"*                                                                | Nhập sai thông tin tài khoản sinh viên tại`SCR-01`.                                      |
| `ERR-AUTH-002` | *"Tài khoản tạm khóa 5 phút do nhập sai nhiều lần..."*                                              | Sai mật khẩu liên tiếp 5 lần trong 1 phút (`BR-AUTH-001`).                               |
| `ERR-AUTH-003` | *"Hiện tại không phải thời gian đăng ký của bạn, vui lòng kiểm tra lại thời gian đăng ký"* | Đăng nhập ngoài kíp giờ hoặc chưa ĐKHP tuần 3–4 kỳ trước (`BR-REG-005`).         |
| `ERR-REG-001`  | Lớp đã hết sĩ số tối đa (`[Đầy]`)                                                                 | Bấm`+ Thêm` vào lớp đã hết chỗ (`SCR-03`, `SCR-03C`).                                  |
| `ERR-REG-002`  | *"Vượt quá giới hạn tín chỉ tối đa của đợt đăng ký"*                                         | Tổng tín chỉ vượt trần`BR-REG-001`.                                                      |
| `ERR-REG-003`  | *"Trùng lịch với lớp [Mã lớp] vào Thứ [X]..."*                                                      | Trùng Thứ/Giờ/Tuần học (`BR-REG-003`).                                                    |
| `ERR-REG-004`  | *"Lớp [Mã lớp] vừa đủ sĩ số, vui lòng chọn lớp khác"*                                           | Lớp vừa hết chỗ ngay lúc bấm`Xác nhận đăng ký` (`Partial Success` — `BR-REG-004`). |
| `ERR-REG-005`  | *"Hiện không nằm trong khung giờ đăng ký dành cho Khóa/CTĐT của bạn..."*                        | Bấm gửi đăng ký hoặc hủy lớp ngoài khung giờ (`BR-REG-005`).                         |

---

## 3. Product Backlog


| Epic                                               | Mã US  | Tiêu đề User Story                                                                          | Màn hình liên quan |
| -------------------------------------------------- | ------- | ---------------------------------------------------------------------------------------------- | --------------------- |
| **EPIC-01:** Xác thực & Điều phối Truy cập   | `US-01` | Đăng nhập cổng ĐKTC bằng Email HUST (SSO) hoặc Tài khoản sinh viên                   | `SCR-01`, `SCR-01C`   |
| **EPIC-01:** Xác thực & Điều phối Truy cập   | `US-02` | Khôi phục mật khẩu tài khoản sinh viên                                                  | `SCR-01B`             |
| **EPIC-01:** Xác thực & Điều phối Truy cập   | `US-03` | Xếp hàng minh bạch qua Phòng chờ ảo giờ cao điểm                                      | `SCR-02`              |
| **EPIC-02:** Tìm kiếm, Theo dõi & Xếp TKB      | `US-04` | Tìm kiếm lớp mở thông minh, Drop list kỳ tới, Toàn bộ lớp mở & Ghim tối đa 3 lớp | `SCR-03`, `SCR-03C`   |
| **EPIC-02:** Tìm kiếm, Theo dõi & Xếp TKB      | `US-05` | Bật Alarm nhận thông báo Email HUST khi lớp đầy có chỗ trống                         | `SCR-03`, `SCR-03B`   |
| **EPIC-02:** Tìm kiếm, Theo dõi & Xếp TKB      | `US-06` | Thêm lớp vào Thời khóa biểu nháp và kiểm tra điều kiện                             | `SCR-03`              |
| **EPIC-02:** Tìm kiếm, Theo dõi & Xếp TKB      | `US-07` | Nhập nhanh danh sách nhiều mã lớp cùng lúc                                              | `SCR-04A`             |
| **EPIC-03:** Xác nhận, Điều chỉnh & Xuất TKB | `US-08` | Xác nhận đăng ký hàng loạt trong 1 bước                                               | `SCR-03`, `SCR-01C`   |
| **EPIC-03:** Xác nhận, Điều chỉnh & Xuất TKB | `US-09` | Hủy nhiều lớp học phần đã đăng ký cùng lúc                                         | `SCR-04B`             |
| **EPIC-03:** Xác nhận, Điều chỉnh & Xuất TKB | `US-10` | Tải xuống Thời khóa biểu trực quan dạng ảnh (`.PNG`)                                   | `SCR-03`              |

---

## 4. Đặc tả Chi tiết theo Epic & User Story

### EPIC-01: Xác thực & Điều phối Truy cập

#### `US-01`: Đăng nhập cổng ĐKTC bằng Email HUST (SSO) hoặc Tài khoản sinh viên (`SCR-01`, `SCR-01C`)

- **Là một** Sinh viên HUST đang chuẩn bị đăng ký học phần,
- **Tôi muốn** đăng nhập vào cổng ĐKTC bằng tài khoản Email trường (SSO) hoặc Tài khoản sinh viên (MSSV và mật khẩu, kèm tùy chọn ghi nhớ đăng nhập) và xem trước được Lịch đăng ký,
- **Để** tôi vào thẳng hệ thống nhanh chóng, linh hoạt và kiểm tra đúng kíp đăng ký của mình.

**Acceptance Criteria:**

- **AC1: Đăng nhập thành công bằng tài khoản Email HUST (Happy Path)**
  - **Given** Sinh viên đang ở màn hình `SCR-01` (kết nối HTTPS) và chưa đăng nhập phiên nào
  - **When** Sinh viên chọn `Đăng nhập bằng Email HUST (SSO)` và xác thực đúng tài khoản Email trường
  - **Then** Hệ thống xác nhận danh tính trong `< 3 giây` (khi chưa quá tải)
  - **And** Điều hướng Sinh viên vào `SCR-03` (hoặc `SCR-02` nếu đang giờ cao điểm)
- **AC2: Tài khoản Email không thuộc quyền đăng ký kỳ hiện tại (Negative Path)**
  - **Given** Người dùng đang ở màn hình `SCR-01`
  - **When** Người dùng xác thực bằng một tài khoản Email không có hồ sơ sinh viên đang hoạt động tại HUST
  - **Then** Hệ thống từ chối truy cập và hiển thị thông báo *"Tài khoản không có quyền truy cập cổng đăng ký tín chỉ"*
- **AC3: Giới hạn tần suất khi đăng nhập thất bại liên tiếp (Boundary — `BR-AUTH-001`)**
  - **Given** Một tài khoản hoặc địa chỉ truy cập đã đăng nhập thất bại liên tiếp `5 lần` trong vòng `1 phút`
  - **When** Người dùng tiếp tục gửi yêu cầu đăng nhập lần thứ 6
  - **Then** Hệ thống tạm khóa thao tác đăng nhập trong `5 phút`, hiển thị thời gian đếm ngược mở khóa và báo `ERR-AUTH-002`
- **AC4: Chặn đăng nhập ngoài kíp theo lịch mở cổng (Boundary — `BR-REG-005`)**
  - **Given** Sinh viên đang ở màn hình `SCR-01`
  - **When** Sinh viên đăng nhập đúng tài khoản nhưng thời gian hiện tại không thuộc kíp của `Khóa học`/`CTĐT` mình, hoặc chưa ĐKHP tuần 3–4 kỳ trước (trong Đợt chính thức)
  - **Then** Hệ thống giữ nguyên màn hình `SCR-01` và hiển thị `ERR-AUTH-003` (*"Hiện tại không phải thời gian đăng ký của bạn, vui lòng kiểm tra lại thời gian đăng ký"*)
  - **And** Cung cấp liên kết mở ngay bảng `Lịch đăng ký` (`SCR-01C`)
- **AC5: Đăng nhập thành công bằng Tài khoản sinh viên (Happy Path)**
  - **Given** Sinh viên đang ở màn hình `SCR-01` (HTTPS) và đang trong kíp đăng ký hợp lệ (`BR-REG-005`)
  - **When** Sinh viên nhập đúng MSSV + Mật khẩu tài khoản sinh viên (hỗ trợ nút `👁` ẩn/hiện và tùy chọn `Ghi nhớ đăng nhập`) rồi bấm `ĐĂNG NHẬP`
  - **Then** Hệ thống xác thực thành công và điều hướng vào `SCR-03` (hoặc `SCR-02` nếu giờ cao điểm)
- **AC6: Nhập sai MSSV hoặc Mật khẩu tài khoản sinh viên (Negative Path)**
  - **Given** Sinh viên đang ở màn hình `SCR-01`
  - **When** Sinh viên nhập sai MSSV hoặc Mật khẩu và bấm `ĐĂNG NHẬP`
  - **Then** Hệ thống giữ nguyên màn hình và hiển thị thông báo `ERR-AUTH-001` (*"MSSV hoặc mật khẩu không chính xác"*)
- **AC7: Xem Bảng Lịch đăng ký trực tiếp trước khi đăng nhập (Happy Path)**
  - **Given** Sinh viên đang ở màn hình `SCR-01` và chưa xác thực tài khoản
  - **When** Sinh viên bấm nút `Lịch đăng ký` trên thanh Header
  - **Then** Hệ thống mở `SCR-01C` hiển thị bảng `Đợt đăng ký chính thức` và `Đợt đăng ký điều chỉnh` theo từng nhóm Khóa/CTĐT mà không yêu cầu đăng nhập trước

**Quy tắc nghiệp vụ liên quan:**

- `BR-AUTH-001`: Sai liên tiếp `5 lần/1 phút` (hoặc bất thường `> 10 lần/phút`) khóa `5 phút` (`ERR-AUTH-002`).
- `BR-REG-005`: Đối chiếu `Khóa học`, `CTĐT` (`SIE, Elitech, IPE, CT Chuẩn`) & trạng thái ĐKHP tuần 3–4 kỳ trước; mở cổng `16h00`, đóng `14h00` sau 3 ngày (đệm `2 giờ` `14h00–16h00`).

**Wireframe & Component Spec (`SCR-01` & `SCR-01C`):**

![SCR-01 Màn hình Đăng nhập](assets/SCR-01.png)


| ID          | Component                                 | Type                 | Validation                                                                                                     | Editable | Required    | Description                                                                                  |
| ----------- | ----------------------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------- | -------- | ----------- | -------------------------------------------------------------------------------------------- |
| `CMP-01-01` | Nút`Đăng nhập bằng Email HUST (SSO)` | Button (Primary)     | Kiểm tra hồ sơ SV hoạt động và kíp giờ (`BR-REG-005`).                                                | No       | No          | Chuyển hướng xác thực SSO Email HUST qua HTTPS; ngoài kíp giờ báo`ERR-AUTH-003`.    |
| `CMP-01-02` | Ô nhập`MSSV`                            | Text Input           | Chuỗi số MSSV hợp lệ; tự cắt khoảng trắng đầu/cuối.                                                 | Yes      | Conditional | Default: trống (`Nhập MSSV`). Dùng khi đăng nhập bằng tài khoản sinh viên.         |
| `CMP-01-03` | Ô nhập`Mật khẩu` + nút `👁`          | Password Input       | Không rỗng khi bấm`ĐĂNG NHẬP`; sai quá 5 lần/1 phút khóa 5 phút (`BR-AUTH-001`) kèm đếm ngược. | Yes      | Conditional | Default: ẩn (`•••`). Nút `👁` bật/tắt hiển thị; tự xóa khi khóa 5 phút.         |
| `CMP-01-04` | Checkbox`Ghi nhớ đăng nhập`           | Checkbox             | Boolean (`True`/`False`).                                                                                      | Yes      | No          | Default:`Unchecked`. Lưu phiên an toàn trên trình duyệt tin cậy.                      |
| `CMP-01-05` | Liên kết`Quên mật khẩu?`             | Link                 | Không kiểm tra đầu vào.                                                                                   | No       | No          | Mở hộp thoại`SCR-01B` nhận mã xác nhận qua Email HUST và đặt lại mật khẩu mới. |
| `CMP-01-06` | Nút`ĐĂNG NHẬP`                        | Button (Submit)      | Kiểm tra`CMP-01-02`, `CMP-01-03` và `BR-REG-005`; khóa 5 phút khi dính `BR-AUTH-001`.                     | No       | No          | Xác thực tài khoản sinh viên và điều hướng sang`SCR-02` hoặc `SCR-03`.            |
| `CMP-01-07` | Nút / Liên kết`Lịch đăng ký`       | Action Button / Link | Luôn khả dụng, không cần đăng nhập trước.                                                            | No       | No          | Mở`SCR-01C` xem bảng thời gian mở cổng (cả nút Header và link trong `ERR-AUTH-003`). |

![SCR-01C Bảng Lịch đăng ký](assets/SCR-01C.png)


| ID           | Component            | Type               | Validation                   | Editable | Required | Description                                                                     |
| ------------ | -------------------- | ------------------ | ---------------------------- | -------- | -------- | ------------------------------------------------------------------------------- |
| `CMP-01C-01` | Nút`Đóng` / `[X]` | Button (Secondary) | Không kiểm tra đầu vào. | No       | No       | Đóng`SCR-01C` và trả về `SCR-01` (hoặc `SCR-03` nếu mở từ bên trong). |

---

#### `US-02`: Khôi phục mật khẩu tài khoản sinh viên (`SCR-01B`)

- **Là một** Sinh viên HUST sử dụng tài khoản sinh viên (MSSV và mật khẩu riêng),
- **Tôi muốn** có chức năng "Quên mật khẩu" ngay trên màn hình đăng nhập để nhận mã xác nhận qua Email trường và đổi mật khẩu trực tiếp,
- **Để** tôi tự lấy lại quyền truy cập ngay lập tức mà không bị kẹt ngoài cổng đăng ký như hệ thống cũ.

**Acceptance Criteria:**

- **AC1: Gửi mã xác nhận và đổi mật khẩu thành công (Happy Path)**
  - **Given** Sinh viên đang ở hộp thoại `Quên mật khẩu` (`SCR-01B`)
  - **When** Sinh viên nhập MSSV hợp lệ, bấm `Gửi yêu cầu` để nhận mã xác nhận qua Email HUST (trong vòng `1 phút`)
  - **And** Nhập đúng `Mã xác nhận`, `Mật khẩu mới`, `Xác nhận mật khẩu mới` trùng khớp rồi bấm `Xác nhận đổi mật khẩu`
  - **Then** Hệ thống cập nhật mật khẩu mới cho tài khoản sinh viên, thông báo đổi mật khẩu thành công và cho phép quay lại `SCR-01` đăng nhập
- **AC2: Nhập MSSV không tồn tại trên hệ thống (Negative Path)**
  - **Given** Sinh viên đang ở hộp thoại `SCR-01B`
  - **When** Sinh viên nhập một MSSV không tồn tại trong dữ liệu nhà trường và bấm `Gửi yêu cầu`
  - **Then** Hệ thống hiển thị thông báo *"Không tìm thấy thông tin sinh viên tương ứng"* và không gửi email
- **AC3: Mã xác nhận sai hoặc đã hết hạn (Boundary)**
  - **Given** Sinh viên đã nhận mã xác nhận có thời hạn hiệu lực `15 phút`
  - **When** Sinh viên nhập sai mã hoặc nhập mã sau khi đã quá `15 phút` kể từ lúc gửi và bấm `Xác nhận đổi mật khẩu`
  - **Then** Hệ thống thông báo *"Mã xác nhận không hợp lệ hoặc đã hết hiệu lực, vui lòng yêu cầu cấp lại"* và không cho phép đổi mật khẩu
- **AC4: Mật khẩu mới và Xác nhận mật khẩu mới không trùng khớp (Negative Path)**
  - **Given** Sinh viên đã nhập MSSV và mã xác nhận hợp lệ
  - **When** Sinh viên nhập `Mật khẩu mới` và `Xác nhận mật khẩu mới` khác nhau rồi bấm `Xác nhận đổi mật khẩu`
  - **Then** Hệ thống giữ nguyên hộp thoại `SCR-01B` và báo lỗi *"Mật khẩu xác nhận không khớp, vui lòng kiểm tra lại"*

**Wireframe & Component Spec (`SCR-01B`):**

![SCR-01B Hộp thoại Quên mật khẩu](assets/SCR-01B.png)


| ID           | Component                                        | Type               | Validation                                                                                           | Editable | Required    | Description                                                                                |
| ------------ | ------------------------------------------------ | ------------------ | ---------------------------------------------------------------------------------------------------- | -------- | ----------- | ------------------------------------------------------------------------------------------ |
| `CMP-01B-01` | Ô nhập`Mã số sinh viên (MSSV)`              | Text Input         | Cắt khoảng trắng đầu/cuối; kiểm tra tồn tại trong dữ liệu SV.                             | Yes      | Yes         | Default: trống (`Nhập MSSV`). Tra cứu Email HUST gắn với sinh viên.                  |
| `CMP-01B-02` | Ô nhập`Mã xác nhận`                         | Text Input         | Cắt khoảng trắng; khớp mã đã gửi về Email HUST & còn hạn`15 phút`.                       | Yes      | Conditional | Default: trống (`Nhập mã xác nhận từ Email HUST`).                                   |
| `CMP-01B-03` | Ô nhập`Mật khẩu mới` + nút `👁`            | Password Input     | Không được rỗng khi bấm`Xác nhận đổi mật khẩu`.                                          | Yes      | Conditional | Default: ẩn (`•••`). Nút `👁` bật/tắt hiển thị mật khẩu mới.                   |
| `CMP-01B-04` | Ô nhập`Xác nhận mật khẩu mới` + nút `👁` | Password Input     | Không được rỗng; phải trùng khớp với`CMP-01B-03`.                                           | Yes      | Conditional | Default: ẩn (`•••`). Nút `👁` bật/tắt hiển thị mật khẩu xác nhận.             |
| `CMP-01B-05` | Nút`Quay lại` / `[X]`                          | Button (Secondary) | Không kiểm tra đầu vào.                                                                         | No       | No          | Đóng hộp thoại`SCR-01B` và quay về `SCR-01`.                                         |
| `CMP-01B-06` | Nút`Gửi yêu cầu`                             | Button (Secondary) | Yêu cầu`CMP-01B-01` không rỗng; nếu MSSV không tồn tại thì báo lỗi và không gửi email. | No       | No          | Gửi mã xác nhận (hiệu lực`15 phút`) về Email HUST chính chủ trong vòng 1 phút. |
| `CMP-01B-07` | Nút`Xác nhận đổi mật khẩu`                | Button (Primary)   | Đủ`CMP-01B-01..04` hợp lệ, mã đúng & còn hạn, 2 ô mật khẩu trùng khớp.                 | No       | No          | Cập nhật mật khẩu mới cho tài khoản sinh viên và quay lại`SCR-01` đăng nhập.  |

---

#### `US-03`: Xếp hàng minh bạch qua Phòng chờ ảo giờ cao điểm (`SCR-02`)

- **Là một** Sinh viên HUST truy cập cổng ĐKTC vào khung giờ cao điểm mở đăng ký,
- **Tôi muốn** được hệ thống đưa vào Phòng chờ ảo hiển thị rõ vị trí và thời gian chờ ước tính,
- **Để** tôi yên tâm chờ đến lượt tự động vào trang đăng ký mà không bị sập trang hay phải tải lại trang liên tục.

**Acceptance Criteria:**

- **AC1: Vào Phòng chờ ảo và tự động chuyển hướng khi đến lượt (Happy Path)**
  - **Given** Cổng ĐKTC đang có lượng truy cập đồng thời vượt ngưỡng cho phép
  - **When** Sinh viên đăng nhập thành công
  - **Then** Hệ thống đưa Sinh viên vào `SCR-02`, hiển thị số thứ tự hiện tại và thời gian chờ ước tính
  - **And** Tự động chuyển Sinh viên vào `SCR-03` ngay khi đến lượt mà không cần thao tác tải lại trang
- **AC2: Bảo lưu vị trí khi mất kết nối mạng tạm thời (Negative Path)**
  - **Given** Sinh viên đang giữ vị trí xếp hàng hợp lệ trong Phòng chờ ảo
  - **When** Kết nối mạng của Sinh viên bị gián đoạn trong `< 2 phút` rồi kết nối lại
  - **Then** Hệ thống vẫn giữ nguyên lượt xếp hàng của Sinh viên và tiếp tục đếm ngược từ vị trí hiện tại
- **AC3: Tải lại trang khi đang xếp hàng (Boundary)**
  - **Given** Sinh viên đang ở vị trí số 50 trong Phòng chờ ảo
  - **When** Sinh viên bấm tải lại trang trình duyệt (`F5`)
  - **Then** Hệ thống nhận diện đúng phiên xếp hàng của Sinh viên và giữ nguyên vị trí thay vì đẩy xuống cuối hàng

**Wireframe (`SCR-02` — màn hình chỉ đọc, không có component tương tác):**

![SCR-02 Phòng chờ ảo](assets/SCR-02.png)

---

### EPIC-02: Tìm kiếm, Theo dõi & Xếp Thời khóa biểu

> **Không gian làm việc chính (`SCR-03`):** Các Story `US-04`, `US-05`, `US-06`, `US-08`, `US-10` đều vận hành trực tiếp trên màn hình 2 cột `SCR-03` (kèm các màn hình phụ `SCR-03B`, `SCR-03C`, `SCR-04A`, `SCR-04B`).

![SCR-03 Không gian Đăng ký Hợp nhất](assets/SCR-03.png)

#### `US-04`: Tìm kiếm lớp mở thông minh, Drop list kỳ tới, Toàn bộ lớp mở & Ghim tối đa 3 lớp (`SCR-03`, `SCR-03C`)

- **Là một** Sinh viên HUST đang tìm môn học để đăng ký,
- **Tôi muốn** chọn nhanh học phần từ Drop list kỳ tới, tìm kiếm thông minh, duyệt Toàn bộ lớp mở và Ghim tối đa 3 lớp lên đầu kết quả tìm kiếm,
- **Để** tôi tìm thấy đúng lớp trong vài giây mà không phải gõ lại mã môn hay mất dấu lớp đang theo dõi sĩ số.

**Acceptance Criteria:**

- **AC1: Gợi ý tự động, tìm gần đúng và lưu lịch sử tìm kiếm (Happy Path)**
  - **Given** Sinh viên đang ở màn hình `SCR-03`
  - **When** Sinh viên gõ tên môn gần đúng/không dấu (ví dụ: `"giai tich"`) hoặc mã học phần (`"MI1111"`) và chọn kết quả
  - **Then** Hệ thống hiển thị danh sách gợi ý khớp từ khóa trong `< 0,5 giây` kèm sĩ số cập nhật mới nhất (độ trễ `<= 5 giây`)
  - **And** Lưu từ khóa vừa chọn vào danh sách *Tìm kiếm gần đây* (tối đa `10 từ khóa` gần nhất)
- **AC2: Không tìm thấy lớp học phần phù hợp (Negative Path)**
  - **Given** Sinh viên đang ở ô tìm kiếm lớp mở trên `SCR-03`
  - **When** Sinh viên nhập từ khóa không khớp với bất kỳ lớp nào đang mở trong kỳ
  - **Then** Hệ thống hiển thị thông báo *"Không tìm thấy lớp học phần phù hợp trong kỳ này"* kèm gợi ý xóa bộ lọc
- **AC3: Dán mã lớp có khoảng trắng thừa ở hai đầu (Boundary)**
  - **Given** Sinh viên copy một mã lớp bị dính dấu cách ở đầu hoặc cuối (ví dụ: `" 103266 "`)
  - **When** Sinh viên dán vào ô tìm kiếm và bấm `Tìm`
  - **Then** Hệ thống tự động loại bỏ khoảng trắng thừa ở hai đầu chuỗi và trả về chính xác lớp `"103266"`
- **AC4: Chọn nhanh từ Drop list Học phần đã đăng ký kỳ tới (Happy Path)**
  - **Given** Sinh viên đã đăng ký nguyện vọng một số học phần ở tuần 3–4 kỳ trước và đang ở `SCR-03`
  - **When** Sinh viên click chọn một học phần trong Drop list `Học phần đã đăng ký kỳ tới` (ví dụ: `IT3080`)
  - **Then** Hệ thống tự động điền mã học phần vào ô tìm kiếm và hiển thị ngay danh sách lớp mở tương ứng mà không cần gõ tay
- **AC5: Ghim và Bỏ ghim lớp quan tâm cố định đầu bảng (Boundary — Tối đa 3 lớp, gồm cả lớp đầy)**
  - **Given** Sinh viên đang xem danh sách lớp mở (gồm cả lớp còn chỗ và lớp `Đã đầy`) và hiện đã ghim `3/3` lớp
  - **When** Sinh viên bấm nút `[📌 Ghim]` trên một lớp thứ 4 (dù còn chỗ hay đã đầy)
  - **Then** Hệ thống chặn thao tác ghim thêm và ghi cảnh báo *"Chỉ được ghim tối đa 3 lớp"* vào `Nhật ký thông báo & Lịch sử thao tác` (màu Vàng cam `#B45309`)
  - **And** Khi bấm `[Bỏ 📌]` trên lớp đang ghim, hệ thống gỡ lớp khỏi khối ghim đầu bảng và giảm bộ đếm `N/3`
- **AC6: Duyệt toàn bộ lớp mở kèm tìm kiếm nhanh và bộ lọc trên `SCR-03C` (Happy Path)**
  - **Given** Sinh viên đang ở `SCR-03`
  - **When** Sinh viên bấm tab `📋 Toàn bộ lớp mở`, chọn bộ lọc (Đơn vị quản lý, Loại lớp, Trạng thái, Chỉ hiện lớp còn chỗ) hoặc gõ từ khóa vào thanh tìm kiếm nhanh rồi bấm `Tìm`
  - **Then** Hệ thống hiển thị danh sách lớp mở khớp điều kiện với dòng tiêu đề cột cố định (Sticky Header), hiện rõ `Mã lớp kèm` và lịch học
  - **And** Cho phép bấm `[+ Thêm]`, `[📌 Ghim]` / `[Bỏ 📌]`, hoặc `[🔔 Alarm]` / `[Tắt 🔔]` trực tiếp tại từng dòng

![SCR-03C Chế độ Toàn bộ lớp mở](assets/SCR-03C.png)


| ID           | Component (`SCR-03C`)                                                         | Type                   | Validation                                                                                 | Editable | Required | Description                                                                               |
| ------------ | ----------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------ | -------- | -------- | ----------------------------------------------------------------------------------------- |
| `CMP-03C-01` | Thanh bộ lọc nhanh (`Đơn vị`, `Loại lớp`, `Trạng thái`, `Còn chỗ`) | Filter Bar + Dropdowns | Lọc trực tiếp danh sách lớp mở kỳ hiện tại; cập nhật tức thời.                | Yes      | No       | Default:`Tất cả`, checkbox `Còn chỗ` bỏ chọn.                                       |
| `CMP-03C-02` | Nút`[+ Thêm]` (từng dòng)                                                 | Action Button          | Chỉ kích hoạt khi lớp`Đăng ký chính thức` và còn chỗ; check `BR-REG-001..003`. | No       | No       | Thêm lớp (kèm lớp kèm) vào Giỏ & Lưới TKB trên`SCR-03` và ghi Nhật ký.       |
| `CMP-03C-03` | Nút`[🔔 Alarm]` / `[Tắt 🔔]` (từng dòng)                                  | Action Button          | Chỉ hiển thị trên các lớp đang ở trạng thái`[Đầy]`.                            | No       | No       | Bật hoặc tắt theo dõi Alarm qua Email HUST và ghi Nhật ký.                         |
| `CMP-03C-04` | Nút`[📌 Ghim]` / `[Bỏ 📌]` (từng dòng)                                    | Action Button          | Tối đa 3 lớp toàn hệ thống;**cho phép ghim cả lớp đầy**.                        | No       | No       | Ghim hoặc bỏ ghim lớp lên đầu bảng kết quả tìm kiếm`SCR-03` và ghi Nhật ký. |
| `CMP-03C-05` | Nút`Quay lại Tìm kiếm` / `[X]`                                            | Button (Secondary)     | Không kiểm tra đầu vào.                                                               | No       | No       | Đóng chế độ toàn bộ lớp mở và quay lại`SCR-03`.                                |
| `CMP-03C-06` | Ô nhập`Tìm kiếm nhanh` trong danh sách                                   | Search Input           | Tự cắt khoảng trắng; tìm gần đúng/không dấu theo Mã lớp, Mã HP, Tên HP.      | Yes      | No       | Default: trống. Kết hợp đồng thời với`CMP-03C-01`.                                 |
| `CMP-03C-07` | Nút`Tìm`                                                                    | Action Button          | Kích hoạt truy vấn theo từ khóa tại`CMP-03C-06` (`Enter` hoặc click).               | No       | No       | Thực thi tìm kiếm nhanh trên danh sách toàn bộ lớp mở.                           |

---

#### `US-05`: Bật Alarm nhận thông báo Email HUST khi lớp đầy có chỗ trống (`SCR-03`, `SCR-03B`)

- **Là một** Sinh viên HUST muốn đăng ký một lớp học phần nhưng lớp đó đã hết sĩ số tối đa,
- **Tôi muốn** thêm mã lớp đã đầy đó vào danh sách **Alarm** theo dõi,
- **Để** ngay khi có sinh viên khác hủy lớp tạo ra chỗ trống, hệ thống gửi thông báo về Email HUST của tôi để tôi kịp thời vào đăng ký.

**Acceptance Criteria:**

- **AC1: Bật Alarm cho lớp đã đầy và nhận Email khi có chỗ trống (Happy Path)**
  - **Given** Lớp `145310` đang ở trạng thái `[Đầy]` (`60/60`)
  - **When** Sinh viên bấm nút `[🔔 Alarm]` tại dòng lớp `145310`, và sau đó có một sinh viên khác hủy lớp khiến sĩ số giảm xuống `59/60`
  - **Then** Lớp `145310` được lưu vào tab `Alarm` (`SCR-03B`) gắn với MSSV và ghi nhận vào `Nhật ký thông báo` (màu Xanh dương `#1D4ED8`)
  - **And** Hệ thống tự động gửi Email thông báo *"Lớp 145310 hiện có chỗ trống"* về địa chỉ Email HUST của sinh viên *(lưu ý: Alarm chỉ gửi Email, không tự động giữ chỗ hay đăng ký hộ)*
- **AC2: Tắt Alarm khỏi danh sách theo dõi (Happy Path)**
  - **Given** Sinh viên đã bật Alarm cho lớp `145310`
  - **When** Sinh viên bấm nút `[Tắt 🔔]` (trên `SCR-03` / `SCR-03B`) hoặc đăng ký thành công một lớp khác cùng học phần
  - **Then** Hệ thống gỡ lớp `145310` khỏi danh sách theo dõi và ngừng gửi email cảnh báo cho lớp này
- **AC3: Không hiển thị nút Alarm cho lớp vẫn còn chỗ trống (Boundary)**
  - **Given** Lớp `145201` hiện có sĩ số `45/60` (vẫn còn chỗ trống)
  - **When** Sinh viên xem dòng lớp `145201` trên bảng kết quả tìm kiếm
  - **Then** Hệ thống chỉ hiển thị nút `[+ Thêm]` và `[📌 Ghim]` (hoặc `[Bỏ 📌]`), không hiển thị nút `[🔔 Alarm]`

![SCR-03B Cửa sổ Alarm](assets/SCR-03B.png)


| ID           | Component (`SCR-03B`) | Type               | Validation                                                                            | Editable | Required | Description                                                                                                                           |
| ------------ | --------------------- | ------------------ | ------------------------------------------------------------------------------------- | -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `CMP-03B-01` | Nút`[+ Thêm]`       | Action Button      | Chỉ kích hoạt khi`sĩ số hiện tại < sĩ số tối đa`; check `BR-REG-001..003`. | No       | No       | Khi lớp có chỗ trống (`59/60`), thêm trực tiếp vào Giỏ & Lưới TKB của `SCR-03`.                                           |
| `CMP-03B-02` | Nút`[Tắt 🔔]`       | Secondary Button   | Không kiểm tra điều kiện.                                                        | No       | No       | Gỡ lớp khỏi danh sách theo dõi Alarm và ngừng gửi Email cảnh báo (cũng tự tắt khi ĐK thành công lớp khác cùng HP). |
| `CMP-03B-03` | Nút`Đóng` / `[X]`  | Button (Secondary) | Không kiểm tra đầu vào.                                                          | No       | No       | Đóng cửa sổ Alarm và quay về`SCR-03`.                                                                                           |

---

#### `US-06`: Thêm lớp vào Thời khóa biểu nháp và kiểm tra điều kiện (`SCR-03`)

- **Là một** Sinh viên HUST đang sắp xếp lịch học trên cổng ĐKTC,
- **Tôi muốn** khi thêm một lớp vào Thời khóa biểu nháp, hệ thống tự động ghép lớp kèm (LT/BT) nếu có và kiểm tra ngay trùng lịch cũng như giới hạn tín chỉ,
- **Để** tôi phát hiện ngay xung đột lịch học và không bị sót lớp bài tập đi kèm trước khi bấm gửi đăng ký.

**Acceptance Criteria:**

- **AC1: Tự động ghép lớp kèm và hiển thị hợp lệ trên Thời khóa biểu nháp (Happy Path — `BR-REG-002`)**
  - **Given** Sinh viên đang ở `SCR-03` và tổng tín chỉ hiện tại chưa đạt giới hạn tối đa
  - **When** Sinh viên bấm `[+ Thêm]` lớp bài tập `"103268"` có khai báo lớp lý thuyết đi kèm `"103266"`
  - **Then** Hệ thống thông báo ghép cặp bắt buộc và tự động đưa cả 2 lớp (`"103268"` và `"103266"`) vào Giỏ & Lưới TKB theo đúng Thứ/Tiết học
- **AC2: Cảnh báo khi lớp mới bị trùng lịch học (Negative Path — `BR-REG-003`)**
  - **Given** Lưới TKB nháp của Sinh viên đã có lớp học vào sáng Thứ 3 (`09:20–11:45`)
  - **When** Sinh viên thêm một lớp mới cũng trùng Thứ, Thời gian học và Tuần học
  - **Then** Hệ thống đánh dấu xung đột trên Lưới TKB và báo `ERR-REG-003` (*"Trùng lịch với lớp [Mã lớp] vào Thứ 3..."*)
  - **And** Không cho phép bấm gửi đăng ký chính thức cho đến khi Sinh viên xóa/bỏ bớt lớp trùng khỏi Giỏ
- **AC3: Chặn khi vượt quá giới hạn số tín chỉ tối đa (Boundary — `BR-REG-001`)**
  - **Given** Sinh viên đang có tổng cộng `6 tín chỉ` trong kỳ hè (giới hạn tối đa là `8 tín chỉ`)
  - **When** Sinh viên chọn thêm một học phần mới có `3 tín chỉ` (tổng thành `9 tín chỉ`)
  - **Then** Hệ thống từ chối thêm vào Giỏ và báo `ERR-REG-002` (*"Vượt quá giới hạn tín chỉ tối đa của đợt đăng ký"*)

---

#### `US-07`: Nhập nhanh danh sách nhiều mã lớp cùng lúc (`SCR-04A`)

- **Là một** Sinh viên HUST đã ghi chú sẵn các mã lớp muốn học,
- **Tôi muốn** dán hoặc nhập cùng lúc nhiều mã lớp thay vì nhập từng mã một,
- **Để** tôi đưa nhanh toàn bộ kế hoạch học tập vào kiểm tra mà không tốn thời gian lặp lại thao tác.

**Acceptance Criteria:**

- **AC1: Nhập đồng thời nhiều mã lớp hợp lệ (Happy Path)**
  - **Given** Sinh viên mở hộp thoại `Nhập nhanh` (`SCR-04A`)
  - **When** Sinh viên dán danh sách 4 mã lớp hợp lệ (cách nhau bằng dấu phẩy hoặc xuống dòng; khuyến nghị tối đa `15 mã lớp/lần`) và bấm `Thêm vào Giỏ (N)`
  - **Then** Hệ thống kiểm tra đủ điều kiện từng lớp (`BR-REG-001`..`003`) và đưa cả 4 lớp lên Giỏ & Lưới TKB nháp
- **AC2: Danh sách nhập vào có lẫn mã lớp không tồn tại hoặc sai định dạng (Negative Path)**
  - **Given** Sinh viên dán danh sách gồm 3 mã lớp đúng và 1 mã lớp không tồn tại (`"999999"`)
  - **When** Sinh viên bấm `Thêm vào Giỏ (N)`
  - **Then** Hệ thống vẫn đưa 3 mã lớp hợp lệ vào Giỏ & Lưới TKB nháp
  - **And** Báo rõ *"Mã lớp 999999 không tồn tại hoặc không mở trong kỳ"*
- **AC3: Danh sách nhập vào có chứa khoảng trắng thừa hoặc mã trùng lặp (Boundary)**
  - **Given** Sinh viên dán danh sách có khoảng trắng thừa và lặp lại 1 mã lớp 2 lần (ví dụ: `" 103266 , 103266 , 103270 "`)
  - **When** Sinh viên bấm `Thêm vào Giỏ (N)`
  - **Then** Hệ thống tự động loại bỏ khoảng trắng thừa, bỏ mã trùng lặp và chỉ thêm mỗi mã lớp hợp lệ 1 lần

![SCR-04A Hộp thoại Nhập nhanh](assets/SCR-04A.png)


| ID           | Component (`SCR-04A`)        | Type               | Validation                                                                                                                | Editable | Required | Description                                                                                        |
| ------------ | ---------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------- | -------- | -------- | -------------------------------------------------------------------------------------------------- |
| `CMP-04A-01` | Ô nhập danh sách mã lớp | Textarea           | Tách mã bằng`,` hoặc xuống dòng; trim khoảng trắng, bỏ rỗng & mã trùng lặp (khuyến nghị `<= 15 mã/lần`). | Yes      | Yes      | Default: trống (`Ví dụ: 145201, 145405`). Dán hàng loạt mã lớp.                            |
| `CMP-04A-02` | Nút`Đóng` / `[X]`         | Button (Secondary) | Không kiểm tra đầu vào.                                                                                              | No       | No       | Đóng hộp thoại và quay về`SCR-03` không thay đổi Giỏ.                                    |
| `CMP-04A-03` | Nút`Thêm vào Giỏ (N)`    | Button (Primary)   | Kiểm tra từng mã theo`BR-REG-001`..`003`.                                                                              | No       | No       | Hiển thị động số mã hợp lệ`(N)`; thêm lớp hợp lệ vào Giỏ & báo lỗi riêng mã sai. |

---

### EPIC-03: Xác nhận, Điều chỉnh & Xuất Thời khóa biểu

#### `US-08`: Xác nhận đăng ký hàng loạt trong 1 bước (`SCR-03`)

- **Là một** Sinh viên HUST đã hoàn tất xếp các lớp hợp lệ trên Thời khóa biểu nháp,
- **Tôi muốn** bấm xác nhận đăng ký một lần duy nhất cho toàn bộ danh sách lớp và các môn còn chỗ vẫn được ghi nhận thành công dù có môn khác vừa hết suất,
- **Để** tôi không gặp rủi ro quên bấm gửi cuối trang hay bị mất toàn bộ kết quả chỉ vì một lớp hết chỗ.

**Acceptance Criteria:**

- **AC1: Đăng ký thành công toàn bộ các lớp hợp lệ trong 1 bước (Happy Path)**
  - **Given** Sinh viên có 4 lớp hợp lệ (không trùng lịch, đủ lớp kèm, trong giới hạn tín chỉ) ở trạng thái `Chờ gửi`
  - **When** Sinh viên bấm nút `★ XÁC NHẬN ĐĂNG KÝ (1 BƯỚC)`
  - **Then** Hệ thống xử lý và ghi nhận chính thức cả 4 lớp trong `< 1,5 giây`
  - **And** Cập nhật trạng thái `"Đã đăng ký"` trong bảng Giỏ & ghi kết quả thành công vào `Nhật ký thông báo & Lịch sử thao tác` (màu Xanh lá `#15803D`)
- **AC2: Một lớp vừa hết sĩ số ngay thời điểm bấm gửi — Partial Success (Negative Path — `BR-REG-004`)**
  - **Given** Sinh viên gửi đăng ký 3 lớp (Lớp A, Lớp B, Lớp C), trong đó Lớp B vừa đủ sĩ số tối đa từ người gửi trước
  - **When** Hệ thống hoàn tất xử lý lượt gửi
  - **Then** Lớp A và Lớp C vẫn được ghi nhận trạng thái `"Đã đăng ký"`
  - **And** Riêng Lớp B ghi nhận lỗi `ERR-REG-004` (*"Lớp B vừa đủ sĩ số, vui lòng chọn lớp khác"*) vào Nhật ký kèm gợi ý xem lớp khác cùng học phần
- **AC3: Khóa gửi/hủy đăng ký khi hết giờ kíp đăng ký (Boundary — `BR-REG-005`)**
  - **Given** Sinh viên đang ở `SCR-03` và đồng hồ hệ thống vừa chạm mốc đóng kíp (`14h00`)
  - **When** Sinh viên bấm nút `★ XÁC NHẬN ĐĂNG KÝ (1 BƯỚC)` hoặc `Hủy các lớp đã chọn`
  - **Then** Hệ thống chặn thao tác, báo `ERR-REG-005` kèm khung giờ kíp tiếp theo theo `Lịch đăng ký` (`SCR-01C`) và vô hiệu hóa nút gửi/hủy
- **AC4: Một lớp trong cặp lớp kèm vừa hết sĩ số (Boundary — `BR-REG-002`)**
  - **Given** Sinh viên gửi đăng ký cặp lớp kèm (Lớp LT `103266` và Lớp BT `103268`) và Lớp BT `103268` vừa hết sĩ số đúng lúc gửi
  - **When** Hệ thống xử lý giao dịch
  - **Then** Hệ thống từ chối cả cặp (`103266` và `103268`) và thông báo lý do để tránh đăng ký thiếu lớp kèm

---

#### `US-09`: Hủy nhiều lớp học phần đã đăng ký cùng lúc (`SCR-04B`)

- **Là một** Sinh viên HUST đang điều chỉnh thời khóa biểu trong đợt đăng ký,
- **Tôi muốn** chọn nhiều lớp đã đăng ký để hủy cùng lúc kèm bước xác nhận lại,
- **Để** tôi thay đổi kế hoạch học tập nhanh chóng mà không lo xóa nhầm lớp do bấm trượt.

**Acceptance Criteria:**

- **AC1: Hủy thành công nhiều lớp đã chọn sau khi xác nhận (Happy Path)**
  - **Given** Sinh viên đang ở bảng Giỏ & Lớp đã đăng ký trong thời gian cho phép điều chỉnh (`BR-REG-005`)
  - **When** Sinh viên tích chọn 2 lớp `Đã đăng ký`, bấm `Hủy các lớp đã chọn` và bấm `Đồng ý hủy` trên hộp thoại `SCR-04B`
  - **Then** Hệ thống hủy cả 2 lớp trong `< 2 giây`, cộng trả sĩ số, giảm tổng tín chỉ, xóa khỏi Lưới TKB và ghi Nhật ký
  - **And** Nếu chỉ chọn lớp `Chờ gửi` / `Cảnh báo xung đột`, hệ thống xóa ngay khỏi Giỏ nháp & Lưới TKB mà không cần mở `SCR-04B`
- **AC2: Sinh viên hủy bỏ thao tác khi thấy hộp thoại xác nhận (Negative Path)**
  - **Given** Sinh viên đã chọn 1 lớp `Đã đăng ký` và bấm `Hủy các lớp đã chọn`
  - **When** Hộp thoại `SCR-04B` hiển thị và Sinh viên bấm `Giữ lại` (hoặc `[X]`)
  - **Then** Hệ thống đóng hộp thoại và giữ nguyên trạng thái đã đăng ký của lớp đó
- **AC3: Hủy lớp thuộc một cặp lớp kèm (Boundary — `BR-REG-002`)**
  - **Given** Sinh viên đã đăng ký cặp lớp kèm (`103266` - LT và `103268` - BT)
  - **When** Sinh viên chọn hủy lớp `103266` và bấm `Hủy các lớp đã chọn`
  - **Then** Hộp thoại `SCR-04B` cảnh báo rõ *"Lớp 103268 đi kèm sẽ được hủy cùng lúc"* trước khi Sinh viên xác nhận

![SCR-04B Hộp thoại Xác nhận Hủy nhiều lớp](assets/SCR-04B.png)


| ID           | Component (`SCR-04B`)   | Type               | Validation                                                                 | Editable | Required | Description                                                                                          |
| ------------ | ----------------------- | ------------------ | -------------------------------------------------------------------------- | -------- | -------- | ---------------------------------------------------------------------------------------------------- |
| `CMP-04B-01` | Nút`Giữ lại` / `[X]` | Button (Secondary) | Không kiểm tra đầu vào.                                               | No       | No       | Hủy thao tác, giữ nguyên các lớp đã đăng ký và quay lại`SCR-03`.                        |
| `CMP-04B-02` | Nút`Đồng ý hủy`    | Button (Danger)    | Kiểm tra lại khung giờ hợp lệ theo`BR-REG-005` trước khi thực thi. | No       | No       | Hủy đồng loạt các lớp đã chọn (kèm lớp kèm), hoàn trả sĩ số & cập nhật Lưới TKB. |

---

#### `US-10`: Tải xuống Thời khóa biểu trực quan dạng ảnh (`.PNG`) (`SCR-03`)

- **Là một** Sinh viên HUST đã đăng ký học phần thành công,
- **Tôi muốn** xem thời khóa biểu trên lưới 6 cột (`Thứ 2`–`Thứ 7`, tách rõ Sáng/Chiều và phân biệt rõ `Lớp thí nghiệm`) và bấm nút tải xuống thành 1 file ảnh `.PNG`,
- **Để** tôi lưu ngay vào điện thoại hoặc máy tính để tra cứu lịch học hàng ngày mà không cần đăng nhập lại hệ thống hay chụp màn hình thủ công.

**Acceptance Criteria:**

- **AC1: Hiển thị lưới TKB trực quan và tải xuống ảnh `.PNG` đầy đủ (Happy Path)**
  - **Given** Sinh viên đã đăng ký thành công ít nhất `01` lớp và đang xem Lưới TKB 6 cột (`Thứ 2`–`Thứ 7`, tách thanh `Nghỉ trưa`, phân biệt `LT/BT` và `Lớp thí nghiệm` với hậu tố `// Lớp thí nghiệm`, mỗi thẻ đủ 2 dòng: `[Giờ] • [Phòng]` và `[Mã lớp] ([Tên HP] [Loại lớp])`)
  - **When** Sinh viên bấm nút `↓ Tải ảnh TKB .PNG` ở góc trên bên phải khối Thời khóa biểu
  - **Then** Hệ thống kết xuất toàn bộ lưới TKB thành file ảnh `.PNG` rõ nét trong `< 2 giây`
  - **And** Trình duyệt tự động tải về với tên chuẩn `TKB_HUST_[HocKy]_[MSSV].png`
- **AC2: Thời khóa biểu chưa có lớp nào được đăng ký (Negative Path)**
  - **Given** Sinh viên chưa có lớp học phần nào trên Lưới TKB
  - **When** Sinh viên xem hoặc bấm nút `↓ Tải ảnh TKB .PNG`
  - **Then** Nút ở trạng thái vô hiệu hóa hoặc hiển thị thông báo *"Chưa có lớp học phần nào để tải xuống"*
- **AC3: Lưới TKB có nhiều ca học kéo dài từ sáng sớm đến cuối chiều trên màn hình nhỏ (Boundary)**
  - **Given** Sinh viên có lịch học dày đặc cả ca Sáng lẫn ca Chiều trên màn hình nhỏ có thanh cuộn
  - **When** Sinh viên bấm nút `↓ Tải ảnh TKB .PNG`
  - **Then** File ảnh `.PNG` xuất ra vẫn chứa đầy đủ toàn bộ 6 cột và cả hai buổi Sáng/Chiều mà không bị cắt khuất bởi khung cuộn màn hình

---

### Bảng Thành phần Tương tác & Quy tắc Nhật ký tại `SCR-03`


| ID          | Component                                      | Type                | Validation                                                                                                    | Editable | Required | Description                                                                                                                  |
| ----------- | ---------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------- | -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `CMP-03-01` | Nút`Thoát` (trên Header)                    | Button (Secondary)  | Xác nhận kết thúc phiên làm việc hiện tại.                                                           | No       | No       | Đăng xuất khỏi cổng ĐKTC và quay về`SCR-01`.                                                                         |
| `CMP-03-02` | Tab`Tìm kiếm lớp mở`                       | Tab (Active)        | Luôn khả dụng khi đang ở tab khác.                                                                      | No       | No       | Chuyển về giao diện tìm kiếm lớp mở chính (`SCR-03`).                                                                |
| `CMP-03-03` | Tab / Nút nổi bật`📋 Toàn bộ lớp mở`    | Tab / Action Button | Luôn khả dụng khi đang ở`SCR-03`.                                                                        | No       | No       | Mở chế độ`SCR-03C` duyệt toàn bộ danh sách lớp mở trong kỳ.                                                       |
| `CMP-03-04` | Tab / Nút`Nhập nhanh`                        | Tab / Action Button | Khả dụng trong khung giờ đăng ký (`BR-REG-005`).                                                        | No       | No       | Mở hộp thoại`SCR-04A` để dán/nhập nhanh nhiều mã lớp cùng lúc.                                                   |
| `CMP-03-05` | Tab`🔔 Alarm (N)`                              | Tab / Action Button | Hiển thị số lớp đang theo dõi`(N)`; luôn khả dụng.                                                   | No       | No       | Mở cửa sổ`SCR-03B` xem hướng dẫn và quản lý danh sách lớp Alarm.                                                  |
| `CMP-03-06` | Drop list`Học phần đã đăng ký kỳ tới` | Dropdown Select     | Chỉ nạp HP đã ĐK nguyện vọng từ tuần 3–4 kỳ trước.                                               | Yes      | No       | Click chọn để tự động điền mã HP vào`CMP-03-07` và chạy tìm kiếm ngay.                                         |
| `CMP-03-07` | Ô nhập`Tìm kiếm thông minh`               | Search Input        | Tự cắt khoảng trắng; hỗ trợ gõ không dấu; gợi ý`< 0,5s`.                                           | Yes      | No       | Default: trống (`Nhập mã HP, tên môn, mã lớp...`).                                                                    |
| `CMP-03-08` | Nút`Tìm`                                     | Action Button       | Kích hoạt truy vấn theo từ khóa tại`CMP-03-07` (`Enter` hoặc click).                                   | No       | No       | Thực thi tìm kiếm lớp mở và cập nhật bảng kết quả (giữ khối ghim đầu bảng).                                  |
| `CMP-03-09` | Danh sách`Tìm kiếm gần đây`              | Clickable Chips     | Lưu tối đa 10 từ khóa gần nhất theo tài khoản SV.                                                    | No       | No       | Default: ẩn nếu chưa có lịch sử. Click chip để điền lại và tìm ngay.                                            |
| `CMP-03-10` | Nút`[+ Thêm]`                                | Action Button       | Chặn khi hết sĩ số (`ERR-REG-001`) hoặc vượt TC (`ERR-REG-002`).                                       | No       | No       | Đưa lớp (và tự ghép lớp kèm`BR-REG-002`) vào Giỏ & Lưới TKB, ghi Nhật ký.                                      |
| `CMP-03-11` | Nút`[📌 Ghim]`                                | Action Button       | Tối đa 3 lớp (`N/3`); **cho phép ghim cả lớp đầy**; quá 3 lớp báo cảnh báo.                      | No       | No       | Ghim lớp lên đầu bảng kết quả tìm kiếm để theo dõi sĩ số nhanh.                                                |
| `CMP-03-12` | Nút`[Bỏ 📌]`                                 | Action Button       | Chỉ hiển thị trên các lớp đang ở trạng thái đã ghim.                                              | No       | No       | Gỡ lớp khỏi khối ghim đầu bảng, giảm bộ đếm và ghi Nhật ký thao tác.                                          |
| `CMP-03-13` | Nút`[🔔 Alarm]`                               | Action Button       | Chỉ hiển thị trên các lớp đang ở trạng thái`[Đầy]`.                                               | No       | No       | Thêm lớp vào`Alarm (N)` (`SCR-03B`) để gửi Email HUST khi có chỗ trống.                                             |
| `CMP-03-14` | Nút`[Tắt 🔔]`                                | Action Button       | Chỉ hiển thị trên các lớp đã bật Alarm.                                                              | No       | No       | Hủy theo dõi Alarm cho lớp đó, ngừng gửi Email và ghi Nhật ký (tự tắt khi ĐK thành công lớp khác cùng HP). |
| `CMP-03-15` | Checkbox chọn lớp trong bảng Giỏ           | Checkbox            | Kiểm tra điều kiện hợp lệ từng dòng.                                                                  | Yes      | No       | Default: bỏ trống. Tích chọn các lớp để thực hiện hủy/xóa hàng loạt.                                           |
| `CMP-03-16` | Nút`Tải ảnh TKB .PNG`                       | Export Button       | Khả dụng khi Lưới TKB có`>= 1` lớp (trống thì vô hiệu hóa / báo lỗi); xuất đủ Sáng & Chiều. | No       | No       | Tải về tệp`TKB_HUST_[HocKy]_[MSSV].png` trong `< 2 giây` và ghi Nhật ký.                                              |
| `CMP-03-17` | Nút`Hủy các lớp đã chọn`                | Danger Button       | Khả dụng khi có`>= 1` lớp được chọn (lớp `Đã đăng ký` cần trong khung giờ `BR-REG-005`).      | No       | No       | Xóa ngay nếu chỉ chọn`Chờ gửi`/`Cảnh báo xung đột`; mở `SCR-04B` nếu có lớp `Đã đăng ký`.                 |
| `CMP-03-18` | Nút`★ XÁC NHẬN ĐĂNG KÝ (1 BƯỚC)`      | Primary Button      | Vô hiệu hóa khi Giỏ`Chờ gửi` rỗng, có xung đột, hoặc ngoài khung giờ.                            | No       | No       | Gửi toàn bộ Giỏ`Chờ gửi` theo `BR-REG-004` (`Partial Success`) & ghi Nhật ký.                                        |

**Quy định 4 màu `NHẬT KÝ THÔNG BÁO & LỊCH SỬ THAO TÁC`:**


| Loại thông báo                 | Màu chữ quy định         | Trường hợp áp dụng                                                                                                        | Ví dụ                                                      |
| --------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| **Thành công (Success)**        | **Xanh lá** (`#15803D`)     | Đăng ký thành công, Hủy lớp thành công, Tải ảnh TKB`.PNG`                                                           | `[16:02:17] Đăng ký thành công 2 lớp: 145201, 145202.` |
| **Lỗi (Error)**                  | **Đỏ** (`#B42318`)         | Hết sĩ số (`ERR-REG-001`/`004`), Vượt TC (`ERR-REG-002`), Trùng lịch (`ERR-REG-003`), Ngoài khung giờ (`ERR-REG-005`) | `[16:02:15] ERR-REG-004: Lớp 145310 vừa đủ sĩ số.`     |
| **Cảnh báo (Warning)**          | **Vàng cam** (`#B45309`)    | Chạm giới hạn`Đã ghim 3/3 lớp`, Cảnh báo hủy kèm lớp BT                                                             | `[16:01:50] Đã đạt giới hạn ghim tối đa 3/3 lớp.`   |
| **Thông tin / Lịch sử (Info)** | **Xanh dương** (`#1D4ED8`) | Thêm vào Giỏ, Bật/Tắt Alarm, Ghim/Bỏ ghim lớp                                                                           | `[16:02:10] Đã bật Alarm lớp 145310.`                    |
