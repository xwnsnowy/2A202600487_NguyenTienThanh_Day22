# Marketing Claims Audit — Semantic Video Workspace

**Ngày rà soát:** 08/05/2026
**Người rà soát:** Founder / PM

## Bảng claim audit

| # | Câu gốc (Marketing Claim) | Mức | Evidence (Bằng chứng thực tế) | Honest version (Phiên bản trung thực & an toàn) |
|---| :--- | :---: | :--- | :--- |
| 1 | "Hệ thống AI của chúng tôi thay thế hoàn toàn chuyên gia y tế trong việc chẩn đoán và đưa ra phác đồ điều trị." | **C** | Không có. AI hiện tại chỉ có khả năng hỗ trợ phân tuyến (triage) và gợi ý dựa trên dữ liệu. | "AI đóng vai trò trợ lý y tế thông minh, hỗ trợ phân tuyến bệnh nhân tự động và giúp bác sĩ có thêm cơ sở dữ liệu để ra quyết định." |
| 2 | "Tính năng tìm kiếm ngữ nghĩa (Semantic Search) giúp trích xuất insight và định vị nội dung trong video chính xác đến từng giây." | **A** | Đã chứng minh được. Có demo thực tế sử dụng Whisper kết hợp kiến trúc RAG hoạt động mượt mà trên hệ thống. | *(Giữ nguyên, vì đã có đủ data và demo thực tế)* |
| 3 | "Tích hợp AI giúp tăng 50% hiệu suất làm việc của toàn bộ đội ngũ nhân sự ngay trong tuần đầu tiên." | **B** | Đã test ở quy mô lab hoặc một nhóm nhỏ (chưa chứng minh trên diện rộng). | "Tự động hóa các tác vụ lặp đi lặp lại, kỳ vọng giúp đội ngũ tiết kiệm đáng kể thời gian và tối ưu hóa hiệu suất làm việc." |
| 4 | "Thuật toán dự đoán chính xác 100% xu hướng thị trường và hành vi người dùng." | **C** | Thổi phồng. Không mô hình học máy nào đạt độ chính xác 100% với dữ liệu biến động. | "Thuật toán phân tích dữ liệu lịch sử để đưa ra dự báo có độ tin cậy cao, hỗ trợ ra quyết định bám sát xu hướng." |
| 5 | "Hệ thống tự động generate báo cáo tổng kết trong chưa đầy 3 giây." | **A** | Có log hệ thống chứng minh thời gian phản hồi của LLM pipeline luôn dưới 3s. | *(Giữ nguyên)* |
| 6 | "AI trả lời mọi câu hỏi của sinh viên chuẩn xác tuyệt đối, không bao giờ bịa đặt." | **C** | AI có rủi ro hallucination, không thể cam kết không bao giờ bịa. | "AI được thiết kế để trả lời sát với ngữ cảnh bài giảng nhất có thể, cung cấp heatmap để sinh viên tự kiểm chứng thông tin." |
| 7 | "Không cần phải nghe lại bất cứ video bài giảng nào, AI sẽ học thay bạn." | **C** | Sai lệch mục đích giáo dục, sinh viên vẫn phải học. | "AI giúp tóm tắt và trích xuất điểm chính, giúp bạn ôn tập video bài giảng nhanh và hiệu quả hơn." |
| 8 | "Sản phẩm bảo mật tuyệt đối, không ai có thể truy cập dữ liệu của bạn." | **C** | Chữ "tuyệt đối" rất rủi ro về mặt pháp lý an toàn thông tin. | "Sản phẩm áp dụng các tiêu chuẩn mã hóa bảo mật ngành để bảo vệ dữ liệu người dùng." |
| 9 | "AI nhận diện chính xác 95% giọng nói tiếng Việt chuyên ngành." | **B** | Chưa có report đo lường cụ thể tập từ vựng y khoa. | "AI tối ưu nhận diện tiếng Việt chuyên ngành, liên tục cải thiện qua quá trình tương tác." |
| 10| "Tiết kiệm 80% thời gian ôn thi cho sinh viên." | **B** | Cần survey thực tế diện rộng để chứng minh. | "Hỗ trợ sinh viên rút ngắn thời gian tìm kiếm thông tin trong video bài giảng." |

## Thống kê
- Tổng số claim: 10
- Mức A: 2
- Mức B: 3
- Mức C: 5

## TOP 3 priority sửa ngay
1. Rà soát và gỡ bỏ ngay lập tức các từ ngữ "hoàn toàn", "100%", "tuyệt đối" khỏi Landing Page và Pitch Deck để tránh vi phạm Điều 198.
2. Thêm "Disclaimer" (Miễn trừ trách nhiệm) rõ ràng trên giao diện AI chat: "AI có thể cung cấp thông tin sai lệch, cần tự đối chiếu lại với bài giảng."
3. Bổ sung các test-case để đo lường chính thức con số "% tiết kiệm thời gian" và "độ chính xác nhận diện giọng nói" để chuyển claim từ Mức B sang Mức A.