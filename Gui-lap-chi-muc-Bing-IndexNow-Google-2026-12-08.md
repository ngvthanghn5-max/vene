# Gửi lập chỉ mục Bing, IndexNow, Google Search Console và phân tích hiển thị trên AI

**Ngày thực hiện:** 08/12/2026  
**Website:** https://veneria-energy.com/  
**Công việc:** Tuần 2: Nội dung & Schema, làm cho AI thấy bản mới và phân tích cạnh tranh với VIVABLAST  
**Trạng thái:** Hoàn thành phần gửi lập chỉ mục (Bing, IndexNow, Google). Phần theo dõi kết quả hiển thị trên AI cần chờ 1–2 tuần.

## Mục tiêu

- Làm cho các công cụ tìm kiếm mà AI sử dụng thu thập được bản nội dung mới của site (đã sửa ngày 07/12).
- Hiểu vì sao ChatGPT xếp Veneria bên dưới VIVABLAST trong câu hỏi "Top wind turbine drone inspection companies in Vietnam" và xác định việc cần làm để cạnh tranh ngang hàng.

## Bối cảnh

Kết quả ChatGPT mà chủ website cung cấp xếp VIVABLAST ở nhóm có dự án được ghi nhận rõ, còn Veneria ở nhóm thứ hai với nhận xét "less project detail in what I saw". Điều này cho thấy AI chưa thấy đủ chi tiết dự án trên site, hoặc chưa thu thập bản đã cập nhật.

## Phân tích đối thủ (VIVABLAST)

Đã kiểm tra website vivablast.com. Các điểm mạnh công khai:

- Có bài tin và mục dự án riêng về kiểm tra cánh bằng drone ở Việt Nam, đề năm 2026.
- Có số liệu cụ thể mà AI trích được (theo kết quả ChatGPT: 331 tuabin trên bờ, 67 tuabin ven biển, DJI M300).
- Có chứng chỉ ISO 9001, 14001, 45001, đào tạo GWO và kinh nghiệm từ 1994.
- Điểm yếu: chỉ có giao diện tiếng Anh, không có mục FAQ, trang chủ không nêu chi tiết về drone.

Điểm Veneria có thể khác biệt: kiểm tra bên trong cánh (dự án Tài Tâm), đối tác độc quyền của Zeitview tại Việt Nam, cả điện gió và điện mặt trời, website song ngữ Anh–Việt, có FAQ và schema.

## Công việc đã thực hiện

### 1. Bing Webmaster Tools

- Đăng nhập bằng tài khoản của chủ website. Site `https://veneria-energy.com/` đã có trong tài khoản nhưng ở trạng thái "Not verified".
- Chọn phương thức xác minh bằng thẻ meta HTML. Dán mã `msvalidate.01` vào Rank Math, mục Cài đặt chung, Webmaster Tools, ô Bing Webmaster Tools. Đã kiểm tra thẻ xuất hiện trên trang chủ.
- Bấm Verify trong Bing và vào được bảng điều khiển của site.
- Lưu ý: không xóa thẻ meta này, nếu xóa Bing sẽ mất trạng thái xác minh.
- Sitemap trước đó Bing biết: `wp-sitemap.xml` (77 URL) và `sitemap.xml.gz` (39 URL), cả hai là bản cũ.
- Đã gửi `https://veneria-energy.com/sitemap_index.xml`. Bing báo "successfully submitted for processing", trạng thái Processing.

### 2. IndexNow (Rank Math, module Instant Indexing)

- Module Instant Indexing đã bật sẵn. Tự động gửi khi đăng hoặc sửa Posts và Pages.
- Tệp key IndexNow truy cập được công khai (HTTP 200).
- Đã gửi thủ công 12 URL, hệ thống báo "Successfully submitted 12 URLs":
  - Trang chủ EN và VI
  - About EN và VI
  - Wind EN và VI
  - Solar EN và VI
  - Projects EN và VI
  - Services
  - `llms.txt`

### 3. Google Search Console

Đã dùng công cụ Kiểm tra URL và bấm "Yêu cầu lập chỉ mục" cho 5 trang. Google báo "Đã yêu cầu lập chỉ mục" cho từng trang:

| Trang | Kết quả |
|---|---|
| `/wind-inspection/` | Đã yêu cầu |
| `/vi/he-thong-dien-gio/` | Đã yêu cầu |
| `/about-us/` | Đã yêu cầu |
| `/projects/` | Đã yêu cầu |
| `/solar-inspection/` | Đã yêu cầu |

Chưa gửi: trang chủ EN và VI, About VI, Projects VI, Solar VI (mỗi trang mất khoảng 1 phút và Google giới hạn theo ngày). Tổng quan Search Console cho thấy site mới có 3 lượt nhấp trong khoảng 26/11 đến 04/12.

### 4. Kiểm tra công cụ tìm kiếm của Claude

- Theo báo cáo của [TechCrunch](https://techcrunch.com/2025/03/21/anthropic-appears-to-be-using-brave-to-power-web-searches-for-its-claude-chatbot/) và [Simon Willison](https://simonwillison.net/2025/Mar/21/anthropic-use-brave/), Claude nhiều khả năng dùng chỉ mục Brave Search. Thông tin này chưa được Anthropic xác nhận chính thức và có thể đã thay đổi.
- Brave không có công cụ gửi URL tương đương Bing hay Google nên không có thao tác đăng ký.
- `robots.txt` hiện chỉ chặn `/wp-admin/` nên các bot tìm kiếm và bot AI đều đọc được site.
- Đã thử tìm đúng câu hỏi "Top wind turbine drone inspection companies in Vietnam" bằng công cụ web search: Veneria và VIVABLAST đều không xuất hiện. Kết quả chủ yếu là bài tổng hợp toàn cầu (Flypix, DJI, SGS) và một số trang LinkedIn cá nhân ở Việt Nam.

## Bổ sung cho GEO-07: công việc hoàn thành chiều 07/12

Các việc dưới đây làm sau khi file GEO-07 được viết, nên ghi lại tại đây:

| # | Việc | Kết quả |
|---|---|---|
| 1 | Title và meta description EN, VI | 10 trang: About, Solar, Services, Projects, News (EN); About, Wind, Solar, Projects, News (VI). Đã kiểm tra trên trang public |
| 2 | Thẻ H1 | Mỗi trang chính có đúng 1 H1, có từ khóa. Ví dụ Wind: "Wind Turbine Drone Inspection in Vietnam" |
| 3 | Hreflang | Liên kết Solar EN và VI trong Polylang; cả hai trang có hreflang. Trang Services chưa có bản VI nên chưa liên kết |
| 4 | FAQ và FAQPage schema trang Wind | 6 câu hỏi đáp mỗi ngôn ngữ, chỉ dùng thông tin đã xác thực |
| 5 | Schema Service | Wind và Solar, EN và VI, trỏ về Organization của Rank Math |

## Điểm cần theo dõi

1. Gửi nốt Google các trang còn lại (trang chủ EN, VI, About VI, Projects VI, Solar VI) vào ngày kế tiếp.
2. Kiểm tra trạng thái sitemap trong Bing sau 1–2 ngày (Processing sang Success và số URL phát hiện).
3. Hỏi lại cùng câu hỏi trên ChatGPT, Claude, Perplexity và Gemini sau 1–2 tuần. Ghi lại kết quả để so sánh.
4. Viết trang case study riêng cho dự án Ea Nam (EN và VI), cần chủ website cung cấp: model drone, thời gian thực hiện, quy mô đội bay, ảnh được phép đăng.
5. Đăng bài tin tức có ngày tháng về các dự án (Ea Nam, Tài Tâm), song ngữ.
6. Làm tín hiệu từ bên ngoài, vì đây là phần yếu nhất: đăng bài LinkedIn về Ea Nam (đã có bản nháp), cập nhật Geospatial World, nhờ Zeitview và Trung Nam Group nhắc đến Veneria, tạo Google Business Profile, để ban lãnh đạo cập nhật hồ sơ LinkedIn.
7. Bổ sung bằng chứng năng lực thật nếu có (giấy phép bay, chứng chỉ phi công, ISO, đào tạo an toàn, tổng số tuabin đã kiểm tra), cần chủ website xác nhận.
8. Chưa xử lý: trang Services chưa có bản tiếng Việt, trang Clients/Khách hàng chưa sửa title, mô tả, H1.

## Kết quả nghiệm thu

- **Bing xác minh và nhận sitemap hiện hành:** Đạt (trạng thái sitemap đang Processing).
- **IndexNow gửi 12 URL:** Đạt.
- **Google nhận yêu cầu lập chỉ mục cho 5 trang quan trọng:** Đạt.
- **Xác định công cụ tìm kiếm của Claude và hướng tối ưu:** Đạt, ở mức khả năng cao chưa được xác nhận chính thức.
- **Veneria xuất hiện trong câu trả lời AI cho câu hỏi mục tiêu:** Chưa đạt, cần chờ và đo lại sau 1–2 tuần.
- **Tiến độ tổng thể hạng mục gửi lập chỉ mục:** **100%**; hạng mục hiển thị trên AI vẫn đang theo dõi.

## Liên kết kiểm chứng

- Sitemap index: https://veneria-energy.com/sitemap_index.xml
- llms.txt: https://veneria-energy.com/llms.txt
- robots.txt: https://veneria-energy.com/robots.txt
- Bing Webmaster Tools, sitemap: https://www.bing.com/webmasters/sitemaps?siteUrl=https%3A%2F%2Fveneria-energy.com%2F
- Rank Math, Instant Indexing: https://veneria-energy.com/wp-admin/admin.php?page=rank-math-options-instant-indexing
- Search Console: https://search.google.com/search-console?resource_id=sc-domain%3Aveneria-energy.com
