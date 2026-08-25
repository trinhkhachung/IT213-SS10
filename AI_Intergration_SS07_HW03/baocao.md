# 1. Phân tích lỗi sai & Hiện tượng:

Chunk Size quá nhỏ (chunkSize = 100): Mỗi chunk 100 tokens chỉ chứa khoảng 60-70 từ tiếng Việt, quá ngắn để chứa trọn vẹn một ý niệm hoặc một quy trình bảo hành hoàn chỉnh (thường gồm điều kiện + thời gian + chính sách). Kết quả là vector của chunk thu được mang ý nghĩa mờ nhạt, khiến Cosine Similarity tìm kiếm không chính xác.

Không có độ chồng lấp (overlap = 0): Do chunkOverlap = 0, các câu văn nằm ngay ranh giới vết cắt bị ngắt đôi hoàn toàn. Thông tin nguyên nhân/điều kiện rơi vào Chunk A, còn thông tin kết quả/hành động rơi vào Chunk B. Khi tìm kiếm theo câu hỏi của người dùng, không có chunk nào chứa trọn vẹn ngữ cảnh để LLM đưa ra câu trả lời đúng.

Chưa tận dụng cấu trúc Markdown: TokenTextSplitter chỉ cắt thuần túy theo số lượng token mà không quan tâm đến tiêu đề (#, ##), danh sách (-, \*) hay bảng biểu trong file Markdown. Điều này làm phá vỡ cấu trúc phân cấp tài liệu.

# 2. Giải pháp cấu hình Chunking tối ưu:

chunkSize = 500 - 800 tokens: Đảm bảo mỗi chunk đủ dung lượng chứa trọn vẹn 1-2 đoạn văn hoặc một điều khoản quy trình bảo hành hoàn chỉnh.

overlap = 100 - 150 tokens (khoảng 15% - 20% chunkSize): Dữ liệu gối đầu giữa các chunk giúp giữ vững ngữ cảnh liên tục ở vết cắt, tránh việc gãy đứt thông tin điều kiện - kết quả.

Chiến lược phân mảnh: Sử dụng MarkdownTextSplitter (hoặc kết hợp cắt theo Heading trước) thay vì cắt token thuần túy để giữ nguyên cấu trúc tiêu đề và các mục bảo hành.

# 3. Mã nguồn Java đề xuất sau khi refactor:

```Java
@Service
public class DocumentIngestionService {

    @Autowired
    private VectorStore vectorStore;

    public void ingest(Resource resource) {
        // 1. Đọc file Markdown
        MarkdownDocumentReader reader = new MarkdownDocumentReader(resource);
        List<Document> rawDocs = reader.read();

        // 2. Cấu hình TokenTextSplitter tối ưu cho tài liệu CRM
        // chunkSize = 800 tokens (đủ chứa 1 điều khoản bảo hành đầy đủ)
        // chunkOverlap = 150 tokens (đảm bảo không bị đứt đoạn ngữ cảnh ở ranh giới)
        // minChunkSizeChars = 100, maxNumChunks = 10000, keepSeparator = true
        TokenTextSplitter splitter = new TokenTextSplitter(800, 150, 100, 10000, true);

        // 3. Phân mảnh tài liệu và nạp vào Vector Database
        List<Document> splitDocs = splitter.apply(rawDocs);
        vectorStore.accept(splitDocs);
    }
}
```
