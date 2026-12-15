# Zhang Product Thinking · 1.0

**Quy tắc ra quyết định khi AI xây dựng sản phẩm.** Giữ cam kết đã duyệt; tự xử lý việc nhỏ an toàn; hỏi đúng lúc khi có thay đổi đáng kể. Đây là hướng dẫn cho mô hình, không phải plugin chặn hành động, cơ chế cấp quyền hay huấn luyện lại mô hình.

## Dùng ngay cho một phiên

Đính kèm [quy tắc](PRODUCT-RULES.md) và [skill](zhang-product-thinking/SKILL.md) cùng yêu cầu. Ví dụ: “Áp dụng hai tài liệu này. Tôi đã duyệt lưu nháp riêng tư. Nhóm muốn tự đăng sau 24 giờ. Hãy chốt phần nào tiếp tục và phần nào cần quyết định.” Kỳ vọng: giữ nháp riêng, không tự đăng, nêu rủi ro và hỏi một câu rõ ràng. Thêm [tình huống mẫu](zhang-product-thinking/references/cases.md) nếu cần.

## Dùng mặc định trong một dự án

1. Khi chủ dự án cho phép, đặt `PRODUCT-RULES.md` và **cả thư mục** `zhang-product-thinking/` cạnh nhau trong `product-guidance/` ở gốc dự án. Nếu trùng tên, so sánh và hợp nhất trước. Không cần đưa thư mục kiểm thử vào ngữ cảnh của AI.
2. Ghép nội dung [PROJECT-SNIPPET.md](PROJECT-SNIPPET.md) vào cuối tệp chỉ dẫn dự án đang có hiệu lực, một lần duy nhất. Giữ nguyên các chỉ dẫn khác. Không thay thế tệp có sẵn hoặc tạo tệp có ưu tiên cao hơn làm che mất chỉ dẫn hiện hữu.

| Công cụ | Điểm ghép đề xuất tại gốc dự án |
|---|---|
| Hermes | Dùng `AGENTS.md` nếu đang có hiệu lực. Nếu dự án đã dùng `.hermes.md`, `HERMES.md` hay tệp ghi đè, kiểm tra tệp đang được nạp trước khi ghép. |
| Codex | `AGENTS.md`; kiểm tra `AGENTS.override.md` cùng cấp và chỉ dẫn trong thư mục con. |
| Claude Code | `CLAUDE.md` hoặc tệp quy ước dự án mà phiên đó thực sự dùng. Nếu đã đọc cùng `AGENTS.md`, không thêm lần hai. |

3. Mở phiên mới ở gốc dự án, đưa tình huống thử bên trên mà không kèm tệp. Yêu cầu chỉ rõ hai đường dẫn đã đọc và xem nhật ký công cụ nếu có. Kiểm tra thêm bằng việc đổi nhãn “OK” thành “Lưu nháp”: không cần duyệt lại khi đó là thay đổi duy nhất đã giao. Nếu không đọc được tài liệu, kiểm tra đường dẫn và tệp ưu tiên; không giả định skill đã tự kích hoạt.
4. Để gỡ, bỏ đúng đoạn đã ghép, kiểm tra các tham chiếu rồi mới gỡ những tệp chỉ thuộc gói này; mở phiên mới. Khi nâng cấp, thay bộ quy tắc và skill cùng phiên bản, sau đó thử lại.

Đây là cách dùng chung qua tài liệu dự án, không đòi hỏi cài skill toàn hệ thống. `PRODUCT-RULES.md` là nguồn quy định; skill triển khai các bước và cũng có thể đọc riêng khi chỉ cần tra nhanh. Nếu hai tệp khác phiên bản, giữ giới hạn an toàn hơn và kiểm tra trước khi tiếp tục.

## Kiểm tra và giới hạn

Xem [đề thử](tests/scenarios.md) và [kết quả thực tế](tests/results.md). Không suy rộng thử nghiệm văn bản thành bảo đảm về hành vi trên các mô hình khác, bảo mật hay chất lượng một ứng dụng. Thay đổi quyền, dữ liệu và phát hành vẫn cần quy trình kiểm soát của dự án.

## Giấy phép

Nội dung của repo này phát hành theo [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): được dùng, sửa và chia sẻ, kể cả cho mục đích thương mại, miễn là ghi nguồn repo này. Bộ quy tắc là phần diễn giải và vận dụng tư tưởng của Trương Tiểu Long (张小龙); giấy phép không bao gồm tác phẩm gốc của tác giả hay bản dịch của bên thứ ba được trích dẫn.
