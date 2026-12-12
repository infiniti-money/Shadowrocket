# Shadowrocket Safe Kit 🇻🇳

Bộ quy tắc lọc tên miền quảng cáo và trình theo dõi dành cho cấu hình Shadowrocket trên iOS. Đây là kho **module bổ sung**, không phải ứng dụng Shadowrocket, nhà cung cấp proxy hay bộ cài iOS. Module tối giản chỉ thêm `RULE-SET`; không cần giải mã HTTPS, không cài chứng chỉ và không chạy script từ xa.

## Mục lục

- [Chọn module](#chọn-module)
- [Cài đặt trên iOS](#cài-đặt-trên-ios)
- [Xử lý sự cố và quay lui](#xử-lý-sự-cố-và-quay-lui)
- [Kiến trúc và cấu trúc kho](#kiến-trúc-và-cấu-trúc-kho)
- [Kiểm thử và bảo mật](#kiểm-thử-và-bảo-mật)
- [Ảnh và ghi nhận](#ảnh-và-ghi-nhận)

## Chọn module

Bắt đầu bằng **AdBlock Lite**. Chỉ thêm quy tắc khi có mục tiêu cụ thể và tránh bật chồng nhiều bộ lọc quảng cáo.

| Tệp | Chức năng |
| --- | --- |
| [AdBlock Lite](modules/AdBlock-Lite.sgmodule) | Bộ lọc quảng cáo gọn, dùng làm bước đầu |
| [AdBlock Lite .module](modules/AdBlock-Lite.module) | Tệp quy tắc tương đương, đuôi tệp khác |
| [Infiniti All-in-One](modules/Infiniti-All-In-One.sgmodule) | Quy tắc quảng cáo và trình theo dõi ở mức tên miền |
| [Privacy Only](modules/optional/Privacy-Only.sgmodule) | Bộ lọc trình theo dõi tùy chọn |
| [Vietnam Threat Protection](modules/optional/Vietnam-Threat-Protection.sgmodule) | Quy tắc tên miền có hại từ nguồn hostsVN |

Các module bật riêng, bản lưu nghiên cứu và cấu hình có script, rewrite hoặc giải mã HTTPS **không thuộc hướng dẫn cài đặt thông thường**. Không cài hoặc bật các thành phần này để sửa lỗi kết nối hay truy cập tính năng trả phí.

## Cài đặt trên iOS

1. Sao lưu cấu hình hiện tại và giữ nguyên proxy đang dùng.
2. Mở [tệp AdBlock Lite](modules/AdBlock-Lite.sgmodule), chọn **Raw**, rồi sao chép URL tệp. Nhập URL vào mục **Modules** nếu phiên bản Shadowrocket đang dùng hỗ trợ định dạng.
3. Chỉ bật một bản AdBlock Lite. Không bật giải mã HTTPS/MITM cho module lọc tên miền.
4. Thử lại một trang và một ứng dụng quen thuộc. Module có tác dụng ở lớp tên miền, nên không chặn được mọi loại quảng cáo.

Nếu ứng dụng không nhận đuôi `.sgmodule`, thử [bản .module](modules/AdBlock-Lite.module) hoặc dùng [dòng quy tắc độc lập](rules/AdvertisingLite-rule.txt) trong phần `[Rule]` của cấu hình hiện tại, trước `FINAL`. Không thay toàn bộ cấu hình bằng tệp module.

## Xử lý sự cố và quay lui

- **Mạng chập chờn hoặc ứng dụng không tải:** tắt module vừa bật, thử lại và so sánh. Nếu vẫn lỗi, phục hồi bản sao cấu hình.
- **Quảng cáo vẫn hiện:** kiểm tra quy tắc tải được và module đang bật. Quảng cáo phân phối từ cùng miền nội dung có thể không lọc ở lớp này.
- **Báo lỗi:** ghi phiên bản ứng dụng, iOS, tên module và bước gây lỗi. Che địa chỉ proxy, định danh thiết bị, token và thông tin tài khoản trước khi gửi log.

## Kiến trúc và cấu trúc kho

```text
Module đang bật → [Rule] → Danh sách tên miền upstream → Quy tắc chặn
```

| Đường dẫn | Nội dung |
| --- | --- |
| [`modules/`](modules) | Các bộ quy tắc chính và tùy chọn |
| [`rules/`](rules) | Dòng cấu hình độc lập và chỉ mục upstream |
| [`scripts/`](scripts) | Kiểm tra nội dung tĩnh, nguồn và cấu trúc quy tắc |
| [`docs/`](docs) | Tài liệu vận hành, xử lý sự cố và ghi chú phiên bản |
| [`research/`](research) | Hồ sơ tham khảo; không phải danh sách đã nghiệm thu cài đặt |

## Kiểm thử và bảo mật

Tại thư mục gốc, dùng Python 3 để chạy kiểm tĩnh, không cần kết nối tới thiết bị iOS:

```sh
python3 scripts/validate.py
python3 scripts/check_upstreams.py --offline
```

[Workflow kiểm tra](.github/workflows/validate.yml) chạy trên push, pull request và theo lịch; kiểm tra cấu trúc kho và khả năng truy cập nguồn upstream. Các kiểm tra tĩnh không chứng nhận khả năng tương thích trên iPhone thật, cũng không xác nhận tác dụng của mọi danh sách. Upstream có thể đổi nội dung hoặc ngừng hoạt động; luôn xem lại thay đổi trước khi bật một nguồn mới.

Không ghi tệp cấu hình đang sử dụng, mật khẩu, URL proxy có token hoặc nhật ký cá nhân vào kho.

## Ảnh và ghi nhận

**Ảnh:** chưa có ảnh iPhone QA được xác minh trong kho. Khi bổ sung, chỉ chụp tên module, trạng thái bật/tắt và kết quả kiểm tra đã che toàn bộ cấu hình riêng.

Nguồn danh sách: [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) và [bigdargon/hostsVN](https://github.com/bigdargon/hostsVN). README trước đây cũng ghi nhận Johnshall, ithtelab, Gaucuto, duyvinh09 và app2smile như nguồn tham khảo lịch sử. [Giấy phép MIT](LICENSE) áp dụng cho nội dung do dự án tạo; danh sách upstream theo điều khoản của từng tác giả.
