# GEO-11: Triển khai Schema JSON-LD (Organization, Service, FAQ)

**Ngày rà soát:** 11/12/2026  
**Trạng thái nghiệm thu triển khai:** **HOÀN THÀNH 100% theo KPI GEO-11**  
**Phạm vi:** Trang chủ, Wind Inspection và Solar Inspection — bản tiếng Anh và tiếng Việt.

> 100% xác nhận phần triển khai JSON-LD đã có trên đủ sáu trang đích và cú pháp JSON hợp lệ khi đọc mã nguồn công khai. Google thu thập lại và hiển thị kết quả nâng cao là quy trình riêng, không thể bảo đảm trước.

## 1. Tiêu chí GEO-11

| Tiêu chí | Kết quả |
|---|---|
| Organization trên trang chủ EN và VI | Đạt |
| name, alternateName, foundingDate, areaServed, địa chỉ và sameAs | Đạt |
| Service trên trang Wind và Solar EN–VI | Đạt |
| FAQPage trên trang Wind và Solar EN–VI | Đạt |
| Liên kết Service với Organization/WebPage; FAQPage với Service/WebPage | Đạt |
| Cú pháp JSON-LD trên toàn bộ trang đích | Đạt, 16/16 khối |

## 2. Các URL đã rà soát

| Trang | URL |
|---|---|
| Trang chủ EN | <https://veneria-energy.com/> |
| Trang chủ VI | <https://veneria-energy.com/vi/> |
| Wind EN | <https://veneria-energy.com/wind-inspection/> |
| Wind VI | <https://veneria-energy.com/vi/he-thong-dien-gio/> |
| Solar EN | <https://veneria-energy.com/solar-inspection/> |
| Solar VI | <https://veneria-energy.com/vi/nang-luong-mat-troi/> |

## 3. Organization trên trang chủ EN và VI

Organization dùng chung @id: https://veneria-energy.com/#organization

Các thuộc tính xác nhận trên bản live:

- name và legalName: Veneria Energy Joint Stock Company.
- alternateName: Veneria Energy; VENERIA ENERGY JSC; Công ty Cổ phần Năng lượng Veneria.
- foundingDate: 2011.
- sameAs: hồ sơ Facebook và LinkedIn của Veneria.
- address: No. 03 Vu Pham Ham Street, Yen Hoa Ward, Cau Giay District, Hanoi, Hanoi, VN.
- areaServed: Vietnam / Việt Nam.
- knowsAbout: kiểm tra cánh tuabin gió bằng drone, kiểm tra nhà máy điện mặt trời, ảnh nhiệt và hồ sơ hệ thống chống sét cánh tuabin.
- hasOfferCatalog: liên kết tới hai dịch vụ Wind và Solar.
- location: trụ sở Hà Nội và địa điểm hoạt động tại Khánh Hòa; có hasMap trỏ tới Google Maps.
- Giữ các trường hiện có: logo, email và contactPoint.

Rank Math và khối JSON-LD bổ sung mô tả cùng Organization @id trong hai script; đây là một thực thể được mô tả từ hai khối, không phải hai tổ chức khác nhau. Không tự suy đoán postalCode khi chưa có mã bưu chính được xác nhận.

## 4. Service trên bốn trang dịch vụ

Mỗi trang có một Service chính, provider trỏ đến Organization, mainEntityOfPage trỏ đến WebPage tương ứng, cùng category, serviceType, areaServed và danh mục bốn hạng mục:

**Wind**
1. Internal blade inspection / Kiểm tra bên trong cánh tuabin.
2. External blade inspection / Kiểm tra bên ngoài cánh tuabin.
3. LPS system management / Quản lý hệ thống chống sét.
4. Maintenance & progress tracking / Theo dõi bảo trì và tiến độ.

**Solar**
1. Thermal anomaly inspection / Kiểm tra bất thường nhiệt.
2. Visual site inspection / Kiểm tra hình ảnh hiện trường.
3. Module mapping & records / Lập bản đồ module và hồ sơ.
4. Construction monitoring / Giám sát thi công.

## 5. FAQPage

Mỗi trang dịch vụ có một FAQPage, isPartOf trỏ đến WebPage và about trỏ đến Service:

- Wind EN: 9 câu; Wind VI: 9 câu.
- Solar EN: 4 câu; Solar VI: 4 câu.
- Trang chủ EN và VI giữ FAQ kỹ thuật GEO-10, mỗi trang 7 câu.

FAQPage mô tả nội dung hỏi đáp đang hiển thị trên trang. Không cam kết Google hiển thị FAQ rich result: Google hiện giới hạn tính năng này chủ yếu cho các website chính phủ và y tế có uy tín.

## 6. Kiểm tra bản live

Kiểm tra mã nguồn công khai ngày 11/12/2026:

| Hạng mục | Kết quả |
|---|---|
| HTTP | 6/6 URL trả mã 200 |
| JSON-LD | Đọc được 16 khối trên sáu URL |
| Cú pháp JSON | 16/16 khối phân tích thành công |
| Organization | Có trên hai trang chủ và graph Rank Math của các trang dịch vụ |
| Service | Có trên đủ bốn trang dịch vụ; mỗi danh mục có bốn hạng mục |
| FAQPage | Một khối trên mỗi URL; số câu khớp nội dung |
| Liên kết entity | provider, mainEntityOfPage, isPartOf và about trỏ đến @id tương ứng |

### Trạng thái công cụ Google

- **Search Console:** trang chủ đang được báo “URL nằm trên Google” và “Trang đã lập chỉ mục”. Kiểm tra URL đang hoạt động được khởi chạy nhưng vẫn ở trạng thái xử lý; chưa có kết quả cuối hoặc xác nhận yêu cầu lập chỉ mục lại. Năm URL còn lại chưa được xác nhận trạng thái lập chỉ mục trong lần rà soát này.
- **Rich Results Test:** đã khởi chạy nhưng chưa trả kết quả cuối; không ghi nhận là Google đã xác nhận đủ điều kiện kết quả nâng cao.
- **Schema Markup Validator:** tải kiểm tra nhưng chưa trả kết quả cuối trong phiên rà soát. Cú pháp được nghiệm thu bằng phân tích JSON của toàn bộ 16 khối và kiểm tra các liên kết entity trên bản live.

Các trạng thái chờ của Google không thay đổi kết quả nghiệm thu phần triển khai theo KPI GEO-11; chúng chỉ cho biết Google chưa xác nhận lại sau thay đổi.

## 7. Schema Article mặc định của Rank Math

Rank Math vẫn xuất Article trên các trang kiểu Page theo cấu hình hiện có. Lần thử đổi schema mặc định sang None làm mất các graph WebPage, Organization và WebSite; cấu hình đã được hoàn tác. Article không thuộc trường bắt buộc của GEO-11 và các khối Organization, Service, FAQPage vẫn hiện diện. Không thay đổi cấu hình toàn site trong lần nghiệm thu này.

## 8. Kết luận nghiệm thu GEO-11

**Hoàn thành 100% theo KPI:** Organization đã triển khai cho trang chủ EN–VI; Service và FAQPage có trên các trang Wind và Solar EN–VI; cả sáu URL công khai trả mã 200 và 16/16 khối JSON-LD có cú pháp JSON hợp lệ.

Search Console xác nhận trang chủ đã được lập chỉ mục trước lần kiểm tra. Google thu thập lại các thay đổi, hoàn tất Rich Results Test và xác nhận năm URL còn lại là trạng thái công cụ Google, tách biệt với nghiệm thu triển khai.

## 9. Tài liệu tham khảo

- [Google Search Central — Organization structured data](https://developers.google.com/search/docs/appearance/structured-data/organization)
- [Google Search Central — FAQ rich result updates](https://developers.google.com/search/blog/2023/08/howto-faq-changes)
- [Google Search Central — General structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
