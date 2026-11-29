# 23130094_BuiAnhHau_TestScripts

Sinh viên: Bùi Anh Hậu – MSSV 23130094 – Nhóm 03
Website kiểm thử: Dolibarr ERP & CRM demo 24.0.2 – https://demo.dolibarr.org
Công cụ: Katalon Recorder 7.1.0 (Chrome) – script định dạng `.krecorder`
Video chạy automation: https://youtu.be/0bOExaghH50?si=CTkMZG-dOprDrVpq

## 1. Chức năng phụ trách và script

| Chức năng | Script | Số test case (không tính Setup) | Kết quả |
|---|---|---|---|
| Contracts | `CONTRACT.krecorder` | 26 | 26 Pass / 0 Fail |
| Purchase Orders | `PURCHASE_ORDER.krecorder` | 28 | 28 Pass / 0 Fail |
| Supplier Invoices | `SUPPLIER_INVOICE.krecorder` | 28 | 28 Pass / 0 Fail |
| **Tổng** | | **82** | **82 Pass (100%)** |

Mỗi file có một test `*_Setup_01` (mở phiên demo) rồi các test độc lập, mỗi test tự xóa dữ liệu nháp đã tạo.
Quy ước đặt tên test: `<MODULE>_<Nhóm>_<NN>` (Setup, Create, List, Search, View, Edit, Lines, Delete), ID khớp cột ID trong file `Group03_23130094_BuiAnhHau.xlsx` và sheet tương ứng trong `Group03_Dolibarr.xlsx`.

## 2. Automation Test Plan

- **Test case được tự động hóa:** toàn bộ 82/82 test case (Create, List, Search, View, Edit, Lines, Delete). Các case GUI/layout được kiểm bằng assert trên nhãn, trường và nút.
- **Công cụ:** Katalon Recorder (extension Chrome), locator CSS/XPath, `waitForElementPresent` để chờ trang tải.
- **Tổ chức script:** mỗi chức năng một test suite trong một file `.krecorder`; thứ tự Setup → Create → List/Search → View → Edit → Lines → Delete.
- **Test data:** xem mục 3; dữ liệu duy nhất theo từng lần chạy (Ref. vendor = `SI_` + timestamp) để không trùng.
- **Cách chạy/kiểm tra kết quả:** Play Test Suite, xem trạng thái Pass/Fail của từng test trong Katalon Recorder và đối chiếu Log.
- **Thu thập bằng chứng:** Log HTML lưu vào `Test Report - Group03/TestLog_*.html`; ảnh màn hình kết quả lưu vào `Envidence - Group03/23130094_*_Execution.png` và `*_Result.png`; video chạy script ở link YouTube phía trên.

## 3. Test data sử dụng

| Dữ liệu | Giá trị |
|---|---|
| Third party (Contracts) | `Testldr1` (có sẵn trên demo) |
| Vendor (Purchase Orders, Supplier Invoices) | Vendor có sẵn trên demo (chọn vendor đầu tiên) |
| Note (internal) hợp lệ | `Internal note 01` |
| Note đặc biệt (EP) | `Note @#$%&*()` |
| Note dài (BVA) | 1000 ký tự `A` |
| Ngày quá khứ | `01/01/2026` |
| Ref. customer / Ref. vendor | `RC_NOEDIT_01`, `RV_NOEDIT_01`, `SI_<timestamp>` |
| Dòng hóa đơn/đơn hàng | Line 1: 100 x 2 = 200; Line 2: 50 x 1; giảm giá 10% |

## 4. Cách chạy

1. Cài extension Katalon Recorder trên Chrome.
2. *Open Test Suite* và mở một file `.krecorder` trong thư mục này (chạy từng chức năng), hoặc mở cả 3 file để chạy toàn bộ phần của Hậu.
3. Chọn suite và bấm *Play Test Suite*.
4. Giao diện demo phải để tiếng Việt mặc định vì một số assert dựa vào chữ tiếng Việt.

## 5. Lưu ý
- Demo là dữ liệu dùng chung nên số lượng bản ghi có thể thay đổi giữa các lần chạy.
- Supplier Invoices phải điền *Ngày hóa đơn*; script tự điền ngày hôm nay.
- Contracts dùng bên thứ ba `Testldr1`; nếu demo bị reset thì cần tạo lại.
