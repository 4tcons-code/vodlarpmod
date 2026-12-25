# vodlarpmod

Bản cập nhật cải thiện hình ảnh, bộ nhớ card và độ ổn định. **Thực hiện và đóng góp: 4TCons.**

- **Bản mới nhất:** v1.2.0 (25/12/2026)
- **Tải về:** vào mục [Releases](../../releases/latest), tải `vodlarpmod-win64.zip`
- **Cách cài:** xem [HUONG-DAN-CAI-DAT.md](HUONG-DAN-CAI-DAT.md)
- **Hai profile mới nhất** (đã có sẵn trong gói tải): [PS5 Pro](RTX5070-12GB-v1.2.0-PS5Pro.json) và [Series X, nhẹ hơn](RTX5070-12GB-v1.2.0-SeriesX.json)

# v1.2.0 có gì mới

## Đã sửa so với v1.1.0

### Bớt khựng
1. **Khựng lúc vừa vào thế giới hoặc dịch chuyển.** Việc một luồng làm một mình nay chia cho các luồng đang chờ: 55-80 ms còn khoảng 17-24 ms.
2. **Khựng khoảng 0,3 giây khi bật lại DLSS 5 trong F10.** Mô hình nay được giữ sẵn 60 giây nếu còn VRAM.
3. **Tạo texture mới không còn bắt các luồng khác đứng chờ.**

### Bộ nhớ card 12 GB
4. **Texture xa bị giảm nét oan** khi bộ nhớ game đã giữ sẵn vẫn còn trống. Đo ở nhà Jason, đi bộ và mở điện thoại: từ 1-2 lần giảm nét mỗi lượt xuống 0 (4 lượt).
5. **Ảnh dựng hình chỉ lấy VRAM khi game dùng tới lần đầu:** khối này giảm từ 889 MB còn 753 MB.

Ở chỗ nặng, tổng VRAM gần như không đổi so với v1.1.0: phần lấy lại được dùng để giữ thêm texture.

### Launcher
6. **Launcher không còn chiếm VRAM.** Trước đây giữ khoảng 120 MB trên card đang vẽ cửa sổ của nó, kể cả lúc chơi; nay là 0.
7. **Gọn hơn:** bỏ nút kiểm tra cập nhật ở góc dưới trái và ba nút liên kết ở góc trên phải.

## Hai profile mới (RTX 5070 12 GB, 1440p)
Cả hai: DLSS Quality, Ray Reconstruction, DLSS 5, khóa 30 FPS và Frame Generation 2x, tính toán song song của game được bật.

- `RTX5070-12GB-v1.2.0-PS5Pro.json`: mức PS5 Pro, tầm nhìn xa 125%.
- `RTX5070-12GB-v1.2.0-SeriesX.json`: nhẹ hơn. Mức Series X, giữ phản chiếu ultra và texture đầy đủ, tầm nhìn xa 100%.

| Khung hình gốc, trước Frame Generation | PS5 Pro | Series X |
|---|---|---|
| Ngã tư đông xe, VRAM | 9,8 GB | 9,2 GB |
| Ngã tư đông xe, khung hình | 28,8-29,6 | 29,7-29,9 |
| Nhà Jason, đỉnh VRAM (1 lượt mỗi bên) | 10,73 GB | 10,55 GB |
| Nhà Jason, khung hình (1 lượt mỗi bên) | 28,2 | 28,9 |

Nhập xong đừng bấm nút Series X hay PS5 Pro trong launcher: nút đó ghi đè cài đặt trong profile.

## Còn tồn tại
- Ở chỗ nặng nhất, cả hai profile vẫn có lúc dưới 30 khung hình gốc.
- Còn khựng lẻ tẻ khi driver tạo shader lần đầu.
- Khe cửa và viền cửa sổ sáng đèn còn lay động nhẹ.
- Phiên chơi thật với bản này còn ngắn: 9 phút với profile PS5 Pro (trung bình 28,8 khung hình gốc) và 5 phút với profile Series X (29,9; đỉnh VRAM 9,7 GB). Chưa thử: bão, bay, lái nhanh đường dài, máy khác RTX 5070.

# Đã sửa ở v1.1.0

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
