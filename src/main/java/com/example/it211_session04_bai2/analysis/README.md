# Phân tích: POST vs PUT trong REST API

## So sánh POST và PUT

| Tiêu chí               | POST                                      | PUT                                      |
|------------------------|-------------------------------------------|------------------------------------------|
| **Mục đích**           | Tạo tài nguyên mới trên server            | Tạo hoặc cập nhật (thay thế) tài nguyên tại một URI cụ thể |
| **Idempotent**         | Không idempotent — gọi N lần tạo N tài nguyên khác nhau | Idempotent — gọi N lần cho cùng kết quả   |
| **Khi nào dùng**       | Khi server tự sinh ID hoặc không biết trước URI của tài nguyên | Khi client biết trước URI và muốn thay thế toàn bộ tài nguyên tại URI đó |

## Đồng nghiệp nào đúng?

**Đồng nghiệp B đúng.**

Lý do:
1. **Tạo tài nguyên mới**: Đơn hàng (Order) là tài nguyên mới do server tạo. Server tự sinh `orderId` (UUID), client không biết trước URI. Đây là trường hợp kinh điển của POST.

2. **Không idempotent**: Nếu client gửi cùng một request đặt hàng 2 lần, hệ thống phải tạo ra 2 đơn hàng khác nhau (vì business yêu cầu mỗi lần đặt là một đơn riêng). POST đáp ứng đúng behavior này. PUT sẽ ghi đè lên cùng một URI, dẫn đến mất đơn hàng.

3. **Theo chuẩn RESTful**:
   - `POST /api/v1/orders` → Tạo mới order, trả về 201 Created + orderId do server sinh
   - `PUT /api/v1/orders/{orderId}` → Cập nhật/thay thế order tại `{orderId}` cụ thể

4. **Ý kiến của A sai** vì: "Đưa dữ liệu lên server" không phải tiêu chí để chọn PUT. Cả POST và PUT đều đưa dữ liệu trong body. Điểm khác biệt là ai kiểm soát URI — với tạo mới order, server kiểm soát URI thông qua ID tự sinh → dùng POST.

## Kết luận

Sử dụng `POST /api/v1/orders` để tạo đơn hàng mới là lựa chọn đúng đắn về mặt thiết kế RESTful, idempotency, và nghiệp vụ đặt hàng.
