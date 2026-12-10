# Ga Huế – Trung tâm điều hành

Trang tải bản cài đặt và hướng dẫn sử dụng. Phiên bản hiện tại: **1.0.0**.

## Tải về

| Máy | Tệp | Ghi chú |
|---|---|---|
| Windows 64 bit | [**GaHue-Setup-1.0.0.exe**](https://github.com/dienmoc86/ga-hue-tai-ve/releases/download/v1.0.0/GaHue-Setup-1.0.0.exe) (27 MB) | Tệp cài đặt, không phải cài thêm gì. |
| Mac | [**GaHue-1.0.0.zip**](https://github.com/dienmoc86/ga-hue-tai-ve/releases/download/v1.0.0/GaHue-1.0.0.zip) (8 MB) | Cần cài Node.js bản LTS trước. Làm theo mục 2 của hướng dẫn. |
| Mọi máy | [**HUONG-DAN.html**](https://github.com/dienmoc86/ga-hue-tai-ve/releases/download/v1.0.0/HUONG-DAN.html) | Hướng dẫn đầy đủ. Tải về rồi bấm đúp để mở bằng trình duyệt. |

Các phiên bản khác nằm ở trang [Releases](https://github.com/dienmoc86/ga-hue-tai-ve/releases).

## Cài trên Windows

1. Tải **GaHue-Setup-1.0.0.exe** về rồi bấm đúp.
2. Nếu Windows hiện bảng xanh “Windows protected your PC”: bấm **More info** → **Run anyway**. Bảng này hiện vì tệp chưa có chữ ký số.
3. Bấm **Cài đặt** và chờ đến khi xong. Không cần quyền quản trị máy.
4. Mở ứng dụng bằng biểu tượng **Ga Huế** trên màn hình hoặc trong menu Start. Một cửa sổ màu đen hiện ra và trình duyệt tự mở ứng dụng; giữ cửa sổ đó mở trong lúc dùng.
5. Lần đầu, nếu tường lửa Windows hỏi: đánh dấu **Private networks** rồi bấm **Allow access**. Có bước này điện thoại cùng wifi mới vào được.

## Việc nên làm ngay sau khi cài

- **Đặt mật khẩu:** vào **Cài đặt** (biểu tượng bánh răng) → **Đăng nhập và truy cập** → **Đặt mật khẩu**. Chưa đặt thì ai cùng mạng wifi cũng mở được ứng dụng.
- **Bật trợ lý AI** (không bắt buộc): **Cài đặt** → **Trợ lý AI**, dán khoá Claude API rồi bấm **Lưu khoá**.
- **Bắt đầu dữ liệu thật:** trang **Tổng quan** → **Xoá dữ liệu mẫu**.

## Dùng trên điện thoại

1. Điện thoại bắt cùng mạng wifi với máy đang chạy ứng dụng.
2. Xem địa chỉ ở **Cài đặt** → **Đăng nhập và truy cập** → **Mở trên điện thoại** (dạng `http://192.168.1.20:8787`), gõ địa chỉ đó vào trình duyệt điện thoại.

## Nâng cấp và gỡ cài đặt

- Khi có phiên bản mới: tắt ứng dụng rồi chạy tệp Setup mới. Bản mới cài đè lên bản cũ, dữ liệu giữ nguyên.
- Gỡ cài đặt từ menu Start → **Ga Huế** → **Gỡ cài đặt**. Thư mục `data` chứa dữ liệu được giữ lại.

Cách sao lưu và xử lý sự cố có trong **HUONG-DAN.html**.
