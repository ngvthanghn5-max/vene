# GEO-06 — Tối ưu HTML tĩnh, Caching & Sitemap XML

**Ngày thực hiện:** 04/12/2026  
**Website:** https://veneria-energy.com/  
**Trạng thái:** Hoàn thành phần sitemap và xác nhận cache; còn 1 điểm cần xác minh để kết luận 100%.

## Mục tiêu

- Kiểm tra cache và khả năng đọc nội dung cốt lõi của website.
- Làm sạch sitemap khỏi các URL demo/không liên quan.
- Gửi sitemap hiện hành lên Google Search Console (GSC) và xác nhận trạng thái xử lý.

## Ảnh xác minh trước và sau

### Trước khi xử lý

Search Console còn lưu bốn sitemap PHP cũ được gửi từ năm 2025, trong đó hai mục hiển thị 3.001 URL phát hiện mỗi mục.

![Trước khi xử lý — các sitemap PHP cũ còn trong Search Console](GEO-06-evidence/01-before-old-sitemaps.png)

### Sau khi xử lý

Danh sách Search Console chỉ còn sitemap Rank Math và sitemap bài viết đã gửi; cả hai hiển thị **Thành công**. Sitemap index phát hiện 38 URL.

![Sau khi xử lý — sitemap index và post sitemap báo Thành công](GEO-06-evidence/02-after-sitemaps-success.png)

Chi tiết sitemap index xác nhận ba sitemap con đều được đọc thành công: category 2 URL, page 17 URL và post 19 URL.

![Sau khi xử lý — cả ba sitemap con đều báo Thành công](GEO-06-evidence/03-after-sitemap-index-details.png)
## Công việc đã thực hiện

### 1. Kiểm tra sitemap công khai

Đã kiểm tra sitemap index Rank Math: [sitemap_index.xml](https://veneria-energy.com/sitemap_index.xml). Sitemap index hiện chỉ chứa ba sitemap con:

- [page-sitemap.xml](https://veneria-energy.com/page-sitemap.xml): 17 URL trang nội dung.
- [post-sitemap.xml](https://veneria-energy.com/post-sitemap.xml): 19 URL bài viết.
- [category-sitemap.xml](https://veneria-energy.com/category-sitemap.xml): 2 URL danh mục tin tức EN/VI.

Đã rà soát danh sách URL: không thấy các trang demo/shop như `/shop/`, `/cart/`, `/checkout/`, `/my-account/`, `/pricing-tables/`, `/coming-soon/`, `/sample-page/` hoặc các nhóm portfolio/demo được nêu trong yêu cầu. Các URL trong sitemap hiện tại là trang dịch vụ, trang giới thiệu, dự án, khách hàng, tin tức và danh mục tương ứng.

### 2. Dọn sitemap cũ trong Search Console

Đã gỡ bốn sitemap PHP cũ đang còn trong GSC và không còn là sitemap hợp lệ của website:

- `/hiroshi.php?sitemap33.xml`
- `/godsend.php?sitemap13.xml`
- `/hiroshi.php?sitemap.xml`
- `/godsend.php?sitemap.xml`

Các URL cũ hiển thị trang 404 của website. Chúng không được giữ trong danh sách sitemap đang gửi.

### 3. Gửi và xác nhận sitemap mới trong GSC

Đã gửi sitemap index Rank Math và kiểm tra trang chi tiết trong Search Console. GSC báo **“Đã xử lý chỉ mục sơ đồ trang web thành công”**; lần đọc cuối cùng là **03/12/2026**.

| Sitemap | Trạng thái GSC | URL được phát hiện |
|---|---:|---:|
| `sitemap_index.xml` | Thành công | 38 tổng cộng trong các sitemap con |
| `page-sitemap.xml` | Thành công | 17 |
| `post-sitemap.xml` | Thành công | 19 |
| `category-sitemap.xml` | Thành công | 2 |

Tổng 38 là số URL ghi nhận trong ba sitemap con: 17 + 19 + 2. Sitemap index là tệp chỉ mục nên bản thân nó không có URL trang để tính riêng.

### 4. Kiểm tra cache và nội dung trang

- LiteSpeed Cache đang bật **Public Cache**; đây là cấu hình cache trang công khai hiện có. Không đổi các tùy chọn tối ưu JS/CSS vì có thể ảnh hưởng giao diện Elementor và chưa có phép đo trước/sau cho thay đổi đó.
- Nội dung chính trang chủ (tiêu đề hero, nội dung dự án và các đoạn chữ) hiện xuất hiện trong trang được kết xuất.
- Tuy nhiên, công cụ trình duyệt không cho mở phản hồi HTML nguồn thô (`view-source`), vì vậy chưa xác nhận độc lập rằng toàn bộ nội dung cốt lõi có sẵn ngay trong HTML trả về ban đầu, trước khi JavaScript chạy.

## Điểm cần theo dõi

`robots.txt` hiện khai báo `https://veneria-energy.com/wp-sitemap.xml`. Đường dẫn này chuyển tiếp đến sitemap Rank Math `/sitemap_index.xml` và GSC đã đọc thành công. Trong Rank Math, trình sửa robots.txt báo có tệp robots.txt vật lý ở thư mục gốc nên không thể sửa từ màn hình đó. Vì đường dẫn hiện tại vẫn dẫn tới sitemap hợp lệ, chưa can thiệp qua File Manager/hosting trong lượt này.

Để hoàn tất xác minh 100%, cần kiểm tra HTML nguồn thô từ hosting hoặc công cụ HTTP đáng tin cậy. Có thể thay dòng Sitemap trong tệp robots.txt vật lý thành `Sitemap: https://veneria-energy.com/sitemap_index.xml` để khai báo thẳng sitemap Rank Math; sau đó đọc lại robots.txt và xác nhận chuyển hướng/đường dẫn.

## Kết quả nghiệm thu

- **Sitemap sạch URL demo:** Đạt.
- **Sitemap được GSC tiếp nhận, không lỗi:** Đạt; cả sitemap index và ba sitemap con đều báo Thành công.
- **Cache trang công khai:** Đang bật; xác nhận cấu hình hiện có.
- **Nội dung cốt lõi có trong HTML nguồn thô:** Chưa xác minh được bằng công cụ hiện tại.
- **Tiến độ tổng thể:** **90%**. Phần sitemap và cache đã kiểm tra xong; phần xác minh HTML nguồn thô và khai báo trực tiếp trong robots.txt còn mở.

## Liên kết kiểm chứng

- Sitemap index: https://veneria-energy.com/sitemap_index.xml
- Sitemap trang: https://veneria-energy.com/page-sitemap.xml
- Sitemap bài viết: https://veneria-energy.com/post-sitemap.xml
- Sitemap danh mục: https://veneria-energy.com/category-sitemap.xml
- robots.txt: https://veneria-energy.com/robots.txt
- Search Console — thuộc tính `veneria-energy.com`, mục Sơ đồ trang web: https://search.google.com/search-console/sitemaps?resource_id=sc-domain%3Aveneria-energy.com


