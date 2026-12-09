# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head

Ban đầu:

```text
mine:   ZM001 -> ZM002 -> ZM003(1) -> None
shared: ZM003(2) -> ZM004 -> ZM005 -> None
```

Sau lệnh nối trực tiếp:

```text
mine:   ZM001 -> ZM002 -> ZM003(1) -> ZM003(2) -> ZM004 -> ZM005 -> None
shared:                 ZM003(2) -> ZM004 -> ZM005 -> None
```

Node ZM003(2), ZM004 và ZM005 thuộc chuỗi node mà cả hai danh sách cùng truy cập được. Chúng không được sao chép thành node mới.

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?

Sau khi nối, mine và shared cùng truy cập phần chuỗi bắt đầu từ ZM003(2). Khi shared.add_last("ZM006") nối ZM006 sau node cuối ZM005, chuỗi dùng chung được kéo dài. Vì vậy duyệt mine cũng thấy ZM006.

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?

mine.tail vẫn trỏ đến node ZM003(1), tức node cuối của mine trước khi nối, chứ không phải ZM005.

Nếu gọi mine.add_last("ZM007"), phương thức sẽ gán mine.tail.next thành node ZM007. Liên kết cũ từ ZM003(1) đến ZM003(2) bị ghi đè. Khi đó:

```text
mine:   ZM001 -> ZM002 -> ZM003(1) -> ZM007 -> None
shared: ZM003(2) -> ZM004 -> ZM005 -> ZM006 -> None
```

Các node ZM003(2), ZM004, ZM005 và ZM006 không còn truy cập được khi duyệt mine, nhưng shared vẫn giữ nguyên chuỗi của nó.

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập

Duyệt từng node của source, lấy mã bài và gọi target.add_last(code) nếu cần thêm. add_last() tạo một node mới, không dùng lại node của source. Nhờ vậy hai danh sách độc lập.

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm

Dùng target.find(code). Nếu kết quả là None, bài chưa có trong target. Chỉ sau khi gọi target.add_last(code) thành công mới tăng biến đếm số bài được thêm.

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?

Khi target rỗng, target.tail là None. Vì vậy biểu thức target.tail.next gây AttributeError.

Cách mới không cần xử lý riêng. target.add_last() đã kiểm tra head rỗng và tự gán cả head lẫn tail cho node đầu tiên.

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất

Gọi n là số node ban đầu của target và m là số node của source.

Ta duyệt source m lần. Mỗi lần gọi find() có thể phải duyệt tối đa n + m node của target (bao gồm các node đã được thêm trước đó). add_last() tốn O(1).

Tổng độ phức tạp thời gian là O(m(n + m)). Phần tốn nhất là tìm kiếm bằng find(). Bộ nhớ phụ thêm là O(1), không tính các node mới được thêm vào target.

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?

Nối trực tiếp có thể chấp nhận khi thực hiện thao tác chuyển quyền sở hữu toàn bộ chuỗi node, không cần giữ hai danh sách độc lập, không cần loại trùng và không tiếp tục sử dụng source như một danh sách riêng. Khi đó vẫn phải cập nhật đúng tail và size, đồng thời xử lý target rỗng.
