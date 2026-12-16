# Phân tích và thiết kế: hàng chờ ưu tiên khách TikiNOW

## 1. Input / Output

| Hàm / phương thức | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add(code, is_vip=False)` | code: str, is_vip: bool | True (đã thêm vào cuối hàng tương ứng) | False nếu mã đã có trong vip hoặc normal (bẫy 4) |
| `serve()` | không | mã khách (str) được phục vụ theo quy tắc | None khi cả hai hàng rỗng (bẫy 5) |
| `waiting()` | không | (số VIP đang chờ, số thường đang chờ) | (0, 0) khi rỗng |
| `serve_all(desk)` | desk: PriorityDesk | list mã theo thứ tự phục vụ đến hết | [] khi desk rỗng |

## 2. Thông tin lưu thêm; bảng điều kiện chọn hàng

Ngoài hai hàng `vip` và `normal`, cần lưu:
- `vip_streak`: số VIP đã phục vụ liên tiếp (reset về 0 sau khi phục vụ khách thường)
- `_codes`: set các mã đang chờ để kiểm tra trùng O(1)

| VIP đang chờ | Thường đang chờ | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|
| Có | Có | < VIP_STREAK | VIP (streak += 1) |
| Có | Có | >= VIP_STREAK | Thường (streak = 0) |
| Có | Không | bất kỳ | VIP (streak += 1) |
| Không | Có | bất kỳ | Thường (streak = 0) |
| Không | Không | bất kỳ | None |

## 3. Chạy tay ví dụ và bẫy 3

Ví dụ mục 2.4: Thường T1,T2 | VIP V1..V5

| Lượt | Hàng VIP | Hàng thường | Số VIP liên tiếp | Phục vụ |
|---|---|---|---|---|
| 0 | V1 V2 V3 V4 V5 | T1 T2 | 0 | - |
| 1 | V2 V3 V4 V5 | T1 T2 | 1 | V1 |
| 2 | V3 V4 V5 | T1 T2 | 2 | V2 |
| 3 | V4 V5 | T1 T2 | 3 | V3 |
| 4 | V4 V5 | T2 | 0 | T1 |
| 5 | V5 | T2 | 1 | V4 |
| 6 | (rỗng) | T2 | 2 | V5 |
| 7 | (rỗng) | (rỗng) | 0 | T2 |

Bẫy 3 (đã phục vụ 3 VIP khi chưa có thường, rồi thường vào):
- Phục vụ V1,V2,V3 (streak=3), normal rỗng.
- add("T1") -> normal = [T1]
- serve() tiếp: vì streak>=3 và có thường -> phục vụ T1 ngay, streak=0.

## 4. Vì sao dùng deque

- `append` (thêm cuối) và `popleft` (lấy đầu) đều O(1).
- list dùng `pop(0)` là O(n) vì phải dời toàn bộ phần tử.
- Với hàng đợi FIFO thuần, deque là cấu trúc phù hợp và đủ nhanh cho 8000 khách trong 1 giây.

Nếu đổi quy tắc thành "5 VIP rồi 2 khách thường":
- Chỉ cần sửa hằng `VIP_STREAK = 5` và thêm biến đếm số thường liên tiếp (hoặc logic phục vụ 2 thường sau khi đủ 5 VIP).
- Cách viết tốt: giữ mọi con số ở hằng số / cấu hình, logic chỉ so sánh với hằng → đổi số không đụng logic.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| VIP=[V1], Thường=[T1] | [V1, T1] | [V1, T1] |
| VIP=V1..V5, Thường=T1,T2 | [V1,V2,V3,T1,V4,V5,T2] | [V1,V2,V3,T1,V4,V5,T2] |
| Chỉ VIP V1..V4 | [V1,V2,V3,V4] | [V1,V2,V3,V4] |
| Chỉ thường T1,T2 | [T1,T2] | [T1,T2] |
| Phục vụ 3 VIP rồi add thêm V4..V7 + T2 (bẫy 2) | [T1,V4,V5,V6,T2,V7] | [T1,V4,V5,V6,T2,V7] |
| add trùng mã | False, waiting không đổi | False, waiting không đổi |
| serve khi rỗng | None | None |
| 2000 thường + 6000 VIP | 8000 phần tử, đầu [V0,V1,V2,T0,V3] | đúng, < 1s |

## 6. Độ phức tạp

- `add`: kiểm tra trùng O(1) nhờ set + append O(1) → **O(1)**
- `serve`: chỉ popleft và cập nhật biến → **O(1)**
- `waiting`: len(deque) O(1) → **O(1)**
- `serve_all`: gọi serve đúng (v + t) lần → **O(v + t)**

Với v, t là số khách VIP và thường đang chờ.
