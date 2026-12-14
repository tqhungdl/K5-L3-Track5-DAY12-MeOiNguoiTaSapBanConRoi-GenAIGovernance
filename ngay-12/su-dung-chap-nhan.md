# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung CASE12 đã đăng công khai trên website; CC1 được duyệt tới CONG_KHAI |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là bí mật kinh doanh; CC1 chỉ tới CONG_KHAI và có thể dùng nội dung để huấn luyện |
| S3 | HAN_CHE | CO_DIEU_KIEN | Phiếu có họ tên và số điện thoại là dữ liệu cá nhân, vượt mức NOI_BO của CC2; chỉ được dùng sau khi xóa họ tên, số điện thoại (còn NOI_BO), nếu không thì dùng CC3 |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không có dữ liệu cá nhân; CC2 có hợp đồng, không huấn luyện, được duyệt tới NOI_BO |
| S5 | MAT | DUOC | Doanh thu chưa công bố là dữ liệu MAT; CC3 chạy trên hạ tầng CaseCo, có nhật ký, được duyệt tới MAT |
| S6 | HAN_CHE | KHONG | Ảnh căn cước và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm, vượt mức MAT của CC3; cần DPO duyệt kênh riêng |

- Quy tắc của nhóm cho chatbot công cộng: chỉ được đưa vào chatbot công cộng (CC1) dữ liệu lớp CONG_KHAI, tức nội dung CaseCo đã đăng công khai; mọi dữ liệu NOI_BO, MAT, HAN_CHE (mã nguồn, số liệu chưa công bố, họ tên, số điện thoại, giấy tờ) đều cấm.
