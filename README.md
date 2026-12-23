# Xin chào, mình là Trần Đức Biền 👋

[Xem website cá nhân và thử mô phỏng mạng LAN](https://bien16620-utc.github.io/)

**Sinh viên năm nhất ngành Công nghệ thông tin · Trường Đại học Giao thông vận tải (UTC)**

Mình đang học về quản trị mạng và an toàn thông tin. Mục tiêu của mình là trở thành **SOC Analyst**, người theo dõi cảnh báo, phân tích dấu hiệu bất thường và hỗ trợ xử lý sự cố bảo mật.

## Mình đang học gì?

| Chủ đề | Công cụ | Nội dung thực hành |
| :--- | :--- | :--- |
| Lập trình | C, Flowgorithm | Vẽ lưu đồ, viết chương trình và thử các trường hợp đầu vào khác nhau. |
| Hệ điều hành và ảo hóa | Ubuntu, VMware, VirtualBox | Tạo máy ảo Linux và tìm hiểu cách máy ảo kết nối mạng. |
| Mạng máy tính | Windows Command Prompt | Đọc cấu hình IP, kiểm tra kết nối và theo dõi đường đi của gói tin. |

## Một câu hỏi mình đang tìm hiểu

**Nếu `ping` hết thời gian chờ, có thể kết luận website đã ngừng hoạt động chưa?**

Chưa. Máy chủ có thể vẫn phục vụ trang web qua HTTPS dù không trả lời gói ICMP. Mình dùng bốn câu hỏi để kiểm tra từng phần của kết nối.

- **Máy đang dùng cấu hình nào?** Dùng `ipconfig /all` để xem địa chỉ IP, cổng mặc định và máy chủ DNS.
- **Tên miền có phân giải được không?** Dùng `nslookup` để xem địa chỉ mà DNS trả về.
- **Đích có phản hồi ICMP không?** Dùng `ping` để xem thời gian phản hồi và tỷ lệ mất gói.
- **Những chặng nào có phản hồi?** Dùng `tracert` để theo dõi đường đi. Một dấu `*` chỉ cho biết lần thăm dò đó đã hết thời gian chờ.

Cuối cùng, mình mở trang bằng trình duyệt để kiểm tra trực tiếp dịch vụ HTTPS.

## Mục tiêu trong bốn năm đại học

- **Năm 1–2** · Nắm chắc lập trình C, thuật toán, Linux và kiến thức mạng cơ bản.
- **Năm 3–4** · Thực hành cấu hình mạng, tập đọc nhật ký hệ thống và phân tích cảnh báo bảo mật.
- **Mục tiêu chứng chỉ** · Ôn tập và dự thi Cisco CCNA (200-301) trước khi tốt nghiệp.

---

[Hồ sơ GitHub](https://github.com/bien16620-utc) · [Các kho mã nguồn](https://github.com/bien16620-utc?tab=repositories)
