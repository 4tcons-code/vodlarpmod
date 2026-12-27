# vodlarpmod

Bản cập nhật cải thiện hình ảnh, bộ nhớ card và độ ổn định. **Thực hiện và đóng góp: 4TCons.**

- **Bản mới nhất:** v1.2.2 (27/12/2026)
- **Tải về:** vào mục [Releases](../../releases/latest), tải `vodlarpmod-win64.zip`
- **Cách cài:** xem [HUONG-DAN-CAI-DAT.md](HUONG-DAN-CAI-DAT.md)
- **Hai profile** (không đổi từ v1.2.0, đã có sẵn trong gói tải): [v9 Series X](RTX5070-12GB-v9-SeriesX.json) nhẹ và đều hơn, [v9 Pro](RTX5070-12GB-v9Pro-PS5Pro.json) nhiều chi tiết hơn

# v1.2.2 có gì mới

## Thay đổi so với v1.2.1
Bản này làm lại màu và khối của DLSS 5 theo video quay thật ở Florida, cho màu đi theo thời tiết trong game, và sửa cảnh ven đường hiện rồi mất khi lái xe.

### DLSS 5 và màu sắc (kiểu `natural`)
1. **Trời nắng theo màu Florida thật.** Trời xanh sâu hơn, mây trắng tách khỏi trời, nước ngả xanh, bóng nắng đậm, cỏ và lá bớt vàng rực.
2. **Hình nổi khối hơn.** Xe, người, nhà tách nhau rõ hơn ở cỡ vật thể.
3. **Màu đi theo thời tiết của game.** Trời trong thì đủ màu nắng, nhiều mây thì giảm bớt, mưa thì về xám tự nhiên. Trời đổi thì màu chuyển dần theo.
4. **Lúc sắp tối bớt đen.** Mặt đường, xe và cây hiện rõ hơn dưới trời hồng cam. Ban đêm vẫn tối như cũ.
5. **Trời, mây, nước và cảnh xa chuyển màu mượt**, không còn vỡ thành mảng.
6. **Hết quầng tối quanh người.** Dưới nước giữ nguyên màu nước của game.

### Cây, cỏ ven đường
7. **Bụi, hoa, đống lá ven đường không còn hiện rồi mất khi lại gần.** Lỗi này có ở v1.2.1.
8. **Cây to giữ một dáng từ xa hơn:** chỗ đổi từ hình xa sang cây thật dời từ khoảng 137 mét ra 250 mét.

### Launcher
9. Số phiên bản ở góc dưới trái là **vodlarp 1.2.2**.

## Số đo của v1.2.2
RTX 5070 12 GB, 1440p. Màu đo theo thang L\*a\*b\* (L là độ sáng, b\* càng âm càng xanh), cùng một góc trong game. Cột "Trước" là bản thử ngay trước khi làm lại màu, không phải nguyên bản v1.2.1.

| | Video thật | Trước | v1.2.2 |
|---|---|---|---|
| Trời nắng trưa: L / b\* | 70 / -30 | 77 / -16 | **70 / -22** |
| Tương phản cỡ vật thể | 3,8 | 3,6 | **4,1** |
| Tương phản cỡ lớn | 5,3 | 4,8 | **5,2** |
| Độ sáng giữa hình lúc 19:36 | 40-45 | 18 | **30** |

Trời chưa xanh hết mức như video và lúc sắp tối vẫn tối hơn video: cả hai là cố ý, để sương mù không vỡ hạt và đêm vẫn ra đêm.

**Cái giá:** cây to vẽ xa hơn (mục 8) tốn khoảng 1,4 khung hình gốc khi lái xe (25,7 còn 24,3 trong lượt đo riêng phần này). Chưa so khung hình của phần màu mới với bản cũ. **Đây không phải bản tăng FPS.**

## Khi lên từ bản cũ
- **Từ v1.2.1:** không phải dịch lại shader, chỉ cần chép đè.
- **Từ v1.2.0 trở về trước:** lần mở đầu lâu hơn vì một phần shader phải dịch lại, màn hình có thể đen 2-4 phút. Đừng tắt game; nên bấm **Prepare shaders** trước.
- Hai profile v9 **không đổi**. Đã nhập ở v1.2.0 hoặc v1.2.1 thì không cần nhập lại.
- Save và cài đặt giữ nguyên.

## Còn tồn tại
- **Cảnh nặng vẫn dưới 30 khung hình gốc.** Phiên chơi đầu của bản này (24 phút) trung bình khoảng 26 khung gốc, tức khoảng 52 khi bật Frame Generation 2x. Đỉnh VRAM 10,4 GB.
- Game có thể đứng khoảng 2-6 giây, gần như luôn đúng lúc tạo mô hình DLSS 5 (vừa vào thế giới, hoặc bật lại DLSS 5 sau khi tắt lâu). Có từ các bản trước, chưa sửa.
- Bóng của cây ở xa trên mặt đường vẫn có chỗ hiện dần khi tới gần.
- Còn khựng lẻ tẻ khi driver tạo shader lần đầu.
- Khe cửa và viền cửa sổ sáng đèn còn lay động nhẹ.
- Màu mới chưa thử: sương dày, bão, trong nhà, HDR, máy khác RTX 5070.

# Đã có từ v1.2.1

## v1.2.1 khác gì so với v1.2.0
Bản này tập trung vào cảnh vật khi di chuyển, thao tác nhanh hơn, DLSS 5 tự nhiên hơn, và trả phản chiếu mặt nước về cách làm của v1.0.0.

### Cây, cỏ và cảnh khi lái xe
1. **Cây giữ một dáng từ xa tới gần.** Trước đây lúc đổi từ hình xa sang cây thật, cả hai cùng mờ nên tán cây thưa đi rồi dày lại. Nay hình xa giữ đặc cho tới khi cây thật hiện gần đủ, và lá ở xa giữ đủ độ dày.
2. **Bớt cảnh "bật" ra trước mặt xe.** Game chỉ dành 5 mét để đổi hình; nay cây đổi từ từ trên tối đa khoảng 45 mét và đổi ở xa hơn.
3. **Cỏ, hoa ven đường mọc sẵn từ xa hơn** và thưa dần, không còn vòng rìa chạy trước xe. Hàng rào cây giữ một dáng từ xa hơn.
4. **Bóng nắng rõ từ xa hơn:** ba mốc đổi độ nét khi lái dời từ khoảng 7 / 18 / 52 mét ra 10 / 33 / 80 mét.

### Phím, chuột và bản đồ
5. **Thao tác lên màn hình nhanh hơn khi khóa FPS:** game đọc phím, chuột, tay cầm muộn nhất có thể trong mỗi khung hình.
6. **Bản đồ chạy 60 khung** khi mở (dù đang khóa 30), chuột trên bản đồ theo tay hơn. Đóng bản đồ thì về lại mức cũ.

### Card đồ họa
7. **755 shader vẽ nặng nhất được dịch lại gọn hơn**, card đọc dữ liệu nhanh hơn, hình không đổi.
8. **Cỏ xa tự lùi lại một chút khi card đầy** rồi trở lại khi card rảnh.
9. **Chuyển sang cửa sổ khác rồi quay lại (Alt-Tab), texture không còn bị hạ nét.** Mới kiểm bằng bài thử tự động, chưa kiểm trong game.

### DLSS 5 và màu sắc (kiểu `natural`)
10. **Hình có khối hơn:** xe, người, nếp áo, tường tách khỏi nền. Bản trước bật DLSS 5 thì tương phản của vật thể lại giảm khoảng 1/10.
11. **Màu dịu và tự nhiên hơn, chỉnh theo ảnh chụp thật:** đường, cát, cỏ dưới nắng bớt cháy sáng; vùng tối bớt đen; trời nhạt hơn. Da người dưới nắng vẫn sáng.

### Phản chiếu mặt nước
12. **Trở lại cách làm của v1.0.0.** Gợn sóng ở xa (có từ v1.1.0) vẫn giữ.

### Launcher
13. Khi game chạy, launcher nhường CPU cho game; thoát game thì trở lại bình thường.

## Số đo của v1.2.1
RTX 5070 12 GB, 1440p, DLSS 5 và Frame Generation 2x. Đây là số đo **từng phần** (bật và tắt phần đó, hoặc so với bản ngay trước khi thêm nó), không phải so nguyên cả bản v1.2.0 với v1.2.1.

| | Trước | Sau |
|---|---|---|
| Từ lúc đọc thao tác tới lúc đưa khung hình đi, phố đông, 3 lượt | 58-103 ms | **36-45 ms** |
| Như trên, menu tạm dừng | 98 ms | **17 ms** |
| Như trên, bản đồ | 98 ms | **13-18 ms** |
| Độ dày tán cây lúc đổi hình | 64 → 58 → 60% | **64 → 66 → 62%** |
| Cỏ ven đường ở cách 130 m | đất trơ | **đã có cỏ** |
| Hoa ở góc đường thấy từ | 25 m | **60 m** |
| Mục 7 và 8, cảnh nhiều cây ép card quá tải: card làm mỗi khung | 32,4 ms | **30,8 ms** |
| Như trên: khung hình gốc | 29,2 | **29,7-30,0** |
| Phần xử lý thêm của DLSS 5 (chưa tính mô hình 4,9 ms của NVIDIA) | 0,45 ms | 0,49 ms |

**Cái giá:** cây cỏ vẽ xa hơn (mục 2 và 3) làm card nặng thêm khoảng 6% khi đứng yên; mục 7 và 8 bù lại một phần. **Đây không phải bản tăng FPS.**

# Đã có từ v1.2.0

## v1.2.0 khác gì so với v1.1.0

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

## Số đo của v1.2.0 so với v1.1.0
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

## Hai profile v9 (RTX 5070 12 GB, 1440p)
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

## Ghi chú

**Đọc số đo của v1.2.0**
- "Khung hình gốc" là số khung game thật sự vẽ. Frame Generation 2x nhân đôi con số này, nên gốc 30 thì màn hình hiện khoảng 60 FPS.
- Hai bản được đo cùng profile v9 Pro, cùng save và cùng giờ trong game, nhân vật đi bộ, mỗi lượt lấy khoảng 3 phút.
- VRAM là tổng của cả card, gồm cả phần Windows và chương trình khác đang dùng. Các lượt chênh nhau khoảng 100-200 MB và 1-3 khung hình là bình thường.

**Cắm màn hình**
- Trong các lượt đo ở nhà Jason, màn 4K cắm vào RTX 5070 tốn thêm khoảng 240-290 MB VRAM so với màn 1080p cắm vào cổng trên mainboard, vì card phải vẽ cả màn hình Windows. FPS gần như không đổi.
- Máy 12 GB hay bị giảm nét texture: dùng v9 Series X và đóng bớt trình duyệt trước khi chơi.
- Nếu vừa đổi hoặc tắt mở màn hình mà cả máy chậm hẳn (game còn khoảng 10 khung), hãy nhích chuột để đánh thức màn hình. Trên máy thử, làm vậy là hết.

**Khi cập nhật**
- Lên từ v1.1.0 trở về trước: save giữ nguyên, nhớ nhập profile mới và chạy lại **Prepare shaders**.
- Xả nạp VRAM tự chạy trên card 12 GB trở xuống, không có gì phải bật.

**Các bản đã phát hành**

| Bản | Ngày | Nội dung chính |
|---|---|---|
| v1.2.2 | 27/12/2026 | DLSS 5 theo màu Florida thật và theo thời tiết trong game, nổi khối hơn, hết cảnh ven đường hiện rồi mất |
| v1.2.1 | 26/12/2026 | Cây cỏ và bóng liền mạch hơn khi lái, thao tác nhanh hơn, DLSS 5 có khối và màu dịu hơn, phản chiếu nước như v1.0.0 |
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
Đây là bản đã chỉnh sửa (27/12/2026) của phần mềm mã mở theo giấy phép [GPL-3.0-or-later](LICENSE), không kèm bảo hành.
Mã nguồn đầy đủ của đúng bản này là file `vodlarpmod-source.zip` trong cùng bản phát hành, có ghi tên các tác giả gốc và nguồn của những phần được chuyển sang. Người chơi không cần tải file đó.
