# Bài 4: Bảng điều khiển động (Variables) trên Grafana

## 1. Quy trình tạo biến `instance` trong Grafana Dashboard
1. Mở Dashboard cần cấu hình, bấm biểu tượng **Dashboard settings (hình bánh răng)** ở góc trên bên phải.
2. Chọn mục **Variables** ở cột bên trái $\rightarrow$ bấm **Add variable**.
3. Thiết lập các thông số:
   - **Type:** `Query`
   - **Name:** `instance`
   - **Label:** `Server`
   - **Data source:** `Prometheus`
4. Tại ô **Query**, nhập biểu thức trích xuất danh sách toàn bộ máy chủ chạy Node Exporter:
   ```promql
   label_values(node_uname_info, instance)