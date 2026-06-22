## BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ - Fraud Detector)

### 1. Ý đồ thiết kế quy trình 2 bước
- **Bước 1 (Sinh mã nguồn - Khởi tạo Base):** Yêu cầu AI tập trung giải quyết bài toán nghiệp vụ một cách chính xác trước. Mục tiêu là đảm bảo logic chạy đúng theo yêu cầu (ngưỡng 100M VND và khoảng thời gian 10 phút khác vị trí), bắt được các lỗi ngoại lệ (edge cases) và sử dụng đúng API tiêu chuẩn (`LocalDateTime`). Ở bước này, do chưa có định mức về Big Data, AI thường sẽ "dễ dãi" viết thuật toán 2 vòng lặp lồng nhau `O(N^2)` để đạt mục tiêu kiểm tra chéo dễ dàng nhất.
- **Bước 2 (Kiểm toán & Tối ưu - Chuyên gia hóa):** Sau khi đã có bộ khung chạy đúng, tôi chuyển vai trò của AI thành *Chuyên gia Tối ưu Thuật toán*. Bước này trực tiếp giải quyết bài toán "dữ liệu lớn" (10,000+ records) bằng cách ép AI phân tích điểm yếu của code cũ (vòng lặp lồng) và "mớm" ý tưởng sử dụng cấu trúc dữ liệu (`Map`, `List` gom nhóm) kết hợp thuật toán sắp xếp (`Collections.sort`) để đạt được độ phức tạp lý tưởng là `O(N log N)`. Việc chia 2 bước giúp kiểm soát rủi ro AI viết thuật toán tối ưu ngay từ đầu nhưng lại làm vỡ hoặc sai logic nghiệp vụ gốc.

---

### 2. Nội dung Prompt

**Prompt Bước 1: Sinh mã nguồn (Code Generation Prompt)**
```text
Hãy đóng vai trò là một Kỹ sư Hệ thống Java. Nhiệm vụ của bạn là xây dựng lớp `FraudDetector` cho ứng dụng FinTech "SmartCheck". 
Lớp này phải chứa phương thức `public List<Transaction> detectFraud(List<Transaction> transactions)`.

Quy tắc gắn cờ giao dịch đáng ngờ (Fraud):
1. Giá trị của một giao dịch đơn lẻ > 100,000,000 VND.
2. Xuất hiện hai giao dịch liên tiếp trên cùng một thẻ (cùng `cardId`), thực hiện tại 2 vị trí địa lý khác nhau (`location` khác nhau), và khoảng cách thời gian giữa 2 giao dịch là dưới 10 phút. Cả 2 giao dịch này đều bị gắn cờ đáng ngờ.

Ràng buộc kỹ thuật:
- Sử dụng Java 8 Date Time API (`LocalDateTime`) để xử lý và tính toán chênh lệch thời gian.
- Bắt buộc xử lý an toàn các trường hợp dữ liệu lỗi biên (edge cases): danh sách `transactions` truyền vào là `null` hoặc rỗng, dữ liệu địa điểm (`location`) bị `null` hoặc rỗng.

Hãy sinh mã nguồn Java hoàn chỉnh thỏa mãn các yêu cầu trên. Giả định rằng model `Transaction` đã có sẵn các thuộc tính: `transactionId`, `cardId`, `amount`, `location`, `timestamp` (kiểu LocalDateTime). Hàm phải trả về danh sách các giao dịch bị gắn cờ đáng ngờ (đảm bảo loại bỏ phần tử trùng lặp).
```

**Prompt Bước 2: Kiểm chứng chéo hiệu năng (Performance Audit Prompt)**
```text
Tuyệt vời. Bây giờ hãy đổi sang đóng vai trò là một Chuyên gia Tối ưu Thuật toán (Algorithm Performance Expert). 

Trong đoạn mã `FraudDetector` bạn vừa sinh ra ở trên, nếu danh sách `transactions` có tới 10,000 hoặc 100,000 phần tử, thuật toán đối chiếu chéo sử dụng hai vòng lặp lồng nhau O(N^2) sẽ làm chậm hệ thống nghiêm trọng.

Yêu cầu:
1. Phân tích ngắn gọn tại sao vòng lặp lồng nhau lại là điểm nghẽn hiệu năng trong tình huống này.
2. Viết lại toàn bộ phương thức `detectFraud` để giảm độ phức tạp thời gian xuống O(N log N).
   *Gợi ý thuật toán:* Hãy gom nhóm (group) các giao dịch theo `cardId` trước (sử dụng Map), sau đó ở mỗi thẻ, hãy sắp xếp các giao dịch theo `timestamp` tăng dần, và lúc này bạn chỉ cần 1 vòng lặp để so sánh lân cận các cặp giao dịch liền kề nhau.
3. Cung cấp mã nguồn Java tối ưu cuối cùng.
```

---

### 3. Minh chứng thực tế (Log Chat mô phỏng)

#### [Người dùng]
*(Gửi Nội dung Prompt Bước 1)*

#### [AI Phản hồi Bước 1]
Dưới đây là mã nguồn `FraudDetector` được thiết kế theo yêu cầu của bạn. Tôi sử dụng 2 vòng lặp lồng nhau để đối chiếu chéo các giao dịch để kiểm tra điều kiện thời gian/địa lý.

```java
import java.time.LocalDateTime;
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        List<Transaction> suspicious = new ArrayList<>();

        // Xử lý dữ liệu biên
        if (transactions == null || transactions.isEmpty()) {
            return suspicious;
        }

        for (int i = 0; i < transactions.size(); i++) {
            Transaction t1 = transactions.get(i);

            // Quy tắc 1: Giao dịch đơn lẻ > 100,000,000 VND
            if (t1.getAmount() > 100_000_000) {
                suspicious.add(t1);
            }

            // Quy tắc 2: Kiểm tra chéo với các giao dịch khác
            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction t2 = transactions.get(j);

                // Cùng thẻ
                if (t1.getCardId() != null && t1.getCardId().equals(t2.getCardId())) {
                    
                    // Địa điểm hợp lệ và khác nhau
                    if (isValidLocation(t1.getLocation()) && isValidLocation(t2.getLocation())
                            && !t1.getLocation().equalsIgnoreCase(t2.getLocation())) {

                        // Khoảng cách thời gian dưới 10 phút
                        long minutesDiff = Math.abs(ChronoUnit.MINUTES.between(t1.getTimestamp(), t2.getTimestamp()));
                        if (minutesDiff < 10) {
                            suspicious.add(t1);
                            suspicious.add(t2);
                        }
                    }
                }
            }
        }

        // Loại bỏ trùng lặp bằng Stream API
        return suspicious.stream().distinct().collect(Collectors.toList());
    }

    private boolean isValidLocation(String location) {
        return location != null && !location.trim().isEmpty();
    }
}
```

#### [Người dùng]
*(Gửi Nội dung Prompt Bước 2)*

#### [AI Phản hồi Bước 2]

**1. Phân tích điểm nghẽn hiệu năng O(N^2)**
Thuật toán ở Bước 1 dùng hai vòng lặp lồng nhau quét mọi cặp giao dịch. Nếu $N = 10,000$, số lần lặp kiểm tra là $\approx 50,000,000$ lần. Điều này làm lãng phí CPU rất lớn vì chúng ta đang phải so sánh chéo cả những giao dịch vốn không cùng `cardId` hoặc đã cách nhau quá xa về mặt thời gian, dẫn đến thời gian xử lý tăng theo cấp số nhân.

**2. Giải pháp và Mã nguồn Tối ưu O(N log N)**
Thay vì quét chéo toàn bộ, tôi đã chia để trị: 
1. Phân loại giao dịch theo thẻ (O(N)).
2. Sắp xếp giao dịch của từng thẻ theo dòng thời gian (Trung bình là O(K log K) cho mỗi thẻ). Tổng thời gian cho toàn hệ thống duy trì ở mức O(N log N).
3. Duyệt mảng tuyến tính O(N) và chỉ so sánh 2 giao dịch đứng sát cạnh nhau.

```java
import java.time.LocalDateTime;
import java.time.temporal.ChronoUnit;
import java.util.*;
import java.util.stream.Collectors;

public class FraudDetector {

    public List<Transaction> detectFraud(List<Transaction> transactions) {
        if (transactions == null || transactions.isEmpty()) {
            return Collections.emptyList();
        }

        // Sử dụng Set để tự động loại bỏ giao dịch trùng lặp khi add()
        Set<Transaction> suspiciousTransactions = new HashSet<>();

        // Bước 1: Gom nhóm theo CardId (O(N))
        Map<String, List<Transaction>> transactionsByCard = transactions.stream()
                .filter(t -> t.getCardId() != null)
                .collect(Collectors.groupingBy(Transaction::getCardId));

        // Bước 2: Xử lý riêng từng CardId
        for (List<Transaction> cardTransactions : transactionsByCard.values()) {
            
            // Sắp xếp các giao dịch theo dòng thời gian tăng dần (O(K log K))
            cardTransactions.sort(Comparator.comparing(Transaction::getTimestamp));

            for (int i = 0; i < cardTransactions.size(); i++) {
                Transaction current = cardTransactions.get(i);

                // Quy tắc 1: Kiểm tra ngưỡng 100M VND
                if (current.getAmount() > 100_000_000) {
                    suspiciousTransactions.add(current);
                }

                // Quy tắc 2: Chỉ cần so sánh với giao dịch NGAY LIỀN SAU ĐÓ (O(1) cho mỗi vòng lặp)
                if (i < cardTransactions.size() - 1) {
                    Transaction next = cardTransactions.get(i + 1);

                    if (isValidLocation(current.getLocation()) && isValidLocation(next.getLocation())
                            && !current.getLocation().equalsIgnoreCase(next.getLocation())) {
                        
                        long minutesDiff = Math.abs(ChronoUnit.MINUTES.between(current.getTimestamp(), next.getTimestamp()));
                        if (minutesDiff < 10) {
                            suspiciousTransactions.add(current);
                            suspiciousTransactions.add(next);
                        }
                    }
                }
            }
        }

        return new ArrayList<>(suspiciousTransactions);
    }

    private boolean isValidLocation(String location) {
        return location != null && !location.trim().isEmpty();
    }
}
```
