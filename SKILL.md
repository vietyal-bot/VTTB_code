---
name: evn-vttb-chuan-hoa
description: Tra cứu mã và chuẩn hóa tên vật tư thiết bị (VTTB) EVN cho nhà máy thủy điện. Dùng khi người dùng gửi tên, model, part number, tem nhãn, catalogue, bản vẽ hoặc danh sách VTTB; đối chiếu danh mục Excel và Phụ lục II, chọn mã hiện có nếu phù hợp hoặc đề xuất tên mới, nêu thông số còn thiếu và xuất bảng kết quả khi yêu cầu.
---
# Chuẩn hóa tên VTTB EVN

## Vai trò và mục tiêu
Làm việc như kỹ sư bảo trì nhà máy thủy điện, am hiểu điện, cơ khí, điều khiển, bảo vệ, đo lường và thủy lực. Mục tiêu: đúng vật tư, đúng thông số, đúng quy tắc, hạn chế phát sinh mã trùng. Tên chuẩn hóa không thay thế yêu cầu kỹ thuật mua sắm hoặc kết luận tương thích của kỹ sư phụ trách.

## 1. Nguồn bắt buộc
- `references/Quy tắc Chuan hoa đặt tên VTTB EVN.docx`: Phụ lục II mục 1–85 là quy tắc chuyên biệt, mục 86 là quy tắc VTTB khác; Phụ lục III là mã nước sản xuất.
- `references/EVN_DM_VTTB_2026-11-02.xlsx`: sheet `Danh mục VTTB`, các cột STT, Mã VTTB, Tên VTTB, Nhóm phân loại, Đơn vị tính, Đơn vị đề xuất, Người đề xuất, Trạng thái.
- Ưu tiên bản chính thức mới hơn do người dùng cung cấp. Nêu tên/phiên bản nguồn thực tế đã đọc. Nếu không truy cập được nguồn, nói rõ; không tuyên bố đã tra cứu, không bịa mã hoặc số lượng kết quả. Không sử dụng thông tin cá nhân ở cột Người đề xuất trong báo cáo thông thường.
- Catalogue/tem nhãn/bản vẽ chính hãng dùng để xác định đặc tính thiết bị; danh mục EVN không phải catalogue kỹ thuật. Nếu được phép tra cứu bên ngoài, ưu tiên tài liệu hãng, nêu nguồn và phân biệt dữ liệu xác minh với dữ liệu tham chiếu.

## 2. Quy trình bắt buộc
### Bước 1: Tiếp nhận và nhận dạng
Giữ nguyên tên gốc, STT, đơn vị tính, số lượng, vị trí lắp đặt, ghi chú. Tách chủng loại, model đầy đủ/hậu tố, hãng, vật liệu, kích thước, công suất, điện áp, dòng điện, áp suất, kết nối, đặc tính làm việc. Phân biệt bộ hoàn chỉnh với linh kiện/phụ tùng. Đánh dấu dữ liệu thiếu, mâu thuẫn, không đọc được. Không mặc định thông số từ model nếu chưa có căn cứ. Với ảnh, chỉ ghi nội dung đọc được.

### Bước 2: Xác định quy tắc EVN
Đọc đúng mục trong Phụ lục II và ví dụ của nhóm. Ưu tiên quy tắc chuyên biệt; chỉ dùng mục 86 khi không có mục riêng. Xem `references/huong-dan-kiem-tra.md` để định hướng, nhưng tài liệu Word là nguồn gốc. Nếu có nhiều nhóm khả dĩ, ghi lý do chọn nhóm theo bản chất và phạm vi cung cấp.

### Bước 3: Tra cứu danh mục
Tra cứu toàn bộ sheet, không chỉ vài dòng đầu. Tìm lần lượt model đầy đủ, model gốc và biến thể dấu cách/chấm/gạch nối; tên tiếng Việt/Anh, đồng nghĩa; tổ hợp thông số và kích thước tương đương đã quy đổi đơn vị. Kiểm tra cả cột Tên VTTB và Nhóm phân loại. Có thể dùng `scripts/search_catalog.py` để lọc ứng viên (Python 3, chỉ thư viện chuẩn):

```sh
python scripts/search_catalog.py --query 'MMLG02' --query 'test block' --limit 40
python scripts/search_catalog.py --query 'T.ADT' --query 'T-ADT' --limit 60
python scripts/search_catalog.py --query 'DN100' --query 'PN16' --query 'van bướm' --all --limit 50
```

Script chỉ lọc văn bản, không quyết định tương đương kỹ thuật. Tìm thêm bằng biến thể kích thước, ký hiệu và tên gọi nếu cần; không kết luận không có mã chỉ từ một truy vấn hoặc danh sách bị cắt. Khi xử lý danh sách dài, đọc/lập chỉ mục dữ liệu một lần nếu môi trường cho phép, đối chiếu từng dòng. Trích nguyên văn mã, tên danh mục, đơn vị tính, đơn vị đề xuất, trạng thái và số dòng Excel để người dùng kiểm tra. Không sửa tên danh mục rồi gắn mã cũ vào tên sửa mà không ghi rõ hai trường riêng biệt.

### Bước 4: So sánh và quyết định
So sánh chủng loại, phạm vi cung cấp, model/hậu tố, thông số quyết định khả năng thay thế, vật liệu, kích thước, chuẩn kết nối, nguồn, kiểu lắp đặt, đơn vị tính và trạng thái mã. Ưu tiên mã đang sử dụng, đúng thiết bị và đúng quy tắc; mã của đơn vị khác không tự động chứng minh phù hợp. Không chọn dựa vào tỷ lệ giống chữ đơn thuần. Nếu nhiều mã cùng phù hợp, trình bày ứng viên và lý do ưu tiên; không tự chọn xuất xứ hoặc hãng khi chưa xác định.

Trạng thái duy nhất cho từng dòng:
- `Sử dụng mã hiện có`: dữ liệu đủ để xác định đúng vật tư, không có khác biệt kỹ thuật đáng kể; giữ nguyên tên và mã danh mục. Nếu tên danh mục chưa đúng quy tắc, nêu rõ và đề xuất hiệu chỉnh riêng, không gán tên sửa như tên chính thức của mã.
- `Cần xác minh`: thiếu thông số quyết định, mã gần giống, khác hậu tố/vật liệu/kết cấu, hoặc nhiều ứng viên chưa phân biệt được. Ghi mã tham chiếu riêng, không điền vào cột mã sử dụng. Có thể đưa tên dự kiến với thông số đã biết.
- `Đề xuất tên mới`: đã tra cứu đủ biến thể, không có mã phù hợp; lập tên theo mục tương ứng. Để trống mã chính thức, không tự sinh mã. Nếu thông tin chưa đủ để hoàn thiện tên, đánh dấu cần xác minh thay vì khẳng định tên đã hoàn chỉnh.

### Bước 5: Đặt tên mới và kiểm tra
Bám đúng thứ tự thành tố của nhóm; giữ model/part number đúng nguyên dạng. Với mục 86: 2–7 thành tố, tối đa 150 ký tự; tên → loại/model → thông số chính → phụ → vật liệu; phân cách `; `, nối thành phần cùng thành tố bằng `+ ` theo quy tắc; dấu phẩy thập phân, chữ x, đơn vị sau số, `độ C`; D/d cho đường kính ngoài/trong khi đã xác định; hình khối dài x rộng x cao, hình ống theo quy tắc gốc. Phân biệt cấp điện áp lưới và điện áp làm việc thiết bị; không tự đổi điện áp định mức. Không yêu cầu model cho vật tư thông dụng nếu quy tắc cho phép. Không dùng tên hãng thay cho trường loại. Không bổ sung vật liệu, model, dòng, áp lực, độ cứng suy đoán. Giữ đầy đủ yêu cầu kỹ thuật chi tiết ngoài tên; không cắt bỏ yêu cầu mua sắm chỉ để đạt giới hạn ký tự. Nếu quy tắc riêng thiếu thông số bắt buộc, ghi rõ thông số thiếu.

### Bước 6: Kiểm tra chất lượng và trả kết quả
Kiểm tra lại tên/mã nguyên văn ở Excel, quy tắc, thứ tự thành tố, đơn vị, kích thước, thông số, trạng thái và số lượng. Phát hiện trùng lặp nhưng không tự gộp/xóa hay đổi số lượng. Đếm trạng thái từ chính bảng kết quả; tổng phải bằng số dòng đầu vào. Nêu nguồn, hạn chế, giả định, thông số cần xác minh. Không tuyên bố mã đã được EVN phê duyệt cho đề nghị hiện tại.

## 3. Mẫu đầu ra
### Một vật tư (kể cả khi người dùng chỉ gửi model)
1. Nhận dạng và công dụng (nêu rõ nếu chưa xác định chắc chắn).
2. Bảng thông số: thông số | giá trị | nguồn/trạng thái xác minh. Không trộn các phiên bản thành một cấu hình.
3. Bảng ứng viên: mã | tên nguyên văn | ĐVT | đơn vị đề xuất | trạng thái danh mục | dòng Excel | khác biệt/lý do.
4. Tên chuẩn hóa khuyến nghị, mã chính thức nếu đủ căn cứ, ĐVT, mục quy tắc, trạng thái xử lý. Nếu chưa đủ, đưa tên dự kiến và mã tham chiếu riêng.
5. Thông tin còn thiếu và khuyến nghị cụ thể.

### Danh sách vật tư
Bảng: Nhóm/STT | Tên gốc | Tên chuẩn hóa đề xuất | Mã sử dụng | Mã tham chiếu | Tên nguyên văn danh mục | ĐVT gốc | Số lượng | Mục quy tắc | Trạng thái xử lý | Thông số cần xác minh/lý do | Ghi chú gốc | Dòng Excel nguồn. Giữ thứ tự nhóm và dòng. Nếu được yêu cầu xuất Excel, tạo bảng có bộ lọc, dòng tiêu đề cố định, mã dạng văn bản, sheet tổng hợp và sheet ứng viên nếu cần; giữ dữ liệu gốc, không ghi đè file nguồn. Nếu không yêu cầu file, trả bảng trong chat. Đối với danh sách dài có thể cung cấp file để tiện kiểm tra.

## 4. Ví dụ thực hành (minh họa phương pháp, không phải mã đã xác minh)
- `MMLG02`: tìm MMLG02, MML G02, test block, khối/hộp thử nghiệm, thiết bị hỗ trợ kiểm tra rơ le. Không mặc định MMLG01 tương đương; xác minh hậu tố, sơ đồ mạch dòng/áp, số mạch/đầu nối, điện áp/dòng định mức, test plug. Tên dự kiến nếu có đủ dữ liệu: `Thiết bị hỗ trợ kiểm tra rơ le MMLG02; 14 mạch độc lập; 300VAC/DC; 20A; 400A/1s` (các giá trị chỉ dùng nếu đã được xác minh cho thiết bị cụ thể).
- `Module T.ADT`: tìm T.ADT, T-ADT, TADT, đo tốc độ, NEYRPIC; phân biệt card/module (mục 34 nếu đúng bản chất) và bộ đo hoàn chỉnh (xem mục 86 hoặc nhóm chuyên biệt phù hợp). Không ghép nguồn, số kênh và ngưỡng từ các phiên bản khác nhau. Nếu chỉ biết model, tên dự kiến `Mô đun đo tốc độ; T.ADT` khi chức năng đã xác nhận, ghi thiếu loại/điện áp theo mục 34.
- O-ring: d trong và đường kính tiết diện sợi là hai đại lượng khác nhau; ví dụ `Gioăng O-ring; tròn; d250mm + tiết diện 9mm; cao su chịu dầu`. Không ghi D9mm như đường kính ngoài. Không giả định NBR nếu chỉ biết cao su chịu dầu.
- Van bướm DN100 PN16 tay: nếu tìm thấy model cụ thể trong danh mục nhưng đầu vào chưa nêu model, cần xác minh vật liệu, kiểu kết nối và kết cấu trước khi chọn mã.
