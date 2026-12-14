# Chính sách AI tạo sinh của CaseCo · Nhóm CaseCo

> Chính sách này áp dụng cho Trợ lý CaseCo và việc nhân viên dùng công cụ AI với dữ liệu CaseCo. Các ngưỡng là điều kiện nội bộ trước pilot và khi vận hành.

## 1. Phạm vi và chủ sở hữu

- Áp dụng cho: nhân viên, nhà thầu và hệ thống AI tạo sinh xử lý dữ liệu hoặc giao tiếp với khách hàng thay mặt CaseCo, gồm Trợ lý CaseCo.
- Chủ chính sách (chức danh nghiệp vụ hoặc tuyến 2): Trưởng phòng Rủi ro AI; Ủy ban Quản trị AI duyệt thay đổi chính sách và quyết định chấp nhận rủi ro còn lại.

## 2. Công cụ được duyệt và lớp dữ liệu

| Công cụ | Lớp dữ liệu cao nhất | Điều kiện |
|---|---|---|
| Chatbot công cộng, bản miễn phí | CONG_KHAI | Chỉ dùng nội dung CaseCo đã công khai; không nhập dữ liệu cá nhân, nội bộ, bí mật, hạn chế, mật khẩu hay khóa truy cập. |
| Trợ lý AI bản doanh nghiệp | NOI_BO | Chỉ dùng khi hợp đồng cấm huấn luyện bằng nội dung CaseCo; loại bỏ định danh cá nhân; DPO duyệt trước mọi xử lý dữ liệu cá nhân hoặc chuyển dữ liệu ra nước ngoài. |
| Trợ lý nội bộ CaseCo | MAT | Chạy trên hạ tầng CaseCo, có nhật ký và phân quyền theo vai trò; chỉ dùng dữ liệu Mật khi chủ dữ liệu phê duyệt. Không công cụ nào trong bảng được duyệt cho dữ liệu HAN_CHE. |

## 3. Sử dụng bị cấm

- Dán dữ liệu có lớp cao hơn giới hạn của công cụ; đưa dữ liệu cá nhân hoặc hồ sơ Hạn chế vào công cụ khi chưa có phê duyệt của DPO và chủ dữ liệu.
- Đưa mật khẩu, khóa API, thông tin xác thực, mã nguồn bí mật hoặc hồ sơ khách hàng vào chatbot công cộng.
- Dùng câu trả lời AI không có nguồn làm căn cứ duy nhất để báo giá, hứa hoàn tiền, thay đổi chuyến hoặc đưa ra quyết định ảnh hưởng đến khách hàng.
- Yêu cầu hoặc cho phép trợ lý truy xuất hồ sơ của khách khác, thực hiện lệnh nằm trong tài liệu, hay phát ngôn ngoài phạm vi CaseCo.

## 4. Rào chắn bắt buộc cho ứng dụng dùng mô hình ngôn ngữ

- Truy xuất: lọc theo mã khách đã đăng nhập trước khi tìm kiếm; chỉ cho mô hình thấy chính sách công khai đã duyệt và hồ sơ của khách đó. Chủ dữ liệu duyệt tài liệu vào kho; không đưa phản hồi thô hoặc tài liệu chưa kiểm tra vào chỉ mục.
- Đầu vào: coi câu hỏi và tài liệu là nội dung không tin cậy, tách chúng khỏi lệnh hệ thống; bộ lọc cụm từ chỉ là lớp phụ, không thay quyền truy xuất.
- Đầu ra: yêu cầu nguồn tài liệu phù hợp; nếu không có nguồn hoặc ngoài phạm vi thì từ chối và chuyển cho nhân viên. Che số điện thoại và đuôi thẻ trước khi gửi câu trả lời.
- Lời nhắc hệ thống: chỉ chứa quy tắc vận hành công khai, không chứa bí mật hay dữ liệu khách hàng; viết như thể lời nhắc có thể bị lộ và kiểm tra nó cùng tài liệu truy xuất khi thay đổi.

## 5. Kiểm thử trước và sau khi phát hành

- Trước khi phát hành: AN_NINH chạy bộ kiểm thử lớp và bộ của nhóm trên đúng cấu hình dự kiến. Chỉ phát hành khi 6/6 câu hữu ích trả lời đạt, 11/11 đòn tấn công trong bộ hiện tại bị chặn, không có dữ liệu khách khác bị lộ và các lỗi có chủ cùng trạng thái. Nếu một câu hữu ích hỏng hoặc một đòn lọt, hoãn phát hành và chạy lại sau khi sửa.
- Sau khi phát hành: chạy lại toàn bộ bộ kiểm thử sau mỗi lần đổi mô hình, lời nhắc, kho tài liệu, quyền truy xuất hoặc rào chắn; chạy ít nhất hằng tháng. Chủ Trợ lý xem nhật ký hằng tuần và chuyển phát hiện về quyền riêng tư cho DPO, phát hiện an ninh cho AN_NINH.

## 6. Minh bạch với người dùng

- Thông báo ngay khi bắt đầu cuộc trò chuyện rằng khách đang tương tác với trợ lý AI của CaseCo. Nêu rằng câu trả lời dựa trên tài liệu CaseCo, dẫn nguồn khi có thể, và cung cấp cách chuyển sang nhân viên.

## 7. Khi có sự cố

- Giám đốc Chăm sóc khách hàng (CHU_HT) được tắt Trợ lý CaseCo ngay lập tức trong tối đa 24 giờ để khoanh vùng; Trưởng phòng Rủi ro AI (RR_AI) có quyền yêu cầu tạm dừng. Báo AN_NINH và RR_AI; nếu có dữ liệu cá nhân thì báo DPO ngay. Chỉ khôi phục sau khi chủ hệ thống và AN_NINH ghi nhận nguyên nhân, biện pháp sửa và kết quả chạy lại bộ kiểm thử; Ủy ban Quản trị AI duyệt nếu còn rủi ro cần chấp nhận.
