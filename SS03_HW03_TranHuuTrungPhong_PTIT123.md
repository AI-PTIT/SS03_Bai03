## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

### 1. Phân tích lý do thất bại của prompt mẫu
Câu hỏi *"Code này có chạy được không?"* thất bại trong việc kích hoạt khả năng dò tìm lỗi biên của AI vì những nguyên nhân sau:
* **Thiếu mục tiêu và bối cảnh (Goal & Context):** Câu hỏi quá chung chung khiến AI hiểu rằng người dùng chỉ đang muốn kiểm tra xem đoạn mã có hợp lệ về mặt cú pháp (Syntax) để trình biên dịch Java chấp nhận hay không. Nó không định hình được đây là một tác vụ rà soát mã nguồn (Code Review) chuyên sâu.
* **Bị đánh lừa bởi "luồng chạy thuận lợi" (Happy Path):** Nếu danh sách truyền vào có phần tử, đoạn code hoàn toàn thực thi bình thường. Vì không bị bắt buộc phải tư duy về các trường hợp ngoại lệ, AI sẽ có xu hướng lười biếng, chỉ quét qua luồng xử lý chính và bỏ qua các kịch bản cực đoan ở biên dữ liệu.

---

### 2. Prompt tối ưu mới thiết kế (Áp dụng 5 thành phần cốt lõi)
> **Prompt tối ưu:** "Hãy đóng vai trò là một Chuyên gia Kiểm thử phần mềm (QA/Tester) sắc bén độc lập. Nhiệm vụ của bạn là rà soát mã nguồn (Code Review) đoạn code Java tính giá trị trung bình dưới đây để tìm ra các lỗ hổng logic nghiêm trọng ở trường hợp biên (Edge Cases) có thể làm sập chương trình (như khi danh sách bị `null` hoặc trống `isEmpty()`). Định dạng đầu ra mong muốn: Hãy chỉ rõ tên các ngoại lệ (`Exception`) có thể xảy ra trong thực tế, sau đó sinh lại mã nguồn Java đã được sửa lỗi hoàn chỉnh (chặn lỗi bằng cách ném ra `IllegalArgumentException`) cùng các đoạn mã kiểm thử JUnit 5 tương ứng để phủ kín các trường hợp biên đó."

---

### 3. Mã nguồn Java đã sửa lỗi và JUnit test case do AI sinh ra sau khi chạy thử nghiệm

```text
User: [Thiết lập prompt hệ thống gồm 5 thành phần]
Hãy đóng vai trò là một Chuyên gia Kiểm thử phần mềm (QA/Tester) sắc bén độc lập. Nhiệm vụ của bạn là rà soát mã nguồn (Code Review) đoạn code Java tính giá trị trung bình dưới đây để tìm ra các lỗ hổng logic nghiêm trọng ở trường hợp biên (Edge Cases) có thể làm sập chương trình (như khi danh sách bị null hoặc trống isEmpty()). Định dạng đầu ra mong muốn: Hãy chỉ rõ tên các ngoại lệ (Exception) có thể xảy ra trong thực tế, sau đó sinh lại mã nguồn Java đã được sửa lỗi hoàn chỉnh (chặn lỗi bằng cách ném ra IllegalArgumentException) cùng các đoạn mã kiểm thử JUnit 5 tương ứng để phủ kín các trường hợp biên đó.

[Mã nguồn lỗi (Java)]:
public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        return (double) sum / numbers.size();
    }
}

AI: Chào bạn, với vai trò là một QA Engineer, tôi đã thực hiện rà soát mã nguồn trên và phát hiện ra 2 lỗi logic biên cực kỳ nghiêm trọng có thể làm treo/sập hệ thống:
1. Lỗi NullPointerException (NPE): Xảy ra khi đối tượng `numbers` truyền vào bị `null`. Vòng lặp for-each sẽ ném ra NPE ngay lập tức khi cố gắng giải tham chiếu.
2. Lỗi logic chia cho 0 (Trả về NaN): Khi danh sách `numbers` rỗng (`numbers.size() == 0`), phép toán `(double) sum / 0` trong Java với số thực sẽ không ném ra ArithmeticException mà trả về giá trị `Double.NaN` (Not a Number). Điều này làm sai lệch toàn bộ các phép tính toán tài chính hoặc thống kê phía sau.

Dưới đây là giải pháp sửa đổi mã nguồn an toàn và bộ mã kiểm thử JUnit 5 toàn diện:

### 1. Mã nguồn Java đã được sửa lỗi hoàn chỉnh (AverageCalculator.java)

import java.util.List;

public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        // Kiểm tra trường hợp biên: null hoặc danh sách trống
        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách số nguyên đầu vào không được null hoặc rỗng.");
        }

        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        
        // Đảm bảo an toàn tuyệt đối trước phép chia
        return (double) sum / numbers.size();
    }
}

### 2. Mã kiểm thử JUnit 5 bảo phủ các trường hợp biên (AverageCalculatorTest.java)

import org.junit.jupiter.api.Test;
import java.util.Arrays;
import java.util.ArrayList;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void testCalculateAverage_Success() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(3.0, result, 0.001, "Giá trị trung bình của 1 đến 5 phải là 3.0");
    }

    @Test
    void testCalculateAverage_ThrowsException_WhenListIsNull() {
        // Kiểm thử trường hợp biên danh sách bị null
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(null);
        });
        assertEquals("Danh sách số nguyên đầu vào không được null hoặc rỗng.", exception.getMessage());
    }

    @Test
    void testCalculateAverage_ThrowsException_WhenListIsEmpty() {
        // Kiểm thử trường hợp biên danh sách trống
        List<Integer> emptyList = new ArrayList<>();
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(emptyList);
        });
        assertEquals("Danh sách số nguyên đầu vào không được null hoặc rỗng.", exception.getMessage());
    }
}