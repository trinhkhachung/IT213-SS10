# 1. Sơ đồ luồng xử lý dữ liệu ASCII

[ Client / CSKH UI ]
|
| 1. POST /api/v1/tickets/suggest (Complaint Text)
v
[ TicketController ]
|
| 2. Delegate request
v
[ TicketRagService ] (@Transactional(readOnly = true))
|
| 3. Vector Search (SearchRequest: top 3, threshold >= 0.6)
v
[ VectorStore (PostgreSQL + pgvector) ]
|
| 4. Returns List<Document>
v
[ Defensive Validation Check ]
/ \
 / (Empty / Similarity < 0.6) \ (Matches Found >= 0.6)
v v
[ Fallback Path ] [ Happy Path ]

- Skip LLM call - Build Prompt with Context
- Return Default Response - Call ChatModel (LLM)
- Empty References - Extract Draft Response & References
  \ /
  \ /
  v v
  [ Return ChatbotResponse to Client ]

# 2. Giải pháp thiết kế phòng thủ dữ liệu (Defensive Validation)

Ngắt mạch sớm (Short-Circuit Pattern): Kiểm tra List<Document> thu được từ VectorStore. Nếu danh sách rỗng, hệ thống trả về ngay ChatbotResponse với thông báo xin lỗi chuẩn hóa và danh sách references rỗng.

Mục đích:

    Chống Hallucination: Tránh việc LLM cố gắng suy đoán hoặc bịa ra chính sách khi không có dữ liệu gốc làm điểm tựa (Grounding).

    Tối ưu chi phí & Độ trễ: Không tiêu tốn API token và giảm 1-2 giây chờ gọi LLM đối với các câu hỏi không có trong cơ sở tri thức.

# 3. Mã nguồn Java triển khai (Spring AI & REST Controller)

a) Data Transfer Objects (Java Records)

```Java
package com.rikkei.crm.dto;

import java.util.List;

// Record đại diện cho Ticket tham chiếu
public record TicketDto(
    String ticketId,
    String title,
    String resolutionContent,
    double similarityScore
) {}
```

```Java
package com.rikkei.crm.dto;

import java.util.List;

// Record đại diện cho kết quả trả về cho Client
public record ChatbotResponse(
    String draftEmail,
    List<TicketDto> references
) {}
```

```Java
package com.rikkei.crm.dto;

// Request DTO gửi từ Client
public record ComplaintRequest(
    String complaintText
) {}
```

b) TicketRagService

```Java
package com.rikkei.crm.service;

import com.rikkei.crm.dto.ChatbotResponse;
import com.rikkei.crm.dto.TicketDto;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;

import org.springframework.ai.document.Document;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Service
public class TicketRagService {

    private final VectorStore vectorStore;
    private final ChatModel chatModel;

    public TicketRagService(VectorStore vectorStore, ChatModel chatModel) {
        this.vectorStore = vectorStore;
        this.chatModel = chatModel;
    }

    @Transactional(readOnly = true)
    public ChatbotResponse generateDraftResponse(String complaintText) {
        // 1. Cấu hình SearchRequest: lấy tối đa 3 kết quả, ngưỡng tương đồng >= 0.6
        SearchRequest searchRequest = SearchRequest.query(complaintText)
                .withTopK(3)
                .withSimilarityThreshold(0.6);

        // 2. Truy vấn tương đồng trong Postgres Vector Store
        List<Document> matchedDocs = vectorStore.similaritySearch(searchRequest);

        // 3. LOGIC KIỂM DUYỆT PHÒNG THỦ (Defensive Validation)
        if (matchedDocs == null || matchedDocs.isEmpty()) {
            String fallbackEmail = "Kính gửi Quý khách,\n\n" +
                    "Cảm ơn Quý khách đã gửi phản hồi. Hệ thống đã ghi nhận khiếu nại của Quý khách và đang chuyển tiếp đến Chuyên viên cao cấp để xử lý trực tiếp.\n\n" +
                    "Chúng tôi sẽ liên hệ lại trong thời gian sớm nhất.\nTrân trọng!";
            return new ChatbotResponse(fallbackEmail, Collections.emptyList());
        }

        // 4. Map danh sách Document thành List<TicketDto>
        List<TicketDto> references = matchedDocs.stream().map(doc -> {
            Map<String, Object> metadata = doc.getMetadata();
            String ticketId = metadata.getOrDefault("ticket_id", "N/A").toString();
            String title = metadata.getOrDefault("title", "N/A").toString();
            double score = doc.getScore() != null ? doc.getScore() : 0.6;
            return new TicketDto(ticketId, title, doc.getContent(), score);
        }).collect(Collectors.toList());

        // 5. Soạn Prompt và gọi LLM (Happy Path)
        String context = matchedDocs.stream()
                .map(Document::getContent)
                .collect(Collectors.joining("\n---\n"));

        String promptText = String.format("""
                Bạn là nhân viên CSKH chuyên nghiệp. Dựa vào các ticket xử lý cũ dưới đây:
                %s

                Hãy soạn thư phản hồi ngắn gọn, lịch sự cho khiếu nại mới sau:
                %s
                """, context, complaintText);

        String draftEmail = chatModel.call(new Prompt(promptText)).getResult().getOutput().getContent();

        return new ChatbotResponse(draftEmail, references);
    }
}
```

c) TicketController

```Java
package com.rikkei.crm.controller;

import com.rikkei.crm.dto.ChatbotResponse;
import com.rikkei.crm.dto.ComplaintRequest;
import com.rikkei.crm.service.TicketRagService;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/v1/tickets")
public class TicketController {

    private final TicketRagService ticketRagService;

    public TicketController(TicketRagService ticketRagService) {
        this.ticketRagService = ticketRagService;
    }

    @PostMapping("/suggest")
    public ResponseEntity<ChatbotResponse> suggestResponse(@RequestBody ComplaintRequest request) {
        if (request.complaintText() == null || request.complaintText().trim().isEmpty()) {
            return ResponseEntity.badRequest().build();
        }
        ChatbotResponse response = ticketRagService.generateDraftResponse(request.complaintText());
        return ResponseEntity.ok(response);
    }
}
```

# 4. Giải trình chi tiết luồng xử lý và tối ưu hóa Transaction

Tối ưu hóa Database với @Transactional(readOnly = true):

    Bản chất: Đánh dấu transaction chỉ đọc giúp Hibernate/JPA và JDBC Driver không cần theo dõi sự thay đổi của Entity (Dirty Checking memory footprint = 0).

    Tốc độ: PostgreSQL tối ưu hóa kế hoạch truy vấn (Query Plan), giảm bớt overhead khóa ghi (Write Locks) trên bảng vector_store, tăng khả năng xử lý đồng thời (Throughput) cho API.

Cấu hình SearchRequest chuẩn xác:

    .withTopK(3) giới hạn kích thước ngữ cảnh truyền vào Prompt, tránh tràn token window của LLM.

    .withSimilarityThreshold(0.6) lọc bỏ các vector nằm ngoài vùng ngữ nghĩa liên quan, đóng vai trò màng lọc chất lượng đầu vào trước khi đến bước Defensive Validation.
