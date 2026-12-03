# Tài liệu Đặc tả Chức năng (Functional Specification — FS)

## Dự án: Cải tiến Hệ thống Đăng ký Tín chỉ Sinh viên — Đại học Bách khoa Hà Nội (HUST)


| Thuộc tính            | Thông tin                                                                                                                                                                                                                                   |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mã tài liệu**      | `FS-HUST-REG-001`                                                                                                                                                                                                                            |
| **Phiên bản**         | `v0.1.0 (Bản khởi tạo để duyệt)`                                                                                                                                                                                                       |
| **Ngày lập**          | `2026-12-03`                                                                                                                                                                                                                                 |
| **Chuẩn cấu trúc**   | FS Truyền thống 6 phần (`BA-0007` / `SRC-0006` / `SRC-0007`)                                                                                                                                                                              |
| **Tài liệu nguồn**   | [01-brd-hust-course-registration.md](01-brd-hust-course-registration.md) · [02-process-description-and-bpmn.md](02-process-description-and-bpmn.md) · [04-use-cases.md](04-use-cases.md) · [05-wireframe-ascii.md](05-wireframe-ascii.md) |
| **Tham chiếu Backlog** | [03-user-stories-and-ac.md](03-user-stories-and-ac.md)                                                                                                                                                                                       |

---

## 1. Overview (Tổng quan)

### 1.1. Bối cảnh & Vấn đề hiện tại (AS-IS)

Cổng Đăng ký Tín chỉ (ĐKTC) hiện tại (`dk-sis.hust.edu.vn` và `ClassList.aspx`) bộc lộ nhiều điểm nghẽn vào giờ cao điểm (giờ G):

- **Đăng nhập rời rạc:** Yêu cầu mật khẩu riêng độc lập với Email HUST và CAPTCHA 5 chữ số; không có `Quên mật khẩu?` hay `Ghi nhớ đăng nhập`; chưa hiển thị rõ lịch mở cổng theo kíp ngay trước khi đăng nhập.
- **Quá tải giờ G:** Không có cơ chế điều tiết lưu lượng (Phòng chờ ảo), dẫn đến treo/lỗi khi hàng nghìn sinh viên truy cập cùng lúc.
- **Thao tác phân mảnh (Context Switching):** Sinh viên phải mở tab riêng `ClassList.aspx` (chỉ đọc, không bộ lọc, sĩ số trễ `60 phút/lần`), tự copy-paste từng mã lớp sang tab đăng ký, tự dò bằng mắt `Mã lớp kèm`.
- **Xác nhận 2 bước rủi ro & TKB khó nhìn:** TKB dạng bảng chữ 5 cột khó phát hiện trùng lịch; cơ chế lưu bảng tạm rồi mới bấm `Gửi đăng ký` ở cuối trang dễ quên hoặc mất dữ liệu khi rớt mạng.

### 1.2. Mục tiêu & Phạm vi Giải pháp (TO-BE)

- **Trong phạm vi (In-Scope):**
  1. Xác thực qua **Email HUST (SSO)** và **Tài khoản sinh viên** (`SCR-01`, `SCR-01B`), tích hợp xem **Lịch đăng ký** (`SCR-01C`) và kiểm tra kíp giờ theo Khóa/CTĐT (`BR-REG-005`).
  2. **Phòng chờ ảo** (`SCR-02`) điều tiết lưu lượng giờ cao điểm, bảo toàn vị trí khi mất mạng `< 2 phút` hoặc F5.
  3. **Không gian Đăng ký Hợp nhất 2 cột** (`SCR-03`): Drop list *Học phần đã đăng ký kỳ tới*, Tìm kiếm thông minh (`< 0,5s`, lưu 10 từ khóa gần đây), **Ghim tối đa 3 lớp** (cả lớp còn chỗ lẫn lớp đầy), **Alarm lớp đầy** gửi Email HUST (`SCR-03B`), chế độ **`Toàn bộ lớp mở`** (`SCR-03C`), **Nhập nhanh nhiều mã lớp** (`SCR-04A`).
  4. **Lưới Thời khóa biểu 6 cột** (`Thứ 2`–`Thứ 7`, tách `Nghỉ trưa`), tự ghép lớp kèm (`BR-REG-002`), kiểm tra trùng lịch (`BR-REG-003`), **Xác nhận 1 bước (`Partial Success` — `BR-REG-004`)**, **Hủy hàng loạt** (`SCR-04B`), **Tải ảnh TKB `.PNG`**, và **Nhật ký thông báo & Lịch sử thao tác** phân biệt 4 màu.
- **Ngoài phạm vi (Out-of-Scope):**
  - **Tính năng tự động sắp xếp thời khóa biểu theo thời khóa biểu dự kiến** (hệ thống chỉ hiển thị Lưới TKB và cảnh báo trùng lịch, không tự động xếp tối ưu tổ hợp lớp thay sinh viên).
  - **Tính năng nhường chỗ lớp học** (không hỗ trợ sinh viên hủy lớp để chỉ định nhường trực tiếp suất/vị trí đó cho một sinh viên cụ thể khác; chỗ trống khi hủy được hoàn trả công khai về quỹ sĩ số chung).
  - **Tính năng xin vào lớp đã đầy** (không hỗ trợ gửi đơn/yêu cầu đăng ký vượt sĩ số khi lớp đã `[Đầy]`; sinh viên chỉ có thể bật `Alarm` theo dõi khi có chỗ trống).

### 1.3. Đối tượng tham gia (Actors)


| Tác nhân                         | Vai trò trong hệ thống                                                                                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sinh viên HUST**                | Tác nhân chính: đăng nhập, tra cứu lớp mở, theo dõi sĩ số/Alarm, xếp TKB, gửi đăng ký, hủy lớp và tải ảnh TKB.                                               |
| **Hệ thống ĐKTC mới**          | Kiểm tra kíp giờ, điều phối Phòng chờ ảo, cập nhật sĩ số (`<= 5s`), kiểm tra tín chỉ/lớp kèm/trùng lịch, xử lý đăng ký 1 bước và ghi Nhật ký 4 màu. |
| **Email HUST (SSO & Thông báo)** | Tác nhân phụ: xác thực đăng nhập SSO, gửi liên kết đặt lại mật khẩu (`SCR-01B`) và gửi Email cảnh báo `Alarm` khi lớp đầy có chỗ trống.                  |

---

## 2. User Requirement (Yêu cầu người dùng)


| Mã UR  | Nhu cầu người dùng                                                                                                                                                   | Nguồn liên kết                                 |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| `UR-01` | Đăng nhập thuận tiện bằng Email HUST (SSO) hoặc Tài khoản sinh viên, xem trước Lịch đăng ký theo Khóa/CTĐT mà không cần đăng nhập.               | `FR-AUTH-LGN-001`, `BR-REG-005`, `US-01`, `US-02` |
| `UR-02` | Xếp hàng ổn định qua Phòng chờ ảo vào giờ cao điểm, không bị sập trang hay mất lượt khi rớt mạng ngắn (`< 2 phút`).                                | `FR-AUTH-QUE-002`, `US-03`                        |
| `UR-03` | Tìm kiếm lớp mở nhanh (`< 0,5s`), chọn nhanh học phần từ Drop list kỳ tới, xem Toàn bộ lớp mở có bộ lọc và thêm lớp trực tiếp.                     | `FR-SRCH-CLS-001`, `US-04`                        |
| `UR-04` | Ghim tối đa 3 lớp (kể cả lớp đầy) để theo dõi sĩ số nhanh (`<= 5s`) và bật `Alarm` nhận Email HUST khi lớp đầy có chỗ trống.                       | `FR-SRCH-CLS-001`, `FR-SRCH-SAV-002`, `US-05`     |
| `UR-05` | Dán/Nhập nhanh một lúc nhiều mã lớp đã chuẩn bị sẵn thay vì tìm từng môn.                                                                                | `FR-REG-BAT-001`, `US-07`                         |
| `UR-06` | Quan sát trực quan Thời khóa biểu trên lưới 6 cột, tự động ghép lớp kèm và cảnh báo ngay khi trùng lịch hoặc vượt trần tín chỉ.                | `FR-PLAN-SCH-001`, `US-06`                        |
| `UR-07` | Gửi đăng ký đồng loạt trong 1 bước với cơ chế thành công từng phần (`Partial Success`) và theo dõi kết quả/lịch sử thao tác qua Nhật ký 4 màu. | `FR-REG-BAT-001`, `BR-REG-004`, `US-08`           |
| `UR-08` | Tích chọn và hủy nhiều lớp đã đăng ký cùng lúc (có hộp thoại xác nhận và cảnh báo lớp kèm).                                                       | `FR-REG-ADJ-002`, `US-09`                         |
| `UR-09` | Tải xuống toàn bộ Thời khóa biểu dạng ảnh`.PNG` rõ nét (đủ ca Sáng & ca Chiều).                                                                           | `FR-PLAN-EXP-002`, `US-10`                        |

---

## 3. Functional Requirement (Yêu cầu chức năng)

### 3.1. Quy trình nghiệp vụ tổng quan (BPMN AS-IS & TO-BE)

#### a) Quy trình Hiện tại (AS-IS)

![Quy trình AS-IS ĐKTC HUST](assets/AS-IS.png)

- **Diễn biến chính:** Sinh viên vào `DKLH-Login` (HTTP, thường phải F5) -> nhập MSSV, mật khẩu riêng & CAPTCHA 5 số -> nếu quá tải giờ G hoặc sai thông tin thì treo/lỗi quay lại -> mở tab `ClassList.aspx` (không lọc, sĩ số trễ 60p) -> copy-paste từng mã lớp và tự dò lớp kèm -> lưu bảng tạm (dễ mất) -> kiểm tra TKB chữ 5 cột & bấm `Gửi đăng ký` (2 bước) -> kiểm tra sĩ số thực: nếu hết chỗ/mất bảng tạm thì vòng lại `ClassList.aspx`, ngược lại Kết thúc.

#### b) Quy trình Cải tiến (TO-BE)

![Quy trình TO-BE ĐKTC HUST](assets/TO-BE.png)

- **Diễn biến chính:** Sinh viên vào cổng HTTPS (xem `Lịch đăng ký`, đăng nhập SSO hoặc TK Sinh viên) -> `Email HUST` xác thực -> Hệ thống kiểm tra kíp giờ (`BR-REG-005`): nếu ngoài kíp thì chặn `ERR-AUTH-003` + hiện `Lịch đăng ký` rồi Kết thúc -> nếu giờ cao điểm quá tải thì qua `Phòng chờ ảo` (`#STT`, tự chuyển lượt) -> vào `Không gian Đăng ký Hợp nhất` (`Tìm & Theo dõi lớp`: Drop list kỳ tới, Toàn bộ lớp mở, Ghim tối đa 3 lớp, bật Alarm để Hệ thống theo dõi `<= 5s` và kích hoạt `Email HUST` báo trống) -> `Đưa lớp vào Giỏ` (`+ Thêm` hoặc `Nhập nhanh`) -> Hệ thống `Tự ghép lớp kèm`, check tín chỉ & Lưới TKB 6 cột -> nếu hợp lệ, Sinh viên bấm `Xác nhận ĐK (1 bước)` -> Hệ thống xử lý `Partial Success` & ghi Nhật ký 4 màu -> Sau khi có kết quả, Sinh viên có thể `Tải ảnh TKB (.PNG)`, `Hủy nhiều lớp (SCR-04B)` hoặc Kết thúc.

---

### 3.2. Đặc tả Use Case (Use Case Specification)

#### `UC-REG-001`: Đăng nhập SSO & Qua Phòng chờ ảo


| Thuộc tính                 | Nội dung đặc tả                                                                                                                                                                                                  |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case ID**              | `UC-REG-001`                                                                                                                                                                                                         |
| **Use Case Name**            | Đăng nhập SSO & Qua Phòng chờ ảo                                                                                                                                                                               |
| **Primary Actor**            | Sinh viên HUST                                                                                                                                                                                                      |
| **Secondary Actor**          | Hệ thống Email HUST (SSO)                                                                                                                                                                                          |
| **Stakeholders & Interests** | •**Sinh viên:** Đăng nhập nhanh bằng Email trường, không sập trang khi mở cổng.<br>• **TT Mạng/CNTT:** Bảo mật truy cập (HTTPS), điều tiết lượng truy cập giờ G, ngăn công cụ tự động. |
| **Pre-conditions**           | Sinh viên có tài khoản Email HUST hợp lệ và truy cập cổng ĐKTC qua trình duyệt web.                                                                                                                      |
| **Minimal Guarantees**       | Không ghi nhận phiên đăng nhập trái phép; dữ liệu Giỏ đăng ký và danh sách Alarm/Ghim trước đó (nếu có) không bị thay đổi nếu đăng nhập thất bại.                                    |
| **Post-conditions**          | Sinh viên đăng nhập thành công và vào được Không gian Đăng ký Hợp nhất.                                                                                                                             |
| **Trigger**                  | Sinh viên truy cập URL cổng ĐKTC mới.                                                                                                                                                                           |

**Main Success Scenario:**

1. Sinh viên truy cập trang Đăng nhập của cổng ĐKTC mới (kết nối bảo mật HTTPS).
2. Hệ thống hiển thị nút **`Lịch đăng ký`** (xem không cần đăng nhập) cùng hai lựa chọn: nút nổi bật **"Đăng nhập bằng Email HUST (SSO)"** và khung đăng nhập **tài khoản sinh viên** (MSSV + Mật khẩu có nút ẩn/hiện, `Ghi nhớ đăng nhập`, `Quên mật khẩu?`, nút `Đăng nhập` đặt ở cuối form).
3. Sinh viên chọn **"Đăng nhập bằng Email HUST (SSO)"**.
4. Hệ thống chuyển hướng sang trang xác thực của Email HUST; Sinh viên nhập thông tin và xác nhận thành công.
5. Hệ thống kiểm tra quyền kíp đăng ký theo `Khóa học`, `CTĐT` và `trạng thái ĐKHP tuần 3–4 kỳ trước` (`BR-REG-005`): hiện tại nằm đúng khung giờ hợp lệ của sinh viên.
6. Hệ thống kiểm tra lượng sinh viên đang truy cập đồng thời: lưu lượng đang ở mức bình thường.
7. Hệ thống tạo phiên làm việc cho đúng MSSV và điều hướng vào màn hình **Không gian Đăng ký Hợp nhất**.

**Alternative Flows:**

- **3a. Sinh viên chọn đăng nhập bằng tài khoản sinh viên (MSSV + Mật khẩu):**
  - 3a.1. Sinh viên nhập MSSV, Mật khẩu và nhấn nút `Đăng nhập` ở cuối form.
  - 3a.2. Nếu hợp lệ, tiếp tục bước 5 của Luồng chính.
- **3b. Sinh viên bấm `Quên mật khẩu?`:**
  - 3b.1. Hệ thống gửi liên kết đặt lại mật khẩu về Email HUST chính chủ của Sinh viên; sau khi đổi mật khẩu thành công, quay lại bước 2.
- **3c. Sinh viên bấm `Lịch đăng ký` trên màn hình Đăng nhập:**
  - 3c.1. Hệ thống mở component **Bảng thông báo thời gian mở đăng ký học phần** gồm 2 bảng: `a) Đợt đăng ký chính thức` và `b) Đợt đăng ký điều chỉnh` với quy tắc mở `16h00` – đóng `14h00` sau 3 ngày (khoảng đệm `2 giờ`).
- **6a. Đang trong giờ cao điểm, lượng truy cập vượt ngưỡng chịu tải:**
  - 6a.1. Hệ thống đưa Sinh viên vào **Phòng chờ ảo** (hiển thị vị trí hiện tại và thời gian chờ ước tính, không dùng thanh tiến độ `%`).
  - 6a.2. Khi đến lượt, hệ thống tự động chuyển Sinh viên vào bước 7 mà không cần tải lại trang.
  - 6a.3. Nếu Sinh viên mất mạng tạm thời (`< 2 phút`) hoặc bấm F5, hệ thống vẫn giữ nguyên vị trí xếp hàng.

**Exception Flows:**

- **3a.3. Nhập sai MSSV hoặc mật khẩu tài khoản sinh viên:**
  - Hệ thống báo lỗi `ERR-AUTH-001` (*"MSSV hoặc mật khẩu không chính xác"*), giữ nguyên màn hình để Sinh viên nhập lại hoặc bấm `Quên mật khẩu?`.
- **3a.4. Nhập sai mật khẩu liên tiếp quá giới hạn (`BR-AUTH-001`):**
  - Nếu sai liên tiếp 5 lần trong 1 phút, hệ thống tạm khóa thao tác đăng nhập trong 5 phút và báo lỗi `ERR-AUTH-002` (*"Tài khoản tạm khóa 5 phút do nhập sai nhiều lần, vui lòng thử lại sau hoặc đăng nhập bằng Email HUST"*).
- **5a. Sinh viên đăng nhập ngoài kíp hoặc chưa đủ điều kiện kỳ trước (`BR-REG-005`):**
  - Hệ thống từ chối cấp phiên vào cổng, giữ nguyên tại màn hình Đăng nhập và hiển thị thông báo `ERR-AUTH-003` (*"Hiện tại không phải thời gian đăng ký của bạn, vui lòng kiểm tra lại thời gian đăng ký"*) kèm liên kết mở nhanh bảng `Lịch đăng ký`.

**Business Rules:**

- **`BR-AUTH-001` (Bảo vệ chống công cụ tự động):** Khi một tài khoản hoặc địa chỉ truy cập gửi yêu cầu đăng nhập sai liên tiếp (`5 lần/1 phút` hoặc bất thường `> 10 lần/phút`), hệ thống tạm khóa thao tác đăng nhập trong `5 phút` (`ERR-AUTH-002`).
- **`BR-REG-005` (Khung thời gian đăng ký theo Khóa, CTĐT & Điều kiện kỳ trước):** Hệ thống đối chiếu `Khóa học`, `CTĐT` (`SIE, Elitech, IPE, CT Chuẩn`) và `trạng thái ĐKHP tuần 3–4 kỳ trước` (bắt buộc ở Đợt chính thức; mở cho toàn bộ SV ở Đợt điều chỉnh). Mỗi kíp mở cổng lúc `16h00`, đóng lúc `14h00` sau 3 ngày (khoảng đệm `2 giờ` `14h00–16h00`). Nếu ngoài kíp hoặc chưa đủ điều kiện, hệ thống chặn đăng nhập (`ERR-AUTH-003`) kèm link xem `Lịch đăng ký`.

---

#### `UC-REG-002`: Tìm kiếm lớp mở & Xếp Thời khóa biểu nháp


| Thuộc tính                 | Nội dung đặc tả                                                                                                                                                                                                                      |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case ID**              | `UC-REG-002`                                                                                                                                                                                                                             |
| **Use Case Name**            | Tìm kiếm lớp mở & Xếp Thời khóa biểu nháp                                                                                                                                                                                       |
| **Primary Actor**            | Sinh viên HUST                                                                                                                                                                                                                          |
| **Stakeholders & Interests** | •**Sinh viên:** Tìm nhanh đúng lớp, thấy sĩ số chuẩn, phát hiện ngay trùng lịch & lớp kèm.<br>• **Phòng Đào tạo:** Đảm bảo Sinh viên chọn đúng quy chế giới hạn tín chỉ và lớp kèm trước khi gửi. |
| **Pre-conditions**           | Sinh viên đã hoàn tất`UC-REG-001` và đang ở màn hình Không gian Đăng ký Hợp nhất.                                                                                                                                        |
| **Minimal Guarantees**       | Mọi thay đổi trong Giỏ đăng ký, danh sách Lớp đã ghim và danh sách Alarm được lưu bền vững theo tài khoản Sinh viên.                                                                                               |
| **Post-conditions**          | Các lớp Sinh viên chọn được hiển thị hợp lệ trên Lưới TKB và sẵn sàng để gửi đăng ký ở`UC-REG-003`.                                                                                                              |
| **Trigger**                  | Sinh viên chọn học phần từ Drop list kỳ tới, gõ từ khóa vào thanh tìm kiếm lớp mở, hoặc mở tab Alarm.                                                                                                                   |

**Main Success Scenario:**

1. Sinh viên bấm vào thanh tìm kiếm ở cột trái (hệ thống hiển thị tối đa 10 từ khóa **Tìm kiếm gần đây** nếu trước đó Sinh viên đã tra cứu) và gõ Mã học phần, Tên môn học hoặc Mã lớp (có thể kèm khoảng trắng thừa) — hoặc click chọn trực tiếp một môn trong Drop list **Học phần đã đăng ký kỳ tới** (từ tuần 3–4 kỳ trước).
2. Hệ thống tự động loại bỏ khoảng trắng thừa ở hai đầu chuỗi, hỗ trợ tìm kiếm gần đúng (kể cả gõ không dấu), hiển thị danh sách gợi ý (Auto-complete) trong dưới 0,5 giây và lưu từ khóa đã chọn vào **Lịch sử tìm kiếm gần đây**.
3. Sinh viên chọn môn/lớp cần xem; hệ thống hiển thị danh sách lớp mở (với dòng tiêu đề cố định và tối đa **3 lớp đã ghim `📌`** luôn ghim ở đầu bảng) kèm sĩ số cập nhật (độ trễ `<= 5 giây`), lịch học và thông tin lớp kèm (nếu có).
4. Sinh viên bấm nút **`+ Thêm`** ngay tại dòng lớp mong muốn (hoặc bấm **`📌 Ghim`** để giữ lớp ở đầu bảng kết quả).
5. Hệ thống kiểm tra tổng số tín chỉ (`BR-REG-001`) và kiểm tra xem lớp có `Mã lớp kèm` bắt buộc hay không (`BR-REG-002`).
6. Hệ thống kiểm tra trùng lịch học (`BR-REG-003`) trên Lưới TKB: không phát hiện xung đột.
7. Hệ thống đưa lớp (và lớp kèm nếu có) lên **Thời khóa biểu dạng lưới (Calendar Grid)** 6 cột (`Thứ 2`–`Thứ 7`, ngăn cách bởi thanh `Nghỉ trưa`, phân biệt rõ thẻ `LT/BT` và `Lớp thí nghiệm`, hiển thị đủ giờ/phòng và mã lớp/tên HP) ở cột phải và cập nhật tổng tín chỉ dự kiến.

**Alternative Flows:**

- **1a. Sinh viên muốn nhập nhanh một lúc nhiều mã lớp đã biết trước:**
  - 1a.1. Sinh viên chọn chế độ "Nhập danh sách mã lớp", dán nhiều mã lớp (cách nhau bởi dấu phẩy hoặc xuống dòng) và bấm `Thêm vào Giỏ`.
  - 1a.2. Hệ thống lần lượt kiểm tra từng mã lớp theo bước 5 và bước 6 của Luồng chính.
- **1b. Sinh viên muốn duyệt toàn bộ danh sách các lớp đang mở trong kỳ:**
  - 1b.1. Sinh viên bấm nút nổi bật `Toàn bộ lớp mở` ngay trên thanh công cụ của Không gian Đăng ký Hợp nhất.
  - 1b.2. Hệ thống hiển thị danh sách toàn bộ lớp mở (có tiêu đề cột cố định, thanh tìm kiếm nhanh theo Mã lớp/Mã HP/Tên môn và bộ lọc nhanh theo Đơn vị quản lý, Loại lớp, Trạng thái lớp, Sĩ số còn chỗ) kèm nút `+ Thêm` trực tiếp tại từng dòng, rồi tiếp tục bước 4 của Luồng chính.
- **4b. Sinh viên bấm `🔔 Alarm` cho một lớp đã hết sĩ số (`[Đầy]`):**
  - 4b.1. Hệ thống lưu mã lớp vào tab `Alarm` gắn với tài khoản Sinh viên và hiển thị Toast xác nhận.
  - 4b.2. Khi có sinh viên khác hủy lớp làm phát sinh chỗ trống (`sĩ số hiện tại < sĩ số tối đa`), hệ thống tự động gửi email thông báo về **Email HUST** của Sinh viên.
- **5b. Lớp được chọn có `Mã lớp kèm` bắt buộc (`BR-REG-002`):**
  - 5b.1. Hệ thống hiển thị thông báo ghép cặp và tự động thêm cả lớp LT và lớp BT tương ứng vào Giỏ đăng ký, rồi tiếp tục bước 6.

**Exception Flows:**

- **2a. Không tìm thấy lớp phù hợp:**
  - 2a.1. Hệ thống hiển thị thông báo *"Không tìm thấy lớp học phần phù hợp trong kỳ này"* và gợi ý xóa bộ lọc hoặc thử từ khóa khác.
- **4a. Lớp đã hết sĩ số tối đa:**
  - 4a.1. Hệ thống hiển thị nhãn `"Đã đầy"`, vô hiệu hóa nút `+ Thêm` (`ERR-REG-001`) và hiển thị nút `[🔔 Alarm]` để Sinh viên theo dõi.
- **4c. Ghim vượt quá giới hạn 3 lớp:**
  - 4c.1. Hệ thống chặn ghim lớp thứ 4 và hiển thị thông báo *"Chỉ được ghim tối đa 3 lớp"*.
- **5a. Vượt quá giới hạn số tín chỉ tối đa (`BR-REG-001`):**
  - 5a.1. Hệ thống chặn thêm lớp và hiển thị cảnh báo `ERR-REG-002` (*"Vượt quá giới hạn tín chỉ tối đa của đợt đăng ký"*).
- **6a. Phát hiện trùng lịch học (`BR-REG-003`):**
  - 6a.1. Hệ thống đánh dấu nổi bật ô thời gian bị trùng trên Lưới TKB và hiển thị cảnh báo `ERR-REG-003` (*"Trùng lịch với lớp [Mã lớp] vào Thứ [X] (tiết [Y])"*).
  - 6a.2. Hệ thống đánh dấu lớp này ở trạng thái "Cảnh báo xung đột" và không cho phép gửi đăng ký cho đến khi Sinh viên bỏ bớt lớp trùng.

**Business Rules:**

- **`BR-REG-001` (Giới hạn tín chỉ theo đợt):** Tổng số tín chỉ đã đăng ký cộng lớp thêm mới không được vượt quá `Số tín chỉ tối đa` của sinh viên trong đợt đó (VD: `8 TC` cho kỳ hè, `24 TC` cho kỳ chính `[Giả định]`), trừ trường hợp có quyết định cho phép vượt khung từ Phòng Đào tạo.
- **`BR-REG-002` (Ràng buộc Lớp kèm LT–BT/TN):** Khi lớp học phần có `Mã lớp kèm` bắt buộc, hệ thống không cho phép đăng ký lẻ 1 lớp mà tự động ghép cả cặp lớp vào cùng một lượt xử lý — thành công cả hai hoặc cùng không thành công.
- **`BR-REG-003` (Kiểm tra trùng lịch học):** Khi lớp dự kiến giao nhau về `Thứ`, `Thời gian học` và `Tuần học` với bất kỳ lớp nào đã đăng ký hoặc trong Giỏ, hệ thống cảnh báo đỏ (`ERR-REG-003`) trên Lưới TKB và chặn gửi đăng ký trùng.

---

#### `UC-REG-003`: Xác nhận đăng ký & Hủy lớp học phần hàng loạt


| Thuộc tính                 | Nội dung đặc tả                                                                                                                                                                                                                                      |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Use Case ID**              | `UC-REG-003`                                                                                                                                                                                                                                             |
| **Use Case Name**            | Xác nhận đăng ký & Hủy lớp học phần hàng loạt                                                                                                                                                                                                 |
| **Primary Actor**            | Sinh viên HUST                                                                                                                                                                                                                                          |
| **Stakeholders & Interests** | •**Sinh viên:** Gửi đăng ký nhanh 1 bước, không mất các môn còn chỗ nếu 1 môn bị đầy; hủy nhiều lớp dễ dàng.<br>• **Phòng Đào tạo:** Dữ liệu đăng ký chính thức khớp đúng quy chế và sĩ số lớp.              |
| **Pre-conditions**           | Đang trong khung giờ cho phép đăng ký/điều chỉnh theo đúng Khóa & Chương trình đào tạo của Sinh viên (`BR-REG-005`); Sinh viên có ít nhất 1 lớp hợp lệ trong Giỏ sẵn sàng gửi (hoặc có lớp đã đăng ký cần hủy). |
| **Minimal Guarantees**       | Trạng thái đăng ký trên hệ thống luôn nhất quán (không có lớp kèm nào bị đăng ký thiếu cặp).                                                                                                                                       |
| **Post-conditions**          | Kết quả đăng ký/hủy được ghi nhận chính thức; tổng tín chỉ và Lưới TKB được cập nhật ngay lập tức.                                                                                                                              |
| **Trigger**                  | Sinh viên bấm nút`Xác nhận đăng ký` hoặc bấm `Hủy các lớp đã chọn`.                                                                                                                                                                      |

**Main Success Scenario:**

1. Sinh viên kiểm tra danh sách các lớp hợp lệ trên Lưới TKB và Giỏ đăng ký.
2. Sinh viên bấm nút **`Xác nhận đăng ký`** (1 bước duy nhất).
3. Hệ thống khóa tạm thời để kiểm tra lại lần cuối: điều kiện tín chỉ, lớp kèm và sĩ số thực tế tại thời điểm gửi theo thứ tự ai gửi trước được xử lý trước (`BR-REG-004`).
4. Tất cả các lớp đều còn chỗ và hợp lệ.
5. Hệ thống ghi nhận chính thức toàn bộ danh sách lớp vào tài khoản của Sinh viên, trừ sĩ số trống của từng lớp tương ứng.
6. Hệ thống hiển thị thông báo cố định **"Đăng ký thành công toàn bộ [N] lớp"** ngay tại khối kết quả và cập nhật trạng thái các lớp trên bảng kết quả & Lưới TKB.

**Alternative Flows:**

- **2a. Sinh viên thực hiện Hủy nhiều lớp đã đăng ký:**
  - 2a.1. Sinh viên tích chọn các lớp muốn hủy trong bảng `Các lớp đã đăng ký` và bấm `Hủy các lớp đã chọn`.
  - 2a.2. Hệ thống mở hộp thoại xác nhận liệt kê danh sách lớp sẽ hủy (cảnh báo rõ nếu có lớp kèm sẽ bị hủy cùng lúc).
  - 2a.3. Sinh viên bấm `Đồng ý`: Hệ thống hủy các lớp đã chọn, cộng trả sĩ số trống, giảm tổng tín chỉ và xóa khỏi Lưới TKB. *(Nếu bấm `Giữ lại`, quay về màn hình chính không thay đổi gì).*
- **6a. Sinh viên tải xuống Thời khóa biểu trực quan dạng ảnh (`.PNG`):**
  - 6a.1. Tại khối Thời khóa biểu sau khi đăng ký thành công, Sinh viên bấm nút `Tải xuống ảnh TKB` ở góc trên bên phải.
  - 6a.2. Hệ thống kết xuất toàn bộ lưới TKB 6 cột (`Thứ 2`–`Thứ 7`, đủ cả ca Sáng và ca Chiều, không bị cắt khuất) thành ảnh `.PNG` rõ nét và tải về máy với tên `TKB_HUST_[HocKy]_[MSSV].png`.

**Exception Flows:**

- **2b. Ngoài khung thời gian đăng ký/điều chỉnh của Khóa & Chương trình đào tạo (`BR-REG-005`):**
  - 2b.1. Hệ thống chặn thao tác gửi/hủy và hiển thị thông báo `ERR-REG-005` (*"Hiện không nằm trong khung giờ đăng ký dành cho Khóa/Chương trình đào tạo của bạn. Khung giờ hợp lệ: [Thời gian]"*).
- **4a. Một hoặc một số lớp vừa hết sĩ số ngay thời điểm gửi (`Partial Success` - `BR-REG-004`):**
  - 4a.1. Các lớp vẫn còn chỗ và hợp lệ được hệ thống ghi nhận thành công ngay.
  - 4a.2. Riêng lớp vừa hết chỗ sẽ bị từ chối với thông báo `ERR-REG-004` (*"Lớp [Mã lớp] vừa đủ sĩ số, vui lòng chọn lớp khác"*).
  - 4a.3. Nếu lớp hết chỗ thuộc một cặp lớp kèm (`BR-REG-002`), hệ thống từ chối cả cặp để không bị đăng ký thiếu lớp kèm.

**Business Rules:**

- **`BR-REG-001` (Giới hạn tín chỉ theo đợt):** Kiểm tra lại lần cuối trước khi ghi nhận để tổng số tín chỉ không vượt trần quy định của đợt (trừ trường hợp có quyết định vượt khung).
- **`BR-REG-002` (Ràng buộc Lớp kèm LT–BT/TN):** Nếu một lớp trong cặp lớp kèm hết chỗ khi gửi (`4a.3`) hoặc được chọn hủy (`2a.2`), hệ thống từ chối hoặc hủy đồng bộ cả cặp để không phát sinh đăng ký thiếu lớp kèm.
- **`BR-REG-004` (Kiểm tra sĩ số & Công bằng khi tranh suất):** Xử lý theo thứ tự ai gửi trước được nhận trước; các lớp còn chỗ trong cùng lượt gửi vẫn đăng ký thành công, chỉ báo lỗi `ERR-REG-004` cho riêng lớp vừa hết sĩ số (**Partial Success**).
- **`BR-REG-005` (Khung thời gian đăng ký theo Khóa & CTĐT):** Mọi thao tác gửi đăng ký hoặc hủy lớp đều phải nằm trong khung giờ hợp lệ (`16h00–14h00`, khoảng đệm `2 giờ`); nếu ngoài khung giờ sẽ chặn và báo `ERR-REG-005`.

---

### 3.3. Bảng Quy tắc Nghiệp vụ (Business Rules)


| Mã BR        | Tên quy tắc                    | Nội dung quy định                                                                                                                                                                                                               |
| ------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BR-AUTH-001` | Chống công cụ tự động      | Gửi yêu cầu đăng nhập sai liên tiếp (`5 lần/1 phút` hoặc bất thường `> 10 lần/phút`) sẽ tạm khóa thao tác `5 phút` (`ERR-AUTH-002`).                                                                          |
| `BR-REG-001`  | Giới hạn tín chỉ theo đợt  | Tổng tín chỉ đã ĐK + lớp thêm mới`<= Số tín chỉ tối đa` của đợt (VD: `8 TC` kỳ hè, `24 TC` kỳ chính `[Giả định]`), trừ trường hợp có quyết định vượt khung.                                      |
| `BR-REG-002`  | Ràng buộc Lớp kèm            | Lớp có`Mã lớp kèm` bắt buộc phải ghép cả cặp LT–BT/TN trong cùng lượt thêm/gửi/hủy; không đăng ký hoặc hủy lẻ 1 lớp.                                                                                     |
| `BR-REG-003`  | Kiểm tra trùng lịch           | Lớp giao nhau về`Thứ`, `Thời gian học` và `Tuần học` với lớp đã ĐK hoặc trong Giỏ bị đánh dấu cảnh báo đỏ (`ERR-REG-003`) và chặn gửi.                                                                   |
| `BR-REG-004`  | Công bằng & Partial Success    | Xử lý tranh suất theo thứ tự thời gian nhận yêu cầu; trong 1 lượt gửi, lớp còn chỗ vẫn thành công, lớp hết chỗ báo`ERR-REG-004` mà không làm rớt các lớp hợp lệ khác.                               |
| `BR-REG-005`  | Kíp đăng ký theo Khóa/CTĐT | Kiểm tra`Khóa học`, `CTĐT` (`SIE, Elitech, IPE, CT Chuẩn`) và `Trạng thái ĐKHP tuần 3–4 kỳ trước` (bắt buộc ở Đợt chính thức). Mở cổng `16h00`, đóng `14h00` sau 3 ngày (đệm `2 giờ` `14h00–16h00`). |

---

### 3.4. Wireframe Low-Fidelity & Mô tả Component UI

#### 3.4.1. `SCR-01`: Màn hình Đăng nhập

![SCR-01 Màn hình Đăng nhập](assets/SCR-01.png)


| ID          | Component                                 | Type                 | Validation                                                                                  | Editable | Required    | Description                                                                                  |
| ----------- | ----------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------- | -------- | ----------- | -------------------------------------------------------------------------------------------- |
| `CMP-01-01` | Nút`Đăng nhập bằng Email HUST (SSO)` | Button (Primary)     | Kiểm tra hồ sơ sinh viên hoạt động và kíp giờ (`BR-REG-005`).                     | No       | No          | Chuyển hướng xác thực SSO Email HUST qua HTTPS; ngoài kíp giờ báo`ERR-AUTH-003`.    |
| `CMP-01-02` | Ô nhập`MSSV`                            | Text Input           | Chuỗi số MSSV hợp lệ; tự cắt khoảng trắng đầu/cuối.                              | Yes      | Conditional | Default: trống (`Nhập MSSV`). Dùng khi đăng nhập bằng tài khoản sinh viên.         |
| `CMP-01-03` | Ô nhập`Mật khẩu` + nút `👁`          | Password Input       | Không rỗng khi bấm`ĐĂNG NHẬP`; sai quá 5 lần/1 phút khóa 5 phút (`BR-AUTH-001`). | Yes      | Conditional | Default: ẩn (`•••`). Nút `👁` bật/tắt hiển thị; tự xóa khi khóa 5 phút.         |
| `CMP-01-04` | Checkbox`Ghi nhớ đăng nhập`           | Checkbox             | Boolean (`True`/`False`).                                                                   | Yes      | No          | Default:`Unchecked`. Lưu phiên an toàn trên trình duyệt tin cậy.                      |
| `CMP-01-05` | Liên kết`Quên mật khẩu?`             | Link                 | Không kiểm tra đầu vào.                                                                | No       | No          | Mở hộp thoại`SCR-01B` gửi liên kết đặt lại mật khẩu về Email HUST.               |
| `CMP-01-06` | Nút`ĐĂNG NHẬP`                        | Button (Submit)      | Kiểm tra`CMP-01-02`, `CMP-01-03` và `BR-REG-005`; khóa 5 phút khi dính `BR-AUTH-001`.  | No       | No          | Xác thực tài khoản sinh viên và điều hướng sang`SCR-02` hoặc `SCR-03`.            |
| `CMP-01-07` | Nút / Liên kết`Lịch đăng ký`       | Action Button / Link | Luôn khả dụng, không cần đăng nhập trước.                                         | No       | No          | Mở`SCR-01C` xem bảng thời gian mở cổng (cả nút Header và link trong `ERR-AUTH-003`). |

---

#### 3.4.2. `SCR-01B`: Hộp thoại Quên mật khẩu

![SCR-01B Hộp thoại Quên mật khẩu](assets/SCR-01B.png)


| ID           | Component                           | Type               | Validation                                                               | Editable | Required | Description                                                                           |
| ------------ | ----------------------------------- | ------------------ | ------------------------------------------------------------------------ | -------- | -------- | ------------------------------------------------------------------------------------- |
| `CMP-01B-01` | Ô nhập`Mã số sinh viên (MSSV)` | Text Input         | Cắt khoảng trắng đầu/cuối; kiểm tra tồn tại trong dữ liệu SV. | Yes      | Yes      | Default: trống (`Nhập MSSV`). Tra cứu Email HUST gắn với sinh viên.             |
| `CMP-01B-02` | Nút`Quay lại` / `[X]`             | Button (Secondary) | Không kiểm tra đầu vào.                                             | No       | No       | Đóng hộp thoại`SCR-01B` và quay về `SCR-01`.                                    |
| `CMP-01B-03` | Nút`Gửi yêu cầu`                | Button (Primary)   | Yêu cầu`CMP-01B-01` không rỗng.                                      | No       | No       | Gửi liên kết đặt lại mật khẩu về Email HUST chính chủ trong vòng 1 phút. |

---

#### 3.4.3. `SCR-01C`: Component `Lịch đăng ký`

![SCR-01C Bảng Lịch đăng ký](assets/SCR-01C.png)


| ID           | Component            | Type               | Validation                   | Editable | Required | Description                                                                     |
| ------------ | -------------------- | ------------------ | ---------------------------- | -------- | -------- | ------------------------------------------------------------------------------- |
| `CMP-01C-01` | Nút`Đóng` / `[X]` | Button (Secondary) | Không kiểm tra đầu vào. | No       | No       | Đóng`SCR-01C` và trả về `SCR-01` (hoặc `SCR-03` nếu mở từ bên trong). |

---

#### 3.4.4. `SCR-02`: Màn hình Phòng chờ ảo

![SCR-02 Phòng chờ ảo](assets/SCR-02.png)

- *Không có thành phần tương tác trực tiếp:* Màn hình chỉ đọc, tự đồng bộ vị trí xếp hàng (`#142`), bảo toàn chỗ khi mất mạng `< 2 phút` hoặc F5, và tự chuyển tiếp sang `SCR-03` khi đến lượt.

---

#### 3.4.5. `SCR-03`: Không gian Đăng ký Hợp nhất (2 cột)

![SCR-03 Không gian Đăng ký Hợp nhất](assets/SCR-03.png)


| ID          | Component                                      | Type                | Validation                                                                               | Editable | Required | Description                                                                                 |
| ----------- | ---------------------------------------------- | ------------------- | ---------------------------------------------------------------------------------------- | -------- | -------- | ------------------------------------------------------------------------------------------- |
| `CMP-03-01` | Nút`Thoát` (trên Header)                    | Button (Secondary)  | Xác nhận kết thúc phiên làm việc hiện tại.                                      | No       | No       | Đăng xuất khỏi cổng ĐKTC và quay về`SCR-01`.                                        |
| `CMP-03-02` | Tab`Tìm kiếm lớp mở`                       | Tab (Active)        | Luôn khả dụng khi đang ở tab khác.                                                 | No       | No       | Chuyển về giao diện tìm kiếm lớp mở chính (`SCR-03`).                               |
| `CMP-03-03` | Tab / Nút nổi bật`📋 Toàn bộ lớp mở`    | Tab / Action Button | Luôn khả dụng khi đang ở`SCR-03`.                                                   | No       | No       | Mở chế độ`SCR-03C` duyệt toàn bộ danh sách lớp mở trong kỳ.                      |
| `CMP-03-04` | Tab / Nút`Nhập nhanh`                        | Tab / Action Button | Khả dụng trong khung giờ đăng ký (`BR-REG-005`).                                   | No       | No       | Mở hộp thoại`SCR-04A` để dán/nhập nhanh nhiều mã lớp cùng lúc.                  |
| `CMP-03-05` | Tab`🔔 Alarm (N)`                              | Tab / Action Button | Hiển thị số lớp đang theo dõi`(N)`; luôn khả dụng.                              | No       | No       | Mở cửa sổ`SCR-03B` xem hướng dẫn và quản lý danh sách lớp Alarm.                 |
| `CMP-03-06` | Drop list`Học phần đã đăng ký kỳ tới` | Dropdown Select     | Chỉ nạp HP đã ĐK nguyện vọng từ tuần 3–4 kỳ trước.                          | Yes      | No       | Click chọn để tự động điền mã HP vào`CMP-03-07` và chạy tìm kiếm ngay.        |
| `CMP-03-07` | Ô nhập`Tìm kiếm thông minh`               | Search Input        | Tự cắt khoảng trắng; hỗ trợ gõ không dấu; gợi ý`< 0,5s`.                      | Yes      | No       | Default: trống (`Nhập mã HP, tên môn, mã lớp...`).                                   |
| `CMP-03-08` | Nút`Tìm`                                     | Action Button       | Kích hoạt truy vấn theo từ khóa tại`CMP-03-07` (`Enter` hoặc click).              | No       | No       | Thực thi tìm kiếm lớp mở và cập nhật bảng kết quả (giữ khối ghim đầu bảng). |
| `CMP-03-09` | Danh sách`Tìm kiếm gần đây`              | Clickable Chips     | Lưu tối đa 10 từ khóa gần nhất theo tài khoản SV.                               | No       | No       | Default: ẩn nếu chưa có lịch sử. Click chip để điền lại và tìm ngay.           |
| `CMP-03-10` | Nút`[+ Thêm]`                                | Action Button       | Chặn khi hết sĩ số (`ERR-REG-001`) hoặc vượt TC (`ERR-REG-002`).                  | No       | No       | Đưa lớp (và tự ghép lớp kèm`BR-REG-002`) vào Giỏ & Lưới TKB, ghi Nhật ký.     |
| `CMP-03-11` | Nút`[📌 Ghim]`                                | Action Button       | Tối đa 3 lớp (`N/3`); **cho phép ghim cả lớp đầy**; quá 3 lớp báo cảnh báo. | No       | No       | Ghim lớp lên đầu bảng kết quả tìm kiếm để theo dõi sĩ số nhanh.               |
| `CMP-03-12` | Nút`[Bỏ 📌]`                                 | Action Button       | Chỉ hiển thị trên các lớp đang ở trạng thái đã ghim.                         | No       | No       | Gỡ lớp khỏi khối ghim đầu bảng, giảm bộ đếm và ghi Nhật ký thao tác.         |
| `CMP-03-13` | Nút`[🔔 Alarm]`                               | Action Button       | Chỉ hiển thị trên các lớp đang ở trạng thái`[Đầy]`.                          | No       | No       | Thêm lớp vào`Alarm (N)` (`SCR-03B`) để gửi Email HUST khi có chỗ trống.            |
| `CMP-03-14` | Nút`[Tắt 🔔]`                                | Action Button       | Chỉ hiển thị trên các lớp đã bật Alarm.                                         | No       | No       | Hủy theo dõi Alarm cho lớp đó, ngừng gửi Email và ghi Nhật ký.                    |
| `CMP-03-15` | Checkbox chọn lớp trong bảng Giỏ           | Checkbox            | Kiểm tra điều kiện hợp lệ từng dòng.                                             | Yes      | No       | Default: bỏ trống. Tích chọn các lớp để thực hiện hủy/xóa hàng loạt.          |
| `CMP-03-16` | Nút`Tải ảnh TKB .PNG`                       | Export Button       | Khả dụng khi Lưới TKB có`>= 1` lớp; xuất đủ ca Sáng & Chiều.                  | No       | No       | Tải về tệp`TKB_HUST_[HocKy]_[MSSV].png` và ghi Nhật ký thao tác.                     |
| `CMP-03-17` | Nút`Hủy các lớp đã chọn`                | Danger Button       | Khả dụng khi có`>= 1` lớp được chọn và trong khung giờ (`BR-REG-005`).         | No       | No       | Mở`SCR-04B` xác nhận hủy; ngoài khung giờ báo `ERR-REG-005` vào Nhật ký.          |
| `CMP-03-18` | Nút`★ XÁC NHẬN ĐĂNG KÝ (1 BƯỚC)`      | Primary Button      | Vô hiệu hóa khi Giỏ`Chờ gửi` rỗng, có xung đột, hoặc ngoài khung giờ.       | No       | No       | Gửi toàn bộ Giỏ`Chờ gửi` theo `BR-REG-004` (`Partial Success`) & ghi Nhật ký.       |

**Quy định hiển thị & Màu sắc `NHẬT KÝ THÔNG BÁO & LỊCH SỬ THAO TÁC`:**


| Loại thông báo                 | Màu chữ quy định         | Trường hợp áp dụng                                                                                                        | Ví dụ                                                      |
| --------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| **Thành công (Success)**        | **Xanh lá** (`#15803D`)     | Đăng ký thành công, Hủy lớp thành công, Tải ảnh TKB`.PNG`                                                           | `[16:02:17] Đăng ký thành công 2 lớp: 145201, 145202.` |
| **Lỗi (Error)**                  | **Đỏ** (`#B42318`)         | Hết sĩ số (`ERR-REG-001`/`004`), Vượt TC (`ERR-REG-002`), Trùng lịch (`ERR-REG-003`), Ngoài khung giờ (`ERR-REG-005`) | `[16:02:15] ERR-REG-004: Lớp 145310 vừa đủ sĩ số.`     |
| **Cảnh báo (Warning)**          | **Vàng cam** (`#B45309`)    | Chạm giới hạn`Đã ghim 3/3 lớp`, Cảnh báo hủy kèm lớp BT                                                             | `[16:01:50] Đã đạt giới hạn ghim tối đa 3/3 lớp.`   |
| **Thông tin / Lịch sử (Info)** | **Xanh dương** (`#1D4ED8`) | Thêm vào Giỏ, Bật/Tắt Alarm, Ghim/Bỏ ghim lớp                                                                           | `[16:02:10] Đã bật Alarm lớp 145310.`                    |

---

#### 3.4.6. `SCR-03B`: Cửa sổ `🔔 Alarm`

![SCR-03B Cửa sổ Alarm](assets/SCR-03B.png)


| ID           | Component            | Type               | Validation                                                                            | Editable | Required | Description                                                                                 |
| ------------ | -------------------- | ------------------ | ------------------------------------------------------------------------------------- | -------- | -------- | ------------------------------------------------------------------------------------------- |
| `CMP-03B-01` | Nút`[+ Thêm]`      | Action Button      | Chỉ kích hoạt khi`sĩ số hiện tại < sĩ số tối đa`; check `BR-REG-001..003`. | No       | No       | Khi lớp có chỗ trống (`59/60`), thêm trực tiếp vào Giỏ & Lưới TKB của `SCR-03`. |
| `CMP-03B-02` | Nút`[Tắt 🔔]`      | Secondary Button   | Không kiểm tra điều kiện.                                                        | No       | No       | Gỡ lớp khỏi danh sách theo dõi Alarm và ngừng gửi Email cảnh báo.                 |
| `CMP-03B-03` | Nút`Đóng` / `[X]` | Button (Secondary) | Không kiểm tra đầu vào.                                                          | No       | No       | Đóng cửa sổ Alarm và quay về`SCR-03`.                                                 |

---

#### 3.4.7. `SCR-03C`: Chế độ `📋 Toàn bộ lớp mở`

![SCR-03C Chế độ Toàn bộ lớp mở](assets/SCR-03C.png)


| ID           | Component                                                                     | Type                   | Validation                                                                                 | Editable | Required | Description                                                                               |
| ------------ | ----------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------ | -------- | -------- | ----------------------------------------------------------------------------------------- |
| `CMP-03C-01` | Thanh bộ lọc nhanh (`Đơn vị`, `Loại lớp`, `Trạng thái`, `Còn chỗ`) | Filter Bar + Dropdowns | Lọc trực tiếp danh sách lớp mở kỳ hiện tại; cập nhật tức thời.                | Yes      | No       | Default:`Tất cả`, checkbox `Còn chỗ` bỏ chọn.                                       |
| `CMP-03C-02` | Nút`[+ Thêm]` (từng dòng)                                                 | Action Button          | Chỉ kích hoạt khi lớp`Đăng ký chính thức` và còn chỗ; check `BR-REG-001..003`. | No       | No       | Thêm lớp (kèm lớp kèm) vào Giỏ & Lưới TKB trên`SCR-03` và ghi Nhật ký.       |
| `CMP-03C-03` | Nút`[🔔 Alarm]` / `[Tắt 🔔]` (từng dòng)                                  | Action Button          | Chỉ hiển thị trên các lớp đang ở trạng thái`[Đầy]`.                            | No       | No       | Bật hoặc tắt theo dõi Alarm qua Email HUST và ghi Nhật ký.                         |
| `CMP-03C-04` | Nút`[📌 Ghim]` / `[Bỏ 📌]` (từng dòng)                                    | Action Button          | Tối đa 3 lớp toàn hệ thống;**cho phép ghim cả lớp đầy**.                        | No       | No       | Ghim hoặc bỏ ghim lớp lên đầu bảng kết quả tìm kiếm`SCR-03` và ghi Nhật ký. |
| `CMP-03C-05` | Nút`Quay lại Tìm kiếm` / `[X]`                                            | Button (Secondary)     | Không kiểm tra đầu vào.                                                               | No       | No       | Đóng chế độ toàn bộ lớp mở và quay lại`SCR-03`.                                |
| `CMP-03C-06` | Ô nhập`Tìm kiếm nhanh` trong danh sách                                   | Search Input           | Tự cắt khoảng trắng; tìm gần đúng/không dấu theo Mã lớp, Mã HP, Tên HP.      | Yes      | No       | Default: trống. Kết hợp đồng thời với`CMP-03C-01`.                                 |
| `CMP-03C-07` | Nút`Tìm`                                                                    | Action Button          | Kích hoạt truy vấn theo từ khóa tại`CMP-03C-06` (`Enter` hoặc click).               | No       | No       | Thực thi tìm kiếm nhanh trên danh sách toàn bộ lớp mở.                           |

---

#### 3.4.8. `SCR-04A`: Hộp thoại Nhập nhanh nhiều mã lớp

![SCR-04A Hộp thoại Nhập nhanh](assets/SCR-04A.png)


| ID           | Component                    | Type               | Validation                                                                         | Editable | Required | Description                                                                                        |
| ------------ | ---------------------------- | ------------------ | ---------------------------------------------------------------------------------- | -------- | -------- | -------------------------------------------------------------------------------------------------- |
| `CMP-04A-01` | Ô nhập danh sách mã lớp | Textarea           | Tách mã bằng dấu phẩy`,` hoặc xuống dòng; trim khoảng trắng & bỏ rỗng. | Yes      | Yes      | Default: trống (`Ví dụ: 145201, 145405`). Dán hàng loạt mã lớp.                            |
| `CMP-04A-02` | Nút`Đóng` / `[X]`         | Button (Secondary) | Không kiểm tra đầu vào.                                                       | No       | No       | Đóng hộp thoại và quay về`SCR-03` không thay đổi Giỏ.                                    |
| `CMP-04A-03` | Nút`Thêm vào Giỏ (N)`    | Button (Primary)   | Kiểm tra từng mã theo`BR-REG-001`..`003`.                                       | No       | No       | Hiển thị động số mã hợp lệ`(N)`; thêm lớp hợp lệ vào Giỏ & báo lỗi riêng mã sai. |

---

#### 3.4.9. `SCR-04B`: Hộp thoại Xác nhận Hủy nhiều lớp

![SCR-04B Hộp thoại Xác nhận Hủy nhiều lớp](assets/SCR-04B.png)


| ID           | Component               | Type               | Validation                                                                 | Editable | Required | Description                                                                                          |
| ------------ | ----------------------- | ------------------ | -------------------------------------------------------------------------- | -------- | -------- | ---------------------------------------------------------------------------------------------------- |
| `CMP-04B-01` | Nút`Giữ lại` / `[X]` | Button (Secondary) | Không kiểm tra đầu vào.                                               | No       | No       | Hủy thao tác, giữ nguyên các lớp đã đăng ký và quay lại`SCR-03`.                        |
| `CMP-04B-02` | Nút`Đồng ý hủy`    | Button (Danger)    | Kiểm tra lại khung giờ hợp lệ theo`BR-REG-005` trước khi thực thi. | No       | No       | Hủy đồng loạt các lớp đã chọn (kèm lớp kèm), hoàn trả sĩ số & cập nhật Lưới TKB. |

---

## 4. Non-Functional Requirement (Yêu cầu phi chức năng)


| Mã NFR        | Nhóm                  | Yêu cầu chi tiết                                                                                                                                                                                                          |
| -------------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NFR-PERF-001` | Tốc độ & Chịu tải | Gợi ý tìm kiếm`< 0,5 giây`; xác nhận đăng ký `< 1,5 giây`; cập nhật sĩ số `<= 5 giây`; đáp ứng tối thiểu `15.000 sinh viên` truy cập đồng thời nhờ Phòng chờ ảo `[Giả định cho Portfolio]`. |
| `NFR-SEC-001`  | Bảo mật              | Toàn bộ trao đổi dữ liệu qua HTTPS; sinh viên chỉ xem/thao tác đúng dữ liệu MSSV của mình.                                                                                                                    |
| `NFR-REL-001`  | Độ ổn định        | Uptime`>= 99,9%` trong tuần mở cổng; Giỏ lớp dự kiến không bị mất khi rớt mạng tạm thời hoặc tải lại trang.                                                                                                 |
| `NFR-USA-001`  | Tính dễ dùng        | Giao diện co giãn phù hợp trên máy tính và điện thoại; bảng danh sách dùng`Sticky Header`; màu sắc thông báo/cảnh báo phân biệt rõ ràng.                                                             |

---

## 5. Supporting Information (Thông tin bổ trợ)

### 5.1. Ma trận Mã lỗi Hệ thống (`ERR-*`)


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

### 5.2. Tài liệu tham chiếu ngoài FS

- **Product Backlog (Agile User Stories & AC):** [03-user-stories-and-ac.md](03-user-stories-and-ac.md)
- **HTML Wireframe:** [wireframes-hust-dktc.html](wireframes-hust-dktc.html)
- **File nguồn sơ đồ Draw.io:** [02a-bpmn-as-is.drawio](02a-bpmn-as-is.drawio) · [02b-bpmn-to-be.drawio](02b-bpmn-to-be.drawio)
