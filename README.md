# Chatbot mô hình ngôn ngữ

## Mục tiêu

Xây dựng một chatbot có thể tiếp nhận câu hỏi bằng ngôn ngữ tự nhiên và đưa ra câu trả lời hữu ích. Dự án hướng tới việc tìm hiểu quy trình chuẩn bị dữ liệu, huấn luyện hoặc tinh chỉnh mô hình ngôn ngữ, sau đó đánh giá chất lượng chatbot trên các câu hỏi thực tế.

## Ý tưởng ban đầu

- Dùng bộ dữ liệu hội thoại để giúp mô hình học cách hiểu câu hỏi và tạo câu trả lời.
- Thử nghiệm với bộ [OpenAssistant/oasst1](https://huggingface.co/datasets/OpenAssistant/oasst1), một tập dữ liệu hội thoại có sẵn các lượt trao đổi giữa người dùng và trợ lý.
- Xây dựng cơ chế ghi nhận những câu hỏi mới mà chatbot chưa xử lý tốt, để có thể xem lại, bổ sung dữ liệu và cải thiện hệ thống.
- Đánh giá câu trả lời để biết chatbot trả lời đúng trọng tâm, hữu ích và nhất quán đến mức nào.

## Kiến trúc chatbot

```mermaid
flowchart LR
    U[User Interface] --> C[Chat Controller]
    C --> L[Language Model]
    L --> C
    C --> U
    C --> E[Response Evaluator]
    U --> F[Feedback & Logging]
    C --> F
    E --> F
    F --> D[Dataset Improvement]
    D --> T[Training / Fine-tuning]
    T --> L
```

- **User Interface:** Nhận câu hỏi và hiển thị câu trả lời, trạng thái hoặc yêu cầu làm rõ.
- **Chat Controller:** Điều phối lượt chat, quản lý lịch sử hội thoại và gọi mô hình cùng các thành phần liên quan.
- **Language Model:** Tạo câu trả lời dựa trên câu hỏi, ngữ cảnh hội thoại và dữ liệu/mô hình đã chuẩn bị.
- **Response Evaluator:** Đánh giá câu trả lời theo các tiêu chí đã chọn. Ban đầu có thể dùng để phân tích và cải thiện ngoại tuyến; chỉ dùng để chặn hoặc yêu cầu tạo lại câu trả lời nếu thử nghiệm cho thấy cần thiết.
- **Feedback & Logging:** Ghi lại câu hỏi, ngữ cảnh cần thiết, câu trả lời, kết quả đánh giá và phản hồi của người dùng. Cần tránh ghi thông tin nhạy cảm không cần thiết.
- **Dataset Improvement:** Rà soát các trường hợp đã ghi nhận, sửa hoặc bổ sung dữ liệu, tạo phiên bản dữ liệu mới rồi thử nghiệm huấn luyện/tinh chỉnh.

Luồng chính: **người dùng gửi câu hỏi → Chat Controller lấy ngữ cảnh → Language Model tạo câu trả lời → giao diện hiển thị**. Sau đó, câu hỏi và câu trả lời có thể được đánh giá, nhận phản hồi và ghi nhận để cải thiện dữ liệu ở vòng sau.

## Hướng xử lý câu hỏi chưa biết

Hiện có hai hướng đang được cân nhắc:

1. **Sinh câu trả lời:** Mô hình tự tạo câu trả lời cho câu hỏi mới. Cách này giúp chatbot phản hồi linh hoạt, nhưng câu trả lời có thể sai hoặc thiếu căn cứ.
2. **Đánh giá câu trả lời:** Hệ thống kiểm tra hoặc chấm điểm một câu trả lời có sẵn, hay xác định câu hỏi cần được xem xét thêm. Cách này giúp kiểm soát chất lượng tốt hơn, nhưng tự nó chưa tạo ra câu trả lời hoàn chỉnh cho người dùng.

Hai hướng này không nhất thiết loại trừ nhau. Một phiên bản ban đầu có thể sinh câu trả lời, đồng thời lưu lại câu hỏi và phản hồi để đánh giá sau. Với những trường hợp mô hình thiếu tự tin, chatbot có thể ghi nhận câu hỏi thay vì khẳng định một câu trả lời chưa chắc chắn. Quyết định cuối cùng sẽ dựa trên thử nghiệm và mục tiêu ưu tiên của dự án.


## Phạm vi phiên bản đầu

Ưu tiên làm rõ luồng cơ bản: nhập câu hỏi → chatbot trả lời hoặc báo chưa đủ thông tin → lưu lại trường hợp cần xem xét → đánh giá kết quả. Việc huấn luyện mô hình từ đầu hay tinh chỉnh một mô hình có sẵn sẽ được quyết định sau khi khảo sát dữ liệu và tài nguyên tính toán.

## Trạng thái

- [ ] Checkpoint 1: Khảo sát dữ liệu
- [ ] Checkpoint 2: Chuẩn bị dữ liệu
- [ ] Checkpoint 3: Chatbot phiên bản cơ sở
- [ ] Checkpoint 4: Đánh giá câu trả lời
- [ ] Checkpoint 5: Ghi nhận phản hồi và câu hỏi mới
- [ ] Checkpoint 6: Cải thiện dữ liệu và mô hình
- [ ] Checkpoint 7: Hoàn thiện vòng lặp

## Ghi chú

Đây là kế hoạch ban đầu và có thể điều chỉnh sau khi kiểm tra dữ liệu, thử nghiệm mô hình cơ sở và xác định giới hạn về thời gian cũng như tài nguyên tính toán.
