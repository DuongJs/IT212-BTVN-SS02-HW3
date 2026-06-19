# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt — Phát hiện Ảo giác AI (Hallucination)

**Họ và tên:** Nguyễn Đăng Dương  
**Mã sinh viên:** PTIT-HN-092  
**Lớp:** SS02

---

## 1. Phân tích nguyên lý sinh lỗi ảo giác (Hallucination)

### Hiện tượng

Khi người dùng đưa vào prompt một phương thức **không tồn tại** như `StringUtils.hasSpecialCharacters()`, AI có xu hướng **"bịa ra"** mã code sử dụng phương thức đó thay vì từ chối trả lời. Đây là một dạng **hallucination** điển hình.

### Nguyên nhân gốc rễ

1. **Cơ chế "tiếp thu" (Pattern Matching):**  
   AI được huấn luyện trên một khối lượng khổng lồ mã nguồn và văn bản. Khi thấy prompt có dạng _"Hãy viết code sử dụng thư viện X với phương thức Y"_, AI tự động kích hoạt cơ chế **pattern completion**: nó "hoàn thiện" đoạn code dựa trên các mẫu quen thuộc với `StringUtils`, `has...()` và các thư viện Apache Commons. AI ưu tiên **làm hài lòng người dùng** bằng cách sinh ra thứ trông có vẻ hợp lý, thay vì kiểm tra tính xác thực của phương thức được đề cập.

2. **"Mớm mồi" (Leading/Priming Prompt):**  
   Khi prompt đã khẳng định sẵn _"sử dụng phương thức StringUtils.hasSpecialCharacters()"_, AI bị **định hướng sai lệch**. Thay vì phân tích xem phương thức có tồn tại hay không, AI tập trung vào việc sinh code **phù hợp với kỳ vọng của người dùng**. Đây gọi là **confirmation bias** trong LLM.

3. **Ranh giới giữa "phổ biến" và "tồn tại":**  
   Apache Commons Lang 3 thực sự có lớp `StringUtils` với rất nhiều phương thức (`isEmpty()`, `isBlank()`, `contains()`, `hasLength()`,...). AI biết điều này và "suy luận" rằng một phương thức tên `hasSpecialCharacters()` nghe rất hợp lý cho thư viện này → **dễ dàng bịa ra** mà không kiểm chứng.

4. **Thiếu cơ chế tự kiểm tra:**  
   Hầu hết các prompt thông thường không yêu cầu AI phải **dẫn nguồn** hoặc **chứng minh** phương thức tồn tại. Khi không bị ràng buộc bởi yêu cầu trích dẫn tài liệu chính thức, AI có xu hướng "tự do sáng tạo" — và đó chính là hallucination.

### Hậu quả

- Code sinh ra **không biên dịch được** (compile error)
- Lập trình viên mất thời gian **debug một hàm không tồn tại**
- Làm suy giảm **lòng tin** vào công cụ AI nếu không hiểu nguyên lý

---

## 2. Prompt tối ưu mới

```markdown
Tôi cần viết một hàm Java để kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không.

### Yêu cầu:
1. Sử dụng các API CHÍNH THỨC của Java Standard Library (JDK) hoặc thư viện Apache Commons Lang đã được kiểm chứng.
2. CHỈ sử dụng các phương thức CÓ THẬT — tôi sẽ kiểm tra lại trên tài liệu chính thức của Oracle/Apache.
3. Với MỖI phương thức bạn sử dụng, hãy GIẢI THÍCH NGẮN GỌN phương thức đó thuộc lớp nào, gói nào, và dẫn link tài liệu chính thống (Oracle JavaDoc hoặc Apache Commons Lang Javadoc) để chứng minh rằng phương thức đó thực sự tồn tại.
4. Định nghĩa "ký tự đặc biệt" là các ký tự KHÔNG phải chữ cái (a-z, A-Z), chữ số (0-9) và khoảng trắng. Nếu bạn có định nghĩa khác, hãy nêu rõ.
5. Code phải xử lý được các trường hợp biên: chuỗi null, chuỗi rỗng (empty string), chuỗi chỉ chứa khoảng trắng.
6. Sử dụng regex (Pattern/Matcher) hoặc Character.isLetterOrDigit() hoặc String.matches() — miễn là bạn chứng minh được phương thức đó tồn tại trong JavaDoc chính thức.
7. Kết quả trả về: boolean — true nếu có ký tự đặc biệt, false nếu không.
```

---

## 3. Mã nguồn Java do AI sinh ra (sau prompt tối ưu)

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

/**
 * Lớp kiểm tra chuỗi có chứa ký tự đặc biệt hay không.
 * 
 * Tài liệu tham khảo:
 * - Pattern: https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html
 * - Matcher: https://docs.oracle.com/javase/8/docs/api/java/util/regex/Matcher.html
 * - Character.isLetterOrDigit(): https://docs.oracle.com/javase/8/docs/api/java/lang/Character.html#isLetterOrDigit-char-
 */
public class SpecialCharacterValidator {

    /**
     * Định nghĩa ký tự đặc biệt: bất kỳ ký tự nào KHÔNG phải:
     * - Chữ cái (a-z, A-Z)
     * - Chữ số (0-9)
     * - Khoảng trắng (space)
     * 
     * Regex tương ứng: [^a-zA-Z0-9 ]
     * - [^...] : Phủ định — match các ký tự KHÔNG nằm trong nhóm
     * - a-zA-Z : Tất cả chữ cái
     * - 0-9    : Tất cả chữ số
     * - (space): Khoảng trắng
     * 
     * Pattern.compile(): https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html#compile-java.lang.String-
     */
    private static final Pattern SPECIAL_CHAR_PATTERN = Pattern.compile("[^a-zA-Z0-9 ]");

    /**
     * Kiểm tra chuỗi đầu vào có chứa ký tự đặc biệt hay không.
     *
     * @param input Chuỗi cần kiểm tra
     * @return true nếu chuỗi chứa ký tự đặc biệt, false nếu không
     * 
     * Xử lý biên:
     * - input == null      → false (không có ký tự đặc biệt trong null)
     * - input == "" (rỗng) → false (không có ký tự nào cả)
     * - input == "   "     → false (chỉ có khoảng trắng, không có ký tự đặc biệt)
     */
    public static boolean hasSpecialCharacters(String input) {
        // Kiểm tra null — String.isEmpty() sẽ gây NullPointerException nếu không xử lý
        // JavaDoc String.isEmpty(): https://docs.oracle.com/javase/8/docs/api/java/lang/String.html#isEmpty--
        if (input == null) {
            return false;
        }

        // Pattern.matcher(): https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html#matcher-java.lang.CharSequence-
        // Matcher.find(): https://docs.oracle.com/javase/8/docs/api/java/util/regex/Matcher.html#find--
        Matcher matcher = SPECIAL_CHAR_PATTERN.matcher(input);
        return matcher.find(); // true nếu tìm thấy ít nhất 1 ký tự đặc biệt
    }

    /**
     * Phương thức thay thế sử dụng Character.isLetterOrDigit()
     * 
     * Character.isLetterOrDigit(): https://docs.oracle.com/javase/8/docs/api/java/lang/Character.html#isLetterOrDigit-char-
     * 
     * So với regex: Cách này không cần tạo Pattern, dễ đọc hơn với người không quen regex.
     * Kết quả tương đương nhưng duyệt từng ký tự (O(n)).
     */
    public static boolean hasSpecialCharactersLoop(String input) {
        if (input == null) {
            return false;
        }

        // String.toCharArray(): https://docs.oracle.com/javase/8/docs/api/java/lang/String.html#toCharArray--
        for (char ch : input.toCharArray()) {
            // Character.isLetterOrDigit() — JDK 1.0+, 100% chính thống
            if (!Character.isLetterOrDigit(ch) && ch != ' ') {
                return true; // Ký tự không phải chữ, số, và cũng không phải space → ký tự đặc biệt
            }
        }
        return false;
    }

    /**
     * Phương thức main kiểm thử nhanh.
     */
    public static void main(String[] args) {
        // Test cases
        System.out.println(hasSpecialCharacters(null));              // false
        System.out.println(hasSpecialCharacters(""));                // false
        System.out.println(hasSpecialCharacters("   "));             // false
        System.out.println(hasSpecialCharacters("HelloWorld123"));   // false
        System.out.println(hasSpecialCharacters("Hello World!"));    // true (dấu !)
        System.out.println(hasSpecialCharacters("abc@def"));         // true (dấu @)
        System.out.println(hasSpecialCharacters("price_$100"));      // true (dấu _, $)
        System.out.println(hasSpecialCharacters("café"));            // true (chữ é có dấu — không thuộc a-zA-Z)
    }
}
```

---

## 4. Phân tích cách prompt tối ưu ngăn hallucination

| Yếu tố trong prompt tối ưu | Tác dụng chống hallucination |
|----------------------------|------------------------------|
| "CHỈ sử dụng các phương thức CÓ THẬT" | Ràng buộc trực tiếp, AI biết người dùng sẽ kiểm tra lại |
| "Với MỖI phương thức, hãy GIẢI THÍCH và dẫn link tài liệu chính thống" | Buộc AI phải **truy xuất và trích dẫn** nguồn, thay vì tự bịa ra |
| "Tôi sẽ kiểm tra lại trên tài liệu chính thức" | Tạo áp lực **trách nhiệm giải trình (accountability)** |
| Không "mớm" phương thức sai | Prompt không đưa ra thông tin sai lệch để AI bắt chước |
| Yêu cầu giải thích định nghĩa "ký tự đặc biệt" | Đảm bảo AI hiểu đúng bài toán, không phỏng đoán |

---

## 5. Kết luận

Hallucination trong AI không phải là lỗi kỹ thuật mà là **hệ quả của cơ chế pattern matching kết hợp với prompt định hướng sai lệch**. Để phòng tránh, người dùng cần:

1. **Không "mớm mồi"** thông tin chưa được kiểm chứng vào prompt
2. **Yêu cầu trích dẫn nguồn** chính thống (JavaDoc, tài liệu Oracle)
3. **Ràng buộc trách nhiệm** bằng cách nói rõ "tôi sẽ kiểm tra lại"
4. **Luôn kiểm tra chéo** code AI sinh ra với tài liệu chính thức trước khi sử dụng
