# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập thêm (dùng danh sách books kiểu list) | In từng đầu sách theo dạng STT. Mã | Tên sách | tồn SL | Giáđ và dòng cuối: Tổng: a đầu sách, b cuốn, trị giá cđ | Nếu danh sách books rỗng thì in: Kho sách đang trống. |
| 2 | Mã sách (str); nếu mã đã có nhập thêm số lượng (str chuyển sang int); nếu mã mới nhập tên sách (str), giá bán (str chuyển sang int), số lượng (str chuyển sang int) | Mã đã có: in Mã đã có: Tên (tồn SL). rồi cộng dồn và in Đã cộng thêm sách. Tồn mới: SL mới. Mã mới: thêm vào cuối kho và in Đã thêm sách mới MÃ. Kho có a đầu sách. | Mã trống: Lỗi: Mã sách không được để trống. Tên trống: Lỗi: Tên sách không được để trống. Giá bán sai (không phải số nguyên dương): Lỗi: Giá bán phải là số nguyên dương. Số lượng sai (0, số âm, số thực, chữ, rỗng): Lỗi: Số lượng phải là số nguyên dương |
| 3 | Mã sách (str) và số lượng bán (str chuyển sang int) | Trừ số lượng bán khỏi tồn kho và in: Đã bán. Tên sách còn SL cuốn. (bán hết tồn thì còn 0 cuốn) | Mã không có trong kho: Lỗi: Mã sách MÃ không có trong kho. Số lượng bán sai: Lỗi: Số lượng phải là số nguyên dương. Bán vượt quá số tồn: Lỗi: Không đủ sách: còn n cuốn |
| 4 | Không cần nhập thêm (dùng danh sách books kiểu list) | In dòng Top 3 sách tồn nhiều nhất: và tối đa 3 đầu sách tồn nhiều nhất kèm STT (tồn bằng nhau giữ thứ tự trong kho, không đổi thứ tự kho gốc) | Nếu danh sách books rỗng thì in: Kho sách đang trống. |
| Menu và chức năng 5 | Lựa chọn chức năng (str) | Chọn 1 đến 4 gọi chức năng tương ứng; chọn 5 in: Đã đóng sổ kho. Hẹn gặp lại! và kết thúc chương trình | Nhập sai (chữ, số ngoài 1 đến 5, số thập phân, bấm Enter rỗng): in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và lặp lại menu |

## 2. Luồng chương trình

```text
Bước 1: Khởi tạo danh sách kho ban đầu books = make_books()
Bước 2: Bắt đầu vòng lặp vô hạn của chương trình:
    - Hiển thị menu gồm 5 chức năng
    - Đọc lựa chọn từ người dùng và bỏ khoảng trắng hai đầu
    - Nếu lựa chọn là "1":
        Gọi show_books(books):
            Nếu books rỗng thì in "Kho sách đang trống."
            Ngược lại in từng đầu sách kèm số thứ tự từ 1, gọi stock_summary(books) và in dòng tổng
    - Nếu lựa chọn là "2":
        Gọi receive_menu(books):
            Nhập mã sách và kiểm tra bằng find_book(books, mã)
            Nếu mã đã tồn tại trong kho:
                In "Mã đã có: <tên sách> (tồn <số tồn>)."
                Nhập số lượng nhập thêm và gọi add_stock(sách, số lượng)
                Nếu hợp lệ in "Đã cộng thêm sách. Tồn mới: <tồn mới>."
                Nếu ValueError in "Lỗi: <thông báo lỗi>"
            Nếu mã chưa có trong kho:
                Nhập tên sách, giá bán, số lượng nhập và gọi add_book(books, mã, tên, giá, số lượng)
                Nếu hợp lệ in "Đã thêm sách mới <MÃ>. Kho có <số đầu sách> đầu sách."
                Nếu ValueError in "Lỗi: <thông báo lỗi>"
    - Nếu lựa chọn là "3":
        Gọi sell_menu(books):
            Nhập mã sách và số lượng bán
            Gọi sell_book(books, mã, số lượng)
            Nếu hợp lệ in "Đã bán. <tên sách> còn <tồn mới> cuốn."
            Nếu ValueError in "Lỗi: <thông báo lỗi>"
    - Nếu lựa chọn là "4":
        Gọi top_menu(books):
            Nếu books rỗng thì in "Kho sách đang trống."
            Ngược lại gọi top_stock(books, 3), in tiêu đề và danh sách top kèm số thứ tự
    - Nếu lựa chọn là "5":
        In "Đã đóng sổ kho. Hẹn gặp lại!" và thoát vòng lặp
    - Trường hợp khác:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và quay lại đầu vòng lặp
```

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- **Vì sao không sắp xếp thẳng trên danh sách kho:** Danh sách `books` lưu thứ tự nhập kho gốc của các đầu sách, và đề bài yêu cầu khi hai đầu sách có số tồn bằng nhau thì ưu tiên cuốn đứng trước trong kho, đồng thời thứ tự của kho không được thay đổi sau khi xem top. Nếu gọi phương thức sắp xếp trực tiếp trên `books` (như `books.sort()`), thứ tự các đầu sách trong kho gốc sẽ bị đảo lộn vĩnh viễn và làm sai quy tắc ưu tiên ở các lần tra cứu sau.
- **Cách thực hiện và bộ nhớ phụ:** Sử dụng hàm `sorted(books, key=lambda book: book[2], reverse=True)` rồi lấy lát cắt `[:k]`. Vì thuật toán sắp xếp Timsort của Python có tính ổn định (stable), các sách có cùng số tồn sẽ tự động giữ nguyên thứ tự xuất hiện ban đầu trong `books`, và `sorted` trả về một danh sách mới nên danh sách `books` gốc hoàn toàn giữ nguyên.
- **Độ phức tạp bộ nhớ phụ:** Cách này tạo ra một danh sách bản sao gồm `n` tham chiếu đầu sách để sắp xếp và một danh sách kết quả tối đa `k` phần tử (với `k = 3`), nên tốn thêm bộ nhớ phụ là `O(n)` theo số đầu sách `n`.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách | O(n) | Duyệt qua toàn bộ n đầu sách trong kho để in từng dòng và tính tổng số cuốn cùng tổng giá trị tồn. |
| 2. Nhập sách | O(n) | Tìm kiếm mã sách theo kiểu tuyến tính qua tối đa n đầu sách để kiểm tra sách đã có hay chưa trước khi cộng tồn hoặc thêm mới vào cuối kho. |
| 3. Bán sách | O(n) | Duyệt tuyến tính qua tối đa n đầu sách để tìm đúng mã sách cần bán rồi kiểm tra và trừ số tồn. |
| 4. Top 3 sách tồn nhiều nhất | O(n log n) | Tạo bản sao và sắp xếp danh sách gồm n đầu sách theo số lượng tồn giảm dần bằng hàm sorted trước khi lấy 3 phần tử đầu. |