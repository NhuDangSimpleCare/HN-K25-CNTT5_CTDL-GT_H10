# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:*Nguyễn Như Hải Đăng*
- **Lớp:*CNTT 5*
- **Link repository:*https://github.com/NhuDangSimpleCare/HN-K25-CNTT5_CTDL-GT_H10.git*
- **Hệ điều hành (Windows/macOS):*Windows 11*
- **Phiên bản Python (gõ `python --version`):*Python 3.14.6*

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may | O(n) | Trong trường hợp xấu nhất (không tìm thấy hoặc máy nằm ở cuối danh sách), vòng lặp for duyệt qua toàn bộ n phần tử của ds_may với mỗi lần so sánh tốn O(1). |
| loc_trung | O(n^2) | Vòng lặp for duyệt qua n phần tử và trong trường hợp xấu nhất (tất cả mã bảo hành đều khác nhau), thao tác kiểm tra not in ket_qua trên list phải duyệt tuyến tính qua các phần tử đã thêm vào ket_qua. |
| goi_het | O(n^2) | Vòng lặp while chạy n lần và mỗi lần gọi ds_cho.pop(0) trên list mất O(n) để dịch chuyển các phần tử còn lại sang trái. |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] huy_bao_hanh
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
"ABBA"
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Trường hợp cơ sở chỉ kiểm tra len(ma) == 1 mà thiếu trường hợp chuỗi rỗng (len(ma) == 0). Với chuỗi đối xứng có độ dài chẵn (như "ABBA"), sau các lần cắt ma[1:-1] sẽ thu được chuỗi rỗng "", khiến lệnh truy cập ma[0] gây ra lỗi IndexError.
