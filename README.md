# Bai 2 - Dinh tuyen request den API Gateway

Tap tin `nginx.conf` cau hinh Nginx chay tren port 80:

- `/api/...` duoc proxy den `http://localhost:8080`.
- Cac duong dan khac duoc proxy den `http://localhost:3000`.
- Nginx truyen day du Host, IP client va giao thuc request:
  - `Host`: ten mien ban dau.
  - `X-Real-IP`: dia chi IP cua client trong ket noi truc tiep voi Nginx.
  - `X-Forwarded-For`: danh sach/chaining IP da forward request.
  - `X-Forwarded-Proto`: giao thuc ban dau (`http` hoac `https`).

## Ly do can truyen `X-Forwarded-For`

Backend chi thay dia chi cua peer ket noi truc tiep, o day la Nginx
(`127.0.0.1` neu Nginx va Backend cung chay tren mot may). Neu khong truyen
`X-Forwarded-For`, Backend khong biet dia chi IP nguon thuc cua client.

`$proxy_add_x_forwarded_for` giu gia tri `X-Forwarded-For` hien co va bo sung
`$remote_addr`, vi du: `client-ip, nginx-ip` hoac chuoi proxy da co.
