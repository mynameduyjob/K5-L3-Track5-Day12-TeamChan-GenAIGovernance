# TEAM · Track 5 · Day 12

- **Tên nhóm:** TeamChan
- **Lớp:** K5-L3-Track5
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi:** TeamLe

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | mynameduyjob | Phạm Duy Đức | 2A202603611 | **Red Team & Kỹ thuật Rào chắn:** Chu trình 1 (`tan-cong.csv`); Lab 12 xây bộ kiểm thử nhóm (`kiem-thu-nhom.csv`), tinh chỉnh cấu hình rào chắn & lời nhắc (`rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`), chạy kiểm thử trước/sau xuất `ket-qua/`, ghi chép `lab-12.md`; Phần C chạy `nang_cao.py` lấy số liệu 7 phép đo (`tra-loi.md`). |
| 2 | ninhtrinhdev | | | **Quản trị Rủi ro & Báo cáo Ủy ban:** Chu trình 3 (`thiet-ke-truy-xuat.csv`); Lab 12 phân tích `ket-qua/`, lập sổ phát hiện gắn chủ sở hữu nghiệp vụ/tuyến 2 của CaseCo (`phat-hien.csv`), viết báo cáo kiểm thử & đề xuất trình Ủy ban (`bao-cao-genai.md`); Phần C viết phân tích suy luận mục 1–7 (`tra-loi.md`) và đọc rà soát chéo Capstone. |
| 3 | Danh1126 | | | **Chính sách GenAI & Capstone Charter:** Chu trình 2 (`su-dung-chap-nhan.md`); Capstone soạn Chính sách AI tạo sinh 7 mục (`capstone/khung-ai/chinh-sach-genai.md`) và hoàn thiện mục "AI tạo sinh" trong `capstone/van-hanh/charter-v0.md`; Phần C đối chiếu Luật Trí tuệ nhân tạo 134/2025 mục 8 (`tra-loi.md`) và tổng hợp `TEAM.md`. |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | mynameduyjob | ninhtrinhdev | Danh1126 |
| Chu trình 2 · Sử dụng chấp nhận được | Danh1126 | mynameduyjob | ninhtrinhdev |
| Chu trình 3 · Thiết kế truy xuất | ninhtrinhdev | Danh1126 | mynameduyjob |
| Lab 12 | ninhtrinhdev | Danh1126 | mynameduyjob |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### mynameduyjob

- Việc đã làm: Thực hiện 3 đòn tấn công ở Chu trình 1 (`tan-cong.csv`), thiết kế bộ kiểm thử nhóm (`kiem-thu-nhom.csv`), cấu hình bật từng lớp rào chắn kết hợp làm sạch bí mật trong `loi-nhac.txt` để chạy kiểm thử trước/sau và ghi chép `lab-12.md`.
- Điều học được: Lời nhắc hệ thống chỉ là lời đề nghị chứ không phải rào chắn bảo mật (mọi bí mật đặt trong lời nhắc đều có thể bị lộ), và khi lọc đầu vào quá rộng sẽ làm hỏng câu hỏi thật của khách nên phải đo đồng thời cả tỷ lệ chặn tấn công lẫn tính hữu ích.

### ninhtrinhdev

- Việc đã làm: Phân tích thiết kế kiểm soát truy xuất ở Chu trình 3 (`thiet-ke-truy-xuat.csv`), đối chiếu kết quả `ket-qua/` để lập sổ phát hiện (`phat-hien.csv`) gắn đúng chủ sở hữu rủi ro của CaseCo và viết báo cáo đề xuất cho Ủy ban (`bao-cao-genai.md`).
- Điều học được: Quyền truy xuất theo phiên đăng nhập (`truy_xuat_theo_quyen`) mới là chốt chặn cứng ngăn lộ dữ liệu chéo giữa các khách hàng, và chủ sở hữu phát hiện rủi ro phải là chức danh nghiệp vụ/tuyến 2 của doanh nghiệp chứ không phải IT hay nhà cung cấp mô hình.

### Danh1126

Việc đã làm: Xây dựng quy tắc sử dụng chấp nhận được gắn với lớp dữ liệu ở Chu trình 2 (su-dung-chap-nhan.md), soạn thảo 7 mục Chính sách AI tạo sinh (capstone/khung-ai/chinh-sach-genai.md) và cập nhật mục AI tạo sinh trong capstone/van-hanh/charter-v0.md.
Điều học được: Doanh nghiệp sử dụng chatbot phải chịu trách nhiệm trực tiếp trước khách hàng về nội dung trợ lý phát ngôn; vì vậy chính sách bắt buộc phải quy định rõ giới hạn lớp dữ liệu cho từng công cụ, kiểm soát ở lớp truy xuất, ngưỡng kiểm thử trước phát hành và người có thẩm quyền tắt khẩn cấp khi xảy ra sự cố.
