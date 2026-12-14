# Bài 5: Phân tích Kiến trúc Cảnh báo — Grafana Alerts vs. Prometheus Alertmanager

## 1. Tóm tắt kiến nghị kiến trúc
Trong môi trường Production, hệ thống giám sát cần tuân thủ nguyên tắc **tách biệt tầng hiển thị (Visualization) khỏi tầng cảnh báo lõi (Alerting Engine)**. Do đó, việc sử dụng **Prometheus kết hợp Alertmanager** làm hệ thống cảnh báo chính là lựa chọn tối ưu về độ tin cậy, tính sẵn sàng cao và khả năng tự động hóa vận hành (DevOps/GitOps).

---

## 2. Phân tích chi tiết 3 khía cạnh kỹ thuật

### 2.1. Rủi ro Single Point of Failure (SPOF) của Grafana
- **Cơ chế của Grafana:** Grafana thực hiện truy vấn định kỳ sang Prometheus và tự tính toán điều kiện cảnh báo bên trong tiến trình ứng dụng của nó.
- **Tác động khi gặp sự cố:** Nếu máy chủ hoặc container Grafana bị sập (do tràn RAM khi render nhiều dashboard phức tạp, treo tiến trình hoặc mất kết nối mạng), toàn bộ cơ chế gửi cảnh báo sẽ ngừng hoạt động. Đội ngũ vận hành rơi vào trạng thái "mù thông tin" đúng lúc hệ thống đang gặp sự cố nghiêm trọng nhất.
- **Lợi thế của Alertmanager:** Prometheus đánh giá luật cảnh báo trực tiếp trên chuỗi dữ liệu thời gian thực và đẩy tín hiệu sang Alertmanager — một dịch vụ siêu nhẹ viết bằng Go, hoạt động độc lập hoàn toàn với giao diện người dùng.

### 2.2. Lợi thế mô hình High Availability (HA) của Alertmanager
- **Alertmanager HA:** Hỗ trợ chạy cụm nhiều node song song thông qua giao thức **Gossip Mesh** mà không cần bất kỳ cơ sở dữ liệu bên ngoài nào. Khi Prometheus bắn cảnh báo tới tất cả các node Alertmanager, cụm tự động đồng bộ trạng thái và **khử trùng lặp (Deduplication)** để đảm bảo người nhận không bị spam nhiều tin nhắn giống nhau.
- **Grafana HA:** Muốn triển khai nhiều node Grafana chạy song song, đội ngũ hạ tầng phải vận hành thêm một cụm cơ sở dữ liệu quan hệ (PostgreSQL hoặc MySQL HA) làm kho lưu trữ dùng chung, làm tăng chi phí và thêm một điểm lỗi tiềm ẩn ở tầng Database.

### 2.3. Hạn chế của giao diện đồ họa (ClickOps) với IaC và CI/CD
- **Chống trôi lệch cấu hình (Configuration Drift):** Khi chỉnh sửa luật cảnh báo bằng thao tác bấm chuột trên UI của Grafana, cấu hình bị khóa chặt bên trong Database của Grafana, gây khó khăn khi cần nhân bản đồng bộ sang nhiều môi trường (Dev, Staging, Production).
- **Sức mạnh của GitOps với Alertmanager:**
  - Toàn bộ luật cảnh báo (`alert.rules.yml`) và cấu hình định tuyến (`alertmanager.yml`) được lưu trữ dưới dạng mã nguồn YAML trong **Git**.
  - Hỗ trợ quy trình **Code Review (Pull Request)** minh bạch, tự động kiểm tra lỗi cú pháp trong pipeline CI/CD bằng công cụ `promtool check rules`.
  - Dễ dàng **Rollback** về phiên bản cấu hình ổn định chỉ bằng một lệnh `git revert` nếu luật mới cấu hình sai gây bão cảnh báo.

---

## 3. Bảng so sánh tổng quan

| Tiêu chí | Prometheus + Alertmanager | Grafana Alerts (UI) |
| :--- | :--- | :--- |
| **Tính độc lập & Chống SPOF** | Tách biệt khỏi tầng UI, cực kỳ ổn định | Phụ thuộc vào trạng thái sống/chết của Grafana |
| **Triển khai HA** | Nhẹ, tích hợp sẵn Gossip, không cần DB | Phức tạp, phụ thuộc cụm PostgreSQL/MySQL |
| **Quản lý phiên bản (Git / IaC)** | Thuần file YAML, dễ review PR và audit | Lưu trong DB, khó theo dõi lịch sử thay đổi |
| **Khôi phục sự cố (Rollback)** | Nhanh chóng qua `git revert` + CI/CD | Thao tác thủ công trên giao diện đồ họa |