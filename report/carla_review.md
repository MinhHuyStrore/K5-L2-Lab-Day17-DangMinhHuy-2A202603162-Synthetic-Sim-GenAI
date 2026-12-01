# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đường khô, đèn đường đủ sáng để thấy cả buýt lẫn người. Buýt Rosa nằm ngang trước đầu xe đúng S-01, cách ước lượng 10–12 m, người đang băng giữa làn. Mưa 42 không thể hiện: không vệt giọt nước, không bụi nước từ lốp, mặt đường không phản chiếu. Trong khung chỉ 1 bus + 1 person, 0 car; 15 object khác (11 car, 3 person) có bbox null, tức ở ngoài tầm camera.
- Nhận xét nhãn: Box bus 579×242 vis 0.99 ôm sát thân; box person 42×128 vis 1.00 đúng phần nhìn thấy. Không có vật nào thấy mà thiếu nhãn. 15 object bbox null nên loại ở bước lọc, không tính là thiếu nhãn.
- Cần cải thiện kịch bản: Bánh xe buýt không chạm mặt đường, gầm hở sáng — phải đặt lại z/spawn offset của buýt. Tăng rain lên 70–80 kèm wetness để ra vệt mưa. Giảm 40 xe/20 người xuống 8 xe/4 người nhưng spawn trong bán kính 40 m quanh xe ego để khung hình thực sự đông.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Buýt rất gần, chiếm gần hết khung; gốc cây chắn trước nóc buýt trông không thật. Người đi bộ ở phía sau bên phải buýt, đang đi dọc đường chứ không băng ngang. Đường khô, không thấy mưa. 39 object vis<0.25 và 39 object bbox null.
- Nhận xét nhãn: Box buýt 659×271 vis 0.94 hợp lý vì bị cây che một phần. Box person 48×145 vis 1.00 — người quay dọc nên thân hẹp, vẫn đạt. Không thiếu nhãn trong khung.
- Cần cải thiện kịch bản: Buýt cách khoảng 6–7 m thay vì 10–12 m theo S-01, cần lùi ra. Bỏ điểm spawn có dải phân cách/cây chắn buýt. Ép người đi bộ cắt ngang quỹ đạo xe, không đi dọc lề.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Buýt nằm ngang, người băng qua ngay trước thân buýt — sát mô tả S-01 nhất lô. Ánh đèn đường đều, mặt đường khô hoàn toàn, không có hạt mưa dù rain=42. Chỉ 1 bus + 1 person, 5 object khác ngoài tầm.
- Nhận xét nhãn: Box bus 569×240 vis 0.99 và box person 40×120 vis 1.00 — cả hai sát vật, không box thừa. Người cao 120 px (≈22% chiều cao ảnh) đủ lớn để huấn luyện.
- Cần cải thiện kịch bản: Buýt ở nhiều ảnh có cùng cỡ và cùng góc — nên random hoá khoảng cách 8/12/16 m. Bật wetness để mặt đường phản chiếu đèn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Buýt ngang đường; người đi bộ đứng trên vỉa hè sát cạnh thân cây và **không bị che** (cây nằm ở mép trái, người thấy rõ toàn thân). Chính thân cây mới cắt qua buýt nên buýt bị che một phần. Xe con đỏ rất xa bên phải. Đường khô, không vệt mưa. 34 object vis<0.25, 31 object bbox null.
- Nhận xét nhãn: Box person 44×123 vis 1.00 là **đúng** vì người không bị che. Box buýt vis 0.93 — thấp bất thường so với mức ~0.98 của cả lô, phản ánh đúng phần buýt bị thân cây che. Box car 129×39 vis 1.00 cho xe đỏ rất xa — diện tích hợp lệ nhưng mắt thường khó nhận, cân nhắc khi giữ.
- Cần cải thiện kịch bản: Muốn có ca che khuất thật thì đặt người ló ra sau thân cây (hoặc sau buýt) chứ không đứng cạnh; hoặc bỏ cây khỏi quỹ đạo buýt nếu không có ý đồ che. Xe con phía trước nên đặt cách 15–25 m để có ca 'buýt + xe con + người' cùng khung.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Buýt chiếm khung lớn, người băng ngang phía trước. Chậu cây và nhà chờ buýt đỏ ở vỉa hè phải làm nền rối. Bánh buýt không chạm mặt đường, gầm hở — trông xe đang bay. Đường khô, không mưa.
- Nhận xét nhãn: Box bus 713×316 vis 0.99 đạt. Box car 77×5 vis 0.01 là dải sáng xe rất xa — **dưới ngưỡng 20×20 px, phải lọc**. Box person 46×156 vis 1.00 sát. 9 object bbox null nên loại.
- Cần cải thiện kịch bản: Sửa z của buýt. Áp ngưỡng lọc min_area 400 px² và min_visible 0.25 ngay trong pipeline sinh dữ liệu. Bỏ chậu cây/nội dung vỉa hè nếu chúng không có ý đồ tạo che khuất.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Buýt ngang, người băng qua trước đầu xe — bố cục lặp lại y hệt các ảnh trước. Bánh buýt không chạm đường. Đường khô, sáng đều, không hạt mưa. 10 object vis<0.25, 10 object bbox null.
- Nhận xét nhãn: Box bus 628×255 vis 0.98, box person 44×138 vis 1.00 — nhãn đúng và sát, không thiếu nhãn. Chỉ 2 lớp xuất hiện (bus, person).
- Cần cải thiện kịch bản: Thêm biến thể góc buýt chếch 30–45° và 1–2 xe con trong 30 m phía trước. Đổi fog/wetness để ánh sáng giữa các frame không giống nhau.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Buýt ngang, người băng qua; có xe con sẫm màu ở mép trái đang tới gần — một trong số ít ảnh có phương tiện thứ ba. Đèn hậu đỏ phản chiếu trên đường nhưng thân đường vẫn khô. 11 object vis<0.25, 10 bbox null.
- Nhận xét nhãn: Box car nhỏ nhất 82×18 vis 0.18 — cao 18 px, dưới ngưỡng 20 px nên **lọc**. Box bus 554×228 vis 0.99, person 38×119 vis 1.00 đạt.
- Cần cải thiện kịch bản: Yêu cầu xe con cắt ngang khung ở 15–25 m để có nhiều ca 'car + bus + person'. Chạy lại phiên bản mặt đường ướt cho cùng kịch bản.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Buýt trong hầm chui, tường gạch trắng hai bên, ánh sáng nhân tạo; người đi bộ ở trước đầu buýt bên trái. Đây là ca nền cảnh khác biệt hiếm hoi. Góc trái rất tối. Không có mưa.
- Nhận xét nhãn: Box bus 606×260 vis 0.99 đạt. Box car 38×9 vis 0.03 — **lọc theo cả hai tiêu chí** (cạnh < 20 px và vis < 0.25). Box person 49×138 vis 1.00 sát nhưng người nằm trong vùng tối, dễ thành nhiễu khi huấn luyện.
- Cần cải thiện kịch bản: Tăng sáng trong hầm hoặc dịch camera ra cửa hầm; thêm ca buýt nửa trong nửa ngoài hầm để học chuyển tiếp ánh sáng. Bật rain để thấy giọt nước trên nền tường sáng.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Buýt ngang trước tòa nhà kiểu bệnh viện (tường trắng, dàn nóng điều hòa). Người băng qua giữa khung. Đường khô, không mưa, ánh sáng phẳng. 6 object vis<0.25, 6 bbox null.
- Nhận xét nhãn: Box bus 614×275 vis 0.99, box person 43×133 vis 1.00 — sát, không thiếu nhãn, không có car nào trong khung.
- Cần cải thiện kịch bản: Nền bệnh viện này lặp ở các ảnh 09, 10, 15 — cần đổi khu vực bản đồ mỗi 5 frame để tăng đa dạng nền.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Buýt ngang ở ngã tư, người băng qua phía trước thân buýt. Ánh sáng tốt, đường khô. Chỉ 3 object ngoài khung — mật độ trong frame rất thấp.
- Nhận xét nhãn: Box bus 604×255 vis 0.98, box person 45×129 vis 1.00, không có car. Nhãn sạch, không box nào cần lọc.
- Cần cải thiện kịch bản: Thêm người thứ hai (trẻ em thấp hơn) và một xe máy đang chạy để tăng độ khó; xe máy không gán nhãn nhưng là vật gây nhiễu thực tế.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Buýt ngang trên đường có tường gạch bên phải, người băng qua gần bánh trước buýt. Đường khô, không mưa, sáng đều. Chỉ 1 object ngoài khung — frame 'sạch' nhất lô.
- Nhận xét nhãn: Box bus 544×239 vis 0.99, box person 38×115 vis 1.00 — đạt cả hai, không thiếu nhãn.
- Cần cải thiện kịch bản: Frame quá sạch so với mục tiêu ca hiếm: nên đặt người sát mép buýt (lộ khoảng 50% thân) thay vì giữa đường trống.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Buýt rất gần, người băng ngang phía trước, tòa nhà đỏ bên phải. Đường khô, không thấy mưa. 34 object vis<0.25 và 32 bbox null — phần lớn phương tiện spawn ngoài khung.
- Nhận xét nhãn: Box bus 680×302 vis 0.98 đạt; box person 52×146 vis 1.00 sát. Không có car trong khung nên không có box cần lọc.
- Cần cải thiện kịch bản: Giảm cỡ buýt trong khung bằng cách lùi camera hoặc tăng khoảng cách; thêm xe con phía trước để bố cục không trùng với ảnh 02 và 05.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Buýt ngang, người băng qua; có xe con tối màu phía sau bên trái. Đường khô, ánh đèn đường. 25 object vis<0.25, 24 bbox null.
- Nhận xét nhãn: Box car 80×6 vis 0.03 — cao chỉ 6 px, **lọc** vì quá nhỏ. Box bus 533×216 vis 0.99, box person 36×113 vis 1.00 đạt.
- Cần cải thiện kịch bản: Xe con nên ở 20–30 m và song song hướng đi để tạo ca 'buýt che người, xe con ló ra'.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Buýt ngang, người băng qua, có xe con rõ ở phía trước — một trong số ít ảnh có car đủ lớn để dùng. Góc trái là hầm chui. Đường khô, không mưa.
- Nhận xét nhãn: Box car 181×59 vis 0.97, box bus 615×263 vis 0.99, box person 48×140 vis 1.00 — cả ba lớp đều có và nhãn sát. Đây là frame đầy đủ nhãn nhất lô, nên ưu tiên đưa vào tập huấn luyện.
- Cần cải thiện kịch bản: Tăng tỉ lệ frame có đủ ba lớp như thế này. Đặt xe con phía trước buýt và người ló ra giữa buýt với xe con.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Buýt ngang, người băng qua trước đầu xe, tòa nhà trắng phía sau. Đường khô, sáng đều. 41 object vis<0.25 và 40 bbox null — frame có nhiều object ngoài khung nhất lô.
- Nhận xét nhãn: Box bus 564×230 vis 0.98, box person 38×122 vis 1.00, không có car. Nhãn đúng nhưng khung hình quá nghèo đối tượng.
- Cần cải thiện kịch bản: Khai báo số phương tiện mong muốn *trong tầm nhìn* (ví dụ 6 xe trong 60 m) thay vì 40 xe toàn bản đồ; pipeline nên kiểm tra số object visible mỗi frame và sinh lại nếu dưới 3.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Buýt ngang; người thứ nhất băng qua trước buýt, **người thứ hai đứng trên vỉa hè bên phải (áo xanh)** — frame duy nhất trong lô có hai người rõ ràng. Nền dãy nhà gạch, ghế đá. Đường khô.
- Nhận xét nhãn: Box bus 629×271 vis 0.98. Cả hai người đều có box person vis 1.00 — không thiếu nhãn. Không có car trong khung.
- Cần cải thiện kịch bản: Nhân bản ca này với 2–3 người ở vị trí khác nhau (vỉa hè, sau buýt, đang băng). Đổi trang phục/màu da/chiều cao người đi bộ để giảm thiên lệch.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Buýt ngang khá gần, người ở trước bánh trước bên trái, tường gạch và cây phía sau. Đường khô, không mưa.
- Nhận xét nhãn: Box bus 656×298 vis 0.98, box person 53×148 vis 1.00 — đạt. Chỉ 1 object bbox null.
- Cần cải thiện kịch bản: Dịch người sang phía đối diện của bánh xe để tạo ca người bị bánh/mui xe che.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Buýt ngang, người băng qua giữa đường; hàng rào trắng và cây xanh bên phải. Đường khô. 26 object vis<0.25, 26 bbox null.
- Nhận xét nhãn: Box bus 726×292 vis 0.99 (buýt lớn nhất lô), box person 52×163 vis 1.00. Nhãn tốt, không có car.
- Cần cải thiện kịch bản: Buýt quá lớn trong khung làm mất ngữ cảnh mặt đường — tăng khoảng cách lên 14–16 m cho một nửa batch.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Buýt ngang ở ngã tư có **đèn tín hiệu đỏ** hai bên — ngữ cảnh giao thông tốt nhất lô. Người đang băng giữa làn. Đường khô, không mưa.
- Nhận xét nhãn: Box bus 582×237 vis 0.99. Box person 27×126 vis 1.00 — rộng chỉ 27 px vì người đi nghiêng, vẫn trên ngưỡng 20 px nên giữ.
- Cần cải thiện kịch bản: Thêm trạng thái đèn xanh/vàng và ca người băng khi đèn cho phép. Đèn tín hiệu không thuộc 3 lớp, nên ghi rõ trong tài liệu là chủ ý bỏ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Buýt ngang, người băng qua; bên phải có trụ bê tông/tượng đài lớn chắn nền. Đường khô, sáng đều. 14 object vis<0.25, 14 bbox null.
- Nhận xét nhãn: Box bus 594×258 vis 0.99, box person 41×128 vis 1.00 — đạt, không thiếu nhãn.
- Cần cải thiện kịch bản: Trụ bê tông là occluder tốt nhưng chưa che người hay buýt — nên đặt người đi sau trụ để có vis 0.3–0.6.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Buýt ngang gần, người băng qua; xe con sẫm màu ở mép trái, nền dãy nhà. Đường khô, không mưa.
- Nhận xét nhãn: Box person 54×154 vis 1.00, box bus 687×271 vis 0.98. Box car 6×2 vis 0.00 — **lọc ngay**, chỉ là điểm sáng chứ không phải xe.
- Cần cải thiện kịch bản: Pipeline nên loại box có cạnh < 20 px trước khi xuất XML; hiện 6/30 ảnh còn loại box này.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Buýt trong hầm chui tường gạch trắng; người băng qua phía trước. Góc trái tối vì trụ hầm. Buýt bị trụ bê tông che một phần nên visibility giảm còn 0.86.
- Nhận xét nhãn: Box bus 552×249 vis 0.86 phản ánh đúng bị che. Box person 44×137 vis 1.00 — người không bị che, hợp lý. Không có car.
- Cần cải thiện kịch bản: Tăng số frame có occluder tĩnh (trụ, tường) để học phần bị che của buýt; thêm ca người bị chính trụ che.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Buýt ngang trên đường có vạch vàng đôi, nền nhà gạch; người băng qua. Đường khô, không mưa. Chỉ 1 object ngoài khung.
- Nhận xét nhãn: Box bus 683×282 vis 0.98, box person 49×153 vis 1.00 — đạt cả hai, không thiếu nhãn.
- Cần cải thiện kịch bản: Lặp lại bố cục này với pitch camera −10° (nhìn xuống) để đa dạng hoá tầm nhìn của người dùng.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Frame đáng chú ý nhất: **trụ bê tông lớn giữa hầm che gần hết thân buýt**, người đi bộ đứng ngay sau trụ chỉ thấy mờ trong vùng tối. Đây đúng là ca 'người khuất sau vật che' mà S-01 cần, nhưng vật che lại là trụ chứ không phải buýt.
- Nhận xét nhãn: Box bus 628×274 vis 0.66 — box trải dài qua cả phần bị trụ che, trong khi README yêu cầu bbox bao **phần nhìn thấy**; phần buýt nhìn thấy rời thành hai mảng nên box này không đúng quy tắc. Box person 53×150 vis 1.00 trong khi thực tế người bị che gần hết — visibility sai rõ rệt.
- Cần cải thiện kịch bản: Sửa bbox/visibility cho vật bị che một phần (cắt mask theo occluder rồi lấy bbox và diện tích còn lại). Thêm 5–8 frame người bị *buýt* che 40–80% để có ca hiếm thật sự.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Frame duy nhất có **vạch qua đường cho người đi bộ**: buýt ngang ở vạch, người đang đi trên vạch, có xe con rất xa. Đường khô, sáng tốt.
- Nhận xét nhãn: Box bus 547×248 vis 0.99, box person 33×117 vis 1.00. Box car 3×3 vis 0.00 — **lọc**, chỉ là điểm sáng.
- Cần cải thiện kịch bản: Sinh thêm 6–8 frame có vạch zebra/vạch dừng vì đây là ngữ cảnh quan trọng nhất cho ca người băng đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Buýt dưới cầu vượt nhiều trụ bê tông; người băng qua phía trước. Ánh sáng nhân tạo, đường hơi bóng nhưng không có vệt mưa.
- Nhận xét nhãn: Box bus 654×279 vis 0.99, box person 48×146 vis 1.00. Box car 9×4 vis 1.00 — diện tích quá nhỏ nhưng vis khai báo 1.00, chứng tỏ visibility không ước lượng theo che khuất thực → **lọc theo diện tích**.
- Cần cải thiện kịch bản: Với object xa, tính visibility theo số pixel ảnh chiếu thay vì mặc định 1.00.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Frame tối nhất lô: buýt nằm trong bóng sau tường, người chỉ còn là bóng đen, chỉ thấy vệt sáng đèn xe trên đường. Rất khó nhận biết bằng mắt thường.
- Nhận xét nhãn: Box bus 492×243 vis 0.80, box person 29×131 vis 1.00 — vis 1.00 dù người gần như không thấy do thiếu sáng. Nhãn đúng về hình học nhưng quá khó về nhận diện, dễ thành nhiễu khi huấn luyện.
- Cần cải thiện kịch bản: Đặt lại sun_azimuth/sun_altitude hoặc bật đèn đường khu vực này; giữ 2–3 frame cực tối làm ca khó nhưng không chiếm tỉ lệ lớn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Buýt ngang, một người băng qua phía trước và **một người thứ hai ở ven đường bên phải**. Đường khô, nền tòa nhà. 35 object vis<0.25, 33 bbox null.
- Nhận xét nhãn: Box bus 670×274 vis 0.98. Hai box person, người nhỏ hơn 40×92 vis 1.00 vẫn trên ngưỡng nên giữ. Không có car trong khung.
- Cần cải thiện kịch bản: Tăng số người visible lên 3–4 mỗi frame; thêm người đi xe đạp/xe máy (không gán nhãn) để kiểm tra tính robust của lớp person.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Buýt ngang, người ở ngay trước bánh trước. Bánh buýt **không chạm mặt đường** (hở gầm) như ở 01, 05, 06, 20, 24, 29. Tư thế người hơi cúi, trông không tự nhiên. Đường khô, không mưa.
- Nhận xét nhãn: Box bus 598×245 vis 0.98, box person 40×131 vis 1.00 — sát vật, không thiếu nhãn.
- Cần cải thiện kịch bản: Sửa lỗi spawn z của buýt (kiểm chứng bằng cách render khung trống không có người). Đổi bộ xương người đi bộ hoặc giảm tốc độ đi để hết tư thế cúi.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Buýt ngang áp tường đá, người băng qua phía trước; xe con rất xa bên trái. Đường khô, sáng đèn đường. 35 object vis<0.25, 34 bbox null.
- Nhận xét nhãn: Box bus 539×226 vis 0.98, box person 38×117 vis 1.00. Box car 81×11 vis 0.09 — **lọc** vì cao 11 px.
- Cần cải thiện kịch bản: Nền tường đá lặp ở các ảnh 02, 09, 11, 30 — đổi vị trí ego mỗi 3–5 frame để nền khác nhau.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Mưa không tồn tại trong ảnh.** Cả 30 frame mặt đường khô hoặc chỉ hơi bóng; không có vệt giọt mưa, không bụi nước từ lốp, không giọt trên ống kính. Yêu cầu "mưa 42, sương 12" của S-01 chỉ đạt ở bước khai báo tham số, không đạt ở kết quả ảnh.
  2. **Mật độ trong khung hình quá thấp so với cấu hình.** Trung bình mỗi frame chỉ 1 bus + 1 person; 20/30 frame **không có xe nào nhìn thấy được**; đa số phương tiện và người sinh ra có `bbox_xywh = null` (nhiều nhất 40 object ngoài khung ở frame 15). Ngoài ra 8/30 frame còn box quá nhỏ phải lọc (car 77×5, 82×18, 38×9, 80×6, 6×2, 3×3, 9×4, 81×11 px).
  3. **Ca hiếm "người khuất sau xe buýt" thất bại.** `visibility` của người đi bộ luôn ≥0.999 (coi như 1.00) ở cả 30 frame — chưa từng có frame nào người bị che. Ngược lại buýt mới là vật bị che (frame 22: 0.86, 24: 0.66, 27: 0.80). Kèm theo lỗi nhãn: frame 24 box buýt trải qua cả trụ che nó (vi phạm quy tắc bbox bao phần nhìn thấy), và frame 24/27 người bị trụ che hoặc gần như không thấy vì thiếu sáng nhưng `visibility` vẫn ghi 1.00.
  - Điểm phụ: bánh xe buýt không chạm mặt đường ở cả 6 frame soi gần (01, 05, 06, 20, 24, 29); nền cảnh lặp (tường đá, nhà đỏ, bệnh viện, hầm chui); người đi bộ gần như cùng một model và tầm vóc, chỉ 2 frame có người thứ hai.

- Tình huống còn thiếu:
  - Người bị **chính xe buýt** che 30–70% thân, người mới ló nửa thân từ sau buýt, trẻ em thấp hơn người lớn, người đang chạy, người đi ngược chiều.
  - Buýt dừng mở cửa cho khách xuống; buýt chạy chếch 30–45° thay vì luôn vuông góc; buýt vào/ra hầm.
  - Bối cảnh Việt Nam: xe máy cắt đầu buýt, xe khách, vạch zebra (chỉ 1 frame), đèn tín hiệu (chỉ 1 frame), đông người giờ tan tầm.
  - Thời tiết/ánh sáng: mưa thật + đường ướt phản chiếu, sương mù dày, ngược sáng bình minh, ca đêm chỉ có đèn pha.

- Đề xuất kịch bản cho lần chạy sau:
  - `rain` 70–85 và `wetness` 60–80 (kiểm chứng bằng ảnh, không chỉ bằng tham số); `fog` 20–40 cho 1/4 batch.
  - `max_num_vehicles` 8, `max_num_pedestrians` 6 nhưng spawn trong bán kính 40 m quanh ego, kèm điều kiện "mỗi frame ≥ 3 object visible", không đạt thì sinh lại frame.
  - Buýt: khoảng cách ∈ {8, 12, 16} m, lệch hướng ∈ {90°, 60°, 45°}, kiểm tra `z` bằng khung render trống để sửa lỗi bánh không chạm đường.
  - Người: mỗi frame gán `occlusion_target` ∈ {0.0, 0.3, 0.6, 0.9} để phân bố visibility đều; dùng ≥ 4 blueprint khác nhau, thêm blueprint trẻ em.
  - Lọc nhãn trong pipeline: bỏ box có cạnh < 20 px hoặc `visible_pixels` < 400; bbox và visibility tính trên mask sau khi trừ occluder.
  - Đổi vị trí ego mỗi 3–5 frame và dùng 2–3 khu vực bản đồ khác nhau để phá nền lặp.
