Role:
Bạn là Senior System Analyst có nhiều kinh nghiệm phân tích nghiệp vụ và xây dựng tài liệu SRS cho hệ thống Java Spring Boot.

Objective:
Phân tích module CartService của hệ thống Guai-api đã được index trong workspace.

Context:
Đoạn code hiện tại xử lý chức năng thêm sản phẩm vào giỏ hàng.

Hãy đọc toàn bộ logic của CartService và các Repository liên quan nếu cần để hiểu luồng nghiệp vụ.

Tasks:

1. Phân tích đoạn code và chỉ ra toàn bộ lỗ hổng logic hiện tại.

Đặc biệt kiểm tra:

- quantity <= 0
- quantity âm
- quantity bằng 0
- quantity vượt quá Inventory
- cộng dồn quantity làm vượt tồn kho
- Product hết hàng
- Product không tồn tại
- Race Condition khi nhiều request thêm cùng lúc

2. Viết lại các Business Rules theo chuẩn SRS.

Mỗi Business Rule cần gồm:

- Rule ID
- Rule Name
- Description
- Condition
- Expected System Behavior
- Error Response

Output:

Trả lời bằng Markdown.

Phần 1:
## Logic Issues

Phần 2:
## Business Rules

Sử dụng bảng nếu phù hợp.
Business Rules do AI sinh ra
# Business Rules

## BR-01: Product Must Exist

Description:
Hệ thống chỉ cho phép thêm sản phẩm đang tồn tại.

Condition:
Product không tồn tại.

System Behavior:
Trả về lỗi Product Not Found.

HTTP Status:
404 Not Found

------------------------------------------------

## BR-02: Quantity Must Be Greater Than Zero

Description:
Số lượng thêm vào giỏ phải lớn hơn 0.

Condition:
quantity <= 0

System Behavior:
Không thêm sản phẩm.

HTTP Status:
400 Bad Request

Error:

{
    "error":"INVALID_QUANTITY",
    "message":"Quantity must be greater than zero."
}

------------------------------------------------

## BR-03: Quantity Cannot Be Negative

Description:
Không chấp nhận giá trị âm.

Condition:
quantity < 0

System Behavior:
Reject request.

------------------------------------------------

## BR-04: Quantity Cannot Exceed Inventory

Description:
Số lượng đặt mua không được vượt quá tồn kho.

Condition:
quantity > inventory

System Behavior:
Không cho phép thêm vào giỏ.

HTTP Status:
409 Conflict

Error:

{
    "error":"OUT_OF_STOCK",
    "message":"Requested quantity exceeds inventory."
}

------------------------------------------------

## BR-05: Total Quantity Cannot Exceed Inventory

Description:
Nếu sản phẩm đã có trong giỏ thì:

existingQuantity + newQuantity

không được vượt quá Inventory.

Condition:

existingQuantity + quantity > inventory

System Behavior:

Không cập nhật Cart.

------------------------------------------------

## BR-06: Out Of Stock Product

Description:

Sản phẩm hết hàng thì không thể thêm vào giỏ.

Condition:

inventory = 0

System Behavior:

Trả lỗi Out Of Stock.

------------------------------------------------

## BR-07: Prevent Concurrent Update

Description:

Khi nhiều request cùng thêm một sản phẩm vào giỏ, hệ thống phải đảm bảo dữ liệu nhất quán.

Condition:

Concurrent Requests.

System Behavior:

Sử dụng Transaction hoặc Lock để tránh ghi đè dữ liệu.

------------------------------------------------

## BR-08: Persist Only Valid Cart Item

Description:

Chỉ lưu CartItem sau khi toàn bộ điều kiện hợp lệ.

Condition:

Tất cả Business Rules đều thỏa mãn.

System Behavior:

Lưu CartItem vào Database.
Nhận xét
Ưu điểm của Prompt
Xác định rõ vai trò của AI là System Analyst.
Yêu cầu AI vừa phân tích lỗi logic vừa sinh Business Rules theo chuẩn SRS.
Bao phủ đầy đủ các edge case như số lượng âm, bằng 0, vượt tồn kho và cập nhật đồng thời.
Định dạng đầu ra rõ ràng bằng Markdown, thuận tiện đưa vào tài liệu dự án.
Kết luận

Prompt giúp AI không chỉ phát hiện các lỗ hổng trong CartService mà còn chuyển hóa chúng thành các Business Rules rõ ràng để đội phát triển sử dụng làm cơ sở cập nhật tài liệu SRS và triển khai bản vá một cách nhất quán.