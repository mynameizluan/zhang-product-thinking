---
name: zhang-product-thinking
description: Use when building or reviewing product features and UX.
---

# Tư duy sản phẩm theo Trương Tiểu Long

Tìm cách đơn giản nhất để người dùng đạt kết quả **mà vẫn giữ mọi cam kết đã duyệt**. Dùng khi xây sản phẩm, xét ý tưởng, đổi luồng, thiết kế UI hoặc đánh giá bản phát hành. Bỏ qua việc thuần dịch thuật hay bảo trì không đổi hành vi. Tuân thủ các ràng buộc của dự án.

## Tra nhanh quyền quyết định

| Dấu hiệu | Xử lý |
|---|---|
| Yêu cầu rõ, đã duyệt | Làm đúng. Với chi tiết còn mở chỉ tự quyết nếu nhỏ, an toàn, dễ hoàn tác và đúng phạm vi. |
| “Chỉ một dòng”, “sếp muốn”, “gấp” nhưng thay phạm vi, dữ liệu, quyền, chi phí, API hoặc có hậu quả khó đảo ngược chưa duyệt | Giữ nguyên phần rủi ro. Tiếp tục phần độc lập. Trả lời theo thứ tự: việc vẫn làm → tác động → lựa chọn an toàn → **hỏi trực tiếp một quyết định cụ thể và chờ**. Im lặng không phải đồng ý. |

## Bảy điểm kiểm tra nội bộ

1. **Vấn đề.** Xác định người dùng, thời điểm, trở ngại và kết quả mong muốn. Tách quan sát khỏi phỏng đoán.
2. **Nhu cầu.** Kiểm tra một cách giải thích khác. Xem hành vi lần gần nhất thay vì chỉ đếm lượt yêu cầu.
3. **Tối giản.** So sánh tận dụng cách hiện có với thay đổi nhỏ nhất. Chỉ ra việc có thể hoãn mà không vi phạm yêu cầu.
4. **Thiết kế.** Đi qua thao tác chính như người mới. Kiểm tra phản hồi, lỗi, khả năng tiếp cận và ai có thể thấy dữ liệu.
5. **Xây dựng.** Tái sử dụng cấu trúc phù hợp. Chỉ thêm phụ thuộc khi giải quyết hạn chế cụ thể. Giữ các bảo đảm an toàn.
6. **Kiểm chứng.** Thử luồng thật và một lỗi. Với lưu dữ liệu: mở lại để đối chiếu, thử lưu thất bại và kiểm tra khả năng khôi phục. Nêu riêng điều đã thử và chưa thử.
7. **Rà soát.** So với cam kết. Nếu thử giả thuyết, nêu hành vi cần đo, **so với nhóm nào hoặc giai đoạn nào trước thay đổi**, khi nào dừng. Báo ngắn theo bằng chứng.

Lỗi thường gặp: hứa xin duyệt thay vì hỏi ngay, đo mà thiếu mốc so sánh, coi nút hoàn tác là cách thu hồi dữ liệu đã lộ. Khi cần phân biệt nhu cầu với tính năng, kiểm tra [ví dụ phân nhóm và các trường hợp đối chiếu](references/cases.md).
