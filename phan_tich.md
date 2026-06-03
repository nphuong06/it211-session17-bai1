# Phần 1: Phân tích nguyên nhân lỗi "Invalid JWT"

## Nguyên nhân lỗi

JWT không hợp lệ vì hệ thống sử dụng **hai Secret Key khác nhau** trong quá trình tạo và xác minh token.

Trong đoạn mã:

```java
// Tạo key để ký JWT
Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

JWT được tạo và ký bằng biến `key`.

Tuy nhiên khi xác minh JWT, chương trình lại tạo một Secret Key mới:

```java
Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);
```

và sử dụng key này để xác thực:

```java
Jwts.parserBuilder()
    .setSigningKey(differentKey)
    .build()
    .parseClaimsJws(jwtToken);
```

Do `differentKey` hoàn toàn khác với `key` đã dùng để ký token nên chữ ký (Signature) của JWT không thể được xác thực.
Vì vậy thư viện JJWT sẽ ném ra ngoại lệ và hiển thị thông báo:

```text
Invalid JWT
```

## Liên hệ với quy trình hoạt động của JWT

Quy trình JWT gồm hai bước chính:

### Bước 1: Tạo JWT

Server sử dụng Secret Key để ký token:

```java
.signWith(key, SignatureAlgorithm.HS256)
```

Khi đó chữ ký (Signature) được tạo dựa trên:

- Header
- Payload
- Secret Key

### Bước 2: Xác minh JWT

Khi nhận token từ client, server phải sử dụng **chính Secret Key đã dùng để ký** để kiểm tra chữ ký của JWT.

Nếu:

- Secret Key giống nhau → JWT hợp lệ.
- Secret Key khác nhau → Chữ ký không khớp → JWT không hợp lệ.

## Kết luận

Lỗi xảy ra do chương trình tạo một Secret Key mới (`differentKey`) để xác minh JWT thay vì sử dụng Secret Key ban đầu (
`key`) đã dùng để ký token.

Để JWT được xác thực thành công, quá trình tạo và kiểm tra JWT phải sử dụng cùng một Secret Key.