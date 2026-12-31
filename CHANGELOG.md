# Lịch sử cập nhật Kiendle

Tổng hợp ngắn gọn các tính năng mới và cải thiện trải nghiệm đọc sách, nghe sách nói.

## v2.55.0 — Trợ lý đọc sách AI, Tra từ theo ngữ cảnh & Flashcard, Đạo diễn giọng đọc biểu cảm & Nghe dịch ổn định
- **Mới — Trợ lý đọc sách AI chống tiết lộ nội dung:** Tóm tắt nhanh, giải thích chi tiết và hỏi đáp ngay trong trình đọc mà chỉ dựa trên phần sách bạn đã đọc tới.
- **Mới — Tra từ theo ngữ cảnh, Sổ Từ Vựng & Ôn tập Flashcard:** Chạm tra nghĩa tự nhiên theo đúng mạch văn đang đọc, lưu vào Sổ Từ Vựng toàn thư viện và ôn tập nhanh bằng thẻ Flashcard.
- **Nâng cấp — Đạo diễn giọng đọc biểu cảm:** Diễn đọc giàu sắc thái theo ngữ cảnh với giọng đọc thống nhất, mượt mà và tự nhiên hơn.
- **Cải thiện — Nghe sách nói nền & Dịch xuyên trang ổn định hơn:** Tự giữ phiên nghe sau cuộc gọi SIM/Zalo, hiển thị tên sách gọn sạch, khóa chuẩn chế độ dịch khi chuyển trang, lưu bền vững bản dịch đã tạo và đồng bộ chính xác kho âm thanh theo từng chế độ đọc.

## v2.54.0 — Trình tạo Quote Card, Sổ Ghi Chú toàn thư viện & Xuất Markdown/TXT, Nghe TTS nền bền bỉ hơn
- **Sửa lỗi đọc & dịch PDF song ngữ:** Khắc phục lỗi hiển thị khi đọc/dịch PDF song ngữ và đồng bộ chính xác vùng tô sáng theo từng đoạn.
- **Nâng cấp độ ổn định nghe TTS nền:** Giữ đúng chương khi nghe qua đêm, tự khôi phục mốc khi ngắt kết nối Bluetooth, hết đứng khi tạm dừng lâu, hiển thị `Đoạn X/Y` trên màn hình khóa và nâng thời gian chờ giọng đọc Gemini lên `30s`.
- **Mới — Trình tạo Quote Card:** Hỗ trợ 2 tỷ lệ `4:5` và `9:16`, đồng bộ 7 chủ đề màu, lưu ảnh trực tiếp vào `Pictures/Kiendle` và chia sẻ 1 chạm.
- **Mới — Sổ Ghi Chú toàn thư viện:** Tổng hợp toàn bộ ghi chú và tô sáng, tìm kiếm không dấu, lọc theo sách hoặc màu, giữ nguyên vị trí cuộn khi quay lại và xuất sổ ghi chú ra định dạng Markdown (`.md`) hoặc Văn bản (`.txt`).

## v2.53.0 — Giao diện mới 7 chủ đề, Nghe sách nói mượt và chính xác hơn, Đồng bộ & Sao lưu gọn 3 tầng
- **Giao diện mới đồng bộ toàn ứng dụng:** Làm mới đồng bộ Thư viện, Trình đọc, Sách nói, Kho Cloud và Cài đặt với 7 chủ đề màu sắc dịu mắt, thanh chuyển tab trượt mượt và thanh điều khiển gọn gàng hơn.
- **Nghe sách nói chính xác và liền mạch hơn:** Khắc phục triệt để lệch dòng tô sáng khi nghe, sửa lỗi chuyển nhầm sách khi đổi đầu sách nhanh, giữ bộ nhớ đệm đọc ổn định và chuyển chương tuần tự không bỏ sót.
- **Đọc PDF & xử lý văn bản thông minh hơn:** Hiển thị chuẩn tiêu đề sách PDF tiếng Việt, tự động lọc sạch tiêu đề đầu trang/chân trang lặp lại và xử lý từ viết tắt tự nhiên hơn khi đọc sách nói.
- **Đồng bộ & Sao lưu gọn gàng 3 tầng:** Gom toàn bộ tùy chọn Google Drive, sao lưu cục bộ và quản lý dữ liệu theo bố cục 3 tầng trực quan, dễ thao tác hơn.

## v2.52.8 — Preset Giọng đọc AI & Văn phong Pro, Khôi phục & Đồng bộ 2 chiều bền bỉ, Chuẩn Google Play
- **Preset Giọng đọc AI & Văn phong (Kiendle Pro):** Tặng sẵn 9 mẫu tuyển chọn (5 giọng đọc AI, 4 văn phong dịch/convert), hỗ trợ đặt tên, lưu, đổi tên, xóa và sao lưu đồng bộ theo file JSON.
- **Khôi phục thư viện bền bỉ hơn:** Chạy nền ổn định ngay cả khi thoát về Thư viện, xử lý lỗi độc lập từng cuốn, đóng hộp thoại tức thì và bảo vệ dữ liệu Cloud khỏi bị máy trống ghi đè khi đồng bộ 2 chiều.
- **Đồng bộ hạn mức Gemini API Key chính xác:** Key chạm giới hạn `HTTP 429` khi kiểm tra tự cập nhật ngay về `0/10` và tính lại tổng lượt sẵn sàng.
- **Giao diện sao lưu/chuyển API Key dễ hiểu hơn:** Làm rõ hướng dẫn đặt mật khẩu và chuyển danh sách Key sang máy khác.
- **Tối ưu bảo mật & chuẩn Google Play:** Tách riêng luồng cài đặt APK theo phiên bản và loại trừ tệp chứa khóa khỏi Android Auto Backup.

## v2.52.6 — Vá khóa oan API Key & Mất key khi cập nhật, Mượt highlight Edge TTS, Giữ trang khi xoay & Ấn giữ đọc từ đây
- **Sửa lỗi:** Hết tình trạng khóa oan Gemini API Key về `0/10` khi gặp lỗi tạm thời, nâng cấp nút **Kiểm tra** tách bạch Text và giọng đọc kèm nút **Reset trạng thái lượt**, đồng thời giữ nguyên danh sách API Key khi cài đè bản cập nhật.
- **Sửa lỗi:** Khắc phục triệt để highlight Edge TTS bị giật ngược lên xuống, chốt giọng đọc bám đúng **Bản dịch** khi bấm chuyển trang liên tục và giữ nguyên đúng số trang cùng nguồn **Song song** khi xoay ngang/dọc màn hình.
- **Mới:** Hỗ trợ **ấn giữ vào bất kỳ đoạn văn nào** trên cả EPUB và PDF (*Văn bản gốc / OCR / Bản dịch*) để mở menu nhanh **Đọc từ đây** và **Sao chép**.
- **Cải thiện:** Tăng khoảng đệm đáy để thanh nghe thu gọn không còn che dòng cuối chế độ **Song song** (cả dọc lẫn ngang), hiển thị rõ nhãn **Đang đổi key (2/3)...**, trả đúng tên nguồn cũ khi bấm **Để sau** ở hộp thoại Pro và tăng độ rõ màu tô sáng vàng trên nền Sepia khung OCR.

## v2.52.5 — Chuyển chương TTS tức thì, Nâng cấp PDF/OCR & Dịch xuyên trang, Chọn Song song 2 trong 3
- **Sửa lỗi:** Khắc phục triệt để tình trạng treo khi TTS tự động chuyển sang chương hoặc trang mới, nạp trước sẵn đoạn đầu chương kế tiếp và hiển thị rõ tiến trình đổi key dự phòng.
- **Cải thiện:** Tự động ưu tiên lớp chữ gốc sẵn có trong tệp PDF mà không ép chạy OCR, tách bạch rõ lỗi mạng/hết lượt với trang trắng (kèm nút **Thử lại** và **OCR Offline**) và không còn bỏ qua trang scan khi nghe TTS.
- **Mới:** Nâng cấp chế độ **Song song** thành bộ chọn **2 trong 3** độc lập (*Trang PDF gốc*, *Văn bản gốc / OCR*, *Bản dịch / Bản mượt AI*) tự động đảo vị trí khi chọn trùng nguồn khung kia.
- **Sửa lỗi:** Giữ nguyên chế độ **Dịch** khi lật sang trang mới kèm dịch gối đầu trang tiếp theo, đồng thời tự động thoát chế độ ảnh gốc khi bấm **Dịch** trên PDF.
- **Cải thiện:** Xóa thanh trạng thái TTS nổi đè góc trên, thu gọn Menu 3 chấm, thêm khoảng đệm đáy chống thanh nghe thu gọn che chữ ở chế độ Song song và báo rõ yêu cầu mật khẩu khi sao lưu kèm Gemini API Key.

## v2.52.4 — Đọc sách nói mượt hơn, Vá PDF/OCR Song song, Nâng cấp Từ điển & Đồng bộ Giao diện Trình đọc
- **Cải thiện:** Tách luồng tạo giọng nói mượt hơn, tự động xoay vòng API key khi quá hạn phản hồi, khóa chuẩn vị trí tô sáng theo từng đoạn và giữ ổn định khung cuộn dọc khi nghe TTS.
- **Sửa lỗi:** Khắc phục tràn khung khi phóng to ảnh PDF ở chế độ **Song song**, hết cắt cụt dòng chữ OCR đầu tiên và giữ trang PDF hiển thị rộng dễ cuộn khi đổi bố cục Trên/Dưới ở màn hình ngang.
- **Sửa lỗi:** Tự động dọn dấu gạch nối sách cổ tiếng Việt (`xã-hội` → `xã hội`) mà vẫn giữ nguyên số/mã (`1945-1954`, `COVID-19`), chuẩn hóa ngoặc kép lỗi (`« ... »`, `< ... <`), đồng bộ bản **Làm mượt AI** sang chế độ Song song và chặn AI ghi lời giải thích vào trang trắng.
- **Cải thiện:** Quy tắc mới thêm, nhập từ `.txt` hoặc quét lỗi AI trong **Từ điển thay thế câu chữ** tự động nổi lên đầu danh sách kèm xác nhận ngắn; gom **Nhập/Xuất .txt** vào nút menu gọn để không còn bị cắt chữ trên màn hình nhỏ.
- **Cải thiện:** Nền thanh trên và chân trang đặc chống xuyên chữ, thống nhất một định dạng số trang duy nhất (`Trang X / Y • Z,Z%`), thêm đường kẻ dẫn mắt bên trái **Bản mượt** ở chế độ **So sánh**, tinh gọn từ ngữ bảng **Làm mượt AI**, gập/mở gọn khối **PDF & OCR** và tối ưu thanh điều khiển cùng Menu 3 chấm khi xoay ngang.

## v2.52.3 — Đọc & Nghe TTS mượt hơn, Tinh gọn giao diện Sách nói & Cài đặt, Tăng cường bảo mật
- **Sửa lỗi:** Khắc phục tình trạng bấm nghe TTS lúc đang dịch ngầm trang tiếp theo bị mất bản dịch hoặc treo 0%, đồng thời bắt đầu phát nhanh hơn và tô sáng bám đúng từng đoạn đọc.
- **Sửa lỗi:** Nhận diện chuẩn ngôn ngữ gốc trên trang PDF scan và gom gọn dấu chấm lửng sách cổ không còn sinh dòng chấm rời.
- **Sửa lỗi:** Hiển thị đúng thời lượng thực tế trong **Kho Audio** (ẩn mục thời lượng nếu tệp cũ chưa có thông tin thay vì báo `0 phút`) và tự động lọc bỏ truyện tranh khỏi bộ chọn sách của tab **Sách nói**.
- **Cải thiện:** Thêm khoảng đệm đáy an toàn để thanh nghe thu gọn không còn đè lên dòng chữ cuối trang đọc ở cả giao diện Sáng và Tối.
- **Cải thiện:** Làm mới hộp thoại **Kiendle Pro** với thanh nút cố định ở đáy chống cắt chữ ở cỡ chữ lớn, rút gọn bảng so sánh còn 6 quyền lợi nổi bật dễ hiểu, ẩn chi tiết kỹ thuật ở mục **Tải ngầm** và gắn nhãn **PRO** rõ ràng cho mức bộ nhớ đệm `150 MB` / `500 MB`.
- **Bảo mật & Ổn định:** Tự động che ẩn API key và mã xác thực khi sao chép nhật ký lỗi, đồng thời giới hạn dung lượng bộ nhớ đệm tách chương để tránh phình bộ nhớ máy.

## v2.52.2 — PDF OCR sách scan cổ & Đối chiếu ảnh gốc, Sửa TTS Song ngữ & Đọc MOBI truyện tranh 300MB+
- **Mới:** Tự động hiển thị ảnh gốc trang PDF khi đọc chế độ OCR gặp trang hình minh họa hoặc trang quá ít chữ (dưới 100 ký tự, giữ dòng chú thích cho TTS), và tự quay lại văn bản OCR khi lật sang trang có chữ bình thường.
- **Sửa lỗi:** Khắc phục tách câu, ngắt đoạn sai do dấu gạch dưới `_` hoặc dấu gạch nối sách cổ (`xã-hội`, `cơ-cảnh`) và nâng cấp **Làm mượt & Phục chế AI** tự nhận diện dấu gạch nối sách cũ, hàn lại câu bị OCR nhận nhầm thành `.` hoặc `_`.
- **Mới:** Thêm nút **Đối chiếu ảnh gốc** trực tiếp trên thanh điều khiển trình đọc PDF OCR, tự chia đôi **Trái / Phải** khi xoay ngang và **Trên / Dưới** khi để dọc, đồng bộ đúng trang đang đọc.
- **Sửa lỗi:** Đồng bộ khung tô sáng và cuộn tự động TTS ở chế độ **Song ngữ** và **So sánh** bám đúng khối tiếng Việt / bản mượt đang đọc thay vì tô nhầm khối văn bản gốc.
- **Sửa lỗi:** Chặn TTS tự nhảy về đọc bản gốc tiếng Anh khi sang trang/chương mới chưa kịp dịch — tự chờ và kích dịch trang tiếp theo rồi đọc tiếp bằng tiếng Việt, bảo toàn chế độ Dịch xuyên suốt.
- **Mới:** Hỗ trợ đọc mượt các tệp **MOBI / AZW3 truyện tranh dung lượng lớn (300–400 MB+)** với cơ chế nạp lười từng trang chống tràn RAM, tự nhận diện chế độ xem truyện tranh (vuốt trang, cuộn dọc, phóng to 2 ngón, lưu đúng trang đang đọc) và trích xuất chuẩn ảnh bìa cùng tên truyện.

## v2.52.1 — Sửa dùng thử Làm mượt Convert, Tách tab Làm mượt & Phục chế AI, Cuộn dọc liền mạch giữa các chương
- **Sửa lỗi:** Khắc phục dùng thử **Làm mượt Convert 30 ngày** chỉ kích hoạt khi bạn chủ động bấm bắt đầu, đồng bộ quyền dùng thử xuyên suốt, thêm nút dùng thử miễn phí **1 trang/chương** không trừ ngày dùng thử và tự dọn bộ nhớ tạm ngoài cửa sổ 3 chương quanh chương đang đọc (bản Pro giữ toàn bộ).
- **Mới:** Đổi tên và tách rõ tab **Làm mượt & Phục chế AI** khỏi **Dịch ngoại ngữ**, tự động chuyển đúng tab khi gặp văn bản tiếng Việt hoặc PDF OCR để tránh dịch nhầm.
- **Mới:** Nâng cấp chế độ đọc **Cuộn dọc liền mạch** nối tiếp mượt mà giữa các chương liền kề mà không bị giật hay nhảy trang khi qua chương mới.
- **Cải thiện:** Chuẩn hóa giới hạn **Từ điển & Nhân vật** miễn phí tối đa 20 mục/sách (bản Pro không giới hạn và mở khóa tự động trích xuất nhân vật bằng AI).

## v2.52.0 — Google Drive không giới hạn người dùng, Cụm nút nhanh Trang chính & Sửa lỗi OCR/Trình đọc
- **Mới:** Chuyển kết nối **Google Drive** sang quyền chọn tệp an toàn (gỡ giới hạn 100 người dùng), bổ sung nút **Chọn sách từ Drive** cho phép chọn nhiều sách cùng lúc và hiển thị rõ lỗi cấu hình tài khoản khi đăng nhập.
- **Mới:** Tinh gọn cụm nút trên **Trang chính** gồm nút **API** (quản lý key, sao lưu mã hóa mật khẩu & hướng dẫn 3 bước lấy key miễn phí) và nút **Đổi giao diện 1 chạm** có tùy chọn **Theo hệ thống**.
- **Cải thiện:** Đổi màu nền trực tiếp trong từng đầu sách tự lưu riêng cho cuốn đó và tự khớp lại khi chọn trùng giao diện Trang chính; đặt **Literata** làm phông chữ đọc mặc định.
- **Cải thiện:** Tích hợp **Quét sách** ngay trong nút **+** ngoài Trang chính, chuẩn hóa nút **Quay lại** luôn về Trang chính trước khi thoát và khóa kéo đóng nhầm khi đang cuộn các bảng tùy chọn.
- **Mới & Sửa lỗi:** Mở dùng thử miễn phí **1 tháng** tính năng **Làm mượt Convert**, sửa triệt để lỗi treo **Quét rác & sửa lỗi sách** trên PDF OCR, tìm kiếm trực tiếp văn bản OCR kèm xem song song trang PDF gốc và báo trùng khi thêm quy tắc Từ điển.

## v2.51.12 — Sửa đăng nhập Google Drive, Duyệt thư mục, Đa tài khoản, Sao lưu API Key mã hóa & Phong cách dịch AI
- **Sửa lỗi:** Hiển thị nguyên nhân và mã lỗi đăng nhập **Google Drive** thật kèm tự dọn phiên kẹt để đăng nhập lại mượt mà.
- **Mới:** Hỗ trợ duyệt thư mục con trực tiếp trên **Google Drive**, ghim thư mục yêu thích và tìm kiếm theo thư mục hiện tại hoặc toàn bộ Drive.
- **Mới:** Cho phép thêm và chuyển nhanh nhiều tài khoản **Google Drive** độc lập ngay trong tab **Kho Cloud**.
- **Mới:** Sao lưu và khôi phục kèm danh sách **Gemini API key** được mã hóa an toàn bằng mật khẩu riêng (passphrase), tương thích hoàn toàn với bản sao lưu cũ.
- **Mới:** Bổ sung tùy chọn **Phong cách bản dịch AI** (*Giữ nguyên phong cách văn bản gốc* / *Từ vựng hiện đại, dễ hiểu*), preset **Văn học lịch sử / Cổ điển** và ô nhập **Yêu cầu tùy chỉnh** cho bản dịch AI.

## v2.51.11 — Tương thích Android 16 & Tối ưu quyền chọn thư mục Google Play
- **Nâng cấp:** Hỗ trợ đầy đủ **Android 16** giúp ứng dụng vận hành ổn định và đáp ứng chuẩn mới nhất của **Google Play**.
- **Cải thiện:** Chuyển luồng quét và nạp sách trên bản **Google Play** sang trình chọn thư mục hệ thống an toàn, không cần xin quyền truy cập toàn bộ bộ nhớ máy.
- **Cập nhật:** Đồng bộ trang **Chính sách quyền riêng tư** trực tuyến và địa chỉ email hỗ trợ chính thức mới của Kiendle.

## v2.51.10 — Diệt gốc lặp đoạn Làm mượt Convert, Gọn 1 tầng AI nhanh & Link Fanpage mới
- **Sửa lỗi:** Khắc phục triệt để lỗi **Làm mượt Convert** bị lặp cặp đoạn gốc cùng đoạn mượt hoặc trượt lệch đoạn trên chương mới, đồng thời tự làm mới dữ liệu lưu tạm cũ để hiển thị chuẩn **Bản mượt** 1–1 ngay lập tức.
- **Cải thiện:** Tối giản **Làm mượt Convert** và **Dịch chương** còn duy nhất 1 tầng AI nhanh, mượt và tiết kiệm (500 lượt/ngày/key) kèm tự lọc nhanh offline khi hết lượt hoặc chưa có key.
- **Cập nhật:** Chuyển toàn bộ liên kết hỗ trợ **Fanpage Facebook** và **Messenger** sang địa chỉ chính thức mới của Kiendle.

## v2.51.9 — Sửa triệt để Làm mượt Convert, Gọn Highlight 2 chế độ & Khớp ngay khi mở lại app
- **Sửa lỗi:** Khóa chặt khớp 1–1 từng đoạn trong **Làm mượt Convert** để triệt tiêu hoàn toàn lỗi nhân đôi nội dung và lệch cặp khi xem chế độ **So sánh**, đồng thời bỏ các quy tắc dễ làm sai nghĩa tiếng Việt.
- **Sửa lỗi:** Thông suốt chế độ **Văn chương mượt** cho **Làm mượt Convert** chạy ổn định không rơi về lọc nhanh offline, kèm ghi chú rõ mức lượt ngay dưới 2 nút chất lượng.
- **Cải thiện:** Tối giản kiểu tô sáng khi nghe còn đúng 2 chế độ **Theo dòng** (mặc định) và **Theo đoạn** trên thanh trượt lò xo gọn mượt toàn ứng dụng (tự chuyển người dùng cũ về **Theo dòng**).
- **Cải thiện:** Tự động khớp lại ngay lập tức đúng dòng, đoạn và trang đang nghe ngay khi bạn quay lại ứng dụng hoặc bật sáng màn hình sau khi nghe nền.

## v2.51.8 — Highlight Gemini khớp từng đoạn, Sửa Làm mượt Convert, Nạp trước tự động & Quét mượt giao diện
- **Cải thiện:** Đồng bộ tô sáng khi nghe giọng AI **Gemini 3.8** bám sát đúng nhịp giọng đọc theo từng khoảng nghỉ tự nhiên, diệt triệt để lỗi trễ 1 đoạn và luôn khớp ở mọi tốc độ từ `1.0x` đến `2.0x`.
- **Cải thiện:** Tự động hóa hoàn toàn cơ chế **Nạp trước giọng AI thích ứng** theo tốc độ nghe, tốc độ mạng và số lượt key còn lại (bỏ các công tắc cấu hình thủ công rườm rà, tự dừng êm khi hết lượt).
- **Sửa lỗi:** Tách biệt hoàn toàn **Làm mượt Convert** với **Dịch ngoại ngữ** (chuyển tab không tự chạy AI, bật chế độ này tự tắt chế độ kia), tự gộp dòng dấu câu rớt, chống lặp đoạn và hiển thị thanh điều khiển riêng (**Bản gốc / So sánh / Bản mượt**, **Tắt làm mượt**).
- **Sửa lỗi:** Chống cắt dòng chữ đầu dưới thanh trạng thái khi đọc **Cuộn dọc**, thay thông báo lỗi sao lưu Google Drive bằng hướng dẫn tiếng Việt dễ hiểu và giữ gợi ý từ **AI Tối ưu hạn mức key** sát thực tế ứng dụng.
- **Cải thiện:** Làm mượt toàn bộ bộ chọn bằng thanh trượt lò xo, thêm mờ mép ngang cho các hàng thẻ cuộn, dọn gọn thanh tiến trình, hiển thị tên chương đang đọc ngay trên chế độ **Danh sách** Thư viện và chuẩn hóa câu chữ chống cắt chữ ở cỡ chữ lớn.

## v2.51.7 — Làm mượt Convert 2 tầng (Pro), Full màn hình đọc sách & Chống kẹt phát nền phân vai
- **Mới (Kiendle Pro):** Ra mắt **Làm mượt Convert** ngay trong bảng **Dịch chương & Song ngữ** với 2 tầng thông minh: lọc nhanh câu ngược và trợ từ thừa hoàn toàn offline (khóa cứng tên nhân vật, hỗ trợ nhập/xuất từ điển `.json` và `Names.txt`) kết hợp AI biên tập theo 6 thể loại (dùng riêng 500 lượt văn bản/ngày, không trừ lượt đọc giọng nói).
- **Mới:** Tự động ước lượng số chương làm mượt còn lại trong ngày, hiển thị thanh tiến trình kèm phần trăm và đồng hồ đếm giây thực tế, tự làm mượt gối đầu đúng 1 chương kế tiếp và để giọng đọc TTS đọc thẳng bản mượt trên mọi nguồn giọng; khi chưa có key sẽ tự lọc nhanh offline kèm nút thêm key miễn phí 1 chạm.
- **Cải thiện:** Mở rộng không gian đọc toàn màn hình bằng cách bỏ thanh tiêu đề lặp trên đỉnh trang và thu gọn lề trên an toàn tránh tai thỏ cho cả chế độ Lật trang lẫn Cuộn dọc.
- **Cải thiện:** Cân đối chiều cao 2 thẻ chọn chế độ **Đọc phân vai** kèm nhãn **Khuyên dùng**, thêm hiệu ứng mờ mép phải cho các hàng chọn giọng cuộn ngang, thu gọn nút nghe thử giọng Gemini về 1 dòng và thống nhất cách viết chữ thường **key** toàn ứng dụng.
- **Sửa lỗi:** Khắc phục triệt để lỗi kẹt phát nền ở cuối đoạn khi nghe **Gemini phân vai tiết kiệm** lúc tắt màn hình, giữ chuyển đoạn/chuyển chương tuần tự không nhảy cóc và bổ sung cơ chế tự phát hiện kẹt cuối đoạn.
- **Sửa lỗi:** Lọc sạch lỗi lặp tiền tố **Chương** nhiều lớp (ví dụ `Chương 36: 34. Chương 33: ...`) đồng nhất trên màn đọc sách, Mục lục, thông báo phát nhạc và xuất sách nói.

## v2.51.6 — Highlight chuyển mờ Theo dòng, Thống kê & AI Tối ưu Key, Trung tâm Trợ giúp & Chuẩn hóa 3 vai Beta
- **Mới:** Nâng cấp tô sáng khi nghe đọc với chế độ mặc định **Theo dòng** (tô sáng đúng dòng hiển thị thật trên màn hình kèm hiệu ứng mờ chuyển êm) và thêm hiệu ứng chuyển mờ cho **Theo đoạn** trên cả Cuộn dọc lẫn Lật trang, tự dừng hẳn khi tắt màn hình để tiết kiệm pin.
- **Mới:** Ra mắt tab **Hạn mức AI** trong màn **Thống kê** với biểu đồ tiêu hao theo ngày, chỉ số hiệu quả Cache (miễn phí cho tất cả) cùng bảng **Top truyện dùng nhiều API** và **Trợ lý AI gợi ý tiết kiệm key** (0 lượt TTS) cho **Kiendle Pro**.
- **Mới:** Bổ sung **Trung tâm Trợ giúp & Hỗ trợ** 2 tầng ngay trong ứng dụng gồm sổ tay **FAQ offline 100%** có tìm kiếm nhanh và lối tắt 1 chạm tới **Nhóm Zalo Cộng đồng**, **Fanpage Facebook**, **Messenger** kèm mẫu báo lỗi tự sao chép.
- **Cải thiện:** Chuẩn hóa chế độ **Đầy đủ 3 vai** thành **Beta • Chỉ tải trước** (tự phát tạm **Tiết kiệm 2 vai** để nghe ngay không phải đợi nếu chương chưa tải sẵn), sửa triệt để lỗi đảo giọng kể chuyện / Nam–Nữ và siết mức dùng lượt key khi tải trước.
- **Cải thiện:** Căn chỉnh gọn đẹp thẻ **Đang đọc gần đây**, thêm hiệu ứng mờ mép phải cho thanh lọc Trang chủ và tự ngắt từ đẹp cho tên sách liền chữ trên lưới 4 cột.
- **Sửa lỗi:** Bỏ lặp tiêu đề chương ở dòng thứ 2 trên thông báo phát nhạc và màn hình khóa (chỉ hiển thị gọn **Tên sách • Nguồn giọng**).

## v2.51.5 — Hỗ trợ Gemini API Key mới (`AQ....`), Mượt hóa thoát màn đọc & Sửa lỗi tải gối đầu
- **Mới:** Hỗ trợ đầy đủ cả hai định dạng **Gemini API Key** mới (`AQ....`) và cũ (`AIza...`) khi dán nhanh từ bộ nhớ tạm, nhập hàng loạt hoặc kiểm tra key trên toàn ứng dụng.
- **Cải thiện:** Làm gọn màn **Xuất Sách nói & Gói KDLPack** (tách rõ nhóm **Nguồn giọng** và **Định dạng xuất**, bổ sung giải thích gói **`.kdlpack`**, rút gọn nút **Tách từng chương** không còn cắt chữ).
- **Cải thiện:** Đồng bộ toàn bộ nút lựa chọn sang kiểu nút chuẩn nổi bật, dễ nhìn (bao gồm hàng **Tắt / 1 ch / 2 ch / 3 ch / 5 ch** ở tab **Tải ngầm** và bảng **Hẹn giờ ngủ**) và thống nhất cách gọi **key** cho API Key trên toàn ứng dụng.
- **Sửa lỗi:** Xóa triệt để hiện tượng giật thanh trạng thái khi quay về Trang chủ từ màn đọc sách, giúp hiệu ứng chuyển cảnh mượt mà hoàn toàn.
- **Sửa lỗi:** Chống lặp chữ **Chương** trên tiêu đề chương (ví dụ `Chương 5446 · Chương 5560: ...`) đồng bộ ở thẻ **Đang đọc gần đây**, màn đọc sách, Mục lục, Kho Audio và thông báo phát nhạc.
- **Sửa lỗi:** Khắc phục tính năng **Tự động tải gối đầu N chương kế tiếp** chỉ kiểm tra đúng N chương trước mặt, bỏ qua ngay các chương đã có sẵn audio offline và dừng êm khi hết lượt trong ngày (không làm phiền bằng thông báo lỗi).

## v2.51.4 — Highlight Karaoke từng chữ, Gói sách nói KDLPack & Mượt hóa toàn bộ menu
- **Mới:** Thêm chế độ **Highlight từng chữ kiểu Karaoke** với 3 lựa chọn (**Theo đoạn**, **Nền kép**, **Chỉ từng chữ**) hỗ trợ cả 3 giọng đọc và cân chỉnh màu sắc rõ đẹp trên cả 7 nền đọc.
- **Mới:** Hỗ trợ xuất và nhập gói **`.kdlpack`** đóng gói trọn bộ sách gốc, toàn bộ audio chương đã tải và từ điển đi kèm để chia sẻ sang máy khác đọc & nghe khớp chữ ngay không cần tải lại.
- **Mới:** Nâng cấp chất giọng **Mặc định** của Gemini thành **Tự động** theo đúng thể loại sách mà không tốn thêm lượt đọc, áp dụng đồng bộ từ nghe trực tiếp tới hàng đợi tải và xuất audio.
- **Cải thiện:** Thêm hiệu ứng bung/thu lò xo mềm, bo góc êm mắt cho toàn bộ menu phụ, hộp thoại và tự động cuộn mượt hiển thị trọn nội dung mỗi khi bấm mở rộng mục xổ xuống.
- **Sửa lỗi:** Khắc phục triệt để lỗi dừng âm thanh offline khi chuyển ứng dụng, tự phát tiếp sau thông báo ngắn và luôn đồng bộ đúng nút Phát/Tạm dừng.
- **Sửa lỗi:** Tự động nhảy ngay tới đúng trang hoặc đúng đoạn đang nghe mỗi khi bạn quay lại ứng dụng ở cả chế độ Lật trang và Cuộn dọc.

## v2.51.3 — Mở khóa Phân vai Edge TTS miễn phí, Quét lỗi sách AI & Chuyển cảnh mượt mà
- **Mới:** Mở khóa **Đọc phân vai Edge TTS** hoàn toàn **miễn phí không giới hạn** cho mọi người dùng (chế độ **Gemini 3.8 Phân vai** và **Tùy chỉnh giọng đọc** vẫn thuộc **Kiendle Pro**).
- **Mới:** Thêm công cụ **Quét lỗi AI** ngay trong **Từ điển thay thế** giúp tự động tìm và gợi ý xóa quảng cáo, watermark lặp chương, lỗi font và rác HTML/URL để bạn duyệt chọn nhanh mà không sửa tệp sách gốc.
- **Cải thiện:** Nhận diện chuẩn xác hội thoại gạch đầu dòng tiếng Việt (`-`, `–`, `—`) ngay từ những dòng đầu chương và đệm đọc trước song song 4 lượt thoại giúp nghe phân vai **Edge TTS** liền mạch, hết khựng.
- **Cải thiện:** Thêm dải mờ chuyển sắc cạnh dưới cho **Trình phát thu gọn nổi** bám theo cả 7 chủ đề nền đọc và làm mượt hiệu ứng trượt ngang khi mở truyện hay quay lại thư viện, không còn nháy nền.
- **Cải thiện:** Làm mới thẻ **Đang đọc gần đây** với bìa lớn sắc nét, hiển thị tên chương đang đọc, thanh tiến độ gọn và nút **Đọc tiếp** dễ bấm hơn.
- **Sửa lỗi:** Khắc phục lỗi 3 nút lọc (**Tất cả**, **Cả Đọc & Nghe TTS**, **Chỉ khi Nghe TTS**) bị bóp mất chữ trong **Từ điển thay thế**.

## v2.51.2 — Tối ưu xoay vòng API Key, Nghe đọc mượt mà & Tinh chỉnh giao diện thực tế
- **Cải thiện:** Phân bổ tự động các API Key khác nhau khi vừa nghe trực tiếp vừa tải trước, giảm nghẽn và tăng độ ổn định liên tục.
- **Cải thiện:** Giới hạn chặt số lượt dùng mỗi key theo đúng chu kỳ làm mới trong ngày (15:00 giờ Việt Nam), tránh gọi quá lượt và tự hoàn lại lượt nếu rớt mạng cục bộ.
- **Cải thiện:** Tự nhận diện đúng key tạm nghẽn ngắn (tự mở lại sau khoảng 1 phút) với key đã dùng hết lượt trong ngày để không khóa oan key còn dùng được.
- **Cải thiện:** Tách hoàn toàn hạn mức tính năng văn bản (Dịch thuật, Tra cứu X-Ray, Đạo diễn phân vai, Từ điển nhân vật) khỏi hạn mức giọng đọc AI — key hết lượt đọc vẫn dịch sách và tra cứu bình thường.
- **Cải thiện:** Nâng cấp thanh lọc **Thư viện** trượt lò xo êm tay, đồng bộ toàn bộ nút chọn ở **PDF/OCR**, **Xuất Audio** và thêm lớp phủ mờ dần đỉnh/đáy màn hình đọc giúp chữ không bao giờ đè lên đồng hồ hay pin.
- **Cải thiện:** Thu gọn danh sách **Gemini API Key** về 1 hàng gọn đẹp, cân chỉnh nút trong **Kho Audio** không còn cắt biểu tượng và làm gọn **Hướng dẫn lấy Key miễn phí**.
- **Cập nhật:** **Chất giọng tùy chỉnh** giờ là tính năng **Kiendle Pro** — người dùng miễn phí vẫn có thể mở nhập thử trước khi nâng cấp.
- **Sửa lỗi:** Tự động sửa lỗi hiển thị chữ `đ/Đ` (bị biến thành `ñ/Ñ`, `ð/Ð`) trên tệp sách cũ tải từ mạng và cải thiện thao tác ẩn bàn phím khi thêm/sửa quy tắc thay thế.

## v2.51.1 — Đồng bộ giao diện toàn ứng dụng, Thước dẫn dòng 7 chủ đề & Chuẩn hóa bộ nhớ đệm sách nói
- **Cải thiện:** Đồng bộ thanh chuyển tab trượt mượt ở cả 3 màn hình (**Thư viện / Sách nói / Kho Cloud**, **Hàng đợi / Kho Audio / Tải ngầm**, **Mục lục / Trích dẫn / Dấu trang**) với màu đang chọn nổi bật, dễ nhận diện.
- **Cải thiện:** Thống nhất kiểu dáng, kích thước và màu chọn của toàn bộ nút lựa chọn ở **Cài đặt**, **Cài đặt giọng đọc**, **Hàng đợi sách nói** và bộ lọc thư viện.
- **Cải thiện:** Làm mới thanh tiêu đề và thanh điều khiển cuối trang đọc sách thành cặp thẻ nổi bo góc đối xứng, nền đặc không xuyên chữ và thay thanh kéo chương bằng vạch tiến trình mảnh gọn tránh chạm nhầm.
- **Cải thiện:** Tối ưu màu sắc **Thước dẫn dòng** riêng cho cả 7 chủ đề nền đọc, giữ độ đậm rõ nét ngay cả khi buông tay.
- **Sửa lỗi:** Đồng bộ chính xác dung lượng **Bộ nhớ đệm sách nói** giữa màn hình **Cài đặt** và tab **Sách nói**, tự cập nhật ngay sau khi tải hoặc dọn dẹp.

## v2.51.0 — Đọc phân vai thông minh theo ngữ cảnh & Thanh điều khiển nổi kính mờ mượt mà
- **Mới:** **Đọc phân vai** nâng cấp nhận diện đúng người nói và cảm xúc tự nhiên theo từng thể loại (tiên hiệp, ngôn tình, hội thoại nhiều lượt) và tự ghi nhớ nhân vật xuyên suốt chương.
- **Mới:** Tự động giữ giọng kể liền mạch cho câu trích dẫn, danh ngôn trong sách kỹ năng/kinh doanh, chỉ đổi giọng khi có đối thoại trực tiếp giữa nhân vật.
- **Mới:** Làm mới thanh điều khiển cuối trang sách và **Trình phát sách nói thu gọn** thành thanh nổi kính mờ bo tròn êm mắt, chuyển trạng thái mượt mà theo cả 7 chủ đề nền đọc.
- **Cải thiện:** Nâng cấp thanh chuyển tab ở **Mục lục / Trích dẫn / Dấu trang** và **Hàng đợi / Kho Audio / Tải ngầm** với hiệu ứng trượt mượt, chạm êm tay và không cắt chữ khi bật cỡ chữ lớn.

## v2.50.0 — Cài đặt gọn 3 nhóm, Đọc phân vai thông minh hơn & Giao diện êm mắt
- **Mới:** Sắp xếp lại màn hình **Cài đặt & Ứng dụng** thành 3 nhóm rõ ràng (**Cài đặt chung & Đọc sách**, **Bộ nhớ & Đồng bộ**, **Giới thiệu & Hướng dẫn**), bổ sung **Chính sách quyền riêng tư** và **Liên hệ hỗ trợ**.
- **Cải thiện:** Làm gọn các tùy chọn hẹn tự đóng và giới hạn bộ nhớ đệm trên cùng 1 hàng, bỏ lối tắt trùng lặp trong **Công cụ & Cài đặt** và dùng ngôn ngữ thân thiện, dễ hiểu hơn.
- **Cải thiện:** **Đọc phân vai** nhận diện đúng nhân vật nói hơn khi có nhiều tên trong câu, ưu tiên gợi ý giọng sau lời thoại, giữ giọng nữ tự nhiên hơn và tự viết hoa đẹp tên trong **Từ điển nhân vật**.
- **Cải thiện:** Giao diện giấy cũ dịu mắt, khắc phục màu chữ thanh trạng thái ở **Chế độ tối**, hiển thị đồng nhất số chương trong **Kho Audio** và thêm nút thử lại ngay chương lỗi trong **Hàng đợi**.
- **Sẵn sàng phát hành:** Tách riêng bản cài đặt trực tiếp và bản Google Play gọn nhẹ, tuân thủ đầy đủ chính sách cửa hàng ứng dụng.

## v2.47.5 — Ổn định đọc EPUB khi chuyển ứng dụng, Tiết kiệm API Key & Nghe phân vai hết khựng
- **Sửa lỗi:** Tự động mở lại sách **EPUB** mượt mà khi quay lại từ ứng dụng khác, khắc phục triệt để lỗi đóng tệp bất ngờ giữa chừng.
- **Tối ưu:** **Tải ngầm thông minh** tự tạm nhường đường khi bạn đang nghe sách nói trực tiếp và hủy ngay các lượt nạp chương cũ khi bạn nhảy chương, đổi giọng hoặc dừng nghe để không lãng phí API Key.
- **Cải thiện:** **Đọc phân vai Edge TTS** gộp gọn các câu thoại quá ngắn và luôn nạp trước 2 lượt kế tiếp, xóa bỏ tình trạng khựng chờ lâu giữa các lời thoại.
- **Cải thiện:** **Gemini 3.8 Phân vai** tự cứu tức thì nhiều tầng khi một đoạn bị bộ lọc chặn (đơn giọng Gemini → Edge đơn giọng tối đa 6 giây → Google Offline tức thì) rồi tự quay lại Gemini ở đoạn sau, không còn khoảng lặng dài.
- **Gọn gàng:** Tự động dọn báo cáo lỗi cũ từ các phiên bản trước khi cập nhật ứng dụng để nhật ký hỗ trợ luôn sạch và chính xác.

## v2.47.4 — Sửa triệt để Đọc phân vai 3 động cơ & Phân vai Google Offline miễn phí không giới hạn
- **Sửa lỗi:** Khắc phục triệt để lỗi lặp lại đoạn cũ khi nghe phân vai **Edge TTS** và nạp trước đoạn kế tiếp ngay lúc bắt đầu phát.
- **Cải thiện:** **Gemini 3.8 Phân vai** tự tạm dừng xoay vòng giọng, đảm bảo 2 giọng luôn khác nhau, nạp trước song song 2 đoạn trên 2 khóa và tự cứu sau ~22 giây để không còn im lặng kéo dài.
- **Mới:** **Phân vai Google Offline** hoàn toàn **miễn phí không giới hạn**, nhãn giọng gọn đẹp và chạm trực tiếp vào từng giọng để nghe thử nhanh ~2 giây.
- **Cập nhật:** Bản miễn phí dùng thử phân vai **Edge & Gemini AI** tối đa **1 chương hoặc 10 phút/ngày** (có nút chuyển nhanh sang Google Offline miễn phí); tự đính kèm nhật ký giọng đọc trong nút **Copy nhật ký lỗi gần nhất**.

## v2.47.3 — Tìm kiếm mượt 5.000+ sách, Phân vai Google Offline & Giao diện gọn đẹp
- **Mới:** Hỗ trợ **Đọc phân vai (Kể / Nam / Nữ)** ngay trên giọng **Google Offline** cài sẵn trên máy (không cần mạng hay API Key).
- **Mới:** Hiển thị dấu hiệu **tai nghe tích xanh** trong bảng **Mục lục** cho mọi chương đã tải hoặc đệm sẵn sách nói offline.
- **Cải thiện:** Tìm kiếm kho 5.000+ sách tiếng Việt không dấu phản hồi tức thì, hết khựng phím; tăng tốc phát phân vai **Edge TTS** và giữ **Gemini 3.8** ổn định hơn (kèm lưu ý rõ mức dùng lượt Key).
- **Cải thiện:** Tối ưu giao diện khi máy bật cỡ chữ lớn (không còn cắt chữ tab **Kho Cloud** hay lệch số lượng sách trên kệ) và làm gọn **Cài đặt hiển thị** (luôn tự động nối mượt dòng ngắt giữa câu).

## v2.47.2 — Hẹn giờ ngủ lặp lại, Gọn cài đặt giọng đọc & Phân vai thông minh hơn
- **Mới:** Bảng **Hẹn giờ ngủ** nâng cấp theo phút hoặc số chương (có nhập tùy chỉnh), thêm tùy chọn **Kết thúc chương khi hết giờ** và **Tự hẹn giờ lại mỗi lần phát**.
- **Mới:** Thêm mục **Gợi ý nhân vật trong chương** ngay trong **Từ điển nhân vật** để chọn nhanh giọng Nam / Nữ chỉ với 1 chạm, kết hợp tự nhận diện giới tính nhân vật chính xác hơn.
- **Cải thiện:** Làm gọn thẻ **Gemini API Key** (tự ẩn hướng dẫn 60 giây khi đã có từ 2 khóa, đánh dấu màu cảnh báo khi khóa hết lượt), gom 5 công tắc nâng cao vào **Tùy chọn thêm** và thêm nút `(i)` giải thích + lưu ý `x2 lượt Key` cho chế độ **Đầy đủ 3 vai**.
- **Cải thiện:** Xoay vòng API Key cân bằng đều hơn xuyên suốt các phiên đọc, phát **Edge TTS** phân vai nhanh mượt hơn và giữ **Gemini 3.8** ổn định hơn khi đọc chương nhiều hội thoại.

## v2.47.1 — Sửa lỗi Đọc phân vai Gemini 3.8 & Tinh chỉnh giao diện chọn giọng
- **Sửa lỗi:** Khắc phục triệt để lỗi không phát được giọng **Đọc phân vai** trên **Gemini 3.8** (kể cả nút **Nghe thử phân vai** và khi đọc chương truyện).
- **Cải thiện:** Lọc sẵn danh sách giọng **Nam** và giọng **Nữ** đúng theo giới tính khi chọn vai hội thoại (giữ đủ mọi giọng cho **Giọng kể chuyện**).
- **Cải thiện:** Làm gọn thẻ quản lý **Gemini API Key**, chỉ giữ thẻ **Hướng dẫn lấy Key miễn phí (60 giây)** mới nhất.

## v2.47.0 — Đọc phân vai đa giọng & Hướng dẫn lấy Key 60 giây
- **Mới:** Chế độ **Đọc phân vai (Kể / Nam / Nữ)** tự tách lời kể và hội thoại nhân vật Nam, Nữ cho cả **Gemini 3.8** và **Edge TTS** miễn phí (kèm 2 chế độ phối giọng Gemini và nút **Nghe thử phân vai** 5 giây).
- **Mới:** **Từ điển nhân vật theo từng cuốn truyện** cho phép thêm, đổi giới tính Nam/Nữ hoặc xóa nhân vật trong 1 chạm để giọng đọc phân vai chuẩn xác hơn.
- **Mới:** Người dùng miễn phí được **dùng thử Đọc phân vai 1 chương/ngày** (làm mới mỗi ngày); thành viên **Kiendle Pro** nghe phân vai không giới hạn.
- **Mới:** Tích hợp **Hướng dẫn lấy Gemini API Key miễn phí (60 giây)** với 4 bước dễ hiểu, nút mở nhanh Google AI Studio và nút **Dán & Kiểm tra ngay** từ bộ nhớ tạm.

## v2.46.2 — 11 chất giọng theo thể loại, OCR mượt câu & Tối ưu Kho Audio
- **Mới:** Bổ sung **11 chất giọng Gemini 3.8** tinh chỉnh sẵn đồng bộ với 9 kệ thể loại (cùng 2 giọng kể **Hài hước** và **Sắc hiệp / Quyến rũ**), tự động chọn chất giọng hợp kệ cho từng cuốn sách.
- **Mới:** Tự động ghép liền mạch các dòng bị ngắt giữa câu và từ tiếng Anh bị gạch nối khi nhận diện chữ **PDF / OCR**, giúp đọc, dịch và nghe sách nói trôi chảy hơn.
- **Cải thiện:** Hiển thị trực tiếp số lượt **Gemini** còn lại hôm nay và sau khi tải ngay trong bảng Xuất sách nói, gọn gàng không trùng lặp dung lượng.
- **Cải thiện:** Thêm nút hướng dẫn `(i)` giải thích **Bộ nhớ đệm** ở mọi màn hình, sửa lỗi cắt chữ trên nhãn đệm và đổi nhãn nút tải Hàng đợi rõ theo phạm vi chọn.
- **Sửa lỗi:** Cải thiện đồng bộ vị trí bôi sáng khi nghe nền và tối ưu độ ổn định khi phát, chuyển chương sách nói offline.

## v2.46.1 — Sửa bộ đếm Kho Audio, Giọng AI ổn định & Hạn mức tải offline
- **Sửa lỗi:** Hiển thị đầy đủ và chính xác số chương cùng thời lượng sách nói trong **Kho Audio**, bao gồm cả các chương đã tải từ phiên bản cũ.
- **Cải thiện:** Làm gọn mục cài đặt giọng **Gemini 3.8** và tự động chuyển dự phòng êm ái khi máy chủ bận.
- **Cập nhật:** Bản miễn phí tải offline tối đa **10 chương/ngày** (làm mới mỗi ngày) và hiển thị số lượt còn lại; **nghe trực tuyến vẫn hoàn toàn không giới hạn**.
- **Sửa lỗi:** Giữ nguyên **Thể loại (Gom theo kệ)** làm sắp xếp mặc định ở Trang chủ và bảo toàn lựa chọn sắp xếp của bạn qua các bản cập nhật.

## v2.46.0 — Tối ưu trải nghiệm Sách nói & Hàng đợi thông minh
- **Mới:** Tự động ghi nhớ nguồn giọng, định dạng (MP3 / M4A / M4B), chất lượng MP3 và kiểu đóng gói bạn chọn gần nhất khi mở lại bảng Xuất file.
- **Mới:** Đánh dấu rõ các chương đã tải/đệm màu xanh kèm bộ lọc **Tất cả / Chưa tải / Đã tải** trong mục chọn khoảng theo Mục lục.
- **Mới:** Tùy chọn **10 chương tiếp theo** tự trượt qua các chương đã tải để chọn 10 chương chưa tải kế tiếp và hiển thị rõ dải chương sẽ tải.
- **Mới:** Thêm mục **Xem chi tiết / Thu gọn** ngay trên thẻ tiến trình xuất sách nói ở cả Trình đọc và Trang chủ để theo dõi trạng thái từng chương và thời gian còn lại.
- **Mới:** Chạm vào từng cuốn sách trong **Kho Audio** để xem danh sách chương kèm thanh tìm kiếm, bộ lọc và nút phát, tải hoặc xóa từng chương.
- **Mới:** Thay danh sách chọn sách trong **Hàng đợi** bằng bảng tìm kiếm hỗ trợ gõ tiếng Việt không dấu, ưu tiên sách mới đọc lên đầu.
- **Mới:** Thêm nút **Đóng gói lại (0 tốn API)** trong **Kho Audio** để gộp hoặc chuyển các chương đã tải sang file **M4B / M4A / MP3** trực tiếp trên máy mà không tốn thêm lượt đọc.
- **Sửa lỗi:** Khắc phục triệt để lỗi ngừng đọc khi hết chương — tự động chuyển mượt sang chương tiếp theo ngay cả khi tắt màn hình.
- **Cải thiện:** Cho phép chọn và **Thêm vào hàng chờ** xuất nhiều cuốn sách nối tiếp nhau mà không còn khóa giao diện khi một cuốn khác đang xuất.
- **Cải thiện:** Tự động thử lại, chuyển mô hình dự phòng và dịch trước 2 trang kế tiếp cho PDF khi **Tự dịch liên tục**, kèm nút **Thử lại** 1 chạm và tự tạm dừng đọc nếu trang chưa dịch xong.

## v2.45.1 — Sửa lỗi mở sách Android 17, Đồng bộ TTS chạy nền & Gọn thanh đọc sách
- **Sửa lỗi nghiêm trọng:** Khắc phục triệt để lỗi văng ứng dụng khi mở sách trên bản phát hành chính thức (đặc biệt trên Android 17).
- **Sửa lỗi:** Đồng bộ tức thì vị trí đọc khi nghe sách nói chạy nền tắt màn hình — mở lại ứng dụng tự nhảy đúng chương/trang đang nghe và bấm Phát tiếp tục đúng vị trí mới thay vì đọc lại từ đầu.
- **Cải thiện:** Làm gọn thanh tiêu đề trình đọc sách (chỉ giữ Quay lại, Tên sách/chương rộng rãi, Dấu trang và menu `⋮` không trùng lặp mục) và đổi nhãn điều hướng phía dưới thành **Chương trước / Chương sau** (hoặc **Trang trước / Trang sau** cho PDF).

## v2.45.0 — Lưu trữ Sách nói 2 tầng, Mục lục chọn khoảng & Tự dịch đọc liên tục
- **Mới:** Chia lưu trữ sách nói thành 2 tầng thông minh — Kho offline Pro không giới hạn (không tự xóa) và Bộ nhớ đệm cuộn tự dọn sách cũ (80 MB bản Free, 500 MB bản Pro).
- **Mới:** Nâng cấp bảng Xuất & Tải sách nói với 4 phạm vi (thêm **10 chương tiếp theo** miễn phí, **Cả cuốn sách** ưu tiên tải quanh chương đang nghe, **Khoảng tùy chọn** chọn trực tiếp trên Mục lục).
- **Mới:** Hiển thị ước tính dung lượng trực tiếp theo định dạng/chất lượng và nút hướng dẫn `(i)` dễ hiểu cho từng tùy chọn xuất MP3 / M4A / M4B.
- **Mới:** Chế độ **Tự dịch & Đọc liên tục** xuyên trang/chương: tự dịch trước chương kế tiếp và giữ giọng đọc tiếng Việt mượt mà không cần bấm lại.
- **Cải thiện:** Đổi tên tính năng tận dụng lượt miễn phí trong ngày sang **Tải ngầm thông minh** kèm hướng dẫn dễ hiểu ở mọi màn hình.

## v2.44.0 — Kệ sách Thể loại chuẩn Pro, Tự phân loại 3 tầng & Sắp xếp Tiến độ 2 chiều
- **Mới:** Ra mắt **Kệ sách cuộn ngang theo Thể loại** phong cách Apple Books với **9 Kệ thể loại chuẩn** (hỗ trợ tạo thêm Kệ riêng, ẩn kệ trống, `Chưa phân loại` xếp cuối cùng), kèm nút **Xem tất cả >** mở lưới dọc đầy đủ và tiêu đề nhóm thoáng mắt cho chế độ Danh sách.
- **Mới:** **Tự động phân loại thể loại 3 tầng** ngay khi nhập sách và qua nút **Tự phân loại sách chưa có kệ** (quét Metadata/Thư mục 0 ms → Từ điển từ khóa Việt/Anh theo nội dung mở đầu → Tùy chọn AI Gemini gộp tối đa 25 cuốn/lượt), khóa an toàn không bao giờ ghi đè thể loại bạn đã tự chọn bằng tay.
- **Mới:** Nâng cấp menu **Sắp xếp** với mặc định **Thể loại (Gom theo kệ)** cho chế độ Lưới và **Tiến độ đọc 2 chiều thông minh** (bấm lần 1 xếp `↓ Cao → Thấp`, bấm lần 2 đảo ngay `↑ Thấp → Cao`).
- **Cải thiện:** Làm sạch hoàn toàn mặt bìa sách (gỡ hình tròn `%` và nút `⋮` che chữ, thay bằng **thanh tiến độ siêu mảnh sát mép dưới** khi đã đọc > 0%) và chuyển sang **nhấn giữ bìa sách** để mở bảng thao tác nhanh (Đổi thể loại / Tạo kệ mới, Tải Audio, Đánh dấu trạng thái, Xóa sách).

## v2.43.0 — Audiobook Studio, Thu hoạch Quota 15:00 & Kiendle Pro Ed25519
- **Mới:** Ra mắt tab **Sách nói (Audiobook Studio)** với **Hàng đợi tải đa chương** chạy nền bền bỉ (chọn chương lẻ, dải chương `Từ X → Y` hoặc tải N chương tiếp theo), hỗ trợ **Gemini 3.8 TTS**, **Edge TTS** miễn phí, tái sử dụng 100% cache sẵn có và tự nhận bản dịch tiếng Việt.
- **Mới:** **Nghe ngay chương đã tải xong** trong khi các chương kế tiếp vẫn đang tải ngầm; **Thư viện Sách nói Offline** gom theo từng đầu sách (ảnh bìa, số chương, thời lượng, dung lượng MB), hỗ trợ **Phát liên tục kiểu Podcast**, **Xuất MP3/M4B** và xóa audio riêng từng sách (miễn trừ giới hạn cache 80 MB).
- **Mới (Pro):** **Sổ cái Quota từng Key** chuẩn múi giờ `America/Los_Angeles` (tự ngủ đông key 429 tới sau mốc reset 5 phút) và **Tự động thu hoạch Quota dư trước giờ Reset** (15:00 mùa đông / 14:00 mùa hè) qua Wi-Fi khi pin > 20% hoặc đang sạc, tùy chọn chừa lại X lượt dự phòng.
- **Mới (Pro):** **Tự động tải gối đầu N chương kế tiếp** khi nghe xong 1 chương và tùy chọn **Tự xóa audio chương đã nghe sau 24 giờ**.
- **Nâng cấp:** Hoàn thiện hệ thống bản quyền **Kiendle Pro Ed25519 Offline** (mã gọn `KDL1-...`, dán 1 chạm, đổi/xóa mã, bảng so sánh Free vs Pro); bản Free tải offline thủ công tối đa 3 chương lẻ/ngày.

## v2.42.0 — Xuất file MP3 (LAME) & Audiobook M4B kèm ảnh bìa (Pro)
- **Mới (Pro):** Xuất sách nói chuẩn **`.mp3`** tương thích USB ô tô, loa thẻ nhớ và mọi máy nghe nhạc — ghép trực tiếp nguồn **Edge TTS** không nén lại và hỗ trợ mã hóa **LAME MP3** (64 / 96 / 128 kbps CBR) cho **Gemini 3.8**.
- **Mới (Pro):** Xuất nhanh **`.m4a`** và gộp nhiều chương thành 1 tệp Audiobook **`.m4b`** có 0,8 giây nghỉ giữa chương cùng bảng mục lục chương (Chapter Markers).
- **Mới (Pro):** Tự động nhúng **ảnh bìa sách** và đầy đủ thẻ **ID3v2 / MP4** (Tên sách, Tên chương, Tác giả, Số thứ tự chương), lưu gọn vào `Music/Kiendle/<Tên Sách>/`.
- **Mới:** Tích hợp hệ thống kích hoạt **Kiendle Pro** xác thực ngoại tuyến ngay trong ứng dụng.
- **Cải thiện:** Tối ưu dung lượng và tăng cường bảo vệ bản phát hành chính thức.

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
