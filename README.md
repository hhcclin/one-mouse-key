# one-mouse-key
# 🖱️ Remote Control PC (LAN & Tailscale)

Công cụ điều khiển chuột và bàn phím từ Máy 1 sang Máy 2 siêu nhẹ, độ trễ cực thấp thông qua giao thức UDP. Hỗ trợ hoạt động mượt mà cả trong mạng nội bộ (**LAN/Wi-Fi**) lẫn từ xa qua Internet thông qua **Tailscale**.

---Zalo 0787789195
Telegram @linhhcc---

## ✨ Tính năng nổi bật

* **Độ trễ cực thấp:** Sử dụng giao thức UDP (`SOCK_DGRAM`) giúp phản hồi thao tác chuột và phím gần như tức thì, cực kỳ phù hợp để treo game, làm việc từ xa hoặc điều khiển máy phụ.
* **Tự động co giãn tỷ lệ màn hình:** Chuột di chuyển khớp tọa độ chính xác ngay cả khi 2 máy có độ phân giải màn hình khác nhau (ví dụ từ Full HD sang 2K/4K).
* **Khóa thao tác thông minh:** Khi bật chế độ điều khiển, toàn bộ chuột và bàn phím trên Máy 1 sẽ được tạm khóa (không gây bấm nhầm trên Máy 1) và chuyển thẳng sang Máy 2.
* **Tự động lưu IP:** Ghi nhớ địa chỉ IP đã kết nối ở lần trước vào file `ip_config.txt`, mở lên là dùng ngay không cần nhập lại.
* **Phím tắt tiện lợi & An toàn:** Bật/tắt nhanh bằng `F9` và tích hợp phím thoát hiểm khẩn cấp `Esc`.

---

## 🚀 Hướng dẫn sử dụng

### 1. Chuẩn bị kết nối mạng
* **Nếu 2 máy chung mạng Wi-Fi / LAN:** Lấy địa chỉ IPv4 của Máy 2 (thường có dạng `192.168.1.x`).
* **Nếu 2 máy ở xa qua Internet:** Cài đặt [Tailscale](https://tailscale.com) trên cả 2 máy, đăng nhập chung tài khoản (hoặc Share Node) và lấy địa chỉ IP Tailscale của Máy 2 (có dạng `100.x.x.x`).

### 2. Chạy ứng dụng
1. **Trên Máy 2 (Máy nhận lệnh):** Mở ứng dụng nhận tín hiệu (Client/Receiver) để mở cổng `5555`. *(Lưu ý: Bấm **Allow access** nếu Windows Firewall hỏi quyền truy cập mạng).*
2. **Trên Máy 1 (Máy điều khiển):** Mở file `RemoteControl.exe`.
3. Nhập địa chỉ **IP của Máy 2** vào ô trống.
4. Nhấn nút **"Bật điều khiển"** hoặc bấm phím **`F9`** để bắt đầu.

---

## ⌨️ Phím tắt điều khiển

| Phím tắt | Chức năng |
| :--- | :--- |
| **`F9`** | Bật / Tắt chế độ điều khiển từ xa |
| **`Esc`** | Phím thoát hiểm (Ngắt điều khiển ngay lập tức, trả chuột/phím về Máy 1) |

> **Lưu ý cho người dùng Laptop:** Nếu bàn phím đang khóa hàng phím chức năng, hãy bấm tổ hợp **`Fn + F9`** để kích hoạt.

---

## 🛠️ Tự đóng gói từ mã nguồn (Dành cho Developer)

Nếu bạn muốn tự chỉnh sửa code Python và đóng gói lại thành file `.exe`:

1. Cài đặt các thư viện cần thiết:
   ```bash
   python -m pip install pynput pyinstaller
   ```

2. Chạy lệnh đóng gói ra 1 file `.exe` duy nhất:
   ```bash
   python -m PyInstaller --noconfirm --onefile --windowed --collect-all pynput server_gui2.py
   ```
3. Lấy file thành phẩm trong thư mục `dist/`.

---

## ⚠️ Lưu ý nhỏ
* Công cụ chỉ truyền tải tín hiệu **chuột và bàn phím** (không truyền hình ảnh). Nếu điều khiển máy ở xa không nhìn thấy màn hình, bạn có thể kết hợp chia sẻ màn hình qua Discord, Google Meet hoặc Ultraview.
* Đảm bảo cổng **UDP `5555`** trên Máy 2 không bị tường lửa hoặc phần mềm diệt virus chặn.

