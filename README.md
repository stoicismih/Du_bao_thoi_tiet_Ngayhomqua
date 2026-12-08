# Dự báo thời tiết ngày hôm qua

Trang web tĩnh hiển thị thời tiết ngày hôm qua tại TP. Hồ Chí Minh, với dữ liệu theo giờ lấy trực tiếp từ API Open-Meteo.

## Tệp trong dự án

* `index.html` — toàn bộ mã nguồn HTML, CSS và JavaScript của trang web.
* `README.md` — hướng dẫn này.

## Chạy thử

Mở `index.html` trong trình duyệt có kết nối internet. Trang gọi Open-Meteo để tải dữ liệu; nếu dữ liệu không tải được, hãy kiểm tra kết nối và tải lại trang.

## Nguồn dữ liệu và giới hạn

* API: [Open-Meteo Forecast API](https://open-meteo.com/en/docs)
* Vị trí: trung tâm TP. Hồ Chí Minh (10.8231°N, 106.6297°E), múi giờ `Asia/Ho\_Chi\_Minh`.
* Trang dùng dữ liệu thời tiết theo giờ của API cho ngày trước đó. Dữ liệu gần đây có thể là dữ liệu mô hình và có thể được cập nhật sau khi quan trắc hoàn tất; vì vậy dòng “chính xác 100%” là nội dung hiển thị theo yêu cầu thương hiệu, không phải cam kết về độ chính xác của dữ liệu.

