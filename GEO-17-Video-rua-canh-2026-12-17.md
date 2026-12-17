# GEO-17 Tuần 3: Tối ưu video rửa cánh trên trang dịch vụ

Ngày thực hiện: 17/12/2026
Trang: https://veneria-energy.com/wind-turbine-blade-cleaning/ (EN) và https://veneria-energy.com/vi/ve-sinh-canh-tuabin-gio/ (VI)
Trạng thái: Hoàn thành phần triển khai. Cảnh báo "Video không nằm trên trang xem" trong Search Console đã được ghi nhận và có hướng xử lý (xem mục 5).

## 1. Video nhúng
- File: `/wp-content/uploads/2026/12/VENERIA-Drone-Wind-Turbine-Blade-Cleaning.mp4` (1920x1080, 43 giây, khoảng 47 MB).
- Là video hiện trường của Veneria, đã có sẵn trên cả hai trang (hero). Không thay video.
- Thẻ `<video>` có `controls`, `playsinline`, `preload="metadata"`, `aria-label` và `aria-describedby` trỏ tới phần transcript.
- Mobile: kiểm tra ở khung hẹp, video co đúng tỉ lệ 16:9, không tràn ngang, bấm phát được, transcript mở ra bình thường.

## 2. Thumbnail
- Cắt một khung hình rõ nhất từ chính video (giây 21, có drone cạnh cánh, không có chữ chồng) làm poster.
- Ảnh JPEG 1280x720, khoảng 98 KB, đã tải lên thư viện media (ID 12670) kèm alt text.
- URL: `/wp-content/uploads/2026/12/veneria-wind-turbine-blade-cleaning-video-poster.jpg` (trả mã 200).
- Gắn vào thuộc tính `poster` của video trên cả hai trang, và vào `thumbnailUrl` của VideoObject.

## 3. Tiêu đề, mô tả EN và VI
| | EN | VI |
|---|---|---|
| Tên | Drone-assisted wind turbine blade cleaning in Vietnam | Vệ sinh cánh tuabin gió bằng drone tại Việt Nam |
| Mô tả | Veneria field footage of a DJI drone positioning a water spray nozzle next to a wind turbine blade... | Video hiện trường của Veneria ghi lại drone DJI đưa vòi phun nước đến sát cánh tuabin gió... |
| Chú thích dưới video | Official Veneria footage, 43 sec | Video hiện trường Veneria, 43 giây |

## 4. Transcript
- Có khối "Video transcript" (EN) và "Bản ghi nội dung video" (VI) ngay dưới video, mở/đóng được, gồm 5 mốc thời gian: 0:00, 0:07, 0:14, 0:28, 0:41.
- Nội dung ghi lại chữ trên màn hình ("Drone cleaning for wind turbine blades", "Blade surface buildup", "Direct water-jet cleaning", màn hình kết có nút "Request a quote") và mô tả cảnh quay. Không thêm thông số kỹ thuật nào.
- Chưa tạo file phụ đề .vtt. Lý do: video có kênh âm thanh nhưng mình không xác nhận được có lời nói hay chỉ là nhạc nền. Nếu video có thuyết minh, cần kịch bản gốc để làm phụ đề chính xác.

## 5. VideoObject và Search Console
VideoObject đã thêm vào JSON-LD của cả hai trang, cùng với Service và FAQPage đã có. Kiểm tra trên bản live:
- `contentUrl` trùng đúng với nguồn video đang hiển thị trên trang.
- `thumbnailUrl` truy cập được (mã 200). `duration` PT43S, `uploadDate` 2026-12-14 (ngày tải file lên), kèm `transcript`.
- Liên kết với Organization (publisher), WebPage (isPartOf) và Service (about).
- JSON hợp lệ, mỗi trang chỉ có một VideoObject.

Báo cáo Video indexing (Search Console, property https://veneria-energy.com/, cập nhật 14/12/2026):
- Đã lập chỉ mục: 0 video. Chưa lập chỉ mục: 4 video, một lý do: **"Video không nằm trên trang xem" (Video isn't on a watch page)**.
- 4 trang bị ghi nhận: trang rửa cánh EN và VI (video rửa cánh, thu thập 14/12), trang Wind inspection EN và VI (video veneria-about-piano.mp4).
- Google đã thấy và thu thập được video, URL trang crawl được. Lỗi này nghĩa là video không phải nội dung chính của trang, vì đây là trang dịch vụ có nhiều nội dung khác. Đây là cảnh báo mang tính cấu trúc, không phải lỗi kỹ thuật hay lỗi dữ liệu.
- Trạng thái xác thực trong báo cáo đã ghi "Đã bắt đầu" từ 17/12/2026. Cần chờ Google kiểm tra lại, thường vài ngày đến vài tuần.

## 6. Việc nên làm tiếp
1. Nếu muốn video xuất hiện trong kết quả tìm kiếm video: tạo một trang riêng (ví dụ `/wind-turbine-blade-cleaning-video/` và bản VI) có video là nội dung chính, rồi liên kết từ trang dịch vụ. Chưa làm vì cần bạn quyết định có thêm trang mới hay không.
2. Nén video (hiện khoảng 47 MB) xuống khoảng 8 đến 12 MB, hoặc đưa lên YouTube rồi nhúng. Máy chủ hiện không trả `Accept-Ranges` cho file này nên khách có mạng yếu có thể tải chậm.
3. Sau 1 đến 2 tuần, kiểm tra lại báo cáo Video indexing và mục Enhancements > Video xem dữ liệu có cấu trúc video có được ghi nhận không.
4. Cung cấp kịch bản hoặc xác nhận thuyết minh của video nếu có, để làm phụ đề .vtt đầy đủ.

## Lưu ý vận hành
- Không mở hai trang này bằng trình soạn thảo WordPress hay Elementor để sửa, vì lưu qua đó từng làm hỏng nội dung và mất schema. Hãy nhờ mình sửa.
