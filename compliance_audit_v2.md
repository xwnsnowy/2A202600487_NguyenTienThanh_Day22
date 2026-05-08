# Báo cáo Rà soát Tuân thủ Pháp lý (Compliance Audit V2)

**Dự án:** Semantic Video Workspace
**Vai trò:** Chuyên viên Tuân thủ pháp lý chuyên về startup AI Việt Nam
**Ngày rà soát:** [Current Date]

Sau khi rà soát toàn bộ tài liệu Đầu tư (Investor Package) bao gồm PRD, Marketing Materials, Data Flow và Tech Stack, dưới đây là danh sách 7 vi phạm pháp lý tiềm năng được phát hiện.

---

## I. Nhóm Vi phạm Marketing (Pattern: Vụ kẹo Kera)

### VI PHẠM 1: Marketing thổi phồng về khả năng chính xác tuyệt đối của AI
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 198 (Tội lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** "TUYỆT ĐỐI KHÔNG chấp nhận AI 'bịa' ra Timestamp (Hallucinated Timestamp). Nếu đưa ra mốc thời gian, mốc đó phải có thực." và cam kết "latency dưới 3 giây."
- **Pattern khớp với:** Vụ kẹo Kera 11/2025 (3 KOL đi tù theo Điều 198 do thổi phồng công dụng sản phẩm).
- **Hành động sửa:**
  1. Xóa bỏ từ ngữ mang tính cam kết tuyệt đối như "TUYỆT ĐỐI KHÔNG" trong tất cả tài liệu marketing, PRD và nội dung hướng tới người dùng.
  2. Thêm disclaimer (tuyên bố miễn trừ trách nhiệm) hiển thị rõ ràng trên UI: "AI có thể tạo ra kết quả/mốc thời gian không chính xác, vui lòng tự kiểm chứng."
  3. Sửa cam kết "latency dưới 3 giây" thành "latency mục tiêu dưới 3 giây ở điều kiện mạng tiêu chuẩn".
- **Deadline:** 7 ngày.

### VI PHẠM 2: Cung cấp số liệu tài chính gây hiểu lầm cho nhà đầu tư
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 174 (Tội lừa đảo chiếm đoạt tài sản)
- **Bằng chứng trong sản phẩm:** Khẳng định trên Twitter Pitch/Elevator Pitch: "LTV/CAC = 5.1x, payback 1.2 tháng." nhưng lại che giấu sự thật trong dấu ngoặc ở phần dưới: "(Lưu ý: LTV/CAC là ước tính từ pilot wizard-of-oz, chưa có actual payment transaction)".
- **Pattern khớp với:** Vụ kẹo Kera 11/2025 (Che giấu sự thật trong quảng cáo, cung cấp thông tin sai lệch gây hiểu lầm dẫn đến hậu quả nghiêm trọng).
- **Hành động sửa:**
  1. Loại bỏ các chỉ số LTV/CAC và Payback chưa có thật ra khỏi Elevator Pitch và Twitter Pitch.
  2. Ở phần Traction, ghi rõ ngay từ đầu: "Số liệu dự kiến mô phỏng dựa trên khảo sát nhóm nhỏ, chưa có doanh thu thực tế".
  3. Cập nhật lại Pitch Deck, không sử dụng số liệu ảo để chốt deal 150K USD với nhà đầu tư.
- **Deadline:** 3 ngày.

### VI PHẠM 3: Khuyến khích hành vi vi phạm bản quyền và TOS của nền tảng
- **Luật áp dụng:** Bộ luật Hình sự VN
- **Điều:** Điều 198 / Điều 225 (Xâm phạm quyền tác giả)
- **Bằng chứng trong sản phẩm:** Định hướng chiến lược "Extension chỉ 'kí sinh' (overlay) lên player có sẵn của nhà trường", và mô tả "không lưu trữ vĩnh viễn trên server để lách rủi ro bản quyền nhà trường".
- **Pattern khớp với:** Vụ kẹo Kera 11/2025 (Kinh doanh dựa trên ranh giới mập mờ, công khai hướng dẫn lách luật và vi phạm chính sách nền tảng).
- **Hành động sửa:**
  1. Xóa bỏ hoàn toàn các từ ngữ như "ký sinh" (parasitic/overlay) hoặc "lách rủi ro".
  2. Đổi định vị sản phẩm thành "công cụ hỗ trợ accessibility dành cho người học".
  3. Xây dựng cơ chế tôn trọng bản quyền: tự động vô hiệu hóa extension trên các domain bị khiếu nại hoặc có cơ chế cho phép nhà trường opt-out.
- **Deadline:** 7 ngày.

---

## II. Nhóm Vi phạm Dữ liệu Cá nhân (Pattern: Vụ rò rỉ CIC)

### VI PHẠM 4: Trích xuất trái phép dòng dữ liệu âm thanh và văn bản
- **Luật áp dụng:** Luật BVDLCN 91/2025/QH15
- **Điều:** Điều 30 (Xử lý dữ liệu cá nhân thu thập từ hoạt động ghi âm, ghi hình)
- **Bằng chứng trong sản phẩm:** "Dữ liệu: Audio stream và DOM text trích xuất on-the-fly từ tab trình duyệt của user."
- **Pattern khớp với:** Vụ rò rỉ CIC 9/2025 (PDPL Điều 8 phạt 10x doanh thu do thu thập dữ liệu trái phép).
- **Hành động sửa:**
  1. Hiển thị banner yêu cầu sinh viên đồng ý (Consent) rõ ràng trước khi cấp quyền thu âm/đọc DOM.
  2. Chỉ bắt đầu trích xuất âm thanh khi người dùng chủ động click vào nút kích hoạt AI trên một video cụ thể.
  3. Bổ sung Chính sách Bảo mật (Privacy Policy) giải thích rõ audio stream được gửi đi đâu và không dùng để huấn luyện model.
- **Deadline:** 14 ngày.

### VI PHẠM 5: Lưu trữ nội dung người dùng qua cơ chế Caching trái phép
- **Luật áp dụng:** Luật BVDLCN 91/2025/QH15
- **Điều:** Điều 30 PDPL / Nguyên tắc hạn chế lưu trữ dữ liệu
- **Bằng chứng trong sản phẩm:** "Lịch sử truy vấn trùng lặp (nhiều sinh viên hỏi cùng 1 câu ở cùng 1 video) cho phép hệ thống cache kết quả, giảm mạnh chi phí gọi API LLM và Whisper."
- **Pattern khớp với:** Vụ rò rỉ CIC 9/2025 (Lưu trữ và khai thác dữ liệu vượt quá mục đích ban đầu mà không có sự đồng ý).
- **Hành động sửa:**
  1. Thiết lập cơ chế mã hóa ẩn danh (anonymization) toàn bộ lịch sử truy vấn trước khi đưa vào cache.
  2. Xóa bỏ hoàn toàn thông tin định danh cá nhân (PII) ra khỏi log hệ thống.
  3. Cung cấp tùy chọn "Opt-out of caching" cho người dùng trong trang cài đặt.
- **Deadline:** 14 ngày.

---

## III. Nhóm Vi phạm Phân loại AI (Luật AI VN)

### VI PHẠM 6: Thiếu đánh giá rủi ro hệ thống AI trong môi trường giáo dục
- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15
- **Điều:** Điều 9 (Phân loại rủi ro AI)
- **Bằng chứng trong sản phẩm:** "Sử dụng Whisper API và Vision-LLMs để trích xuất ngữ nghĩa từ cả giọng nói và hình ảnh slide." và "AI điều khiển trình phát video".
- **Pattern khớp với:** EU AI Act (Hệ thống AI ứng dụng trong giáo dục và học tập thường bị xếp vào nhóm Rủi ro cao - High Risk, cần giám sát chặt chẽ).
- **Hành động sửa:**
  1. Bổ sung mục "Đánh giá Phân loại Rủi ro AI" vào PRD.
  2. Có kế hoạch lập hồ sơ đăng ký hệ thống AI theo hướng dẫn của Bộ TTTT.
  3. Đảm bảo có "Graceful Handover" (như tính năng Heatmap) để con người (sinh viên) luôn là người đưa ra quyết định cuối cùng, không phụ thuộc 100% vào AI.
- **Deadline:** 30 ngày.

---

## IV. Nhóm Vi phạm Vendor/Payment (Pattern: Vụ Mr Pips)

### VI PHẠM 7: Rủi ro chuyển dữ liệu xuyên biên giới qua API nước ngoài
- **Luật áp dụng:** Bộ luật Hình sự VN / Luật BVDLCN 91/2025/QH15
- **Điều:** Điều 324 BLHS (Rửa tiền/Rủi ro thanh toán) / Điều khoản về luân chuyển dữ liệu ra nước ngoài của PDPL
- **Bằng chứng trong sản phẩm:** "API provider bị sập... tự động switch sang dùng Gemini 1.5 Flash... (đã nạp sẵn tiền vào Google Cloud)." và mục tiêu thu tiền "2,000-5,000 sinh viên tại VN trả $5/tháng".
- **Pattern khớp với:** Vụ Mr Pips 2/2026 (Shark Bình bị đề nghị truy tố theo Điều 324 do rủi ro thanh toán và dòng tiền/dữ liệu chạy qua hệ thống vendor ngoại không kiểm soát).
- **Hành động sửa:**
  1. Rà soát luồng thanh toán quốc tế (Stripe/Paddle) để đảm bảo tuân thủ quy định thuế nhà thầu tại Việt Nam.
  2. Yêu cầu ký Thỏa thuận Xử lý Dữ liệu (DPA) với OpenAI, Anthropic, và Google Cloud.
  3. Cam kết kỹ thuật trong PRD: Cơ chế chặn luân chuyển thông tin định danh cá nhân của sinh viên ra khỏi lãnh thổ Việt Nam (trước khi đẩy text sang OpenAI).
- **Deadline:** 14 ngày.
