# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

## 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ tài chính
Trong các hệ thống E-commerce và Kế toán, thứ tự áp dụng các loại chiết khấu, thuế và phí không chỉ là vấn đề toán học mà còn là vấn đề pháp lý và chiến lược kinh doanh:
*   **Tránh thất thoát tài chính:** Nếu áp dụng chiết khấu % sau khi đã trừ các số tiền cố định (như coupon 50k), số tiền giảm giá sẽ ít hơn, có lợi cho doanh nghiệp nhưng có thể gây khó hiểu cho khách hàng. Ngược lại, nếu tính thuế VAT trên giá gốc trước chiết khấu, doanh nghiệp sẽ nộp thừa thuế và khách hàng phải trả giá cao vô lý.
*   **Tính hợp pháp (Compliance):** Thuế VAT luôn phải được tính trên giá trị giao dịch cuối cùng sau khi đã trừ hết các khoản giảm giá thương mại.
*   **Logic nghiệp vụ:** Các điều kiện miễn phí vận chuyển thường dựa trên giá trị đơn hàng sau giảm giá để đảm bảo biên lợi nhuận của đơn hàng vẫn đủ bao phủ chi phí vận chuyển.

---

## 2. Nội dung Prompt CoT (Designed Prompt)

> **Role:** Bạn là một Chuyên gia Phát triển Hệ thống Thanh toán (Payment System Developer).
>
> **Task:** Hãy xây dựng thuật toán tính tổng tiền đơn hàng cho SpeedyCart bằng kỹ thuật **Chain-of-Thought (Suy luận từng bước)**.
>
> **Context:** Hệ thống có các quy tắc: Giảm giá sản phẩm -> Coupon (giảm 10% tối đa 100k, min đơn 500k) -> Loyalty (Gold 5%, Platinum 10%) -> Thuế VAT (10%) -> Phí vận chuyển (30k cho 10km đầu, +5k mỗi km sau, free nếu đơn > 1tr trước thuế).
>
> **Yêu cầu suy luận từng bước (CoT):**
> 1. **Bước 1 - Phân tích logic:** Hãy xác định thứ tự thực hiện các bước tính toán sao cho logic và đúng nghiệp vụ kế toán nhất. Giải thích tại sao chọn thứ tự đó.
> 2. **Bước 2 - Công thức:** Thiết lập công thức chi tiết cho từng bước.
> 3. **Bước 3 - Dry-run (Chạy thử):** Tính toán thủ công cho đơn hàng: 
>    - 2 SP A (400k/sp, giảm 10%).
>    - 1 SP B (300k/sp, không giảm).
>    - Coupon giảm 50k (đơn min 500k).
>    - Khách Gold (giảm 5%).
>    - Khoảng cách: 12km.
> 4. **Bước 4 - Implementation:** Viết class Java `OrderCalculator` sử dụng `BigDecimal` để xử lý các phép tính trên.
>
> **Constraint:** Sử dụng `BigDecimal.ROUND_HALF_UP` cho các phép làm tròn và đảm bảo mã nguồn sạch, dễ bảo trì.

---

## 3. Minh chứng chạy thực tế (AI Response Log)

### Bước 1: Phân tích logic và thứ tự thực hiện
Để đảm bảo tính chính xác, thứ tự tính toán được xác định như sau:
1.  **Tổng tiền gốc (Subtotal):** Cộng dồn giá các sản phẩm.
2.  **Giảm giá sản phẩm (Product Discount):** Tính trực tiếp trên từng item. Đây là giá bán thực tế.
3.  **Mã giảm giá (Coupon):** Tính trên tổng đơn sau khi đã giảm giá từng sản phẩm.
4.  **Chiết khấu thành viên (Loyalty Discount):** Tính trên số tiền còn lại sau coupon (vì đây là ưu đãi dành cho đối tượng khách hàng cụ thể).
5.  **Phí vận chuyển (Shipping Fee):** Xác định dựa trên giá trị đơn hàng sau tất cả các chiết khấu nhưng trước thuế.
6.  **Thuế VAT:** Tính trên tổng giá trị cuối cùng của hàng hóa (trước ship).

### Bước 2: Công thức chi tiết
*   `Final_Product_Price = Original_Price * (1 - Discount_Rate)`
*   `Order_After_Product_Discount = Σ(Final_Product_Price)`
*   `Order_After_Coupon = Order_After_Product_Discount - Coupon_Value` (Nếu thỏa điều kiện min đơn)
*   `Order_After_Loyalty = Order_After_Coupon * (1 - Loyalty_Rate)`
*   `VAT = Order_After_Loyalty * 10%`
*   `Shipping = If(Order_After_Loyalty > 1M) then 0 else (30k + (km - 10) * 5k)`
*   **Total = Order_After_Loyalty + VAT + Shipping**

### Bước 3: Dry-run (Chạy thử với dữ liệu mẫu)
1.  **Tiền sản phẩm:**
    - SP A: 400,000 * 90% * 2 = 720,000 VND
    - SP B: 300,000 * 1 = 300,000 VND
    - **Tổng sau giảm SP = 1,020,000 VND**
2.  **Áp dụng Coupon:**
    - Điều kiện: 1,020,000 > 500,000 (Thỏa mãn).
    - Giảm 50,000 VND.
    - **Còn lại = 970,000 VND**
3.  **Loyalty (Gold - 5%):**
    - Giảm: 970,000 * 5% = 48,500 VND.
    - **Còn lại = 921,500 VND**
4.  **Phí vận chuyển (12km):**
    - Do 921,500 < 1,000,000 -> Không được miễn phí ship.
    - Phí = 30,000 + (12 - 10) * 5,000 = 40,000 VND.
5.  **Thuế VAT (10%):**
    - VAT = 921,500 * 10% = 92,150 VND.
6.  **Tổng cộng:**
    - Total = 921,500 (Gốc sau giảm) + 92,150 (VAT) + 40,000 (Ship) = **1,053,650 VND**.

### Bước 4: Implementation (Java BigDecimal)

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    public static BigDecimal calculateTotal(Order order) {
        // 1. Tính tổng tiền sau giảm giá sản phẩm
        BigDecimal subtotal = order.getItems().stream()
                .map(item -> item.getPrice()
                        .multiply(BigDecimal.ONE.subtract(item.getProductDiscount()))
                        .multiply(new BigDecimal(item.getQuantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);

        // 2. Áp dụng Coupon
        BigDecimal afterCoupon = subtotal;
        if (subtotal.compareTo(new BigDecimal("500000")) >= 0) {
            afterCoupon = subtotal.subtract(order.getCouponValue());
        }

        // 3. Loyalty Discount
        BigDecimal loyaltyDiscountRate = order.getCustomerTier().equals("GOLD") ? new BigDecimal("0.05") : 
                                       order.getCustomerTier().equals("PLATINUM") ? new BigDecimal("0.10") : BigDecimal.ZERO;
        BigDecimal afterLoyalty = afterCoupon.multiply(BigDecimal.ONE.subtract(loyaltyDiscountRate));

        // 4. Shipping Fee
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (afterLoyalty.compareTo(new BigDecimal("1000000")) < 0) {
            shippingFee = new BigDecimal("30000");
            if (order.getDistance() > 10) {
                BigDecimal extraKm = new BigDecimal(order.getDistance() - 10);
                shippingFee = shippingFee.add(extraKm.multiply(new BigDecimal("5000")));
            }
        }

        // 5. VAT (10% tính trên afterLoyalty)
        BigDecimal vat = afterLoyalty.multiply(new BigDecimal("0.10"));

        // 6. Tổng cuối cùng
        return afterLoyalty.add(vat).add(shippingFee).setScale(0, RoundingMode.HALF_UP);
    }
}
```
