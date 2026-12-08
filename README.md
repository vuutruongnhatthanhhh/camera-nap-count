sudo systemctl restart camera-count.service
sudo systemctl status camera-count.service --no-pager

## Đếm bằng camera điện thoại

1. Trên điện thoại, mở trang `/pick` qua HTTPS rồi chọn tab **Điện thoại**.
2. Cho phép trình duyệt dùng camera. Ứng dụng ưu tiên camera sau và tự đếm lượt đầu tiên sau 3 giây.
3. Đặt linh kiện trong khung xanh và giữ yên khi máy lấy ảnh. Xem số lượng, ảnh kết quả và ảnh gốc trên cùng trang. Nhấn **Bắt đầu đếm** để đếm lại.

Nếu máy chủ dùng proxy HTTPS, mở địa chỉ HTTPS của proxy. Nếu Flask trực tiếp phục vụ HTTPS, đặt `WEB_TLS_CERT` và `WEB_TLS_KEY` trong `.env` theo [mẫu cấu hình](.env.example), dùng chứng chỉ được điện thoại tin cậy và khởi động lại dịch vụ. Trình duyệt trên điện thoại cần kết nối an toàn để cấp quyền camera, nên địa chỉ `http://<IP-máy-chủ>:5001` sẽ không mở được camera của điện thoại. [Quyền camera trong trình duyệt](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
