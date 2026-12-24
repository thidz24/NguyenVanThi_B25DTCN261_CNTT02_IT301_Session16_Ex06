# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Ký hiệu chuyến theo thứ tự ban đầu:

- A = FT101, giá 250, giờ 05:30
- B = FT108, giá 290, giờ 06:30
- C = FT102, giá 310, giờ 07:00
- D = FT103, giá 250, giờ 09:15
- E = FT110, giá 275, giờ 10:00
- F = FT105, giá 290, giờ 13:00

Cây chia của Merge sort:

    [A, B, C, D, E, F]
            /          \
       [A, B, C]      [D, E, F]
        /     \        /     \
      [A]    [B, C]  [D]    [E, F]
              / \             / \
            [B] [C]          [E] [F]

Các lần trộn của mã hiện tại, đang dùng dấu <:

1. Trộn [B] và [C]: 290 < 310 đúng, được [B, C].
2. Trộn [A] và [B, C]: 250 < 290 đúng, sau đó 250 < 310 đúng, được [A, B, C].
3. Trộn [E] và [F]: 275 < 290 đúng, được [E, F].
4. Trộn [D] và [E, F]: 250 < 275 đúng, sau đó 250 < 290 đúng, được [D, E, F].
5. Trộn cuối [A, B, C] với [D, E, F]:

   - So A với D: 250 < 250 sai, lấy D.
   - So A với E: 250 < 275 đúng, lấy A.
   - So B với E: 290 < 275 sai, lấy E.
   - So B với F: 290 < 290 sai, lấy F.
   - Hết phần tử bên phải, nối B rồi C.

Kết quả mã hiện tại là [D, A, E, F, B, C], tương ứng:

FT103, FT101, FT110, FT105, FT108, FT102

## 2. Lần trộn đưa FT103 lên trước FT101

FT103 và FT101 bị đảo ở lần trộn cuối cùng. Khi đó FT101 nằm ở đầu nửa trái và FT103 nằm ở đầu nửa phải, cả hai đều có giá 250.

Phép so sánh quyết định là:

key(FT101) < key(FT103)

tức là:

250 < 250

Kết quả là False, nên nhánh else lấy phần tử bên phải FT103 trước FT101. Đây là nguyên nhân trực tiếp làm chuyến 09:15 đứng trước chuyến 05:30.

## 3. Tính ổn định và dấu so sánh

Một thuật toán sắp xếp ổn định giữ nguyên thứ tự ban đầu của các phần tử có cùng khóa. Trong bài này, list đầu vào đã theo giờ trong ngày, nên giữ ổn định khi xếp theo giá sẽ bảo đảm chuyến cùng giá nhưng sớm hơn vẫn đứng trước.

Ở mỗi bước trộn, khi hai khóa bằng nhau phải lấy phần tử ở nửa trái trước. Vì vậy điều kiện đúng là:

if key(left[i]) <= key(right[j]):

Mã cũ dùng dấu <. Khi hai khóa bằng nhau, điều kiện sai và phần tử bên phải được lấy trước, làm mất tính ổn định. Sửa dấu < thành <= ở chính bước trộn là đủ để Merge sort ổn định.

Sau khi sửa, lần so sánh cuối sẽ lấy A = FT101 trước D = FT103. Kết quả toàn bộ là:

FT101, FT103, FT110, FT108, FT105, FT102

## 4. Vì sao lỗi không lộ khi giá khác nhau?

Nếu tất cả giá đều khác nhau, không có lần so sánh nào có hai khóa bằng nhau. Khi đó hai điều kiện < và <= cho cùng kết quả, vì một trong hai khóa luôn nhỏ hơn khóa còn lại.

Lỗi chỉ lộ ra khi có ít nhất hai chuyến cùng giá. Với dữ liệu bài này, các nhóm cùng giá là:

- Giá 250: FT101 và FT103.
- Giá 290: FT108 và FT105.

Nếu chỉ kiểm tra dữ liệu có giá khác nhau, mã dùng dấu < vẫn cho kết quả giống mã đúng và lỗi ổn định bị che khuất.

## 5. Lát cắt với k âm và cách sửa

Với kết quả xếp sai hiện tại:

ranked = [FT103, FT101, FT110, FT105, FT108, FT102]

Khi k = -1:

ranked[:-1] trả về [FT103, FT101, FT110, FT105, FT108], tức là bỏ phần tử cuối chứ không trả về list rỗng.

Khi k = 0:

ranked[:0] trả về [].

k = 0 tình cờ đúng vì lát cắt bắt đầu từ đầu list và kết thúc trước vị trí 0. Nhưng không thể dựa vào hành vi này cho k âm.

Cần kiểm tra ngay đầu hàm cheapest:

if k <= 0:
    return []

Sau đó mới gọi merge_sort_by và lấy ranked[:k]. Như vậy mọi k không dương đều trả về [].

## 6. Dùng sorted thay thế

Nếu dùng sorted(trips, key=lambda t: t[1]), kết quả vẫn giữ quy định cùng giá thì chuyến sớm trước, vì sorted của Python là thuật toán ổn định. List đầu vào đã được sắp theo giờ tăng dần, nên các chuyến cùng giá sẽ giữ nguyên thứ tự giờ khi được sắp theo giá.

Ví dụ, FT101 xuất hiện trước FT103 trong list đầu vào và cả hai có giá 250. sorted giữ FT101 trước FT103.

Tuy nhiên, yêu cầu bài này muốn tự cài đặt Merge sort và không dùng sorted. Vì vậy cần sửa điều kiện trộn thành <= thay vì thay toàn bộ hàm bằng sorted.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

Với n chuyến:

- Merge sort có thời gian O(n log n).
- cheapest hiện tại vẫn phải xếp toàn bộ n chuyến trước khi cắt lấy k phần tử, nên thời gian là O(n log n), kể cả khi k = 3.
- Bộ nhớ phụ là O(n), gồm các list con được tạo bởi lát cắt và list kết quả của các bước trộn. Hàm cũng trả về list mã có tối đa k phần tử.

Khi k rất nhỏ và n rất lớn, có thể dùng một max-heap chỉ giữ k chuyến có giá thấp nhất trong khi quét n chuyến. Cách này có thể đạt O(n log k) thời gian và O(k) bộ nhớ, sau đó sắp xếp k ứng viên theo giá để hiển thị. Một hướng khác là dùng quickselect để tìm nhóm k phần tử nhỏ nhất rồi sắp xếp nhóm đó.

## 8. Bộ dữ liệu thử

Các kết quả sau sửa là kết quả thực tế mong đợi của hàm:

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| k = 0 trên TRIPS | [] | [] |
| k lớn hơn số chuyến: cheapest(TRIPS, 10) | ['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'] | ['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'] |
| List rỗng: cheapest([], 3) | [] | [] |
| Ba chuyến cùng giá theo giờ: [('05:00', 100, 'A'), ('06:00', 100, 'B'), ('07:00', 100, 'C')] với k = 3 | ['A', 'B', 'C'] | ['A', 'B', 'C'] |

Bộ dữ liệu chính sau khi sửa cho kết quả:

- cheapest(TRIPS, 3) = ['FT101', 'FT103', 'FT110']
- cheapest(TRIPS, 2) = ['FT101', 'FT103']
- cheapest(TRIPS, -1) = []
- cheapest(TRIPS, 10) = ['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']

## 9. Kết luận

Lỗi của Merge sort nằm ở việc khi hai khóa bằng nhau, vòng trộn lấy phần tử bên phải trước. Đổi dấu < thành <= giúp thuật toán ổn định và giữ thứ tự giờ của các chuyến cùng giá. Lỗi thứ hai nằm ở lát cắt với k âm; kiểm tra k <= 0 trước khi xếp và cắt bảo đảm hàm trả về [] đúng đặc tả.

