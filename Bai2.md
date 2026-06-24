Vì sao prompt thô có vấn đề
"Tôi bị lỗi NullPointerException ở PaymentProcessor, sửa hộ tôi."
Prompt này thiếu cả 2 thứ quan trọng nhất khi debug: mã nguồn thực tế và Stack Trace thực tế. Không có chúng, AI buộc phải tự bịa ra một class PaymentProcessor giả định để sửa — bản bịa đó gần như chắc chắn không khớp với code thật của bạn, dẫn đến lời sửa vô nghĩa hoặc sai hoàn toàn vị trí lỗi.
Prompt đã tối ưu theo cấu trúc 5 thành phần
[1. Vai trò - Persona]
Hãy đóng vai trò một Java Debugger chuyên nghiệp, có nhiều năm kinh nghiệm xử lý lỗi
runtime trong các dự án Spring Boot production.

[2. Ngữ cảnh - Context]
Tôi đang chạy thử nghiệm lớp PaymentProcessor và chương trình bị sập với lỗi
NullPointerException. Dưới đây là mã nguồn gây lỗi và Stack Trace thực tế từ console:

Mã nguồn:
import java.util.Map;

public class PaymentProcessor {
private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}

Stack Trace:
Exception in thread "main" java.lang.NullPointerException: Cannot invoke
"java.util.Map.get(Object)" because "this.exchangeRates" is null
at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)

[3. Nhiệm vụ - Task]
Hãy phân tích và sửa lỗi này.

[4. Ràng buộc - Constraints]
- Trước khi sửa code, hãy giải thích rõ nguyên nhân gốc rễ (Root Cause) của lỗi,
  dựa trên chính nội dung Stack Trace ở trên (chỉ rõ vì sao "this.exchangeRates" là null
  tại thời điểm gọi processPayment()).
- Cách sửa phải đảm bảo an toàn nhất: khởi tạo exchangeRates ngay khi khai báo,
  dùng ConcurrentHashMap (vì PaymentProcessor có khả năng được gọi từ nhiều luồng đồng thời
  trong môi trường Spring Boot, cần đảm bảo thread-safe).
- Việc sửa lỗi KHÔNG được phá vỡ tính bao đóng (Encapsulation) của OOP — không đổi field
  exchangeRates thành public, không thêm setter cho phép gán map từ bên ngoài một cách tùy ý
  mà không kiểm soát.
- Giữ nguyên chữ ký phương thức processPayment(String currency, double amount).

[5. Định dạng đầu ra - Format]
Trình bày theo đúng 2 phần:
1. Giải thích nguyên nhân gốc rễ (root cause).
2. Mã nguồn class PaymentProcessor đã sửa hoàn chỉnh.

Thực thi prompt — kết quả
1. Nguyên nhân gốc rễ
   Stack Trace nêu rõ: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null tại dòng PaymentProcessor.java:7.
   Field exchangeRates được khai báo (private Map<String, Double> exchangeRates;) nhưng không được khởi tạo (không có = new HashMap<>() hay tương tự, và không có constructor gán giá trị). Trong Java, một field tham chiếu (reference type) không được khởi tạo sẽ tự động mang giá trị mặc định là null. Khi processPayment() gọi exchangeRates.get(currency), JVM cố gọi method .get() trên một tham chiếu null — không có object thật nào trong heap để gọi method lên đó — dẫn đến NullPointerException ngay tại dòng 7, đúng như Stack Trace chỉ ra.
2. Mã nguồn đã sửa
   javaimport java.util.Map;
   import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    // Khởi tạo ngay tại khai báo bằng ConcurrentHashMap, đảm bảo:
    // - Không bao giờ null -> loại bỏ hoàn toàn nguy cơ NullPointerException ở đây
    // - Thread-safe khi nhiều request đồng thời gọi processPayment() trong môi trường Spring Boot
    private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    public double processPayment(String currency, double amount) {
        Double rate = exchangeRates.get(currency);

        // Vẫn cần kiểm tra trường hợp currency không tồn tại trong map
        // (map không null, nhưng key có thể không có -> get() trả về null)
        if (rate == null) {
            throw new IllegalArgumentException("Không tìm thấy tỷ giá cho đơn vị tiền tệ: " + currency);
        }

        return amount * rate;
    }

    // Cung cấp cách nạp dữ liệu có kiểm soát, không expose trực tiếp field ra ngoài
    // -> giữ nguyên tính bao đóng (Encapsulation)
    public void addExchangeRate(String currency, double rate) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Mã tiền tệ không hợp lệ");
        }
        if (rate <= 0) {
            throw new IllegalArgumentException("Tỷ giá phải lớn hơn 0");
        }
        exchangeRates.put(currency, rate);
    }