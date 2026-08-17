# BÀI LÀM: DÒ LỖI & ĐÓNG GÓI — CƠ CHẾ TỰ SỬA LỖI (SELF-HEALING / ERROR FEEDBACK LOOP)

---

**1. Mã nguồn Java: `SelfHealingExtractionService**`

````java
package com.rikkei.academy.hr.service;

import com.fasterxml.jackson.core.JsonProcessingException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.chat.prompt.PromptTemplate;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Map;

@Service
public class SelfHealingExtractionService {

    private static final Logger log = LoggerFactory.getLogger(SelfHealingExtractionService.class);

    private final ChatModel chatModel;
    private final BeanOutputConverter<CandidateExtraction> converter;

    public SelfHealingExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
        this.converter = new BeanOutputConverter<>(CandidateExtraction.class);
    }

    /**
     * Java Record đại diện cho dữ liệu bóc tách
     */
    public record CandidateExtraction(
            String fullName,
            String phone,
            String email,
            List<String> skills,
            int yearsExperience
    ) {
        // Factory method trả về Record fallback mặc định khi vượt quá số lần thử lại
        public static CandidateExtraction defaultFallback() {
            return new CandidateExtraction("UNKNOWN_CANDIDATE", null, null, List.of(), 0);
        }
    }

    /**
     * Bóc tách dữ liệu với cơ chế Self-Healing / Error Feedback Loop
     *
     * @param rawText    Văn bản thô (CV/Email)
     * @param maxRetries Số lần thử lại tối đa khi gặp lỗi parse JSON
     * @return CandidateExtraction đối tượng hợp lệ hoặc fallback mặc định
     */
    public CandidateExtraction extractWithRetry(String rawText, int maxRetries) {
        String basePrompt = """
                Bạn là một hệ thống trích xuất hồ sơ ứng viên chuyên nghiệp.
                Nhiệm vụ: Trích xuất thông tin ứng viên từ văn bản thô bên dưới sang JSON.

                VĂN BẢN ĐẦU VÀO:
                \"\"\"
                {rawText}
                \"\"\"

                RÀNG BUỘC:
                - Chỉ trả về chuỗi JSON thuần hợp lệ (Raw JSON).
                - Tuyệt đối không dùng markdown block (```json).
                - Không thêm bất kỳ lời chào mừng, giải thích nào khác.

                HƯỚNG DẪN ĐỊNH DẠNG:
                {formatInstructions}
                """;

        StringBuilder errorFeedbackPrompt = new StringBuilder();
        String lastErrorJson = "";

        for (int attempt = 1; attempt <= maxRetries; attempt++) {
            try {
                // Xây dựng nội dung prompt (ghép feedback lỗi nếu có từ vòng lặp trước)
                String currentPromptTemplate = basePrompt + errorFeedbackPrompt.toString();

                PromptTemplate template = new PromptTemplate(currentPromptTemplate);
                Prompt prompt = template.create(Map.of(
                        "rawText", rawText,
                        "formatInstructions", converter.getFormatInstructions()
                ));

                log.info("Bắt đầu gọi AI bóc tách dữ liệu (Lần thử: {}/{})", attempt, maxRetries);
                String rawJson = chatModel.call(prompt).getResult().getOutput().getText();
                lastErrorJson = rawJson;

                // Thử giải tuần tự hóa chuỗi JSON sang Java Record
                return converter.convert(rawJson);

            } catch (Exception ex) {
                log.warn("Lần thử {}/{} thất bại do lỗi parse JSON: {}", attempt, maxRetries, ex.getMessage());

                // Kiểm tra nguyên nhân có phải do lỗi cú pháp JSON/Jackson không
                String errorMessage = (ex.getCause() instanceof JsonProcessingException)
                        ? ex.getCause().getMessage()
                        : ex.getMessage();

                // Cơ chế Feedback Loop: Đính kèm JSON lỗi và Message lỗi của Jackson vào Prompt cho lần gọi sau
                errorFeedbackPrompt = new StringBuilder();
                errorFeedbackPrompt.append("\n\n### LỖI Ở LẦN THỰC THI TRƯỚC (FEEDBACK ĐỂ SỬA LỖI):")
                        .append("\nChuỗi JSON bạn vừa sinh ra trước đó bị lỗi cú pháp: ")
                        .append(lastErrorJson)
                        .append("\nThông báo lỗi chi tiết từ Jackson Parser: ")
                        .append(errorMessage)
                        .append("\nYêu cầu: Hãy phân tích kỹ lỗi trên, tự sửa cú pháp và chỉ trả về chuỗi JSON thuần hợp lệ 100%.");
            }
        }

        // Trường hợp vượt quá số lần retry mà vẫn không thành công -> trả về Fallback Record an toàn
        log.error("Vượt quá số lần thử lại tối đa ({}). Kích hoạt cơ chế Graceful Degradation: Trả về Fallback mặc định.", maxRetries);
        return CandidateExtraction.defaultFallback();
    }
}

````

---

**2. Phân tích Trade-off chuyên sâu về Cơ chế Self-Healing**

| Khía cạnh Đánh giá                | Tác động Chi tiết                                                                                                                                                                                 | Mức độ & Đánh giá |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| **1. Chi phí Token (Token Cost)** | • **Tăng đáng kể (Tỉ lệ luỹ tiến):** Mỗi vòng lặp retry không chỉ nhân đôi chi phí gọi LLM mà còn làm dài Context Prompt do phải đính kèm chuỗi JSON lỗi trước đó + `exception.getMessage()`.<br> |

<br>• Nếu một request bị lỗi 2 lần (`attempt = 3`), chi phí Token cho request đó có thể tăng gấp **3.5 - 4 lần** so với request bình thường. | ⚠️ **Tiêu cực (Cần kiểm soát giới hạn `maxRetries` $\le 2$ hoặc $3$)** |
| **2. Độ trễ phản hồi (API Latency)** | • **Tăng gấp bội (High Latency Spike):** Mỗi lần gọi LLM mất trung bình từ 1.5s – 5s. Nếu kích hoạt 3 lần retry, độ trễ API sẽ tăng lên 6s – 15s.<br>

<br>• _Hệ quả:_ Làm nghẽn hàng đợi (queue) và có thể gây Timeout ở phía Client/Gateway nếu không thiết lập ngưỡng Timeout phù hợp. | ⚠️ **Tiêu cực (Không khuyến nghị dùng trực tiếp cho các luồng HTTP synchronous yêu cầu Real-time)** |
| **3. Độ tin cậy hệ thống (System Resilience)** | • **Khả năng tự phục hồi vượt trội (Zero 500 Failures):** Thay vì quăng lỗi làm sập luồng ETL, hệ thống cho phép LLM tự nhìn thấy lỗi cú pháp của Jackson để tự vá lỗi.<br>

<br>• **Graceful Degradation:** Nhờ có Fallback Record, downstream service luôn nhận được một đối tượng type-safe để tiếp tục xử lý thay vì bị gián đoạn luồng. | ✅ **Cực kỳ tích cực (Đảm bảo SLA và độ thông suốt cho luồng xử lý ETL)** |

---

**Khuyến nghị Kiến trúc:**

- Thiết lập `maxRetries = 2` (tổng tối đa 3 lần gọi) để cân bằng giữa tỉ lệ bóc tách thành công và chi phí token.
- Áp dụng cơ chế Self-Healing này cho **Batch Jobs / Async ETL Processing (Kafka, RabbitMQ, Spring Batch)** thay vì các API tra cứu trực tiếp dạng synchronous cần phản hồi dưới 1 giây.
