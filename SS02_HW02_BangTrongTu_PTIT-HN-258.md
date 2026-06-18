- Nội dung promt sau khi tối ưu:
  - Hãy viết class VNPayPaymentService bằng Java để thực hiện thanh toán qua VNPay.
    Yêu cầu bảo mật:
    Tuyệt đối không hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
    Sử dụng System.getenv("VNPAY_HASH_SECRET") để đọc khóa bí mật từ biến môi trường.
    Nếu biến môi trường bị thiếu, null hoặc rỗng thì phải ném ra IllegalStateException với thông báo rõ ràng.
    Viết mã nguồn theo hướng an toàn, dễ bảo trì và có chú thích giải thích các phần quan trọng.
    Cung cấp mã nguồn Java hoàn chỉnh cho lớp VNPayPaymentService.

- (AI)
  public class VNPayPaymentService {

  private final String hashSecret;

  public VNPayPaymentService() {
  this.hashSecret = System.getenv("VNPAY_HASH_SECRET");

        if (hashSecret == null || hashSecret.trim().isEmpty()) {
            throw new IllegalStateException(
                "Missing required environment variable: VNPAY_HASH_SECRET"
            );
        }
  }

  public String createPayment(String orderId, double amount) {
  // TODO: Tạo request thanh toán VNPay
  return "Creating payment for order: " + orderId
  + ", amount: " + amount;
  }

  public String getHashSecret() {
  return hashSecret;
  }
  }