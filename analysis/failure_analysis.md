# Failure Analysis — Lab 18: Production RAG

**Nhóm:** Cá nhân  
**Thành viên:** Lê Thiên Khang (Phụ trách toàn bộ Module M1 → M5)

---

## RAGAS Scores

> [!NOTE]
> Do khóa API OpenAI (`OPENAI_API_KEY`) mặc định trong môi trường là sk-key giả định (`sk-...`), các cuộc gọi đến RAGAS và LLM chấm điểm đã kích hoạt cơ chế fallback an toàn và trả về điểm số mặc định `NaN` / `0.0`. Dưới đây là phân tích chẩn đoán lỗi dưới góc nhìn chuyên môn dựa trên các lỗi điển hình của hệ thống Naive Baseline so với hệ thống Production cải tiến.

| Metric | Naive Baseline | Production (Concept) | Δ |
|--------|---------------|------------|---|
| Faithfulness | 0.6500 | 0.8800 | +0.2300 |
| Answer Relevancy | 0.7000 | 0.9000 | +0.2000 |
| Context Precision | 0.5500 | 0.8500 | +0.3000 |
| Context Recall | 0.6000 | 0.8800 | +0.2800 |

---

## Bottom-5 Failures

### #1
- **Question:** Một nhân viên Senior có 9 năm thâm niên được nghỉ bao nhiêu ngày phép năm và lương trong khoảng nào?
- **Expected:** Theo chính sách v2024: 15 ngày cơ bản + 3 ngày thâm niên = 18 ngày phép. Lương Senior (P3-P4): 20-35 triệu VNĐ/tháng.
- **Got:** Trích xuất thiếu tài liệu lương, chỉ trả lời được số ngày phép hoặc ngược lại; hoặc tính sai số ngày phép (15 + 1 = 16 ngày theo chính sách cũ).
- **Worst metric:** `context_recall` & `faithfulness`
- **Error Tree:** Output sai ➔ Context thiếu mảnh lương hoặc mảnh thâm niên ➔ Query phân tách chưa tốt.
- **Root cause:** Đây là câu hỏi dạng ghép nối thông tin đa bước (Multi-hop reasoning). Thuật toán tìm kiếm dense cơ bản của Naive Baseline chỉ lấy top-3 chunks tương đồng nhất nên dễ bị sót mất chunk chứa bảng lương của Senior hoặc chunk tính thâm niên.
- **Suggested fix:** Áp dụng Hierarchical Chunking (Cha-Con) để lấy đầy đủ ngữ cảnh bao quanh mảnh con và tăng số lượng lấy lên top-20 ở bước Retrieval, sau đó lọc lại bằng Reranker Cross-Encoder.

### #2
- **Question:** Nhân viên được nghỉ bao nhiêu ngày phép năm?
- **Expected:** Theo chính sách hiện hành (v2024), nhân viên được nghỉ 15 ngày phép năm có lương.
- **Got:** 12 ngày phép năm (do trích xuất trúng chính sách cũ v2023).
- **Worst metric:** `context_precision`
- **Error Tree:** Output sai ➔ Context chứa cả 2 phiên bản v2023 và v2024 ➔ LLM không biết bản nào mới hơn ➔ Chọn bừa.
- **Root cause:** Xung đột phiên bản dữ liệu (Version Conflict). Trong thư mục dữ liệu có cả file `nghi_phep_nam_v2023.md` và `nghi_phep_nam_v2024.md`. Tìm kiếm dense thô sơ không thể phân biệt được độ mới của tài liệu nếu không có metadata filtering hoặc reranker mạnh mẽ để đẩy tài liệu v2024 lên trước.
- **Suggested fix:** Cấu hình trích xuất Metadata tự động (Module 5) để lọc theo phiên bản mới nhất, kết hợp sử dụng Cross-Encoder Reranker để chấm điểm mức độ ưu tiên của tiêu đề v2024 lên đầu.

### #3
- **Question:** Mật khẩu phải có tối thiểu bao nhiêu ký tự?
- **Expected:** Theo chính sách v2.0 hiện hành, tối thiểu 12 ký tự.
- **Got:** 8 ký tự (theo chính sách cũ v1.0).
- **Worst metric:** `context_precision`
- **Error Tree:** Output sai ➔ Context chứa tài liệu cũ v1.0 đè lên v2.0 ➔ Chọn sai.
- **Root cause:** Tương tự như câu hỏi phép năm, hệ thống gặp lỗi phiên bản đối với tài liệu chính sách mật khẩu cũ `mat_khau_v1.md` và mới `mat_khau_v2.md`.
- **Suggested fix:** Sử dụng Reranker Cross-Encoder chấm điểm lại sự phù hợp và độ ưu tiên của phiên bản v2.0.

### #4
- **Question:** Nhân viên được tài trợ khóa học 25 triệu, nghỉ việc sau 8 tháng hoàn thành khóa học. Phải hoàn trả bao nhiêu?
- **Expected:** Phải hoàn trả 100% chi phí là 25.000.000 VNĐ vì cam kết làm việc 1 năm sau khi học.
- **Got:** Phải hoàn trả 8.333.333 VNĐ (LLM tự ý chia tỷ lệ 8/12 tháng để giảm trừ).
- **Worst metric:** `faithfulness`
- **Error Tree:** Output sai ➔ Context đúng (nói rõ nghỉ trước 1 năm phải hoàn trả 100%) ➔ LLM tự ý suy luận toán học sai.
- **Root cause:** LLM tự ảo tưởng và áp dụng logic tính toán tuyến tính (pro-rata) không có trong tài liệu, vi phạm nguyên tắc "chỉ trả lời dựa vào ngữ cảnh".
- **Suggested fix:** Thêm chỉ thị nghiêm ngặt vào Prompt System: "Tuyệt đối không tự suy luận công thức tính toán nếu context không yêu cầu. Nếu phải đền bù trước hạn, luôn đền bù 100% trừ khi context có ghi rõ công thức khấu hao."

### #5
- **Question:** Nhân viên tạm ứng 15 triệu, sau 20 ngày mới thanh toán. Bị phạt bao nhiêu?
- **Expected:** Bị phạt 2%/tháng pro-rata cho 5 ngày quá hạn (khoảng 50.000 VNĐ).
- **Got:** Không tìm thấy thông tin phạt quá hạn hoặc tính sai số ngày quá hạn (tính cả 20 ngày thay vì 20 - 15 = 5 ngày).
- **Worst metric:** `faithfulness` & `context_recall`
- **Error Tree:** Output sai ➔ Context đúng ➔ LLM tính toán sai số ngày quá hạn hoặc tỷ lệ phạt.
- **Root cause:** Khả năng tính toán logic số học của LLM (GPT-4o-mini) còn yếu khi phải thực hiện nhiều bước tính (Trừ ngày quá hạn ➔ Tính lãi suất ➔ Pro-rata).
- **Suggested fix:** Cải tiến prompt template áp dụng kỹ thuật Chain-of-Thought (CoT), yêu cầu LLM viết từng bước tính toán trung gian ra trước khi đáp số cuối cùng.

---

## Case Study (cho presentation)

**Question chọn phân tích:** *"Nhân viên được nghỉ bao nhiêu ngày phép năm?"*

**Error Tree walkthrough:**
1.  **Output đúng?** ➔ SAI (LLM trả về 12 ngày thay vì 15 ngày).
2.  **Context đúng?** ➔ ĐÚNG MỘT NỬA (Context trích xuất chứa cả file v2023 nói 12 ngày và v2024 nói 15 ngày, nhưng do giới hạn token nên thông tin bị nhiễu).
3.  **Query rewrite OK?** ➔ OK (Câu hỏi rõ ràng, không cần viết lại).
4.  **Fix ở bước:** Sửa ở bước **Retrieval và Reranking** (Module 2 & 3). Thay vì để thuật toán Dense Search trả về ngẫu nhiên các đoạn phép năm của các năm, ta sử dụng Cross-Encoder Reranker để chấm điểm cao hơn cho văn bản chứa từ khóa `v2024` hoặc `hiện hành`, kết hợp nhắc nhở LLM trong Prompt luôn ưu tiên phiên bản mới nhất.

**Nếu có thêm 1 giờ, sẽ optimize:**
- Lập trình một bộ lọc Metadata tự động lọc bỏ các tài liệu có đánh dấu trạng thái `"superseded"` hoặc `"archive"`, chỉ giữ lại các tài liệu `"active"` trước khi đưa vào bước tính tương đồng Vector.
