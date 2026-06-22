# Individual Reflection — Lab 18

**Tên:** Lê Thiên Khang  
**Module phụ trách:** Toàn bộ các module (M1, M2, M3, M4, M5) - Làm bài cá nhân

---

## 1. Đóng góp kỹ thuật

- **Module đã implement:** 
  - **Module 1: Advanced Chunking** (Semantic, Hierarchical, Structure-Aware).
  - **Module 2: Hybrid Search** (BM25 Search + Dense Search Qdrant + RRF rank fusion).
  - **Module 3: Reranking** (sentence-transformers Cross-Encoder).
  - **Module 4: RAGAS Evaluation** (RAGAS metrics + Diagnostic Tree failure analysis).
  - **Module 5: Enrichment Pipeline** (Summarize, HyQA, Contextual Prepend, Metadata, Combined Single-Call).
- **Các hàm/class chính đã viết:**
  - `chunk_semantic`, `chunk_hierarchical`, `chunk_structure_aware` trong [m1_chunking.py](file:///C:/Users/Admin/Documents/VinUni/CodeLab/Day18/Day18-Track3-Production-RAG-batch-2/src/m1_chunking.py).
  - `segment_vietnamese`, `BM25Search`, `DenseSearch`, `reciprocal_rank_fusion` trong [m2_search.py](file:///C:/Users/Admin/Documents/VinUni/CodeLab/Day18/Day18-Track3-Production-RAG-batch-2/src/m2_search.py).
  - `CrossEncoderReranker._load_model`, `CrossEncoderReranker.rerank` trong [m3_rerank.py](file:///C:/Users/Admin/Documents/VinUni/CodeLab/Day18/Day18-Track3-Production-RAG-batch-2/src/m3_rerank.py).
  - `evaluate_ragas`, `failure_analysis` trong [m4_eval.py](file:///C:/Users/Admin/Documents/VinUni/CodeLab/Day18/Day18-Track3-Production-RAG-batch-2/src/m4_eval.py).
  - `summarize_chunk`, `generate_hypothesis_questions`, `contextual_prepend`, `extract_metadata`, `_enrich_single_call`, `enrich_chunks` trong [m5_enrichment.py](file:///C:/Users/Admin/Documents/VinUni/CodeLab/Day18/Day18-Track3-Production-RAG-batch-2/src/m5_enrichment.py).
- **Số tests pass:** 37/37 tests pass trên tất cả các module.

---

## 2. Kiến thức học được

- **Khái niệm mới nhất:** 
  - **Hierarchical Chunking (Cha-Con):** Giải pháp tối ưu hóa sự đánh đổi giữa kích thước chunk trong tìm kiếm vector (Child chunk giúp tìm kiếm chính xác) và kích thước chunk cấp cho LLM (Parent chunk giúp giữ đầy đủ ngữ cảnh bao quanh).
  - **RRF (Reciprocal Rank Fusion):** Cơ chế kết hợp kết quả tìm kiếm từ khóa nghịch đảo (BM25) và tìm kiếm vector cosine (Dense Search) mà không gặp lỗi lệch đơn vị đo điểm số.
  - **Cross-Encoder Reranking:** Tác dụng của việc tính toán mức độ liên quan kép trực tiếp giữa câu hỏi và tài liệu giúp giải quyết triệt để các câu hỏi có độ nhiễu cao hoặc xung đột phiên bản chính sách.
- **Điều bất ngờ nhất:** 
  - Chế độ **Combined Single-Call** ở Module 5 giảm được tới 75% số lượng cuộc gọi API OpenAI so với gọi tuần tự các kỹ thuật làm giàu riêng lẻ, giúp tiết kiệm chi phí cực lớn khi làm RAG quy mô lớn.
- **Kết nối với bài giảng:** 
  - Ánh xạ trực tiếp toàn bộ các bài học lý thuyết về các khâu trong RAG nâng cao (Advanced RAG Pipeline) vào code thực thi thực tế.

---

## 3. Khó khăn & Cách giải quyết

- **Khó khăn lớn nhất:** 
  - Qdrant Docker local không chạy được trên máy do Docker Desktop chưa khởi động, dẫn đến lỗi kết nối Qdrant remote port 6333.
  - Lỗi UnicodeEncodeError khi in các ký tự tiếng Việt có dấu và emoji cảnh báo trên CMD/Powershell của Windows.
- **Cách giải quyết:** 
  - Lập trình cơ chế tự động Fallback sang Qdrant Local Client dạng file-based SQLite (`path="qdrant_db"`) nếu kết nối Docker bị lỗi. Cách này giúp chạy độc lập, offline không cần Docker.
  - Sử dụng tham số `$env:PYTHONIOENCODING="utf-8"` để ép Powershell Windows hiển thị UTF-8.
- **Thời gian debug:** Khoảng 1.5 giờ.

---

## 4. Nếu làm lại

- **Sẽ làm khác điều gì:** 
  - Sẽ thiết kế bộ lọc siêu dữ liệu cứng (Hard Filtering) cho các tài liệu chính sách cũ dựa trên thẻ `version` để loại bỏ tài liệu lưu trữ/lỗi thời trước khi so khớp ngữ nghĩa.
- **Module nào muốn thử tiếp:** 
  - Muốn thử nghiệm thêm các mô hình Cross-Encoder reranker tiếng Việt nhỏ gọn và nhanh hơn để tối ưu hóa Latency thời gian thực.

---

## 5. Tự đánh giá

| Tiêu chí | Tự chấm (1-5) |
|----------|---------------|
| Hiểu bài giảng | 5/5 |
| Code quality | 5/5 |
| Teamwork | 5/5 (Làm cá nhân độc lập) |
| Problem solving | 5/5 |
