public class OrderProcessor {

    public void p(double a, int t) {

        if (t == 1) {

            double d = a * 0.1;

            double total = a - d;

             System.out.println("Total: " + total);

        } else {

             System.out.println("Total: " + a);

        }

    }

}   đánh giá giúp tôi đoạn code hiện tại, chỉ đưa ra nhận xét và chưa sửa code nhé

Nếu review như một Code Reviewer / QA Engineer, chưa sửa code mà chỉ nhận xét thì đoạn code này có thể chạy được, nhưng tồn tại khá nhiều vấn đề về readability, maintainability và thiết kế.

1. Vấn đề đặt tên (Naming)
   Tên hàm không có ý nghĩa
   public void p(double a, int t)
   p không cho biết hàm dùng để làm gì.
   Người đọc không thể hiểu mục đích nghiệp vụ.

Ví dụ:

processOrder()
calculateTotal()
applyDiscount()

sẽ dễ hiểu hơn nhiều.

Tên biến quá ngắn
double a
int t
double d

Người đọc phải tự suy đoán:

a là amount?
t là type?
d là discount?

Đây là dấu hiệu của code khó bảo trì.

2. Magic Number

Trong code xuất hiện:

if (t == 1)

và

a * 0.1

Đây là các magic number.

Người đọc không biết:

1

nghĩa là gì?

VIP?
Member?
Promotion?

Tương tự:

0.1

là:

10%?
Thuế?
Chiết khấu?

Không có giải thích nào trong code.

3. Thiếu ngữ nghĩa nghiệp vụ

Nhìn vào code:

if (t == 1)

không thể biết:

Tại sao loại 1 được giảm giá?

Các loại khác có ý nghĩa gì?

Code đang thể hiện cách làm, nhưng không thể hiện nghiệp vụ.

4. Trộn Business Logic và Presentation

Trong cùng một hàm:

double total = a - d;

và

System.out.println(...)

đang tồn tại đồng thời:

Business Logic
a - d
UI / Output
System.out.println(...)

Điều này làm code khó tái sử dụng.

Ví dụ sau này:

Web Application
REST API
Mobile App

sẽ không muốn in trực tiếp ra console.

5. Hàm không trả về kết quả
   public void p(...)

Hàm chỉ:

System.out.println(...)

mà không trả về:

double total

Điều này hạn chế khả năng sử dụng kết quả ở nơi khác.

6. Khả năng mở rộng kém

Hiện tại:

if (t == 1)

Giả sử sau này có:

1 = VIP
2 = Gold
3 = Platinum
4 = Student

Code sẽ nhanh chóng biến thành:

if (...)
else if (...)
else if (...)
else if (...)

=> khó bảo trì.

7. Thiếu Validation

Hiện tại không kiểm tra:

Giá trị âm
p(-1000, 1);

Kết quả:

Total: -900.0

Có thể không hợp lệ về mặt nghiệp vụ.

Giá trị đặc biệt của double
p(Double.NaN, 1);

hoặc

p(Double.POSITIVE_INFINITY, 1);

Hàm vẫn xử lý mà không cảnh báo.

8. Hard Code Discount
   double d = a * 0.1;

Tỷ lệ giảm giá bị ghi cứng.

Nếu doanh nghiệp đổi:

10% → 15%

phải sửa trực tiếp source code.

9. Thiếu JavaDoc / Comment

Không có mô tả:

/**
* ?
  */
  public void p(...)

Người khác đọc code sẽ khó hiểu:

Hàm dùng để làm gì?
Tham số có ý nghĩa gì?
Điều kiện áp dụng giảm giá là gì?
Đánh giá tổng thể
Tiêu chí	Đánh giá
Chạy được	✅
Đúng cú pháp Java	✅
Dễ đọc	❌
Naming	❌
Maintainability	❌
Khả năng mở rộng	⚠️
Validation	❌
Tách biệt nghiệp vụ và hiển thị	❌
Tuân thủ Clean Code	❌
Kết luận

Đây là đoạn code ở mức "chạy được nhưng chưa đạt chuẩn production". Vấn đề lớn nhất không nằm ở logic tính toán mà nằm ở:

Tên hàm và biến không có ý nghĩa.
Sử dụng magic number (1, 0.1).
Trộn xử lý nghiệp vụ với việc in ra màn hình.
Thiếu validation đầu vào.
Khó mở rộng khi nghiệp vụ giảm giá thay đổi.

Hãy refactor đoạn code này giúp tôi theo các nhận xét trên

Dựa trên các nhận xét ở trên, mình sẽ refactor theo các mục tiêu:

Đặt tên rõ nghĩa.
Loại bỏ magic number.
Tách Business Logic khỏi việc hiển thị.
Bổ sung validation.
Dễ mở rộng trong tương lai.
Tuân thủ Clean Code hơn.
Phiên bản refactor
public class OrderProcessor {

    private static final int DISCOUNT_CUSTOMER_TYPE = 1;
    private static final double DISCOUNT_RATE = 0.10;

    /**
     * Tính tổng tiền sau khi áp dụng giảm giá.
     *
     * @param amount       Số tiền ban đầu
     * @param customerType Loại khách hàng
     * @return Tổng tiền sau giảm giá
     */
    public double calculateTotal(double amount, int customerType) {

        validateAmount(amount);

        if (customerType == DISCOUNT_CUSTOMER_TYPE) {
            double discount = amount * DISCOUNT_RATE;
            return amount - discount;
        }

        return amount;
    }

    private void validateAmount(double amount) {

        if (amount < 0) {
            throw new IllegalArgumentException(
                    "Amount cannot be negative"
            );
        }

        if (Double.isNaN(amount) || Double.isInfinite(amount)) {
            throw new IllegalArgumentException(
                    "Amount must be a valid number"
            );
        }
    }
}
Cách sử dụng
public class Main {

    public static void main(String[] args) {

        OrderProcessor orderProcessor = new OrderProcessor();

        double total = orderProcessor.calculateTotal(1000, 1);

        System.out.println("Total: " + total);
    }
}

Output:

Total: 900.0
Refactor đã cải thiện những gì?
1. Tên hàm rõ nghĩa

Trước:

p(double a, int t)

Sau:

calculateTotal(double amount, int customerType)

Nhìn vào là hiểu ngay nghiệp vụ.

2. Tên biến rõ nghĩa

Trước:

a
t
d

Sau:

amount
customerType
discount

Không cần đoán ý nghĩa.

3. Loại bỏ Magic Number

Trước:

if (t == 1)
a * 0.1

Sau:

private static final int DISCOUNT_CUSTOMER_TYPE = 1;
private static final double DISCOUNT_RATE = 0.10;

Ý nghĩa nghiệp vụ rõ ràng hơn.

4. Tách Business Logic khỏi Output

Trước:

System.out.println(...)

nằm trong service.

Sau:

return total;

Service chỉ tính toán.

Việc hiển thị:

System.out.println(...)

được thực hiện ở lớp gọi.

Đây là cách làm chuẩn trong các dự án Spring Boot.

5. Validation đầu vào

Xử lý các trường hợp:

calculateTotal(-100, 1);
calculateTotal(Double.NaN, 1);
calculateTotal(Double.POSITIVE_INFINITY, 1);

thay vì cho ra kết quả vô nghĩa.

6. Dễ mở rộng hơn

Nếu sau này có:

1 = VIP
2 = Gold
3 = Platinum

có thể tiếp tục refactor thành:

enum CustomerType

hoặc

DiscountStrategy

mà không phải sửa toàn bộ code.

Nếu review theo tiêu chuẩn Java/Spring Boot production

Mình sẽ đánh giá phiên bản refactor này từ khoảng 4/10 → 7/10.

Để lên mức 8.5–9/10, bước tiếp theo là:

Dùng enum CustomerType thay cho int.
Dùng BigDecimal thay cho double (rất quan trọng với tiền tệ).
Áp dụng Strategy Pattern cho từng loại giảm giá.
Viết unit test bằng JUnit 5.