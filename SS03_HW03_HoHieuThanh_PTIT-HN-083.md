Phân tích lý do thất bại của prompt thô

Prompt:

"Code này có chạy được không?"

là một prompt quá ngắn và mơ hồ nên dễ dẫn AI đến việc chỉ kiểm tra ở mức cơ bản.

Thiếu Goal (Mục tiêu)

Prompt không yêu cầu AI tìm lỗi logic, lỗi biên hay phân tích rủi ro. AI thường hiểu đây là yêu cầu kiểm tra cú pháp hoặc khả năng biên dịch.

Thiếu Context (Ngữ cảnh)

Không cung cấp bối cảnh rằng đây là hàm xử lý dữ liệu đầu vào từ người dùng và cần đảm bảo an toàn khi gặp dữ liệu bất thường như null hoặc danh sách rỗng.

Thiếu Constraint (Ràng buộc)

Không yêu cầu AI phải xem xét:

numbers == null
numbers.isEmpty()
chia cho 0
ngoại lệ runtime

Do đó AI có thể bỏ qua các trường hợp biên quan trọng.

Thiếu Role (Vai trò)

AI không được yêu cầu đóng vai QA Engineer hoặc Tester nên thường đánh giá theo góc nhìn lập trình viên, chỉ xem code có hợp lệ về mặt cú pháp hay không.

Thiếu Format (Định dạng đầu ra)

Không yêu cầu AI:

liệt kê lỗi
giải thích nguyên nhân
sửa code
viết test case

nên phản hồi thường rất ngắn và thiếu chiều sâu.

Prompt tối ưu mới

Bạn hãy đóng vai một Senior QA Engineer và Java Code Reviewer có nhiều năm kinh nghiệm kiểm thử phần mềm.

Nhiệm vụ của bạn là phân tích đoạn mã Java dưới đây để tìm các lỗi logic, lỗi runtime và các trường hợp biên có thể làm chương trình bị lỗi hoặc trả về kết quả không chính xác.

Bối cảnh:

Hàm được sử dụng trong hệ thống thực tế.
Dữ liệu đầu vào có thể đến từ người dùng hoặc API bên ngoài.
Hệ thống phải hoạt động ổn định với mọi dữ liệu hợp lệ và không hợp lệ.

Yêu cầu bắt buộc:

Phân tích các trường hợp biên:
numbers == null
numbers.isEmpty()
danh sách chỉ có một phần tử
danh sách chứa số âm
Giải thích chính xác nguyên nhân gây lỗi.
Sinh lại mã nguồn Java đã sửa hoàn chỉnh.
Nếu dữ liệu đầu vào không hợp lệ, ném IllegalArgumentException.
Viết đầy đủ JUnit 5 test case kiểm thử tất cả các trường hợp biên đã nêu.
Trình bày kết quả theo thứ tự:
Danh sách lỗi
Mã nguồn đã sửa
Mã nguồn JUnit Test

Mã nguồn cần phân tích:

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}
Mã nguồn Java đã sửa
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException("Danh sach khong duoc null");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sach khong duoc rong");
        }

        long sum = 0;

        for (Integer num : numbers) {

            if (num == null) {
                throw new IllegalArgumentException(
                        "Danh sach khong duoc chua phan tu null"
                );
            }

            sum += num;
        }

        return (double) sum / numbers.size();
    }
}

JUnit 5 Test Case
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void shouldCalculateAverageForNormalList() {

        List<Integer> numbers = List.of(10, 20, 30);

        double result =
                AverageCalculator.calculateAverage(numbers);

        assertEquals(20.0, result);
    }

    @Test
    void shouldThrowExceptionWhenListIsNull() {

        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null)
        );
    }

    @Test
    void shouldThrowExceptionWhenListIsEmpty() {

        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(List.of())
        );
    }

    @Test
    void shouldReturnElementWhenOnlyOneElementExists() {

        List<Integer> numbers = List.of(100);

        double result =
                AverageCalculator.calculateAverage(numbers);

        assertEquals(100.0, result);
    }

    @Test
    void shouldCalculateAverageForNegativeNumbers() {

        List<Integer> numbers =
                List.of(-10, -20, -30);

        double result =
                AverageCalculator.calculateAverage(numbers);

        assertEquals(-20.0, result);
    }

    @Test
    void shouldCalculateAverageForMixedNumbers() {

        List<Integer> numbers =
                List.of(-10, 20, -30, 40);

        double result =
                AverageCalculator.calculateAverage(numbers);

        assertEquals(5.0, result);
    }

    @Test
    void shouldThrowExceptionWhenListContainsNullElement() {

        List<Integer> numbers =
                Arrays.asList(10, null, 30);

        assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(numbers)
        );
    }

    @Test
    void shouldHandleLargeValuesWithoutOverflow() {

        List<Integer> numbers =
                List.of(
                        Integer.MAX_VALUE,
                        Integer.MAX_VALUE
                );

        double result =
                AverageCalculator.calculateAverage(numbers);

        assertEquals(
                (double) Integer.MAX_VALUE,
                result
        );
    }
}