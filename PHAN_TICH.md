# BT4 - Phân tích tác động của các loại độ phủ mã nguồn

## 1. Vì sao Line Coverage cao (90%) vẫn còn nhiều bug logic?

**Line Coverage** chỉ đo *dòng mã đã được thực thi ít nhất một lần* khi chạy test. Nó **không** đảm bảo:

- Mọi **nhánh** điều kiện (`if` true/false) đã được kiểm tra.
- Mọi **tổ hợp điều kiện** (AND/OR nhiều biến) đã được cover.
- **Giá trị biên** (0, 1, max, ngưỡng 10 km, 50 km…) đã có test.
- **Hành vi nghiệp vụ** đúng — test có thể chạy qua dòng nhưng assert sai hoặc quá chung chung.

Ví dụ thực tế từ các bài trước:

- Test chỉ gọi `calculateFee(2, 20)` → chạy hết các dòng trong `if/else` nhưng **không** phát hiện lỗi `Math.floor` với 1,5 kg vì chưa có case số lẻ.
- Test mock `save` nhưng không `verify(save)` → dòng `save` có thể bị bỏ qua hoặc test “happy path” giả che lỗi quên persist.

Do đó **90% line** có thể chỉ phản ánh “code đã chạy”, không phản ánh “logic đã đúng trong mọi nhánh”.

---

## 2. Phân biệt Line Coverage và Branch Coverage

| Tiêu chí | Line Coverage | Branch Coverage |
|----------|---------------|-----------------|
| Đơn vị đo | Dòng lệnh | Nhánh rẽ (true/false của `if`, `switch`, vòng lặp, `?:`) |
| Câu hỏi trả lời | “Dòng này đã chạy chưa?” | “Mỗi hướng rẽ đã chạy chưa?” |
| Ví dụ `if (x > 0)` | Một test `x=1` có thể cover cả khối `if` | Cần thêm test `x<=0` để cover nhánh false |
| Liên quan bug logic | Yếu với điều kiện phức tạp | Mạnh hơn — bắt nhánh chưa test |

**Line Coverage ≥ Branch Coverage** về mặt “dễ đạt”: có thể đạt line cao trong khi branch thấp.

---

## 3. Vì sao Branch Coverage quan trọng hơn để tìm lỗi logic?

Lỗi nghiệp vụ thường nằm ở **quyết định rẽ nhánh**:

- `distanceKm < 10` vs `>= 10` vs `>= 50`
- `newStock < 0` vs hợp lệ
- `productOpt.isEmpty()` vs có sản phẩm

Nếu chỉ test nhánh “đường chính”, nhánh **biên** hoặc **lỗi** không chạy → bug lọt staging. Branch Coverage buộc đội QA/dev nghĩ tới **cả hai hướng** của mỗi điều kiện, gần với kỹ thuật **decision coverage** hơn là “chạy cho đủ dòng”.

Mục tiêu dự án (*< 2 lỗi nghiêm trọng/tháng trên staging*) cần metric gắn với **rủi ro nghiệp vụ** — branch + test theo kịch bản happy/unhappy phù hợp hơn line đơn thuần.

---

## 4. Hai ví dụ minh họa

### Ví dụ 1 — Phí giảm theo bậc (Java)

```java
public int discount(boolean isVip, int amount) {
    if (isVip) {
        return amount / 2;      // nhánh VIP
    }
    return amount;              // nhánh thường
}
```

**Test duy nhất:** `discount(true, 100)` → kết quả 50.

- **Line Coverage:** 100% (cả hai nhánh `return` trong `if` và sau `if` — thực ra chỉ chạy nhánh `if`; dòng `return amount` chỉ chạy nếu test `isVip=false`).
- Nếu chỉ test VIP: line có thể ~67%, nhưng **branch false của `isVip` chưa test** → khách không VIP vẫn có thể bị áp giảm 50% nếu ai đó sửa nhầm điều kiện và test không bắt.

**Test bổ sung:** `discount(false, 100)` → branch coverage đủ, phát hiện lỗi gán nhầm điều kiện.

**Thiếu sót Line:** Một dòng trong khối `if` đã chạy → báo “đủ” dù logic nhánh kia chưa kiểm chứng.

---

### Ví dụ 2 — Cập nhật tồn kho (JavaScript)

```javascript
function updateStock(current, delta) {
  const next = current + delta;
  if (next < 0) {
    throw new Error('negative');
  }
  // save(next);  // giả sử quên gọi
  return next;
}
```

**Test:** `updateStock(10, -3)` → return 7, không ném lỗi.

- **Line Coverage:** Cao — đã chạy `next`, `if (next < 0)` (false), `return`.
- **Branch:** Nhánh `next < 0` **true** chưa test → không phát hiện message lỗi sai hoặc exception type sai.
- **Bug logic khác:** Không `save` — line coverage **không** biết DB có được ghi hay không; cần **interaction test** / verify mock.

**Branch Coverage** với `updateStock(5, -10)` sẽ ép chạy nhánh `throw`, phát hiện contract lỗi sai sớm hơn.

---

## Kết luận

Line Coverage cao là **chỉ báo cần thiết nhưng không đủ**. Kết hợp **Branch Coverage**, test happy/unhappy, giá trị biên và kiểm thử tương tác (mock `verify`) mới giảm lỗi logic trên staging. Phần 2 (thực thi) để trống theo đề bài.
