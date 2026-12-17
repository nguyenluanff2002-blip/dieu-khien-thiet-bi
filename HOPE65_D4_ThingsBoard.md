# Kết nối HOPE65 với ThingsBoard Cloud

Dùng **một Device cho ESP32**. Master, Node 1, Node 2 và Node 3 dùng chung đường truyền này. Nếu Node 1 và Node 2 đã lên Cloud, chọn đúng Device đó. Không cần tạo token riêng cho biến tần.

## 1. Chuẩn bị thiết bị và token

1. Vào ThingsBoard Cloud → **Entities → Devices**. Chọn thiết bị ESP32 hiện có hoặc thêm một thiết bị tên `LoRa-HOPE65`, dùng profile mặc định.
2. Mở **Credentials** hoặc **Manage credentials → Access token**. Chép token vào máy cá nhân. Đây là token thiết bị, khác với Device ID và mật khẩu đăng nhập Cloud.
3. Xem địa chỉ MQTT trong **Check connectivity → MQTT**. Chỉ điền hostname. Máy chủ có thể khác nhau theo vùng tài khoản.
4. Nếu đã dùng thông tin thật trong các ZIP cũ, hãy thay token thiết bị, mật khẩu Wi-Fi, mật khẩu AP và secret Google Sheets đã chia sẻ. ZIP mới để trống các trường riêng tư. Các bản cũ vẫn có thể tồn tại trong lịch sử Git. Giới hạn quyền điều khiển cho người vận hành được phép.

## 2. Các biến trong code ESP32

Mở `HOPE65_D4_ESP32/HOPE65_D4_ESP32.ino` trong Arduino IDE và chọn tab **HOPE65_D4_Config.h**. Giữ các tệp `.h` cùng thư mục với `.ino`. Chỉ sửa bản trên máy cá nhân.

| Biến | Cách điền |
|---|---|
| `THINGSBOARD_HOST` | Mặc định `mqtt.thingsboard.cloud`. Nếu trang kết nối cung cấp `mqtt.eu.thingsboard.cloud` thì dùng tên đó. Không thêm https, đường dẫn hay số cổng. |
| `THINGSBOARD_PORT` | Giữ `8883`. ESP32 dùng MQTT qua TLS, kiểm tra chứng chỉ máy chủ và đồng bộ giờ qua NTP. |
| `WIFI_SSID`, `WIFI_PASSWORD` | Tên và mật khẩu Wi-Fi 2,4 GHz nếu nhập trực tiếp. Có thể để trống nếu dùng D27. |
| `THINGSBOARD_TOKEN_DEFAULT` | Dán Access Token của Device giữa hai dấu ngoặc kép nếu cấu hình trực tiếp. Để trống nếu dùng D27. |
| `WIFI_MANAGER_AP_PASSWORD` | Tự đặt mật khẩu 8–63 ký tự cho điểm phát cấu hình của ESP32. Để trống sẽ vô hiệu hóa mở trang bằng D27. |
| `NODE3_ALLOW_CONTROL` | Ban đầu giữ `false` để chỉ giám sát Node 3. Sau khi thử an toàn, đổi thành `true` và nạp lại ESP32. Cờ này không khóa nút tại chỗ hoặc điều khiển Node 1, 2. |
| `GS_WEB_APP_URL`, `GS_SECRET` | Tùy chọn. Chỉ điền nếu dùng Google Sheets cho Node 1, 2. Để trống sẽ tắt gửi Sheets. |

**Cách dùng D27.** Đặt `WIFI_MANAGER_AP_PASSWORD`, nạp sketch, giữ D27 xuống GND khoảng 5 giây. Kết nối điện thoại vào `NODE12-SETUP-xxxxxx` bằng mật khẩu vừa đặt, mở `http://192.168.4.1`, chọn **Configure WiFi**, nhập Wi-Fi và **ThingsBoard Token**, rồi lưu. LED D4 chớp khi mở cấu hình và sáng liên tục khi có Wi-Fi. Đèn này không xác nhận MQTT đã kết nối.

**ESP32 đã cấu hình từ trước.** Wi-Fi và token đã lưu trên ESP32 được ưu tiên so với các giá trị mặc định trong code. Khi thay token, dùng D27 để nhập token mới. Nếu để trống ô token trong portal, ESP32 giữ token trước đó. Không cần xóa toàn bộ Flash.

## 3. Nạp ba bo

- STM32CubeIDE → Import → Existing Projects into Workspace → chọn `HOPE65_D4_Master` và `HOPE65_D4_Node3`. Clean và Build, không Generate Code từ .ioc. Cập nhật cả hai vì gói LoRa Node 3 đã thêm hai trường. Giữ nguyên Node 1 và Node 2.
- Arduino IDE → ESP32 Dev Module (DevKit/WROOM-32). Cấu hình đã kiểm tra dùng **Arduino-ESP32 2.0.17**, WiFiManager 2.0.17, PubSubClient 2.8, ArduinoJson 7.3.1. Code dùng gói chứng chỉ tích hợp của phiên bản core này.
- UART 115200 8N1, PA9 Master → GPIO16 ESP32, PA10 Master ← GPIO17 ESP32, chung GND. Giữ nguyên dây Modbus và LoRa.
- Mở Serial Monitor ở 115200. Đợi Wi-Fi, NTP, dòng `[MQTT] ThingsBoard Cloud CONNECTED` và `[TB3]`. Trong **Devices → thiết bị ESP32 → Latest telemetry**, kiểm tra `node3_online` và `node3_rs485` đều là true. Không cần tạo thủ công các biến telemetry.

## 4. Nhập dashboard theo ảnh

1. Trong **Dashboards**, nhấn **+ → Import dashboard** và chọn `HOPE65_D4_Dashboard.json` đã giải nén.
2. Vào chế độ sửa → **Entity aliases** → chọn `ESP32_HOPE65`. Mẫu tìm thiết bị theo tên `LoRa-HOPE65`. Để tránh gán nhầm, đổi bộ lọc sang **Single entity → Device** và chọn chính xác Device đã lấy token ở bước 1. Lưu alias rồi lưu dashboard.
3. Kiểm tra cả bảy widget trên hai hàng đầu và ba ô trạng thái ở cuối. Các giá trị cũ có thể vẫn hiển thị khi đứt mạng. Kiểm tra thời điểm nhận dữ liệu và trạng thái của Device trước khi thao tác.

### Nếu tự cấu hình từng widget

Dùng chung alias cho Datasource của ô hiển thị và Target device của ô điều khiển. Chọn **Latest telemetry / Timeseries** để tự cập nhật khi xoay EC11 hoặc nhấn nút tại Master hay Node 3. Không dùng shared attributes để ghi lệnh. Tắt **Persistent RPC**, đặt timeout 15000 ms, giữ kiểu boolean hoặc số khi chuyển đổi tham số.

| Widget | Giá trị đọc từ Timeseries | RPC ghi | RPC đọc nếu cần |
|---|---|---|---|
| Digital gauge, 0–50 Hz, 2 số lẻ | `node3_out_hz` | — | — |
| Switch control Bật/Tắt | `node3_run` | `setRun3` | `getRun3` |
| Knob control, 0–50 Hz, 2 số lẻ | `node3_set_hz` | `setFrequency3` | `getFrequency3` |
| Simple card Điện áp, V | `node3_voltage_v` | — | — |
| Simple card Dòng điện, A | `node3_current_a` | — | — |
| Switch control Thuận | `node3_forward` | `setForward3` | `getForward3` |
| Switch control Nghịch | `node3_reverse` | `setReverse3` | `getReverse3` |

- **Switch control** → Retrieve value method → Timeseries → Value key theo bảng. Set value method đúng tên RPC. Hàm chuyển đổi là `return value;`.
- **Knob control** → Initial state → Get time series → `node3_set_hz`. Value change → Execute RPC → `setFrequency3` → Value. Gửi **25.5** cho 25,50 Hz. ESP32 tự quy đổi sang 2550. Các cập nhật khi kéo được gộp trong 250 ms.
- Nếu bản Cloud dùng tên mục khác, tìm phần Settings hoặc Appearance của widget. Dùng RPC đọc một lần chỉ cho giá trị ban đầu. Timeseries mới theo dõi các thay đổi tại chỗ liên tục.

## 5. Đồng bộ và thử lệnh

Cách ly tải và thử với bộ mô phỏng Modbus trước. Xác nhận đúng địa chỉ thiết bị, mạch dừng khẩn cấp và liên động phần cứng. Sau đó mới chuyển `NODE3_ALLOW_CONTROL` thành `true` rồi nạp ESP32. Không dùng Cloud hoặc LoRa thay cho mạch an toàn. Mất mạng không tự động dừng động cơ.

1. Xoay EC11 tại Node 3 và Master. Kiểm tra `node3_set_hz` thay đổi trên dashboard. Gauge hiển thị tần số ra, do đó có thể vẫn bằng 0 khi đã đặt tần số và động cơ dừng.
2. Khi `node3_ready=true`, bật **Thuận** hoặc **Nghịch** để chọn chiều. Hai công tắc loại trừ nhau, có một chiều được chọn ngay cả khi đang dừng. Muốn đổi chiều, bật công tắc còn lại. Không cần tắt chiều đang chọn. Lệnh chọn chiều không tự chạy động cơ.
3. Bật **Bật/Tắt** rồi kiểm tra `node3_state` và tần số thực. Để đảo chiều, tắt chạy, đợi `STOP`, tần số ra 0 Hz và `node3_ready=true`, chọn chiều rồi bật lại. Điều kiện này áp dụng cho lệnh Cloud. PB15/PB13 tại chỗ giữ logic gốc.
4. Nhấn PB12 tại Node 3 hoặc PB0 trong màn hình chi tiết Node 3 trên Master. Kiểm tra công tắc Cloud cập nhật. Thay đổi trên Cloud đi qua ESP32 → Master → LoRa → Node 3. Master có thể đang ở menu hoặc xem Node khác.
5. Khi cần thử trong RPC Debug Terminal, dùng `getFrequency3` với params `null` hoặc `getRun3` với params `null` để đọc. Ví dụ ghi khi tải đã cách ly gồm `setFrequency3` với số `10.5`, `setForward3` với `true` và `setRun3` với `false` để yêu cầu dừng. Không dùng chuỗi "true" hoặc "10.5".

### Đọc trạng thái và xử lý lỗi

| Biến hoặc thông báo | Ý nghĩa |
|---|---|
| `node3_control_enabled` | ESP32 đã bật quyền ghi cho Node 3. |
| `node3_run` / `node3_state` | Lệnh chạy đã nhận / phản hồi thực từ 0x3000 gồm FWD, REV, STOP, UNKNOWN hoặc lỗi đường truyền. |
| `node3_online` / `node3_rs485` | Master nhận báo cáo LoRa gần đây / Node 3 báo kết nối Modbus tốt. Cloud dùng ngưỡng mất gói 6,5 giây và UART 5 giây, khác với timeout màn hình cũ. |
| `node3_ready` | Đủ điều kiện nhận START hoặc đổi chiều từ Cloud. Phải có phản hồi dừng và tần số ra 0 trong 2 giây gần đây, không có lệnh ghi đang chờ. |
| `node3_result` | IDLE, PENDING, NODE_ACK hoặc lỗi gần nhất. NODE_ACK xác nhận Node 3 nhận lệnh. Cần đối chiếu `node3_state` và `node3_out_hz` để biết động cơ thực sự làm gì. |
| READ_ONLY, NOT_STOPPED, SELECT_DIRECTION | Kiểm tra cờ cho phép ghi, đợi đủ điều kiện dừng hoặc bật chiều cần chọn. |
| BUSY, STALE, SUPERSEDED, REJECTED | Lệnh khác đang xử lý, trạng thái đã đổi hoặc lệnh bị thay thế. Kiểm tra trạng thái trước khi thao tác lại. STOP được ưu tiên. |
| OFFLINE, RS485, NODE_TIMEOUT, MASTER_TIMEOUT | Kiểm tra UART, LoRa và Modbus. Khi thiếu ACK, kết quả có thể chưa rõ. Không tự động gửi lại START từ dashboard. |
| Wi-Fi đã sáng nhưng MQTT chưa kết nối | Kiểm tra hostname, giờ NTP, cổng 8883, token lưu trong ESP32 và mạng Internet. Không tắt xác minh chứng chỉ. |

Không bật gửi lại lệnh khi Device kết nối lại. Đường MQTT có TLS. Đoạn LoRa dùng giao thức gốc, chưa xác thực mật mã người gửi. Không dùng hệ thống này làm lớp bảo vệ duy nhất cho thiết bị công nghiệp.

## Kiểm tra mô phỏng tùy chọn trên Linux

Trong thư mục gốc đã giải nén của bản đầy đủ, đặt biến `ARDUINOJSON_SRC` thành đường dẫn đến thư mục `src` của ArduinoJson 7.3.1. Các lệnh này chỉ dùng GPIO, UART, LoRa và Modbus mô phỏng, không gửi lệnh lên mạng.

```bash
bash tests/d4_check.sh
g++ -std=c++11 -I"$ARDUINOJSON_SRC" tests/d4_cloud.cpp -o test_cloud
./test_cloud
python3 tests/d4_bridge.py "$ARDUINOJSON_SRC"
```
