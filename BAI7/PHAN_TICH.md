# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Với `districts = ["Ba Đình", "Cầu Giấy", "Hai Bà Trưng"]` và 7 chuyến:

| Chuyến | `groups` sau chuyến |
|---|---|
| Khởi tạo | `{'Ba Đình': [], 'Cầu Giấy': [], 'Hai Bà Trưng': []}` (3 khóa cùng trỏ tới **1** đối tượng list `L0`) |
| `("CX101", "Ba Đình")` | `{'Ba Đình': ['CX101'], 'Cầu Giấy': ['CX101'], 'Hai Bà Trưng': ['CX101']}` |
| `("CX102", "Cầu Giấy")` | `{'Ba Đình': ['CX101', 'CX102'], 'Cầu Giấy': ['CX101', 'CX102'], 'Hai Bà Trưng': ['CX101', 'CX102']}` |
| `("CX103", "Ba Đình")` | `{'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103']}` |
| `("CX104", "Long Biên")` | `{'Ba Đình': ['CX101', 'CX102', 'CX103'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103'], 'Khác': ['CX104']}` |
| `("CX105", "Cầu Giấy")` | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105'], 'Khác': ['CX104']}` |
| `("CX106", "Ba Đình")` | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Khác': ['CX104']}` |
| `("CX107", "Gia Lâm")` | `{'Ba Đình': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Cầu Giấy': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Hai Bà Trưng': ['CX101', 'CX102', 'CX103', 'CX105', 'CX106'], 'Khác': ['CX104', 'CX107']}` -> sai: thực tế ghi đè nên `'Khác': ['CX107']` |

- **Số đối tượng list khác nhau trong `groups` sau khi chạy xong:** Có **2** đối tượng list khác nhau:
  1. Một list duy nhất được dùng chung cho cả 3 khóa `"Ba Đình"`, `"Cầu Giấy"`, `"Hai Bà Trưng"` (có cùng `id(...)`).
  2. Một list riêng cho khóa `"Khác"` (tạo mới khi gán `groups["Khác"] = [code]`).
- Kiểm chứng bằng `id(...)`: `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"]) != id(groups["Khác"])`.

## 2. Vì sao các quận dùng chung list

- `dict.fromkeys(districts, [])` chỉ đánh giá biểu thức `[]` **một lần duy nhất** để tạo ra một đối tượng list rỗng, rồi gán **cùng tham chiếu** tới đối tượng list đó cho mọi khóa trong `districts`.
- Vì list là kiểu dữ liệu khả biến (mutable), khi gọi `groups[district].append(code)`, ta đang thay đổi trực tiếp đối tượng list dùng chung đó, nên mọi khóa khác đều thấy sự thay đổi.
- **Cách viết lại để mỗi quận có list riêng:** Dùng dict comprehension:
  ```python
  groups = {d: [] for d in districts}
  ```
  Biểu thức `[]` được thực thi lại ở mỗi vòng lặp, tạo ra một đối tượng list mới độc lập cho từng quận.

## 3. Lỗi của khóa "Khác"

- Dòng gây lỗi: `groups["Khác"] = [code]` trong nhánh `else`. Mỗi lần gặp chuyến ở quận ngoài danh sách, dòng này **gán đè** giá trị của khóa `"Khác"` bằng một list mới chỉ chứa `[code]`, làm mất các chuyến trước đó (nên cuối cùng chỉ còn `"CX107"`).
- **Cách sửa:**
  - Dùng `setdefault`:
    ```python
    groups.setdefault("Khác", []).append(code)
    ```
  - Hoặc dùng `if` kiểm tra khóa:
    ```python
    if "Khác" not in groups:
        groups["Khác"] = []
    groups["Khác"].append(code)
    ```
- **Độ phức tạp:** Cả hai cách đều có cùng độ phức tạp thời gian $O(1)$ trung bình cho mỗi lần thêm chuyến (vì tra cứu và chèn khóa vào dict đều là $O(1)$ trung bình, và `append` vào list cũng là $O(1)$ trung bình).

## 4. max(groups, key=len) so sánh gì

- Khi gọi `max(groups, key=len)`, Python duyệt qua các **khóa** (tên quận, kiểu `str`) của dict `groups` và gọi `len(khóa)` — tức là so sánh **độ dài tên quận** (số ký tự), chứ không phải số lượng chuyến trong `groups[khóa]`.
- Với kịch bản mẫu:
  - `len("Ba Đình") == 7`
  - `len("Cầu Giấy") == 8`
  - `len("Hai Bà Trưng") == 12`
  - `len("Khác") == 4`
  Do `"Hai Bà Trưng"` có độ dài tên lớn nhất (12 ký tự) nên `max(groups, key=len)` trả về `"Hai Bà Trưng"`, dù quận này có 0 chuyến.
- **Viết lại `busiest` bằng một vòng lặp:**
  ```python
  def busiest(groups):
      if not groups:
          return None
      best_district = None
      best_count = -1
      for district, codes in groups.items():
          if len(codes) > best_count:
              best_count = len(codes)
              best_district = district
      return best_district
  ```

## 5. Quy tắc khi bằng nhau

- Nếu đổi điều kiện từ `len(codes) > best_count` sang `len(codes) >= best_count`, khi có hai quận bằng số chuyến lớn nhất, quận **đứng sau** sẽ ghi đè và được chọn thay vì quận đứng trước.
- Đặc tả cần quy tắc rõ ràng cho trường hợp bằng nhau để kết quả hàm **xác định (deterministic)** và thống nhất với nghiệp vụ điều phối (ưu tiên quận đứng trước trong danh sách theo dõi khi lượng khách bằng nhau), tránh việc mỗi lần cài đặt hoặc mỗi phiên bản trả về kết quả khác nhau.

## 6. Độ phức tạp

- Với $n$ chuyến và $k$ quận theo dõi:
  - Khởi tạo `groups = {d: [] for d in districts}` tốn $O(k)$.
  - Vòng lặp duyệt $n$ chuyến: mỗi bước kiểm tra `district in groups` tốn $O(1)$ trung bình (tra cứu bảng băm của `dict`) và `append` tốn $O(1)$ trung bình $\Rightarrow$ tổng vòng lặp tốn $O(n)$.
  - **Tổng độ phức tạp của `group_by_district`:** $O(n + k)$.
- **Vì sao kiểm tra `district in groups` thay vì `district in districts`?**
  - `groups` là `dict` (bảng băm), nên `district in groups` tốn $O(1)$ trung bình.
  - `districts` là `list`, nên `district in districts` phải duyệt tuần tự, tốn $O(k)$ cho mỗi chuyến $\Rightarrow$ toàn hàm sẽ thành $O(n \cdot k)$, chậm hơn rất nhiều khi $n$ và $k$ lớn (ví dụ bài test 60.000 chuyến).

## 7. Thứ tự khóa

- Sau khi sửa, dict trả về có thứ tự khóa là: toàn bộ các quận trong `districts` theo đúng thứ tự ban đầu, và cuối cùng là `"Khác"` (nếu có ít nhất một chuyến ngoài danh sách).
- `"Khác"` luôn đứng cuối mà không cần sắp xếp vì từ Python 3.7+, `dict` **bảo toàn thứ tự chèn khóa**: ta chèn toàn bộ `districts` lúc khởi tạo trước, rồi mới chèn `"Khác"` lần đầu tiên trong vòng lặp duyệt `trips` (nếu có chuyến ngoài danh sách).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: `trips = []`, `districts = ["Ba Đình", "Cầu Giấy"]` | `groups = {"Ba Đình": [], "Cầu Giấy": []}`, `busiest = "Ba Đình"` | Đúng |
| Mọi chuyến đều ở quận ngoài danh sách: `trips = [("C1", "Đống Đa"), ("C2", "Thanh Xuân")]`, `districts = ["Ba Đình"]` | `groups = {"Ba Đình": [], "Khác": ["C1", "C2"]}`, `busiest = "Khác"` | Đúng |
| Danh sách quận rỗng: `trips = [("C1", "Ba Đình")]`, `districts = []` | `groups = {"Khác": ["C1"]}`, `busiest = "Khác"` (nếu `trips = []` thì `groups = {}`, `busiest = None`) | Đúng |
| Hai quận bằng số chuyến: `trips = [("C1", "Ba Đình"), ("C2", "Cầu Giấy")]`, `districts = ["Ba Đình", "Cầu Giấy"]` | `groups = {"Ba Đình": ["C1"], "Cầu Giấy": ["C2"]}`, `busiest = "Ba Đình"` | Đúng |
| Quận tên dài nhất nhưng ít chuyến nhất: `trips = [("C1", "Ba Đình"), ("C2", "Ba Đình")]`, `districts = ["Ba Đình", "Hai Bà Trưng"]` | `groups = {"Ba Đình": ["C1", "C2"], "Hai Bà Trưng": []}`, `busiest = "Ba Đình"` | Đúng |
