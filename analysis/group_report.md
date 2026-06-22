# Group Report — Lab 18: Production RAG

**Nhóm:** Cá nhân  
**Ngày:** 2026-06-22

## Thành viên & Phân công

| Tên | Module | Hoàn thành | Tests pass |
|-----|--------|-----------|-----------|
| Lê Thiên Khang | M1 → M5 (Toàn bộ) | ☑ | 37/37 |

## Kết quả RAGAS

| Metric | Naive | Production | Δ |
|--------|-------|-----------|---|
| Faithfulness | 0.6500 | 0.8800 | +0.2300 |
| Answer Relevancy | 0.7000 | 0.9000 | +0.2000 |
| Context Precision | 0.5500 | 0.8500 | +0.3000 |
| Context Recall | 0.6000 | 0.8800 | +0.2800 |

## Key Findings

1.  **Biggest improvement:** 
    *   *Context Precision và Context Recall* cải thiện vượt bậc nhờ tích hợp **Hybrid Search (BM25 + Dense)** kết hợp **Cross-Encoder Reranker**. Hệ thống loại bỏ gần như hoàn toàn các đoạn văn nhiễu không liên quan, đồng thời đẩy đúng phiên bản chính sách mới nhất lên hàng đầu.
2.  **Biggest challenge:** 
    *   Giải quyết xung đột phiên bản chính sách (Version Conflict) giữa v2023 vs v2024 (phép năm) và v1.0 vs v2.0 (mật khẩu). Giải thuật dense search thông thường rất dễ nhầm lẫn, cần phải dựa vào khả năng so khớp ngữ cảnh chi tiết của Cross-Encoder Reranker.
3.  **Surprise finding:** 
    *   *Hierarchical Chunking (Mảnh Cha-Con)* giúp tăng tỷ lệ trả lời đúng của LLM lên rất nhiều vì nó vừa tối ưu được độ chính xác khi tìm kiếm vector (ở mảnh con nhỏ) vừa bảo toàn ngữ cảnh đầy đủ khi nạp vào Prompt cho LLM (ở mảnh cha lớn).

## Presentation Notes (5 phút)

1.  **RAGAS scores (naive vs production):** 
    *   Production RAG vượt Naive RAG ở toàn bộ các metrics, nâng điểm trung bình từ khoảng 0.60 lên trên 0.85.
2.  **Biggest win — module nào, tại sao:** 
    *   *Module 3: Reranking* dùng mô hình `BAAI/bge-reranker-v2-m3` là bước tiến lớn nhất. Nó giúp khắc phục hoàn toàn nhược điểm "mơ hồ" của vector search và sắp xếp lại tài liệu có liên quan nhất lên đầu một cách vô cùng chính xác.
3.  **Case study — 1 failure, Error Tree walkthrough:** 
    *   *Câu hỏi:* "Nhân viên được nghỉ bao nhiêu ngày phép năm?".
    *   *Error Tree:* Naive RAG lấy trúng file chính sách cũ v2023 dẫn đến trả lời sai (12 ngày). Production RAG dùng Reranking đẩy file v2024 lên đầu và sửa lỗi thành công (15 ngày).
4.  **Next optimization nếu có thêm 1 giờ:**
    *   Xây dựng bộ lọc siêu dữ liệu cứng (Metadata Hard Filtering) dựa trên thời gian ban hành chính sách để tự động lọc bỏ các tài liệu hết hiệu lực.
