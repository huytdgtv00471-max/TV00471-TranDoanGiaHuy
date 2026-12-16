# Danh sách Test Case — Homestay Booking Mini (SOF309)

## 1. Bảng tổng hợp
| Bộ kiểm thử | Số lượng yêu cầu | Số lượng thực hiện | Ghi chú |
| :--- | :---: | :---: | :--- |
| JUnit 5 (`com.demo.junit`) | ≥ 12 | 12 | Service & Phân vùng/Giá trị biên |
| TestNG (`com.demo.testng`) | ≥ 8 (≥ 3 `smoke`) | 8 (4 `smoke`) | Servlet + Mockito |
| Selenium POM (`com.demo.selenium`) | ≥ 8 | 8 | E2E UI + Screenshot |
| **Tổng cộng** | **≥ 28** | **28** | |

---

## 2. JUnit 5 Test Cases (`AuthService`, `RoomService`, `BookingService`)
| ID | Tên Test Case | Điều kiện / Input | Expected Result | Actual Result | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC_JU_01 | Đăng nhập thành công với tài khoản hợp lệ | `username="admin", password="Admin123"` | Trả về đối tượng `User` có `role="ADMIN"` | | |
| TC_JU_02 | Đăng nhập thất bại do sai mật khẩu | `username="admin", password="WrongPassword"` | Trả về `null` hoặc ném ngoại lệ xác thực (tùy thiết kế `AuthService`) | | |
| TC_JU_03 | Đăng nhập thất bại với username rỗng/không tồn tại | `username="", password="Admin123"` hoặc user không có trong `DataStore` | Trả về `null` hoặc báo lỗi tài khoản không tồn tại | | |
| TC_JU_04 | Đăng ký tài khoản mới hợp lệ | `username`, `password`, thông tin hợp lệ, chưa trùng | Tạo `User` mới thành công, lưu vào `DataStore` | | |
| TC_JU_05 | Đăng ký thất bại khi trùng username | `username` đã tồn tại trong `DataStore` | Từ chối đăng ký / trả về `false` hoặc ngoại lệ trùng lặp | | |
| TC_JU_06 | Lấy danh sách phòng khả dụng | Dữ liệu phòng có cả phòng trống và phòng đã đặt | Trả về danh sách phòng thỏa điều kiện khả dụng | | |
| TC_JU_07 | Tìm kiếm/lọc phòng theo biên số khách / giá | Giá trị biên min/max (`capacity` hoặc `price`) hợp lệ và ngoài biên | Trả về đúng danh sách theo phân vùng tương đương & giá trị biên | | |
| TC_JU_08 | Kiểm tra chi tiết phòng theo ID hợp lệ | `roomId` tồn tại trong `RoomService` | Trả về đúng thông tin `Room` tương ứng | | |
| TC_JU_09 | Kiểm tra phòng với ID không tồn tại | `roomId` không có trong dữ liệu | Trả về `null` hoặc ném ngoại lệ phù hợp | | |
| TC_JU_10 | Đặt phòng hợp lệ khi phòng còn trống | User hợp lệ, phòng trống, số ngày/khách hợp lệ | Đặt phòng thành công, cập nhật trạng thái phòng | | |
| TC_JU_11 | Đặt phòng thất bại khi phòng đã được đặt | Phòng đã ở trạng thái đã đặt / trùng lịch | Từ chối đặt phòng, không ghi đè trạng thái | | |
| TC_JU_12 | Tính tiền / giá trị biên số đêm lưu trú | Số đêm / số lượng ở biên thấp nhất (`1`) và biên trên theo rule | Tính đúng tổng tiền theo đơn giá và quy tắc nghiệp vụ | | |

---

## 3. TestNG Test Cases (`LoginServlet`, `RegisterServlet`, `LogoutServlet`, `RoomServlet`)
| ID | Group | Tên Test Case | Điều kiện / Mock | Expected Result | Actual Result | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_NG_01 | `smoke` | `LoginServlet.doGet` khi chưa đăng nhập | Mock `request`, `response`, `session == null` | Forward về `/WEB-INF/views/login.jsp` | | |
| TC_NG_02 | `smoke` | `LoginServlet.doPost` đăng nhập thành công | Mock `AuthService` trả về `User` hợp lệ, mock `session` | Lưu user vào session và redirect sang trang danh sách phòng (`/rooms`) | | |
| TC_NG_03 | `regression` | `LoginServlet.doPost` sai thông tin đăng nhập | Mock `AuthService` trả về `null` | Forward lại `login.jsp` kèm thông báo lỗi | | |
| TC_NG_04 | `smoke` | `RegisterServlet.doGet` mở trang đăng ký | Mock `request`, `response` | Forward về `/WEB-INF/views/register.jsp` | | |
| TC_NG_05 | `regression` | `RegisterServlet.doPost` đăng ký hợp lệ vs trùng user | Mock `AuthService` thành công / thất bại | Thành công redirect login; trùng user forward lại `register.jsp` có lỗi | | |
| TC_NG_06 | `smoke` | `LogoutServlet.doGet` / `doPost` đăng xuất | Mock `session` đang có user đăng nhập | Invalidate session và redirect về trang đăng nhập/trang chủ | | |
| TC_NG_07 | `regression` | `RoomServlet.doGet` xem danh sách phòng | Mock `RoomService` trả về list `Room` | Gắn attribute danh sách phòng và forward về `/WEB-INF/views/rooms.jsp` | | |
| TC_NG_08 | `regression` | `RoomServlet.doPost` đặt phòng từ form | Mock `BookingService` / `RoomService`, tham số hợp lệ/không hợp lệ | Cập nhật kết quả đặt phòng và forward/redirect đúng route | | |

---

## 4. Selenium POM Test Cases (`login.jsp`, `register.jsp`, `rooms.jsp`)
| ID | Tên Test Case | Các bước thực hiện | Expected Result | Actual Result | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC_SE_01 | Đăng nhập thành công trên trình duyệt | Mở `LoginPage`, nhập `admin` / `Admin123` -> bấm `#btn-login` | Chuyển hướng `/rooms`, hiển thị `#welcome-user` | | |
| TC_SE_02 | Đăng nhập thất bại khi sai mật khẩu | Mở `LoginPage`, nhập `admin` / `SaiPass123` -> bấm `#btn-login` | Ở lại trang login, hiển thị thông báo lỗi đăng nhập | | |
| TC_SE_03 | Đăng nhập thất bại khi để trống trường | Mở `LoginPage`, để trống username/password -> bấm `#btn-login` | Hiển thị cảnh báo validate hoặc thông báo lỗi | | |
| TC_SE_04 | Đăng ký tài khoản mới thành công | Mở `RegisterPage`, nhập thông tin hợp lệ mới -> bấm nút đăng ký | Tạo tài khoản thành công, chuyển về trang đăng nhập hoặc thông báo thành công | | |
| TC_SE_05 | Đăng ký thất bại khi trùng tên đăng nhập | Mở `RegisterPage`, nhập username đã tồn tại -> bấm nút đăng ký | Hiển thị thông báo lỗi trùng tên đăng nhập | | |
| TC_SE_06 | Hiển thị danh sách phòng trên `rooms.jsp` | Sau khi đăng nhập, điều hướng tới `RoomsPage` | Danh sách phòng hiển thị đầy đủ tên, giá, trạng thái | | |
| TC_SE_07 | Đặt phòng thành công trên giao diện `rooms.jsp` | Trên `RoomsPage`, chọn phòng trống -> nhập thông tin (nếu có) -> bấm nút đặt phòng | Hiển thị thông báo đặt phòng thành công, cập nhật trạng thái phòng | | |
| TC_SE_08 | Đăng xuất khỏi hệ thống | Trên `RoomsPage`, bấm nút đăng xuất (`Logout`) | Hủy phiên đăng nhập, điều hướng về trang đăng nhập (`login.jsp`) | | |
