Câu 1: Có ít nhất 2 lỗi nghiêm trọng
1. Tin vào unitPrice do client gửi lên
   double totalPrice = request.getUnitPrice() * request.getQuantity();
   Client có thể tự sửa unitPrice, ví dụ sản phẩm giá thật 1.000.000 nhưng gửi lên unitPrice = 1, hệ thống vẫn tạo đơn với tổng tiền rất thấp.
   Hậu quả: thất thoát doanh thu, gian lận đơn hàng, dữ liệu thanh toán sai.

2. Lỗi race condition khi trừ tồn kho
   if (product.getStock() >= request.getQuantity()) {
   product.setStock(product.getStock() - request.getQuantity());
   productRepository.save(product);
   }
   Nếu nhiều người mua cùng lúc, cả hai request có thể cùng đọc thấy tồn kho còn đủ, rồi cùng trừ kho. Ví dụ còn 5 sản phẩm, hai người cùng mua 5, cả hai đều được xác nhận.
   Hậu quả: bán vượt tồn kho, đơn hàng không thể giao, dữ liệu kho sai.

NGOÀI RA:
3. Không validate quantity
   Nếu client gửi quantity = 0 hoặc số âm, logic sẽ sai. Ví dụ quantity = -5 làm: product.setStock(product.getStock() - (-5));
   Tức là tồn kho bị tăng lên.
   Hậu quả: sai dữ liệu tồn kho, đơn hàng bất thường, có thể bị lợi dụng để phá dữ liệu.

Câu 2:
1. Với lỗi giá tiền
   Không nhận unitPrice từ client để tính tiền. Server phải lấy giá từ database: double totalPrice = product.getPrice() * request.getQuantity();
   Tốt hơn nữa, không nên dùng double cho tiền, nên dùng BigDecimal.

2. Với lỗi tồn kho đồng thời:
   Cần xử lý trong transaction và có cơ chế lock hoặc atomic update.
   Ví dụ dùng @Transactional kết hợp pessimistic lock khi đọc sản phẩm, hoặc viết câu update có điều kiện:
   UPDATE product
   SET stock = stock - :quantity
   WHERE id = :productId AND stock >= :quantity
   Sau đó kiểm tra số dòng bị update. Nếu bằng 0 thì báo không đủ hàng.

3. Với lỗi quantity:
   Validate input trước khi xử lý:
   if (request.getQuantity() <= 0) {
   throw new RuntimeException("So luong khong hop le");
   }
   Có thể dùng Bean Validation: @Min(1) private int quantity;

Câu 3:
Nếu phải ưu tiên sửa trước, chọn sửa lỗi tin vào unitPrice từ client.
Vì lỗi này có thể bị khai thác trực tiếp để mua hàng với giá sai, gây thất thoát doanh thu ngay lập tức. Đây là lỗi nghiệp vụ rất nguy hiểm: mọi dữ liệu quan trọng như giá bán, khuyến mãi, phí vận chuyển, tổng tiền phải được tính ở server, không được tin dữ liệu client gửi lên.
