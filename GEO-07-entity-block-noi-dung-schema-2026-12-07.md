# GEO-07 — Tuần 2: Nội dung & Schema

**Ngày cập nhật:** 07/12/2026  
**Website:** [Trang chủ EN](https://veneria-energy.com/) · [Trang chủ VI](https://veneria-energy.com/vi/)  
**Phạm vi:** Khối định vị thương hiệu sau Hero; mô tả Organization; phạm vi phục vụ Việt Nam; địa điểm vận hành Khánh Hòa.

## Trạng thái nghiệm thu

> **Nội dung biên tập: hoàn thành. Tích hợp Schema trên trang công khai: chưa xác nhận đạt. Chưa thể kết luận GEO-07 hoàn thành 100%.**

Nội dung giới thiệu được đặt sau Hero trên hai trang chủ; mô tả song ngữ đã được lưu trong Rank Math Local SEO. Cache LiteSpeed đã được làm mới thành công. Tuy nhiên, lượt kiểm tra độc lập trước đó chưa tìm thấy thực thể `Organization`, `areaServed` hoặc `location` trong dữ liệu mà trang công khai cung cấp. Sau khi lưu cấu hình và làm mới cache, lượt xác minh mới vẫn chưa tải xong để xác nhận lại. Vì vậy không ghi nhận KPI Schema là đạt.

## Mục tiêu GEO-07

Nêu rõ Veneria là ai, cung cấp dịch vụ gì, hoạt động ở đâu, quan hệ với Zeitview và lịch sử từ năm 2011. Thông tin EN/VI cần nhất quán, còn cấu trúc Schema phải được phát hiện trên trang công khai.

## Nội dung định vị trang chủ

Khối định vị gồm nhãn, tiêu đề H2 và đoạn giới thiệu, đặt sau Hero và trước phần Zeitview.

### English

> Veneria Energy Joint Stock Company is a Vietnamese renewable energy company providing drone inspection for wind turbines and solar plants. Established in November 2011 as a consulting and project development firm, Veneria now inspects wind and solar assets across Vietnam from offices in Hanoi and Khanh Hoa. It is Zeitview's exclusive partner in Vietnam.

### Tiếng Việt

> Công ty Cổ phần Năng lượng Veneria (Veneria Energy) là doanh nghiệp năng lượng tái tạo của Việt Nam, cung cấp dịch vụ kiểm tra tuabin gió và nhà máy điện mặt trời bằng drone. Thành lập từ tháng 11 năm 2011 với hoạt động tư vấn và phát triển dự án, Veneria hiện kiểm tra tài sản điện gió và điện mặt trời trên khắp Việt Nam từ các văn phòng tại Hà Nội và Khánh Hòa. Veneria là đối tác độc quyền của Zeitview tại Việt Nam.

| Yếu tố định vị | Thông tin EN/VI |
|---|---|
| Ai | Veneria Energy Joint Stock Company / Công ty Cổ phần Năng lượng Veneria |
| Làm gì | Kiểm tra tuabin gió và nhà máy điện mặt trời bằng drone |
| Phạm vi phục vụ | Vietnam / Việt Nam |
| Địa điểm | Văn phòng Hà Nội; đội vận hành Khánh Hòa |
| Đối tác | Zeitview; đối tác độc quyền tại Việt Nam |
| Lịch sử | Thành lập tháng 11/2011; khởi đầu với tư vấn và phát triển dự án |

## Thay đổi đã thực hiện

### Mô tả doanh nghiệp trong Rank Math

Trường mô tả tổ chức trong **Rank Math → Titles & Meta → Local SEO** có nội dung song ngữ, nêu dịch vụ drone cho điện gió và điện mặt trời, phạm vi Việt Nam, văn phòng Hà Nội và Khánh Hòa, mốc 2011 và quan hệ với Zeitview. Đã lưu lại cấu hình trong lần rà soát này.

Rank Math hiện khai báo Hà Nội là địa chỉ chính. Không thay địa chỉ trụ sở này bằng địa chỉ Khánh Hòa; Khánh Hòa là địa điểm đội vận hành.

### Dữ liệu Schema bổ sung

Đã có nỗ lực thêm JSON-LD vào trang chủ EN/VI để khai báo:

- `@type: Organization`
- `@id: https://veneria-energy.com/#organization`
- `areaServed: Vietnam / Việt Nam`
- `location` tại Khánh Hòa cùng `PostalAddress`

**Lưu ý nghiệm thu:** Trạng thái trong trình dựng trang hoặc việc nhấn Lưu không chứng minh rằng JSON-LD đã được xuất ra HTML công khai. Trình kiểm tra độc lập chưa phát hiện các thuộc tính trên, do đó phần này đang được xem là **chưa đạt xác minh**, không ghi là hoàn thành.

### Cache và trang hiển thị

- LiteSpeed Cache báo: **“Purged all caches successfully.”**
- Trang chủ VI công khai hiển thị khối định vị sau Hero.
- Elementor cho thấy nội dung định vị có trên các trang chủ EN/VI; vị trí trong giao diện được xác nhận trong trình dựng.
- Footer công khai có thông tin địa chỉ Hà Nội và Khánh Hòa.
- Các điểm trên xác nhận nội dung nhìn thấy và thao tác làm mới cache; chúng không thay thế kiểm tra Schema trên HTML công khai.

## Kết quả kiểm tra độc lập

Công cụ đã dùng: [Schema.org Markup Validator](https://validator.schema.org/). Đây là trình kiểm tra Schema.org độc lập, **không phải Google Search Console hoặc Google Rich Results Test**.

| URL | Kết quả lượt kiểm tra đã đọc được | Kết luận cho GEO-07 |
|---|---|---|
| [EN](https://veneria-energy.com/) | 6 lỗi thuộc nhóm microformat `hentry`; phát hiện `WebPage` và `Article`; không thấy `Organization`, `areaServed` hoặc `location` | Chưa đạt xác minh Schema |
| [VI](https://veneria-energy.com/vi/) | 4 lỗi thuộc nhóm microformat `hentry`; phát hiện `WebPage` và `Article`; không thấy `Organization`, `areaServed` hoặc `location` | Chưa đạt xác minh Schema |

Lỗi `hentry` là kết quả riêng của dữ liệu microformat hiện có. Dù các lỗi này có thể không liên quan trực tiếp đến Organization Schema, yêu cầu cốt lõi của GEO-07 vẫn chưa được xác nhận vì Validator không thấy thực thể và thuộc tính cần nghiệm thu.

Sau khi lưu lại Local SEO và làm mới cache, lượt chạy xác minh tiếp theo không tải hoàn tất trong phiên này. Vì vậy không dùng lượt đó để thay thế kết quả đã đọc được ở bảng trên.

## Tiêu chí nghiệm thu GEO-07

| KPI | Trạng thái | Bằng chứng / việc còn thiếu |
|---|---|---|
| Đoạn định vị EN 50–70 từ trả lời ai/làm gì/ở đâu/đối tác/lịch sử | Đạt về nội dung | Đoạn EN đã đặt trên trang chủ |
| Nội dung VI tương đương ngữ nghĩa với EN | Đạt về nội dung | Đoạn VI đã đặt trên trang chủ |
| Khối định vị xuất hiện sau Hero trên EN và VI | Đạt về hiển thị trong Elementor | Cần kiểm tra hiển thị trực tiếp ở cả hai URL nếu nghiệm thu giao diện |
| Mô tả Organization song ngữ được lưu trong Rank Math | Đạt về cấu hình | Đã rà soát và nhấn lưu Local SEO |
| Schema Organization được phát hiện trên trang công khai EN/VI | **Chưa đạt xác minh** | Validator chưa thấy `Organization` |
| `areaServed` khai báo Việt Nam trong Schema công khai | **Chưa đạt xác minh** | Validator chưa thấy thuộc tính |
| `location`/địa chỉ vận hành Khánh Hòa trong Schema công khai | **Chưa đạt xác minh** | Validator chưa thấy thuộc tính |
| Kiểm tra độc lập sau khi làm mới cache | **Chưa hoàn tất** | Cache đã làm mới; lượt kiểm tra sau đó chưa trả kết quả cuối |

## Kết luận nghiệm thu GEO-07

**Chưa thể ghi “Hoàn thành 100% theo KPI đã nêu.”**

Phần nội dung định vị và mô tả doanh nghiệp đã được cập nhật; cache đã làm mới. Nhưng tiêu chí Schema quan trọng nhất — công cụ độc lập nhận diện Organization, phạm vi phục vụ Việt Nam và địa điểm vận hành Khánh Hòa trên cả EN và VI — chưa được chứng minh bằng kết quả công khai. Trạng thái phù hợp hiện tại là **đã hoàn thành nội dung, còn mở bước tích hợp/xác minh Schema**.

Chỉ đổi kết luận thành **“Hoàn thành 100% theo KPI đã nêu.”** sau khi Validator đọc được các thuộc tính yêu cầu trên cả hai URL. Google Search Console chưa được dùng để xác nhận Schema trong lần nghiệm thu này; Rich Results Test của Google là công cụ bổ sung cho các kết quả nhiều định dạng mà Google hỗ trợ, không thay thế việc kiểm tra toàn bộ thuộc tính Schema.org.

## Bước bắt buộc để đóng GEO-07

1. Xác định điểm chèn JSON-LD đang được xuất ra HTML công khai trên cả hai trang.
2. Chỉnh cách chèn để chỉ có một thực thể Organization chính, dùng chung `@id`; không tạo Organization trùng lặp.
3. Làm mới cache sau khi lưu.
4. Chạy lại [Schema.org Markup Validator](https://validator.schema.org/) với từng URL EN và VI.
5. Xác nhận cả hai trang có `Organization`, `areaServed` là Việt Nam, và `location` chứa địa chỉ đội vận hành Khánh Hòa.
6. Ghi ngày, URL, kết quả validator và ảnh chụp bằng chứng vào mục nghiệm thu; khi đạt mới đổi trạng thái sang hoàn thành 100%.

## Hạng mục GEO khác còn mở

Các mục sau không thuộc KPI GEO-07 đang nghiệm thu và cần theo dõi riêng:

1. Viết lại title và meta description cho các trang chính EN/VI.
2. Rà soát và bổ sung H1 cho trang chủ, About, Projects, Solar, News và Wind.
3. Bổ sung Schema Service cho dịch vụ Wind/Solar và FAQPage khi có nội dung FAQ phù hợp.
4. Bổ sung hreflang cho Solar và Services.
5. Bổ sung quy trình kiểm tra ở trang Wind; không tự đặt thời gian bàn giao chưa được xác nhận.
6. Xác nhận tên pháp lý/thương hiệu, logo vuông và số liệu dự án trước khi đưa vào Schema.
7. Kiểm tra thông tin tại hồ sơ ngoài website như Google Business Profile và Geospatial World.
8. Xác nhận phạm vi thực tế của từng dự án trước khi chỉnh nội dung Projects.
9. Rà soát hiển thị mobile của khối lãnh đạo trên About EN/VI.

## Liên kết kiểm chứng

- [Trang chủ EN](https://veneria-energy.com/)
- [Trang chủ VI](https://veneria-energy.com/vi/)
- [About EN](https://veneria-energy.com/about-us/)
- [About VI](https://veneria-energy.com/vi/ve-chung-toi/)
- [Wind EN](https://veneria-energy.com/wind-inspection/)
- [Wind VI](https://veneria-energy.com/vi/he-thong-dien-gio/)
- [Projects EN](https://veneria-energy.com/projects/)
- [Projects VI](https://veneria-energy.com/vi/du-an/)
- [Schema.org `areaServed`](https://schema.org/areaServed)
- [Schema.org `location`](https://schema.org/location)

