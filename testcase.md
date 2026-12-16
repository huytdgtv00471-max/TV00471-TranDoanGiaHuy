# Danh sách Test Case — Homestay Booking Mini (SOF309)

## 1. Bảng tổng hợp
| Bộ kiểm thử | Số lượng yêu cầu | Số lượng thực hiện | Ghi chú |
| :--- | :---: | :---: | :--- |
| JUnit 5 (`com.demo.junit`) | ≥ 12 | 12 | Service (`AuthService`, `RoomService`, `BookingService`) — Phân vùng & Biên |
| TestNG (`com.demo.testng`) | ≥ 8 (≥ 3 `smoke`) | 10 (4 `smoke`, 6 `regression`) | Servlet + Mockito + `testng.xml` |
| Selenium POM (`com.demo.selenium`) | ≥ 8 | 8 | Register (2), Login (2), Rooms CRUD & Search (4) + Screenshot |
| **Tổng cộng** | **≥ 28** | **30** | |

---

## 2. JUnit 5 Test Cases (`AuthService`, `RoomService`, `BookingService`)
| ID | Tên Test Case | Điều kiện / Input | Expected Result | Actual Result | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC_JU_01 | Đăng nhập hợp lệ (`BR-AUTH-01`) | `username="admin"`, `password="Admin123"` | Trả về `User` hợp lệ có `role="ADMIN"`, `active=true` | | |
| TC_JU_02 | Đăng nhập tài khoản bị khóa (`BR-AUTH-01`) | `username="locked"`, `password="Locked123"` (`active=false`) | Ném `IllegalStateException("Tài khoản đã bị khóa")` | | |
| TC_JU_03 | Đăng nhập rỗng / sai mật khẩu (`BR-AUTH-01`, `BR-AUTH-02`) | `username=""` hoặc `password="Wrong1"` hoặc biên mật khẩu `5` / `33` ký tự hoặc có khoảng trắng | `login` trả về `null`; `isValidPassword` trả về `false` ở biên `5`, `33` và `true` ở `6`, `32` | | |
| TC_JU_04 | Đăng ký tài khoản hợp lệ (`BR-AUTH-03`) | `username`, `email`, `password` (`6..32` ký tự, có chữ + số, không whitespace), `confirmPassword` khớp | Tạo `User` với `role="USER"`, `active=true`, lưu vào `DataStore` | | |
| TC_JU_05 | Đăng ký lỗi trùng / sai định dạng (`BR-AUTH-03`) | Trùng `username` hoặc `email`, sai regex `username`/`email`, hoặc `confirmPassword` khác `password` | Ném `IllegalArgumentException`, không lưu vào `DataStore` | | |
| TC_JU_06 | Kiểm tra mã phòng `code` (`BR-ROOM-02`) | `trim().toUpperCase()`, biên độ dài `2`, `3`, `15`, `16` ký tự, ký tự lạ, trùng mã (khác hoa/thường) khi `add` vs giữ nguyên mã khi `update` | Hợp lệ `3..15` ký tự `^[A-Z0-9-]{3,15}$` không trùng; ngoài biên hoặc trùng mã khác ném `IllegalArgumentException` | | |
| TC_JU_07 | Kiểm tra tên & loại phòng (`BR-ROOM-03`, `BR-ROOM-06`) | Biên `name`: `1`, `2`, `100`, `101` ký tự; biên `type`: rỗng, `1`, `2`, `40`, `41` ký tự | Hợp lệ ở `2..100` (`name`) và `2..40` (`type`); ngoài biên ném `IllegalArgumentException` | | |
| TC_JU_08 | Kiểm tra giá & sức chứa phòng (`BR-ROOM-04`, `BR-ROOM-05`) | Biên `nightlyRate`: `0`, `1`, `50_000_000`, `50_000_001`; biên `capacity`: `-1`, `0` (`RM-005`), `20`, `21` | Hợp lệ `1..50_000_000` và `0..20` (`0` = bảo trì/tạm ngưng); vi phạm ném `IllegalArgumentException` | | |
| TC_JU_09 | Tìm kiếm, cập nhật & xóa phòng (`BR-ROOM-07`) | `search(null/"")`, `search("rm-005")` (không phân biệt hoa/thường); `update`/`delete` với `id` tồn tại và `id` không tồn tại | `search` trả đúng danh sách; `update`/`delete` đúng bản ghi hoặc ném `IllegalArgumentException` nếu thiếu `id` | | |
| TC_JU_10 | Đầu vào & giảm giá số đêm (`BR-BOOK-01`, `BR-BOOK-02`) | `nightlyRate <= 0`, `nights` ở biên `0`, `1`, `2`, `3`, `6`, `7`, `30`, `31` (`seasonCode = null` hoặc `""`) | Ném `IllegalArgumentException` khi `rate <= 0` hoặc `nights < 1` hoặc `nights > 30`; giảm `0%` (`1-2`), `10%` (`3-6`), `15%` (`7-30`) | | |
| TC_JU_11 | Ưu đãi `LOWSEASON` (`BR-BOOK-03`) | `afterStay < 1_500_000`, `afterStay = 1_500_000`, và mức `afterStay` lớn khiến `15%` vượt `500_000` | `< 1.500.000` không giảm thêm; `>= 1.500.000` giảm `15%` trên `afterStay`, trần `500.000` VNĐ | | |
| TC_JU_12 | Ưu đãi `VIPSTAY` & mã sai (`BR-BOOK-03`, `BR-BOOK-04`) | `VIPSTAY` với `afterStay` nhỏ và lớn (trần `1.000.000` VNĐ); `seasonCode = "INVALID"` | `VIPSTAY` giảm `25%` trên `afterStay`, trần `1.000.000` VNĐ; mã sai ném `IllegalArgumentException` | | |

---

## 3. TestNG Test Cases (`LoginServlet`, `RegisterServlet`, `LogoutServlet`, `RoomServlet`)
| ID | Group | Tên Test Case | Điều kiện / Mock | Expected Result | Actual Result | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_NG_01 | `smoke` | `GET /login` chưa đăng nhập | `session == null` hoặc `currentUser == null` | Forward tới `/WEB-INF/views/login.jsp` | | |
| TC_NG_02 | `smoke` | `GET /login` đã đăng nhập | `session` có `currentUser` | Chuyển hướng (`/sendRedirect`) tới `/rooms` | | |
| TC_NG_03 | `regression` | `POST /login` hợp lệ, sai, hoặc khóa | Mock `AuthService`: trả `User`, trả `null`, hoặc ném `IllegalStateException` | Hợp lệ lưu `currentUser` & redirect `/rooms`; lỗi/khóa gán `error` & forward `login.jsp` | | |
| TC_NG_04 | `smoke` | `GET /register` mở trang đăng ký | Mock `request`, `response` | Forward tới `/WEB-INF/views/register.jsp` | | |
| TC_NG_05 | `regression` | `POST /register` hợp lệ vs lỗi | Mock `AuthService.register(...)` thành công hoặc ném `IllegalArgumentException` | Hợp lệ redirect `/login?registered=true`; lỗi gán `error` & forward `register.jsp` | | |
| TC_NG_06 | `smoke` | `GET /logout` đăng xuất | Mock `session` tồn tại | Gọi `session.invalidate()` và chuyển hướng tới `/login` | | |
| TC_NG_07 | `regression` | `GET /rooms` khi chưa đăng nhập | `session == null` hoặc `currentUser == null` | Chuyển hướng về `/login`, không gọi thao tác dữ liệu | | |
| TC_NG_08 | `regression` | `GET /rooms` khi đã đăng nhập | Mock `session` có `currentUser` & `RoomService` | Gắn danh sách phòng (có hỗ trợ `keyword` tìm kiếm) & forward `/WEB-INF/views/rooms.jsp` | | |
| TC_NG_09 | `regression` | `POST /rooms` khi chưa đăng nhập | `session == null` hoặc `currentUser == null` | Chuyển hướng về `/login`, không thêm/sửa/xóa phòng | | |
| TC_NG_10 | `regression` | `POST /rooms` thao tác CRUD | Mock `session` có `currentUser` & `RoomService` (thêm/sửa/xóa/lỗi `IllegalArgumentException`) | Thực hiện đúng hành động trên `RoomService` & chuyển hướng/forward kèm thông báo phù hợp | | |

---

## 4. Selenium POM Test Cases (`login.jsp`, `register.jsp`, `rooms.jsp`)
| ID | Luồng | Tên Test Case | Các bước thực hiện | Expected Result | Actual Result | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_SE_01 | Register | Đăng ký tài khoản mới hợp lệ | Mở `RegisterPage` (`/register`), nhập `username` (gắn timestamp), `email` hợp lệ, `password` & `confirmPassword` hợp lệ -> submit | Tạo tài khoản thành công, chuyển hướng `/login?registered=true` | | |
| TC_SE_02 | Register | Đăng ký lỗi khi mật khẩu xác nhận không khớp / sai định dạng | Mở `RegisterPage`, nhập `confirmPassword` khác `password` (hoặc `password` yếu) -> submit | Ở lại `/register`, hiển thị thông báo lỗi | | |
| TC_SE_03 | Login | Đăng nhập thành công & đăng xuất | Mở `LoginPage` (`/login`), nhập `admin` / `Admin123` -> bấm `#btn-login` -> thực hiện đăng xuất | Vào `/rooms`, hiển thị `#welcome-user`; sau đăng xuất quay về `/login` | | |
| TC_SE_04 | Login | Đăng nhập thất bại (sai mật khẩu / tài khoản bị khóa) | Mở `LoginPage`, thử `admin` / `SaiPass123` và `locked` / `Locked123` | Ở lại `/login`, hiển thị thông báo lỗi / tài khoản bị khóa | | |
| TC_SE_05 | Rooms | Thêm phòng mới hợp lệ | Đăng nhập xong vào `RoomsPage` (`/rooms`), nhập mã `RM-<6 số cuối timestamp>`, tên, loại, giá, sức chứa -> bấm `#btn-save` | Phòng mới xuất hiện trong danh sách trên `/rooms` | | |
| TC_SE_06 | Rooms | Tìm kiếm phòng theo từ khóa | Trên `RoomsPage`, nhập từ khóa tìm kiếm (ví dụ mã/tên/loại phòng) và lọc/tìm kiếm | Danh sách hiển thị đúng các phòng khớp từ khóa (không phân biệt hoa/thường) | | |
| TC_SE_07 | Rooms | Sửa phòng hiện có (`#btn-edit-{id}`) | Trên `RoomsPage`, bấm `#btn-edit-{id}` của phòng test, sửa tên/giá/sức chứa -> bấm `#btn-save` | Cập nhật đúng bản ghi hiện có (không tạo phòng trùng), hiển thị giá trị mới | | |
| TC_SE_08 | Rooms | Xóa phòng test | Trên `RoomsPage`, thực hiện xóa phòng test vừa tạo/sửa | Phòng bị xóa khỏi danh sách trên `/rooms` | | |
