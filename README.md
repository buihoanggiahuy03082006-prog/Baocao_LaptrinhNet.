# 🏢 XÂY DỰNG PHẦN MỀM QUẢN LÝ CỬA HÀNG THIẾT BỊ CÔNG NGHỆ

---

## 📖 1. GIỚI THIỆU ĐỀ TÀI

* **Học phần:** Lập trình .NET
* **Đề tài:** Xây dựng phần mềm quản lý cửa hàng thiết bị công nghệ (điện thoại, laptop, máy tính bảng, phụ kiện) bằng C# WinForms kết nối SQL Server.

Phần mềm chạy trên máy tính tại cửa hàng, dùng cho chủ cửa hàng (Admin) và nhân viên bán hàng. Phần mềm hỗ trợ quản lý sản phẩm, nhập kho, khách hàng và bán hàng. Mỗi thiết bị bán ra được quản lý theo mã **Serial/IMEI** riêng để tra cứu bảo hành. Phần mềm cũng thống kê doanh thu và cảnh báo sản phẩm sắp hết hàng.

Hệ thống bao gồm các chức năng chính:

* **Đăng nhập & Phân quyền:** Đăng nhập bằng tài khoản và mật khẩu (mật khẩu được băm SHA-256). Có 2 vai trò: **Admin** dùng tất cả chức năng; **Nhân viên** chỉ dùng Bán hàng, Khách hàng và Tra cứu. Tài khoản do Admin cấp, không có chức năng tự đăng ký vì đây là phần mềm nội bộ.
* **Quản lý Loại hàng & Sản phẩm (CRUD):** Thêm, sửa, xóa, tìm kiếm loại hàng (Điện thoại, Laptop, Máy tính bảng, Phụ kiện...) và sản phẩm (mã, tên, loại hàng, giá nhập, giá bán, số lượng tồn, số tháng bảo hành). Danh sách hiển thị bằng DataGridView.
* **Quản lý Nhập kho:** Lập phiếu nhập: nhập tên nhà cung cấp, chọn sản phẩm, số lượng, giá nhập. Lưu phiếu và tự động cộng tồn kho trong cùng một **SQL Transaction**.
* **Quản lý Khách hàng (CRUD):** Thêm, sửa, xóa khách hàng, tìm kiếm theo số điện thoại.
* **Bán hàng & Lập hóa đơn:** Chọn khách hàng, chọn sản phẩm, nhập **Serial/IMEI** của từng thiết bị (mỗi dòng hóa đơn = 1 thiết bị). Phần mềm kiểm tra tồn kho và kiểm tra Serial chưa từng bán, tự tính thành tiền và tổng tiền. Khi lưu, hóa đơn, chi tiết và việc trừ tồn kho chạy trong một **SQL Transaction**. Không cho bán vượt số lượng tồn.
* **Tra cứu Lịch sử hóa đơn:** Tìm hóa đơn theo mã hoặc ngày lập; chọn hóa đơn để xem khách hàng, danh sách thiết bị (kèm Serial) và tổng tiền.
* **Tra cứu Bảo hành:** Tra theo Serial/IMEI hoặc số điện thoại khách hàng. Phần mềm tự tính **Ngày hết hạn = Ngày mua + Số tháng bảo hành** và hiển thị trạng thái *Còn bảo hành* (xanh) / *Hết hạn* (đỏ).
* **Thống kê Doanh thu & Tồn kho:** Chọn khoảng thời gian (`Từ ngày` – `Đến ngày`) để liệt kê hóa đơn và tính tổng doanh thu. Phần mềm cũng hiển thị danh sách sản phẩm có số lượng tồn dưới 5.
* **Báo cáo & Slide:** Tài liệu báo cáo (chức năng, giao diện, cơ sở dữ liệu, biểu đồ Use Case, ERD) và dàn ý thuyết trình nằm trong thư mục `docs/`.

---

## 👥 2. THÀNH VIÊN NHÓM THỰC HIỆN

<table>
  <thead>
    <tr>
      <th align="center">STT</th>
      <th align="center">Họ và Tên</th>
      <th align="center">Vai trò chính</th>
      <th align="center">Phân công nhiệm vụ cụ thể</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="center"><b>Bùi Hoàng Gia Huy</b></td>
      <td align="center">Nhóm trưởng</td>
      <td>
        <b>Hệ thống, Sản phẩm & Nhập kho:</b><br>
        • Đăng nhập & Phân quyền: Form đăng nhập, form chính, phân quyền Admin / Nhân viên (<code>FrmDangNhap</code>, <code>FrmMain</code>).<br>
        • Quản lý Loại hàng & Sản phẩm (CRUD): Thêm, sửa, xóa, tìm kiếm theo tên (<code>FrmLoaiHang</code>, <code>FrmSanPham</code>).<br>
        • Quản lý Nhập kho: Lập phiếu nhập, lưu phiếu và cập nhật tồn kho bằng Transaction (<code>FrmNhapKho</code>, <code>PhieuNhapDAL</code>).<br>
        • Thiết kế cơ sở dữ liệu SQL Server, lớp kết nối <code>DbHelper</code>; điều phối tiến độ và quản lý mã nguồn GitHub.
      </td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="center"><b>Đinh Xuân Trường</b></td>
      <td align="center">Thành viên</td>
      <td>
        <b>Khách hàng & Bán hàng:</b><br>
        • Quản lý Khách hàng (CRUD): Thêm, sửa, xóa, tìm kiếm theo số điện thoại (<code>FrmKhachHang</code>).<br>
        • Bán hàng & Lập hóa đơn: Chọn khách hàng, sản phẩm, nhập Serial/IMEI, kiểm tra tồn kho và Serial trùng, lưu hóa đơn bằng Transaction (<code>FrmBanHang</code>, <code>HoaDonDAL.LuuHoaDon</code>).<br>
        • Tra cứu Lịch sử hóa đơn: Tìm theo mã hoặc ngày lập, xem chi tiết hóa đơn (<code>FrmLichSuHoaDon</code>).
      </td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="center"><b>Nguyễn Quang Huy</b></td>
      <td align="center">Thành viên</td>
      <td>
        <b>Bảo hành, Thống kê & Báo cáo:</b><br>
        • Tra cứu Bảo hành: Tra theo Serial/IMEI hoặc SĐT, tính ngày hết hạn và trạng thái bảo hành (<code>FrmBaoHanh</code>).<br>
        • Thống kê Doanh thu & Tồn kho: Doanh thu theo khoảng thời gian, sản phẩm tồn dưới 5 (<code>FrmThongKe</code>).<br>
        • Báo cáo & Slide: Viết báo cáo Word, vẽ biểu đồ Use Case và ERD, chuẩn bị slide PowerPoint và kịch bản demo (<code>docs/</code>).
      </td>
    </tr>
  </tbody>
</table>

---

## 🛠️ 3. CÔNG NGHỆ SỬ DỤNG

| Thành phần | Công nghệ |
|---|---|
| Ngôn ngữ | C# |
| Giao diện | Windows Forms (.NET 8), DataGridView |
| Cơ sở dữ liệu | Microsoft SQL Server |
| Truy cập dữ liệu | ADO.NET (`SqlConnection`, `SqlCommand`, `SqlTransaction`), truy vấn có tham số |
| Công cụ | Visual Studio 2022/2026, SQL Server Management Studio |

**Cơ sở dữ liệu (8 bảng):** `TaiKhoan`, `LoaiHang`, `SanPham`, `KhachHang`, `PhieuNhap`, `ChiTietPhieuNhap`, `HoaDon`, `ChiTietHoaDon`. Mã Serial/IMEI lưu trong `ChiTietHoaDon` với ràng buộc `UNIQUE`, nên một thiết bị không thể bị bán hai lần.

---

## 🚀 4. CÀI ĐẶT VÀ CHẠY CHƯƠNG TRÌNH

1. **Tạo CSDL:** mở `Database/QuanLyCuaHang.sql` trong SSMS rồi bấm **Execute (F5)**. Script tạo database `QuanLyCuaHangCongNghe`, 8 bảng và dữ liệu mẫu.
2. **Sửa chuỗi kết nối** trong `QuanLyCuaHang/DAL/DbHelper.cs` cho đúng tên server SQL:
   ```csharp
   @"Data Source=.\SQLEXPRESS;Initial Catalog=QuanLyCuaHangCongNghe;Integrated Security=True;TrustServerCertificate=True"
   ```
3. Mở `QuanLyCuaHang.sln` bằng Visual Studio (cần workload **.NET desktop development** và **.NET 8.0 Runtime**), bấm **F5**.

**Tài khoản mẫu:**

| Tài khoản | Mật khẩu | Quyền |
|---|---|---|
| `admin` | `123` | Admin: tất cả chức năng |
| `nhanvien` | `123` | Nhân viên: Bán hàng, Khách hàng, Tra cứu |

Thêm tài khoản mới (do Admin thực hiện trong SSMS):
```sql
INSERT INTO TaiKhoan (TenDangNhap, MatKhau, HoTen, VaiTro)
VALUES ('nv2', CONVERT(VARCHAR(64), HASHBYTES('SHA2_256', '123'), 2), N'Nhân viên 2', N'NhanVien');
```

---

## 📁 5. CẤU TRÚC THƯ MỤC

```
QuanLyCuaHang/
├── QuanLyCuaHang.sln
├── Database/QuanLyCuaHang.sql     Tạo CSDL + dữ liệu mẫu
├── docs/
│   ├── BaoCao.md                  Nội dung báo cáo, Use Case, ERD
│   └── Slide.md                   Dàn ý slide + kịch bản demo
└── QuanLyCuaHang/
    ├── Program.cs                 Khởi động chương trình (mở FrmDangNhap)
    ├── DAL/                       Truy cập dữ liệu: DbHelper, TaiKhoanDAL, LoaiHangDAL,
    │                              SanPhamDAL, KhachHangDAL, PhieuNhapDAL, HoaDonDAL
    ├── Models/                    Session (người đăng nhập), ChiTietNhap, ChiTietBan
    ├── Utils/                     ThongBao, GridHelper, MaHoa (SHA-256)
    └── Forms/                     FrmDangNhap, FrmMain, FrmLoaiHang, FrmSanPham, FrmNhapKho,
                                   FrmKhachHang, FrmBanHang, FrmLichSuHoaDon, FrmBaoHanh, FrmThongKe
```

---

## 📌 6. QUY TẮC NGHIỆP VỤ CHÍNH

* Tồn kho chỉ thay đổi qua **Nhập kho (+)** và **Bán hàng (−)**; sản phẩm mới có tồn = 0.
* Khi nhập kho và khi bán hàng, mọi thao tác chạy trong **một SQL Transaction**. Lỗi ở bất kỳ bước nào sẽ Rollback toàn bộ.
* Không bán vượt tồn kho, không bán trùng Serial/IMEI đã bán.
* Không xóa loại hàng đang có sản phẩm, sản phẩm đã có giao dịch, khách hàng đã có hóa đơn.
