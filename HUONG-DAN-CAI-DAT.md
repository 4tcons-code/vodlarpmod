# Hướng dẫn cài đặt vodlarpmod

Bản cập nhật **v1.2.2** do **4TCons** thực hiện và đóng góp.

## Cần có
- Windows 10 hoặc 11 64-bit, CPU có AVX2.
- Card NVIDIA RTX, driver mới. Profile kèm theo dành cho **RTX 5070 12 GB, màn hình 1440p**.
- Game của chính bạn. Gói này **không kèm game**.

## Cách 1: Thay thế bản đang dùng (kể cả từ v1.0.0 tới v1.2.1)
1. Tắt game và launcher.
2. Sao lưu: chép cả thư mục đang dùng sang chỗ khác, để quay lại khi cần.
3. Trong thư mục đang dùng, **xóa thư mục `shader-replace`** cũ.
4. Giải nén `vodlarpmod-win64.zip`, chép toàn bộ nội dung bên trong thư mục `vodlarpmod` đè lên thư mục đang dùng, chọn **Replace** khi được hỏi.
5. Giữ nguyên các thư mục `dlss`, `streamline`, `D3D12`, `data`, `cache` nếu có. Save và cài đặt không bị thay đổi.
6. Phải thay **cả** `vodka.exe`, `vodka-launcher.exe` và `shader-replace` của cùng một bản. Nếu launcher báo có shader lạ và hỏi xóa, đừng xóa: hãy chép lại đủ ba thứ này.

## Cách 2: Cài mới
1. Giải nén `vodlarpmod-win64.zip` vào một thư mục trống, **không** đặt trong thư mục game.
2. Mở `vodka-launcher.exe`.
3. Vào **Settings → Launcher → Folders**, chọn thư mục game của bạn.
4. Chờ launcher tự tải các thành phần còn thiếu (cần mạng). Xem tại **System → Runtimes**. Muốn dùng DLSS 5 thì cài thêm mô hình Neural Rendering ở đó.

## Nhập profile
Trên Windows tiếng Việt, launcher tự hiện tiếng Việt: **Settings** là **Cài đặt**, **Settings profile** là **Hồ sơ cài đặt**, **Import profile** là **Nhập hồ sơ**, **Prepare shaders** là **Chuẩn bị shader**.

1. Mở `vodka-launcher.exe`, vào **Settings**.
2. Ở phần **Settings profile**, bấm nút **Import profile**.
3. Chọn một trong hai file trong thư mục vừa giải nén (có thể nhập cả hai rồi đổi qua lại):

| | v9 Series X | v9 Pro |
|---|---|---|
| File | `RTX5070-12GB-v9-SeriesX.json` | `RTX5070-12GB-v9Pro-PS5Pro.json` |
| Tên trong launcher | **RTX5070 Series X v9** | **RTX5070 PS5 Pro v9 Pro** |
| Hợp với ai | Muốn khung hình đều, chừa nhiều VRAM | Muốn nhiều chi tiết nhất |
| Mức nền | Series X, phản chiếu ultra | PS5 Pro, phản chiếu ultra |
| Tầm nhìn xa | 100% | 125% |
| VRAM ở ngã tư đông xe | khoảng 9,2 GB | khoảng 9,8 GB |

4. Kiểm tra đúng tên profile đang được chọn, rồi mới bấm **Play**.

**Chưa biết chọn gì thì dùng v9 Series X trước.** Thấy còn dư sức thì đổi sang v9 Pro.

Cả hai đều chạy 1440p, DLSS Quality, Ray Reconstruction, DLSS 5, khóa 30 FPS và Frame Generation 2x (hiển thị khoảng 60 FPS), texture đầy đủ.
Nhập xong đừng bấm nút **Series X** hay **PS5 Pro** trong launcher: nút đó ghi đè cài đặt trong profile.
Nếu vẫn không giữ được 60 FPS, đổi DLSS từ **Quality** sang **Balanced**.

**Máy khác RTX 5070:** vẫn dùng được file chạy, nhưng nên chỉnh lại profile:
- Đổi độ phân giải theo màn hình của bạn.
- Card 8 GB: không nên dùng profile này, hãy chọn preset nhẹ hơn trong launcher.
- Card RTX 20/30/40: thử tắt Neural Rendering trước nếu bị chậm hoặc thiếu VRAM.
- Card AMD: chưa được thử.

## Lần chạy đầu
Bấm **Prepare shaders** và chờ xong rồi mới bấm **Play**. Bước này có thể mất nhiều phút tùy máy. Lên từ v1.2.0 trở về trước thì phải làm lại một lần, vì một phần shader đã đổi; lên từ v1.2.1 thì không.

Lần mở game đầu tiên màn hình có thể **đen 2-4 phút**. Đó là bình thường, đừng tắt game; các lần sau sẽ nhanh.

Hai profile v9 không đổi từ v1.2.0: đã nhập rồi thì không cần nhập lại. Góc dưới trái launcher phải hiện **vodlarp 1.2.2**.

## Lưu ý quan trọng
- **Đừng bấm Update nếu launcher hiện thông báo có bản mới, và đừng cập nhật trong Settings → Launcher.** Bản cập nhật tự động sẽ ghi đè và làm mất các cải thiện này.
- Windows có thể cảnh báo vì file chưa có chữ ký số. Hãy so mã SHA-256 với file `SHA256SUMS.txt` trong Releases:

```powershell
Get-FileHash -Algorithm SHA256 .\vodlarpmod-win64.zip
```

## Chỉnh nhanh trong game (phím F10)
- Hình quá gắt hoặc lá cây lăn tăn khi lái nhanh: hạ mức **detail** của Neural Rendering xuống 75% hoặc 50%.
- Muốn tăng FPS: hạ khoảng cách vật thể (draw distance) từ 125% xuống 100% (profile Series X đã để sẵn 100%).
- Phím **F9** bật bảng hiển thị FPS.

## Gặp trục trặc
- **Không thấy mục DLSS 5 / Neural Rendering hoặc bật không lên:** vào **System → Runtimes**, cài mô hình Neural Rendering rồi mở lại game.
- **Launcher báo có shader lạ:** đừng bấm xóa. Chép lại đủ `vodka.exe`, `vodka-launcher.exe` và `shader-replace` của gói này.
- **Khựng nhiều ở lần chơi đầu:** card đang tạo shader. Chạy lại **Prepare shaders** cho xong, các lần sau sẽ hết dần.
- **Hình mờ hoặc texture xa bị giảm nét:** card đang thiếu VRAM. Tắt bớt trình duyệt, phần mềm quay hình, rồi dùng profile v9 Series X.
- **Nội dung mua thêm (Ultimate Edition, Vice City Pack):** hai profile để tắt sẵn. Nếu bạn sở hữu thì tự bật lại trong launcher.

## Quay lại bản cũ
Tắt launcher rồi chạy lại bản sao lưu ở Cách 1. Nếu trong thư mục hiện tại có thư mục `data`, hãy chép nó sang bản sao lưu trước: save mới nhất nằm trong đó. Đừng xóa thư mục hiện tại khi chưa kiểm tra save.
