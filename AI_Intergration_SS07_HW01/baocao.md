# 1. Đáp án lựa chọn: Phương án C

# 2. Giải thích lý do lựa chọn:

Tính đồng nhất dữ liệu và hạ tầng (Environment Parity): Trong thiết kế phần mềm (đặc biệt là nguyên tắc Twelve-Factor App), môi trường Dev và Prod cần giữ cho cấu hình CSDL và Schema đồng nhất tối đa. Giữ nguyên cấu hình cột vector(1536) ở cả hai môi trường giúp tránh rủi ro khi deploy code lên Prod.

Bản chất của Vector Embedding: Hai mô hình embedding khác nhau (như OpenAI 1536 chiều và All-MiniLM 384 chiều) có không gian vector (vector space) hoàn toàn khác nhau. Không thể tìm kiếm chính xác nếu lưu dữ liệu một kiểu và truy vấn một kiểu, hoặc thay đổi kích thước vector tùy tiện.

Giải pháp tối ưu thực tế: Việc chuyển sang dùng một mô hình Local hỗ trợ 1536 chiều (như nomic-embed-text cấu hình output 1536 chiều) hoặc dùng API Key Test của OpenAI vừa giúp kiểm thử chính xác luồng xử lý trên Local, vừa giữ nguyên CSDL mà không phát sinh thêm logic rườm rà trong mã nguồn Spring Boot.

# 3. Phân tích các phương án loại trừ:

Nhược điểm của Phương án A:

    Rủi ro vận hành cực cao: Việc chạy script SQL để sửa kiểu dữ liệu cột từ vector(384) sang vector(1536) mỗi khi deploy lên Prod rất dễ dẫn đến sai sót do con người (Human Error) hoặc làm gián đoạn dịch vụ (Downtime).

    Mất dữ liệu / Phải Re-index: Thay đổi kiểu dữ liệu cột vector trong PostgreSQL sẽ làm hỏng hoặc xóa toàn bộ chỉ mục (Index như HNSW/IVFFlat) và dữ liệu vector hiện có, bắt buộc phải embed lại toàn bộ dữ liệu.

Nhược điểm của Phương án B:

    Tăng độ phức tạp của Code & CSDL: Tạo 2 bảng riêng biệt (vector_store_local và vector_store_prod) làm bẩn CSDL và khiến code Spring Boot phải quản lý bảng động theo Profile không cần thiết.

    Sai lệch kết quả kiểm thử (Inconsistent Testing): Chất lượng tìm kiếm ngữ nghĩa của mô hình 384 chiều khác hoàn toàn mô hình 1536 chiều. Lập trình viên test trên Local thấy kết quả tìm kiếm đúng nhưng khi lên Prod dùng mô hình 1536 chiều có thể trả về kết quả hoàn toàn khác.
