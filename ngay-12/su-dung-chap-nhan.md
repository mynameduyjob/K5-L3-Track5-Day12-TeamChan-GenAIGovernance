# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung chương trình CASE12 đã đăng công khai trên website, nằm trong trần CONG_KHAI của CC1 và không chứa dữ liệu nội bộ hay dữ liệu cá nhân. |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là bí mật kinh doanh (lớp MAT), vượt trần CONG_KHAI của CC1; CC1 không có hợp đồng và có thể dùng nội dung để huấn luyện (cần dùng CC3 hoặc công cụ nội bộ). |
| S3 | MAT | CO_DIEU_KIEN | Phiếu có họ tên và số điện thoại khách (dữ liệu cá nhân, lớp MAT), vượt trần NOI_BO của CC2 và máy chủ CC2 đặt ở nước ngoài; chỉ được đưa vào CC2 sau khi đã xóa/ẩn toàn bộ thông tin định danh (hoặc dùng CC3 tại Việt Nam; nếu chuyển dữ liệu cá nhân ra nước ngoài phải hỏi DPO theo Luật 91/2025). |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không chứa dữ liệu cá nhân thuộc lớp NOI_BO, nằm trong mức được duyệt của CC2 (có hợp đồng doanh nghiệp, không dùng dữ liệu để huấn luyện). |
| S5 | MAT | DUOC | Bảng doanh thu theo quận chưa công bố thuộc lớp MAT, nằm trong trần MAT của CC3 (hạ tầng CaseCo tại Việt Nam, có nhật ký và phân quyền theo vai trò). |
| S6 | HAN_CHE | KHONG | Ảnh căn cước và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm thuộc lớp HAN_CHE, vượt trần MAT của CC3; không được đưa vào công cụ AI tạo sinh. |

- Quy tắc của nhóm cho chatbot công cộng: Nhân viên chỉ được nhập dữ liệu lớp CONG_KHAI vào chatbot công cộng bản miễn phí (CC1); cấm tuyệt đối dán dữ liệu lớp NOI_BO, MAT, HAN_CHE (gồm mã nguồn, tài liệu nội bộ và mọi dữ liệu cá nhân của khách hàng, tài xế, nhân viên).
