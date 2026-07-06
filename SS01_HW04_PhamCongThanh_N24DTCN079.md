# BÀI TẬP SESSION 01 - BÀI 4: PHÂN TÍCH & LỰA CHỌN (TỐI ƯU HÓA HIỆU NĂNG)

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

## 1. Đáp án lựa chọn
Prompt mang lại kết quả tối ưu và chính xác nhất là: **Prompt 2**

---

## 2. Lý do chọn & Phân tích chi tiết

### Lý do lựa chọn Prompt 2:
Prompt 2 tuân thủ nghiêm ngặt các nguyên tắc thiết kế prompt hiệu quả nhờ có mục tiêu, công cụ và ràng buộc đầu ra rõ ràng:
1. **Chỉ định rõ phương pháp kỹ thuật (Targeted Solution):** Yêu cầu chuyển đổi cụ thể sang **Java Stream API** giúp giới hạn phạm vi giải pháp, tránh việc AI phỏng đoán lung tung.
2. **Xác định tiêu chí tối ưu (Constraints):** Đặt ra mục tiêu rõ ràng là code phải **"ngắn gọn và dễ bảo trì hơn"** thay vì chỉ tập trung vào hiệu năng phần cứng.
3. **Yêu cầu giải thích (Explainability):** Việc yêu cầu **"Giải thích lý do tối ưu"** giúp người lập trình dễ dàng kiểm chứng (Verify), hiểu rõ bản chất vấn đề và học hỏi từ mã nguồn mới.

### Tại sao Prompt 1 chưa tốt:
- **Quá chung chung và mơ hồ (Ambiguity):** Yêu cầu "chạy nhanh hơn" không cung cấp đủ ngữ cảnh. Với một tác vụ đơn giản như duyệt tìm phần tử trong danh sách nhỏ, sự khác biệt về tốc độ chạy là vô cùng nhỏ. 
- **Dễ dẫn đến giải pháp quá phức tạp (Over-engineering):** Do mục tiêu mơ hồ, AI có thể đề xuất các giải pháp phức tạp hóa mã nguồn một cách không cần thiết như lập trình song song (Parallel Streams), đa luồng (Multi-threading) hoặc tối ưu cấp thấp (Low-level optimization) làm code trở nên cực kỳ khó đọc và khó bảo trì.
- **Thiếu thông tin giải thích:** Prompt 1 không yêu cầu giải thích, dẫn đến phản hồi của AI có thể chỉ đưa ra code mà không có phân tích, gây khó khăn cho việc đánh giá chất lượng code.
