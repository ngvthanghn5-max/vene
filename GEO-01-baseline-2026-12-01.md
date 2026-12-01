# GEO-01 — Baseline kiểm tra kỹ thuật

**Ngày kiểm tra:** 01/12/2026 (GMT+7)

## Sao lưu

- Duplicator Pro đang lưu gói `20261013_veneriaenergycom`, loại Manual ZIP, dung lượng 1,08 GB (tạo 13/10/2026).
- Người dùng xác nhận đã có bản backup và không cần tạo thêm. Vì vậy không phát sinh thêm gói mới.
- Ghi chú: đây là gói backup có sẵn, không phải bản tạo mới trong đợt audit này; chưa chạy thử khôi phục.

## Kiểm kê URL EN/VI

- Sitemap Rank Math: 38 URL (19 bài viết, 17 trang, 2 danh mục).
- Kết quả kiểm tra trực tiếp: 38/38 URL kết thúc ở HTTP 200; không phát hiện 404 hoặc lỗi truy cập.
- Có 1 URL chuyển hướng: `/vi/` → `/vi/home/` bằng 301 (1 bước). Không phát hiện chuỗi redirect nhiều bước.
- Bảng chi tiết từng URL, mã phản hồi, số bước và chuỗi URL: [CSV audit](GEO-01-url-audit-2026-12-01.csv).

## PageSpeed Insights — mốc đối chiếu

Báo cáo chạy ngày 01/12/2026, desktop và mobile:

| Thiết bị | Performance | Accessibility | Best Practices | SEO | Agentic Browsing |
|---|---:|---:|---:|---:|---:|
| Desktop | 92 | 92 | 96 | 100 | 2/4 |
| Mobile | 62 | 91 | 96 | 100 | 2/3 |

- Desktop: FCP 0,6 giây; LCP 0,6 giây; TBT 0 ms; CLS 0,001; Speed Index 3,2 giây.
- Mobile: FCP 2,6 giây; LCP 8,9 giây; TBT 0 ms; CLS 0; Speed Index 12,8 giây.
- [Mở báo cáo PageSpeed desktop](https://pagespeed.web.dev/analysis/https-veneria-energy-com/itc6zz9m8hjnfdq5jzfa2g?form_factor=desktop)

## Kết luận nghiệm thu GEO-01

Đã hoàn thành kiểm kê URL EN/VI, kiểm tra phản hồi và redirect, đồng thời ghi nhận PageSpeed baseline. Backup hiện có được xác nhận trong Duplicator Pro; chưa tạo backup mới theo yêu cầu của người dùng. Điểm cần lưu ý khi dùng KPI: cần thử khôi phục riêng nếu yêu cầu nghiệm thu bao gồm xác thực khả năng restore.
