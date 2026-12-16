## Phần 1: Test Plan Ngắn gọn (Y2)

### 1. Mục tiêu kiểm thử
- Kiểm chứng các chức năng nghiệp vụ và luồng giao diện của hệ thống **Homestay Booking Mini** bám sát đặc tả chuẩn `BUSINESS_RULES.md`: Xác thực (`AuthService`, `LoginServlet`, `RegisterServlet`, `LogoutServlet`), Quản lý phòng (`RoomService`, `RoomServlet`, `rooms.jsp`), và Tính hóa đơn đặt phòng (`BookingService`).
- Phát hiện sớm và ghi nhận trung thực các sai lệch (bug) giữa mã nguồn `src/main/` và đặc tả chuẩn `BUSINESS_RULES.md` mà **không chỉnh sửa mã nguồn phần DEV**.

### 2. Phạm vi kiểm thử
- **Trong phạm vi:**
  - **JUnit 5 (`com.demo.junit`):** Unit test cho `AuthService`, `RoomService`, `BookingService` (tối thiểu 12 test case, gồm phân vùng tương đương, giá trị biên và negative test).
  - **TestNG (`com.demo.testng` + `testng.xml`):** Servlet test với Mockito cho `LoginServlet`, `RegisterServlet`, `LogoutServlet`, `RoomServlet` (tối thiểu 8 test case, phân nhóm `smoke` và `regression`, có ít nhất 3 test case `smoke`).
  - **Selenium WebDriver (`com.demo.selenium`):** E2E UI test theo mô hình POM (`pages/` và `tests/`) cho luồng Đăng ký (`/register`), Đăng nhập (`/login`), và CRUD + Tìm kiếm phòng (`/rooms`) (tối thiểu 8 test case) kèm báo cáo và screenshot.
  - **Báo cáo & CI/CD:** Maven Surefire Report, TestNG HTML/Extent Report, Screenshot, và GitHub Actions workflow.
- **Ngoài phạm vi:**
  - Không sửa code ứng dụng trong `src/main/`.
  - Không kiểm thử tải (load/stress test) hoặc các nghiệp vụ nằm ngoài `BUSINESS_RULES.md`.

### 3. Công cụ & Môi trường kiểm thử
- **Ngôn ngữ & Build:** Java 17, Apache Maven 3.9+ (`-Pjunit`, `-Ptestng`, `-Pselenium`).
- **Framework kiểm thử:** JUnit 5, TestNG, Mockito, Selenium WebDriver.
- **Server & Trình duyệt:** Embedded Tomcat 10.1 (`AppServer` chạy tại `http://localhost:8080`), Chrome / Headless Chrome (`--headless=new` trên CI).
- **Báo cáo & CI/CD:** Maven Surefire, TestNG Report / ExtentReports, ảnh chụp màn hình (PNG), và GitHub Actions.

### 4. Chiến lược dữ liệu kiểm thử
- **JUnit 5:** Gọi `DataStore.getInstance().reset()` trước mỗi test case (`@BeforeEach`) để cô lập trạng thái; kết hợp dữ liệu mẫu (`admin`/`Admin123`, `staff`/`Staff123`, `locked`/`Locked123`, `RM-001`–`RM-005`) với các giá trị biên (độ dài mật khẩu 6–32, `capacity = 0`, số đêm 1–30, ngưỡng `LOWSEASON` và `VIPSTAY`).
- **TestNG:** Mock `HttpServletRequest`, `HttpServletResponse`, `HttpSession`, `RequestDispatcher` và các Service để cô lập tầng Servlet.
- **Selenium:** Sử dụng dữ liệu động gắn timestamp (ví dụ `username` và mã phòng `RM-<6 số cuối timestamp>` khớp regex `^[A-Z0-9-]{3,15}$`) để chạy lặp lại nhiều lần trên RAM của `AppServer` mà không bị trùng dữ liệu.

### 5. Tiêu chí Pass / Fail & Hoàn thành
- **Pass:** Hành vi thực tế (giá trị trả về, ngoại lệ, redirect/forward, hiển thị UI) khớp đúng theo `BUSINESS_RULES.md`.
- **Fail:** Hành vi thực tế sai lệch so với `BUSINESS_RULES.md` (kể cả khi do bug sẵn có trong `src/main/`), ghi nhận trung thực vào `testcase.md` và `AI_EVIDENCE.md`.
- **Tiêu chí hoàn thành:** Đạt tối thiểu 28 test case trên cả 3 bộ kiểm thử, xuất đủ báo cáo và screenshot, chạy được trên GitHub Actions (bao gồm `mvn test -Ptestng -Dgroups=smoke`).
