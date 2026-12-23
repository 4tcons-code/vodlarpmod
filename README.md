# vodlarpmod

Bản cập nhật cải thiện hình ảnh, bộ nhớ card và độ ổn định. **Thực hiện và đóng góp: 4TCons.**

- **Tải về:** vào mục [Releases](../../releases/latest), tải `vodlarpmod-win64.zip`
- **Cách cài:** xem [HUONG-DAN-CAI-DAT.md](HUONG-DAN-CAI-DAT.md)
- **Profile mới nhất:** [RTX5070-12GB-v8-PS5Pro.json](RTX5070-12GB-v8-PS5Pro.json) (đã có sẵn trong gói tải)

## Đã cải thiện những gì

### Phản chiếu
- Khi bật Ray Reconstruction, phản chiếu trên gương, kính và bề mặt bóng được dò ở đủ độ phân giải render, không còn dò một nửa rồi phóng to.
- Bỏ các bước lọc gây nhòe trên bề mặt nhẵn. Bề mặt nhám như đường, tường vẫn được lọc nên không bị lấm tấm kim tuyến.
- Ray Reconstruction nhận khoảng cách phản chiếu lấy từ chính ảnh trong gương.
- Sơn xe bán bóng bớt nhiễu hạt ở phần phản chiếu.
- Mặt nước ban đêm bớt lốm đốm ở bóng đèn xa.

### Bộ nhớ card (VRAM)
- Trên card 12 GB trở xuống, các ảnh trung gian dùng chung bộ nhớ với nhau. Đo trên RTX 5070 12 GB: phần này giảm từ 2697 MB còn 1034 MB.
- Texture ít bị giảm nét hơn khi bật Frame Generation.
- Bộ nhớ được chia thành khối nhỏ hơn trên card 12 GB trở xuống.

### DLSS 5 (Neural Rendering)
- Không còn bật tắt liên tục khi thiếu VRAM: chỉ bật lại khi đã đủ chỗ.
- Kiểu `natural` được cân lại màu theo ảnh chụp Florida thật: trời, biển, cát ban ngày và hoàng hôn.
- Bóng râm ban ngày sáng tự nhiên hơn, chi tiết nhỏ rõ hơn.
- Ban đêm giữ đúng độ tối gốc, chỗ không có đèn không bị nâng sáng.

### Cây cối
- Tán cây không còn dày, rồi thưa, rồi dày lại khi tiến đến gần.

Các số đo lấy trên một máy RTX 5070 12 GB, 1440p. Máy khác có thể cho kết quả khác.

## Giấy phép
Đây là bản đã chỉnh sửa (23/12/2026) của phần mềm mã mở theo giấy phép [GPL-3.0-or-later](LICENSE), không kèm bảo hành.
Mã nguồn đầy đủ của đúng bản này là file `vodlarpmod-source.zip` trong cùng bản phát hành, có ghi tên các tác giả gốc và nguồn của những phần được chuyển sang. Người chơi không cần tải file đó.
