# Bài 3: Import Dashboard Cộng đồng Grafana — Giám sát JVM (ID 4701)

## 1. Quy trình Import Dashboard JVM (Micrometer)
1. Truy cập Grafana (`http://localhost:3000`), chọn **Dashboards** $\rightarrow$ **New** $\rightarrow$ **Import**.
2. Nhập ID **`4701`** (*JVM (Micrometer)*) vào ô **Import via grafana.com** và bấm **Load**.
3. Chọn nguồn dữ liệu **Prometheus** ở mục Data Source và bấm **Import**.

---

## 2. Phân tích 3 biểu đồ quan trọng nhất đối với ứng dụng Spring Boot

1. **JVM Heap Memory (Used / Committed / Max):**
   - Đo lường lượng bộ nhớ Heap đang cấp phát cho các Object so với ngưỡng trần của JVM.
   - Giúp phát hiện sớm hiện tượng **Memory Leak** (bộ nhớ tăng dần không giải phóng được) trước khi xảy ra lỗi sập ứng dụng `OutOfMemoryError`.

2. **Garbage Collection (GC Pause Duration & Count):**
   - Thống kê tần suất dọn rác và thời gian tạm dừng tiến trình (**Stop-The-World**).
   - Khi thời gian GC tăng cao, ứng dụng bị khựng lại, làm tăng độ trễ phản hồi API đối với người dùng cuối.

3. **JVM Threads (Live / Daemon / Peak) & HTTP Request Latency:**
   - Theo dõi số lượng luồng đang thực thi đồng thời và tốc độ phản hồi của từng endpoint.
   - Giúp phát hiện nghẽn cổ chai ở tầng xử lý đồng thời (cạn kiệt Tomcat Thread Pool hoặc Deadlock khi gọi Database/API bên thứ ba).

---

## 3. Khắc phục lỗi `No data` do thiếu nhãn `application`
- **Nguyên nhân:** Template ID `4701` sử dụng biến `$application` trên thanh công cụ để lọc toàn bộ biểu đồ (`label_values(..., application)`). Tuy nhiên, Spring Boot mặc định không gắn tag `application` vào metrics của Micrometer, làm biến này bị trống và toàn bộ panel báo `No data`.
- **Giải pháp cấu hình trong `application.yml`:**

```yaml
spring:
  application:
    name: ecommerce-api

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  metrics:
    tags:
      application: ${spring.application.name}