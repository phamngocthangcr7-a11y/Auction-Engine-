# AuctionEngine

**Sàn đấu giá trực tuyến** cho phép người bán mở phòng, người mua cạnh tranh theo bước giá và quản trị viên kiểm duyệt phiên. Sau khi chốt, hai bên có thể đối chiếu cùng một mã PIN trong kết quả đấu giá, lịch sử ví và kho vật phẩm.

[Trải nghiệm trên Railway](https://auctionenginewebsite.up.railway.app/) · [Quy trình đấu giá](#quy-trình-đấu-giá) · [Chạy trên máy](#chạy-trên-máy) · [Đóng góp](#đóng-góp)

> Đồ án môn Lập trình và thiết kế web. Ví, ký quỹ, tất toán và chứng thư sở hữu được mô phỏng trong ứng dụng. Các hướng dẫn chạy dưới đây áp dụng khi nhánh đã có đủ mã nguồn của bốn phần.

## Chức năng theo vai trò

Một thành viên có thể là người bán ở phiên này và người mua ở phiên khác. Máy chủ xác định quyền thao tác dựa trên tài khoản đăng nhập, chủ phòng và trạng thái phiên.

| Vai trò | Chức năng | Màn hình chính |
| --- | --- | --- |
| Khách | Khám phá vật phẩm, tìm theo từ khóa, lọc theo giá, danh mục và trạng thái, sắp xếp phiên, tra cứu bằng mã PIN | Trang chủ, Khám phá |
| Thành viên | Đăng ký, đăng nhập, đăng xuất, cập nhật hồ sơ và ảnh đại diện, lưu phiên theo dõi, đọc và quản lý thông báo | Hồ sơ, Danh sách theo dõi |
| Người bán | Đăng ảnh và thông số vật phẩm, bổ sung thông tin thẩm định, đặt giá khởi điểm, bước giá và thời lượng, chia sẻ PIN hoặc liên kết mời | Seller Studio |
| Chủ phòng | Theo dõi danh sách ký quỹ, bắt đầu phiên, xem lượt trả giá và chốt phiên | Phòng đấu giá |
| Người mua | Nạp ví mô phỏng, ký quỹ, trả giá, theo dõi người dẫn đầu và thời gian còn lại, xem kết quả | Ví, Phòng đấu giá |
| Chủ sở hữu | Tra cứu lịch sử mua bán, xem tài sản đã thắng, in chứng thư và tái niêm yết vật phẩm đủ điều kiện | Kho đồ, Lịch sử giao dịch |
| Quản trị viên | Duyệt hoặc từ chối kèm lý do, quản lý vật phẩm và danh mục, khóa hoặc mở khóa tài khoản, hủy phiên, tra cứu nhật ký | Quản trị |
| Quản trị viên | Theo dõi cảnh báo, giá trị giao dịch và xu hướng theo danh mục, lọc sổ cái và xuất CSV | Thống kê, Sổ cái |

## Quy trình đấu giá

```mermaid
flowchart LR
    A[Người bán tạo phiên] --> B[Chờ duyệt]
    B -->|Duyệt| C[Phòng chờ]
    B -->|Từ chối| D[Thông báo lý do]
    C -->|Chủ phòng bắt đầu| E[Đang đấu giá]
    E -->|Chốt hoặc hết giờ| F[Quyết toán]
    F --> G[Đã bán]
    F --> H[Không có lượt giá]
    F --> I[Thiếu tiền tất toán]
    C -->|Hủy| J[Hoàn cọc]
    E -->|Hủy| J
```

Phiên do quản trị viên tạo đi thẳng vào phòng chờ. Mỗi phòng có mã PIN sáu chữ số. Người mua có thể ký quỹ trong phòng chờ hoặc khi phiên đang diễn ra.

### Quy tắc trả giá

- **Ký quỹ.** Hệ thống chuyển 15% giá khởi điểm từ số dư khả dụng sang số dư ký quỹ. Chủ phòng không được tự trả giá cho vật phẩm của mình.
- **Bước giá.** Giá mới phải cao hơn giá hiện tại. Khi đã có người dẫn đầu, giá tiếp theo phải tăng ít nhất một bước. Hệ thống chặn mức giá trùng và lượt tự nâng giá của người đang dẫn đầu.
- **Sức mua.** Máy chủ tính cả tiền cọc của phiên hiện tại và phần tiền đã cam kết ở những phòng khác mà người mua đang dẫn đầu.
- **Gia hạn.** Nếu một lượt hợp lệ đến khi còn dưới 30 giây, hệ thống cộng 30 giây vào thời điểm kết thúc. Người khác có thêm thời gian phản hồi.

### Kết quả và dòng tiền

| Kết quả | Xử lý |
| --- | --- |
| Đã bán | Cấn trừ cọc của người thắng, thu phần còn thiếu, ghi có cho người bán theo giá chốt, hoàn cọc cho những người còn lại và cập nhật kho đồ. |
| Không có lượt trả giá | Hoàn cọc đang giữ. Người bán có thể đăng lại vật phẩm. |
| Phiên bị hủy | Ghi nhận lý do và hoàn các khoản cọc đang giữ. |
| Người dẫn đầu thiếu tiền khi chốt | Ghi nhận tất toán thất bại, giữ lại cọc của người vi phạm, hoàn cọc cho người khác và giữ quyền sở hữu ở người bán. |

Máy chủ kiểm tra kết quả đã lưu trước khi quyết toán để tránh thu tiền hoặc hoàn cọc hai lần.

## Kịch bản demo

Dùng các hồ sơ trình duyệt riêng cho người bán, quản trị viên và hai người mua. Chuẩn bị số dư mô phỏng ít nhất 2.000.000 ₫ cho mỗi người mua.

1. Người bán tạo một phiên có giá khởi điểm **1.000.000 ₫** và bước giá **100.000 ₫**. Quản trị viên duyệt phiên.
2. Hai người mua vào bằng cùng mã PIN. Mỗi người ký quỹ **150.000 ₫**. Chủ phòng bấm **Bắt đầu phiên đấu giá**.
3. A trả **1.100.000 ₫**. B trả **1.200.000 ₫** khi còn dưới 30 giây. Quan sát đồng hồ gia hạn và người dẫn đầu đổi sang B.
4. Chốt phiên ở **1.200.000 ₫**. B đã cọc 150.000 ₫ nên ví khả dụng bị trừ thêm **1.050.000 ₫**. A được hoàn **150.000 ₫**. Người bán nhận **1.200.000 ₫**.
5. Tra mã PIN trong sổ cái, kiểm tra kho đồ của B và tải lại trang để đối chiếu kết quả đã lưu.

## Kiến trúc và dữ liệu

| Thành phần | Công nghệ và trách nhiệm |
| --- | --- |
| Giao diện | HTML, CSS, JavaScript ES Modules và Vite. Các trang chia sẻ thành phần giao diện và logic hiển thị. |
| Đồng bộ | `src/js/services/server-client.js` gửi hành động qua HTTP và kiểm tra phiên bản dữ liệu. Phòng đang hiển thị cập nhật khoảng mỗi giây, các trang động khác khoảng mỗi 4 giây. |
| API | `server/auction-api.js` xác thực, kiểm tra quyền, xử lý phiên hết hạn khi API nhận yêu cầu và lưu thay đổi. Vite gắn API ở cả chế độ dev và preview. |
| Nghiệp vụ | `src/js/core/store.js` xử lý phòng, lượt giá, tiền cọc, tất toán và quyền sở hữu. `adminAnalytics.js` tổng hợp dữ liệu quản trị. |
| Lưu trữ | Node.js dùng `node:sqlite`. File mặc định là `.auction-data/auction.sqlite`. Máy chủ có thể tạo bản sao theo ngày khi khởi động với dữ liệu có sẵn. |

### Ba bảng SQLite

| Bảng | Nội dung |
| --- | --- |
| `auction_state` | Bản ghi `id = 1` chứa phiên bản và JSON gồm tài khoản, phòng, lượt giá, ký quỹ, giao dịch, danh mục, thông báo, danh sách theo dõi, kho đồ và nhật ký. |
| `sessions` | Liên kết mã phiên đăng nhập với mã người dùng. Trình duyệt giữ cookie `auction_session` có thuộc tính HttpOnly. |
| `media` | Lưu ảnh tải lên dạng BLOB, loại MIME và thời điểm tạo. Vật phẩm tham chiếu tới ảnh qua mã định danh. |

Mật khẩu được băm bằng scrypt với salt riêng. Để xem các phiên trong DB Browser for SQLite, mở file của môi trường cần kiểm tra, chọn **Execute SQL** và chạy truy vấn sau.

```sql
SELECT
  json_extract(r.value, '$.roomPin') AS ma_pin,
  json_extract(r.value, '$.title') AS vat_pham,
  json_extract(r.value, '$.currentPrice') AS gia_hien_tai,
  json_extract(r.value, '$.status') AS trang_thai
FROM auction_state AS s, json_each(s.data, '$.AE_ROOMS_V10_FINAL') AS r
WHERE s.id = 1;
```

## Chạy trên máy

Cài Git và **Node.js 24 trở lên**. Sau khi nhóm ghép đủ mã nguồn, mở Git Bash và chạy các lệnh sau.

```bash
git clone https://github.com/phamngocthangcr7-a11y/Auction-Engine-.git
cd Auction-Engine-
npm ci
npm run dev
```

Mở [localhost trên cổng 3000](http://localhost:3000). Đăng ký tài khoản thành viên trên giao diện. Khi dùng chung máy chủ, đặt biến môi trường `AUCTION_ADMIN_PASSWORD` trước lần khởi tạo cơ sở dữ liệu đầu tiên cho tài khoản `admin`.

### Kiểm thử và chạy bản build

```bash
npm test
npm run build
npm run preview
```

Sáu bộ kiểm thử trong `tests/` bao phủ đấu giá nhiều tài khoản, lưu hồ sơ, kiểm tra biểu mẫu đăng bán, thống kê quản trị, xác thực tài khoản và danh mục. Lệnh preview phục vụ cả giao diện đã build và API.

### Triển khai trên Railway

Dùng dịch vụ Node.js, chạy `npm ci && npm run build` khi build và `npm run preview -- --host 0.0.0.0 --port "$PORT"` khi khởi động. Gắn volume lưu trữ bền vững, ví dụ tại `/data`, rồi đặt `AUCTION_DATA_DIR=/data`. Dữ liệu trên Railway và dữ liệu chạy trên máy được lưu ở hai môi trường riêng.

## Đóng góp

Mỗi thành viên tạo nhánh từ `main` mới nhất. Gửi Pull Request kèm mô tả phần đã làm và cách kiểm tra. Khi ghép mã, đặt `src/`, `public/`, `server/` và `package.json` ngay ở thư mục gốc.

| Nhánh | Phần phụ trách |
| --- | --- |
| `tv1-giao-dien-kham-pha` | Trang chủ, tìm kiếm, bộ lọc và điều hướng |
| `tv2-tai-khoan-vi` | Tài khoản, ví, kho đồ, thông báo và tính toán thống kê |
| `tv3-dang-ban-phong-dau-gia` | Đăng bán, phòng đấu giá, danh mục, ảnh và dữ liệu mẫu |
| `tv4-quan-tri-api-sqlite` | Quản trị, API, lưu trữ, quy tắc đấu giá và cấu hình build |

Kiểm tra `git status --short` trước khi commit. Giữ dữ liệu SQLite, bản sao lưu, biến môi trường và thông tin đăng nhập ngoài Git. Khi tích hợp phần quản trị, giữ README của repo nhóm.

## Nhóm thực hiện

Phạm Ngọc Thắng, Phan Minh Tân, Nguyễn Minh Khôi và Trần Hoàng Bảo.

## Dự án khác của chủ tài khoản

[APP-TuVung](https://github.com/phamngocthangcr7-a11y/APP-TuVung) là ứng dụng học từ vựng với bộ thẻ, bài luyện nghe chép chính tả, câu hỏi trắc nghiệm và trò chơi ghép cặp.
