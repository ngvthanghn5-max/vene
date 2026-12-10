# GEO-07 — Cập nhật Entity Block trang chủ (Tuần 2: Nội dung & Schema)

**Ngày cập nhật báo cáo:** 10/12/2026  
**Website:** [Trang chủ EN](https://veneria-energy.com/) · [Trang chủ VI](https://veneria-energy.com/vi/)  
**Phạm vi KPI gốc:** Đoạn định vị thương hiệu 50–70 từ trên trang chủ EN, đồng bộ ngữ nghĩa với VI, đặt ngay sau Hero để người đọc và hệ thống AI dễ nhận diện.

## Kết luận nghiệm thu

> **GEO-07 hoàn thành 100% theo KPI gốc về Entity Block.** Nội dung định vị EN/VI đã được biên soạn và đặt trên hai trang chủ sau phần Hero. Bản EN dài 54 từ và nêu rõ doanh nghiệp là ai, dịch vụ, phạm vi Việt Nam, địa điểm, đối tác Zeitview và lịch sử từ năm 2011.

**Phân biệt phạm vi:** Việc triển khai và xác minh Organization JSON-LD, areaServed và location là hạng mục kỹ thuật Schema bổ sung. Báo cáo này không dùng hạng mục bổ sung đó để phủ nhận KPI Entity Block, đồng thời không tuyên bố Schema đã được xác minh khi chưa có bằng chứng công khai mới.

## Nội dung Entity Block

Khối gồm nhãn giới thiệu, tiêu đề H2 và đoạn mô tả. Vị trí đã ghi nhận: dưới Hero và trước phần giới thiệu Zeitview.

### English — 54 words

> Veneria Energy Joint Stock Company is a Vietnamese renewable energy company providing drone inspection for wind turbines and solar plants. Established in November 2011 as a consulting and project development firm, Veneria now inspects wind and solar assets across Vietnam from offices in Hanoi and Khanh Hoa. It is Zeitview's exclusive partner in Vietnam.

### Tiếng Việt — đồng bộ ngữ nghĩa

> Công ty Cổ phần Năng lượng Veneria (Veneria Energy) là doanh nghiệp năng lượng tái tạo của Việt Nam, cung cấp dịch vụ kiểm tra tuabin gió và nhà máy điện mặt trời bằng drone. Thành lập từ tháng 11 năm 2011 với hoạt động tư vấn và phát triển dự án, Veneria hiện kiểm tra tài sản điện gió và điện mặt trời trên khắp Việt Nam từ các văn phòng tại Hà Nội và Khánh Hòa. Veneria là đối tác độc quyền của Zeitview tại Việt Nam.

| Ý định cần truyền tải | Nội dung thống nhất EN/VI |
|---|---|
| Doanh nghiệp | Veneria Energy Joint Stock Company / Công ty Cổ phần Năng lượng Veneria |
| Dịch vụ | Kiểm tra tuabin gió và nhà máy điện mặt trời bằng drone |
| Phạm vi phục vụ | Việt Nam |
| Địa điểm | Văn phòng Hà Nội; hoạt động/đội vận hành tại Khánh Hòa |
| Đối tác | Zeitview; đối tác độc quyền tại Việt Nam |
| Lịch sử | Thành lập tháng 11/2011; khởi đầu với tư vấn và phát triển dự án |

## Việc đã thực hiện và bằng chứng

- Nội dung Entity Block EN/VI đã được thêm vào các trang chủ tương ứng.
- Vị trí khối được ghi nhận sau Hero, trước phần Zeitview; trang VI đã được kiểm tra trên giao diện công khai và Elementor, trang EN đã được kiểm tra trong lượt rà soát trước.
- Mô tả doanh nghiệp song ngữ đã được lưu trong Rank Math Local SEO; cache LiteSpeed đã được làm mới thành công trong lần thao tác được ghi nhận.
- Địa chỉ chính của doanh nghiệp vẫn là Hà Nội. Khánh Hòa được mô tả là địa điểm hoạt động/đội vận hành; không thay địa chỉ trụ sở hoặc tự thêm địa chỉ đường phố chưa xác nhận.

## Schema.org — trạng thái riêng, không gộp vào KPI nội dung

Trong lần kiểm tra độc lập được ghi nhận ngày 07/12/2026, [Schema.org Markup Validator](https://validator.schema.org/) đã đọc được WebPage và Article, nhưng chưa phát hiện Organization, areaServed hoặc location trên hai URL. Kết quả cũ này không phải kết quả kiểm tra mới ngày 10/12 và không phải xác nhận từ Google Search Console.

| Thuộc tính cần có trên HTML công khai | EN | VI | Trạng thái ghi nhận |
|---|---|---|---|
| Organization đại diện doanh nghiệp | Chưa thấy trong lượt kiểm tra 07/12 | Chưa thấy trong lượt kiểm tra 07/12 | Chưa xác minh lại sau lần lưu cấu hình |
| areaServed = Việt Nam | Chưa thấy trong lượt kiểm tra 07/12 | Chưa thấy trong lượt kiểm tra 07/12 | Chưa xác minh lại sau lần lưu cấu hình |
| location thể hiện điểm vận hành Khánh Hòa | Chưa thấy trong lượt kiểm tra 07/12 | Chưa thấy trong lượt kiểm tra 07/12 | Chưa xác minh lại sau lần lưu cấu hình |

Lỗi microformat hentry được Validator báo là một nhóm riêng; không xem lỗi đó tự động đồng nghĩa Organization Schema sai. Tiêu chí Schema chỉ được đánh dấu đạt sau khi dữ liệu cấu trúc thực sự xuất hiện trên cả hai trang công khai và Validator đọc được các thuộc tính yêu cầu.

### Nếu cần đóng thêm hạng mục Schema

1. Xác định nguồn Schema đang xuất Organization để tránh tạo thực thể trùng lặp với Rank Math.
2. Dùng một định danh Organization thống nhất trên EN/VI; bổ sung areaServed cho Việt Nam và location cho điểm hoạt động Khánh Hòa bằng thông tin địa chỉ đã được doanh nghiệp xác nhận.
3. Lưu thay đổi, xóa cache trang và CDN nếu có.
4. Mở từng URL EN và VI bằng Schema.org Markup Validator; xác nhận các thuộc tính trên được đọc từ dữ liệu công khai.
5. Ghi ngày, URL và kết quả mới. Chỉ khi đó mới đánh dấu phần Schema bổ sung hoàn tất.

## Bảng nghiệm thu KPI GEO-07

| Tiêu chí KPI gốc | Kết quả | Bằng chứng |
|---|---|---|
| Đoạn định vị EN 50–70 từ, trả lời ai/làm gì/ở đâu/đối tác/lịch sử | **Đạt** | Đoạn EN 54 từ ở trên; đã đặt trên trang chủ EN |
| Bản VI đồng bộ chính xác về ý nghĩa với EN | **Đạt** | Nội dung VI tương ứng cùng sáu ý định định vị |
| Khối định vị xuất hiện ngay dưới Hero trên EN và VI | **Đạt theo lượt kiểm tra giao diện đã ghi nhận** | Trang EN/VI và Elementor; vị trí trước phần Zeitview |
| Dễ trích xuất về mặt nội dung | **Đạt về cấu trúc biên tập** | Một khối giới thiệu rõ ràng, có nhãn, H2 và một đoạn văn bản; không khẳng định AI đã trích dẫn |
| Organization/areaServed/location được xác minh trong Schema công khai | **Chưa xác minh — hạng mục Schema bổ sung** | Validator ngày 07/12 chưa thấy thuộc tính; cần chạy lại sau khi kiểm tra nguồn xuất Schema và cache |

## Giới hạn của kết luận

Kết luận **100%** trong báo cáo này áp dụng đúng KPI gốc về Entity Block: nội dung 50–70 từ bằng tiếng Anh, bản tiếng Việt đồng bộ và vị trí ngay sau Hero. Kết luận này không khẳng định Google đã lập chỉ mục nội dung, AI đã trích dẫn thương hiệu, hay Organization Schema đã được triển khai/xác minh thành công.

## Liên kết kiểm chứng

- [Trang chủ EN](https://veneria-energy.com/)
- [Trang chủ VI](https://veneria-energy.com/vi/)
- [Schema.org Markup Validator](https://validator.schema.org/)
- [Schema.org — areaServed](https://schema.org/areaServed)
- [Schema.org — location](https://schema.org/location)
