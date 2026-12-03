# Học lập trình mạng với Go: tự viết app gửi file qua LAN

Khoá tự học dành cho người **đã biết lập trình backend Go** nhưng **chưa có kiến thức về mạng máy tính**. Mục tiêu cuối: tự viết được một phần mềm gửi file giữa 2 máy tính trong cùng mạng LAN, có tự tìm máy, kiểm tra toàn vẹn, gửi tiếp khi bị đứt, mã hoá và giao diện.

## Cách dùng

- Đọc bài theo thứ tự trong thư mục [`bai-giang/`](bai-giang/).
- Code mẫu viết thẳng trong bài. Muốn chạy thì copy ra: mỗi chương trình một thư mục, `go mod init <ten>`, dán vào `main.go`, rồi `go run .`
- Yêu cầu: Go 1.22 trở lên.
- Muốn học bài tiếp theo: mở Claude Code ở thư mục này và nói *"dạy tiếp bài sau"*. Hướng dẫn cho Claude nằm trong [`CLAUDE.md`](CLAUDE.md).

## Lộ trình và tiến độ

Trạng thái: ✅ đã có bài · ⬜ chưa viết

| # | Bài | Trạng thái |
|---|---|---|
| 01 | [Địa chỉ IP và mạng LAN](bai-giang/bai-01-dia-chi-ip-va-mang-lan.md) | ✅ |
| 02 | Port, TCP và UDP | ⬜ |
| 03 | Công cụ quan sát mạng: `nc`, Wireshark, firewall | ⬜ |
| 04 | Socket TCP trong Go: viết echo server và client | ⬜ |
| 05 | Gửi file v0.1 với `io.Copy` | ⬜ |
| 06 | TCP là một dòng byte: framing và length-prefix | ⬜ |
| 07 | Thiết kế protocol: header, handshake chấp nhận/từ chối | ⬜ |
| 08 | Toàn vẹn dữ liệu (SHA-256) và thanh tiến trình | ⬜ |
| 09 | Timeout, xử lý lỗi, mất kết nối | ⬜ |
| 10 | Gửi nhiều file và cả thư mục | ⬜ |
| 11 | UDP broadcast: tự tìm máy trong LAN | ⬜ |
| 12 | mDNS / Zeroconf | ⬜ |
| 13 | Gửi tiếp khi bị đứt (resume) | ⬜ |
| 14 | Bảo mật: TLS và mã ghép cặp | ⬜ |
| 15 | Hoàn thiện CLI | ⬜ |
| 16 | Giao diện đồ hoạ với Wails | ⬜ |
