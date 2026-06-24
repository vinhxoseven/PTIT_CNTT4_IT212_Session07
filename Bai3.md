Nhóm lỗiVấn đề cụ thểHậu quả thực tếNaming ConventionTên hàm gen, tham số f, out, biến r, l, t, p, amt — toàn viết tắt, không mang ý nghĩa nghiệp vụNgười đọc code (kể cả chính tác giả sau 6 tháng) không thể hiểu ý nghĩa biến mà không phải lần ngược lại toàn bộ logic — vi phạm nguyên tắc "code tự giải thích"SRP (Single Responsibility Principle)Một method gen() duy nhất làm cả 3 việc: đọc file, tính toán lọc đơn hàng, ghi file kết quảKhông thể test riêng từng phần (ví dụ test logic tính tổng mà không cần file thật); khi cần đổi nguồn đọc (ví dụ đọc từ DB thay vì file CSV), phải sửa lẫn vào logic tính toán — rủi ro lan lỗi caoException Handlingthrows Exception chung cho mọi loại lỗi; không bắt riêng IOException (lỗi đọc/ghi file) và NumberFormatException (Double.parseDouble(p[1]) nếu dữ liệu không phải số)Một dòng dữ liệu lỗi format sẽ làm sập toàn bộ chương trình (không xử lý dòng nào tiếp theo), trong khi đúng ra hệ thống nên bỏ qua dòng lỗi và tiếp tục xử lý các dòng hợp lệ khácValidation đầu vàoKhông kiểm tra p.length trước khi truy cập p[0], p[1], p[2]Nếu một dòng CSV thiếu cột (ví dụ chỉ có 2 trường thay vì 3), code ném ArrayIndexOutOfBoundsException ngay, không có cảnh báo rõ nghĩaResource ManagementDùng close() thủ công cho BufferedReader và PrintWriter, không dùng try-with-resourcesNếu có exception xảy ra giữa lúc đọc/ghi, close() không được gọi → rò rỉ resource (file handle bị giữ, có thể gây lỗi khi file bị khóa ở lần chạy sau)LoggingDùng System.out.println() để báo trạng tháiKhông có mức độ log (INFO/WARN/ERROR), không thể tắt/bật theo môi trường, không ghi được vào file log tập trung — không đạt chuẩn observability của hệ thống doanh nghiệpHardcode & Magic NumberNgưỡng amt > 100 và chuỗi trạng thái "COMPLETED" được viết cứng trong logicKhi nghiệp vụ thay đổi ngưỡng hoặc trạng thái hợp lệ, phải sửa trực tiếp vào code và build lại, không thể cấu hình độngCấu trúc lồng nhau (Nested Conditionals)if lồng trong while lồng trong if — độ phức tạp cyclomatic caoKhó đọc, khó mở rộng thêm điều kiện lọc mới mà không làm tăng thêm độ lồng

Chuỗi 3 Prompt cải tiến đầu ra
Vòng 1 — Robustness (Validation + Exception Handling an toàn)
Đây là đoạn code Java xử lý đọc file đơn hàng, tính tổng và ghi báo cáo, hiện chưa có
xử lý lỗi nào, dễ sập toàn bộ chương trình khi gặp dữ liệu lỗi:

import java.io.*;

import java.util.*;



public class ReportGenerator {

    public void gen(String f, String out) throws Exception {

        BufferedReader r = new BufferedReader(new FileReader(f));

        String l;

        double t = 0;

        List<String> list = new ArrayList<>();

        while ((l = r.readLine()) != null) {

            String[] p = l.split(",");

            if (p[2].equals("COMPLETED")) {

                double amt = Double.parseDouble(p[1]);

                if (amt > 100) {

                    t += amt;

                    list.add(p[0]);

                }

            }

        }

        r.close();

        PrintWriter w = new PrintWriter(new FileWriter(out));

        w.println("Total: " + t);

        for (String id : list) {

            w.println("Order ID: " + id);

        }

        w.close();

        System.out.println("Done processing " + f);

    }

}

Hãy cải tiến đoạn code này với các yêu cầu sau, CHƯA cần tách lớp/method ở bước này,
chỉ tập trung vào việc xử lý lỗi an toàn:

1. Trước khi xử lý mỗi dòng dữ liệu, kiểm tra số lượng trường (p.length) có đủ 3 cột không.
   Nếu thiếu, bỏ qua dòng đó và ghi nhận lỗi (chưa cần logging chuẩn, có thể tạm dùng comment
   đánh dấu chỗ sẽ log ở vòng sau).
2. Bắt riêng IOException khi đọc/ghi file — nếu lỗi xảy ra ở việc mở file đầu vào hoặc file
   đầu ra, dừng xử lý và thông báo rõ file nào gây lỗi.
3. Bắt riêng NumberFormatException khi parse amount (Double.parseDouble) — nếu một dòng có
   amount không hợp lệ (không parse được thành số), BỎ QUA dòng đó và tiếp tục xử lý các
   dòng còn lại, KHÔNG làm sập toàn bộ luồng xử lý.
4. Dùng try-with-resources cho BufferedReader và PrintWriter để đảm bảo file luôn được đóng
   đúng cách kể cả khi có exception xảy ra giữa quá trình xử lý.
5. Không thay đổi logic nghiệp vụ cốt lõi (lọc đơn COMPLETED, amount > 100, tính tổng,
   ghi danh sách order ID) — chỉ bổ sung lớp bảo vệ an toàn xung quanh logic đó.

Trả về đầy đủ class ReportGenerator đã cập nhật.
Vòng 2 — Clean Code & SRP (Tách trách nhiệm + đặt tên rõ nghĩa)
Dựa trên đoạn code ReportGenerator đã có xử lý lỗi an toàn ở bước trước
(dán lại code vòng 1 vào đây), hãy tiếp tục refactor theo 2 yêu cầu:

1. (SRP - Single Responsibility Principle) Tách lớp ReportGenerator hiện tại đang làm 3 việc
   (đọc file, tính toán, ghi file) thành các thành phần riêng biệt, mỗi thành phần chỉ đảm
   nhận đúng 1 nhiệm vụ:
    - Một class/method chuyên đọc file đầu vào và parse thành danh sách đối tượng dữ liệu
      (ví dụ: OrderRecordReader đọc và trả về List<OrderRecord>, với OrderRecord là 1 class
      hoặc record gồm orderId, amount, status).
    - Một class/method chuyên xử lý logic lọc và tính toán (ví dụ: OrderReportCalculator
      nhận List<OrderRecord>, trả về kết quả tổng hợp gồm tổng tiền và danh sách order ID hợp lệ).
    - Một class/method chuyên ghi kết quả ra file báo cáo (ví dụ: ReportFileWriter).
    - Class ReportGenerator (hoặc đổi tên phù hợp hơn nếu cần) chỉ đóng vai trò điều phối
      (orchestration) - gọi lần lượt 3 thành phần trên, không tự viết logic đọc/tính/ghi trực tiếp.

2. (Naming Convention) Đổi toàn bộ tên biến/tham số viết tắt khó hiểu (f, out, r, l, t, p, amt...)
   sang tên rõ nghĩa theo chuẩn camelCase, phản ánh đúng ý nghĩa nghiệp vụ
   (ví dụ: inputFilePath, outputFilePath, totalAmount, fields, orderAmount...).

Giữ nguyên toàn bộ logic xử lý lỗi đã xây dựng ở bước trước (validate độ dài dòng, bắt
IOException/NumberFormatException, try-with-resources). Trả về đầy đủ các class sau khi tách.
Vòng 3 — Logging & Context Tuning (Lombok + @Slf4j + loại bỏ hardcode)
Dựa trên các class đã tách theo SRP ở bước trước (dán lại toàn bộ code vòng 2 vào đây),
hãy hoàn thiện thêm 2 yêu cầu cuối:

1. (Logging chuẩn) Thay thế toàn bộ System.out.println() bằng logging dùng Lombok @Slf4j:
    - Log mức INFO khi bắt đầu và khi hoàn tất xử lý file (kèm đường dẫn file, số dòng xử lý
      thành công).
    - Log mức WARN cho mỗi dòng dữ liệu bị bỏ qua (do thiếu cột hoặc amount không parse được),
      kèm nội dung dòng gây lỗi để tiện tra soát.
    - Log mức ERROR nếu xảy ra lỗi IOException khi đọc/ghi file, kèm thông tin file gây lỗi.
    - Dùng @RequiredArgsConstructor của Lombok cho việc khai báo dependency giữa các class
      (nếu có inject lẫn nhau).

2. (Loại bỏ hardcode) Trích xuất 2 giá trị đang hardcode trong logic ra thành tham số có thể
   cấu hình, KHÔNG sửa cứng trong code:
    - Ngưỡng amount tối thiểu để được tính vào báo cáo (hiện đang hardcode là 100).
    - Trạng thái đơn hàng hợp lệ để xử lý (hiện đang hardcode là chuỗi "COMPLETED").
      Hai giá trị này nên được truyền vào qua tham số của method/constructor (hoặc đọc từ
      file cấu hình nếu phù hợp với Spring Boot @Value), không được viết cứng trong logic xử lý.

Giữ nguyên toàn bộ cấu trúc SRP và xử lý lỗi đã có ở các bước trước. Trả về đầy đủ toàn bộ
các class cuối cùng sau khi hoàn thiện cả 3 vòng.