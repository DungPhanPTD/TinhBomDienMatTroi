# Tính Toán Hệ Thống Bơm Năng Lượng Mặt Trời

Ứng dụng web tĩnh (single-file HTML) hỗ trợ bà con nông dân và thợ lắp đặt tính toán nhanh thông số hệ thống bơm hỏa tiễn năng lượng mặt trời (Solar Water Pumping).

## Tính năng chính

- **2 chế độ tính toán**:
  - *Tính tự động theo giếng & nước*: Nhập độ sâu thả bơm, chiều cao đẩy, lưu lượng cần thiết để tự động chọn công suất bơm thương mại chuẩn.
  - *Đã có sẵn máy bơm (HP)*: Chọn công suất bơm hiện có để tính toán biến tần, giàn pin và dây dẫn tương ứng.
- **Giao diện 2 tầng**:
  - *Tầng 1 (Cơ bản)*: Thông số thực tế dễ nhập (độ sâu, đẩy cao, lưu lượng, chiều dài/cỡ dây đồng, công suất tấm pin) kèm nút chọn mẫu nhanh.
  - *Tầng 2 (Kỹ thuật chuyên sâu)*: Tùy chỉnh mực nước tụt, tổn thất ma sát ống, áp dự phòng, hiệu suất bơm/động cơ, điện áp 1 pha/3 pha, $\cos\varphi$, $V_{oc}$, $V_{mp}$, $V_{max}$ biến tần và hệ số dư pin.
- **Đánh giá dây điện thả giếng**: Tính sụt áp $\Delta U$ (V và %) với cảnh báo trực quan 3 mức (Đạt chuẩn / Dùng được / Cảnh báo dây nhỏ) và gợi ý cỡ dây tối ưu ($\le 5\%$).
- **Cấu hình chuỗi pin MPPT**: Tự động tính số tấm pin, số chuỗi nối tiếp/song song và kiểm tra ngưỡng $V_{oc}$ mùa lạnh (+8%).
- **Sao chép bảng dự trù vật tư**: Xuất nhanh bản tóm tắt cấu hình để gửi cho thợ hoặc cửa hàng báo giá.

## Cách sử dụng

Mở trực tiếp file `index.html` bằng trình duyệt web bất kỳ (Chrome, Edge, Safari, Firefox) hoặc triển khai trực tiếp lên **GitHub Pages**.
