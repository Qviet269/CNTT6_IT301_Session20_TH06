# Phân tích và thiết kế: tra bưu gửi VNPost

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bưu gửi trong kho | Không có | Mỗi dòng `<vị trí>. <số hiệu>`, bắt đầu từ 0 | Không có |
| 2. Nhận bưu gửi | Số hiệu (`str`) | `Đã nhận <số hiệu> ở vị trí <i>` | `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`, `Lỗi: Số hiệu đã có: <số hiệu>` |
| 3. Phát xong bưu gửi | Số hiệu (`str`) | `Đã phát <số hiệu>` | `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN`, `Lỗi: Không có số hiệu: <số hiệu>` |
| 4. Kiểm tra hàng loạt | Chuỗi nhiều số hiệu cách nhau bởi dấu phẩy/khoảng trắng (`str`) | `Có <k>/<n> số hiệu trong kho` và `Không có: <các số hiệu>` (nếu thiếu) | `Lỗi: Chưa nhập số hiệu nào`, `Lỗi: Số hiệu phải có dạng EE, 9 chữ số, VN` |
| 5. Đo so sánh list và set | Không có | Bảng `n | list nhị phân (ms) | set (ms) | list (KB) | set (KB)` cho `n = 100.000, 200.000, 400.000` | Không có |
| 6. Thoát | Lựa chọn `6` | `Kho còn <n> bưu gửi. Tạm biệt!` | Lựa chọn ngoài `1`-`6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình
1. Khởi tạo `tracker = Tracker(make_codes())` với `self.codes` luôn xếp tăng dần và `self.code_set` chứa cùng tập phần tử.
2. Vòng lặp `while True` in menu chính và đọc lựa chọn `1-6`:
   - `1`: Duyệt `enumerate(tracker.codes)` in từng dòng.
   - `2`: Gọi `tracker.add(...)`, bắt `ValueError` in `Lỗi: ...`.
   - `3`: Gọi `tracker.deliver(...)`, bắt `ValueError` in `Lỗi: ...`.
   - `4`: Gọi `tracker.batch(...)` kiểm tra toàn bộ token trước rồi mới tra bằng `has_list`, in kết quả.
   - `5`: Gọi `benchmark()` và in bảng kết quả.
   - `6`: In số lượng tồn kho và `break`.
   - Khác: Báo lựa chọn không hợp lệ.

## 3. has_list và deliver: giải thuật, chạy tay

### Giải thuật
- `has_list(code)`:
  1. Tìm `pos = bisect_left(self.codes, code)`.
  2. Trả về `pos < len(self.codes) and self.codes[pos] == code` (tránh lỗi `IndexError` khi `pos == len` và tránh nhận nhầm vị trí chèn khi phần tử không tồn tại).
- `deliver(text)`:
  1. Chuẩn hóa và kiểm tra `code = check_code(text)`.
  2. Kiểm tra `if code not in self.code_set: raise ValueError(f"Không có số hiệu: {code}")`.
  3. Tìm `pos = bisect_left(self.codes, code)`.
  4. Xóa khỏi cả hai cấu trúc: `self.codes.pop(pos)` và `self.code_set.remove(code)`.
  5. Trả về `code`.

### Chạy tay trên dữ liệu mẫu (8 phần tử)
`codes = ["EE100200301VN", "EE100200315VN", "EE100200342VN", "EE100200388VN", "EE100200410VN", "EE100200457VN", "EE100200493VN", "EE100200520VN"]`

- Trường hợp **có** (`"EE100200301VN"`):
  - `has_list`: `pos = bisect_left(codes, "EE100200301VN") = 0`. `0 < 8` và `codes[0] == "EE100200301VN"` → `True`.
  - `deliver`: `code in code_set` là `True`. `pos = 0`. `codes.pop(0)` và `code_set.remove("EE100200301VN")` → còn 7 phần tử, hai cấu trúc khớp nhau.
- Trường hợp **lớn hơn mọi số hiệu** (`"EE999999999VN"`):
  - `has_list`: `pos = bisect_left(codes, "EE999999999VN") = 8`. Kiểm tra `8 < 8` là `False` (không truy cập `codes[8]` nên không lỗi) → `False`.
  - `deliver`: `code in code_set` là `False` → ném `ValueError("Không có số hiệu: EE999999999VN")`. Hai cấu trúc giữ nguyên.

## 4. Số đo và Big-O

Phiên bản Python, máy đo: số đo tham chiếu từ đề bài (Python 3.13.18):

| n | list nhị phân (ms) | set (ms) | list (KB) | set (KB) |
|---|---|---|---|---|
| 100000 | 13.3 | 3.3 | 782 | 4096 |
| 200000 | 18.8 | 3.9 | 1585 | 8192 |
| 400000 | 28.8 | 5.5 | 3215 | 16384 |

Độ phức tạp (Big-O):
- **Tra cứu**: `list` nhị phân là $O(\log n)$, `set` là $O(1)$ trung bình.
- **Nhận (`add`)**: `list` là $O(n)$ (do `insert` phải dịch phần tử), `set` là $O(1)$ trung bình.
- **Phát xong (`deliver`)**: `list` là $O(n)$ (do `pop` phải dịch phần tử), `set` là $O(1)$ trung bình.

## 5. Chọn list hay set
- **Khi nào chọn `list` xếp sẵn**: khi cần tiết kiệm bộ nhớ (`list` chỉ tốn khoảng 1/5 bộ nhớ của `set` theo bảng đo trên), cần in danh sách theo thứ tự tăng dần trực tiếp không phải sắp xếp lại, hoặc cần tìm số hiệu kế tiếp / lọc theo khoảng bằng `bisect`.
- **Đề xuất cho bưu cục**: nếu thao tác chính là quét nhận, phát xong và kiểm tra tồn tại liên tục ở kho lớn, nên ưu tiên **`set`** vì tra cứu, thêm và xóa đều là $O(1)$ (nhanh hơn `list` nhị phân khoảng 4–5 lần ở mốc 100.000–400.000 bưu gửi). Chỉ giữ thêm `list` xếp sẵn (như trong `Tracker`) khi nghiệp vụ bắt buộc phải xuất báo cáo theo thứ tự hoặc tìm kiếm theo khoảng.