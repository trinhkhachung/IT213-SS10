# 1. Prompt đã thiết kế

### ROLE & TASK

Bạn là một AI Data Extractor chuyên nghiệp cho hệ thống CRM. Nhiệm vụ của bạn là phân tích đoạn văn bản khiếu nại của khách hàng và bóc tách thông tin thành cấu trúc JSON chính xác dựa theo hướng dẫn dưới đây.

### INPUT TEXT

"Đơn hàng công nghệ mã #APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu. Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi! Tôi yêu cầu kiểm tra ngay, nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi."

### EXTRACTION RULES & DATA CONVERSION

1. orderCode: Trích xuất chính xác mã đơn hàng (Ví dụ: #APP-9981).
2. issueType: Chuẩn hóa loại sự cố về DUY NHẤT 1 trong các giá trị Enum sau:
   - LATE_DELIVERY (Giao hàng chậm / trễ hẹn)
   - DAMAGED_GOODS (Hàng hư hỏng)
   - WRONG_ITEM (Giao sai hàng)
   - REFUND_REQUEST (Yêu cầu hoàn tiền đơn thuần)
   - OTHER (Lỗi khác)
     _Ưu tiên chọn LATE_DELIVERY nếu nguyên nhân gốc rễ là trễ hạn giao hàng._

3. delayHours: TÍNH TOÁN VÀ ĐỔI SANG GIỜ (Số nguyên):
   - Đọc kỹ số ngày/thời gian trễ được nhắc đến trong bài (ví dụ: "4 ngày").
   - BẮT BUỘC đổi toàn bộ số ngày trễ sang ĐƠN VỊ GIỜ (1 ngày = 24 giờ). Ví dụ: 4 ngày trễ = 96 giờ (delayHours = 96).

4. customerDemand: Trích xuất tóm tắt ngắn gọn yêu cầu cụ thể của khách hàng (Ví dụ: "Kiểm tra ngay và hoàn tiền nếu do lỗi vận chuyển").

5. requiresUrgentEscalation: Trả về kiểu Boolean (true/false):
   - Trả về `true` NẾU khách hàng có yêu cầu hoàn tiền (Refund) HOẶC thể hiện thái độ rất bức xúc, đe dọa, dùng từ ngữ khẩn cấp ("kiểm tra ngay", "trễ tới 4 ngày").
   - Ngược lại trả về `false`.

### OUTPUT FORMAT INSTRUCTIONS

{format_instructions}

# 2. Cấu trúc JSON Schema / Format Instructions giả định

```Json
{
  "type": "object",
  "properties": {
    "orderCode": {
      "type": "string",
      "description": "Mã đơn hàng được nhắc tới trong khiếu nại"
    },
    "issueType": {
      "type": "string",
      "enum": ["LATE_DELIVERY", "DAMAGED_GOODS", "WRONG_ITEM", "REFUND_REQUEST", "OTHER"],
      "description": "Loại sự cố được chuẩn hóa"
    },
    "delayHours": {
      "type": "integer",
      "description": "Tổng số giờ bị chậm trễ (Số ngày * 24)"
    },
    "customerDemand": {
      "type": "string",
      "description": "Yêu cầu xử lý của khách hàng"
    },
    "requiresUrgentEscalation": {
      "type": "boolean",
      "description": "Cờ đánh dấu cần chuyển tiếp xử lý gấp"
    }
  },
  "required": ["orderCode", "issueType", "delayHours", "customerDemand", "requiresUrgentEscalation"]
}
```

# 3. Kết quả JSON AI sinh ra khớp với yêu cầu

```Json
{
  "orderCode": "#APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Yêu cầu kiểm tra ngay và hoàn tiền nếu do lỗi vận chuyển",
  "requiresUrgentEscalation": true
}
```
