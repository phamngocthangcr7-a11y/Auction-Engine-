<div align="center">

# AuctionEngine

**Sàn đấu giá trực tuyến dành cho người yêu thích đồ sưu tầm**

[Trải nghiệm website](https://auctionenginewebsite.up.railway.app/) · [Khám phá vật phẩm](https://auctionenginewebsite.up.railway.app/auctions.html) · [Hướng dẫn tham gia](https://auctionenginewebsite.up.railway.app/guide-about.html)

</div>

## Giới thiệu

Một chiếc đồng hồ sưu tầm có thể đáng giá bao nhiêu? Với AuctionEngine, người bán đưa ra mức giá khởi điểm. Những người cùng quan tâm đến chiếc đồng hồ sẽ quyết định giá bán cuối cùng qua từng lượt trả giá trong một khoảng thời gian xác định.

AuctionEngine mô phỏng một sàn đấu giá, từ lúc vật phẩm xuất hiện trên trang khám phá đến khi được ghi vào bộ sưu tập của người thắng. Người tham gia có thể xem ảnh và thông số của đồng hồ, xe, thiết bị công nghệ hay tác phẩm nghệ thuật trước khi quyết định tham gia. Mỗi vật phẩm có một phòng riêng để mọi người cùng theo dõi giá, thời gian còn lại và diễn biến của phiên.

### Vì sao nhóm xây dựng AuctionEngine?

Khi nhiều người cùng trả giá, một lượt đặt sát giờ có thể thay đổi cả kết quả lẫn số tiền mỗi bên nhận được. Người mua cần biết mức giá của mình đã được chấp nhận chưa và khi nào tiền cọc được hoàn lại. Người bán cần biết ai thắng và khoản thanh toán đã được ghi nhận hay chưa.

Nhóm xây dựng AuctionEngine trong môn **Lập trình và thiết kế web** để giải quyết những tình huống đó. Máy chủ kiểm tra từng lượt giá, ghi lại kết quả và cập nhật ví của các bên. Sau phiên, người tham gia có thể dùng cùng một mã PIN để đối chiếu lịch sử trả giá với giao dịch trong ví. Tiền trong ví và chứng thư sở hữu đều phục vụ mục đích mô phỏng của đồ án.

### Một phiên đấu giá diễn ra thế nào?

1. **Đưa vật phẩm lên sàn.** Người bán đăng ảnh chiếc đồng hồ, mô tả tình trạng, chọn giá khởi điểm và thời lượng. Sau khi quản trị viên duyệt, người bán có thể chia sẻ mã PIN của phòng.
2. **Tham gia phòng.** Người mua xem thông tin và ký quỹ. Khi chủ phòng bắt đầu, mỗi lượt giá hợp lệ sẽ cập nhật mức giá hiện tại và người dẫn đầu.
3. **Theo dõi những giây cuối.** Nếu một người trả giá hợp lệ khi còn 10 giây, thời gian còn lại tăng lên khoảng 40 giây. Những người khác có thêm cơ hội phản hồi.
4. **Nhận kết quả.** Khi giao dịch thành công, người thắng thấy chiếc đồng hồ trong kho đồ, người bán nhận tiền vào ví và những người còn lại được hoàn cọc.

## Nội dung

[Chức năng](#chức-năng-theo-vai-trò) · [Quy tắc đấu giá](#quy-trình-đấu-giá) · [Phiên mẫu](#kịch-bản-demo) · [Kiến trúc](#kiến-trúc-hệ-thống) · [SQLite](#mô-hình-dữ-liệu-sqlite) · [Cài đặt](#chạy-trên-máy) · [Đóng góp](#đóng-góp)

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
flowchart TD
    A[Người bán tạo phiên] --> B[Chờ duyệt]
    B -->|Duyệt| C[Phòng chờ]
    B -->|Từ chối| D[Thông báo lý do]
    C -->|Chủ phòng bắt đầu| E[Đang đấu giá]
    E -->|Chốt hoặc hết giờ| F[Quyết toán]
    F --> G[Đã bán]
    F --> H[Không có lượt trả giá]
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
| Đã bán | Khấu trừ tiền cọc của người thắng, thu phần còn thiếu, ghi có cho người bán theo giá chốt, hoàn cọc cho những người còn lại và cập nhật kho đồ. |
| Không có lượt trả giá | Hoàn cọc đang giữ. Người bán có thể đăng lại vật phẩm. |
| Phiên bị hủy | Ghi nhận lý do và hoàn các khoản cọc đang giữ. |
| Người dẫn đầu thiếu tiền khi chốt | Ghi nhận tất toán thất bại, giữ lại cọc của người vi phạm, hoàn cọc cho người khác và giữ quyền sở hữu ở người bán. |

Máy chủ kiểm tra kết quả đã lưu trước khi quyết toán để tránh thu tiền hoặc hoàn cọc hai lần.

## Kịch bản demo

Để thử phiên bán đồng hồ ở trên, mở bốn hồ sơ trình duyệt riêng cho người bán, quản trị viên và hai người mua. Mỗi người mua bắt đầu với **2.000.000 ₫** trong ví.

Người bán đặt giá khởi điểm **1.000.000 ₫** và bước giá **100.000 ₫**. Sau khi quản trị viên duyệt, A và B vào cùng phòng, mỗi người ký quỹ **150.000 ₫**. Chủ phòng bắt đầu phiên. A trả **1.100.000 ₫**, rồi B trả **1.200.000 ₫** trong 30 giây cuối. Theo dõi đồng hồ gia hạn và chờ phiên kết thúc ở mức giá của B.

| Người tham gia | Khi chốt phiên | Kết quả cần đối chiếu |
| --- | --- | --- |
| A | Nhận lại 150.000 ₫ tiền cọc | Ví khả dụng trở về **2.000.000 ₫** |
| B | Dùng 150.000 ₫ đã cọc và trả thêm 1.050.000 ₫ | Ví còn **800.000 ₫** và kho đồ có chiếc đồng hồ |
| Người bán | Nhận toàn bộ giá chốt | Số dư tăng **1.200.000 ₫** |

Tiền cọc tính theo **giá khởi điểm**. Vì vậy, phần B trả thêm bằng giá chốt trừ số tiền đã cọc. Để kiểm tra, mở sổ cái quản trị, tìm mã PIN của phiên và đối chiếu với lịch sử ví của từng tài khoản.

## Kiến trúc hệ thống

Khi người mua bấm **Xác nhận đặt giá**, trình duyệt gửi yêu cầu tới máy chủ. Máy chủ kiểm tra trạng thái phòng, khoản ký quỹ, mức giá và số dư trước khi lưu lượt giá. Các trình duyệt khác nhận kết quả ở lần đồng bộ tiếp theo.

```mermaid
flowchart LR
    A["Trình duyệt"] <-->|"HTTP /api/auction"| B["API Node.js"]
    B <-->|"Kiểm tra và xử lý"| C["Quy tắc đấu giá"]
    B <-->|"Đọc và ghi"| D[("SQLite")]
```

| Thành phần | Công nghệ và trách nhiệm |
| --- | --- |
| Giao diện | HTML, CSS, JavaScript ES Modules và Vite. Các trang chia sẻ thành phần giao diện và logic hiển thị. |
| Đồng bộ | `src/js/services/server-client.js` gửi hành động qua HTTP và kiểm tra phiên bản dữ liệu. Phòng đang hiển thị cập nhật khoảng mỗi giây, các trang động khác khoảng mỗi 4 giây. |
| API | `server/auction-api.js` xác thực, kiểm tra quyền, xử lý phiên hết hạn khi API nhận yêu cầu và lưu thay đổi. Vite gắn API ở cả chế độ dev và preview. |
| Nghiệp vụ | `src/js/core/store.js` xử lý phòng, lượt giá, tiền cọc, tất toán và quyền sở hữu. `adminAnalytics.js` tổng hợp dữ liệu quản trị. |
| Lưu trữ | Node.js dùng `node:sqlite`. File mặc định là `.auction-data/auction.sqlite`. Máy chủ có thể tạo bản sao theo ngày khi khởi động với dữ liệu có sẵn. |

## Mô hình dữ liệu SQLite

Ba bảng vật lý dưới đây lưu trạng thái sàn, phiên đăng nhập và ảnh. Khi mở **Browse Data** trong DB Browser for SQLite, chọn `auction_state` để xem dữ liệu nghiệp vụ.

| Bảng | Nội dung |
| --- | --- |
| `auction_state` | Bản ghi `id = 1` chứa phiên bản và JSON gồm tài khoản, phòng, lượt giá, ký quỹ, giao dịch, danh mục, thông báo, danh sách theo dõi, kho đồ và nhật ký. |
| `sessions` | Liên kết mã phiên đăng nhập với mã người dùng. Trình duyệt giữ cookie `auction_session` có thuộc tính HttpOnly. |
| `media` | Lưu ảnh tải lên dạng BLOB, loại MIME và thời điểm tạo. Vật phẩm tham chiếu tới ảnh qua mã định danh. |

### Từ tài khoản đến vật phẩm đã bán

Bên trong `auction_state.data`, mỗi nhóm dữ liệu có một khóa JSON. Trường `uid` xác định thành viên, `roomId` liên kết các bản ghi của cùng một phiên, còn `roomPin` là mã người dùng nhìn thấy trên giao diện.

| Nhóm dữ liệu | Khóa JSON | Thông tin có thể đối chiếu |
| --- | --- | --- |
| Tài khoản | `AE_USERS_V10_FINAL` | Vai trò, ví khả dụng và tiền đang ký quỹ |
| Phòng và vật phẩm | `AE_ROOMS_V10_FINAL` | Chủ phòng, mã PIN, giá hiện tại, người thắng và kết quả |
| Lượt trả giá | `AE_BIDS_V10_FINAL` | Mã phòng, người đặt, số tiền và thời điểm |
| Ký quỹ | `AE_DEPOSITS_V10_FINAL` | Tiền cọc và trạng thái xử lý của từng người |
| Giao dịch ví | `AE_TRANSACTIONS_V10_FINAL_<uid>` | Biến động số dư của một tài khoản |
| Kho đồ | `AE_VAULT_V10_FINAL_<uid>` | Vật phẩm, phiên gốc và thời điểm thắng |

Mật khẩu được băm bằng scrypt với salt riêng. Bảng `sessions` dùng để xác định tài khoản đang đăng nhập.

<details>
<summary><strong>Xem danh sách phiên bằng SQL trong DB Browser</strong></summary>

Mở file SQLite của môi trường cần kiểm tra, chọn **Execute SQL** và chạy truy vấn dưới đây. Kết quả hiển thị mỗi phiên trên một dòng.

```sql
SELECT
  json_extract(r.value, '$.roomPin') AS ma_pin,
  json_extract(r.value, '$.title') AS vat_pham,
  json_extract(r.value, '$.currentPrice') AS gia_hien_tai,
  json_extract(r.value, '$.status') AS trang_thai
FROM auction_state AS s, json_each(s.data, '$.AE_ROOMS_V10_FINAL') AS r
WHERE s.id = 1;
```

</details>

## Chạy trên máy

Cần Git và **Node.js 24 trở lên**. Các bước dưới đây áp dụng khi nhánh đã có đủ bốn phần mã nguồn, với `package.json`, `src/`, `public/` và `server/` ở thư mục gốc.

### Cài đặt và khởi động

Nếu dùng chung máy chủ, đặt biến môi trường `AUCTION_ADMIN_PASSWORD` cho tài khoản `admin` trước lần đầu chạy `npm run dev`.

```bash
git clone https://github.com/phamngocthangcr7-a11y/Auction-Engine-.git
cd Auction-Engine-
npm ci
npm run dev
```

Mở [localhost trên cổng 3000](http://localhost:3000) và đăng ký tài khoản thành viên.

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
