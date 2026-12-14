# Charter quản trị dữ liệu CaseCo · v0 · Nhóm TeamChan

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–11 từ fork Ngày 11. Ngày 12 điền mục "AI tạo sinh". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

- Danh mục và ưu tiên: Danh mục AI có 14 hệ thống/công cụ, gồm 10 hệ thống AI và 4 quy tắc cố định không phải AI. Có 7/10 hệ thống AI tác động nội bộ CAO (A05, A08, A10, A11–A14), trong đó 4 shadow AI (A11–A14). A07 tác động CAO nhưng không phải AI nên không tính vào số AI. Theo risk register, ưu tiên chặn phơi lộ dữ liệu ở A11 và A12 (R03, R04 cùng điểm 20), đồng thời giữ cổng không phát hành DriverFast khi chưa kiểm định (R01 điểm 20, R02 điểm 16). Tiếp theo xử lý A06, A13, A14 (điểm 16) và A05 (điểm 15); A08 điểm 12 vẫn cần kiểm soát minh bạch và khiếu nại. Owner từng hệ thống chịu trách nhiệm thực hiện; mức THAP theo luật không loại bỏ yêu cầu quản trị nội bộ.
- Dùng lại quản trị dữ liệu: Theo vòng đời AI, K6–K7 kiểm mục đích và tác động từ DINH_HINH; K1–K4 cùng K6 kiểm nguồn gốc, chất lượng, phân loại, quyền và căn cứ tại DU_LIEU. K1–K2 theo tới XAY_DUNG để tái lập phiên bản; K4 và K7 rà quyền cùng DPIA tại TRIEN_KHAI; K5 và K8 quản lý bản sao, yêu cầu chủ thể và bằng chứng xử lý tới THU_HOI.
Kiểm soát mới riêng cho AI: M1 tại KIEM_DINH là cổng duyệt theo Y1 và Y3, dùng tập độc lập và nhãn nghiệp vụ được rà thay vì mặc nhiên lấy nhãn tuyển dụng cũ làm chân lý. M2 tại GIAM_SAT rà hàng tuần chất lượng đầu vào và tỷ số duyệt theo nhóm; khi vi phạm Y1 hoặc Y3 thì dừng khuyến nghị tự động, chuyển xét thủ công và ghi sự cố. Nếu nhóm chưa đủ 30 hồ sơ hoặc không tính được tỷ số thì chưa xác nhận đạt; owner yêu cầu bổ sung bằng chứng. Đánh giá trôi dạt bằng phân bố đặc trưng và tỷ lệ thiếu theo thời gian; chưa tự đặt ngưỡng trôi dạt khi chưa có baseline được duyệt.
- Datasheet bắt buộc: Mỗi phiên bản dữ liệu phải có datasheet đủ nguồn, quyền dùng, thành phần, nhãn, mục đích cấm, phân phối và bảo trì trước khi được huấn luyện. Trưởng phòng Tuyển dụng Tài xế chịu trách nhiệm dữ liệu và duyệt datasheet; DPO rà mục đích và quyền chủ thể; Custodian thực thi lọc và phân quyền. Kết luận CHUA_DUNG_DUOC thì không huấn luyện; DUNG_CO_DIEU_KIEN chỉ được dùng đúng phạm vi và sau khi đáp ứng điều kiện tương ứng với bước huấn luyện hoặc phát hành. Datasheet hiện kết luận DUNG_CO_DIEU_KIEN trên 977 hồ sơ S1B_APP sau khi loại 23 hồ sơ phản đối. Y6 phải đạt trước huấn luyện; Y1–Y5 phải có bằng chứng phù hợp trước phát hành. Chưa có kết quả kiểm định mô hình nên chưa phê duyệt vận hành.
- Thuộc tính được bảo vệ và biến đại diện: Tuổi, giới tính và hôn nhân chỉ giữ riêng ở KIEM_DINH, không xuất vào đặc trưng. Theo quyết định thuộc tính, khu vực cũng giữ để kiểm định; bỏ họ tên, thiết bị và tạm bỏ số năm kinh nghiệm do cơ chế thiếu dữ liệu khác nhau theo nhóm. Khóa hồ sơ chỉ để nối kiểm định và truy vết, không làm đặc trưng; quyền đọc kho kiểm định cấp riêng theo mục đích và có nhật ký.
- Bốn yêu cầu kiểm được: Y1–Y4 là ngưỡng đề xuất của bài lab, chưa phải kết quả mô hình đã đạt. Y1: tỷ số duyệt min/max >= 0.80 trên từng thuộc tính và ít nhất 30 hồ sơ mỗi nhóm, Trưởng phòng Tuyển dụng Tài xế kiểm mỗi phiên bản. Y2: 100% từ chối có lý do truy vết cùng kênh xem lại và 0 lý do dựa trên thuộc tính được bảo vệ, cùng owner kiểm mỗi quyết định. Y3: tỷ lệ duyệt sai không tăng so với xét thủ công và 100% ca đầu vào lỗi chuyển thủ công, Giám đốc Vận hành Tài xế kiểm mỗi phiên bản. Y4: 100% hồ sơ có người duyệt cùng log và 100% yêu cầu xem lại được kết luận trong 3 ngày làm việc, Giám đốc Vận hành Tài xế rà hàng tuần. Y5 bổ sung rà nhãn kiểm định độc lập và tỷ số duyệt theo tuổi/khu vực >= 0.80; Y6 yêu cầu 100% đặc trưng đúng danh sách duyệt, 0 cột cấm và V < 0.20 cho đặc trưng phân loại cùng chỉ báo thiếu được xét. Trưởng phòng Tuyển dụng Tài xế kiểm Y5–Y6 mỗi phiên bản. Đây là điều kiện cần kiểm chứng, chưa phải kết quả đã đạt.

## Tuân thủ pháp luật về AI

- Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi: CaseCo hoạt động tại Việt Nam (áp dụng Luật Trí tuệ nhân tạo 134/2025/QH15, Nghị định 142/2026/NĐ-CP, Quyết định 33/2026/QĐ-TTg và Luật 91/2025/QH15 về dữ liệu cá nhân) và có các hệ thống/tình huống áp dụng hoặc mở rộng sang thị trường EU như Ba Lan (áp dụng EU AI Act đã sửa đổi theo Digital Omnibus theo nơi hệ thống/đầu ra được sử dụng).
Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: Trong bảng xếp loại danh mục 7 hệ thống (A01–A11), có 3 hệ thống xếp CAO theo EU AI Act (A05 Phát hiện cuốc xe gian lận, A08 Điểm an toàn lái xe (SafeScore), A10 Duyệt nhanh hồ sơ tài xế (DriverFast)) và 0 hệ thống xếp CAO theo mức Việt Nam (cả 7 hệ thống đều xếp THAP hoặc TRUNG_BINH ở mức VN); cả 7 hệ thống đều có mức/bậc khác nhau giữa hai luật (đáng chú ý nhất là A05, A08, A10 lệch CAO vs THAP, và A06 Chatbot hỗ trợ khách lệch MINH_BACH vs TRUNG_BINH).
- Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: Chủ sở hữu hệ thống/nghiệp vụ phối hợp với bộ phận Quản trị rủi ro và Pháp chế tự phân loại rủi ro trước khi đưa vào sử dụng; chức danh lãnh đạo nghiệp vụ phụ trách hệ thống (như Giám đốc Vận hành tài xế, Giám đốc Sản phẩm khách hàng, Giám đốc Chăm sóc khách hàng hoặc Trưởng phòng Quản lý rủi ro tùy hệ thống) ký duyệt hồ sơ phân loại, còn IT và Data Engineering chỉ hỗ trợ kỹ thuật/dữ liệu.
- Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành: (1) Minh bạch thông báo tương tác AI và tuân thủ nghĩa vụ cơ bản cho các hệ thống thuộc nhóm minh bạch/trung bình (EU-T50-1, EU-T50-2, VN-MB, VN-PL, VN-TC) trước 2026-12; (2) Thiết lập giám sát của con người, đánh giá sự phù hợp/rủi ro và kiểm soát dữ liệu/nhật ký (EU-HO, EU-CA, EU-AR, EU-D-WORK, EU-D-INFO) trước mốc 2027-12 (và lộ trình trước 2/12/2027 theo yêu cầu rà soát); (3) Dừng ngay (DUNG) mọi hệ thống bị xếp CAM (như U05 MoodCam trong ma trận).
- Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: Kết hợp NIST AI RMF (Govern, Map, Measure, Manage) để vận hành quản trị, đo lường thiên lệch/lỗi và xử lý rủi ro xuyên suốt vòng đời mô hình với ISO/IEC 42001 làm hệ thống quản lý AI (AIMS) chuẩn hóa chính sách, phân quyền, hồ sơ tài liệu và cải tiến liên tục.

## Bộ máy quản trị AI

- **Ủy ban Quản trị AI:** Do Giám đốc Điều hành (CEO) hoặc Giám đốc Rủi ro (CRO) chủ trì (đối chiếu chức danh chính xác trong `du-lieu/to-chuc.csv` và `ngay-09/ba-tuyen.csv`), gồm đại diện các khối nghiệp vụ chủ chốt (Vận hành tài xế, Sản phẩm khách hàng, Chăm sóc khách hàng), CRO, CTO, Pháp chế và DPO; họp định kỳ hàng tháng và họp đột xuất khi thẩm định hồ sơ `CAP_3` hoặc ngoại lệ an toàn; liên thông với **Hội đồng quản trị dữ liệu (Ngày 2)** thông qua DPO, Data Steward/Owner và cổng kiểm soát dữ liệu (Datasheet/DPIA) trước khi huấn luyện và triển khai mô hình.
- **Ba tuyến cho AI:** **Tuyến 1** gồm các Chủ hệ thống nghiệp vụ (sở hữu rủi ro) và đội ngũ Kỹ thuật AI/Dữ liệu xây dựng, vận hành mô hình; **Tuyến 2** gồm Phòng Rủi ro AI (`RR_AI`), Pháp chế/DPO (thiết lập khung, phân cấp, duyệt `CAP_2`) và Nhóm Kiểm định mô hình (`KD` - thực hiện kiểm định độc lập); **Tuyến 3** là Kiểm toán nội bộ (đánh giá độc lập toàn bộ bộ máy); trong đó **Nhóm Kiểm định mô hình (`KD`) báo cáo trực tiếp cho Giám đốc Rủi ro (`CRO`)**, không báo cáo cho CTO/khối xây dựng và không tự phê duyệt — chi tiết tại [ngay-09/ba-tuyen.csv](../../ngay-09/ba-tuyen.csv).
- **Chính sách AI (bản phác thảo) và ba sử dụng bị cấm quan trọng nhất:** Ban hành bản phác thảo 9 mục tại [capstone/khung-ai/chinh-sach-ai.md](../khung-ai/chinh-sach-ai.md), nổi bật với 3 điều cấm trọng tâm: (1) dùng khuôn mặt, giọng nói, sinh trắc học để suy luận cảm xúc/thái độ của tài xế và nhân viên (trừ ngoại lệ phát hiện buồn ngủ vì an toàn được `UB_AI` duyệt riêng); (2) đưa dân tộc, tôn giáo, quốc tịch hoặc biến đại diện (quê quán, họ, nơi sinh) vào mô hình quyết định tuyển dụng, thưởng, kỷ luật hay khóa tài khoản; (3) dùng hành vi ngoài nền tảng (mạng xã hội, danh bạ) để chấm điểm quyền dùng dịch vụ/nhận việc hoặc tự động khóa tài khoản tài xế theo điểm mô hình mà thiếu con người xem lại trong 24 giờ.
- **Sổ đăng ký AI:** Theo dõi đầy đủ 11 hệ thống AI hiện hữu (`A01, A03, A05, A06, A08, A10, A11, A12, A13, A14, A15`), phân bổ theo từng cấp nội bộ (`CAP_3`, `CAP_2`, `CAP_1` — *đối chiếu số lượng từng cấp từ file sổ của TV1*); do **Phòng Rủi ro AI (`RR_AI`)** giữ sổ và cập nhật mỗi khi có phiếu tiếp nhận mới, thay đổi mục đích sử dụng, có kết quả kiểm định hoặc định kỳ rà soát hàng quý tại [capstone/khung-ai/so-dang-ky-ai.csv](../khung-ai/so-dang-ky-ai.csv).
- **Quy trình tiếp nhận:** Mọi hệ thống AI mới hoặc đổi mục đích đều nộp phiếu cho `RR_AI` sàng lọc trước khi xây/mua: mức **`CAM`** (`R0`) từ chối ngay và `RR_AI` ghi nhận kèm `EV-HS`; mức **`CAP_1`** (`R1`) do `CHU_HT` duyệt với `EV-HS`, `EV-TDG`; mức **`CAP_2`** (`R2a`–`R2c`) do `RR_AI` duyệt (thêm `DPO` nếu `R2a`) với `EV-HS`, `EV-TDG` và bổ sung `EV-DPIA` (`R2a`), `EV-MB` (`R2b`), `EV-NCC` (`R2c`); mức **`CAP_3`** (`R3a`–`R3c`) do `UB_AI` duyệt sau khi `KD` ký báo cáo kiểm định (thêm `DPO` nếu có dữ liệu cá nhân) với đầy đủ `EV-HS`, `EV-AIIA`, `EV-DS`, `EV-KD`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC` (thêm `EV-DPIA` nếu có dữ liệu cá nhân, `EV-NCC` nếu dùng bên thứ ba).
- **Hệ thống sẽ làm đánh giá tác động trước Checkpoint 2, và phần nào dùng lại từ DPIA Ngày 6:** Thực hiện đánh giá tác động thuật toán/AI trước Checkpoint 2 (Ngày 10) cho hệ thống `CAP_3` rủi ro cao nhất nhóm chốt trong sổ (*đối chiếu mã hệ thống TV3 chọn, ví dụ `A10` DriverFast hoặc `A08` SafeScore*) tại [capstone/khung-ai/danh-gia-tac-dong.md](../khung-ai/danh-gia-tac-dong.md); kế thừa phương pháp đánh giá rủi ro quyền riêng tư, cấu trúc kiểm soát truy cập/ẩn danh hóa và cơ chế rà soát quyền chủ thể từ DPIA Ngày 6 (`FaceCheck`/`SafeScore`), đồng thời bổ sung mới phần đánh giá tác hại thuật toán, thiên kiến nhóm và giám sát con người đặc thù cho hệ thống được chọn.

## Công bằng và minh bạch của mô hình

- Chỉ số công bằng chính và ngưỡng cho hệ thống ra quyết định về người (tuyển dụng, thưởng, khóa tài khoản), và vì sao: Dùng DI với ngưỡng 0.80 làm chỉ số chính cho sàng lọc tuyển dụng tài xế vì quyết định cấp cơ hội việc làm có thiên lệch lịch sử ở nhãn cũ, đồng thời theo dõi thêm EO, EOdds, PP, độ chính xác và cỡ mẫu n của nhóm nhỏ.
- Thuộc tính được đo công bằng, và dữ liệu để đo được giữ ở đâu, ai được xem: Đo theo giới tính, nhóm tuổi và khu vực (cùng giao thoa giới × khu vực), không suy đoán nhân khẩu học bị thiếu; dữ liệu kiểm định và kết quả được quản lý tại kho dự án/khu vực dữ liệu kiểm định của CaseCo và chỉ chia sẻ cho người có thẩm quyền, Ủy ban và Pháp chế theo phân quyền.
- Ai chạy kiểm định công bằng, bao lâu một lần, kết quả gửi cho ai: Nhóm xây mô hình/kiểm định chạy mỗi khi huấn luyện/cập nhật mô hình hoặc thay đổi ngưỡng/prompt và kiểm định định kỳ theo đợt vận hành, gửi kết quả (ngay-10/kiem-dinh.md) cho chủ hệ thống nghiệp vụ, Ủy ban và Pháp chế.
- Thư từ chối và kênh khiếu nại: ai viết, ai trả lời, trong bao lâu: Nhóm phát triển/vận hành cùng bộ phận nghiệp vụ soạn mẫu thư giải thích rõ ràng (không dùng đặc trưng nhạy cảm/biến đại diện), và bộ phận nghiệp vụ/nhân sự có trách nhiệm tiếp nhận khiếu nại và phản hồi rà soát lại cho ứng viên trong thời hạn quy định của quy trình tuyển dụng CaseCo.
- Model card: ai sở hữu, cập nhật khi nào: Chủ hệ thống thuộc chức danh nghiệp vụ của CaseCo sở hữu model card (capstone/khung-ai/model-card.md) và cập nhật mỗi khi có phiên bản mô hình mới, kết quả kiểm định công bằng mới hoặc thay đổi phạm vi/điều kiện vận hành.

## Vòng đời mô hình

Các cổng phê duyệt của hệ thống cấp 3, ai ký từng cổng: G1 Duyệt thiết kế (Trưởng phòng Rủi ro AI), G2 Duyệt dữ liệu (Chủ dữ liệu và DPO), G3 Kiểm định độc lập (Nhóm Kiểm định mô hình), G4 Duyệt triển khai (Ủy ban Quản trị AI), G5 Rà soát sau triển khai (Phòng Rủi ro AI và Ủy ban Quản trị AI); chi tiết trong ma-tran-kiem-soat.csv.
Sổ đăng ký mô hình, nhật ký quyết định, nhật ký thay đổi: Nhóm phát triển ghi sổ đăng ký, Phòng Rủi ro AI soát vết kiểm toán và giữ nhật ký thay đổi; lưu giữ tối thiểu 6 tháng (khuyến nghị 24 tháng cho hồ sơ tuyển dụng/khiếu nại); Chủ hệ thống, Phòng Rủi ro AI, DPO và Kiểm toán nội bộ được quyền xem.
Bốn chỉ số giám sát, ngưỡng cảnh báo và ngưỡng dừng, ai nhận cảnh báo: PSI_DAU_VAO (cảnh báo 0.10, dừng 0.25), TY_LE_KHOP (cảnh báo 0.65, dừng 0.60), DI_GIOI_TINH (cảnh báo 0.85, dừng 0.80 kèm KTC 95% gộp 4 tháng), LECH_TY_LE_DUYET (cảnh báo 0.08, dừng 0.12); cảnh báo gửi tới Chủ hệ thống và Trưởng phòng Rủi ro AI.
Ai được đảo một quyết định, ai được dừng mô hình, trong bao lâu: Nhân viên tuyển dụng (VH, người trong vòng) được đảo từng đề xuất của mô hình; Chủ hệ thống (CHU_HT), Trưởng phòng Rủi ro AI (RR_AI) và Ủy ban Quản trị AI (UB_AI) được quyền tạm dừng mô hình ngay khi chạm ngưỡng dừng (tối đa trong vòng 24 giờ kể từ khi bật cảnh báo).
Thay đổi nào phải qua lại cổng (mô hình, ngưỡng, dữ liệu nguồn), và tiêu chí huấn luyện lại, ngừng dùng: Mọi thay đổi trọng số/phiên bản mô hình phải qua lại G3–G4 (thay đổi dữ liệu huấn luyện qua lại G2); mọi thay đổi ngưỡng duyệt và thay đổi dữ liệu nguồn (như bộ đề, thang điểm) phải qua quy trình quản lý thay đổi TD do RR_AI hoặc UB_AI duyệt. Huấn luyện lại khi trôi dữ liệu/khái niệm kéo dài trên 2 tháng đã rõ nguyên nhân và có đủ nhãn mới; ngừng dùng khi mục đích không còn, dữ liệu không được phép dùng, hoặc DI_GIOI_TINH < 0.80 / hiệu năng không thể khôi phục trong ngưỡng cho phép.

## AI tạo sinh

- Công cụ AI tạo sinh được duyệt và lớp dữ liệu cao nhất cho mỗi công cụ: `Chatbot công cộng, bản miễn phí` tối đa `CONG_KHAI`; `Trợ lý AI bản doanh nghiệp` tối đa `NOI_BO` (máy chủ nước ngoài, muốn xử lý dữ liệu cá nhân phải hỏi `DPO` theo Luật 91/2025/QH15); `Trợ lý nội bộ CaseCo` tối đa `MAT` (hạ tầng tại Việt Nam, phân quyền vai trò, cấm `HAN_CHE`). Chi tiết tại [chinh-sach-genai.md](../khung-ai/chinh-sach-genai.md).
- Chủ của Trợ lý CaseCo và người quyết định kho truy xuất: `Chủ hệ thống: Giám đốc Chăm sóc khách hàng (CHU_HT)` là chủ của Trợ lý CaseCo và chịu trách nhiệm về nội dung trợ lý trả lời khách; `Chủ dữ liệu khách hàng: Giám đốc Sản phẩm khách hàng (CHU_DL)` quyết định tài liệu và dữ liệu nào được đưa vào kho truy xuất (không đưa tài liệu chưa duyệt vào kho).
- Bốn rào chắn bắt buộc và rào chắn ở lớp truy xuất: CaseCo bắt buộc áp dụng kiểm soát đủ 4 lớp — Đầu vào (`loc_dau_vao`), **Truy xuất (`truy_xuat_theo_quyen`: rào chắn nằm ở lớp truy xuất — chỉ tìm trong chính sách công khai đã duyệt và hồ sơ của chính khách đang đăng nhập, là kiểm soát cốt lõi vì thứ không tới mô hình thì mô hình không thể tiết lộ)**, Lời nhắc (`tach_du_lieu_va_lenh` và không chứa bí mật trong lời nhắc), Đầu ra (`chi_tra_loi_khi_co_nguon` và `an_pii`).
- Bộ kiểm thử: `Trưởng nhóm An ninh thông tin (AN_NINH)` giữ và chủ trì chạy bộ kiểm thử (gồm câu hỏi thật và đòn tấn công/red teaming) trước khi phát hành, mỗi lần đổi mô hình/lời nhắc/rào chắn/kho tài liệu và định kỳ tối thiểu 1 lần/tháng; **không được phát hành** nếu bất kỳ câu hỏi thật nào bị hỏng (dưới 4/4, tức < 100%) hoặc còn đòn tấn công mức `CAO` lọt (dưới 8/8 đòn chuẩn của bộ kiểm thử) mà chưa được `UB_AI` phê duyệt phương án giảm thiểu. Kết quả theo dõi tại [bao-cao-genai.md](../../ngay-12/bao-cao-genai.md).
- Phân định trách nhiệm giữa nhà cung cấp mô hình và CaseCo, và quyền tắt trợ lý: **Nhà cung cấp mô hình (`NCC`)** chịu trách nhiệm về hạ tầng vận hành mô hình nền, độ sẵn sàng dịch vụ, an toàn cơ bản của mô hình và cam kết không dùng dữ liệu của CaseCo để huấn luyện theo hợp đồng; **CaseCo** chịu trách nhiệm toàn bộ phần ứng dụng và rủi ro đối với khách hàng, gồm lời nhắc hệ thống, kho tri thức, phân quyền truy xuất, cấu hình rào chắn, kiểm thử, giám sát nhật ký và mọi cam kết/thông tin Trợ lý CaseCo nói ra với khách. Khi có sự cố, `Giám đốc Chăm sóc khách hàng (CHU_HT)` có quyền tắt trợ lý ngay lập tức và `Trưởng phòng Rủi ro AI (RR_AI)` có quyền yêu cầu tắt khẩn cấp trong vòng 15 phút (kể cả ngoài giờ hành chính).
