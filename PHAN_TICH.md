# Phân tích lỗi gom chuyến theo quận

## 1. Chạy tay bảy chuyến với mã gốc

Trong bảng, cột thứ hai ghi giá trị của **cả ba khóa** `"Ba Đình"`, `"Cầu Giấy"` và `"Hai Bà Trưng"`. Ba khóa này cùng trỏ tới một list. “Chưa có khóa” nghĩa là `"Khác"` chưa xuất hiện trong `groups`.

| Chuyến vừa xử lý | List chung của Ba Đình, Cầu Giấy và Hai Bà Trưng | `groups["Khác"]` | Số list khác nhau trong `groups` |
|---|---|---|---:|
| CX101 – Ba Đình | `['CX101']` | Chưa có khóa | 1 |
| CX102 – Cầu Giấy | `['CX101', 'CX102']` | Chưa có khóa | 1 |
| CX103 – Ba Đình | `['CX101', 'CX102', 'CX103']` | Chưa có khóa | 1 |
| CX104 – Long Biên | `['CX101', 'CX102', 'CX103']` | `['CX104']` | 2 |
| CX105 – Cầu Giấy | `['CX101', 'CX102', 'CX103', 'CX105']` | `['CX104']` | 2 |
| CX106 – Ba Đình | `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']` | `['CX104']` | 2 |
| CX107 – Gia Lâm | `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']` | `['CX107']` | 2 |

Kiểm tra ngay sau khi gom bảy chuyến bằng mã gốc với biến `groups` của kịch bản mẫu.

```python
print({district: id(codes) for district, codes in groups.items()})
print(len({id(codes) for codes in groups.values()}))
```

Một lần chạy cho kết quả sau. Các số `id` có thể thay đổi giữa các lần chạy.

```text
{'Ba Đình': 1667250616512, 'Cầu Giấy': 1667250616512, 'Hai Bà Trưng': 1667250616512, 'Khác': 1667250616896}
2
```

Ở bước CX107, list chứa CX104 bị thay thế nên chỉ còn hai list trong `groups`. Sau khi sửa, cùng phép kiểm tra cho **4 list riêng**.

## 2. Vì sao các quận dùng chung list

`dict.fromkeys(districts, [])` tạo `[]` một lần khi gọi hàm. Mỗi khóa nhận cùng một tham chiếu đến list đó. Khi thêm CX101 vào list của Ba Đình bằng `append`, Cầu Giấy và Hai Bà Trưng cũng hiện CX101.

Đặt `[]` trong biểu thức tạo dict để Python tạo một list mới cho từng quận, kể cả quận chưa có chuyến.

```python
groups = {district: [] for district in districts}
```

## 3. Lỗi của khóa "Khác"

Dòng `groups["Khác"] = [code]` gán một list mới mỗi khi gặp chuyến ngoài danh sách. Vì vậy CX107 ghi đè list chứa CX104.

Trong nhánh `else`, dùng `setdefault` để lấy list hiện có hoặc thêm khóa với list rỗng nếu chưa có, rồi thêm mã vào cuối list.

```python
groups.setdefault("Khác", []).append(code)
```

Cách viết tương đương với `if` cũng chỉ khởi tạo khóa lần đầu.

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Cả hai cách đều tốn **O(1)** trung bình cho mỗi chuyến ngoài danh sách. Số lần tra cứu dict là hằng số và `append` tốn O(1) khấu hao.

## 4. Cách chọn quận đông nhất

`max(groups, key=len)` duyệt các khóa rồi so độ dài tên quận, tính cả dấu cách. Ba Đình dài 7 ký tự, Cầu Giấy 8, Hai Bà Trưng 12 và Khác 4. Vì 12 lớn nhất, mã gốc chọn Hai Bà Trưng dù thực tế quận này có 0 chuyến.

Vòng lặp dưới đây so số mã chuyến của từng nhóm.

```python
def busiest(groups):
    best_district = None
    max_count = -1
    for district, codes in groups.items():
        count = len(codes)
        if count > max_count:
            best_district = district
            max_count = count
    return best_district
```

Nếu `groups` rỗng, vòng lặp không chạy và hàm trả `None`. Giá trị ban đầu `-1` giúp quận đầu tiên được chọn ngay cả khi tất cả các list đều rỗng.

## 5. Quy tắc khi bằng nhau

Điều kiện `>` giữ lại quận đầu tiên đạt số chuyến lớn nhất. Nếu đổi thành `>=`, mỗi quận bằng mức cao nhất sẽ thay thế quận trước, nên quận cuối cùng cùng đạt mức đó sẽ được chọn.

Ví dụ, nếu Tây Hồ đứng trước Hoàn Kiếm và mỗi quận có một chuyến, `>` chọn Tây Hồ còn `>=` chọn Hoàn Kiếm. Quy tắc ưu tiên theo thứ tự theo dõi giúp trưởng ca biết trước quận nào được điều xe khi số chuyến bằng nhau.

## 6. Độ phức tạp

Với `n` chuyến và `k` quận theo dõi, thời gian trung bình của `group_by_district` là **O(k + n)**.

- Tạo dict và các list rỗng mất O(k).
- Với mỗi chuyến, `district in groups` tra khóa bằng bảng băm nên mất O(1) trung bình. Thêm mã vào cuối list mất O(1) khấu hao. Tổng thời gian xử lý chuyến là O(n) trung bình.
- Nếu dùng `district in districts`, Python phải dò tuần tự tối đa k phần tử của list mỗi lần. Với k quận và n chuyến đều ở ngoài danh sách, riêng phần dò có thể cần n × k phép so sánh.

Kết quả chiếm O(k + n) bộ nhớ để lưu các nhóm và n tham chiếu tới mã chuyến. Ngoài kết quả, hàm chỉ dùng O(1) bộ nhớ phụ.

## 7. Thứ tự khóa

Dict giữ thứ tự chèn khóa. Hàm tạo sẵn các khóa theo thứ tự trong `districts` trước khi duyệt chuyến. Khóa `"Khác"` chỉ được thêm khi gặp chuyến đầu tiên ngoài danh sách. Các lần `append` sau đó giữ nguyên vị trí khóa và thứ tự đặt chuyến.

Với dữ liệu mẫu, thứ tự là **Ba Đình → Cầu Giấy → Hai Bà Trưng → Khác**. Nếu mọi chuyến đều thuộc các quận theo dõi thì không có khóa `"Khác"`. Cả hai trường hợp đều không cần sắp xếp.

## 8. Bộ dữ liệu thử

| Trường hợp | `trips` | `districts` | `groups` mong đợi | `busiest(groups)` mong đợi | Sau khi sửa |
|---|---|---|---|---|---|
| Không có chuyến | `[]` | `["Ba Đình", "Cầu Giấy"]` | `{"Ba Đình": [], "Cầu Giấy": []}` | `"Ba Đình"` | Đạt |
| Mọi chuyến đều ngoài danh sách | `[("A", "Gia Lâm"), ("B", "Long Biên")]` | `["Ba Đình"]` | `{"Ba Đình": [], "Khác": ["A", "B"]}` | `"Khác"` | Đạt |
| Danh sách quận rỗng | `[("A", "Ba Đình")]` | `[]` | `{"Khác": ["A"]}` | `"Khác"` | Đạt |
| Hai quận bằng số chuyến | `[("A", "Hoàn Kiếm"), ("B", "Tây Hồ")]` | `["Tây Hồ", "Hoàn Kiếm"]` | `{"Tây Hồ": ["B"], "Hoàn Kiếm": ["A"]}` | `"Tây Hồ"` | Đạt |
| Quận tên dài nhất có ít chuyến nhất | `[("A", "Ba Đình"), ("B", "Hai Bà Trưng"), ("C", "Ba Đình")]` | `["Hai Bà Trưng", "Ba Đình"]` | `{"Hai Bà Trưng": ["B"], "Ba Đình": ["A", "C"]}` | `"Ba Đình"` | Đạt |
