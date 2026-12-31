# SensusProbe RH — sao lưu NOR + eMMC cho Volvo Sensus IHU 3.2

Bản sao nguyên trạng từ upstream của **pengee**, không phải phần mềm của
Volvo Sensus / Nam Nguyen:

- Store/package: <https://github.com/pengee/sensus-apps>
  (commit `f3a615ba3bcd036335812c72924d6f38cbda4418`, 30/12/2026)
- Mã nguồn: <https://github.com/pengee/SensusProbe>
- Giấy phép: MIT, Copyright (c) 2026 pengee — xem `LICENSE.txt`.

## File trong thư mục

| File | Định dạng upstream | ApplicationVersion | Kích thước | SHA-256 |
| --- | --- | ---: | ---: | --- |
| `0x00000082-RH.zip` | Package Homebrew/SPAppstore hiện hành | 2 | 95.254 byte | `8f9f809da19fd7a04780dc7c8b552385503c973a8c91e2d83fe7e191b18b8b1f` |
| `0x00000082-RH.vbf` | VBF letters **RH** trong mục versions của upstream | 1 | 226.057 byte | `3637cae6181c0140494b73f72e30d9c347423f4011143ce52b476b30d0e9e586` |

PackageID: `0x00000082`. Kiểm tra bằng `SHA256SUMS.txt` trước khi dùng.
Zip là gói store hiện hành; VBF giữ đúng định dạng file upstream công bố
cho đường cài USB/Gracenote/Homebrew Install from USB. Không đổi tên nội
dung, không sửa binary.

Thư mục `../sensusprobe-rd/` là **bản cũ RD**, chỉ giữ để đối chiếu/rollback
lịch sử. Bản hiện hành để chuẩn bị sao lưu là **RH** trong thư mục này.

## Phạm vi sao lưu đã chốt

Chỉ chọn:

- **NOR region**
- **eMMC user area**

Bỏ chọn:

- **SWDL tail**
- **Backup keys**
- **Forensics** / crash logs

Không bật Backup keys: dump khóa là dữ liệu cực nhạy cảm và không nằm trong
phạm vi sao lưu đã chốt.

## USB và khi capture

- USB tối thiểu 16 GB, còn trống khoảng 8 GB, **MBR + FAT32**, một phân vùng.
- Dọn file ẩn macOS (`._*`, `.Spotlight-V100`, `.fseventsd`, `.Trashes`).
- Nếu cài bằng VBF: đặt file VBF ở **thư mục gốc USB**, không nằm trong
  thư mục con; nếu hộp thoại Gracenote xuất hiện thì hủy rồi dùng
  **Homebrew → Repositories → Install from USB** theo quy trình đã chốt.
- Khi capture: xe đỗ, phanh tay, máy nổ hoặc sạc ắc quy ổn định, dành
  khoảng 80 phút; rút điện thoại và mọi USB khác.
- Phải bấm **START** chủ động. Không tắt nguồn, khóa xe, rút USB hay mở
  app khác trong lúc capture.

## Tiêu chí đạt

- Có `capture-<timestamp>/capture.txt` được công bố cuối.
- `nor-full.bin` đúng **12.582.912 byte**.
- Đủ `emmc-000.bin` đến `emmc-025.bin`, tổng **26 phần**.
- CRC/manifest đạt; chép toàn bộ capture sang máy tính và tạo bản sao thứ
  hai, không sửa dump gốc.

Dump là dữ liệu xe nhạy cảm: **không chia sẻ**, không đăng GitHub, không
gửi qua chat/email. **Restore/write-back từ capture chưa được chứng minh**
trên XC60 IHU 3.2 thật; sao lưu giữ trạng thái rollback/forensic nhưng
không bảo đảm khôi phục.
