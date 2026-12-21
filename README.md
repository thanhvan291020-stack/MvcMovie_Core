# Vân Cinema • Website kinh doanh phim

[Website trên Somee](http://www.vancinema88243020313.somee.com/) · [Mã nguồn ASP-CORE](./ASP-CORE/) · [Chạy trên máy cá nhân](#chay-local) · [Bài thực hành và đồ án khác](#do-an)

Vân Cinema là bài thực hành cá nhân môn **Phát triển ứng dụng thương mại điện tử**. Người dùng có thể tìm phim trong danh mục, xem nội dung và giá bán, thêm phim vào giỏ hàng rồi nhập thông tin để đặt hàng. Dự án sử dụng ASP.NET Core MVC cho phần xử lý và Razor Views cho giao diện.

| Thông tin | Nội dung |
|---|---|
| Sinh viên | Nguyễn Thị Thanh Vân |
| MSSV | 88243020313 |
| Giảng viên | Nguyễn Mạnh Tuấn |
| Bài thực hành | Xây dựng và triển khai website thương mại điện tử với ASP.NET Core MVC |
| Kho mã nguồn | [thanhvan291020-stack/MvcMovie_Core](https://github.com/thanhvan291020-stack/MvcMovie_Core) |

## 1. Trải nghiệm và chức năng

Trang chủ sử dụng nền xanh navy, logo cá mập robot và banner tự động chuyển phim. Trên màn hình máy tính, mỗi hàng hiển thị bốn phim. Bộ dữ liệu thực hành gồm **100 phim thuộc 8 thể loại**. Giá, ngày phát hành và điểm đánh giá trong bộ dữ liệu phục vụ mục đích minh họa.

| Chức năng | Thao tác và kết quả |
|---|---|
| Khám phá phim | Tìm theo tên, lọc theo thể loại hoặc quốc gia, mở trang chi tiết để xem poster, tóm tắt và giá bằng VNĐ. |
| Quản lý danh mục | Thêm, xem, sửa, xóa phim và thể loại. Khi tạo phim, người dùng có thể chọn ảnh từ máy tính. |
| Hình ảnh | Lưu đường dẫn poster trong trường `PicturePath` và hiển thị ảnh trên danh sách, trang chi tiết. |
| Giỏ hàng | Thêm hoặc bỏ phim, kiểm tra số lượng, đơn giá, thành tiền từng dòng và tổng đơn hàng. |
| Đặt hàng | Nhập họ tên, email, địa chỉ và số điện thoại. Biểu mẫu hỗ trợ chuyển đầu số Việt Nam `+84` về `0`. |
| Xác nhận | Khi cấu hình Gmail hợp lệ và gửi thư thành công, ứng dụng hiển thị trang hoàn tất đơn hàng. |
| Tài khoản | Đăng ký, đăng nhập và đăng xuất bằng ASP.NET Core Identity. |

**Phạm vi Checkout** gồm ghi nhận thông tin đặt hàng và gửi thư xác nhận. Dự án chưa tích hợp cổng thanh toán trực tuyến.

## 2. Môi trường và công nghệ

- **Phát triển** trên Windows 11 với Visual Studio Code, PowerShell, Git và tiện ích SQL Server (mssql).
- **Ứng dụng** sử dụng C#, .NET 10, ASP.NET Core MVC, Razor, Bootstrap, CSS và JavaScript.
- **Dữ liệu** sử dụng SQL Server, Entity Framework Core 10 và migrations. Session hỗ trợ quản lý giỏ hàng.
- **Triển khai** trên Somee với IIS. Gmail SMTP dùng để gửi thư xác nhận.

## 3. Cấu trúc mã nguồn

| Đường dẫn | Vai trò |
|---|---|
| [ASP-CORE/](./ASP-CORE/) | Thư mục nộp mã nguồn theo yêu cầu học phần. |
| [88243020313_NguyenThiThanhVan/](./ASP-CORE/88243020313_NguyenThiThanhVan/) | Dự án chính, gồm tệp `.csproj` và `Program.cs`. |
| [Models/](./ASP-CORE/88243020313_NguyenThiThanhVan/Models/) | Các lớp phim, thể loại, hóa đơn, chi tiết hóa đơn và thông tin giao hàng. |
| [Controllers/](./ASP-CORE/88243020313_NguyenThiThanhVan/Controllers/) | Xử lý yêu cầu quản lý danh mục, xem phim, giỏ hàng và Checkout. |
| [Views/](./ASP-CORE/88243020313_NguyenThiThanhVan/Views/) | Giao diện Razor và bố cục dùng chung. |
| [Data/](./ASP-CORE/88243020313_NguyenThiThanhVan/Data/) và [Migrations/](./ASP-CORE/88243020313_NguyenThiThanhVan/Migrations/) | Cấu hình kết nối và lịch sử thay đổi cấu trúc cơ sở dữ liệu. |
| [wwwroot/](./ASP-CORE/88243020313_NguyenThiThanhVan/wwwroot/) | Poster, logo, hình nền, CSS, JavaScript và thư viện giao diện. |
| [SQL/](./ASP-CORE/SQL/) | Các kịch bản nhập danh mục phim và tạo bảng thống kê lượt xem. |

### Quan hệ dữ liệu

- Một `Genre` có nhiều `Movie`. Phim liên kết với thể loại qua `GenreID`.
- Một `HoaDon` có nhiều `ChiTietHoaDon`. Mỗi dòng chi tiết gắn với một phim và số lượng tương ứng.
- `ShippingDetail` nhận thông tin từ biểu mẫu Checkout. Số điện thoại dùng kiểu chuỗi để giữ chữ số 0 ở đầu.
- `VanFilmViews` lưu lượt xem theo mã phim để phục vụ bảng xếp hạng.

<a id="chay-local"></a>
## 4. Chạy trên máy cá nhân

### Bước 1. Chuẩn bị môi trường

Cài .NET SDK 10, Git và SQL Server. Ví dụ dưới đây dùng SQL Server Express LocalDB trên Windows. Mở PowerShell và chạy các lệnh sau.

```powershell
git clone https://github.com/thanhvan291020-stack/MvcMovie_Core.git
Set-Location .\MvcMovie_Core\ASP-CORE\88243020313_NguyenThiThanhVan
dotnet --version
dotnet restore
dotnet ef --version
```

Nếu máy chưa có lệnh `dotnet ef`, cài công cụ bằng `dotnet tool install --global dotnet-ef --version "10.*"`. Nếu đã dùng phiên bản chính khác, chọn phiên bản 10 phù hợp với dự án.

### Bước 2. Khởi tạo cơ sở dữ liệu riêng

Chạy trong thư mục chứa tệp `.csproj`. Lệnh bên dưới đặt chuỗi kết nối **cho phiên PowerShell hiện tại**. Nếu dùng SQL Server khác, thay tên máy chủ và chọn cơ sở dữ liệu thử nghiệm riêng trước khi cập nhật.

```powershell
$env:ASPNETCORE_ENVIRONMENT = "Development"
$env:ConnectionStrings__DefaultConnection = 'Server=(localdb)\MSSQLLocalDB;Database=PTUDW_88243020313;Trusted_Connection=True;'
dotnet build
dotnet ef database update
dotnet ef migrations list
```

### Bước 3. Cấu hình gửi thư khi cần thử Checkout

Có thể xem danh mục và giỏ hàng trước khi cấu hình Gmail. Để thử gửi thư, chạy `dotnet user-secrets init` nếu tệp dự án chưa có `UserSecretsId`. Sau đó đặt hai khóa bên dưới bằng thông tin của tài khoản thử nghiệm riêng.

```powershell
dotnet user-secrets set "Gmail:Email" "YOUR_EMAIL"
dotnet user-secrets set "Gmail:AppPassword" "YOUR_APP_PASSWORD"
```

Dùng mật khẩu ứng dụng Google. Không đưa giá trị thật vào kho mã nguồn, ảnh báo cáo hoặc lịch sử lệnh dùng chung. User Secrets dùng cho môi trường phát triển. Máy chủ cần cấu hình riêng.

### Bước 4. Khởi động ứng dụng và nhập dữ liệu

```powershell
dotnet run --launch-profile https
```

Mở [trang chủ](https://localhost:7226/) hoặc dùng địa chỉ hiện trong Terminal. Nếu dùng cơ sở dữ liệu mới, thực hiện theo thứ tự sau.

1. Mở [quản lý thể loại](https://localhost:7226/Genres) và tạo mỗi tên đúng một lần gồm Viễn Tưởng, Hoạt Hình, Tình Cảm, Kinh Dị, Cổ Trang, Hành Động, Phiêu Lưu và Hài Hước.
2. Trong VS Code, dùng tiện ích SQL Server kết nối đúng cơ sở dữ liệu LocalDB `PTUDW_88243020313` vừa tạo. Chạy [Nhap_100_phim.sql](./ASP-CORE/SQL/Nhap_100_phim.sql) để thêm các phim còn thiếu.
3. Chạy [01_LuotXem.sql](./ASP-CORE/SQL/01_LuotXem.sql) để tạo bảng thống kê. Tải lại [danh sách phim](https://localhost:7226/Movies) và kiểm tra poster trong `wwwroot/images/van100`.
4. Để tự thêm sản phẩm, mở [trang thêm phim](https://localhost:7226/Movies/Create), nhập thông tin, chọn ảnh và lưu. Mở lại trang chi tiết để kiểm tra ảnh và giá.

### Bước 5. Kiểm tra luồng đặt hàng

Chọn một phim, thêm hai lần vào giỏ và đối chiếu tổng tiền với đơn giá nhân hai. Mở Checkout, thử điền số điện thoại bắt đầu bằng `+84` rồi kiểm tra số hiển thị. Dùng địa chỉ email thử nghiệm của mình để xác nhận đơn và kiểm tra thư đến.

## 5. Triển khai lên Somee

Từ thư mục chứa tệp `.csproj`, chạy lệnh sau để xuất bản Release với cấu hình riêng của dự án cho Somee.

```powershell
dotnet publish -c Release -p:Somee=true -o ..\..\..\publish_v3
```

Bản xuất thử trên máy cá nhân có dung lượng **57,97 MB** sau khi bật cấu hình `Somee`. Nén nội dung thư mục xuất bản để `web.config` nằm ngay ở cấp đầu của tệp ZIP. Triển khai vào thư mục website trên IIS và cấu hình kết nối SQL Server cho máy chủ.

Cấu hình Gmail của bản triển khai được giữ riêng trong thư mục `Protected` của hosting. Không đưa tệp `gmail.json`, mật khẩu, tệp sao lưu dữ liệu hoặc thư mục Publish lên GitHub.

**Địa chỉ triển khai trong báo cáo** · [Vân Cinema trên Somee](http://www.vancinema88243020313.somee.com/)

## 6. Hướng phát triển

- Phân quyền quản trị cho thao tác thêm, sửa và xóa phim.
- Bổ sung lịch sử đơn hàng và theo dõi trạng thái xử lý cho từng tài khoản.
- Bổ sung kiểm thử tự động cho cách tính tiền, chuẩn hóa số điện thoại và xử lý lỗi gửi thư.

<a id="do-an"></a>
## 7. Bài thực hành và đồ án khác

| Dự án | Nội dung |
|---|---|
| [Portfolio cá nhân](https://github.com/thanhvan291020-stack/thanhvan291020-portfolio) | Tổng hợp bài thực hành và sản phẩm cá nhân. |
| [Baitapgame](https://github.com/thanhvan291020-stack/Baitapgame) · [JavaScript Labs](https://github.com/thanhvan291020-stack/Baitapgame/tree/main/JavaScript-Labs) | Bài luyện tập và thực hành JavaScript. |
| [Adv_FE](https://github.com/thanhvan291020-stack/Adv_FE) · [Bai-Ad-Fe_2](https://github.com/thanhvan291020-stack/Bai-Ad-Fe_2) | Các bài thực hành giao diện nâng cao. |
| [Node.js và Express](https://github.com/thanhvan291020-stack/NoteJS) | Thực hành xây dựng và chạy máy chủ web. |
| [Hành Trình AFK](https://github.com/thanhvan291020-stack/afk-ecommerce-ui-improvement) | Cải tiến giao diện danh sách và thẻ sản phẩm thương mại điện tử. |
| [Trà Hỷ Phúc](https://github.com/thanhvan291020-stack/ecommerce-tra-hy-phuc-project) | Đồ án nhóm thiết kế và phát triển website thương mại điện tử cho thương hiệu trà. |
