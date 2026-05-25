# Phân tích cấp độ Log cho hệ thống

Dựa trên yêu cầu nghiệp vụ, chúng ta cần phân loại log để dễ dàng quản lý và theo dõi lỗi:

1. **Cấp độ INFO**:
   - **Trường hợp**: Áp dụng mã giảm giá thành công.
   - **Lý do**: Đây là một luồng nghiệp vụ bình thường, thành công, dùng để ghi lại lịch sử hoạt động của hệ thống.

2. **Cấp độ WARN (Warning)**:
   - **Trường hợp**: Người dùng nhập sai mã hoặc mã đã hết hạn.
   - **Lý do**: Đây là lỗi do phía người dùng hoặc dữ liệu đầu vào không hợp lệ (lỗi nghiệp vụ), không phải lỗi do hệ thống bị hỏng. Sếp không cần lo lắng về các lỗi này.

3. **Cấp độ ERROR**:
   - **Trường hợp**: Lỗi mất kết nối Database hoặc lỗi logic nghiêm trọng.
   - **Lý do**: Đây là lỗi hệ thống (System Error), cần đội kỹ thuật can thiệp và sửa chữa gấp để tránh gián đoạn dịch vụ.
