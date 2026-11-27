# CNTT1-IT103-Session01_Ex05

## Bước 1: 3 điểm hạn chế của sơ đồ cũ

1. **Không kiểm tra trạng thái đơn (Heuristic #5):** Cho phép đổi địa chỉ cả khi tài xế đã lấy hàng và đang giao.
2. **Thiếu lối thoát (Heuristic #3):** Không có nút Hủy/Quay lại ở bước nhập địa chỉ mới nếu khách đổi ý.
3. **Báo lỗi cụt nhánh (Heuristic #9):** Báo *"Địa chỉ không hợp lệ"* rồi dừng hẳn, không giải thích lý do quá 5 km và không cho nhập lại.

---

## Bước 2: Luồng User Flow chuẩn (4 ký hiệu FigJam)

* **Oval:** Bắt đầu / Kết thúc
* **Hình chữ nhật:** Thao tác / Xử lý hệ thống
* **Hình thoi:** Điều kiện rẽ nhánh
* **Mũi tên:** Hướng đi + nhãn rõ ràng

```text
(Bắt đầu: Xem đơn hàng)
        |
        v
[Bấm "Đổi địa chỉ"]
        |
        v
<Tài xế đã lấy hàng chưa?>
   |-- Rồi --> [Khóa nút đổi + Gợi ý gọi tài xế/tổng đài] --> (Kết thúc)
   |
   +-- Chưa (Chờ xác nhận / Đang chuẩn bị)
        |
        v
[Nhập địa chỉ mới] --(Hủy / Quay lại)--> [Giữ địa chỉ cũ] --> (Kết thúc)
        |
        v (Xác nhận)
<Khoảng cách <= 5 km?>
   |-- Không --> [Báo lỗi quá 5 km] --(Chọn lại địa chỉ)--> (Quay về ô Nhập địa chỉ mới)
   |
   +-- Có ----> [Cập nhật địa chỉ] --> [Cập nhật thành công] --> (Kết thúc)

```

---

## Bước 3: Thông báo lỗi khi cách 7,2 km (Heuristic #9)

* **Câu thông báo:** Xa quán 7,2 km (vượt 5 km). Vui lòng chọn lại địa chỉ gần hơn.
* **Số ký tự:** **66 / 80 ký tự**.

