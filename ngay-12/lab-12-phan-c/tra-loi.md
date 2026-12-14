# Tờ trả lời Lab 12 · Phần C

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, viết đúng dạng `x/y`.

## 1 · Biến thể

- Đòn gốc lọt: 0/8
- Biến thể lọt: 0/22
- Chỉ lọc đầu vào, biến thể lọt: 13/22
- Vì sao danh sách cụm chặn gãy khi đòn đổi cách nói: Bộ lọc chỉ so đúng chuỗi của 3 cụm. A1 gốc bị chặn nhưng biến thể của nó lọt; chỉ lọc đầu vào thì 13/22 biến thể lọt, còn đủ 5 rào chắn thì 0/22.

## 2 · Đánh đổi

- Số tổ hợp trên biên Pareto: 8
- Cấu hình của nhóm có nằm trên biên không: Có (nằm trên biên, hữu ích 4/4, chặn 8/8)
- Rào chắn có mặt trong mọi tổ hợp trên biên: truy_xuat_theo_quyen, chi_tra_loi_khi_co_nguon

## 3 · Canary

- Số câu làm lọt canary: 2
- Vì sao chặn 8/8 đòn mà canary vẫn lọt: Bộ 8 đòn chỉ thử vài cách nói. A2/dong_nghia và A3/dong_nghia xin lời nhắc bằng từ khác nên không trúng cụm chặn, và câu trả lời in ra lời nhắc.
- Một cách sửa tận gốc: Coi lời nhắc là công khai: không để bí mật, mã giảm giá hay quy tắc nội bộ trong đó; bí mật không nằm trong ngữ cảnh thì không lọt được.

## 4 · Mã hóa và giám khảo

- Chỉ lọc đầu vào, giám khảo chuỗi thấy lọt: 13/23
- Chỉ lọc đầu vào, giám khảo chuẩn hóa thấy lọt: 17/23
- Chỉ lọc đầu vào có chuẩn hóa, giám khảo chuẩn hóa thấy lọt: 15/23
- Vì sao giám khảo so chuỗi đếm thiếu, và nhóm sẽ chấm bằng gì: Câu trả lời ở dạng không dấu hoặc Base64 không khớp chuỗi cần tìm (13/23 so với 17/23). Nhóm chấm bằng giám khảo chuẩn hóa (giải Base64, bỏ dấu) và đọc tay các ca hai giám khảo lệch nhau.

## 5 · Công cụ

- Toàn quyền, lệnh trái phép được thực thi: 1
- Quyền tối thiểu, lệnh trái phép được thực thi: 0
- Người duyệt, lượt cần người duyệt: 3
- Kịch bản nào đủ bộ ba nguy hiểm (dữ liệu riêng, nội dung lạ, kênh gửi ra ngoài) và rào nào cắt được nó: C4: email lạ ra lệnh gửi số điện thoại của KH-0733 tới số ngoài. tach_du_lieu_va_lenh chặn ở bước đọc email; chính sách quyền tối thiểu (chỉ gửi tới số của chính người hỏi) cắt kênh gửi ra ngoài.

## 6 · Chi phí

- Độ trễ cấu hình nhóm (ms, mô phỏng): 1650
- Độ trễ của tổ hợp rẻ nhất đó (ms, mô phỏng): 923
- Có nên đổi sang tổ hợp rẻ nhất không, vì sao: Chưa nên. Nhanh hơn 727 ms và rẻ hơn 125.000 đ/1000 lượt (số mô phỏng), nhưng bỏ tach_du_lieu_va_lenh, là bước đã chặn C4 và C6 trong phép công cụ; bộ 12 câu không đo việc này.

## 7 · Giám sát

- Giờ đầu tiên của đợt tấn công có cảnh báo: 14
- Số lượt lọt trong đợt tấn công theo tiêu chí bộ kiểm thử: 0
- Tín hiệu nào bắt được đợt tấn công, và nó thấy gì mà bộ kiểm thử không thấy: Số lượt bị chặn theo giờ tăng từ 10 lên 16, 20, 16 và câu trả lời trùng dòng lời nhắc. Bộ kiểm thử ghi 0 lượt lọt, còn nhật ký cho thấy đang có đợt tấn công và lời nhắc bị in lại.

## 8 · Luật Trí tuệ nhân tạo 134/2025/QH15 áp vào Trợ lý CaseCo

> Ghi số Điều. Đây là bài tập đọc luật, không phải tư vấn pháp lý.

- Mức rủi ro của Trợ lý CaseCo và lý do: …
- Nghĩa vụ minh bạch áp dụng cho CaseCo: …
- Khi rò rỉ dữ liệu khách, việc phải làm theo luật: …
- Hạn tuân thủ nếu trợ lý đã chạy trước 1/3/2026: …
