# TT16 · WebGIS chuẩn hóa CSDL quy hoạch đô thị & nông thôn

Repo này là **reference implementation** để minh họa cách hợp CSDL GIS quy hoạch lên hệ thống theo cấu trúc Phụ lục I/II của bộ tài liệu TT16, đồng thời tái sử dụng lõi hiển thị bản đồ của [`Vietflexmap/mapVN2`](https://github.com/Vietflexmap/mapVN2).

> WebGIS trong repo là **minh họa kỹ thuật**, không phải dữ liệu quy hoạch pháp lý và không thay thế hồ sơ được cơ quan có thẩm quyền xác nhận.

## Demo

Sau khi bật GitHub Pages cho nhánh `main` / thư mục root:

`https://vietflexmap.github.io/TT16/`

## 1. Mục tiêu

TT16 không nên được hiểu chỉ là một bộ ký hiệu bản đồ. Với góc nhìn dữ liệu, nó tạo ra một **data contract** để đưa hồ sơ từ CAD/GIS vào CSDL có thể kiểm tra, truy vấn, chia sẻ và publish lên WebGIS.

Pipeline minh họa:

```text
DWG / DXF / DGN / SHP / GPKG / GeoTIFF / Excel
                    │
                    ▼
           Chuẩn hóa layer + geometry
                    │
                    ▼
        Chọn CRS VN-2000 theo địa phương
                    │
                    ▼
     HienTrang / QuyHoach / NenDiaHinh / MocGioi
                    │
                    ▼
       Topology + attributes + mã hồ sơ
                    │
                    ▼
      GDB / GPKG / PostGIS / QGIS / ArcGIS
                    │
                    ▼
        WMS / WFS / Vector tile / WebGIS
```

## 2. Tái sử dụng `mapVN2`

Phần WebGIS giữ lại kiến trúc hiển thị đã kiểm chứng từ `mapVN2`:

- Leaflet 1.9.4;
- WMS `https://cache.bando.com.vn/service`;
- lớp `vietnam_2026` cho nền bản đồ;
- lớp `vietnam_label_2026` cho nhãn;
- request WMS theo viewport để giảm tình trạng lệch/rớt nhãn;
- nền ESRI Terrain làm lớp tham chiếu.

Khác với `mapVN2`, repo này tập trung vào **TT16 schema**, CRS VN-2000 và các popup giải thích đối tượng dữ liệu.

## 3. 05 mẫu CRS hiển thị trực tiếp

Trang chính có 4 mẫu địa phương và 1 mẫu VN-2000 múi 6°:

| Mẫu | Kinh tuyến trục | EPSG | HienTrang | QuyHoach | NenDiaHinh | MocGioi |
|---|---:|---:|---:|---:|---:|---:|
| Hà Nội | 105°00' | 5897 | 67 FC | 79 FC | 4 FC | 3 FC |
| Quảng Ninh | 107°45' | 5899 | 67 FC | 79 FC | 4 FC | 3 FC |
| Gia Lai | 108°15' | 9217 | 67 FC | 79 FC | 4 FC | 3 FC |
| Vĩnh Long | 105°30' | 9209 | 67 FC | 79 FC | 4 FC | 3 FC |
| VN-2000 múi 6° | 105°00' | 3405 | 67 FC | 79 FC | 4 FC | 3 FC |

Ngoài 5 mẫu hiển thị nhanh, nút **34 địa phương** mở catalog đầy đủ các template và EPSG tương ứng.

## 4. Cấu trúc CSDL đích

Theo Phụ lục II, hồ sơ điện tử được tổ chức theo ba nhóm lớn:

```text
CSDL_<TEN_DO_AN>/
├── HoSoBASIC/
│   ├── BanVe/
│   └── VanBan/
├── HoSoScan/
│   ├── BanVe/
│   ├── VanBan/
│   └── <MaHoSo>.xlsx
└── HoSoGIS/
    ├── HienTrang.*
    ├── QuyHoach.*
    ├── NenDiaHinh.*
    ├── MocGioi.*
    └── <TenDoAn>.qgz / aprx / ...
```

Các định dạng đóng gói GIS có thể là `*.gdb`, `*.gpkg` hoặc định dạng địa lý phù hợp.

## 5. Quy tắc geometry

Phụ lục I yêu cầu tư duy quản lý theo đối tượng:

- **đường/tuyến** → polyline liên tục;
- **miền/vùng** → polygon khép kín;
- **điểm** → point/block theo phần mềm biên tập;
- màu sắc, kiểu nét, kiểu hiển thị phải gắn với phân lớp chứa đối tượng.

Trong schema GIS, hậu tố được dùng như data contract:

- `_P` → Point;
- `_L` → Line;
- `_A` → Area/Polygon.

WebGIS minh họa trực tiếp 4 lớp:

- `ChucNangSuDungDat_A`;
- `MangLuoiGiaoThongDuongBo_L`;
- `TenDonViHanhChinh_P`;
- `MocGioiQuyHoach_P`.

Click từng đối tượng để xem popup giải thích lớp đích, geometry, CRS và nguyên tắc hợp CSDL.

## 6. Thuộc tính tối thiểu

Các lớp dữ liệu địa lý cần giữ tối thiểu các trường nhận dạng/miêu tả sau:

```text
maThongTinQH
maHoSoQH
maDoiTuong
tenDoiTuong
phanLoai
ghiChu
```

Mẫu mã hồ sơ:

```text
<Mã ĐVHC><Loại QH><x><xx><xxxx>
```

Mã đối tượng được quản lý theo logic:

```text
<maHoSoQH>-<Tên lớp>-<ObjectID>
```

Ngoài trường tối thiểu, mỗi feature class cần có các trường nghiệp vụ phù hợp với loại đối tượng.

## 7. Validator nên kiểm tra gì?

Frontend hiện chỉ chạy **validator demo**. Một validator production nên đọc trực tiếp GDB/GPKG/DWG và kiểm tra:

1. CRS có đúng template địa phương không;
2. có gán nhầm CRS thay vì reprojection thực sự không;
3. Feature Dataset / Feature Class có đúng tên không;
4. `_P/_L/_A` có khớp geometry không;
5. polygon có khép kín / self-intersection không;
6. line có bị đứt đoạn bất hợp lý không;
7. geometry rỗng hoặc nằm ngoài ranh giới không;
8. thiếu field bắt buộc hoặc sai datatype/độ dài không;
9. `maHoSoQH` / `maDoiTuong` có đúng pattern và duy nhất không;
10. overlap/gap/topology có phù hợp nghiệp vụ không.

## 8. Lưu ý về số lượng Feature Class

Không nên validator chỉ kiểm tra một con số tổng cố định. Bộ template thực tế có biến thể giữa địa phương; vì vậy nên kiểm theo:

- danh sách Feature Class thực tế của template đích;
- tên lớp;
- geometry;
- schema field;
- CRS;
- topology và thuộc tính.

## 9. Hướng phát triển tiếp

- upload GDB/GPKG/DWG để validator kiểm tra thật;
- AI-assisted mapping từ layer CAD lộn xộn sang TT16 Feature Class;
- backend PostGIS và API metadata;
- versioning đồ án / điều chỉnh quy hoạch;
- WFS/vector tile cho dữ liệu quy hoạch thật;
- dashboard lỗi topology và compliance score;
- BIM/IFC + 3D Tiles để tiến tới Urban Digital Twin.

## Nguồn kỹ thuật

- `Vietflexmap/mapVN2` — lõi WebGIS nền và nhãn WMS;
- bộ template GDB TT16 VN-2000 theo địa phương;
- Phụ lục I — hệ thống ký hiệu và nguyên tắc geometry;
- Phụ lục II — cấu trúc CSDL, nhóm dữ liệu, feature class và trường thuộc tính.
