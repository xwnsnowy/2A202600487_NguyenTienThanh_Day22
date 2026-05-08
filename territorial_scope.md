# Đánh giá Phạm vi Lãnh thổ và Tuân thủ Pháp lý (Workshop 2)

## 1. Câu hỏi 1: User EU?
- **Có 1 user EU không?** Hiện tại **Không có** user ở EU. Sản phẩm (SVWorkspace) đang tập trung hoàn toàn vào sinh viên tại Việt Nam (kế hoạch deploy 500 sinh viên tại 3 trường đại học VN).
- **Có kế hoạch mở rộng EU 12 tháng tới không?** **Không**. Kế hoạch trong 12 tháng tới sau khi gọi seed là validate thị trường Việt Nam trước, sau đó nếu mở rộng thì sẽ đánh vào thị trường Đông Nam Á (SEA edtech market).
- **Kết quả:** EU AI Act áp dụng - **KHÔNG**.

## 2. Câu hỏi 2: Dữ liệu Việt Nam?
- **Liệt kê 5 loại dữ liệu cá nhân đang xử lý:**
  1. Tên người dùng / Sinh viên
  2. Địa chỉ Email (để đăng nhập/quản lý tài khoản)
  3. Lịch sử truy vấn / Câu hỏi (Hành vi học tập)
  4. Lịch sử xem video / URL video (Hành vi duyệt web liên quan đến bài giảng)
  5. Dữ liệu âm thanh/giọng nói (nếu sinh viên sử dụng voice-to-text hoặc nội dung audio của giảng viên được gửi lên server).
- **Có chuyển dữ liệu ra nước ngoài không?** **CÓ**. Sản phẩm sử dụng các API của bên thứ ba ở nước ngoài như Whisper API (OpenAI), Claude-3-Haiku (Anthropic), hoặc Gemini 1.5 Flash (Google) để xử lý dữ liệu RAG và text-to-speech on-the-fly.
- **Kết quả:** Nghị định 13/2023/NĐ-CP (Nghị định Bảo vệ Dữ liệu Cá nhân - PDPL) áp dụng. **CẦN** phải lập Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài.

## 3. Câu hỏi 3: Tầng rủi ro Luật AI VN?
- **Mức độ rủi ro:** **CAO**.
- **Lập luận:** Sản phẩm SVWorkspace can thiệp trực tiếp vào quá trình giáo dục bậc cao và đào tạo chuyên môn (đặc biệt là cho sinh viên khối ngành Y khoa và STEM); nếu AI sinh ra kết quả sai lệch hoặc ảo giác (hallucination) có thể dẫn đến việc hiểu sai kiến thức nghiêm trọng, do đó theo dự thảo/khung pháp lý AI của Việt Nam, ứng dụng này được xếp vào nhóm rủi ro Cao.

## 4. Lịch: 4 mốc deadline cụ thể cần lên Notion
1. **Deadline 1:** Hoàn thiện và nộp Hồ sơ đánh giá tác động xử lý dữ liệu cá nhân (Nghị định 13) - *[Trước khi Launch MVP chính thức ra công chúng]*
2. **Deadline 2:** Hoàn thiện và nộp Hồ sơ đánh giá tác động chuyển dữ liệu cá nhân ra nước ngoài (gửi API cho OpenAI/Anthropic/Google) - *[Cùng thời điểm với Deadline 1]*
3. **Deadline 3:** Xây dựng cơ chế "Graceful Handover" / "Heatmap Fallback" để giảm thiểu rủi ro AI (theo yêu cầu nhóm rủi ro cao) - *[Hoàn thành trong giai đoạn "NOW" của roadmap]*
4. **Deadline 4:** Rà soát định kỳ và cập nhật chính sách bảo mật, thông báo cho người dùng về việc dữ liệu được chia sẻ với AI bên thứ 3 - *[1 tuần trước khi mở rộng lượng user từ pilot 20 sinh viên lên 500 sinh viên]*
