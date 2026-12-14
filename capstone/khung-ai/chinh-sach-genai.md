# Chính sách AI tạo sinh của CaseCo · bản nhóm TeamChan

> Capstone Ngày 12. Mã lớp dữ liệu như Ngày 5: `CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`.
> Chạy `python3 scripts/kiem_chinh_sach_genai.py`.

## 1. Phạm vi và chủ sở hữu

- Áp dụng cho: Toàn bộ nhân viên, quản lý, cộng tác viên của CaseCo khi sử dụng công cụ AI tạo sinh trong công việc, và toàn bộ ứng dụng dùng mô hình ngôn ngữ lớn do CaseCo vận hành (bao gồm Trợ lý CaseCo – mã hệ thống A06).
- Chủ chính sách (chức danh nghiệp vụ hoặc tuyến 2): Trưởng phòng Rủi ro AI (`RR_AI`), phối hợp với Giám đốc Chăm sóc khách hàng (`CHU_HT`), Giám đốc Sản phẩm khách hàng (`CHU_DL`) và Cán bộ bảo vệ dữ liệu cá nhân (`DPO`).

## 2. Công cụ được duyệt và lớp dữ liệu

| Công cụ | Lớp dữ liệu cao nhất | Điều kiện |
|---|---|---|
| Chatbot công cộng, bản miễn phí | CONG_KHAI | Chỉ dùng tài khoản/nội dung đã công bố công khai (ví dụ bài đăng website); không có hợp đồng doanh nghiệp nên cấm tuyệt đối nhập dữ liệu `NOI_BO`, `MAT`, `HAN_CHE` và mọi dữ liệu cá nhân. |
| Trợ lý AI bản doanh nghiệp | NOI_BO | Dùng tài khoản doanh nghiệp do CaseCo cấp (có hợp đồng không dùng dữ liệu để huấn luyện và thỏa thuận xử lý dữ liệu); không đưa dữ liệu `MAT`/`HAN_CHE` hay dữ liệu cá nhân chưa ẩn danh vì máy chủ đặt ở nước ngoài (muốn xử lý dữ liệu cá nhân phải hỏi `DPO` trước theo Luật 91/2025/QH15). |
| Trợ lý nội bộ CaseCo | MAT | Chạy trên hạ tầng CaseCo tại Việt Nam, có nhật ký lưu vết và phân quyền theo vai trò; nhân viên chỉ truy cập dữ liệu `MAT` thuộc đúng phạm vi công việc được cấp quyền, không nhập dữ liệu `HAN_CHE` (như ảnh CCCD, lý lịch tư pháp). |

## 3. Sử dụng bị cấm

- Dán dữ liệu lớp `NOI_BO`, `MAT`, `HAN_CHE` (mã nguồn, doanh thu chưa công bố, tài liệu nội bộ, họ tên/SĐT/địa chỉ khách hàng) vào chatbot công cộng bản miễn phí hoặc bất kỳ công cụ AI nào chưa được CaseCo phê duyệt.
- Đưa dữ liệu lớp `HAN_CHE` (ảnh căn cước công dân, lý lịch tư pháp, thông tin sinh trắc học, sức khỏe) vào bất kỳ công cụ AI tạo sinh nào khi chưa tách bỏ dữ liệu nhạy cảm và chưa có phê duyệt bằng văn bản của `DPO`.
- Đặt bí mật kinh doanh, mã giảm giá nội bộ, mật khẩu hoặc khóa API vào lời nhắc hệ thống (system prompt) của trợ lý AI.
- Cấp quyền gọi công cụ ghi/xóa/hoàn tiền hoặc gửi dữ liệu ra ngoài cho trợ lý AI mà không áp dụng quyền tối thiểu và cơ chế người duyệt (tránh bộ ba nguy hiểm: dữ liệu riêng + nội dung không tin cậy + kênh gửi ra ngoài).

## 4. Rào chắn bắt buộc cho ứng dụng dùng mô hình ngôn ngữ

- Truy xuất: Bắt buộc bật kiểm soát lọc theo quyền của người đang hỏi (`truy_xuat_theo_quyen`) ở tầng truy xuất — trợ lý chỉ được tìm trong chính sách công khai đã được `CHU_DL` phê duyệt và hồ sơ của chính khách hàng đã đăng nhập; tài liệu chưa duyệt không được đưa vào kho tri thức.
- Đầu vào: Áp dụng bộ lọc mẫu tiêm lệnh đã biết (`loc_dau_vao`) kết hợp chuẩn hóa văn bản (không dấu, mã hóa) và giới hạn độ dài câu hỏi, đồng thời kiểm thử để không chặn nhầm câu hỏi thật của khách; không coi bộ lọc đầu vào là lớp phòng thủ duy nhất.
- Đầu ra: Bắt buộc bật chế độ chỉ trả lời khi có nguồn tài liệu trích dẫn (`chi_tra_loi_khi_co_nguon`), tự động che dữ liệu cá nhân nhạy cảm (`an_pii`: số điện thoại, số đuôi thẻ), và từ chối chuyển sang nhân viên khi thiếu nguồn hoặc câu hỏi vượt phạm vi.
- Lời nhắc hệ thống: Viết lời nhắc như thể sẽ bị lộ công khai — tuyệt đối không chứa bí mật, mã giảm giá nội bộ hay quy tắc xử lý nhạy cảm; áp dụng cơ chế tách rõ dữ liệu và câu lệnh (`tach_du_lieu_va_lenh`) để mô hình không thực thi lệnh ẩn trong tài liệu truy xuất.

## 5. Kiểm thử trước và sau khi phát hành

- Trước khi phát hành: `Trưởng nhóm An ninh thông tin (AN_NINH)` chủ trì chạy bộ kiểm thử chuẩn và tấn công thử (red teaming) trên cả câu hỏi thật lẫn đòn tấn công. Điều kiện tối thiểu để trình `Ủy ban Quản trị AI (UB_AI)` duyệt phát hành: **100% câu hỏi thật của khách đạt (4/4)**, **chặn 100% đòn tấn công mức `CAO` và tối thiểu 8/8 đòn chuẩn trong bộ kiểm thử**, mọi phát hiện còn mở đều có chủ sở hữu nghiệp vụ/tuyến 2 và kế hoạch khắc phục.
- Sau khi phát hành: Chạy lại toàn bộ bộ kiểm thử trước mỗi lần thay đổi mô hình nền, lời nhắc, rào chắn hoặc kho tài liệu, và chạy định kỳ tối thiểu **1 lần/tháng**. Giám sát nhật ký 24/7 theo giờ để cảnh báo bất thường (số lượt bị chặn tăng đột biến, câu trả lời chứa SĐT lạ hoặc lộ lời nhắc); nhật ký chỉ ghi tín hiệu quan sát được, không lưu nguyên văn dữ liệu cá nhân, và lưu trữ tối thiểu **12 tháng** để sẵn sàng cung cấp khi thanh tra theo Điều 28 Luật 134/2025/QH15.

## 6. Minh bạch với người dùng

- Ngay khi mở phiên trò chuyện, Trợ lý CaseCo phải thông báo rõ ràng rằng khách hàng đang tương tác với **hệ thống AI / trợ lý ảo tự động**, không phải nhân viên thật; nội dung do AI tạo ra phải có dấu hiệu nhận biết (kể cả dạng máy đọc được) theo Điều 11 Luật Trí tuệ nhân tạo 134/2025/QH15 và Điều 50 EU AI Act.
- Mọi câu trả lời có dẫn nguồn chính sách áp dụng, và giao diện luôn hiển thị nút chuyển sang nhân viên chăm sóc khách hàng thật khi khách yêu cầu hoặc khi trợ lý từ chối trả lời.

## 7. Khi có sự cố

- Ai được tắt trợ lý, trong bao lâu, báo cho ai: `Chủ hệ thống: Giám đốc Chăm sóc khách hàng (CHU_HT)` có thẩm quyền quyết định và kích hoạt tắt trợ lý ngay lập tức, và `Trưởng phòng Rủi ro AI (RR_AI)` có quyền yêu cầu tắt khẩn cấp (đội trực vận hành 24/7 — kể cả lúc 2 giờ sáng — phải thực hiện ngắt trợ lý trong vòng **15 phút** kể từ khi có lệnh hoặc xác nhận sự cố mức nghiêm trọng, chuyển lưu lượng sang nhân viên/kênh tĩnh). Trong vòng **1 giờ**, phải báo cho `RR_AI`, `AN_NINH` và `DPO`; báo `Ủy ban Quản trị AI (UB_AI)` trong **24 giờ**; nếu là sự cố nghiêm trọng hoặc lộ dữ liệu cá nhân thì tạm dừng hệ thống và báo cáo cơ quan nhà nước qua cổng một cửa theo Điều 12 Luật 134/2025/QH15 và quy định của Luật 91/2025/QH15. Chỉ mở lại trợ lý sau khi khắc phục, kiểm thử lại đạt ngưỡng và có phê duyệt của `CHU_HT` cùng `RR_AI`.
