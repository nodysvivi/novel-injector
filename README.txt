# Novel Injector

Novel Injector là một tiện ích mở rộng của bên thứ ba cho SillyTavern, được sử dụng để sắp xếp tiểu thuyết dài thành cốt truyện, nhân vật, giai đoạn, thiết lập thế giới, hướng dẫn văn phong và chỉ mục vector có thể chèn. Mục tiêu của nó không phải là viết kịch bản thay cho AI, mà là khi gửi tin nhắn sẽ đưa các tài liệu nguyên tác cần thiết hiện tại vào ngữ cảnh, giúp việc viết tiếp bám sát dòng thời gian nguyên tác, mối quan hệ nhân vật, quy tắc thế giới và vị trí cốt truyện hiện tại một cách ổn định hơn.

## Khả năng chính

- Tải lên tiểu thuyết `.txt` và chia nhỏ theo kích thước.
- Gọi API dọn dẹp để nén văn bản chính, và trích xuất nút cốt truyện, thiết lập nhân vật, danh xưng nhân vật, thời gian địa điểm và liên kết tuyến truyện phụ.
- Phân chia cốt truyện thành các giai đoạn, bật/tắt chèn theo giai đoạn.
- Tạo chỉ mục vector Embedding cho giai đoạn được chỉ định, và truy xuất các đoạn nguyên tác liên quan theo ngữ nghĩa của cuộc trò chuyện gần nhất.
- Đối với giai đoạn chưa vector hóa, trực tiếp chèn nút cốt truyện hoặc nén văn bản gốc.
- Quản lý thiết lập nhân vật, hỗ trợ bật/tắt chèn nhân vật, thêm nhân vật thủ công, AI cập nhật thiết lập nhân vật theo thời gian thực hàng loạt hoặc đơn lẻ.
- Hỗ trợ chế độ prompt toàn cục: không sử dụng, theo preset của Tavern, sử dụng prompt tích hợp sẵn của plugin.
- Hỗ trợ "nhân vật đại diện của người dùng", thay thế nhân vật được chọn và danh xưng đã chọn thành `<user>` ở lớp chèn.
- Hỗ trợ tạo, chỉnh sửa, bật/tắt phân loại thiết lập thế giới.
- Hỗ trợ tạo hướng dẫn văn phong, tạo mẫu thủ công, tạo và chèn phân đoạn được chỉ định.
- Hỗ trợ "chế độ xuyên thư", quản lý nút hiện tại, lưu trữ tiến độ, suy luận hướng hành động tiếp theo trên trang cốt truyện.
- Hỗ trợ chủ đề phối màu giao diện, người dùng có thể điều chỉnh màu chính, màu phụ, nhấn mạnh, cảnh báo, nền và màu chữ thông qua bộ chọn màu hoặc hộp văn bản hex, cũng có thể nhập, xuất và lưu chủ đề.
- Hỗ trợ bản ghi nhanh thư viện tiểu thuyết, nhập xuất ZIP, nhập JSON phiên bản cũ, xóa bộ nhớ cache vector và xóa toàn bộ.

## Cài đặt

### Thông qua trình cài đặt tiện ích mở rộng SillyTavern

Điền vào mục cài đặt tiện ích mở rộng của bên thứ ba trong SillyTavern:

```text
https://github.com/ZZZa-o/novel-injector
```

Sau khi cài đặt, làm mới SillyTavern, nhấp vào biểu tượng cuốn sách ở trên cùng để mở bảng plugin.

### Cài đặt thủ công

Đặt thư mục kho lưu trữ này vào thư mục tiện ích mở rộng của bên thứ ba của SillyTavern:

```text
SillyTavern/public/scripts/extensions/third-party/novel-injector
```

Thư mục nên bao gồm:

```text
manifest.json
index.js
template.html
style.css
lib/
README.md
```

Sau khi làm mới hoặc khởi động lại SillyTavern, mở plugin trong nút tiện ích mở rộng ở trên cùng.

## Cấu trúc trang

Điều hướng dưới cùng của plugin bao gồm năm trang:

| Trang | Tác dụng |
|---|---|
| Xử lý | Tải lên tiểu thuyết, dọn dẹp và nén, tạo văn phong, vector hóa, cấu hình tham số chèn |
| Cốt truyện | Phân tích độ lệch văn bản trước, chế độ xuyên thư, thiết lập thế giới, nút cốt truyện quan trọng, phân chia giai đoạn |
| Nhân vật | Nhân vật đại diện của người dùng, thiết lập nhân vật, bật/tắt nhân vật, AI cập nhật thiết lập nhân vật |
| Giai đoạn | Công tắc giai đoạn, tạo tóm tắt giai đoạn, chế độ chèn giai đoạn chưa vector hóa, prompt diễn xuất nhân vật |
| Cài đặt | Công tắc tổng của plugin, prompt toàn cục, phối màu giao diện, thư viện tiểu thuyết, nhập xuất, xóa bộ nhớ cache |

## Bắt đầu nhanh

1. Tải lên tiểu thuyết `.txt` trên trang "Xử lý".
2. Cấu hình API dọn dẹp: URL, Key, mô hình, hết thời gian, giới hạn tốc độ, bật đầu ra dạng luồng khi cần thiết.
3. Nhấp vào "Bắt đầu dọn dẹp tự động". Việc dọn dẹp sẽ lần lượt tạo nén văn bản chính và siêu dữ liệu có cấu trúc theo từng phân đoạn.
4. Đến trang "Cốt truyện" để kiểm tra dòng thời gian, tuyến truyện chính, tuyến truyện phụ và bước ngoặt quan trọng.
5. Mở "Phân chia giai đoạn" trên trang cốt truyện, phân bổ nút thủ công hoặc tự động phân chia theo bước ngoặt.
6. Chọn giai đoạn trong bảng vector hóa trên trang "Xử lý" và bắt đầu vector hóa.
7. Bật các giai đoạn cần tham gia chèn trên trang "Giai đoạn".
8. Gửi tin nhắn trong cuộc trò chuyện thông thường, plugin sẽ chèn cốt truyện, nhân vật, thiết lập thế giới, văn phong và nội dung truy xuất vector theo cấu hình.
9. Khi cần lối chơi xuyên thư, bật chế độ xuyên thư trên trang "Cốt truyện", và quản lý tiến độ nút trong thanh trạng thái văn bản hoặc cửa sổ bật lên.

## Cấu hình API

Plugin sử dụng hai loại giao diện tương thích OpenAI.

| Cấu hình | Mục đích | Bắt buộc không |
|---|---|---|
| API dọn dẹp | Dọn dẹp và nén tiểu thuyết, trích xuất cốt truyện/nhân vật, tạo thiết lập thế giới, tạo văn phong, phân tích độ lệch, suy luận xuyên thư | Bắt buộc |
| API Embedding | Vector hóa giai đoạn, truy xuất ngữ nghĩa khi trò chuyện | Tùy chọn |

API dọn dẹp hỗ trợ lấy danh sách mô hình, đầu ra dạng luồng, cài đặt hết thời gian và giới hạn số lượng yêu cầu mỗi phút. API Embedding hỗ trợ lấy danh sách mô hình và giới hạn tốc độ độc lập.

Có thể sử dụng plugin mà không cần vector hóa. Giai đoạn chưa vector hóa sẽ theo cài đặt trang "Giai đoạn", trực tiếp chèn nút cốt truyện hoặc nén văn bản gốc.

### Chế độ prompt toàn cục

"Prompt toàn cục" trên trang cài đặt cung cấp ba chế độ:

- Không sử dụng: Tác vụ nền chỉ gửi prompt tác vụ hiện tại của plugin.
- Theo preset của Tavern: Đọc cấu trúc preset chính hiện tại của SillyTavern, để các tác vụ nền như dọn dẹp, văn phong, thiết lập nhân vật theo thời gian thực, thiết lập thế giới tiếp tục sử dụng phong cách preset của Tavern; yêu cầu thực tế vẫn sử dụng URL, Key và mô hình API dọn dẹp được cấu hình trong plugin.
- Prompt tích hợp sẵn: Hiển thị hai hộp văn bản prompt toàn cục tích hợp sẵn của plugin, do plugin trực tiếp thêm vào tác vụ nền.

Khi theo preset của Tavern, plugin sẽ đánh dấu thêm yêu cầu này là tác vụ công cụ nền của Novel Injector, không phải RP, viết tiếp hoặc thúc đẩy cốt truyện tiền cảnh, cố gắng tránh can thiệp vào thẻ nhân vật mà người dùng đang chơi hiện tại.

## Dọn dẹp và nén

Việc dọn dẹp sẽ chuyển đổi mỗi phân đoạn tiểu thuyết thành hai phần:

1. Nén văn bản chính: Giữ lại cốt truyện quan trọng, mối quan hệ nhân vật, thời gian địa điểm, nhân quả và bước ngoặt theo trình tự thời gian.
2. `<ni_meta>`: Siêu dữ liệu có cấu trúc.

Siêu dữ liệu dọn dẹp hiện tại bao gồm:

```json
{
  "characters": [],
  "character_aliases": [],
  "plots": []
}
```

### characters

Chỉ ghi lại nhân vật xuất hiện lần đầu trong đoạn này. Trường dữ liệu bao gồm:

- `name`
- `role`
- `identity`
- `appearance`
- `gender`
- `personality`
- `relations`

Thiết lập nhân vật dựa trên bản ghi xuất hiện lần đầu. Các phân đoạn tiếp theo sẽ không ghi đè các trường dữ liệu thiết lập nhân vật của nhân vật đã tồn tại, tránh việc nhân vật trưởng thành, đổi tên hoặc thay đổi trạng thái làm ô nhiễm thiết lập nhân vật ban đầu.

### character_aliases

Được sử dụng để thu thập danh xưng nhân vật, không hiển thị trên trang thiết lập nhân vật. Trường dữ liệu bao gồm:

- `character_name`: Nhân vật thuộc về danh xưng.
- `text`: Danh xưng xuất hiện trong nguyên tác.
- `kind`: `primary`, `nickname`, `alias`, `stage_name`, `title`.
- `note`: Giải thích ngắn gọn.

Loại có thể thu thập: Tên chính thức, biệt danh thường dùng, biệt danh, tên theo giai đoạn, danh xưng thân phận. Tên theo giai đoạn ví dụ như đổi tên sau khi lớn lên, `kind` nên là `stage_name`. Danh xưng thân phận như "Thiếu gia", "Điện hạ", "Sư huynh" sẽ được ghi lại là `title`, nhưng sẽ không tự động hiển thị trong văn bản thiết lập nhân vật.

Những danh xưng này sẽ được lưu ẩn vào trường dữ liệu `aliases` của đối tượng nhân vật, và làm ứng viên có thể chọn trong chức năng "nhân vật đại diện của người dùng".

### plots

Trường dữ liệu nút cốt truyện bao gồm:

- `type`: `main`, `sub`, `pivot`.
- `title`
- `body`
- `sub_notes`
- `branch_links`
- `time`
- `location`
- `chunk_index`

`main` và `pivot` có thể liên kết nút `sub` thông qua `branch_links`. Trang cốt truyện cũng cung cấp nút sửa chữa liên kết AI, cũng như khả năng chọn thủ công cốt truyện liên kết khi chỉnh sửa tuyến truyện phụ.

## Trang cốt truyện

Trang cốt truyện bao gồm bốn chức năng chính.

### Phân tích độ lệch văn bản trước

Gọi API dọn dẹp, so sánh đoạn chat hiện tại với nội dung tham khảo gốc của giai đoạn đang kích hoạt, xuất điểm số độ lệch và tóm tắt về cốt truyện chính, hành vi nhân vật, thông tin địa điểm, độ hoàn chỉnh của tuyến truyện phụ, v.v., và sắp xếp các ràng buộc "độ lệch hiện tại" sẽ ảnh hưởng đến hướng đi tiếp theo. Nếu đã có độ lệch hiện tại, nhấp lại sẽ cập nhật độ lệch cũ dưới dạng hồ sơ thực tế nhánh, thay vì chỉ ghi đè lại theo văn bản gần nhất.

Khả năng khả dụng:

- Prompt phân tích độ lệch có thể được chỉnh sửa thông qua nút bên phải dòng tiêu đề, và có thể khôi phục mặc định.
- Khi chưa tạo hoặc chưa lưu độ lệch hiện tại, khu vực "Độ lệch hiện tại" không hiển thị.
- Khi đã có độ lệch hiện tại, nút hiển thị "Cập nhật độ lệch hiện tại"; các sự thật cứng như cái chết, lộ thân phận, rạn nứt mối quan hệ trong độ lệch cũ sẽ không bị loại bỏ do văn bản gần nhất không đề cập đến.
- Sau khi tạo độ lệch hiện tại, chỉ hiển thị dòng tiêu đề "Độ lệch hiện tại", văn bản mặc định được thu gọn; nhấp vào dòng tiêu đề có thể mở rộng để chỉnh sửa.
- Văn bản độ lệch hiện tại có thể được sửa đổi trực tiếp, sau khi sửa đổi sẽ tự động lưu vào tiểu thuyết hiện tại, không cần cập nhật thủ công trong thư viện tiểu thuyết.
- Khi độ lệch hiện tại không trống, nó sẽ đi vào ngữ cảnh theo cài đặt "Chèn độ lệch", được sử dụng để thừa nhận các sự thật mới đã được thiết lập, và tránh việc sau này buộc phải tái tạo các sự kiện nguyên tác đã bị lật đổ.

### Chế độ xuyên thư

Chế độ xuyên thư nằm trên trang cốt truyện, và xếp trước thiết lập thế giới. Nó sẽ quản lý trạng thái thúc đẩy xoay quanh nút cốt truyện hiện tại; nút cốt truyện chỉ là tham khảo nguyên tác, dùng để giải thích những gì đã xảy ra trong nguyên tác, có những mối quan hệ nhân vật, thời gian địa điểm và bối cảnh sự kiện nào, không phải là mục tiêu nhiệm vụ hoặc danh sách phải hoàn thành.

Khả năng khả dụng:

- Bật/tắt chế độ xuyên thư.
- Chọn thanh trạng thái hoặc cửa sổ bật lên để hiển thị tiến độ cốt truyện.
- Chọn trạng thái hoàn thành nút, nút đã hoàn thành sẽ được lưu trữ.
- Chèn prompt thúc đẩy hoặc prompt liên tục dựa trên nút hiện tại.
- Suy luận hướng hành động tiếp theo, và có thể nhấp để điền vào hộp nhập liệu.
- Tạm dừng/tiếp tục thúc đẩy nút.
- Chỉnh sửa prompt thúc đẩy, liên tục, tóm tắt, nhập vai, prompt suy luận phần sau.

Công tắc phụ trợ:

| Công tắc | Tác dụng |
|---|---|
| Truy xuất nhẹ | Trong chế độ xuyên nhanh, cắt truy xuất vector theo thời gian, tiêu đề và đoạn văn bản gốc của nút hiện tại, giảm việc cốt truyện tiếp theo đi vào ngữ cảnh sớm |
| Tóm tắt | Yêu cầu AI tạo thẻ `<ni_query>` không hiển thị với người dùng trong prompt thúc đẩy/liên tục, và tự động thêm `ni_query` vào thẻ tin nhắn truy xuất |
| Nhập vai | Thêm ranh giới thông tin, yêu cầu văn bản ưu tiên viết thông tin mà `<user>` đã nhận thức, được thông báo hoặc có thể suy luận hợp lý, tránh tiết lộ sớm tên, thân phận, mối quan hệ và bí mật chưa được công khai |

### Thiết lập thế giới

Thiết lập thế giới được quản lý theo phân loại. Phân loại mặc định đến từ phân loại thế giới quan tích hợp sẵn của plugin, có thể bật, tắt, chỉnh sửa, tạo lại từng loại, cũng có thể thêm phân loại mới.

Chức năng bao gồm:

- AI tạo tất cả.
- Tạo lại một loại.
- Chỉnh sửa thủ công nội dung phân loại.
- Bật/tắt chèn phân loại.
- Thêm danh mục tùy chỉnh.

Thiết lập thế giới có vị trí chèn, độ sâu và cấu hình vai trò tin nhắn độc lập.

### Cốt truyện quan trọng

Nút cốt truyện có bốn chế độ xem:

- Dòng thời gian
- Tuyến truyện chính
- Tuyến truyện phụ
- Bước ngoặt quan trọng

Thao tác khả dụng:

- Mở rộng/thu gọn nút.
- Thêm nút.
- Xóa nút.
- Chỉnh sửa nút.
- Sửa chữa liên kết tuyến truyện phụ.
- Chọn tuyến truyện chính hoặc cốt truyện bước ngoặt liên kết khi chỉnh sửa tuyến truyện phụ.
- Nhấp vào liên kết tuyến truyện phụ trên dòng thời gian để chuyển đến trang tuyến truyện phụ.

Trang cốt truyện cũng cung cấp bảng phân chia giai đoạn, có thể tạo giai đoạn mới, phân bổ nút, xem các nút chưa được phân bổ, và hỗ trợ tự động phân chia theo bước ngoặt.

## Trang nhân vật

### Nhân vật đại diện của người dùng

"Nhân vật đại diện của người dùng" nằm phía trên thiết lập nhân vật. Sau khi bật, plugin sẽ thay thế nhân vật được chọn và danh xưng đã chọn thành `<user>` ở lớp chèn. Khi tắt, plugin sẽ tự động chèn giải thích, nhấn mạnh `<user>` không phải là nhân vật nguyên tác, nhân vật chính và nhân vật phụ nguyên tác đều là NPC độc lập, cấm tự động ánh xạ các sự kiện cốt truyện nguyên tác vào `<user>`.

Đặc điểm:

- Danh sách nhân vật đến từ các nhân vật thu được sau khi dọn dẹp.
- Ứng viên danh xưng đến từ `character_aliases` được dọn dẹp và tên thật của nhân vật.
- Danh xưng hiển thị theo giai đoạn xuất hiện, ví dụ "Giai đoạn một", "Giai đoạn hai".
- Người dùng có thể thêm, chỉnh sửa, xóa danh xưng thủ công.
- Mỗi cửa sổ trò chuyện lưu trạng thái chọn danh xưng độc lập.
- Hỗ trợ "Đặt lại các mục đã chọn của cuộc trò chuyện này".
- Việc thay thế chỉ xảy ra ở lớp chèn, không sửa đổi văn bản gốc, không sửa đổi kết quả dọn dẹp, không sửa đổi dữ liệu vector.
- Không tương thích tên gốc và `<user>` ở lớp truy xuất, tránh việc AI hiểu hai cái này thành hai người.
- Khi thay thế sẽ bảo vệ nội dung bên trong thẻ `<...>`, tránh sửa nhầm các thẻ đã có.

Sau khi bật, plugin cũng sẽ chèn một giải thích ngắn, nói với AI: `<user>` thay thế vị trí cuộc đời của nhân vật nguyên tác được chọn trong nguyên tác. Tên nhân vật được chọn, tên danh mục tên được sắp xếp trong giai đoạn dọn dẹp và danh xưng loại tên đã chọn đều chỉ cùng một người; danh xưng thân phận/danh xưng lịch sự có thể giữ lại làm tên gọi, nhưng không được chỉ đến một NPC độc lập khác. Sau khi bật nhân vật đại diện của người dùng, giải thích "người dùng không phải là nhân vật nguyên tác" ở trạng thái tắt sẽ không được chèn nữa.

### Thiết lập nhân vật

Trang nhân vật được chia theo loại nhân vật: Nhân vật chính, Nhân vật phụ, Phản diện, Khác.

Thao tác khả dụng:

- Bật/tắt chèn từng nhân vật.
- Xem/ẩn thiết lập nhân vật gốc.
- Xem/ẩn AI cập nhật thiết lập nhân vật.
- Chỉnh sửa thủ công thông tin nhân vật.
- Thêm nhân vật thủ công.
- Xóa nhân vật.
- Bật/tắt tất cả theo phân loại hiện tại.
- Bật/tắt nhân vật hàng loạt theo giai đoạn xuất hiện lần đầu.
- Tự động ngủ: Khi bắt đầu giai đoạn, tự động tắt thiết lập nhân vật phụ không xuất hiện trong văn bản của giai đoạn này; giữ lại nhân vật chính và nhân vật đại diện của người dùng.
- AI cập nhật hàng loạt thiết lập nhân vật đã bật.
- Nhấp vào biểu tượng ánh sao sau tên nhân vật, cập nhật riêng thiết lập nhân vật theo thời gian thực của AI cho nhân vật đó.

Việc chèn nhân vật sẽ sử dụng thông tin thân phận, ngoại hình, tính cách, mối quan hệ, v.v. của nhân vật đã bật. `aliases` bị ẩn sẽ không hiển thị dưới dạng văn bản thiết lập nhân vật. Khi gửi cho mô hình, nhân vật không đại diện sẽ được đánh dấu là NPC độc lập; nhân vật được chọn làm nhân vật đại diện của người dùng sẽ được đánh dấu là tài liệu nhân vật của `<user>`, không còn được chèn dưới dạng NPC độc lập nữa.

Thiết lập nhân vật theo thời gian thực của AI sẽ được tạo kết hợp với nút cốt truyện nguyên tác và cuộc trò chuyện gần nhất, chỉ ghi vào `aiProfile` của nhân vật, sẽ không ghi đè thiết lập nhân vật gốc thu được từ việc dọn dẹp. Nếu mô hình trả về bị cắt bớt độ dài hoặc nội dung trả về không phải là JSON hợp lệ, plugin sẽ tự động thử lại 3 lần; nếu vẫn thất bại sẽ bật lên cửa sổ nhắc nhở nhân vật cụ thể và lý do thất bại.

## Trang giai đoạn

Trang giai đoạn được sử dụng để kiểm soát khoảng cốt truyện nào tham gia chèn.

Chức năng bao gồm:

- Bật/tắt từng giai đoạn.
- Bật tất cả/tắt tất cả.
- Hiển thị trạng thái vector hóa của mỗi giai đoạn.
- Tạo tiêu đề và tóm tắt giai đoạn.
- Chỉ tạo các giai đoạn thiếu tóm tắt.
- Chỉnh sửa prompt diễn xuất nhân vật.
- Tạm thời tắt chèn vector hóa.
- Chọn chế độ chèn của giai đoạn chưa vector hóa.

Chế độ chèn giai đoạn chưa vector hóa:

| Chế độ | Giải thích |
|---|---|
| Nút cốt truyện | Chèn tuyến truyện chính, tuyến truyện phụ, nút bước ngoặt của giai đoạn đó, tiết kiệm token |
| Nén văn bản gốc | Chèn nén văn bản chính đã dọn dẹp của giai đoạn đó, thông tin đầy đủ hơn nhưng tiêu thụ token cao hơn |

Khi chuyển sang chế độ nén văn bản gốc, plugin sẽ đọc `chunks.json` theo yêu cầu.

## Văn phong

Bảng văn phong nằm trên trang xử lý.

Hỗ trợ ba nguồn:

- Mẫu tự động: Trích xuất mẫu từ văn bản gốc đã tải lên.
- Mẫu thủ công: Người dùng dán văn bản mẫu.
- Phân đoạn được chỉ định: Chọn một phân đoạn tiểu thuyết làm mẫu.

Prompt văn phong có thể chỉnh sửa và khôi phục mặc định. Kết quả tạo có thể thu gọn/mở rộng, và có thể bật hoặc tắt chèn văn phong thông qua cài đặt chèn.

## Vector hóa và truy xuất

Vector hóa sẽ chia văn bản giai đoạn đã dọn dẹp thành các khối nhỏ, gọi API Embedding sau đó ghi vào IndexedDB của trình duyệt.

Cơ sở dữ liệu lưu trữ:

```text
NovelInjectorVectors
```

Mỗi khối vector được cách ly theo `novelKey` của tiểu thuyết, các tiểu thuyết khác nhau sẽ không bị trộn lẫn.

Cấu hình truy xuất bao gồm:

- `Top K`
- Ngưỡng độ tương tự
- Thẻ tin nhắn được trích xuất khi truy xuất
- Số lượng tin nhắn gần đây
- Vị trí chèn vector
- Độ sâu chèn vector
- Vai trò tin nhắn vector

Nếu một giai đoạn đã được vector hóa, khi trò chuyện sẽ sử dụng cuộc trò chuyện gần nhất để xây dựng truy vấn và truy xuất các đoạn liên quan. Nếu giai đoạn chưa vector hóa, thì trực tiếp chèn nút cốt truyện hoặc nén văn bản gốc theo cài đặt trang giai đoạn.

"Truy xuất nhẹ" của chế độ xuyên nhanh chỉ có hiệu lực khi chế độ xuyên nhanh được bật. Nó sẽ không vector hóa lại, cũng không sửa đổi dữ liệu văn bản gốc; plugin sẽ sử dụng thời gian, tiêu đề và đoạn văn bản gốc của nút hiện tại làm điểm neo, cố gắng cắt bỏ các đoạn tiếp theo rõ ràng muộn hơn nút hiện tại trước khi xuất nội dung truy xuất.

Bảng vector hóa cũng cung cấp:

- Chọn giai đoạn.
- Chọn tất cả/Bỏ chọn tất cả/Chỉ chưa vector hóa.
- Chẩn đoán vector, xem dữ liệu vector thực tế được lưu trong IndexedDB.
- Bổ sung vector.
- Xóa bộ nhớ cache vector của tiểu thuyết hiện tại.

## Cài đặt chèn

"Cài đặt chèn" trên trang xử lý có thể cấu hình riêng vị trí chèn, độ sâu và vai trò tin nhắn của các nội dung sau:

- Thiết lập nhân vật
- Cốt truyện giai đoạn
- Chèn độ lệch
- Truy xuất vector
- Thiết lập thế giới
- Hướng dẫn văn phong

Vị trí chèn tùy chọn bao gồm trước prompt chính, sau prompt chính, trong trò chuyện, v.v., hiệu ứng cụ thể phụ thuộc vào cơ chế prompt tiện ích mở rộng hiện tại của SillyTavern. Khi công tắc tổng của plugin tắt, sẽ dừng logic chèn chính và tạm thời tắt chế độ xuyên thư; nếu chế độ xuyên thư đang bật trước khi tắt, nó sẽ tự động khôi phục khi bật lại công tắc tổng của plugin.

## Phối màu giao diện

Trang cài đặt cung cấp bảng phối màu giao diện. Bảng mặc định được thu gọn, nhấp vào dòng tiêu đề có thể mở rộng hoặc thu gọn.

Các màu có thể cấu hình bao gồm:

- Màu chính.
- Màu phụ.
- Nhấn mạnh.
- Cảnh báo.
- Nền.
- Chữ.

Hộp thả xuống chủ đề hỗ trợ chủ đề tích hợp sẵn và chủ đề do người dùng tạo mới/nhập. Chủ đề tích hợp sẵn bao gồm phối màu mặc định, "Cuốn sổ mộng kẹo sao" và "Cuốn sổ mộng kẹo sao·Ban đêm"; phiên bản ban đêm có nền chuyển màu rõ ràng hơn và hiệu ứng kính thẻ.

Các nút thao tác chủ đề nằm ở bên phải hộp thả xuống chủ đề, theo thứ tự: Nhập, Xuất, Tạo mới, Xóa, Lưu. Sau khi người dùng sửa đổi màu trực tiếp trên bất kỳ chủ đề nào, sẽ không tự động tạo bản sao bổ sung; nhấp vào lưu sẽ ghi đè chủ đề hiện đang được chọn. Chủ đề tích hợp sẵn cũng có thể bị xóa.

Màu sắc có thể được chọn thông qua bộ chọn màu gốc của trình duyệt, hoặc nhập thủ công trong hộp văn bản hex bên cạnh. Hộp văn bản hỗ trợ nhập thông thường, sau khi nhập đầy đủ sẽ tự động hoàn thành thành định dạng `#RRGGBB` tiêu chuẩn.

Khi "Theo giao diện làm đẹp" được bật, nền plugin, màu chữ và hiệu ứng kính mờ sẽ theo chủ đề làm đẹp hiện tại của SillyTavern; khi tắt, nền và chữ của plugin sử dụng màu được chọn thủ công trong phối màu giao diện.

Khi "Xóa viền" được bật, sẽ ẩn hầu hết các viền ngoài và viền trang trí của plugin, phù hợp với người dùng thích giao diện gọn gàng hơn. Các điều khiển đầu vào cần nhận dạng ranh giới như hộp chọn, hộp thả xuống sẽ giữ lại viền màu chính yếu; viền thẻ tiểu thuyết trong thư viện tiểu thuyết cũng sẽ được giữ lại, thuận tiện cho việc phân biệt bản ghi nhanh.

Chữ trạng thái công tắc trong plugin được hiển thị thống nhất là "Bật/Tắt" liên kết với màu chính. Các yếu tố hình ảnh như dấu chấm dòng thời gian, thẻ được chọn, thẻ bước ngoặt, khối màu gáy sách sẽ tự động thay đổi theo màu cốt lõi của chủ đề.

## Thư viện tiểu thuyết, Nhập xuất và Dọn dẹp

Trang cài đặt cung cấp thư viện tiểu thuyết và chức năng sao lưu.

### Thư viện tiểu thuyết

Có thể lưu không gian làm việc hiện tại dưới dạng bản ghi nhanh. Bản ghi nhanh chứa thông tin chỉ mục như nút cốt truyện, thiết lập nhân vật, giai đoạn, thiết lập thế giới, văn phong, độ lệch hiện tại, trạng thái dọn dẹp, trạng thái vector. Dữ liệu nặng sẽ được chia nhỏ và ghi vào `user/files` của SillyTavern.

Hỗ trợ:

- Lưu bản ghi nhanh.
- Tải bản ghi nhanh.
- Cập nhật bản ghi nhanh.
- Đổi tên bản ghi nhanh.
- Xóa bản ghi nhanh và dữ liệu nặng tương ứng.

### Nhập xuất

Hỗ trợ xuất ZIP, nội dung bao gồm:

- `manifest.json`
- `settings.json`
- `chunks.jsonl`
- `vectors.bin`

Xuất sẽ không bao gồm `cleanKey` và `vecKey`.

Nhập hỗ trợ:

- ZIP phiên bản mới.
- JSON phiên bản cũ.

Nội dung nhập sẽ được thêm vào dưới dạng bản ghi nhanh thư viện tiểu thuyết mới, sẽ không trực tiếp ghi đè không gian làm việc hiện tại. Cần tải thủ công bản ghi nhanh đã nhập mới chuyển đổi tiểu thuyết hiện tại.

### Dọn dẹp

Hỗ trợ:

- Xóa bộ nhớ cache vector của tiểu thuyết hiện tại.
- Xóa toàn bộ dữ liệu.

Xóa toàn bộ dữ liệu sẽ xóa bộ nhớ cache vector của tiểu thuyết hiện tại, tệp dữ liệu nặng phía máy chủ, và xóa mục hiện tại trong thư viện tiểu thuyết. Sẽ xác nhận lần hai trước khi thao tác.

## Lưu trữ dữ liệu

| Dữ liệu | Vị trí lưu trữ |
|---|---|
| Cài đặt nhẹ, cấu hình API, chỉ mục thư viện tiểu thuyết, công tắc giai đoạn, chỉ mục phân loại thế giới | SillyTavern `extension_settings` |
| Nút cốt truyện, thiết lập nhân vật, danh xưng nhân vật, meta phân đoạn, trạng thái dọn dẹp, văn bản chính văn phong, độ lệch hiện tại | `*_core.json` trong `user/files` của SillyTavern |
| Nén văn bản chính đã dọn dẹp | `*_chunks.json` trong `user/files` của SillyTavern |
| Chỉ mục vector | IndexedDB của trình duyệt: `NovelInjectorVectors` |
| Tiến độ nút xuyên thư | Dữ liệu `ni_tb` trên tin nhắn đầu tiên của cuộc trò chuyện hiện tại |
| Trạng thái chọn danh xưng nhân vật đại diện của người dùng | `ni_user_sub.aliasStates` trên tin nhắn đầu tiên của cuộc trò chuyện hiện tại |

Tên tệp dữ liệu nặng phía máy chủ sử dụng bính âm và khóa ngẫu nhiên, ví dụ:

```text
ni_<bính âm tên bản ghi nhanh>_<khóa ngẫu nhiên>_core.json
ni_<bính âm tên bản ghi nhanh>_<khóa ngẫu nhiên>_chunks.json
```

Làm như vậy là để tương thích với giao diện tệp của SillyTavern và di chuyển qua nhiều thiết bị.

## Câu hỏi thường gặp

### Không vector hóa có dùng được không?

Được. Giai đoạn chưa vector hóa sẽ trực tiếp chèn nút cốt truyện hoặc nén văn bản gốc. Vector hóa chủ yếu được sử dụng để truy xuất chính xác hơn các đoạn liên quan trong tiểu thuyết dài.

### Sau khi sửa đổi giai đoạn có cần vector hóa lại không?

Cần. Sau khi phân chia giai đoạn thay đổi, trạng thái vector của các giai đoạn bị ảnh hưởng sẽ được đặt lại, cần chọn lại các giai đoạn này và vector hóa.

### Tại sao nhân vật đại diện của người dùng không tự động xuất hiện nhiều danh xưng?

Danh xưng đến từ `character_aliases` trong kết quả dọn dẹp. Kết quả dọn dẹp cũ không có trường dữ liệu này, cần dọn dẹp lại các phân đoạn liên quan mới xuất hiện. Danh xưng được thêm thủ công cũng có thể sử dụng ngay lập tức.

### Nhân vật đại diện của người dùng có ảnh hưởng đến vector hóa và truy xuất ngữ nghĩa không?

Không. Việc thay thế chỉ xảy ra ở lớp chèn, không sửa đổi văn bản dọn dẹp, nút cốt truyện, thiết lập nhân vật và dữ liệu vector, cũng không trộn lẫn tương thích tên gốc và `<user>` ở lớp truy xuất.

### Danh xưng nhân vật có hiển thị trên trang thiết lập nhân vật không?

Không. Danh xưng được lưu ẩn trong trường dữ liệu `aliases` của đối tượng nhân vật, chỉ được sử dụng cho chức năng nhân vật đại diện của người dùng.

### Tại sao tuyến truyện phụ có "cốt truyện liên kết"?

Tuyến truyện phụ có thể liên kết đến một tuyến truyện chính hoặc bước ngoặt quan trọng nào đó. Dòng thời gian sẽ hiển thị liên kết tuyến truyện phụ dựa trên điều này, cũng có thể sử dụng AI sửa chữa liên kết để tự động hoàn thành `branch_links`.

### Chế độ xuyên thư ở đâu?

Chế độ xuyên thư ở trang "Cốt truyện", nằm trước "Thiết lập thế giới". Thanh trạng thái hoặc cửa sổ bật lên trong văn bản được kiểm soát bởi cách hiển thị trong cài đặt xuyên thư.

### Nhập bản sao lưu có ghi đè tiểu thuyết hiện tại không?

Không. Nhập ZIP hoặc JSON cũ sẽ tạo một bản ghi nhanh thư viện tiểu thuyết mới. Chỉ sau khi tải thủ công bản ghi nhanh đó, không gian làm việc hiện tại mới chuyển đổi.

### Xuất có bao gồm API Key không?

Không. Logic xuất sẽ bỏ qua `cleanKey` và `vecKey`.

### Dọn dẹp thất bại phải làm sao?

Kiểm tra URL, Key, mô hình, hết thời gian và giới hạn tốc độ của API dọn dẹp. Sau khi một đoạn thất bại, có thể tạo riêng đoạn đó, cũng có thể sử dụng "Thử lại phân đoạn thất bại".

### Tại sao bảng điều khiển thấy AI thiết lập nhân vật theo thời gian thực, nhưng trang lại không hiển thị?

Nếu trong kết quả trả về của giao diện xuất hiện `finish_reason: "length"`, có nghĩa là đầu ra của mô hình bị cắt bớt, nội dung trả về không phải là JSON hoàn chỉnh, plugin sẽ không lưu thiết lập nhân vật bị cắt nửa. Hiện tại plugin sẽ tự động thử lại 3 lần; nếu vẫn thất bại, sẽ bật lên cửa sổ nhắc nhở nhân vật nào thất bại, cũng như lý do thất bại.

### Vector hóa thất bại phải làm sao?

Kiểm tra URL, Key và tên mô hình của API Embedding. Khi gặp giới hạn tốc độ, hãy giảm số lượng yêu cầu mỗi phút rồi thử lại. Cũng có thể sử dụng chẩn đoán vector để xác nhận dữ liệu thực tế được lưu trong IndexedDB.

## Cấu trúc tệp

```text
novel-injector/
├─ manifest.json
├─ index.js
├─ template.html
├─ style.css
├─ README.md
└─ lib/
   ├─ storage-utils.js
   ├─ pinyin-utils.js
   ├─ vector-utils.js
   ├─ zip-utils.js
   ├─ theme-editor.js
   └─ theme-utils.js
```

## Hướng dẫn tương thích

- Plugin phụ thuộc vào cơ chế tiện ích mở rộng của bên thứ ba của SillyTavern.
- API dọn dẹp sử dụng giao diện kiểu Chat Completions tương thích OpenAI.
- API Embedding sử dụng giao diện kiểu Embeddings tương thích OpenAI.
- Dữ liệu vector phụ thuộc vào IndexedDB của trình duyệt.
- Nếu giao diện prompt tiện ích mở rộng của SillyTavern thay đổi, hành vi vị trí và độ sâu chèn có thể cần được điều chỉnh đồng bộ.