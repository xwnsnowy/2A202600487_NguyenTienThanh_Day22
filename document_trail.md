# Document Trail — Semantic Video Workspace
**Date:** 08/05/2026

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại hồ sơ | Mục đích | Status | Link/Path / Deadline |
|---|------------|----------|--------|----------------------|
| 1 | Nhật ký kiểm thử claim AI | Chống Điều 198 (Kera) | ✗ | *Deadline: 15/05/2026* |
| 2 | Hồ sơ rà soát điều khoản vendor | Chống vendor risk | ✗ | *Deadline: 30/05/2026* |
| 3 | Nhật ký giám sát giao dịch bất thường | Chống Điều 324 (Pips) | ✅ | `wiki/transaction_log.md` |
| 4 | DPIA / CTIA đã nộp | Tuân thủ PDPL Điều 30 | ✗ | *Deadline: 22/05/2026* |
| 5 | Phê duyệt nội dung marketing | Chống Điều 198 (founder ký) | ✗ | *Deadline: 20/05/2026* |

---

## TOP 1 ưu tiên

**Loại:** #4 - DPIA / CTIA đã nộp (Đánh giá tác động xử lý/chuyển dữ liệu cá nhân)
**Lý do:** Đối với một sản phẩm AI trong giáo dục, việc thu thập, lưu trữ và đẩy dữ liệu sinh viên (audio, câu hỏi) qua API nước ngoài mà không có đánh giá tác động/đồng thuận sẽ vi phạm nghiêm trọng Điều 30 PDPL, có nguy cơ bị đình chỉ hoặc phạt nặng.

---

## Template build trong 1 tuần (Data Consent & Provenance Log)

### Người chịu trách nhiệm: AI Product Manager phối hợp cùng Data Engineer
### Tần suất cập nhật: Cập nhật ngay lập tức mỗi khi tích hợp luồng dữ liệu mới hoặc thay đổi cách thu thập data.
### Sample 3-5 dòng:
> **[Ngày thu thập]** | **[Tên Dataset/Nguồn dữ liệu]** | **[Mục đích sử dụng: Train/RAG/Analytics]** | **[Cơ sở pháp lý / Cơ chế đồng thuận (Opt-in link)]** | **[Trạng thái PII: Đã ẩn danh/Chưa]** | **[Người phê duyệt]**