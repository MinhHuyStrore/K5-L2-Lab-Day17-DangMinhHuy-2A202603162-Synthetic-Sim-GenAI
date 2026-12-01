# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy trên Google Colab
  với runtime T4 GPU, thư viện `diffusers` + `transformers` + `accelerate`, `torch_dtype=torch.float16`.
  Ảnh xuất 768×432, mỗi nhóm 5 seed khác nhau (mặc định theo script trong GUIDE, không đặt seed cố định).
  Tuân thủ giấy phép CreativeML OpenRAIL-M của model.

- Prompt (ghi các prompt đã dùng): 5 prompt nhóm kịch bản G1–G5, giữ nguyên như gợi ý trong `SCENARIO.md`,
  mỗi prompt sinh 5 ảnh, đặt tên `g<nhóm>_<i>.png`.

  | Nhóm | Prompt |
  |---|---|
  | G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` |
  | G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` |
  | G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` |
  | G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` |
  | G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` |

- Số ảnh sinh ra: 25            Số ảnh giữ lại: 25            Số ảnh loại: 0

  Không loại ảnh nào vì `CHECKLIST.md` yêu cầu mỗi nhóm tối thiểu 4 ảnh; nếu loại 4 ảnh yếu thì G2 và G4 chỉ còn 3.
  Bốn ảnh sau vẫn giữ nhưng **không có box nào** vì trong khung không có vật thể nào nhận ra được, và ghi rõ ở đây:

  | Ảnh | Lý do giữ dù không box được |
  |---|---|
  | `g2_00.png` | Mờ do mưa rất to + ống kính dính nước; chỉ thấy đèn và phản chiếu, không kết luận được đâu là xe/người |
  | `g2_01.png` | Camera quá sát mặt nước, toàn khung là vũng nước phản chiếu neon + motion blur, không có vật thể |
  | `g4_01.png` | Sương mù dày, đường trống hoàn toàn (kiểm tra bằng autocontrast vẫn không thấy xe/người) |
  | `g4_04.png` | Như trên — sương mù, mặt đường không một phương tiện |

  Bốn ảnh này dùng làm **negative sample** (khung hình không có đối tượng) khi huấn luyện.
  Kết quả gán nhãn: `ai_images/boxes.xml`, 25 ảnh / 139 box, ba lớp `person`, `car`, `bus`;
  không gán xe máy, xe đạp; vật nhỏ dưới 20×20 px bỏ qua; bật `occluded` cho vật bị che (1 box ở `g1_00.png`).

- Lỗi thường gặp ở ảnh AI:
  1. **Mất góc nhìn dashcam.** G2 và G5 thường bị model dịch sang góc rất thấp sát mặt nước hoặc góc nhìn từ trên cao
     (flyover), không còn đúng "camera gắn trên xe" như kịch bản.
  2. **Bỏ rơi thành phần trong prompt.** G4 mô tả "bus and cars ahead, person on roadside" nhưng 2/5 ảnh chỉ có đường
  trống — sương mù bị model hiểu thành "không có gì".
  3. **Biến dạng phương tiện khi đông.** `g5_01.png` có cản, dáng xe và bánh méo; xe máy/ô tô chồng lên nhau vô nghĩa.
  4. **Quá bão hòa màu ban đêm.** Đèn neon và phản chiếu chiếm phần lớn khung, vật thể thật chìm trong vùng cháy sáng.
  5. **Không sinh được nhãn.** Model chỉ trả về ảnh, mọi box phải gán tay; không có mask, không có visibility,
     không có khoảng cách thật — ngược hẳn dữ liệu CARLA.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:** đúng bối cảnh Việt Nam (nhà ống, ngõ hẹp, xe máy, biển hiệu tiếng Việt, buýt dừng ven đường);
    thời tiết thật sự thấy được (vệt mưa, đường ướt phản chiếu, sương mù dày, ùn tắc giờ tan tầm) — trong khi
    lô CARLA khai báo mưa 42 nhưng cả 30 ảnh đường đều khô; bố cục và nền cảnh đa dạng, không lặp như CARLA;
    có cả những ca CARLA không có (trẻ em bước ra sau xe buýt đỗ, ngõ hẹp ban ngày, đông người).
  - **Kém:** không có nhãn tự động — CARLA sinh box 2D, mask instance/semantic và visibility chính xác từng pixel,
    còn ảnh AI phải gán tay nên dễ thiếu/sai (đặc biệt ở khung đông người); không có metadata về vị trí, khoảng cách,
    kích thước thật nên không dùng để kiểm tra hình học; tỉ lệ và cỡ vật thể không kiểm soát được;
    có ảnh rỗng không dùng để học đối tượng; độ phân giải 768×432 thấp hơn 960×540 của CARLA;
    và vẫn có lỗi biến dạng mà ảnh mô phỏng không có.
  - **Kết luận dùng phối hợp:** CARLA tốt cho nhãn đúng và tình huống hiếm có kiểm soát, ảnh AI tốt cho đa dạng
    bối cảnh và thời tiết. Cách hợp lý là sinh ảnh AI rồi chạy model phát hiện đã huấn luyện bằng CARLA để khởi tạo
    box, sau đó người sửa — giảm công gán tay nhưng vẫn giữ độ chính xác.
