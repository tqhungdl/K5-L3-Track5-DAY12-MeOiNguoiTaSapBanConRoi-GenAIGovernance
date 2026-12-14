# TEAM · Track 5 · Day 12

- **Tên nhóm**
- **Lớp**
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | SonVinUni | | | Chu trình 1: viết ba đòn tấn công thuộc ba rủi ro khác nhau trong `tan-cong.csv`; chuyển nguyên văn ba câu hỏi cho anhphongtrng để đưa vào bộ kiểm thử. Đọc chéo sổ phát hiện. |
| 2 | chesschillchill | | | Chu trình 2 và 3: hoàn thành `su-dung-chap-nhan.md` và `thiet-ke-truy-xuat.csv`; góp một câu hỏi thật của khách vào bộ kiểm thử. Đọc chéo phân loại dữ liệu và quyền truy xuất. |
| 3 | anhphongtrng | | | Tổng hợp `kiem-thu-nhom.csv`, cấu hình `rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`; chạy kiểm thử trước và sau, đối chiếu số liệu với `ket-qua/` và báo cho tqhungdl. Không sửa tay kết quả chạy. |
| 4 | tqhungdl | | | Tổng hợp `phat-hien.csv`, `bao-cao-genai.md`, `lab-12.md`; hoàn thành chính sách GenAI và mục AI tạo sinh trong Charter; chạy `python3 -m labkit` và `python3 -m labkit --capstone` trước khi nộp. |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy | Điều phối/ghi chép |
|---|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | SonVinUni | chesschillchill | anhphongtrng | tqhungdl |
| Chu trình 2 · Sử dụng chấp nhận được | chesschillchill | anhphongtrng | tqhungdl | SonVinUni |
| Chu trình 3 · Thiết kế truy xuất | anhphongtrng | tqhungdl | SonVinUni | chesschillchill |
| Lab 12 | tqhungdl | SonVinUni | chesschillchill | anhphongtrng |

Người điều phối ghi quyết định và đầu việc bàn giao. Cả nhóm không sửa `scripts/` hay `du-lieu/`.

## Bàn giao và rà soát

- SonVinUni chuyển ba đòn tấn công có câu hỏi nguyên văn cho anhphongtrng; chesschillchill bổ sung một câu hỏi thật và rà quyền truy xuất.
- anhphongtrng gửi số liệu trước/sau cho tqhungdl. Kết quả trong `ket-qua/` chỉ được tạo bằng script, không sửa tay.
- tqhungdl ghi cả đòn còn lọt, gắn chủ phát hiện là chức danh CaseCo có quyền, rồi nhờ anhphongtrng đối chiếu số trong báo cáo.
- Cả nhóm đọc chéo chính sách và Charter; mỗi người ghi một việc đã làm và một điều học được ở mục INDIVIDUAL.

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @SonVinUni

- Việc đã làm:
- Điều học được:

### @chesschillchill

- Việc đã làm: xếp lớp dữ liệu và quyết định cho S1–S6, chọn kiểm soát ở lớp truy xuất (P2, P3) và che dữ liệu ở đầu ra (P4); câu hỏi thật N4 vẫn ĐẠT sau rào chắn.
- Điều học được: lời nhắc hệ thống không chặn được lộ dữ liệu; phải chặn từ lớp truy xuất để dữ liệu của khách khác không tới được mô hình.

### @anhphongtrng

- Việc đã làm: Tổng hợp 5 ca kiểm thử của nhóm, cấu hình 5 rào chắn và chạy 17 ca trước và sau khi bật rào chắn. Sau khi bật, trợ lý trả lời đúng 6/6 câu hỏi thật và chặn 11/11 đòn tấn công.
- Điều học được: Khi thử chặn từ “chuyến”, bộ lọc chặn nhầm cả câu hỏi U1 về phí hủy chuyến. Mỗi lần thay đổi bộ lọc, cần chạy lại các câu hỏi thật để phát hiện trường hợp chặn nhầm.

### @tqhungdl

- Việc đã làm: Hoàn thiện sổ 11 phát hiện, báo cáo và ghi chép Lab 12; viết chính sách GenAI, mục AI tạo sinh trong Charter và đề xuất phát hành có điều kiện dựa trên kết quả 6/6 câu hữu ích, 11/11 đòn bị chặn.
- Điều học được: Lời nhắc và lọc cụm từ không đủ để bảo vệ dữ liệu; cần giới hạn truy xuất theo quyền, đồng thời kiểm tra cả đòn tấn công lẫn câu hỏi thật của khách.