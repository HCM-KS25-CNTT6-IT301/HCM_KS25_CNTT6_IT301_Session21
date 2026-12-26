# Phân tích lỗi: tra đơn theo khách

Hàm cũ dừng ngay khi gặp một KH03 trùng nên bỏ hai đơn đầu; em sửa để ghi nhận vị trí rồi tìm tiếp bên trái. Vòng lấy đơn thiếu kiểm tra giới hạn, gây `IndexError` ở cuối list; điều kiện mới kiểm tra chỉ số trước khi đọc. Chi phí thực tế là `O(n)` do tạo danh sách khóa; đếm nhanh dùng hai vị trí biên.

## Chạy tay bản cũ: KH03

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 6 | 3 | KH03 | 7 | Trả ngay vị trí 3; đúng phải là 1 |

## Chạy tay bản sửa: KH03

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 6 | 3 | KH03 | 3 | Lưu 3, tìm trái |
| 2 | 0 | 2 | 1 | KH03 | 1 | Lưu 1, tìm trái |
| 3 | 0 | 0 | 0 | KH01 | 1 | Tìm phải; dừng khi lo > hi |

## Chạy tay bản cũ: KH07

| Lần | i | keys[i] | Kết quả |
|---|---:|---|---|
| 1 | 5 | KH07 | Thêm GH10160 |
| 2 | 6 | KH07 | Thêm GH10194 |
| 3 | 7 | Ngoài list | `IndexError` |

Điều kiện đúng: `i < len(keys) and keys[i] == customer`. Python short-circuit từ trái sang phải, nên không đọc phần tử ngoài list.

## Độ phức tạp và đếm đơn

Tìm vị trí và lấy k đơn: `O(log n + k)` sau khi có keys. Trong hàm hiện tại, tạo keys tốn `O(n)` thời gian và bộ nhớ phụ, nên tổng thể là `O(n)` thời gian, `O(n + k)` bộ nhớ. Đếm không lấy từng đơn: tìm cận trái và cận phải; số lượng bằng `cận_phải - cận_trái`.

## Kiểm thử

| Bộ dữ liệu | Mong đợi | Chạy thực tế |
|---|---|---|
| List rỗng, KH01 | `[]` | `[]` |
| `[("KH01","A")]`, KH00 | `[]` | `[]` |
| `[("KH01","A")]`, KH99 | `[]` | `[]` |
| List đề bài, KH03 | `['GH10047', 'GH10052', 'GH10088']` | `['GH10047', 'GH10052', 'GH10088']` |
| List đề bài, KH07 | `['GH10160', 'GH10194']` | `['GH10160', 'GH10194']` |
