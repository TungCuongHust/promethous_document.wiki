# Cài đặt và cấu hình Prometheus

Requirements: Môi trường ubuntu 20.04

## Installing node_exporter
- Cài đặt với version lastest ở đây https://github.com/prometheus/node_exporter/releases
- Hiện tại phiên bản mới nhất là 1.0.1
- Thực hiện download node_exporter về:
```
wget https://github.com/prometheus/node_exporter/releases/download/v1.0.1/node_exporter-1.0.1.linux-amd64.tar.gz
```
- Giải nén tệp tải về:
```
tar -xf node_exporter-1.0.1.linux-amd64.tar.gz
```
- Move the node_exporter binary to /usr/local/bin:
```
sudo mv node_exporter-1.0.1.linux-amd64/node_exporter /usr/local/bin
```
- Xóa các tệp dư thừa:
```
rm -r node_exporter-1.0.1.linux-amd64*
```
- For security reasons, it is always recommended to run any services/daemons in separate accounts of their own. Thus, we are going to create an user account for node_exporter. We have used the -r flag to indicate it is a system account, and set the default shell to /bin/false using -s to prevent logins.
```
sudo useradd -rs /bin/false node_exporter
```
- Sau đó, tôi sẽ tạo một  systemd unit file để node_exporter có thể được khởi động khi khởi động:
```
sudo nano /etc/systemd/system/node_exporter.service
```
Và paste nội dung dưới đây vào:
```
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```
- Vì tôi đã tạo một unit file mới, tôi phải tải lại daemon systemd, thiết lập service luôn chạy khi boot và start nó:
```
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
```
- node_exporter sẽ lắng nghe trên port: 9100
## Installing Prometheus
- Bước tiếp theo là tải xuống và cài đặt Prometheus chỉ được cài trên Máy chủ Prometheus
- Cài đặt với phiên bản lastest ở đây: https://github.com/prometheus/prometheus/releases
- Phiên bản mới nhất hiện tại là 2.20.1
- Thực hiện download Promethous về:
```
wget https://github.com/prometheus/prometheus/releases/download/v2.20.1/prometheus-2.20.1.linux-amd64.tar.gz
```
- Giải nén:
```
tar -xf prometheus-2.20.1.linux-amd64
```
- Move the binaries to /usr/local/bin:
```
sudo mv prometheus-2.20.1.linux-amd64/prometheus prometheus-2.20.1.linux-amd64/promtool /usr/local/bin
```
- Bây giờ, chúng ta cần tạo thư mục cho các configuration files và prometheus data khác.
```
sudo mkdir /etc/prometheus /var/lib/prometheus
```
- Sau đó, tôi di chuyển các tệp cấu hình đến thư mục mà tôi đã tạo trước đó:
```
sudo mv prometheus-2.20.1.linux-amd64/consoles prometheus-2.20.1.linux-amd64/console_libraries /etc/prometheus
```
- Tiếp theo xóa các tệp không cần thiết:
```
rm -r prometheus-2.20.1.linux-amd64*
```
### Configuring Prometheus
- Sau khi cài đặt Prometheus, tôi phải cấu hình Prometheus để cho nó biết về các endpoints HTTP mà nó cần giám sát. Prometheus sử dụng định dạng YAML cho cấu hình của nó.
- Tôi sẽ sử dụng /etc/prometheus/prometheus.yml làm tệp cấu hình của mình
```
global:
  scrape_interval: 10s

scrape_configs:
  - job_name: 'prometheus_metrics'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9090']
  - job_name: 'node_exporter_metrics'
    scrape_interval: 5s
    static_configs:
      - targets: ['localhost:9100']
```
- Trong file này, tôi đã định nghĩa một scraping định kì mặc định là 10s. Và định nghĩa 2 source metrics là prometheus_metrics và node_exporter_metrics, cả 2 được thiết lập thời gian scraping định kì là 5s được ghi đè hay thiết lập riêng (không sử dụng mặc định là 10s).
- Sau đó, tôi đã chỉ rõ các vị trí sẽ có sẵn các số liệu này. Prometheus sử dụng cổng 9090 và node_exporter sử dụng cổng 9100 để cung cấp metrics của chúng.
- Cuối cùng, tôi cũng sẽ thay đổi quyền sở hữu các tệp mà Prometheus sẽ sử dụng:
```
sudo useradd -rs /bin/false prometheus
sudo chown -R prometheus: /etc/prometheus /var/lib/prometheus
```
- Sau đó, tôi sẽ tạo một systemd unit file trong /etc/systemd/system/prometheus.service với nội dung như sau:
```
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
    --config.file /etc/prometheus/prometheus.yml \
    --storage.tsdb.path /var/lib/prometheus/ \
    --web.console.templates=/etc/prometheus/consoles \
    --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
```
- Cuối cùng, tôi sẽ reaload systemd:
```
sudo systemctl daemon-reload
sudo systemctl enable prometheus
sudo systemctl start prometheus
```
http://localhost:9090/alerts
## Setting up Grafana For Prometheus
- Đầu tiên, cài đặt Grafana để truy vấn máy chủ Prometheus.
```
wget https://s3-us-west-2.amazonaws.com/grafana-releases/release/grafana_5.0.4_amd64.deb
sudo apt-get install -y adduser libfontconfig
sudo dpkg -i grafana_5.0.4_amd64.deb
```
- Sau đó bật tính năng tự động start Grafana bằng systemd:
```
sudo systemctl daemon-reload && sudo systemctl enable grafana-server && sudo systemctl start grafana-server.service
```
- Grafana đang được chạy, và bây giờ chúng ta có thể kết nối tới nó ở địa chỉ localhost:3000. Mặc định user và password là admin/admin

## Cài đặt và cấu hình Alertmanager cảnh báo qua mail, slack, snmp trap.
### Bước 1: Cài đặt
- Thực hiện theo các command như sau:

