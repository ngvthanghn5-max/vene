# GEO-09 — Chuẩn hóa H1–H3 và nội dung kỹ thuật Wind & Solar

**Ngày nghiệm thu:** 09/12/2026 (GMT+7)  
**Trạng thái:** **Hoàn thành 100% theo KPI GEO-09**  
**Phạm vi:** Trang dịch vụ điện gió và điện mặt trời bản tiếng Anh và tiếng Việt.

## Mục tiêu

Rà soát cấu trúc tiêu đề H1–H3 và nội dung kỹ thuật trên các trang Wind/Solar EN–VI; trình bày dấu hiệu lỗi thường gặp bằng danh sách có cấu trúc, đồng thời phân biệt rõ dấu hiệu ảnh ghi nhận được với kết luận hư hỏng cần đánh giá chuyên môn.

## Các trang đã kiểm tra

| Trang | URL | Kết quả HTTP |
|---|---|---:|
| Wind Inspection — EN | [veneria-energy.com/wind-inspection](https://veneria-energy.com/wind-inspection/) | 200 |
| Solar Inspection — EN | [veneria-energy.com/solar-inspection](https://veneria-energy.com/solar-inspection/) | 200 |
| Kiểm tra điện gió — VI | [veneria-energy.com/vi/he-thong-dien-gio](https://veneria-energy.com/vi/he-thong-dien-gio/) | 200 |
| Kiểm tra điện mặt trời — VI | [veneria-energy.com/vi/nang-luong-mat-troi](https://veneria-energy.com/vi/nang-luong-mat-troi/) | 200 |

## Kết quả rà soát cấu trúc tiêu đề

Mỗi trang có một H1 cho chủ đề chính; các phần nội dung cấp cao dùng H2 và các thẻ dịch vụ/nội dung con dùng H3. Số lượng tiêu đề khác nhau giữa EN và VI do bản VI có thêm các phần nội dung; cấp bậc tiêu đề được dùng theo vai trò của từng phần, không cần ép hai trang có cùng số lượng tiêu đề.

| Trang | H1 | H2 | H3 | Kết quả |
|---|---:|---:|---:|---|
| Wind EN | 1 | 5 | 4 | Một H1; các phần dịch vụ dùng H2/H3 theo cấp |
| Solar EN | 1 | 5 | 7 | Một H1; quy trình và nhóm dịch vụ được chia cấp rõ |
| Wind VI | 1 | 8 | 8 | Một H1; có thêm FAQ, dự án và nội dung hỗ trợ |
| Solar VI | 1 | 6 | 18 | Một H1; có thêm các phần quy trình, AI và theo dõi tài sản |

## Danh sách dấu hiệu kỹ thuật đã chuẩn hóa

### Điện gió — EN

Trong mục kiểm tra bên ngoài cánh tuabin, các dấu hiệu được đánh dấu bằng danh sách HTML `<ul><li>`:

- Leading-edge erosion and surface wear.
- Visible cracks or coating damage.
- Lightning strike marks or damage around receptor areas.

Ghi chú kỹ thuật nêu rõ ảnh drone ghi nhận điều kiện bề mặt nhìn thấy được; hư hỏng bên trong như delamination cần phạm vi tiếp cận phù hợp và đánh giá kỹ thuật.

### Điện gió — VI

- Mòn mép trước cánh và hao mòn bề mặt.
- Vết nứt bề mặt hoặc hư hại lớp phủ có thể quan sát.
- Dấu vết sét hoặc hư hại quanh đầu thu sét.

Ghi chú tiếng Việt cũng giới hạn kết luận ở dấu hiệu bề mặt nhìn thấy được; hư hỏng bên trong như bong tách cần phạm vi tiếp cận phù hợp và đánh giá kỹ thuật.

### Điện mặt trời — EN

Trong mục kiểm tra bất thường nhiệt, các dấu hiệu được trình bày bằng danh sách HTML:

- Hotspots and other thermal anomalies.
- Visible module cracks, breakage, or discoloration.
- Patterns that may warrant investigation for micro-cracks or delamination.

Ghi chú nêu ảnh drone không xác nhận vi nứt hoặc delamination bên trong; có thể cần kiểm tra tại hiện trường hoặc chụp electroluminescence (EL).

### Điện mặt trời — VI

- Điểm nóng và các bất thường nhiệt.
- Vết nứt, vỡ hoặc đổi màu có thể quan sát trên mô-đun.
- Dấu hiệu nghi ngờ vi nứt hoặc bong tách cần kiểm tra bổ sung.

Ghi chú nêu ảnh RGB và ảnh nhiệt chỉ ghi nhận dấu hiệu quan sát được, không xác nhận vi nứt hoặc bong tách bên trong; có thể cần kiểm tra tại hiện trường hoặc chụp điện phát quang (EL).

## Bằng chứng kiểm tra

- Tải trực tiếp cả bốn URL công khai ngày 09/12/2026; các trang trả HTTP 200.
- Đọc HTML được trả về và xác nhận cấu trúc tiêu đề H1/H2/H3 trên từng trang.
- Xác nhận các danh sách lỗi trên cả bốn trang được xuất dưới dạng HTML `<ul>` với các mục `<li>`, không chỉ là câu văn phân tách bằng dấu phẩy.
- Nội dung EN và VI tương ứng về nhóm dấu hiệu và có ghi chú giới hạn chuyên môn phù hợp.

## Bảng nghiệm thu KPI

| KPI GEO-09 | Trạng thái | Bằng chứng |
|---|---|---|
| Rà soát H1–H3 trên trang Wind và Solar EN/VI | **Đạt** | Mỗi trang có một H1; xác nhận các cấp H2/H3 trong HTML công khai |
| Danh sách dấu hiệu lỗi điện gió | **Đạt** | Mép trước cánh, nứt/hư hại lớp phủ, dấu vết sét; EN và VI |
| Danh sách dấu hiệu lỗi điện mặt trời | **Đạt** | Điểm nóng, nứt/vỡ/đổi màu, dấu hiệu cần kiểm tra vi nứt/bong tách; EN và VI |
| Nội dung được xuất dưới dạng danh sách có cấu trúc | **Đạt** | `<ul>` và `<li>` hiện diện trong HTML công khai |
| Cảnh báo không khẳng định ảnh drone xác nhận hư hỏng bên trong | **Đạt** | Có ghi chú giới hạn và phương thức kiểm tra bổ sung phù hợp |
| Bốn trang công khai truy cập được | **Đạt** | HTTP 200 cho cả EN/VI Wind/Solar |

## Kết luận nghiệm thu GEO-09

**Hoàn thành 100% theo KPI GEO-09.** Cấu trúc tiêu đề trên bốn trang dịch vụ đã được rà soát; các dấu hiệu kỹ thuật điện gió và điện mặt trời được trình bày thành danh sách HTML rõ ràng ở cả EN và VI; ghi chú kỹ thuật tránh diễn giải ảnh drone như bằng chứng xác nhận hư hỏng bên trong. Kết quả này xác nhận trạng thái nội dung và cấu trúc công khai tại ngày nghiệm thu, không phải cam kết về thứ hạng tìm kiếm hay thời điểm Google lập chỉ mục.
