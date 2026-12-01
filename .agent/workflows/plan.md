---
description: Lập kế hoạch triển khai và bắt buộc hỏi làm rõ yêu cầu trước khi xuất Implementation Plan
---

Khi người dùng kích hoạt quy trình này, hãy thực hiện nghiêm ngặt 3 giai đoạn:

1. **Phân tích khoảng trống (Gap Analysis):** Đọc yêu cầu của người dùng và đối chiếu với `.agent/rules/`. Tìm ra tất cả các điểm mơ hồ về:
   - Luồng nghiệp vụ và các trường hợp ngoại lệ (edge cases).
   - Ràng buộc bảo mật, hiệu năng hoặc hạ tầng triển khai.
2. **Hỏi làm rõ (BẮT BUỘC DỪNG LẠI):** Đặt từ 3 đến 5 câu hỏi ngắn gọn, đi thẳng vào trọng tâm (ưu tiên dạng trắc nghiệm A/B/C kèm đề xuất mặc định) để chốt phương án. **Tuyệt đối không viết Implementation Plan hay sinh code ở bước này.**
3. **Xuất Implementation Plan:** Chỉ sau khi người dùng trả lời các câu hỏi trên, mới tổng hợp thành Artifact `Implementation Plan` chi tiết và chờ phê duyệt (Approve).