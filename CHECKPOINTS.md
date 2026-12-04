# Checkpoint công việc

Các checkpoint được sắp theo thứ tự để có thể hoàn thành và kiểm tra từng phần. Có thể điều chỉnh phạm vi tùy theo thời gian và tài nguyên.

## Checkpoint 1 — Khảo sát dữ liệu

- [ ] Tải xong OASST1 và xác nhận các tệp đọc được.
- [ ] Tìm hiểu cấu trúc, các trường dữ liệu, ngôn ngữ và giấy phép.
- [ ] Chọn phạm vi ngôn ngữ và loại hội thoại phù hợp.

**Hoàn thành khi:** có ghi chú về cấu trúc dữ liệu và tập con sẽ dùng.

## Checkpoint 2 — Chuẩn bị dữ liệu

- [ ] Chuyển dữ liệu sang định dạng thống nhất cho hội thoại.
- [ ] Lọc mẫu lỗi, trùng lặp hoặc không phù hợp.
- [ ] Tách tập huấn luyện, kiểm định và kiểm tra; tránh để các phần của cùng hội thoại lọt sang nhiều tập.
- [ ] Lưu hướng dẫn xử lý và phiên bản dữ liệu.

**Hoàn thành khi:** có thể nạp dữ liệu ổn định và biết mỗi tập dùng để làm gì.

## Checkpoint 3 — Chatbot phiên bản cơ sở

- [ ] Chọn một mô hình có sẵn làm mốc thử nghiệm.
- [ ] Tạo giao diện tối thiểu để nhập câu hỏi và xem câu trả lời.
- [ ] Viết Chat Controller để quản lý lịch sử và gọi mô hình.
- [ ] Thử một số câu hỏi mẫu và ghi lại kết quả ban đầu.

**Hoàn thành khi:** có thể trò chuyện qua một luồng đầu-cuối đơn giản.

## Checkpoint 4 — Đánh giá câu trả lời

- [ ] Tạo một bộ câu hỏi kiểm tra đại diện cho mục đích chatbot.
- [ ] Chọn tiêu chí: đúng trọng tâm, chính xác, hữu ích, mạch lạc và biết báo khi thiếu thông tin.
- [ ] So sánh câu trả lời của phiên bản cơ sở.
- [ ] Quyết định evaluator sẽ chỉ ghi nhận điểm số hay có vai trò yêu cầu tạo lại/chuyển xử lý.

**Hoàn thành khi:** có cách đánh giá lặp lại được và biết các lỗi phổ biến.

## Checkpoint 5 — Ghi nhận phản hồi và câu hỏi mới

- [ ] Thiết kế bản ghi gồm câu hỏi, ngữ cảnh cần thiết, câu trả lời, đánh giá và phản hồi người dùng.
- [ ] Thêm chức năng ghi nhận câu trả lời kém hoặc câu hỏi chưa xử lý được.
- [ ] Xác định cách hạn chế lưu dữ liệu nhạy cảm và cách xem/xóa bản ghi.

**Hoàn thành khi:** có thể truy lại một trường hợp cần cải thiện và hiểu vì sao nó được ghi nhận.

## Checkpoint 6 — Cải thiện dữ liệu và mô hình

- [ ] Rà soát các bản ghi; chỉ chọn trường hợp phù hợp để đưa vào dữ liệu.
- [ ] Tạo phiên bản dữ liệu mới có thể truy xuất nguồn gốc.
- [ ] Thử tinh chỉnh mô hình (hoặc phương án phù hợp với tài nguyên) và so sánh với phiên bản cơ sở trên cùng bộ câu hỏi.
- [ ] Lưu kết quả, cấu hình và quyết định có tiếp tục dùng phiên bản mới hay không.

**Hoàn thành khi:** có thể so sánh khách quan trước và sau cải tiến.

## Checkpoint 7 — Hoàn thiện vòng lặp

- [ ] Chốt luồng xử lý khi chatbot không đủ tự tin hoặc không có câu trả lời tốt.
- [ ] Kiểm tra toàn bộ luồng: hỏi → trả lời → đánh giá/feedback → ghi nhận → rà soát → cập nhật.
- [ ] Cập nhật hướng dẫn chạy và giới hạn hiện tại của chatbot.

**Hoàn thành khi:** quy trình sử dụng và cải thiện chatbot được ghi lại rõ ràng.