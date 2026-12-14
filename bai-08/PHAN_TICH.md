# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

Với danh sách `ZM001 <-> ZM002 <-> ZM003`:
-   Sau `play_first()`, `current` trỏ tới node `ZM001`.
-   Sau `next_song()`, `current` trỏ tới node `ZM002`.
-   `prev_song()` hiện tại lại gán `self.current = self.current.next`,
    nên nó đi theo liên kết `next` (đi tới), không phải `prev` (đi lùi).
    Vì vậy từ `ZM002`, nó chuyển sai sang `ZM003`.

## 2. Dòng lệnh cần sửa trong `prev_song`
Dòng sai:
``` python
self.current = self.current.next
```

Nếu chỉ sửa chiều liên kết thì phải đổi thành:
``` python
self.current = self.current.prev
```

Tuy nhiên, cần kiểm tra `self.current` và `self.current.prev` trước khi
gán để tránh làm mất con trỏ ở vị trí biên.

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

Theo luồng chạy của mã cũ:
1.  `play_first()` đưa `current` tới `ZM001`.
2.  `next_song()` đưa `current` tới `ZM002`.
3.  Lần `prev_song()` thứ nhất bị đi sai chiều, đưa `current` tới
    `ZM003`.
4.  Lần `prev_song()` thứ hai tiếp tục thực hiện
    `self.current = self.current.next`. Vì `ZM003` là node cuối nên
    `ZM003.next` là `None`. Do đó `current` bị gán thành `None`.
5.  Dòng `return "Đang phát: " + self.current.value` cố đọc thuộc tính
    `value` của `None`, nên Python báo:

``` text
AttributeError: 'NoneType' object has no attribute 'value'
```

Sau phép gán này, trình phát không còn biết node bài hát nào đang được
phát: `current` đã mất dấu node. Muốn giữ được trạng thái, phải kiểm tra
xem có node kế tiếp hoặc node trước đó hay không **trước khi** thay đổi
`current`.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

Ở bài cuối, `current.next` là `None`; ở bài đầu, `current.prev` là
`None`. Nếu gán `current` bằng một trong các giá trị đó trước khi kiểm
tra, con trỏ sẽ bị đổi thành `None` và không còn trỏ tới bài đang phát.

Vì vậy, cần kiểm tra trước:
-   Chuyển tiếp: nếu `current.next is None`, trả thông báo đã ở bài cuối
    và giữ nguyên `current`.
-   Lùi lại: nếu `current.prev is None`, trả thông báo đã ở bài đầu và
    giữ nguyên `current`.

Khi không ở biên, mới cập nhật `current` sang node kế tiếp hoặc node
trước đó.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng `current`

-   Đang ở bài cuối: `self.current.next is None`.
-   Đang ở bài đầu: `self.current.prev is None`.

Các điều kiện này giả định `current` đang trỏ tới một node hợp lệ. Vì
vậy, trong phương thức cần kiểm tra `self.current is None` trước.

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

Khi tạo `Player()` mới, `__init__()` đặt `self.current = None`, nghĩa là
chưa có bài nào được phát.

`next_song()` cũ lập tức thực hiện:
``` python
self.current = self.current.next
```

Do `self.current` đang là `None`, Python không thể đọc thuộc tính `next`
và báo:
``` text
AttributeError: 'NoneType' object has no attribute 'next'
```

Lỗi xảy ra ngay tại dòng gán trong `next_song()`. Cần kiểm tra
`self.current is None` trước và trả về đúng thông báo
`Chưa phát bài nào.`

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Khi danh sách trống, `self.head` là `None`. Mã cũ gán
`self.current = self.head`, nên `current` vẫn là `None`, sau đó cố đọc
`self.current.value` và gây `AttributeError`.

Cần kiểm tra `self.head is None` trước. Nếu đúng, giữ `current = None`
và trả về chính xác:
``` text
Danh sách phát đang trống.
```

Nếu danh sách có bài, gán `current = head` rồi trả về `Đang phát:` cộng
với mã bài.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Với danh sách liên kết đôi, khi đã có con trỏ `current`, mỗi lần chuyển
tiếp hoặc lùi chỉ cần kiểm tra một liên kết và cập nhật một con trỏ. Vì
vậy, `next_song()` và `prev_song()` đều có độ phức tạp **O(1)**, không
phụ thuộc danh sách có 3 hay 3.000 bài.

Nếu dùng danh sách liên kết đơn (chỉ có `next`), node hiện tại không có
liên kết để đi ngược. Muốn tìm bài đứng trước phải duyệt từ `head` cho
tới node có `next` chính là `current`. Trong trường hợp xấu nhất phải đi
qua gần như toàn bộ danh sách, nên nút "Bài trước" tốn **O(n)** bước.
Nếu danh sách có 3.000 bài, có thể phải duyệt gần 3.000 node.

## Bảng trạng thái theo luồng chạy đúng (nên điền)

Danh sách gồm `ZM001`, `ZM002`, `ZM003`. Cột "current trước" và "current
sau" ghi mã bài; `None` nghĩa là chưa có bài đang phát.

  ---------------------------------------------------------------------------------------------------------
  Thao tác                   | current trước   |  current sau    |   Thông báo trả về
  --------------------------- ----------------- ----------------- -----------------------------------------
  `play_first()`              `None`            `ZM001`           `Đang phát: ZM001`

  `next_song()`               `ZM001`           `ZM002`           `Đang phát: ZM002`

  `prev_song()`               `ZM002`           `ZM001`           `Đang phát: ZM001`

  `prev_song()`               `ZM001`           `ZM001`           `Đã ở bài đầu, không thể lùi.`

  `next_song()`               `ZM001`           `ZM002`           `Đang phát: ZM002`

  `next_song()`               `ZM002`           `ZM003`           `Đang phát: ZM003`

  `next_song()`               `ZM003`           `ZM003`           `Đã ở bài cuối, không thể chuyển tiếp.`

  `next_song()`               `ZM003`           `ZM003`           `Đã ở bài cuối, không thể chuyển tiếp.`

  In bài đang phát            `ZM003`           `ZM003`           `Bài đang phát: ZM003`

  `new_player.next_song()`    `None`            `None`            `Chưa phát bài nào.`

  `new_player.play_first()`   `None`            `None`            `Danh sách phát đang trống.`
  (danh sách trống)                                               
  ---------------------------------------------------------------------------------------------------------                                      
