# Phân tích lỗi: tra mã vận đơn

Vòng lặp cũ bỏ sót phần tử còn lại vì dùng `lo < hi`, trái B2; điều kiện đúng là `lo <= hi`. Bộ đếm đặt sau `return` nên không tính lần tìm thấy, trái B3. Em chuyển tăng bước lên trước so sánh. Với 1.000 mã, tìm kiếm tốn `O(log n)` thời gian, `O(1)` bộ nhớ. List rỗng không truy cập phần tử.

## Chạy tay bản cũ: GH10021

| Vòng | lo | hi | mid | codes[mid] | steps lúc xét | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 7 | 3 | GH10088 | 0 | Tăng steps; hi = 2 |
| 2 | 0 | 2 | 1 | GH10047 | 1 | Tăng steps; hi = 0 |

Vòng cũ dừng vì `lo == hi == 0`, chưa xét mã đầu. GH10088 vẫn tìm thấy do nằm ngay mid ban đầu.

## Chạy tay bản sửa: GH10230

| Vòng | lo | hi | mid | codes[mid] | steps | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 7 | 3 | GH10088 | 1 | lo = 4 |
| 2 | 4 | 7 | 5 | GH10160 | 2 | lo = 6 |
| 3 | 6 | 7 | 6 | GH10194 | 3 | lo = 7 |
| 4 | 7 | 7 | 7 | GH10230 | 4 | Trả `(7, 4)` |

## Kiểm thử biên

| Dữ liệu | Mong đợi | Chạy thực tế |
|---|---|---|
| `[]`, GH10021 | `(None, 0)` | `(None, 0)` |
| `["GH10021"]`, GH10021 | `(0, 1)` | `(0, 1)` |
| `["GH10021"]`, GH10022 | `(None, 1)` | `(None, 1)` |
| List đề bài, GH10021 | `(0, 3)` | `(0, 3)` |
| List đề bài, GH10230 | `(7, 4)` | `(7, 4)` |
| List đề bài, GH10100 | `(None, 3)` | `(None, 3)` |

Với 1.000 mã, tối đa 10 bước; `codes[499]` được xét đầu tiên nên cần 1 bước.
