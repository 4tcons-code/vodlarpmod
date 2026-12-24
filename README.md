# vodlarpmod

Bản cập nhật cải thiện hình ảnh, bộ nhớ card và độ ổn định. **Thực hiện và đóng góp: 4TCons.**

- **Bản mới nhất:** v1.1.0 (25/12/2026)
- **Tải về:** vào mục [Releases](../../releases/latest), tải `vodlarpmod-win64.zip`
- **Cách cài:** xem [HUONG-DAN-CAI-DAT.md](HUONG-DAN-CAI-DAT.md)
- **Profile mới nhất:** [RTX5070-12GB-v1.1.0-PS5Pro.json](RTX5070-12GB-v1.1.0-PS5Pro.json) (đã có sẵn trong gói tải)

# v1.1.0 có gì mới

## Đã sửa so với v1.0.0

### Hình ảnh
1. **Đèn trong nhà lem ra ngoài.** Ban đêm, nhà sáng đèn hắt ra ngoài thành mảng ô vuông, nhấp nháy và đổi theo góc nhìn. Nay ánh sáng trong nhà ở lại trong nhà.
2. **Rìa mảnh chớp sáng liên tục** (mép mái, ống nước, lá cây). Nay đứng yên; đo ở một căn nhà ban đêm, mức chớp ở mép mái giảm từ 44-51 xuống 4 (tường phẳng là 3).
3. **Sương sau mưa thành hạt pixel** khi xoay camera ngược nắng, và lốm đốm sau kính, khói, tia nước. Nay sương mịn.
4. **Cao ốc ban đêm sáng gần hết phòng, nhìn gần và nhìn xa ra hai kiểu khác nhau.** Nay cùng một căn phòng ở mọi khoảng cách, và phòng sáng thưa dần về khuya. Vì vậy cảnh đêm tối hơn v1.0.0 một chút.
5. **Đèn cửa sổ ở xa bị ẩn nhầm.** Đã sửa.
6. **Bóng đèn trên mặt nước ban đêm lốm đốm, lúc có lúc không.** Nay êm hơn, rõ nhất khi camera đứng yên.
7. **Mặt nước nhìn xa phẳng lì.** Nay thấy gợn sóng; đo không nặng thêm cho card.
8. **Chữ trên biển báo ven đường bị viền sáng, nhìn xa thành khối trắng.** Đã sửa trong shader, chưa kiểm bằng mắt trong game.
9. **Gợn nước và bọt ở mặt nước nhỏ lúc mất lúc nhân đôi.** Đã sửa trong mã, chưa kiểm bằng mắt trong game.

### Bộ nhớ card và độ ổn định
10. **Tràn VRAM trên card 12 GB**, nặng nhất khi đi bộ mở điện thoại. Đã trả lại card khoảng 265 MB bản sao bóng đổ không dùng tới, và bớt 148 MB ở vùng nhớ dùng chung. Hình không đổi.
11. **Game tự thoát lúc vừa vào thế giới** khi ổ đĩa đang bận và mô hình DLSS 5 nạp quá lâu. Nay game chờ được tới 3 phút.

| VRAM đỉnh, cùng cài đặt | v1.0.0 | v1.1.0 |
|---|---|---|
| Đứng ở nhà Jason | 10402 MB | 10173 MB |
| Đi bộ, mở điện thoại ở nhà Jason | 10537 MB | 10297 MB |

### Từ nền mới 0.9.2 (không phải phần 4TCons làm)
- Nhịp khung hình đều hơn khi khóa FPS.
- Hỗ trợ tay cầm DualSense đầy đủ hơn, đổi nút được.
- Launcher có tiếng Việt.

### Profile mới
`RTX5070-12GB-v1.1.0-PS5Pro.json`: DLSS Quality thay cho Balanced, độ nét 0.4, bóng cỏ và ánh sáng sương ở mức cao, tắt VRS. Nét hơn nhưng **nặng hơn** profile cũ; nếu không giữ được 60 FPS thì đổi lại Balanced.

## Còn tồn tại
- Ngay lúc vừa tải xong cảnh, texture xa có thể giảm nét nhẹ khoảng 5-15 giây.
- VRAM vẫn tăng dần khi chơi lâu (khoảng 400 MB trong 30 phút ở bản thử gần nhất).
- Khe cửa và viền cửa sổ sáng đèn còn lay động nhẹ.
- Phiên chơi thật dài nhất với đúng bản này mới 10 phút, không lỗi. Chưa thử: bão, lái nhanh đường dài, máy khác RTX 5070.

# Đã có từ v1.0.0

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
Đây là bản đã chỉnh sửa (25/12/2026) của phần mềm mã mở theo giấy phép [GPL-3.0-or-later](LICENSE), không kèm bảo hành.
Mã nguồn đầy đủ của đúng bản này là file `vodlarpmod-source.zip` trong cùng bản phát hành, có ghi tên các tác giả gốc và nguồn của những phần được chuyển sang. Người chơi không cần tải file đó.
