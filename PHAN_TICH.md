# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | orders (list các bộ (mã, trạng thái)) | số đơn đã xóa (int), sửa trực tiếp list | đơn hủy liền nhau xóa hết không sót, toàn bộ hủy thành [], không có trả 0 |
| `keep_last` | orders (list), k (int) | số đơn đã bỏ (int), sửa trực tiếp list | k >= len trả 0 và giữ nguyên, k <= 0 xóa hết thành [] |
| `cleanup_message` | orders (list), k (int) | "Đã xóa X đơn hủy, bỏ Y đơn cũ, còn Z đơn." | chạy cả hai bước trên chính list đó, giữ nguyên tham chiếu `is` |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

Chạy thử bản cũ dùng `for i` và `orders.remove(...)` trên ví dụ 7 đơn:
Khi xóa `GF2` ở vị trí 1, Python dồn `GF3` lên vị trí 1. Vòng lặp tăng chỉ số sang 2 nên nhảy qua mất `GF3` (đơn hủy liền nhau).
Mỗi lần gọi `remove` phải tìm từ đầu rồi dồn hết các phần tử phía sau lên 1 ô, nên nếu có nhiều đơn hủy trên 200.000 đơn sẽ phải dịch khoảng `O(n^2)` lượt (hàng tỷ lần dịch, quá 1 giây).

Đề xuất viết `orders = [o for o in orders if not is_cancelled(o[1])]` bên trong hàm:
Cách này tạo ra một list mới và chỉ gán lại tên biến cục bộ `orders` trong hàm, còn biến bên ngoài vẫn trỏ vào list cũ không hề thay đổi (`same is orders` vẫn True nhưng nội dung bên ngoài không đổi, hoặc nếu trả về thì `same is new_orders` là False). Không đạt yêu cầu sửa tại chỗ.

## 3. Cách dọn một lượt; chạy tay ví dụ

Dùng hai biến chỉ số `doc` (đọc từ 0 đến hết list) và `ghi` (bắt đầu từ 0). Gặp đơn chưa hủy thì chép `orders[ghi] = orders[doc]` rồi tăng `ghi` lên 1. Cuối vòng lặp cắt bỏ phần thừa bằng `del orders[ghi:]`.

| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---|---|---|
| 1 | 0 (GF1, DONE) | 0 -> 1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| 2 | 1 (GF2, CANCELLED) | 1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| 3 | 2 (GF3, cancelled) | 1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| 4 | 3 (GF4, DONE) | 1 -> 2 | [GF1, GF4, GF3, GF4, GF5, GF6, GF7] |
| 5 | 4 (GF5, PENDING) | 2 -> 3 | [GF1, GF4, GF5, GF4, GF5, GF6, GF7] |
| 6 | 5 (GF6, Cancelled) | 3 | [GF1, GF4, GF5, GF4, GF5, GF6, GF7] |
| 7 | 6 (GF7, DONE) | 3 -> 4 | [GF1, GF4, GF5, GF7, GF5, GF6, GF7] |
| Cắt đuôi | - | 4 | [GF1, GF4, GF5, GF7] |

Lệnh cắt đuôi `del orders[ghi:]` chỉ xóa `n - ghi` phần tử ở cuối mảng nên tốn tối đa `O(n)` thao tác, không làm đổi Big-O của cả hàm (vẫn là `O(n)`).

## 4. keep_last có ghi đè không

Không bị ghi đè. Vì `bo = n - k >= 0`, ta chép từ trái sang phải `orders[i] = orders[bo + i]` với `i` từ `0` đến `k - 1`. Vị trí đọc `bo + i` luôn nằm ở bên phải (lớn hơn hoặc bằng vị trí ghi `i`), nên phần tử chưa đọc không bao giờ bị ghi đè trước khi tới lượt nó.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| 7 đơn mẫu, k = 3 | "Đã xóa 3 đơn hủy, bỏ 1 đơn cũ, còn 3 đơn.", còn GF4, GF5, GF7 | đúng |
| Không có đơn hủy `[("A", "DONE")]` | trả 0, giữ nguyên `[("A", "DONE")]` | đúng |
| Toàn bộ hủy `[("A", "CANCELLED"), ("B", "cancelled")]` | trả 2, thành `[]` | đúng |
| `keep_last([1, 2, 3], 5)` | trả 0, giữ nguyên `[1, 2, 3]` | đúng |
| `keep_last([1, 2, 3], 0)` và `k = -4` | xóa hết thành `[]` | đúng |
| 200.000 đơn, k = 1.000 | xóa 66.667, bỏ 132.333, còn 1.000 đơn trong dưới 1 giây | đạt trong ~0.04 giây |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ | O(n^2) | O(1) |
| remove_cancelled | O(n) | O(1) |
| keep_last | O(k) (cắt đuôi O(n - k)) -> tổng O(n) | O(1) |
