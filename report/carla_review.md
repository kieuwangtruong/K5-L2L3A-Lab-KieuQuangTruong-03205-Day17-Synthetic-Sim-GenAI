# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ánh sáng chập tối (mặt trời -8°), mưa nhẹ, xe buýt đỗ chắn ngang đường tạo điểm mù, người đi bộ bước ra phía trước xe buýt đúng kịch bản S-01.
- Nhận xét nhãn: Bounding box xe buýt và người đi bộ bao quát tốt, sát vật thể, dù người bị che khuất một phần bởi gầm xe buýt nhưng vẫn được nhận diện chuẩn xác.
- Cần cải thiện kịch bản: Giữ nguyên tham số hiện tại làm mốc tiêu chuẩn; có thể tăng cường mật độ mưa trên kính chắn gió.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Khung cảnh đêm mưa mờ ảo, xe buýt chiếm phần lớn góc nhìn bên phải, người đi bộ xuất hiện gần đầu xe buýt với tư thế đang di chuyển sang đường.
- Nhận xét nhãn: Box nhận diện người đi bộ sát thân người, tuy nhiên do điều kiện ánh sáng yếu nên độ tương phản thấp, dễ gây nhầm lẫn với nền cảnh.
- Cần cải thiện kịch bản: Tăng độ sáng đèn đường hoặc đèn pha xe buýt để làm nổi bật người đi bộ trong điều kiện thời tiết xấu.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Góc nhìn dashcam trực diện, trời mưa và sương mù nhẹ, xe buýt đỗ lệch sang làn đường bên phải, người đi bộ đang bước ra từ điểm mù.
- Nhận xét nhãn: Nhãn box cho xe buýt và người đi bộ đầy đủ, không bị sót. Phần khuất bóng gầm xe được xử lý nhãn hợp lý.
- Cần cải thiện kịch bản: Thêm các phương tiện xe máy hoặc xe đạp xung quanh để phản ánh đúng mật độ giao thông thực tế đô thị.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ánh sáng chập tối, mặt đường ướt phản chiếu ánh sáng yếu, xe buýt đỗ ngang tầm mắt camera, người đi bộ xuất hiện đột ngột sát đầu xe.
- Nhận xét nhãn: Box người đi bộ khá khít, tuy nhiên do góc chụp bị che khuất nhiều nên visibility thấp, cần lưu ý khi huấn luyện mô hình object detection.
- Cần cải thiện kịch bản: Điều chỉnh thời gian xuất hiện của người đi bộ sớm hơn hoặc muộn hơn 1-2 frame để có đa dạng các mức độ che khuất (từ 30% đến 80%).

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Môi trường mô phỏng Town03 lúc chập tối, mưa và sương mù tạo cảm giác tầm nhìn hạn chế, xe buýt và xe con phía trước hiển thị rõ nét.
- Nhận xét nhãn: Các nhãn us, car, person đầy đủ và chính xác, bounding box bám sát biên vật thể.
- Cần cải thiện kịch bản: Thay đổi màu sắc trang phục của người đi bộ (từ màu tối sang màu sáng hơn) để kiểm tra khả năng bắt nhãn trong điều kiện thiếu sáng.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khung cảnh ngập nước mưa, phản xạ ánh sáng trên đường khá chân thực, xe buýt đỗ chắn tầm nhìn bên trái đường.
- Nhận xét nhãn: Box bắt tốt người đi bộ đang bước qua đường, không có hiện tượng box quá rộng hay quá hẹp.
- Cần cải thiện kịch bản: Giữ nguyên các thông số mô phỏng mưa và sương mù, bổ sung thêm chuyển động của xe ngược chiều.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Tầm nhìn hạn chế do sương mù và mưa, xe buýt đỗ sát lề, người đi bộ đang ở vị trí trung tâm tầm nhìn của camera hành trình.
- Nhận xét nhãn: Nhãn chính xác, phân định rõ ràng giữa lớp us và person.
- Cần cải thiện kịch bản: Tăng mức độ sương mù (fog lên 30-40) để thử thách khả năng nhận diện vật thể ở khoảng cách xa.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ánh sáng yếu, thời tiết mưa ẩm ướt, xe buýt và xe con đỗ nối đuôi nhau tạo ra chuỗi điểm mù phức tạp.
- Nhận xét nhãn: Box bắt đúng các đối tượng xe và người, các vật thể bị che khuất một phần vẫn được gán nhãn đầy đủ.
- Cần cải thiện kịch bản: Bổ sung thêm tình huống nhiều người đi bộ di chuyển theo nhóm thay vì chỉ có một cá nhân đơn lẻ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khung hình hiển thị rõ nét xe buýt lớn chắn ngang tầm nhìn, người đi bộ xuất hiện từ góc khuất phía trước đầu xe buýt.
- Nhận xét nhãn: Nhãn box ôm sát người đi bộ, không bị lẹm vào phần bóng đổ của xe buýt.
- Cần cải thiện kịch bản: Giữ nguyên kịch bản S-01, có thể tinh chỉnh góc pitch của camera thấp hơn một chút để quan sát rõ hơn phần mặt đường gần đầu xe.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Trời chập tối, mưa nhẹ, xe buýt đỗ bên đường và người đi bộ đang bước sang đường ngay trước mũi xe.
- Nhận xét nhãn: Box gán chuẩn xác, tỷ lệ bao phủ vật thể tốt.
- Cần cải thiện kịch bản: Đa dạng hóa khoảng cách giữa xe buýt và xe của ego-vehicle (từ 8m đến 15m).

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Khung cảnh mô phỏng lúc chập tối với độ sáng thấp, đường ướt mưa, xe buýt đỗ chắn góc nhìn bên phải.
- Nhận xét nhãn: Nhãn us và person khớp hoàn toàn với thực tế hình ảnh, không có lỗi chồng chéo box.
- Cần cải thiện kịch bản: Tăng mật độ giao thông xe hơi chạy ngược chiều để tạo thêm tình huống nhiễu.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Trời mưa và sương mù nhẹ, xe buýt đỗ sát lề trái, người đi bộ băng qua đường ở khoảng cách trung bình.
- Nhận xét nhãn: Box nhận diện người đi bộ rất sắc nét và bám sát biên dạng cơ thể.
- Cần cải thiện kịch bản: Giữ nguyên tham số cấu hình hiện tại.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Ánh sáng chập tối, trời mưa, xe buýt tạo điểm mù lớn che khuất tầm nhìn sang bên đường, người đi bộ xuất hiện thấp thoáng.
- Nhận xét nhãn: Nhãn bắt trọn vẹn đối tượng, xử lý tốt các vùng bị che khuất một phần.
- Cần cải thiện kịch bản: Thêm hiệu ứng đèn chớp hoặc đèn khẩn cấp trên xe buýt để tăng độ nhận diện.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tầm nhìn bị hạn chế bởi điều kiện thời tiết mưa và sương mù, xe buýt đỗ chắn ngang khung hình dashcam.
- Nhận xét nhãn: Các nhãn bounding box được gán đầy đủ cho cả xe buýt và người đi bộ.
- Cần cải thiện kịch bản: Điều chỉnh tốc độ di chuyển của người đi bộ nhanh hơn để mô phỏng tình huống người băng qua đường vội vàng.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Khung cảnh chập tối, mặt đường ướt nước mưa phản chiếu ánh sáng yếu, xe buýt đỗ sát làn đường.
- Nhận xét nhãn: Box nhận diện người đi bộ chính xác, kích thước phù hợp với khoảng cách thực tế.
- Cần cải thiện kịch bản: Thêm các chướng ngại vật khác như thùng rác hoặc vật cản ven đường để tăng tính thực tế.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ánh sáng yếu lúc mặt trời -8°, mưa và sương mù bao phủ, xe buýt đỗ chắn góc nhìn chính của camera.
- Nhận xét nhãn: Nhãn us và person được gán chính xác, không bỏ sót chi tiết nào.
- Cần cải thiện kịch bản: Thay đổi thời điểm trong ngày sang ban đêm hoàn toàn (mặt trời -18°) để kiểm tra giới hạn cảm biến.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trời mưa, tầm nhìn giảm, xe buýt đỗ chiếm phần lớn không gian phía trước, người đi bộ bước ra từ điểm mù.
- Nhận xét nhãn: Bounding box bám sát người đi bộ, xử lý tốt phần bị khuất sau thân xe buýt.
- Cần cải thiện kịch bản: Giữ nguyên cấu hình kịch bản S-01.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Khung cảnh đường phố Town03 lúc chập tối, điều kiện thời tiết mưa ẩm, xe buýt và xe con hiển thị rõ.
- Nhận xét nhãn: Nhãn gán đầy đủ, chất lượng box đạt tiêu chuẩn huấn luyện.
- Cần cải thiện kịch bản: Bổ sung thêm người đi bộ xuất hiện từ cả hai phía trái và phải của xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ánh sáng yếu, mưa và sương mù nhẹ tạo độ mờ cho cảnh vật, xe buýt đỗ sát lề đường.
- Nhận xét nhãn: Nhãn box ôm sát vật thể, phân loại đúng các lớp us và person.
- Cần cải thiện kịch bản: Tăng lượng mưa và độ dày sương mù để kiểm tra độ bền vững của mô hình.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Khung hình trực diện từ camera hành trình, xe buýt đỗ ngang đường, người đi bộ đang bước sang đường sát đầu xe.
- Nhận xét nhãn: Nhãn gán rất chuẩn, box khít với đối tượng người và xe buýt.
- Cần cải thiện kịch bản: Giữ nguyên thiết lập kịch bản S-01 chuẩn.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Trời mưa, ánh sáng chập tối, xe buýt tạo điểm mù lớn, người đi bộ xuất hiện thấp thoáng phía trước.
- Nhận xét nhãn: Box nhận diện người đi bộ tốt, không bị ảnh hưởng bởi bóng râm và điều kiện ánh sáng yếu.
- Cần cải thiện kịch bản: Thêm các phương tiện giao thông khác lưu thông xung quanh xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tầm nhìn hạn chế do mưa và sương mù, xe buýt đỗ chắn làn đường, người đi bộ băng qua đường.
- Nhận xét nhãn: Nhãn đầy đủ và chính xác cho các đối tượng xuất hiện trong khung hình.
- Cần cải thiện kịch bản: Tăng mật độ người đi bộ trên vỉa hè để tạo cảnh nền sinh động hơn.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Khung cảnh chập tối, mặt đường phản chiếu ánh sáng mưa, xe buýt đỗ sát lề đường bên phải.
- Nhận xét nhãn: Box gán chuẩn xác cho cả xe buýt và người đi bộ.
- Cần cải thiện kịch bản: Giữ nguyên các tham số kịch bản hiện tại.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Ánh sáng yếu, thời tiết mưa ẩm, xe buýt đỗ chắn tầm nhìn, người đi bộ đang bước sang đường.
- Nhận xét nhãn: Nhãn nhận diện tốt, bounding box bám sát biên dạng người đi bộ.
- Cần cải thiện kịch bản: Điều chỉnh vị trí camera lệch sang trái một chút để mở rộng góc quan sát điểm mù.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Trời mưa, sương mù nhẹ, xe buýt đỗ ngang đường tạo điểm mù lớn cho xe hành trình.
- Nhận xét nhãn: Nhãn box chính xác, không có hiện tượng sót đối tượng.
- Cần cải thiện kịch bản: Tăng tốc độ di chuyển của người đi bộ để tạo tình huống phanh khẩn cấp.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Khung cảnh chập tối, mưa nhẹ, xe buýt đỗ sát làn đường và người đi bộ xuất hiện phía trước đầu xe.
- Nhận xét nhãn: Nhãn gán đầy đủ, chất lượng box đạt chuẩn.
- Cần cải thiện kịch bản: Giữ nguyên cấu hình kịch bản S-01.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tầm nhìn hạn chế do điều kiện thời tiết xấu, xe buýt đỗ chắn tầm nhìn, người đi bộ bước ra từ điểm mù.
- Nhận xét nhãn: Box nhận diện người đi bộ bám sát vật thể, xử lý tốt phần bị khuất.
- Cần cải thiện kịch bản: Tăng độ tương phản màu sắc trang phục người đi bộ trong điều kiện ánh sáng yếu.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Ánh sáng chập tối, mưa và sương mù bao phủ, xe buýt đỗ chắn góc nhìn chính của camera hành trình.
- Nhận xét nhãn: Nhãn us và person được gán chính xác, box khít với vật thể.
- Cần cải thiện kịch bản: Bổ sung thêm các tình huống xe máy vượt lên từ phía hông xe buýt.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Khung cảnh mô phỏng lúc chập tối, mưa ẩm ướt, xe buýt đỗ chắn ngang đường tạo điểm mù nguy hiểm.
- Nhận xét nhãn: Nhãn gán chuẩn xác, không có lỗi chồng chéo box.
- Cần cải thiện kịch bản: Giữ nguyên thiết lập kịch bản S-01 chuẩn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Khung hình cuối lô review, ánh sáng chập tối, mưa và sương mù nhẹ, xe buýt và người đi bộ hiển thị đúng kịch bản S-01.
- Nhận xét nhãn: Tất cả các đối tượng us, car, person được gán nhãn đầy đủ và chính xác hoàn toàn.
- Cần cải thiện kịch bản: Tổng kết chung toàn bộ lô mô phỏng đạt yêu cầu kịch bản S-01, có thể áp dụng dữ liệu này cho việc huấn luyện mô hình phát hiện điểm mù.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
  1. Ánh sáng chập tối (mặt trời -8°) kết hợp thời tiết mưa và sương mù làm giảm độ tương phản của người đi bộ mặc áo tối màu.
  2. Điểm mù lớn do xe buýt chắn ngang đường đôi khi che khuất hoàn toàn người đi bộ ở những frame đầu tiên, gây khó khăn cho việc phát hiện sớm.
  3. Bề mặt đường ướt mưa phản chiếu ánh sáng mạnh nhưng chưa tạo được hiệu ứng đèn pha chói đặc trưng của điều kiện thực tế ban đêm.
- Tình huống còn thiếu: 
  1. Trẻ em chạy nhanh đột ngột từ sau xe buýt thay vì đi bộ từ từ.
  2. Trời mưa rất to kèm sương mù dày đặc (tầm nhìn dưới 5m) và có xe máy chen lấn xung quanh xe buýt.
- Đề xuất kịch bản cho lần chạy sau: 
  1. Tăng lượng mưa lên mức 70–80, bổ sung hiệu ứng đèn pha đối diện chiếu chói vào camera.
  2. Đa dạng hóa tư thế người đi bộ (chạy, cầm ô, mang vác đồ) và tăng mật độ phương tiện xe hai bánh đặc trưng giao thông Việt Nam.
