# VPNLandingPage

`Đây câu trả lời cho bài test phỏng vấn của Công ty TNHH Truyền thông Quảng cáo H2T`

## Research

1. Trong 3 trang website hoặc design mà e đánh giá là tốt là: Proton VPN, Cloudflare 1.1.1.1 / WARP, NordVPN
   - Proton: hero có CTA, social proof, sau đó là minh hoạ sản phẩm và grid lợi ích. Người dùng hiểu “vì sao nên tin” trước khi phải đọc sâu.
   - Nord: Flow rõ: Hero → tiêu chí đánh giá → top picks → comparison → methodology → FAQ; CTA được lặp lại hợp lý.
   - Cloudflare: Cực kỳ tập trung vào một việc không có carousel, không có quá nhiều claim hoặc CTA cạnh tranh nhau.
   - Màu sắc:
     - Proton VPN sử dụng màu Tím là primary → Tạo cảm giác privacy sạch sẽ, xanh ngọc/xanh lá chỉ làm accent cho minh hoạ kết nối toàn cầu.
     - NordVPN: Hero dùng gradient xanh navy–xanh băng tạo cảm giác công nghệ và an toàn; CTA đỏ cam tạo tương phản rất mạnh. Một phần thông điệp dùng accent tím/xanh để nhấn sản phẩm mới.
   - Layout và spacing:
     - mạnh nhất của cả 3 là: họ đều ưu tiên một hero rất thoáng, dùng khoảng trắng để dẫn nhịp đọc, và chia nội dung thành các section rõ mục tiêu để người dùng không bị quá tải.
   1. Bài học mà em thấy
      - Màu sắc: Màu chủ đạo luôn phục vụ cảm giác tin cậy trước, sau đó mới là CTA
      - Typography: .
        - H1 phải thật lớn và rõ ý.
        - Body copy nên ngắn, dễ scan, không viết dài dòng.
        - Typography ưu tiên hierarchy
      - CTA:
        - CTA tốt nhất là CTA rõ ràng, ít lựa chọn, và xuất hiện đúng lúc người dùng vừa hiểu giá trị.
        - Dùng CTA chính + CTA phụ là mô hình chung ổn nhất.
        - Nên đặt reassurance gần CTA, vì 3 site này đều giảm do dự ngay trước hành động

   Layout:
   - để hero rộng, ít chữ nhưng thật rõ
   - đặt CTA chính thật nổi và không nhét quá nhiều lựa chọn ngay đầu
   - chia nội dung thành từng block có khoảng cách lớn, mỗi block chỉ giải quyết một ý
   - dùng spacing để tạo thứ bậc: hero > proof > card/grid > comparison > FAQ

## Quyết định thiết kế

**Em quyết định thiết kế theo hướng là: editorial site đáng tin**, không phải landing page bán hàng, vì nội dung bạn đưa có trọng tâm là: so sánh VPN, giải thích methodology, minh bạch affiliate, ranking không sponsored, và giúp user chọn theo nhu cầu.

1. **Color Palette**
   1. Background chính: #0F172A
   2. Card background, section tối: #1E293B
   3. Nền trang, card sáng: #F8FAFC
   4. Primary CTA, links: #2563EB
   5. Positive state, "Best for" badges, success indicators: #14B8A6
   6. Body text, caption: #94A3B8
   7. Borders, dividers: #E2E8F0

      !image.png

2. **Typography**

| Level   | Font  | Size (Desktop) | Size (Mobile) | Weight |
| ------- | ----- | -------------- | ------------- | ------ |
| H1      | Inter | 56px / 1.1     | 36px / 1.15   | 700    |
| H2      | Inter | 36px / 1.2     | 28px / 1.2    | 700    |
| H3      | Inter | 24px / 1.3     | 20px / 1.3    | 600    |
| H4      | Inter | 18px / 1.4     | 16px / 1.4    | 600    |
| Body    | Inter | 17px / 1.6     | 16px / 1.6    | 400    |
| Caption | Inter | 14px / 1.5     | 13px / 1.5    | 400    |

**Lý do chọn: Inter là sans-serif readability cao, hỗ trợ tiếng Anh tốt, variable font weight mượt, phổ biến nên dễ triển khai (Google Fonts / self-host).**

1. **Card**

- Header: logo + provider name + rating
- Body: Best for" tag + score breakdown + key specs
- Footer: CTA + disclosure + last updated

1. **Comparison table**

- Ranking site cần bảng để user đối chiếu nhanh: ví dụ ở đây là price, servers, devices, audit, speed, rating → Site có vẻ thực dụng và đáng tin hơn.

1. **FAQ + disclosure + footer**

- FAQ phục vụ SEO và giải đáp objection phổ biến. Disclosure affiliate được đặt rõ để tránh cảm giác giấu thông tin.
