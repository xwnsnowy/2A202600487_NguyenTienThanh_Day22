# Mục đích: Hồ sơ chứng cứ (Audit Trail) - Bảo hiểm pháp lý cho Founder/PM khi có thanh tra hoặc rủi ro phát sinh.

### 1. Bảng đối chiếu 5 loại hồ sơ trọng yếu

| Loại hồ sơ thẩm định (Due Diligence) | Trạng thái | Link hiện tại / Deadline hoàn thành |
| :--- | :---: | :--- |
| **1. Data Provenance & Consent Log** (Hồ sơ nguồn gốc dữ liệu & Sự đồng thuận của người dùng) | ❌ | *Deadline: 15/05/2026* |
| **2. AI Model Evaluation & Bias Report** (Báo cáo đánh giá sai số & độ lệch của AI trước khi deploy) | ✅ | `docs/ai_eval_q1_2026.pdf` |
| **3. System Architecture & Decision Log** (Nhật ký quyết định thiết kế hệ thống - ADRs) | ✅ | `wiki/architecture_decisions.md` |
| **4. Data Privacy & Security Compliance** (Đánh giá tuân thủ bảo mật dữ liệu & PII) | ❌ | *Deadline: 22/05/2026* |
| **5. Third-party Vendor Assessment** (Hồ sơ thẩm định các API/LLM bên thứ ba đang sử dụng) | ❌ | *Deadline: 30/05/2026* |

---

### 2. Chọn TOP 1 ưu tiên

* **Rủi ro cao nhất hiện tại:** Ô ❌ số 1 - **Data Provenance & Consent Log** (Hồ sơ nguồn gốc dữ liệu).
* **Lý do:** Đối với một sản phẩm AI, việc thu thập, lưu trữ và đưa dữ liệu (đặc biệt là dữ liệu người dùng trong các dự án Smart City hoặc Y tế) vào pipeline RAG/LLM mà không có giấy tờ chứng minh tính hợp pháp về bản quyền và sự đồng thuận sẽ là "tử huyệt" pháp lý nguy hiểm nhất, có thể dẫn đến việc dự án bị đình chỉ ngay lập tức.

---

### 3. Hành động 1 tuần (Cho TOP 1)

* **Template tài liệu sẽ xây (Data Consent & Provenance Log):**
  > **[Ngày thu thập]** | **[Tên Dataset/Nguồn dữ liệu]** | **[Mục đích sử dụng: Train/RAG/Analytics]** | **[Cơ sở pháp lý / Cơ chế đồng thuận (Opt-in link)]** | **[Trạng thái PII: Đã ẩn danh/Chưa]** | **[Người phê duyệt]**

* **Người chịu trách nhiệm:** AI Product Manager phối hợp cùng Data Engineer.
* **Tần suất cập nhật:** Cập nhật ngay lập tức **mỗi khi** tích hợp một nguồn dữ liệu (data source) mới vào hệ thống hoặc thay đổi flow thu thập data của người dùng.