# Phân tích và thiết kế: bỏ mọi bài của một ca sĩ

## 1. Input / Output

| Chức năng | Đầu vào | Trả về khi thực hiện bình thường | Trường hợp biên |
|---|---|---|---|
| `add_song(code, title, artist)` | Ba chuỗi: mã bài, tên bài, tên ca sĩ | Chuỗi thông báo `Đã thêm: MÃ - Tên bài - Ca Sĩ`; mã được bỏ khoảng trắng và viết hoa, tên bài bỏ khoảng trắng hai đầu, tên ca sĩ bỏ khoảng trắng rồi dùng `title()` | Danh sách rỗng: node mới là cả `head` và `tail`; nếu đã có bài, nối sau `tail`. Không thêm kiểm tra dữ liệu ngoài yêu cầu |
| `count_by_artist(artist)` | Chuỗi tên ca sĩ | Số nguyên là số node có tên ca sĩ khớp sau chuẩn hóa | Danh sách rỗng hoặc không có bài khớp trả về `0`; tên nhập khác hoa/thường hay có khoảng trắng đầu/cuối vẫn khớp |
| `remove_by_artist(artist)` | Chuỗi tên ca sĩ | Chuỗi `Đã bỏ k bài của Tên Ca Sĩ.` | Không có bài khớp trả `Không có bài nào của Tên Ca Sĩ.`; xóa đầu danh sách cập nhật `head`; xóa cuối cập nhật `tail`; xóa hết đặt cả `head`, `tail` thành `None` và `size` về `0` |
| `to_lines()` | Không có tham số ngoài `self` | List chuỗi được đánh số từ `1.`, giữ thứ tự liên kết | Danh sách rỗng trả về `[` `Danh sách phát đang trống.` `]` |

Mọi hàm nhận tên ca sĩ đều chuẩn hóa bằng `strip().title()`. Mỗi node lưu một chuỗi theo cấu trúc `MÃ_BÀI - TÊN_BÀI - CA_SĨ`, do đó tên ca sĩ được lấy bằng phần tử thứ ba khi `split(" - ")`.

## 2. Giải pháp cho `remove_by_artist`

- Duyệt với hai con trỏ: `current` là node đang xét và `previous` là node gần nhất được giữ lại. Lưu thêm `next_node` trước khi thay đổi liên kết.
- Khi gỡ `current`, chuyển liên kết từ `previous` (nếu có) sang `next_node`. Không chuyển `previous`, vì node kế tiếp cũng có thể cần gỡ.
- Sau khi gỡ, chuyển `current` tới `next_node` đã lưu để xét node kế tiếp đúng một lần. Nếu giữ node, cập nhật `previous = current` trước khi đi tiếp.
- Các node ở đầu được xử lý khi `previous is None`: cập nhật `head = next_node`. Cách này cũng xử lý nhiều node đầu liên tiếp.
- Nếu node bị gỡ là `tail`, cập nhật `tail = previous`. Sau vòng lặp, nếu danh sách rỗng thì đặt `tail = None`. Mỗi node bị gỡ làm `size` giảm một.

## 3. Chạy tay: bỏ các bài của Hoàng Lan

Ký hiệu `ZM001` là node chứa `ZM001 - Bình minh trên phố - Hoàng Lan` (tương tự các mã khác). `current` thể hiện node đang xét.

| Bước | `current` đang ở | Node đang xét | Gỡ hay giữ | Danh sách sau bước này |
|---|---|---|---|---|
| 1 | ZM001 | ZM001, Hoàng Lan | Gỡ; `head` chuyển sang ZM002 | ZM002 → ZM003 → ZM004 → ZM005 → ZM006 |
| 2 | ZM002 | ZM002, Hoàng Lan | Gỡ; `head` chuyển sang ZM003 | ZM003 → ZM004 → ZM005 → ZM006 |
| 3 | ZM003 | ZM003, Minh Khôi | Giữ; `previous` thành ZM003 | ZM003 → ZM004 → ZM005 → ZM006 |
| 4 | ZM004 | ZM004, Hoàng Lan | Gỡ; nối ZM003 tới ZM005 | ZM003 → ZM005 → ZM006 |
| 5 | ZM005 | ZM005, Thu An | Giữ; `previous` thành ZM005 | ZM003 → ZM005 → ZM006 |
| 6 | ZM006 | ZM006, Thu An | Giữ; `tail` là ZM006 | ZM003 → ZM005 → ZM006 |

Kết quả: còn ZM003, ZM005, ZM006; `size = 3`, `head` là ZM003 và `tail` là ZM006.

## 4. Mã giả của `remove_by_artist`

```text
chuẩn hóa tên ca sĩ
previous = None; current = head; số_bị_gỡ = 0
trong khi current khác None:
    next_node = current.next
    nếu ca sĩ của current khớp:
        nếu previous là None: head = next_node
        ngược lại: previous.next = next_node
        nếu current là tail: tail = previous
        size giảm 1; số_bị_gỡ tăng 1
    ngược lại:
        previous = current
    current = next_node
nếu head là None: tail = None
trả thông báo theo số_bị_gỡ
```

## 5. Big-O thời gian

| Chức năng | Big-O | Lý do |
|---|---|---|
| `add_song` | O(1) | Có sẵn `tail`, nối node mới trực tiếp vào cuối; không duyệt danh sách |
| `count_by_artist` | O(n) | Có thể phải kiểm tra tất cả n node |
| `remove_by_artist` | O(n) | Mỗi node được xét đúng một lần; thao tác nối lại liên kết là O(1) |
| `to_lines` | O(n) | Duyệt n node và tạo n dòng kết quả |

Nếu lặp thao tác tìm rồi bỏ từng bài riêng, mỗi lần tìm có thể duyệt O(n) node. Bỏ k bài theo cách đó tốn O(kn), trường hợp xấu nhất k = n thì thành O(n²). Quét một lần bằng `remove_by_artist` chỉ tốn O(n).
