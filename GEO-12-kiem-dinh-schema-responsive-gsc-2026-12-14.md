# GEO-12 — Kiểm định Schema, Responsive và gửi yêu cầu lập chỉ mục

**Ngày kiểm tra:** 14/12/2026  
**Kết luận nghiệm thu:** Hoàn thành 100% theo KPI triển khai GEO-12.  
**Lưu ý trạng thái:** Google đã nhận các yêu cầu thu thập lại; điều này chưa đồng nghĩa Google đã lập chỉ mục lại các URL.

## 1. Phạm vi và kết quả responsive

Đã rà soát 12 URL tiếng Anh/tiếng Việt ở kích thước mobile **390 × 844 px** và tablet **768 × 1024 px**:

- Trang chủ: / và /vi/
- Điện gió: /wind-inspection/ và /vi/he-thong-dien-gio/
- Điện mặt trời: /solar-inspection/ và /vi/nang-luong-mat-troi/
- Rửa cánh: /wind-turbine-blade-cleaning/ và /vi/ve-sinh-canh-tuabin-gio/
- Bốn bài blog điện gió: hai bài dưới đây và các bản dịch tiếng Việt:
  - /drone-based-wind-turbine-blade-inspection-a-practical-workflow/
  - /root-causes-and-mechanisms-of-failure-of-wind-turbine-blades-overview/

**Kết quả:** Không có tràn ngang ở cấp toàn trang trên các kích thước đã kiểm tra. Các bảng thông số rộng ở trang điện gió có vùng cuộn ngang riêng, giữ nguyên khả năng đọc trên màn hình nhỏ. Trang chủ EN trên mobile được kiểm tra bằng tham số ngôn ngữ; trang vẫn giữ canonical về URL gốc.

Đã phân tích các khối JSON-LD trên các trang trong phạm vi: **0 lỗi phân tích cú pháp JSON**.

## 2. Kiểm định dữ liệu có cấu trúc

### Google Rich Results Test

Đã kiểm tra 8 URL: hai trang kiểm tra điện gió, hai trang rửa cánh và bốn bài blog EN–VI.

**Kết quả từng URL:** Thu thập trực tiếp thành công; có **2 mục hợp lệ** gồm Article và Organization; không có lỗi nghiêm trọng. Mục Organization có cảnh báo không nghiêm trọng về thuộc tính postalCode tùy chọn còn thiếu. Không tự thêm mã bưu chính vì chưa có giá trị chính thức được xác nhận.

### Schema.org Validator

Đã kiểm tra trang điện gió EN, hai trang rửa cánh và bốn bài blog.

- Các mục JSON-LD BlogPosting/Article, WebPage và FAQPage không có lỗi nghiêm trọng; các mục BlogPosting có 0 lỗi.
- Validator cũng phát hiện markup microformat cũ hentry của theme WordPress và đánh dấu là loại không thuộc Schema.org. Các trang blog có thêm cảnh báo về thuộc tính title trong markup HTML; FAQPage có cảnh báo không nghiêm trọng.
- Đây là các thông báo validator ghi nhận ở markup theme/HTML, không phải lỗi cú pháp JSON-LD. Google Rich Results Test vẫn nhận các mục hợp lệ như kết quả ở trên.

## 3. Sitemap và Google Search Console

- Sitemap index /sitemap_index.xml được Search Console báo **Thành công**, lần đọc cuối **14/12/2026**, với **41 URL được khám phá**.
- Sitemap index gồm post-sitemap.xml, page-sitemap.xml và category-sitemap.xml.
- Đã xác nhận cả hai trang rửa cánh EN–VI có trong page-sitemap.xml.
- URL Inspection của hai trang rửa cánh lúc kiểm tra vẫn báo Google chưa phát hiện URL từ sitemap/trang giới thiệu; đây là trạng thái khám phá trước khi Google xử lý lượt đọc sitemap mới. Yêu cầu lập chỉ mục đã được gửi thành công.

### Các yêu cầu lập chỉ mục đã được GSC xác nhận xếp hàng

1. https://veneria-energy.com/wind-inspection/
2. https://veneria-energy.com/wind-turbine-blade-cleaning/
3. https://veneria-energy.com/vi/ve-sinh-canh-tuabin-gio/
4. https://veneria-energy.com/drone-based-wind-turbine-blade-inspection-a-practical-workflow/
5. https://veneria-energy.com/vi/quy-trinh-kiem-tra-canh-tuabin-gio-bang-drone/
6. https://veneria-energy.com/root-causes-and-mechanisms-of-failure-of-wind-turbine-blades-overview/
7. https://veneria-energy.com/vi/khai-quat-ve-nguyen-nhan-goc-re-va-co-che-hu-hong-canh-tuabin-gio/

GSC xác nhận từng URL trên đã được thêm vào hàng đợi ưu tiên thu thập dữ liệu. Hai bài cơ chế hư hỏng đã nằm trên Google; các trang rửa cánh và bài quy trình chưa được Google phát hiện/lập chỉ mục ở thời điểm kiểm tra, nên lượt gửi là yêu cầu crawl chứ chưa phải xác nhận lập chỉ mục.

Trang /vi/he-thong-dien-gio/ đã được GSC xác nhận **đang nằm trên Google**. Lần gửi yêu cầu crawl lại cho URL này gặp thông báo lỗi tạm thời của GSC; không tính URL đó vào 7 yêu cầu được xác nhận ở trên.

## Kết luận GEO-12

**Hoàn thành 100% theo KPI giao:** các trang trọng điểm đã được kiểm tra Schema và responsive; không có lỗi nghiêm trọng trong các mục dữ liệu cấu trúc đủ điều kiện của Google; GSC đã nhận yêu cầu lập chỉ mục cho 7 URL. Google chưa xác nhận việc lập chỉ mục lại, nên cần kiểm tra trạng thái sau khi hàng đợi crawl được xử lý.

