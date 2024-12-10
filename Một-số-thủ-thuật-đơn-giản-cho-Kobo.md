# Một số thủ thuật đơn giản cho Kobo 

Hầu hết là các tính năng ẩn hoặc đang thử nghiệm, chỉ cần kích hoạt và không phải "hack" hay sửa file hệ thống.

## Bật các tính năng ẩn

Chỉnh sửa file **.kobo/Kobo/Kobo eReader.conf**, thêm những code được chia sẻ vào nhóm được đánh dấu, ví dụ `[FeatureSettings]`. Nếu không có thì tạo mới.

### Screenshot

```yaml
[FeatureSettings]
Screenshots=true
```

Sau đó khi nhấn nút nguồn sẽ kích hoạt chụp màn hình thay vì sleep như bình thường. Chỉ nên bật nếu bạn có dùng Sleep Cover.

### Chế độ màn hình ngang

```yaml
[DeveloperSettings]
ForceAllowLandscape=true
```

Tùy chỉnh này sẽ bật một nút xoay màn hình ở trang **Home**, tuy nhiên chỉ có 2 hướng.

### Ẩn Kobo Store

```yaml
[ApplicationPreferences]
SideloadedMode=true
```

Tùy chọn này sẽ hữu ích cho những bạn không hoặc ít mua sách trên Store. Tài khoản Kobo sẽ không còn bắt buộc, không đồng bộ hóa. Màn hình chính được thay thế bằng **My Books**. Biểu tượng **Discover** được thay thế bằng **Activity**.

_Còn khá nhiều tùy chỉnh có thể thực hiện bằng cách chỉnh sửa **Kobo eReader.conf** nhưng không phải tất cả đều có ích, hầu hết đã có trong cài đặt của Kobo. Xem thêm [tại đây](https://wiki.mobileread.com/wiki/Kobo_Configuration_Options), lưu ý cột **Status** nên là WORKING._

## Screensaver - đổi hình nền ngẫu nhiên khi sleep

1. Trong thư mục **.kobo**, tạo một thư mục có tên **screensaver**.
1. Chép hình nền vào thư mục vừa tạo, lưu ý:
    - Định dạng ảnh phải là **PNG**.
    - Tỉ lệ ảnh nên là **3:4** để hiển thị toàn màn hình.
    - Kích thước ảnh nên dùng _(px)_: 500x675, 600×800, 768×1024, 1080×1440, 1264x1680
1. Ngắt kết nối với máy tính.
1. Cài đặt **Settings > Energy saving and privacy**, bật các mục:
    - Show current read
    - Show book covers full screen

## Thêm font tùy chỉnh

Tạo một thư mục **fonts** trong thư mục gốc của Kobo và chép font cần vào đó.

1. Định dạng font phải là TTF/OTF.
1. Nên có đủ 4 kiểu thường, đậm, nghiêng, đậm-nghiêng. Ví dụ với font `Linux Libertine`: 
    - Linux Libertine.ttf (hoặc Linux Libertine-Regular.ttf)
    - Linux Libertine-Italic.ttf
    - Linux Libertine-Bold.ttf
    - Linux Libertine-BoldItalic.ttf
1. Tên file phải kết thúc với `-Bold`, `-Italic`, `-BoldItalic`, hoặc `b`, `i`, `z` tương ứng.

Quy tắc nhiêu khê là thế, nhưng lại rất dễ dàng tải các font thừa tiêu chuẩn từ [Google Fonts](https://fonts.google.com/?stylecount=4&lang=vi_Latn&script=Latn).

## Chuyển đổi định dạng kepub

Kobo có thể đọc file `.epub`, tuy nhiên bạn nên chuyển sang định dạng cho Kobo bằng công cụ **Kepubify** web [tại đây](https://pgaskin.net/kepubify/try/). Hoặc, tải xuống ứng dụng để có hiệu suất tốt hơn [tại đây](https://pgaskin.net/kepubify/dl/).

Một số lợi ích từ việc chuyển đổi này:

* Thống kê thời gian đọc sách chi tiết.
* Hiệu suất tốt hơn ở các thao tác chuyển trang, đánh dấu, đổi font chữ, ...
* Tính năng chuyển trang nhanh bằng cách chạm giữ góc cạnh dưới màn hình.
* Hỗ trợ các tính năng của EPUB 3 như dàn trang, công thức toán học, HTML5, chú thích chân trang, ...

## Nghe mp3

Tính năng này chỉ áp dụng cho các máy có chức năng nghe audiobook như: Kobo Clara 2E, Kobo Sage, Kobo Libra 2, Kobo Elipsa, Kobo Elipsa 2E.

Ngoài việc mua audiobook từ Kobo Store, bạn có thể tự tạo danh sách phát cho mình bằng cách:

1. Chép các file `.mp3` vào chung một folder
2. Nén folder dưới định dạng `.zip`
3. Đổi đuôi `.zip` thành `.mp3z`

_**Lưu ý**: Kobo không thể vừa mở audio vừa đọc sách nên tính năng này chỉ thích hợp để nghe đọc truyện, podcast hơn là thưởng thức nhạc._
