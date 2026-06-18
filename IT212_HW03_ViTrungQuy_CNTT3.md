1. Phân tích nguyên lý sinh lỗi ảo giác (Hallucination) của AI do "mớm mồi"
Khi bạn đưa một thông tin không có thật vào prompt (như yêu cầu dùng hàm StringUtils.hasSpecialCharacters()), AI rất dễ sinh ra lỗi ảo giác vì những lý do cốt lõi sau:

Bản chất dự đoán từ tiếp theo (Next-Token Prediction): Các mô hình ngôn ngữ lớn (LLMs) hoạt động dựa trên xác suất để ghép nối các từ sao cho hợp ngữ cảnh nhất, chứ không tra cứu trực tiếp vào một môi trường biên dịch (compiler) thực tế. Khi bạn chủ động cung cấp một tên hàm mang cấu trúc rất hợp lý và giống cú pháp chuẩn (hasSpecialCharacters ghép với StringUtils), AI sẽ đánh giá chuỗi ký tự này có xác suất phù hợp cao và tiếp tục sinh code bao quanh nó.

Xu hướng "Chiều lòng" người dùng (Sycophancy): AI được huấn luyện để trở nên hữu ích và tuân theo chỉ thị. Nó có xu hướng mặc định rằng "người dùng luôn đúng". Nếu prompt mang tính khẳng định hoặc định hướng (Leading Prompt), AI sẽ ưu tiên việc hoàn thành nhiệm vụ theo đúng "kịch bản" của bạn thay vì phản biện lại rằng hàm đó không tồn tại.

Thiếu khả năng tự kiểm chứng (Grounding): Trừ khi được tích hợp công cụ tìm kiếm web hay môi trường chạy code trực tiếp, mô hình ngôn ngữ không thể tự mình "ping" đến thư viện Apache Commons Lang để kiểm tra mã nguồn. Nó chỉ dựa vào trọng số của các nơ-ron thần kinh được học từ trước.

2. Prompt tối ưu mới
Dưới đây là prompt được thiết kế lại để ép AI sử dụng kiến thức chuẩn xác, chống ảo giác và yêu cầu bằng chứng minh bạch:

"Hãy đóng vai là một lập trình viên Java Senior. Nhiệm vụ của bạn là viết một hàm kiểm tra xem một chuỗi đầu vào (String) có chứa bất kỳ ký tự đặc biệt nào không.

Yêu cầu bắt buộc:

Chỉ sử dụng API có thật và chuẩn xác: Cấm tuyệt đối việc bịa ra các hàm giả định. Bạn chỉ được phép sử dụng các API chính thức từ Thư viện chuẩn của Java (Java Standard Library) hoặc các phương thức đã được xác thực 100% trong thư viện phổ biến (như Apache Commons Lang).

Giải thích và Dẫn chứng: Sau khi viết code, bạn phải giải thích rõ tại sao lại chọn API đó. Hãy chứng minh sự tồn tại của phương thức bạn dùng bằng cách mô tả chức năng của nó dựa trên Javadoc chính thức.

Xử lý ngoại lệ: Code phải đảm bảo xử lý được các trường hợp chuỗi đầu vào là null hoặc rỗng."

3. Đoạn mã nguồn Java và Dẫn chứng do AI sinh ra (Kết quả từ Prompt tối ưu)
Java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class SpecialCharacterValidator {

    /**
     * Phương thức kiểm tra chuỗi có chứa ký tự đặc biệt hay không.
     * Quy ước: Ký tự đặc biệt là những ký tự KHÔNG phải là chữ cái (a-z, A-Z) và KHÔNG phải chữ số (0-9).
     * * @param input Chuỗi cần kiểm tra
     * @return true nếu có chứa ký tự đặc biệt, false nếu ngược lại
     */
    public static boolean containsSpecialCharacter(String input) {
        // Xử lý các trường hợp null hoặc rỗng
        if (input == null || input.trim().isEmpty()) {
            return false;
        }

        // Sử dụng Regex của Thư viện chuẩn Java
        // Biểu thức "[^a-zA-Z0-9]" khớp với bất kỳ ký tự nào KHÔNG nằm trong các khoảng này
        Pattern pattern = Pattern.compile("[^a-zA-Z0-9]");
        Matcher matcher = pattern.matcher(input);

        // find() sẽ trả về true nếu tìm thấy ít nhất một ký tự khớp với Regex
        return matcher.find();
    }
}
Giải thích cơ sở và chứng minh API:

API được sử dụng: Tôi đã lựa chọn sử dụng java.util.regex.Pattern và java.util.regex.Matcher thuộc Thư viện chuẩn của Java (Java Standard Library). Đây là cách tiếp cận nguyên bản (native), tối ưu và không yêu cầu cài đặt thêm bất kỳ thư viện bên thứ ba nào (như Apache Commons).

Chứng minh sự tồn tại (Dựa trên Javadoc chính thức):

Lớp java.util.regex.Pattern: Được giới thiệu từ Java 1.4. Phương thức tĩnh Pattern.compile(String regex) thực sự tồn tại trong Javadoc, có nhiệm vụ biên dịch biểu thức chính quy thành một Pattern object.

Phương thức
