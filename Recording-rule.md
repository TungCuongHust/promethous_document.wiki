# Configuring rules
- Prometheus hỗ trợ 2 loại rules là **recording rules** và **alerting rules**, chúng được configure và được sử dụng để Prometheus đánh giá thường xuyên. Để thiết lập các rules trong Prometheus, tạo một file
chứa các khai báo rule cần thiết và yêu cần Prometheus đọc file thông qua trường rule_files trong Prometheus configuration. Các rule files sử dụng định dạng YAML.
- Các file rule có thể được reload trong thời gian chạy bằng việc gửi SIGHUP tới tiến trình Prometheus. Các thay đổi chỉ được áp dụng nếu tất cả các files rule được định dạng đúng.
# Kiểm tra cú pháp rules
- Để kiểm tra nhanh một file rule để xem, file rule đó có đúng cú pháp hay không nếu sau quá trình kiểm tra kết quả trả về là 0 thì là cú pháp đúng, còn nếu kết quả trả về là 1 thì file rule có cú pháp sai.
```
promtool check rules /path/to/example.rules.yml
```

# Recording rules
- Recording rules cho phép ta tính toán trước các biểu thức truy vấn thường xuyên cần thiết hoặc các biểu thức truy vấn khó, tốn chi phí về thời gian và lưu kết quả của chúng dưới dạng một tập time series mới. Khi đó, việc truy vấn kết quả được tính toán trước sẽ nhanh hơn nhiều so với việc thực thi biểu thức ban đầu mỗi khi cần. Điều này đặc biệt hữu ích cho các dashboards, đó là những trang thường xuyên truy vấn lặp lại cùng một biểu thức mỗi khi chúng làm mới.
- Các recording rules và alerting rules tồn tại trong một rule group. Các rules trong một group được chạy tuần tự trong một khoảng thời gian đều đặn. Tên của các recording rules và alerting rules phải là các tên metric hợp lệ.
- Cú pháp của một rule file là:
```
groups:
  [ - <rule_group> ]
```
- Một ví dụ đơn giản của rules file sẽ là:
```
groups:
  - name: example
    rules:
    - record: job:http_inprogress_requests:sum
      expr: sum by (job) (http_inprogress_requests)
```

<rule_group>
```
# tên của group phải là duy nhất trong một file.
name: <string>

# Tần suất hay chu kì các quy tắc trong group được đánh giá.
[ interval: <duration> | default = global.evaluation_interval ]

rules:
  [ - <rule> ... ]
```

<rule>
- Cú pháp của recording rules là:

```
# Tên của time series cần xuất. Phải là metric name hợp lệ.
record: <string>

# Biểu thức PromQL để đánh giá. Mỗi chu kỳ đánh giá này được đánh giá tại thời điểm hiện tại và kết quả được ghi lại dưới dạng một tập time series mới với tên metric như được cung cấp bởi 'record'.
# evaluated at the current time, and the result recorded as a new set of
# time series with the metric name as given by 'record'.
expr: <string>

# các Nhãn để thêm hoặc ghi đè trước khi lưu trữ kết quả.
labels:
  [ <labelname>: <labelvalue> ]
```
- Cú pháp của alerting rules là:

```
# Tên của alert phải là một giá trị nhãn hợp lệ
alert: <string>

# Biểu thức PromQL để đánh giá. Mỗi chu kỳ đánh giá đây là
được đánh giá vào thời điểm hiện tại và tất cả các time series kết quả đều trở thành cảnh báo pending (đang chờ)/ firing(kích hoạt).
expr: <string>

# Alert được coi là firing sau khi chúng được trả về trong thời gian dài. Các alert chưa firing đủ lâu được coi là pending.
[ for: <duration> | default = 0s ]

# Labels được thêm hoặc ghi đè trong mỗi alert
labels:
  [ <labelname>: <tmpl_string> ]

# Annotations để thêm vào mỗi alert.
annotations:
  [ <labelname>: <tmpl_string> ]
```