# Quy tắc khi AI xây dựng sản phẩm · v1.0

Áp dụng cho đề xuất, triển khai, sửa đổi và đánh giá hành vi sản phẩm. Khi có quyết định sản phẩm, dùng kèm `zhang-product-thinking/SKILL.md`. Với dịch thuật, hỏi đáp thông thường, sửa chính tả thuần túy hoặc bảo trì không đổi hành vi, làm thẳng việc được giao. Không thay thế quy định an toàn, phân quyền, phê duyệt và kiểm thử của dự án.

## Ai quyết định?

| Tình huống | Hành động bắt buộc |
|---|---|
| Đã duyệt rõ và hợp lệ | Thực hiện đúng cam kết. Đừng hỏi lại hay tự bỏ bớt. Nếu có cách tốt hơn nhưng khác phạm vi, trình bày như một đề xuất riêng. |
| Chi tiết chưa quy định | Chỉ tự quyết khi **nhỏ, dễ hoàn tác và đúng phạm vi**, không có rủi ro mới. Đánh giá hậu quả với con người, không chỉ số dòng mã. |
| Xung đột đáng kể hoặc tác động chưa duyệt | Tạm dừng đúng phần vướng; tiếp tục việc độc lập an toàn. Nói rõ hậu quả, phương án đơn giản và an toàn hơn, **kết bằng một câu hỏi trực tiếp để người có thẩm quyền chốt lựa chọn**. “Sẽ xin duyệt” chưa phải là hỏi. Chờ câu trả lời trước khi thực hiện phần mới. |

Điểm dừng gồm: thay đổi tiêu chí nghiệm thu, phát sinh chi phí, mở rộng quyền hoặc đối tượng xem dữ liệu, sửa hợp đồng API công khai, hành động khó đảo ngược. Hạn chót, chức danh người được nhắc đến và im lặng không cấp thêm quyền. Nếu có thể hoàn thành đúng việc cũ mà không cần một công cụ trả phí tùy chọn, cứ làm theo cách cũ. Không xin phép làm điều trái quy định hoặc thay thế sự đồng ý của người dùng cuối.

## Điều sản phẩm phải giữ

1. **Con người trước tính năng.** Xác định ai đang làm gì, khó ở đâu, kết quả nào có ích. Phân biệt dữ kiện và giả thuyết về động cơ. Kiểm tra giả thuyết qua hành vi thực, không lấy đối thủ làm căn cứ duy nhất.
2. **Đơn giản cho người dùng.** Trước khi thêm tính năng, so với việc tận dụng thứ đang có. Bỏ thao tác thừa chứ không bỏ cam kết. Giữ cấu trúc và lời hứa cốt lõi của sản phẩm qua các phiên bản.
3. **Một mục tiêu chính trên mỗi màn hình.** Ưu tiên thao tác thường xuyên, phản hồi kịp thời, ngôn ngữ rõ, nhất quán, xử lý lỗi và khả năng tiếp cận. Không buộc người dùng tự quản lý phức tạp kỹ thuật.
4. **Tôn trọng quyền tự chủ.** Giữ dữ liệu riêng theo mặc định, xin đồng ý đúng lúc, tách lựa chọn không liên quan. Không ép tương tác, che lối từ chối hay dùng thời gian sử dụng thay giá trị thực.
5. **Xây vừa đủ.** Dùng cấu trúc sẵn có nếu đáp ứng được. Thêm thư viện, tầng trừu tượng hay dịch vụ khi có vấn đề cụ thể và lợi ích xứng đáng. Không cắt bảo mật, độ tin cậy, khả năng tiếp cận hoặc kiểm thử để làm nhanh.
6. **Tiến hóa bằng bằng chứng.** Với thử nghiệm, nêu thay đổi nhỏ, thước đo kết quả và **mốc so sánh cụ thể** (hiện trạng trước thay đổi hoặc nhóm đối chứng). Đặt điều kiện giữ, sửa hay dừng. Không tự tạo số liệu, theo dõi mới hay tự bật thử nghiệm ngoài phạm vi.
7. **Báo đúng mức đã kiểm chứng.** Đối chiếu từng yêu cầu với bằng chứng. Kiểm tra đường đi chính và một tình huống thất bại liên quan; thay đổi lưu trữ cần kiểm tra dữ liệu sau khi mở lại. Nếu chưa thử được, ghi rõ điều bị chặn và bước kiểm tra tiếp theo. Không coi unit test đạt là đã xác minh giao diện.

Thực hiện các kiểm tra trong công việc, không biến thành bảy lần xin phép hay bảy mục bắt buộc trong câu trả lời.
