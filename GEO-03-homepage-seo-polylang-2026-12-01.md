# GEO-03 — SEO trang chủ, Polylang và hreflang

**Ngày kiểm tra:** 01/12/2026 (GMT+7)

## Title và Meta Description

| Ngôn ngữ | URL | SEO Title | Meta Description |
|---|---|---|---|
| English | [Trang chủ EN](https://veneria-energy.com/) | `Veneria Energy | Drone Inspection for Wind & Solar in Vietnam` | `Drone inspection for wind turbines and solar assets in Vietnam. Veneria Energy delivers aerial data to support asset monitoring, maintenance planning and project decisions.` |
| Tiếng Việt | [Trang chủ VI](https://veneria-energy.com/vi/) | `Veneria Energy | Kiểm tra drone gió & mặt trời Việt Nam` | `Veneria Energy kiểm tra tuabin gió và nhà máy điện mặt trời bằng drone tại Việt Nam, cung cấp dữ liệu hình ảnh và nhiệt hỗ trợ giám sát, bảo trì tài sản.` |

Cả hai trang trả HTTP 200, mỗi trang có đúng một thẻ meta description và title đã chứa từ khóa dịch vụ cùng thị trường Việt Nam.

## URL trang chủ tiếng Việt và chuyển hướng

| URL kiểm tra | Phản hồi | Kết quả |
|---|---:|---|
| `/vi/` | 200 | Trang chủ tiếng Việt hoạt động tại URL ngắn gọn. |
| `/vi/home/` | 301 → 200 | Chuyển hướng một bước đến `/vi/`; URL đích mở bình thường. |
| `/` | 200 | Trang chủ tiếng Anh hoạt động bình thường. |

Đã bật cấu hình Polylang để URL trang chủ tiếng Việt dùng mã ngôn ngữ thay cho slug trang, đồng thời thêm chuyển hướng 301 chính xác cho đường dẫn cũ `/vi/home/`.

## Canonical và hreflang

| Trang | Canonical | Hreflang EN | Hreflang VI |
|---|---|---|---|
| English `/` | `https://veneria-energy.com/` | `https://veneria-energy.com/` | `https://veneria-energy.com/vi/` |
| Tiếng Việt `/vi/` | `https://veneria-energy.com/vi/` | `https://veneria-energy.com/` | `https://veneria-energy.com/vi/` |

Hai trang khai báo hreflang EN–VI đối ứng và canonical trỏ về URL chuẩn tương ứng. Sitemap trang (`page-sitemap.xml`) có URL `/vi/` và không còn chứa `/vi/home/`. Rà soát liên kết trên hai trang chủ cũng không thấy liên kết nội bộ còn trỏ đến `/vi/home/`.

## Kết luận nghiệm thu GEO-03

**Hoàn thành 100% theo KPI đã nêu.** Title và Meta Description đã được thiết lập cho trang chủ EN/VI; trang chủ tiếng Việt dùng `/vi/`; URL cũ `/vi/home/` chuyển hướng 301 một bước; canonical và hreflang EN–VI chính xác; sitemap dùng URL ngắn gọn và không còn URL cũ.

## Liên kết kiểm chứng

- [Trang chủ tiếng Anh](https://veneria-energy.com/)
- [Trang chủ tiếng Việt](https://veneria-energy.com/vi/)
- [URL cũ tiếng Việt — chuyển hướng 301 đến `/vi/`](https://veneria-energy.com/vi/home/)
- [Sitemap index](https://veneria-energy.com/sitemap_index.xml)
- [Sitemap trang](https://veneria-energy.com/page-sitemap.xml)
