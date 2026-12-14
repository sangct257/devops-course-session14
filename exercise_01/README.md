# Bài 1: Giao tiếp giữa Grafana và Prometheus qua Docker Compose

## 1. Giải thích URL Data Source (`http://prometheus:9090` vs `http://localhost:9090`)
- **URL chính xác:** `http://prometheus:9090`
- **Lý do kiến trúc mạng Docker:**
  - Mỗi container có một Network Namespace độc lập nên `localhost` bên trong container Grafana chỉ trỏ về chính nó (nơi không có dịch vụ nào chạy ở cổng `9090`), dẫn đến lỗi `connection refused`.
  - Khi khai báo chung trong `docker-compose.yml`, các container tự động tham gia chung một mạng Bridge nội bộ và sử dụng **Docker Embedded DNS (`127.0.0.11`)**. Nhờ đó, Grafana phân giải trực tiếp tên dịch vụ `prometheus` thành địa chỉ IP nội bộ của container Prometheus.

## 2. File cấu hình `docker-compose.yml`

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    networks:
      - monitoring-net

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus
    networks:
      - monitoring-net

volumes:
  prometheus_data:
  grafana_data:

networks:
  monitoring-net:
    driver: bridge