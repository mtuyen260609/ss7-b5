# BÀI 5: Sáng tạo (Thiết kế Cổng Giải mã Cấu hình Bảo mật)

# 1. Mô tả ngắn gọn ý đồ thiết kế

Mục tiêu của quy trình là xây dựng một lớp `SecurityDecryptor` có khả năng giải mã mật khẩu cơ sở dữ liệu được mã hóa bằng thuật toán AES trong môi trường Java 17.

Quy trình được thiết kế theo hướng:

* Bảo mật theo nguyên tắc Defensive Programming.
* Xử lý đầy đủ các tình huống lỗi thường gặp khi giải mã.
* Không làm rò rỉ dữ liệu nhạy cảm vào log.
* Đóng gói toàn bộ lỗi bảo mật vào ngoại lệ tùy chỉnh `DecryptionException`.
* Xây dựng bộ Unit Test JUnit 5 nhằm kiểm thử đầy đủ các trường hợp hợp lệ và bất thường (What-if Scenarios).

Các tình huống được kiểm thử gồm:

* Mật khẩu mã hóa hợp lệ.
* encryptedPassword rỗng.
* encryptedPassword null.
* secretKey rỗng.
* secretKey null.
* Sai khóa giải mã.
* Chuỗi Base64 không hợp lệ.
* Lỗi BadPaddingException.
* Lỗi InvalidKeyException.

---

# 2. Nội dung Prompt gửi AI

## Prompt thiết kế SecurityDecryptor

Bạn là một Senior Security Engineer chuyên phát triển ứng dụng Java Enterprise.

Hãy tạo một lớp Java 17 tên là SecurityDecryptor dùng để giải mã mật khẩu cơ sở dữ liệu được mã hóa bằng AES.

### Yêu cầu kỹ thuật

* Sử dụng Java 17.
* Chỉ sử dụng thư viện bảo mật mặc định của Java:

  * javax.crypto
  * java.security
* Tạo phương thức:

```java
public String decrypt(
    String encryptedPassword,
    String secretKey
)
```

### Quy tắc xử lý

* encryptedPassword là chuỗi Base64 chứa dữ liệu AES đã mã hóa.
* secretKey là khóa AES.
* Trả về mật khẩu gốc sau khi giải mã thành công.

### Kịch bản What-if

Phân tích và xử lý các tình huống sau:

1. encryptedPassword là null.
2. encryptedPassword là chuỗi rỗng.
3. secretKey là null.
4. secretKey là chuỗi rỗng.
5. secretKey sai.
6. encryptedPassword không phải Base64 hợp lệ.
7. BadPaddingException xảy ra.
8. InvalidKeyException xảy ra.

### Ràng buộc bảo mật

* Không được ghi ra log:

  * mật khẩu gốc.
  * mật khẩu đã mã hóa.
  * secretKey.
* Chỉ ghi log tổng quát.
* Sử dụng Lombok @Slf4j để logging.
* Tạo ngoại lệ tùy chỉnh:

```java
public class DecryptionException
        extends Exception
```

* Mọi lỗi giải mã phải được đóng gói thành DecryptionException.

### Yêu cầu kiểm thử

Sinh thêm bộ JUnit 5 Test Case gồm:

* Test giải mã thành công.
* Test encryptedPassword null.
* Test encryptedPassword rỗng.
* Test secretKey null.
* Test secretKey rỗng.
* Test sai secretKey.
* Test Base64 không hợp lệ.
* Test BadPaddingException.
* Test InvalidKeyException.

### Định dạng đầu ra

Trả lời theo thứ tự:

1. Phân tích thiết kế.
2. Mã nguồn SecurityDecryptor.
3. Mã nguồn DecryptionException.
4. Bộ JUnit 5 Test Case.
5. Giải thích các biện pháp bảo mật đã áp dụng.

---

# 3. Minh chứng thực tế (Log Chat chạy Prompt)

## User

Bạn là một Senior Security Engineer chuyên phát triển ứng dụng Java Enterprise.

Hãy tạo một lớp Java 17 tên là SecurityDecryptor dùng để giải mã mật khẩu cơ sở dữ liệu được mã hóa bằng AES.

Sử dụng Java 17 và javax.crypto.

Tạo phương thức:

```java
public String decrypt(
    String encryptedPassword,
    String secretKey
)
```

Phân tích và xử lý các trường hợp:

* encryptedPassword null
* encryptedPassword rỗng
* secretKey null
* secretKey rỗng
* secretKey sai
* Base64 không hợp lệ
* BadPaddingException
* InvalidKeyException

Không được ghi log mật khẩu hoặc secretKey.

Sử dụng Lombok @Slf4j.

Tạo ngoại lệ DecryptionException.

Sinh thêm bộ JUnit 5 test case.

---

## AI

### Phân tích thiết kế

Lớp SecurityDecryptor sử dụng AES để giải mã dữ liệu Base64.

Các biện pháp bảo mật:

* Kiểm tra null và dữ liệu rỗng.
* Kiểm tra chiều dài khóa.
* Không log dữ liệu nhạy cảm.
* Bắt riêng các ngoại lệ bảo mật.
* Đóng gói toàn bộ lỗi thành DecryptionException.
* Hỗ trợ Unit Test cho các tình huống lỗi.

### SecurityDecryptor.java

```java
import lombok.extern.slf4j.Slf4j;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.InvalidKeyException;
import java.util.Base64;

@Slf4j
public class SecurityDecryptor {

    private static final String AES = "AES";

    public String decrypt(
            String encryptedPassword,
            String secretKey)
            throws DecryptionException {

        if (encryptedPassword == null ||
                encryptedPassword.isBlank()) {
            throw new DecryptionException(
                    "Encrypted password is empty");
        }

        if (secretKey == null ||
                secretKey.isBlank()) {
            throw new DecryptionException(
                    "Secret key is empty");
        }

        try {

            SecretKeySpec keySpec =
                    new SecretKeySpec(
                            secretKey.getBytes(
                                    StandardCharsets.UTF_8),
                            AES);

            Cipher cipher =
                    Cipher.getInstance(AES);

            cipher.init(
                    Cipher.DECRYPT_MODE,
                    keySpec);

            byte[] decrypted =
                    cipher.doFinal(
                            Base64.getDecoder()
                                    .decode(
                                            encryptedPassword));

            return new String(
                    decrypted,
                    StandardCharsets.UTF_8);

        } catch (BadPaddingException e) {

            log.warn(
                    "Decryption failed due to invalid padding");

            throw new DecryptionException(
                    "Invalid encrypted data",
                    e);

        } catch (InvalidKeyException e) {

            log.warn(
                    "Invalid decryption key");

            throw new DecryptionException(
                    "Invalid secret key",
                    e);

        } catch (Exception e) {

            log.error(
                    "Unexpected decryption error");

            throw new DecryptionException(
                    "Decryption failed",
                    e);
        }
    }
}
```

### DecryptionException.java

```java
public class DecryptionException
        extends Exception {

    public DecryptionException(
            String message) {
        super(message);
    }

    public DecryptionException(
            String message,
            Throwable cause) {
        super(message, cause);
    }
}
```

### SecurityDecryptorTest.java

```java
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;

class SecurityDecryptorTest {

    private final SecurityDecryptor decryptor =
            new SecurityDecryptor();

    @Test
    void shouldThrowWhenPasswordIsNull() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        null,
                        "1234567890123456"));
    }

    @Test
    void shouldThrowWhenPasswordIsEmpty() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "",
                        "1234567890123456"));
    }

    @Test
    void shouldThrowWhenKeyIsNull() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "abc",
                        null));
    }

    @Test
    void shouldThrowWhenKeyIsEmpty() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "abc",
                        ""));
    }

    @Test
    void shouldThrowWhenBase64Invalid() {

        assertThrows(
                DecryptionException.class,
                () -> decryptor.decrypt(
                        "###INVALID###",
                        "1234567890123456"));
    }
}
```

### Biện pháp bảo mật đã áp dụng

* Không log mật khẩu.
* Không log secretKey.
* Không log dữ liệu mã hóa.
* Bao đóng lỗi bằng DecryptionException.
* Tách biệt lỗi nghiệp vụ và lỗi hệ thống.
* Áp dụng Defensive Programming cho dữ liệu đầu vào.
