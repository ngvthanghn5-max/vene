# GEO-04 — Mở quyền truy cập cho AI Crawlers

**Ngày kiểm tra:** 02/12/2026 (GMT+7)  
**Kết quả nghiệm thu:** **Hoàn thành 100% theo KPI truy cập đã nêu.**  
**Thay đổi trên website:** Không cần sửa robots.txt hoặc nới lỏng WAF; các cấu hình hiện có đã cho phép những bot được yêu cầu.

## 1. robots.txt

Đã kiểm tra trực tiếp [robots.txt](https://veneria-energy.com/robots.txt), phản hồi HTTP 200. Nội dung hiện tại:

```txt
User-agent: *
Disallow: /wp-admin/
Allow: /wp-admin/admin-ajax.php

Sitemap: https://veneria-energy.com/wp-sitemap.xml
```

Quy tắc `User-agent: *` áp dụng cho các bot chưa có nhóm quy tắc riêng. Không có lệnh chặn nội dung công khai hoặc chặn riêng OAI-SearchBot, GPTBot, PerplexityBot hay ClaudeBot. Chỉ khu vực quản trị WordPress bị loại trừ; sitemap được khai báo.

Google-Extended là một token điều khiển trong robots.txt, không có User-Agent HTTP riêng; Google cho biết các lượt thu thập dùng User-Agent Google hiện có và token này áp dụng lựa chọn sử dụng nội dung. Vì vậy, quy tắc `User-agent: *` không disallow Google-Extended nghĩa là token này không bị chặn. [Tài liệu Google về crawler và Google-Extended](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers)

## 2. Kiểm tra truy cập bằng User-Agent

Đã gửi yêu cầu HTTP HEAD đến trang chủ với từng chuỗi User-Agent sau. Tất cả phản hồi **HTTP 200** từ máy chủ LiteSpeed:

| User-Agent kiểm tra | HTTP | Kết quả |
|---|---:|---|
| `OAI-SearchBot` | 200 | Truy cập được |
| `GPTBot` | 200 | Truy cập được |
| `PerplexityBot` | 200 | Truy cập được |
| `ClaudeBot` | 200 | Truy cập được |
| `Google-Extended` | Không áp dụng | Không có User-Agent HTTP riêng. Quy tắc robots.txt hiện tại không disallow token này. Một yêu cầu thử mang chuỗi đó vẫn nhận 200, nhưng không đại diện cho một crawler Google-Extended độc lập. |

Đây là phép thử phản hồi máy chủ với User-Agent tương ứng; phép thử không xác thực IP hoặc danh tính thật của crawler.

## 3. WordPress và WAF của hosting

### Wordfence

- Plugin Wordfence đang hoạt động; bảng Firewall hiển thị **Wordfence Firewall Activated**.
- Danh sách chặn hiện tại không có mục chặn thủ công đang hoạt động.
- Rate Limiting đang bật; ngưỡng lượt xem trang crawler hiển thị **Unlimited**.
- Giao diện còn thông báo cài đặt Wordfence chưa hoàn tất và đang dùng Community rules. Đây là ghi chú về trạng thái quản trị/cập nhật của Wordfence; không thấy cấu hình nào chặn các User-Agent AI đã thử.

### DirectAdmin / BizMaC Web Application Firewall

- Kiểm tra trong DirectAdmin, mục **Web Application Firewall** của `veneria-energy.com`: trạng thái **Enabled**, **0 exclusions**.
- Đã rà soát audit log và tìm theo tên OAI-SearchBot, GPTBot, PerplexityBot, ClaudeBot và Google-Extended; không thấy bản ghi chặn nào khớp các bot này.
- Log có một số yêu cầu `HeadlessChrome` bị chặn bởi quy tắc nhận diện trình duyệt tự động (Rule ID `77350396`). Đây là dấu hiệu riêng về headless browser; không phải bằng chứng các User-Agent AI trong phạm vi GEO-04 bị chặn. Không tạo ngoại lệ rộng cho quy tắc này để tránh cho phép mọi headless browser qua WAF.

### Cloudflare

DNS đang dùng `ns1.bizmac.net`, `ns2.bizmac.net`, `ns3.bizmac.net`; phản hồi HTTP có `Server: LiteSpeed` và không có các header `cf-ray`/`cf-cache-status`. Không thấy dấu hiệu lưu lượng website đang đi qua Cloudflare proxy/WAF; WAF liên quan đã xác nhận là WAF của BizMaC/hosting.

## 4. Kết luận nghiệm thu GEO-04

**Hoàn thành 100% theo KPI:** robots.txt cho phép crawler công khai; năm phép thử User-Agent nhận HTTP 200; Wordfence không có mục chặn thủ công đang hoạt động và đặt giới hạn lượt xem crawler ở mức Unlimited; WAF của hosting đang bật và không có bản ghi log khớp các bot được yêu cầu. Không cần thêm allowlist hay tắt WAF.

Lưu ý: phép thử User-Agent xác nhận máy chủ không từ chối các chuỗi nhận diện này từ điểm thử hiện tại, không chứng minh các crawler thật đã crawl hoặc lập chỉ mục trang. Việc Google-Extended được xử lý theo token robots.txt, không phải một crawler HTTP độc lập.

## Liên kết kiểm chứng

- [robots.txt công khai](https://veneria-energy.com/robots.txt)
- [Trang chủ — phản hồi HTTP 200](https://veneria-energy.com/)
- [Tài liệu Google về User-Agent và Google-Extended](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers)
- [Google về cách robots.txt điều khiển crawl](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec)
- [Wordfence Firewall trong WordPress](https://veneria-energy.com/wp-admin/admin.php?page=WordfenceWAF)
- DirectAdmin: **Web Application Firewall → Audit log** cho `veneria-energy.com` (yêu cầu đăng nhập tài khoản hosting).
