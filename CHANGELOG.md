# Lịch sử cập nhật Kiendle

Tổng hợp ngắn gọn các tính năng mới và cải thiện trải nghiệm đọc sách, nghe sách nói.

## v2.40.1 — Sửa giọng đọc Edge TTS & Thước dẫn dòng êm mắt hơn
- **Sửa lỗi:** Khắc phục triệt để lỗi giọng đọc **Edge TTS miễn phí** tải lâu rồi không phát tiếng; tự động chuyển máy chủ dự phòng và báo lỗi rõ ràng nếu mất mạng.
- **Sửa lỗi:** Thước dẫn dòng giữ nguyên vị trí khi lật trang hoặc chuyển chương trên mọi định dạng sách (EPUB, TXT, PDF), không còn tự nhảy lên đầu trang.
- **Cải thiện:** Làm siêu mảnh và dịu màu 2 viền trên/dưới của thước dẫn dòng để nhìn êm mắt như kính mờ trên cả nền Sáng, Giấy cũ và Ban đêm.

## v2.40.0 — Edge TTS miễn phí & Dịch sách Song ngữ
- **Mới:** Thêm giọng đọc **Edge TTS miễn phí** (Hoài My, Nam Minh), nghe ngay không cần API Key.
- **Mới:** Tự động chuyển sang Edge TTS khi chưa có hoặc hết lượt Gemini trong ngày.
- **Mới:** Dịch sách Anh/Trung với 3 chế độ **Bản gốc / Song ngữ / Chỉ tiếng Việt**, lưu đọc offline.
- **Mới:** Nghe sách nói trực tiếp trên bản dịch tiếng Việt và thêm nút **Dịch** khi bôi đen chữ.
- **Cải thiện:** Giọng Gemini tự nhiên hơn, thêm nút **Bắt buộc giọng Việt** theo sách và **Tạo lại audio**.

## v2.39.3 — Tạo lại audio khi lệch giọng
- **Mới:** Thêm tùy chọn giữ ổn định giọng Việt cho sách có nhiều tên riêng nước ngoài.
- **Mới:** Thêm nút **Tạo lại audio** ngay trên thanh nghe sách nói khi cần đọc lại đoạn hiện tại.

## v2.39.2 — Tiết kiệm lượt nghe sách nói AI
- **Tối ưu:** Tiết kiệm gấp 8–10 lần lượt gọi khi nghe và xuất sách nói AI.
- **Cải thiện:** Đọc liền mạch hơn với các chương truyện dài.

## v2.39.1 — Kiểm tra khóa 1 chạm & Sửa lỗi đọc nền
- **Mới:** Thêm nút **Kiểm tra API Key** 1 chạm ngay trong cài đặt giọng đọc.
- **Sửa lỗi:** Đọc nền ổn định hơn cho sách quét từ thư mục tự động trên máy.
- **Cải thiện:** Tự động lọc bỏ khoảng trắng thừa khi dán khóa.

## v2.39.0 — Lưu sách nói offline & Trang chủ gọn gàng
- **Mới:** Ghim và lưu sẵn sách nói AI trong ứng dụng để nghe offline bất cứ lúc nào.
- **Cải thiện:** Làm mới Trang chủ 3 tầng, đưa thẻ **Đang đọc gần đây** lên đầu trang.
- **Cải thiện:** Hiển thị rõ dung lượng sách nói đã lưu theo từng cuốn.

## v2.38.0 — Xuất sách nói AI ra file âm thanh
- **Mới:** Xuất sách nói AI thành file âm thanh nghe offline theo chương, trang hoặc cả cuốn.
- **Mới:** Hiển thị ước tính dung lượng trước khi xuất, hỗ trợ tạm dừng và tiếp tục.
- **Cải thiện:** Tối ưu quá trình xuất nhiều chương dài cho nhẹ máy.

## v2.37.0 — Tô sáng 5 màu, Ghi chú & Thước đọc 2 tay
- **Mới:** Tô sáng 5 màu dịu mắt và thêm ghi chú riêng cho từng đoạn sách.
- **Mới:** Ngăn kéo xem lại ghi chú theo sách, xuất ra tệp văn bản và đồng bộ qua Google Drive.
- **Cải thiện:** Thước dẫn dòng có tay cầm kéo ở cả hai bên trái và phải.

## v2.36.0 — Quét nhanh kho 10.000+ sách
- **Cải thiện:** Quét thư mục siêu nhanh cho kho hơn 10.000 cuốn sách, phân nhóm theo thư mục.
- **Cải thiện:** Nghe thử giọng đọc offline tức thì và thêm thanh báo hiệu khi đang tải âm thanh.
- **Sửa lỗi:** Ngăn câu mẫu nghe thử lẫn vào nội dung truyện đang nghe.

## v2.35.0 — Kho Cloud Google Drive 13.000+ sách
- **Mới:** Thêm tab **Kho Cloud (Google Drive)** duyệt và tìm tức thì kho 13.000+ cuốn sách.
- **Mới:** Tải sách khi bấm đọc mà không cần tải sẵn toàn bộ kho về máy.
- **Mới:** Hỗ trợ ghim thư mục sách yêu thích trên Drive để mở lại nhanh hơn.

## Các phiên bản trước (v1.0 – v2.34)
- **Đọc đa định dạng:** Hỗ trợ EPUB, PDF, PRC/MOBI/AZW3, TXT, FB2, DOCX và truyện tranh CBZ/ZIP.
- **PDF ảnh scan:** Tự nhận diện chữ cho sách scan và tự sửa lỗi font tiếng Việt cũ về chữ chuẩn.
- **Trải nghiệm sách giấy:** Cuộn dọc, lật trang 2D có tiếng giấy, 10 phông chữ và 7 màu nền dịu mắt.
- **Giọng đọc AI diễn cảm:** Chọn phong cách kể chuyện theo thể loại từng sách, xoay vòng nhiều API Key.
- **Nghe nền tiện lợi:** Phát ổn định khi tắt màn hình, tua ±10 giây qua Bluetooth, hẹn giờ tắt êm ái.
- **Tiện ích đọc sâu:** Từ điển thay thế câu chữ, tóm tắt chương trước và tìm kiếm toàn văn trong sách.
- **Thư viện & Sao lưu:** Kệ sách lưới 3–4 cột, tự đổi ảnh bìa, thùng rác 30 ngày và sao lưu Google Drive.
