# vodlarpmod

Bản cập nhật cải thiện hình ảnh, bộ nhớ card và độ ổn định. **Thực hiện và đóng góp: 4TCons.**

- **Bản mới nhất:** v1.2.0 (25/12/2026)
- **Tải về:** vào mục [Releases](../../releases/latest), tải `vodlarpmod-win64.zip`
- **Cách cài:** xem [HUONG-DAN-CAI-DAT.md](HUONG-DAN-CAI-DAT.md)
- **Hai profile mới** (đã có sẵn trong gói tải): [v9 Series X](RTX5070-12GB-v9-SeriesX.json) nhẹ và đều hơn, [v9 Pro](RTX5070-12GB-v9Pro-PS5Pro.json) nhiều chi tiết hơn

# v1.2.0 có gì mới

## Khác gì so với v1.1.0

### Xả nạp VRAM thông minh (mới, cho card 12 GB trở xuống)
Chơi lâu, VRAM bị giữ trong các khối texture còn trống một phần. v1.1.0 chỉ dọn khi đã khá muộn; trong các phiên chơi đã ghi lại, lúc card gần đầy có trung bình khoảng 300 MB nằm trống mà không dùng được.

1. **Đoán trước, không chờ tràn:** nhớ những lần VRAM tăng vọt gần đây và luôn chừa sẵn chỗ bằng chừng đó.
2. **Dọn theo ba mức:** còn rộng thì để yên, bắt đầu chật thì dọn nhẹ, sát ngưỡng thì dọn tích cực hơn.
3. **Dọn khối nhẹ nhất trước,** chia nhỏ qua nhiều khung hình, và không dọn lúc game đang nạp dồn.

### Bộ nhớ card
4. **Texture xa không còn bị giảm nét oan** khi bộ nhớ game đã giữ sẵn vẫn còn trống.
5. **Ảnh dựng hình chỉ lấy VRAM khi game dùng tới lần đầu:** khối này giảm từ 889 MB còn 753 MB.

### Bớt khựng
6. **Lúc vừa vào thế giới hoặc dịch chuyển:** việc một luồng làm một mình nay chia cho các luồng đang chờ.
7. **Bật lại DLSS 5 trong F10 không còn khựng:** mô hình được giữ sẵn 60 giây nếu còn VRAM.
8. **Tạo texture mới không còn bắt các luồng khác đứng chờ.**

### Launcher
9. Cập nhật lại giao diện.

## Số đo so với v1.1.0
RTX 5070 12 GB, render cho 1440p, DLSS 5 và Frame Generation 2x. Hai bản dùng **cùng cài đặt** (v9 Pro), cùng một chỗ và cùng giờ trong game.

**Màn hình 1080p, nhà Jason, đi bộ, rút và cất điện thoại** (chỗ tốn VRAM nhất đã thử, 3 phút, mỗi bản 1 lượt)

| | v1.1.0 | v1.2.0 |
|---|---|---|
| VRAM trung bình | 10.653 MB | **10.511 MB** |
| VRAM đỉnh | 10.884 MB | **10.756 MB** |
| Thời gian vượt mức an toàn (10.441 MB) | 100% | **65%** |
| Số lần phải giảm nét texture | 7 lần, tổng 35 giây | **0** |
| Texture giữ sẵn để dùng lại | 59 MB | **292 MB** |
| Khựng trên 60 ms | 6 lần (65-78 ms) | **0** |
| Khung hình gốc | 29,5 | 29,2 |
| Khung chậm nhất (p99) | 43,3 ms | 44,0 ms |

**Màn hình 4K cắm thẳng vào card** (cách cắm phổ biến nhất). Cùng cài đặt trên, nhưng card phải vẽ thêm cả màn hình Windows 4K nên tốn thêm VRAM.

| | v1.1.0 | v1.2.0 |
|---|---|---|
| Nhà Jason (1 lượt mỗi bản): VRAM trung bình / đỉnh | 10.943 / 11.212 MB | **10.748 / 11.093 MB** |
| Nhà Jason: thời gian texture bị giảm nét | 179 trong 185 giây | **4 giây** |
| Nhà Jason: khựng trên 60 ms | 4 lần (ba lần 71-94 ms, một lần 0,5 giây) | 4 lần (ba lần 77-97 ms, một lần 3,1 giây) |
| Nhà Jason: khung hình gốc | 29,1 | 29,3 |
| Phố đông (3 lượt mỗi bản): VRAM trung bình / đỉnh | 10.242 / 10.578 MB | **10.024 / 10.261 MB** |
| Phố đông: khựng trên 60 ms, cả 3 lượt | 2 lần (67 ms và 0,9 giây) | **0** |
| Phố đông: khung hình gốc, trung bình (từng lượt) | 28,7 (27,8 / 30,0 / 28,4) | 28,9 (27,0 / 29,6 / 30,1) |

**Từng phần đo riêng**

| | v1.1.0 | v1.2.0 |
|---|---|---|
| Khựng khi cảnh nạp dồn 40.000 mục | 55-80 ms | **17-24 ms** |
| Bật lại DLSS 5 trong F10 | khựng khoảng 0,32 giây | **không khựng** |
| Khối ảnh dựng hình | 889 MB | **753 MB** |

**Đây không phải bản tăng FPS:** khung hình trung bình gần như không đổi. Cái được là hình giữ nét và ít VRAM hơn ở chỗ nặng. Khựng cũng bớt ở phần lớn cảnh đã đo, trừ nhà Jason trên màn 4K thì hai bản ngang nhau. Ở chỗ card còn rộng, xả nạp VRAM gần như không làm gì, đúng như thiết kế: thử 8 ngày trong game x 3 giờ, 0 lỗi.

## Hai profile mới (RTX 5070 12 GB, 1440p)
Cả hai: DLSS Quality, Ray Reconstruction, DLSS 5, khóa 30 FPS và Frame Generation 2x (hiển thị khoảng 60 FPS), phản chiếu ultra, texture đầy đủ.

| | v9 Series X | v9 Pro |
|---|---|---|
| File | `RTX5070-12GB-v9-SeriesX.json` | `RTX5070-12GB-v9Pro-PS5Pro.json` |
| Hợp với ai | Khung hình đều, chừa nhiều VRAM | Nhiều chi tiết nhất |
| Mức nền | Series X | PS5 Pro |
| Tầm nhìn xa | 100% | 125% |
| Ngã tư đông xe: VRAM | **9,2 GB** | 9,8 GB |
| Ngã tư đông xe: khung hình gốc | **29,7-29,9** | 28,8-29,6 |
| Nhà Jason: đỉnh VRAM | **10,55 GB** | 10,73 GB |
| Nhà Jason: khung hình gốc | **28,9** | 28,2 |

(Bảng này đo trước khi có phần xả nạp VRAM, nhà Jason mỗi bên 1 lượt.) Chưa biết chọn gì thì dùng **v9 Series X** trước.

Nhập xong đừng bấm nút Series X hay PS5 Pro trong launcher: nút đó ghi đè cài đặt trong profile.

## Còn tồn tại
- Ở chỗ nặng nhất, cả hai profile vẫn có lúc dưới 30 khung hình gốc.
- Còn khựng lẻ tẻ khi driver tạo shader lần đầu.
- Driver tự giữ thêm VRAM theo thời gian (khoảng 270 MB sau 46 phút trong một phiên). Bản này không lấy lại được phần đó, chỉ tính đến nó.
- Khe cửa và viền cửa sổ sáng đèn còn lay động nhẹ.
- Thỉnh thoảng cả game đứng khoảng 2-3 giây (gặp 3 lần trong các lượt thử). Lỗi này đã có từ các bản trước, chưa rõ nguyên nhân.
- Chưa thử với bản này: mưa, bão, bay, lái nhanh đường dài, phiên dài trên 30 phút, máy khác RTX 5070.

## Ghi chú

**Đọc số đo**
- "Khung hình gốc" là số khung game thật sự vẽ. Frame Generation 2x nhân đôi con số này, nên gốc 30 thì màn hình hiện khoảng 60 FPS.
- Hai bản được đo cùng profile v9 Pro, cùng save và cùng giờ trong game, nhân vật đi bộ, mỗi lượt lấy khoảng 3 phút.
- VRAM là tổng của cả card, gồm cả phần Windows và chương trình khác đang dùng. Các lượt chênh nhau khoảng 100-200 MB và 1-3 khung hình là bình thường.

**Cắm màn hình**
- Trong các lượt đo ở nhà Jason, màn 4K cắm vào RTX 5070 tốn thêm khoảng 240-290 MB VRAM so với màn 1080p cắm vào cổng trên mainboard, vì card phải vẽ cả màn hình Windows. FPS gần như không đổi.
- Máy 12 GB hay bị giảm nét texture: dùng v9 Series X và đóng bớt trình duyệt trước khi chơi.
- Nếu vừa đổi hoặc tắt mở màn hình mà cả máy chậm hẳn (game còn khoảng 10 khung), hãy nhích chuột để đánh thức màn hình. Trên máy thử, làm vậy là hết.

**Khi cập nhật**
- Lên từ v1.1.0: shader không đổi, save giữ nguyên, nhớ nhập profile mới.
- Xả nạp VRAM tự chạy trên card 12 GB trở xuống, không có gì phải bật.

**Các bản đã phát hành**

| Bản | Ngày | Nội dung chính |
|---|---|---|
| v1.2.0 | 25/12/2026 | Xả nạp VRAM thông minh, bớt khựng, hai profile v9, cập nhật giao diện launcher |
| v1.1.0 | 25/12/2026 | Sửa ánh sáng lem, rìa chớp, sương hạt, nước xa, tràn VRAM |
| v1.0.0 | 23/12/2026 | Phản chiếu nét hơn, giảm VRAM, DLSS 5 ổn định, cây cối |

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
