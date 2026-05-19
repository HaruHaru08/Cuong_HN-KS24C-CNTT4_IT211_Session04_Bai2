# Phân tích: @PathVariable vs @RequestParam trong REST API

## 1. So sánh tổng quan

| Tiêu chí               | @PathVariable                                | @RequestParam                                |
|------------------------|----------------------------------------------|----------------------------------------------|
| **Vị trí trên URL**    | Là một phần của đường dẫn (path), vd: /api/v1/movies/M001 | Là query string sau dấu ?, vd: /api/v1/movies?genre=Sci-Fi |
| **Mục đích sử dụng**   | Định danh tài nguyên cụ thể (specific resource identifier) | Lọc, phân trang, tìm kiếm (filtering, pagination, searching) |
| **Tính bắt buộc**      | Luôn là thành phần bắt buộc của URL          | Có thể optional (dùng required = false)    |
| **Ví dụ thực tế**      | GET /users/123, GET /orders/ORD-001          | GET /users?role=admin, GET /products?page=1&size=10 |
| **Ý nghĩa RESTful**    | Xác định duy nhất một tài nguyên             | Lọc tập hợp tài nguyên theo tiêu chí         |

## 2. Phân tích hai tình huống

### Tình huống A — Xem chi tiết phim: GET /api/v1/movies/M001

- Dùng @PathVariable vì M001 là định danh duy nhất (primary key) của phim.
- URL trực tiếp trỏ đến đúng một tài nguyên: movies/M001.
- RESTful: cấu trúc tài nguyên/{id} là chuẩn mực.

### Tình huống B — Lọc theo thể loại: GET /api/v1/movies?genre=Sci-Fi

- Dùng @RequestParam vì genre là tiêu chí lọc (filter), không phải định danh.
- Cùng endpoint /api/v1/movies có thể kết hợp nhiều params khác: ?genre=Sci-Fi&year=2024.
- RESTful: query params đại diện cho bộ lọc, không làm thay đổi cấu trúc resource path.

## 3. Tại sao không thể hoán đổi cho nhau?

| Giả định                            | Vấn đề gặp phải                                                                 |
|-------------------------------------|---------------------------------------------------------------------------------|
| @PathVariable cho genre             | GET /api/v1/movies/Sci-Fi gây nhầm lẫn: Sci-Fi trông như một movieId thay vì genre. Không thể thêm nhiều bộ lọc. |
| @RequestParam cho movieId           | GET /api/v1/movies?movieId=M001 không chuẩn RESTful — định danh tài nguyên đáng lẽ phải nằm trên path. Gây khó khăn khi định tuyến (routing). |

Nguyên tắc vàng RESTful:
- Định danh tài nguyên (ID, slug) -> @PathVariable -> nằm trên path.
- Bộ lọc / tìm kiếm (genre, year, page, sort) -> @RequestParam -> nằm trong query string.

## 4. Thiết kế URL nào chuẩn RESTful hơn?

Cả hai đều đúng khi dùng đúng tình huống:

| Endpoint                               | Loại tham số     | Mục đích                          |
|----------------------------------------|------------------|-----------------------------------|
| GET /api/v1/movies/M001                | @PathVariable    | Chi tiết một phim                 |
| GET /api/v1/movies?genre=Sci-Fi        | @RequestParam    | Lọc danh sách phim theo thể loại  |

## 5. Kết luận

- @PathVariable dùng cho định danh tài nguyên (thường là ID) — tài nguyên cụ thể, duy nhất.
- @RequestParam dùng cho lọc/tìm kiếm/phân trang — tham số bổ sung, có thể optional.
- Việc phân biệt đúng giúp API vừa chuẩn RESTful, vừa dễ mở rộng và dễ maintain.
