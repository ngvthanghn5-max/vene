# GEO-02 — Chuẩn hóa URL dịch vụ và kiểm tra Redirect 301

**Ngày kiểm tra:** 01/12/2026 (GMT+7)

## Kết quả kiểm tra

| URL cũ | Phản hồi | URL đích | Kết quả cuối |
|---|---:|---|---:|
| `https://veneria-energy.com/solar-inspection-2/` | 301 | `https://veneria-energy.com/solar-inspection/` | 200 |
| `https://veneria-energy.com/vi/solar-inspection/` | 301 | `https://veneria-energy.com/vi/nang-luong-mat-troi/` | 200 |

Mỗi URL cũ chuyển hướng đúng một bước, không tạo chuỗi redirect. Hai URL đích mở được.

## Sitemap và liên kết nội bộ

- Sitemap hiện có URL mới tiếng Anh `/solar-inspection/` và tiếng Việt `/vi/nang-luong-mat-troi/`.
- Không còn URL cũ `/solar-inspection-2/` hoặc `/vi/solar-inspection/` trong sitemap.
- Đã rà soát nội dung 38 URL đang được liệt kê trong sitemap; không tìm thấy liên kết nội bộ còn trỏ đến hai URL cũ.
- Kiểm tra bao gồm các liên kết công khai trong nội dung trang, menu, nút bấm và footer được render trên các URL đó.

## Kết luận nghiệm thu GEO-02

**Hoàn thành 100% theo KPI đã nêu:** URL dịch vụ dùng slug sạch; các URL cũ EN/VI chuyển hướng 301 một bước đến URL mới tương ứng; URL đích trả 200; sitemap dùng URL mới và không phát hiện liên kết nội bộ còn trỏ đến URL cũ.

## Liên kết kiểm chứng

- [URL tiếng Anh mới](https://veneria-energy.com/solar-inspection/)
- [URL tiếng Việt mới](https://veneria-energy.com/vi/nang-luong-mat-troi/)
- [URL tiếng Anh cũ — chuyển hướng sang URL mới](https://veneria-energy.com/solar-inspection-2/)
- [URL tiếng Việt cũ — chuyển hướng sang URL mới](https://veneria-energy.com/vi/solar-inspection/)
- [Sitemap index](https://veneria-energy.com/sitemap_index.xml)
