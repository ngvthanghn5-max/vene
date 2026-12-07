# GEO-07 — Tuần 2: Nội dung & Schema — Entity Block trang chủ và đồng bộ nội dung

**Ngày thực hiện:** 07/12/2026  
**Website:** https://veneria-energy.com/  
**Trạng thái:** Hoàn thành Entity Block EN/VI và đồng bộ nội dung các trang chính; còn một số hạng mục tối ưu tiếp (xem phần Điểm cần theo dõi).

## Mục tiêu

- Biên soạn đoạn định vị 50–70 từ (Ai – Làm gì – Ở đâu – Đối tác – Lịch sử từ 2011) đặt ngay dưới phần Hero trang chủ EN và đồng bộ ngữ nghĩa với bản VI.
- Làm cho thông tin về Veneria nhất quán giữa các trang (Trang chủ, About, Wind, Projects) và giữa hai ngôn ngữ, để AI dễ trích xuất và không giảm độ tin cậy vì mâu thuẫn.

## Công việc đã thực hiện

### 1. Entity Block trang chủ (EN và VI)

Đã thêm khối `<section id="about-veneria">` ngay dưới Hero, gồm nhãn nhỏ, tiêu đề H2 và một đoạn định vị 54 từ.

**Bản EN:**

> Veneria Energy Joint Stock Company is a Vietnamese renewable energy company providing drone inspection for wind turbines and solar plants. Established in November 2011 as a consulting and project development firm, Veneria now inspects wind and solar assets across Vietnam from offices in Hanoi and Khanh Hoa. It is Zeitview's exclusive partner in Vietnam.

**Bản VI:**

> Công ty Cổ phần Năng lượng Veneria (Veneria Energy) là doanh nghiệp năng lượng tái tạo của Việt Nam, cung cấp dịch vụ kiểm tra tuabin gió và nhà máy điện mặt trời bằng drone. Thành lập từ tháng 11 năm 2011 với hoạt động tư vấn và phát triển dự án, Veneria hiện kiểm tra tài sản điện gió và điện mặt trời trên khắp Việt Nam từ các văn phòng tại Hà Nội và Khánh Hòa. Veneria là đối tác độc quyền của Zeitview tại Việt Nam.

| Yếu tố | Nội dung |
|---|---|
| Ai | Veneria Energy Joint Stock Company, doanh nghiệp năng lượng tái tạo Việt Nam |
| Làm gì | Kiểm tra tuabin gió và nhà máy điện mặt trời bằng drone |
| Ở đâu | Trên khắp Việt Nam, văn phòng Hà Nội và Khánh Hòa |
| Đối tác | Đối tác độc quyền của Zeitview tại Việt Nam |
| Lịch sử | Thành lập tháng 11/2011 (tư vấn và phát triển dự án) |

**Lỗi hiển thị đã xử lý:** trên desktop, dải xanh của Hero tràn xuống đè lên khối mới. Đã thêm padding trên theo media query và một đoạn script nhỏ tự đo độ tràn để chừa khoảng trống. Đã kiểm tra ở độ rộng 1920, 1440 và 1024 px.

### 2. Schema tổ chức (Rank Math Local SEO)

Đã điền thông tin Organization/LocalBusiness trong Rank Math (địa chỉ Hà Nội và Khánh Hòa, điện thoại, email). Đã kiểm tra JSON-LD trên trang public: có Organization, WebSite, WebPage, Person và Article.

### 3. Dọn nội dung mẫu và liên hệ

- Widget Side Area "Contact us": thay thông tin mẫu bằng địa chỉ thật (Hà Nội, Khánh Hòa), điện thoại và email.
- Widget Side Area "About": thay câu giới thiệu mẫu bằng câu mô tả Veneria cung cấp giải pháp kiểm tra bằng drone cho điện gió và điện mặt trời tại Việt Nam.
- Hai widget liên hệ ở footer được giữ nguyên.

### 4. Trang Wind: thêm mục dự án tiêu biểu (EN và VI)

Đã thêm mục dự án trước khối CTA ở cả hai ngôn ngữ:
- Ea Nam, Đắk Lắk: 400 MW, 84 tuabin, 252 cánh được kiểm tra.
- Bảng các dự án khác, gồm Tài Tâm, Quảng Trị (50 MW, Envision, kiểm tra bên trong và bên ngoài cánh).
- Liên kết sang trang Projects.

Theo yêu cầu, đã bỏ mốc "báo cáo bàn giao sau 3–5 ngày" và bỏ dòng Ea Nam khỏi bảng vì đã nêu riêng ở phần trên.

### 5. Xử lý mâu thuẫn nội dung

| Trang | Trước | Sau |
|---|---|---|
| Projects EN, dự án Tai Tam | External Blade Inspections | Internal and External Blade Inspections |
| Dự án VI, dự án Tài Tâm | Kiểm tra bề mặt ngoài cánh tuabin | Kiểm tra bên trong và bên ngoài cánh tuabin |
| About EN và VI | Nêu "autonomous blade inspections" và "structural assessments of towers and nacelles" nhưng không có trang nào chứng minh | Viết lại theo phạm vi đã xác thực: kiểm tra bên trong và bên ngoài cánh, kiểm tra nhà máy điện mặt trời, drone hỗ trợ AI, ảnh độ phân giải cao, camera nhiệt |

### 6. Trang About (EN và VI)

- Viết lại đoạn "About Us / Về chúng tôi", bổ sung dự án Ea Nam, Tài Tâm và văn phòng Hà Nội, Khánh Hòa.
- Xóa tiêu đề "our partners / Meet Our Clients" (VI: "Đối tác của chúng tôi / Khách hàng của chúng tôi") và dải logo khách hàng. Khối giới thiệu Zeitview được giữ nguyên.
- Khối lãnh đạo EN: đổi tên sang không dấu (Nguyen Duc Dung, Nguyen Minh Tuan, Han The Phong), cả tên hiển thị và alt ảnh.
- Khối lãnh đạo VI: thay bằng cùng cấu trúc và CSS với bản EN (nền kéo hết chiều ngang, 3 thẻ bằng nhau), nội dung dịch sang tiếng Việt và giữ tên có dấu. Đo ở 1440 px: 3 thẻ rộng 387 px, cao 550 px, không cuộn ngang.

## Rà soát sau khi hoàn thành

Đã quét trang public EN và VI (07/12/2026):

| Hạng mục | Kết quả |
|---|---|
| `llms.txt`, `robots.txt`, `sitemap_index.xml` | Hoạt động (200) |
| Canonical, Open Graph, hreflang (trang chủ, About, Projects, Wind) | Có |
| Schema | Organization, WebSite, WebPage, Person, Article; **chưa có Service và FAQPage** |
| Title và meta description | Nhiều trang vẫn dùng mặc định ("About Us - veneria-energy.com", mô tả About chỉ là tên công ty, mô tả Projects bị cắt, mô tả News lấy từ bài 2020) |
| Thẻ H1 | Thiếu ở trang chủ, About, Projects, Solar, News; trang Wind chỉ có "Wind Inspection" |
| hreflang | Thiếu ở Solar và Services |

## Điểm cần theo dõi

1. Viết lại title và meta description (EN và VI) cho các trang chính, đưa vào từ khóa "wind turbine drone inspection Vietnam".
2. Bổ sung hoặc chỉnh H1.
3. Thêm schema Service cho Wind và Solar, thêm mục FAQ rồi FAQPage schema cho trang Wind.
4. Thêm hreflang cho Solar và Services.
5. Thêm đoạn mô tả quy trình kiểm tra trên trang Wind (không ghi mốc thời gian).
6. Cần chủ website cung cấp hoặc xác nhận: tên dùng trong schema (thương hiệu hay tên pháp lý), logo vuông, con số "16 dự án, khoảng 1.340 MW" (chưa đăng), cập nhật địa chỉ trên Geospatial World, Google Business Profile, bài LinkedIn về Ea Nam (đã có bản nháp, chưa đăng).
7. Chưa kiểm tra bản mobile của khối lãnh đạo ở cả hai ngôn ngữ.
8. Các dự án điện gió còn lại trên trang Projects vẫn ghi "External Blade Inspections"; cần xác nhận phạm vi thực tế từng dự án trước khi sửa.

## Kết quả nghiệm thu

- **Entity Block nổi bật đầu trang chủ EN và VI, 54 từ, đủ 5 yếu tố Ai – Làm gì – Ở đâu – Đối tác – Lịch sử:** Đạt.
- **Ngữ nghĩa EN và VI khớp nhau:** Đạt.
- **Không bị Hero đè trên desktop (1920, 1440, 1024 px):** Đạt.
- **Nội dung About, Wind, Projects không còn mâu thuẫn về phạm vi kiểm tra (riêng dự án Tài Tâm và các tuyên bố đã gỡ):** Đạt.
- **Tiến độ tổng thể hạng mục GEO-07:** **100% cho Entity Block**; các hạng mục nội dung và schema liên quan còn mở như danh sách trên.

## Liên kết kiểm chứng

- Trang chủ EN: https://veneria-energy.com/
- Trang chủ VI: https://veneria-energy.com/vi/
- About EN: https://veneria-energy.com/about-us/
- About VI: https://veneria-energy.com/vi/ve-chung-toi/
- Wind EN: https://veneria-energy.com/wind-inspection/
- Wind VI: https://veneria-energy.com/vi/he-thong-dien-gio/
- Projects EN: https://veneria-energy.com/projects/
- Projects VI: https://veneria-energy.com/vi/du-an/
- llms.txt: https://veneria-energy.com/llms.txt
