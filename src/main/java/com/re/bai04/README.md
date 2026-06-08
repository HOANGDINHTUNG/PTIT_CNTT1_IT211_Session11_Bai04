# Phân tích tác động của các loại độ phủ mã nguồn

## Phần 1 - Phân tích logic

### 1. Tại sao Line Coverage cao (90%) nhưng vẫn tiềm ẩn nhiều bug logic?
Line Coverage (độ phủ dòng) chỉ đơn thuần đếm số lượng các dòng code đã được chạy qua ít nhất một lần trong quá trình thực thi bộ test.

**Vấn đề nằm ở chỗ:**
* Việc một dòng code được "chạy qua" không đồng nghĩa với việc nó đã được chạy trong mọi bối cảnh và điều kiện dữ liệu (state/context) khác nhau.
* Line Coverage không quan tâm đến các luồng thực thi (control flow). Nó bỏ qua hoàn toàn các kịch bản mà ở đó một điều kiện bị sai (`false`).
* Khi hệ thống có các quy tắc nghiệp vụ phức tạp, các lỗi nghiêm trọng thường không nằm ở những dòng code được viết ra, mà nằm ở **những kịch bản chưa được viết code để xử lý** (implicit paths). Khách hàng trên môi trường staging thường vô tình kích hoạt các kịch bản `false` này, dẫn đến crash hoặc sai lệch dữ liệu.

### 2. Sự khác nhau giữa Line Coverage và Branch Coverage

| Đặc điểm | Line Coverage (Độ phủ dòng) | Branch Coverage (Độ phủ nhánh) |
| :--- | :--- | :--- |
| **Định nghĩa** | Tỷ lệ phần trăm các dòng code được thực thi ít nhất một lần. | Tỷ lệ phần trăm các nhánh logic (đúng/sai) được thực thi trong các cấu trúc rẽ nhánh (if, switch, vòng lặp). |
| **Trọng tâm** | "Mã nguồn này có được gọi đến không?" | "Tất cả các con đường có thể đi qua mã nguồn này đã được đi qua chưa?" |
| **Công thức tính** | (Số dòng code đã chạy / Tổng số dòng code) * 100% | (Số nhánh đã chạy / Tổng số nhánh logic) * 100% |
| **Khả năng bắt lỗi** | Thấp - Trung bình. Dễ dàng đạt 100% nhưng vẫn sót nhiều lỗi. | Cao. Bắt buộc QA/Dev phải suy nghĩ về các trường hợp ngoại lệ, edge cases. |

### 3. Tại sao theo dõi Branch Coverage lại quan trọng hơn?
Với mục tiêu giảm thiểu xuống **dưới 2 lỗi nghiêm trọng mỗi tháng** trên staging, hệ thống cần sự chặt chẽ tối đa. Branch Coverage ép buộc đội ngũ phát triển phải đối mặt với các nhánh điều kiện âm (negative paths).
* Trong hệ thống quản lý đơn hàng, nghiệp vụ luôn đi kèm với rẽ nhánh: "Nếu khách VIP thì...", "Nếu kho hết hàng thì...", "Nếu thanh toán thất bại thì...".
* Branch Coverage đảm bảo rằng bạn không chỉ kiểm tra kịch bản "Happy Path" (khi mọi thứ đều True và suôn sẻ), mà còn bắt buộc phải có test case cho trường hợp lỗi (False). Điều này trực tiếp đáp ứng quy tắc nghiệp vụ: *"Các điều kiện rẽ nhánh phải được kiểm tra cẩn thận cả hai nhánh"*.

---

### 4. Ví dụ minh họa (Line Coverage cao nhưng Branch Coverage thấp)

Dưới đây là 2 đoạn mã minh họa cho thấy sự "đánh lừa" của Line Coverage.

**Ví dụ 1: Nhánh `else` bị ẩn (Implicit else)**

```java
public double calculateDiscount(double orderTotal, boolean isVipCustomer) {
    double discount = 0.0;
    
    // Khối IF này chỉ có nhánh True, không có nhánh False rõ ràng
    if (isVipCustomer) { 
        discount = orderTotal * 0.1; // Giảm giá 10%
    }
    
    return orderTotal - discount;
}
```

> **Phân tích:**
> * **Line Coverage (100%):** Chỉ cần viết 1 test case với `orderTotal = 1000` và `isVipCustomer = true`. Tất cả các dòng code (từ khai báo biến, vào trong IF, và return) đều được chạy qua. Dev báo cáo 100% Line Coverage.
> * **Lỗ hổng:** Chúng ta chưa hề test trường hợp khách hàng bình thường (`isVipCustomer = false`).
> * **Cách Branch Coverage phát hiện:** Branch Coverage sẽ cảnh báo độ phủ nhánh chỉ đạt **50%**, vì điều kiện `if (isVipCustomer)` mới chỉ được đánh giá ở trường hợp `true`, nhánh `false` bị bỏ qua. Nhờ đó, QA sẽ yêu cầu viết thêm test case cho khách không phải VIP.

**Ví dụ 2: Lỗi rẽ nhánh liên tiếp (Sequential Branches)**

```javascript
function calculateShippingFee(distanceKm, isExpress) {
    let fee = 15000; // Phí cơ bản
    
    if (distanceKm > 10) {
        fee += 10000; // Phụ phí đường xa
    }
    
    if (isExpress) {
        fee += 20000; // Phụ phí giao gấp
    }
    
    return fee;
}
```

> **Phân tích:**
> * **Line Coverage (100%):** Chỉ cần 1 test case duy nhất: `distanceKm = 15` và `isExpress = true`. Test case này chạy xuyên qua cả 2 lệnh `if` và thực thi toàn bộ các phép cộng. Tất cả các dòng code sáng đèn xanh.
> * **Lỗ hổng:** Code này có 2 lệnh `if` độc lập, tạo ra 4 con đường logic khác nhau (Đường xa & Gấp, Đường xa & Không gấp, Gần & Gấp, Gần & Không gấp). Test case trên chỉ mới đi 1 đường duy nhất. Điều gì xảy ra nếu giao hàng gần (`distanceKm < 10`) nhưng lại chọn giao gấp? Liệu logic tính toán có bị sai sót gì ở mảng dữ liệu khác không? Line Coverage không thể trả lời.
> * **Cách Branch Coverage phát hiện:** Công cụ sẽ báo cáo rằng mỗi lệnh `if` đều còn một nhánh `false` chưa được chạm tới. Tỷ lệ Branch Coverage lúc này chỉ là **50%** (chạy được 2/4 nhánh). Để đạt 100% Branch Coverage, đội dev bắt buộc phải bổ sung thêm ít nhất 2 đến 3 test cases nữa để bao phủ toàn bộ các tổ hợp trạng thái.

---

## Phần 2 - Thực thi

*(Để trống)*