# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh tối, ánh sáng chủ yếu từ đèn đường; trời âm u. Không thấy mưa rơi, mặt đường khô và không có phản chiếu nước. Có một xe buýt chắn ngang đường và một người đi bộ băng qua phía trước xe. Không thấy xe con. Xe buýt quá lớn, chiếm gần hết chiều ngang ảnh; tỷ lệ xe bus méo, phần đầu xe lớn bất thường. So với S-01: đúng bố cục xe buýt chắn tầm nhìn và người băng qua, nhưng thiếu dấu hiệu mưa, xe con và cảm giác đường ướt. Một ảnh không xác nhận được thông số mô phỏng hay chuyển động.
- Nhận xét nhãn: Nhãn bus khớp xe buýt; box bao xe khá sát, mask phủ thân xe nhưng có thể gồm vùng gương/viền. Nhãn person khớp người đi bộ; box và mask sát dáng người, chân còn thấy rõ. Visibility 1.00 hợp lý trong ảnh này. Đã gán nhãn các vật thể mục tiêu nhìn thấy.
- Cần cải thiện kịch bản: Tăng rain lên khoảng 65–75, giữ đường có vũng nước và phản chiếu rõ; giảm ánh sáng môi trường nhưng vẫn nhận diện được người. Thêm xe con phía trước. Cho người băng qua từ vùng khuất sau đầu hoặc đuôi xe buýt, giữ một số frame lộ rõ. Giảm độ chiếm khung của xe buýt hoặc tăng khoảng cách; kiểm tra lại model để tránh méo tỷ lệ.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bãi đỗ/đường nội bộ sáng hơn cảnh đêm mưa; xe buýt chắn ngang gần toàn khung, người đi bộ ở trước xe. Mặt đường không có dấu hiệu mưa rõ. Cột lớn tiền cảnh che một phần xe, nhưng người vẫn thấy rõ. S-01 đúng về xe buýt và người băng qua; sai về mưa, xe con và cảm giác giao thông thật.
- Nhận xét nhãn: Bus có box và mask tương đối sát phần xe nhìn thấy; người có box/mask ôm thân và chân khá tốt, visibility 1.00 phù hợp. Không thấy xe con để đánh giá nhãn. Nên kiểm tra phần xe bị cột che có được mask giới hạn đúng theo vùng nhìn thấy không.
- Cần cải thiện kịch bản: Tăng rain lên 65–75 và wetness lên khoảng 70 để có vệt nước/phản chiếu; chuyển bus khỏi tư thế đỗ ngang hoàn toàn, tạo tình huống cắt ngang đường. Thêm một xe con phía trước hoặc bên kia bus. Giữ vật cản tiền cảnh nhưng không để chiếm quá nhiều ảnh.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh bãi đỗ trong khu đô thị, ánh sáng nhân tạo mạnh, mặt đường khô. Bus nằm ngang và người đi bộ lộ rõ giữa ảnh; bố cục giống xe đỗ chắn đường hơn là tình huống bất ngờ. S-01 khớp hai vật thể chính nhưng thiếu mưa, xe con và mức che khuất.
- Nhận xét nhãn: Box và mask bus phủ sát thân xe; box/mask person ôm đúng dáng, visibility 1.00 phù hợp. Không thấy vật thể mục tiêu nào bị bỏ sót rõ ràng. Bus chiếm diện tích lớn, làm giảm đa dạng kích thước vật thể.
- Cần cải thiện kịch bản: Tăng rain lên 65–75, wetness khoảng 70; giảm đèn nền và tạo phản xạ đèn trên đường. Dịch camera về vị trí dashcam trên xe, thêm xe con phía trước. Đặt người vừa ló ra từ sau bus thay vì đứng hoàn toàn lộ thiên.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Hầm/bãi xe tối, đèn trần sáng gắt cục bộ; cột bê tông che phần lớn người và một phần bus. Đường có vẻ khô, không thấy mưa. Bố cục có che khuất nhưng là cột hầm, không phải người khuất sau xe buýt như S-01.
- Nhận xét nhãn: Mask bus cần bám phần xe thực sự nhìn thấy, không tô qua cột; box bus hiện có thể bao cả vùng bị cột che. Người bị cột che nhiều nhưng overlay vẫn ghi visibility 1.00; cần rà lại visibility và phần mask sau cột. Giữ mẫu che khuất nếu mask chỉ gồm pixel nhìn thấy; nếu nhãn lấy toàn thân ẩn thì sửa.
- Cần cải thiện kịch bản: Đưa vật che khuất về phía bus để người ló ra từ sau bus; rain 65–75, wetness khoảng 70. Tránh cột che gần hết người. Giảm chênh lệch sáng giữa đèn trần và vùng tối.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đường đô thị lúc chạng vạng/đêm, bus cắt ngang vạch qua đường; có người đi bộ và xe con nhỏ ở xa. Mặt đường tối, chưa thấy mưa rơi; phản chiếu nước yếu. Tình huống gần S-01 nhất trong nhóm: có bus, người và xe con, nhưng người chưa bị khuất đáng kể.
- Nhận xét nhãn: Bus và person có box/mask sát vật thể. Xe con ở xa rất nhỏ; overlay có thêm box xe với visibility thấp, cần xem mask có phân biệt được khỏi nền. Xe có visibility 0 hoặc gần 0 nên lọc khỏi tập train chính; giữ trong metadata để audit hoặc giữ nếu mục tiêu là mẫu bị che khuất cực mạnh.
- Cần cải thiện kịch bản: Tăng rain lên 65–75 và wetness lên 70–80 để đường ướt thấy rõ. Tăng kích thước xe con trong ảnh bằng cách đặt gần hơn hoặc chọn frame khác. Tạo chuỗi frame người vừa ló sau bus, gồm cả mức visibility trung bình và cao.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường dưới cầu/hầm có ánh sáng vàng, bus chiếm gần hết khung và người đi bộ sát thân xe. Mặt đường sáng nhưng không thấy mưa rõ. Xe con rất nhỏ ở xa. S-01 đúng xe buýt và người băng qua; mưa và độ nguy hiểm chưa thể hiện rõ.
- Nhận xét nhãn: Box/mask bus và person nhìn chung khớp. Xe con xa có box nhưng visibility thấp; xác nhận mask không phủ nhầm vùng nền. Nếu phần xe nhìn thấy gần như bằng không, không dùng làm mẫu dương trong train; giữ annotation để truy vết occlusion.
- Cần cải thiện kịch bản: Tăng rain lên 65–75, wetness khoảng 70 và làm vệt phản chiếu có hướng theo đèn. Đặt xe con gần hơn, tránh bị bus che gần hết. Dịch người ra khỏi sát thân xe để thể hiện rõ quỹ đạo băng qua.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Cảnh đêm trong đường hẹp, bus chắn ngang; người đi bộ bị vùng tối/vật cản che một phần. Đèn nhân tạo sáng, mặt đường tối và không có dấu hiệu mưa rõ. Bối cảnh hẹp tạo cảm giác thiếu tự nhiên khi bus chắn kín lối. S-01 đúng vật thể chính, chưa rõ mưa và thiếu xe con nổi bật.
- Nhận xét nhãn: Bus mask nên dừng ở đường biên vật cản; người bị che nhưng overlay để visibility 1.00, cần kiểm tra. Giữ người nếu phần nhìn thấy đủ nhận diện và mask chỉ theo phần nhìn thấy; nếu gần như chìm trong bóng tối, loại khỏi tập train chính hoặc đánh dấu low visibility.
- Cần cải thiện kịch bản: Tăng rain 65–75 và wetness 70; thêm ánh phản chiếu trên mặt đường. Cho bus chắn một phần làn, không bị kẹt cứng qua toàn đường. Tạo người ló ra bên cạnh bus, tránh để bóng tối xóa mất đường viền.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Đường đô thị ban đêm, bus ngang đường; có người gần đầu bus và một người khác ở xa trên vỉa hè. Đèn đường rõ, không thấy mưa rơi; mặt đường khô hoặc chỉ phản sáng nhẹ. Bus chắn đường đúng S-01, nhưng người ở xa không rõ là người băng qua.
- Nhận xét nhãn: Person gần bus có box/mask hợp lý. Người ở xa cũng có nhãn, phù hợp nếu mục tiêu là mọi person; visibility thấp do kích thước nhỏ nên cân nhắc lọc khỏi train chính. Bus mask sát thân xe. Không thấy xe con.
- Cần cải thiện kịch bản: Tăng rain lên 65–75, wetness khoảng 70; thêm xe con phía trước. Đặt người thứ hai ở vị trí đang bước qua đường, không đứng yên trên vỉa hè. Giữ người nhỏ chỉ khi cần bổ sung mẫu xa và annotation còn đáng tin.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường đô thị đêm, bus cắt ngang; người đứng trước thân xe và xe con nhỏ lộ một phần ở mép ảnh. Đèn đường có sương/halo nhẹ, mặt đường có phản sáng nhưng mưa không rõ. S-01 đúng xe buýt, người và có xe con; mức che khuất người thấp.
- Nhận xét nhãn: Nhãn bus và person sát vật. Xe con bị bus che mạnh; overlay có box visibility thấp, cần giữ chỉ khi mask đúng phần xe nhìn thấy. Không dùng đối tượng visibility 0 làm mẫu dương. Kiểm tra mép box xe con có tràn sang nền hay không.
- Cần cải thiện kịch bản: Tăng rain lên 65–75 và wetness 70–80 để phản chiếu không chỉ giống ánh sáng sương. Đưa xe con ra khỏi vùng bị bus che gần hoàn toàn. Tạo thêm frame người vừa xuất hiện từ sau bus.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường đô thị/đoạn dưới cầu, ánh sáng vàng mạnh; bus chắn ngang và người ở gần đầu xe. Có xe con nhỏ ở xa. Đường sáng bóng nhưng không thấy mưa rơi; xe buýt vẫn lớn bất thường so với bối cảnh. S-01 có đủ nhóm vật thể nhưng thiếu bằng chứng thời tiết mưa.
- Nhận xét nhãn: Bus và person box/mask bám khá sát. Xe con ở xa nhỏ, visibility thấp; giữ cho kiểm tra nhãn nhưng lọc khỏi tập train chính nếu không còn đủ pixel. Không thấy đối tượng person nào thiếu nhãn rõ ràng.
- Cần cải thiện kịch bản: Tăng rain 65–75, wetness khoảng 70 và thêm hạt mưa/giọt nước trên kính. Dịch bus xa camera hơn hoặc sửa scale. Đặt xe con ở vị trí dễ quan sát hơn; để người băng qua từ phía sau bus.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Bãi đỗ/khu phố ban đêm có đèn vàng, bus chiếm phần lớn khung; người đi bộ gần phía trước xe. Đường khô, không thấy mưa. Một phần bus ở gần mép/cột tạo che khuất nhưng không mô phỏng người khuất sau bus rõ. S-01 đúng bus và person, chưa đạt thời tiết và xe con.
- Nhận xét nhãn: Bus mask phủ đúng xe nhìn thấy; person box/mask rõ, visibility 1.00 hợp lý. Nếu có phần xe bị cột che, mask nên loại phần khuất. Không thấy nhãn xe con.
- Cần cải thiện kịch bản: Rain 65–75, wetness 70–80; thêm xe con trước bus. Đặt người ở mép bus để chỉ một phần cơ thể lộ ra, nhưng giữ đủ pixel nhìn thấy. Giảm kích thước bus trong khung.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Hầm xe tối, cột lớn che phần bus và che gần hết người. Đèn trần sáng cục bộ; mặt đường tối, không thấy mưa. Có che khuất mạnh nhưng nguyên nhân là cột, không phải bus như S-01. Bus lệch khỏi tình huống đường công cộng.
- Nhận xét nhãn: Bus có visibility khoảng 0.86; box/mask nhìn chung khớp phần xe nhìn thấy, cần bảo đảm mask không vẽ xuyên qua cột. Person được ghi visibility 1.00 dù thân bị cột che nhiều; giá trị này đáng nghi, cần tính lại theo phần nhìn thấy. Giữ nếu còn đủ thân người nhận diện; nếu không, gắn cờ hoặc lọc.
- Cần cải thiện kịch bản: Thay cột che bằng thân bus để tạo đúng occlusion S-01. Tăng rain lên 65–75 và wetness khoảng 70. Giảm vùng tối tuyệt đối và đặt người ở vị trí có tương phản đủ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường hẹp ban đêm, bus chắn ngang sát tường; một người bị khuất mạnh gần đuôi xe. Đèn xe/đèn đường tạo vùng sáng nhỏ, phần còn lại tối; không thấy mưa rõ. Đây là mẫu che khuất tốt nhưng không giống xe buýt cắt ngang ở đường rộng theo S-01.
- Nhận xét nhãn: Bus mask/box cần theo phần nhìn thấy, visibility thấp hơn mẫu bus lộ hoàn toàn. Person gần vùng tối khó thấy; overlay ghi visibility 1.00 nên cần kiểm tra. Giữ người nếu pixel nhìn thấy đủ rõ và mask không bao phần bị che; nếu không, lọc khỏi train chính.
- Cần cải thiện kịch bản: Cho người ló từ sau bus thay vì sát tường; rain 65–75, wetness 70. Tăng chiếu sáng vừa đủ để thấy silhouette. Tránh để đèn xe tạo đốm sáng che mất nhãn.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đường đêm dưới cầu, bus chắn ngang; một người băng qua và một xe con rất nhỏ bị bus che gần hết. Đèn vàng và nền tối; mặt đường phản sáng nhẹ nhưng mưa không rõ. S-01 đúng bố cục chính, có xe con nhưng xe quá khó nhận diện.
- Nhận xét nhãn: Bus/person mask bám vật thể. Xe con có visibility gần 0, nhãn không đủ hữu ích để train phát hiện; loại khỏi train chính hoặc giữ riêng làm nhãn occlusion có kiểm duyệt. Không coi xe visibility 0 là vật thể nhìn thấy.
- Cần cải thiện kịch bản: Đặt xe con gần hơn và lệch khỏi bus để visibility đạt tối thiểu khoảng 0.3. Tăng rain 65–75, wetness 70–80. Tạo thêm frame xe và người lộ rõ để cân bằng mẫu che khuất.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đường phố ban đêm có đèn đường và nhà hai bên; bus chắn ngang, người đi bộ gần thân xe. Đường khô, không thấy mưa. Bối cảnh đô thị hợp lý hơn hầm xe nhưng bus đặt ngang kín đường. S-01 đúng vật thể, sai thời tiết và mức che khuất.
- Nhận xét nhãn: Bus và person có box/mask sát vật, visibility cao phù hợp phần nhìn thấy. Không có xe con rõ trong overlay/ảnh. Không thấy mục tiêu khác bị bỏ nhãn.
- Cần cải thiện kịch bản: Rain 65–75, wetness khoảng 70, thêm phản chiếu từ đèn đường. Thêm xe con ở trước bus. Di chuyển người để có frame bị bus che một phần và frame băng qua rõ.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Cảnh đêm trên đường rộng, đèn đường và ánh sáng nhà rõ; bus chiếm phần lớn khung, người đi bộ ở trước xe. Có phản sáng trên đường nhưng không thấy mưa rơi rõ. S-01 đúng bus/person, chưa thấy xe con và che khuất còn ít.
- Nhận xét nhãn: Box/mask bus và person ôm vật thể, visibility gần 1.00 hợp lý. Bus lớn nên kiểm tra box có ăn thừa vào gương hoặc bóng đổ. Không thấy vật thể mục tiêu thiếu nhãn.
- Cần cải thiện kịch bản: Tăng rain lên 65–75, wetness 70–80; giữ phản chiếu nhưng bổ sung mưa nhìn thấy được. Lùi bus xa camera, thêm xe con phía trước và tạo người ló sau bus.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường ban đêm, bus chắn ngang ở gần tường; có người băng qua và xe con nhỏ ở xa. Đèn pha/đèn đường tạo vùng sáng mạnh, mặt đường phản chiếu nhưng mưa không rõ. S-01 tương đối đúng, song xe con quá nhỏ và bus chắn gần kín làn.
- Nhận xét nhãn: Bus/person có box và mask khá sát. Xe con visibility thấp, chỉ giữ làm mẫu phụ nếu còn đủ pixel phân biệt; bỏ khỏi tập train chính khi mask chỉ còn dải nhỏ. Kiểm tra mask bus không tràn sang ánh sáng phản chiếu.
- Cần cải thiện kịch bản: Đưa xe con gần hơn, tăng rain 65–75 và wetness 70. Đặt bus cách camera 10–12 m theo kịch bản, tránh áp sát tường. Cho người xuất hiện từ phía sau bus.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố đêm, bus chắn ngang; người đi bộ và một xe con nhỏ ở xa. Có đèn đường và phản sáng nhẹ; mưa rơi không rõ. S-01 có đủ bus, person, car nhưng xe con chưa nổi bật và người chưa bị khuất đáng kể.
- Nhận xét nhãn: Bus/person box và mask nhìn chung sát. Xe con visibility rất thấp hoặc bằng 0; không nên giữ làm mẫu dương train. Giữ metadata để ghi nhận vật thể bị che, sau đó lọc theo ngưỡng visibility đã thống nhất.
- Cần cải thiện kịch bản: Dịch xe con đến vùng hở, cách bus đủ để visibility trên 0.3. Tăng rain 65–75 và wetness khoảng 70. Tạo frame người bị che một phần bởi bus, không bởi vật khác.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Đường đêm hẹp, xe buýt chắn ngang và người đi bộ gần đầu xe. Ánh sáng yếu, bóng đổ lớn; mặt đường tối, không thấy mưa. Cảnh có che khuất nhưng thiếu xe con và cảm giác mưa của S-01.
- Nhận xét nhãn: Box/mask bus và person cần đối chiếu kỹ vùng tối; nếu người vẫn thấy rõ như overlay thì giữ, visibility 1.00 chỉ hợp lý khi không bị che. Không thấy xe con để đánh giá.
- Cần cải thiện kịch bản: Tăng rain 65–75, wetness 70; thêm xe con phía trước. Giảm bóng tối che mất đường viền người.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đường đêm có tường và đèn đường; bus chắn ngang, người đứng trước bus, xe con nhỏ ở xa. Ánh sáng cục bộ mạnh, mặt đường phản sáng nhẹ nhưng không thấy mưa. S-01 đúng nhóm vật thể, xe con nhỏ và người chưa bị che nhiều.
- Nhận xét nhãn: Bus/person box và mask sát. Xe con có visibility thấp; nếu chỉ còn một phần nhỏ thì loại khỏi train chính, nhưng có thể giữ trong tập kiểm thử occlusion. Không thấy mục tiêu rõ nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng rain 65–75, wetness 70–80. Đưa xe con vào vùng quan sát rõ, thêm vệt nước và giọt mưa. Tạo frame người vừa ló sau bus thay vì đứng trọn vẹn trước thân xe.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Cảnh đêm dưới cầu/đường đô thị, bus cắt ngang; người đi bộ ở trước xe và xe con nhỏ ở mép ảnh. Đèn vàng và phản sáng làm đường trông ẩm, nhưng không thấy mưa rõ. S-01 gần đạt về vật thể, chưa đạt thời tiết; người lộ rõ.
- Nhận xét nhãn: Bus/person có box/mask sát vật. Xe con visibility thấp do nằm sát mép và bị che; kiểm tra box có nằm đúng phần xe, không tràn ra ngoài. Nếu visibility gần 0 thì lọc khỏi train chính.
- Cần cải thiện kịch bản: Tăng rain 65–75, wetness 70; đặt xe con sâu hơn trong khung và tránh bus che gần hết. Bổ sung frame người bị che vừa phải để có giá trị cho bài toán.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Hầm/bãi xe tối, bus lộ một phần sau cột lớn; người đi bộ không thấy rõ hoặc bị cột che gần hết. Ánh đèn trần tạo vùng sáng cục bộ; không thấy mưa. Mẫu này lệch S-01 vì vật cản chính là cột và không có người băng qua rõ.
- Nhận xét nhãn: Rà lại overlay: không gán person khi người không nhìn thấy đủ pixel; box/mask bus chỉ phủ phần bus nhìn thấy, không đi xuyên qua cột. Loại frame nếu người mục tiêu bị che hoàn toàn hoặc nhãn không thể xác nhận.
- Cần cải thiện kịch bản: Dùng bus làm vật che, cho người xuất hiện ở mép xe. Tăng rain 65–75 và wetness 70; giảm vùng tối sâu. Tránh vật thể tiền cảnh che mất chủ thể chính.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bãi đỗ/khu dân cư về đêm, bus chắn ngang đường; người đi bộ trước thân xe. Đèn vàng sáng, mặt đường có phản quang nhẹ nhưng không thấy mưa. Bus quá nổi và chiếm phần lớn ảnh; xe con không rõ. S-01 đúng bố cục vật thể nhưng thiếu mưa và giao thông tự nhiên.
- Nhận xét nhãn: Box/mask bus và person bám sát vật thể, visibility cao phù hợp. Không thấy xe con rõ để kiểm tra thiếu nhãn. Kiểm tra mask bus ở bánh xe và gương, tránh lấy cả bóng đổ.
- Cần cải thiện kịch bản: Tăng rain 65–75, wetness 70–80; giảm độ chiếm khung bus và thêm xe con. Cho người cắt ngang từ phía sau bus thay vì đứng hoàn toàn lộ thiên.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Đường/hầm ban đêm rất tối, bus và người chỉ hiện một phần dưới ánh đèn. Mặt đường tối, không thấy mưa. Che khuất và thiếu sáng làm mẫu khó dùng; bối cảnh không thể hiện rõ người băng qua trước xe buýt như S-01.
- Nhận xét nhãn: Kiểm tra bus/person mask trên ảnh gốc, không dựa riêng overlay; vùng khuất không được tính là pixel nhìn thấy. Giữ nếu chủ thể còn đủ nét và visibility được tính đúng; lọc nếu người gần như hòa vào nền hoặc bị che quá nhiều.
- Cần cải thiện kịch bản: Tăng rain lên 65–75 nhưng giữ exposure đủ nhận diện; tăng wetness lên 70. Đặt người ở vùng sáng vừa phải cạnh bus, tạo occlusion một phần thay vì tối hoàn toàn.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đường phố đêm dưới cầu, bus chắn ngang và người ở sát cạnh xe; ánh sáng vàng, đường có phản sáng nhưng không thấy mưa rõ. Không thấy xe con nổi bật. S-01 đúng xe buýt/người, thiếu điều kiện mưa và tương tác xe khác.
- Nhận xét nhãn: Bus/person box và mask có vẻ sát vật thể. Visibility person cao nếu toàn thân còn rõ; kiểm tra phần chân sát bóng xe. Không thấy xe con để đánh giá annotation.
- Cần cải thiện kịch bản: Rain 65–75, wetness 70–80; thêm xe con cách bus một khoảng để giữ visibility trên 0.3. Cho người đi từ vùng khuất sau bus, thêm frame cận và xa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường đêm đô thị, bus chắn gần kín làn; người đi bộ lộ rõ phía trước. Đèn đường và mặt đường phản sáng nhẹ, mưa rơi không rõ. S-01 đúng hai vật thể chính nhưng người chưa bị khuất và xe con vắng.
- Nhận xét nhãn: Box/mask bus và person sát vật thể; visibility cao hợp lý. Không thấy xe con hoặc mục tiêu nào khác bị bỏ nhãn. Kiểm tra mask bus không gồm bóng đổ trên đường.
- Cần cải thiện kịch bản: Tăng rain 65–75 và wetness 70; thêm xe con phía trước bus. Tạo một nhánh người băng qua sau bus và một nhánh lộ rõ để giữ đa dạng visibility.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Hầm/đường dưới cầu tối, bus chắn ngang; người ở vùng bóng tối và bị che một phần. Đường không có dấu hiệu mưa rõ. Mẫu có occlusion nhưng cảnh tối và vật cản không đúng trọng tâm S-01.
- Nhận xét nhãn: Xác nhận person còn nhìn thấy trên ảnh RGB trước khi giữ nhãn; visibility không nên là 1.00 nếu bị che hoặc chìm trong bóng. Mask bus dừng tại cột/tường. Lọc nếu người không còn đủ pixel để nhận diện.
- Cần cải thiện kịch bản: Đưa người ló ra từ sau bus, không để cột che; tăng rain 65–75, wetness khoảng 70. Nâng sáng vùng chủ thể vừa đủ, vẫn giữ cảnh đêm.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố ban đêm có nhà và đèn đường; bus nằm ngang giữa đường, người băng qua gần bus. Mặt đường có phản sáng nhẹ nhưng không thấy mưa rơi. S-01 đúng bố cục, thiếu mưa rõ và xe con.
- Nhận xét nhãn: Bus/person có box và mask bám sát, visibility cao hợp lý. Không thấy xe con để đánh giá nhãn. Không có vật thể mục tiêu rõ nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng rain 65–75, wetness 70–80; thêm xe con trước bus và phản chiếu đèn. Đổi vị trí người để có các mức che khuất khác nhau, không lặp một tư thế.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đường dưới cầu/hầm, bus chắn ngang và người đi bộ sát thân xe. Đèn công trình sáng vàng; mặt đường sáng nhưng mưa không rõ. Bus chiếm khung lớn, xe con không nổi bật. S-01 đúng bus/person nhưng thiếu mưa, xe con và che khuất có chủ đích.
- Nhận xét nhãn: Bus/person box và mask nhìn chung sát. Rà lại vùng bánh xe và chân người vì ánh sáng mạnh làm biên mờ. Không kết luận có xe con nếu ảnh không nhìn thấy rõ.
- Cần cải thiện kịch bản: Giảm kích thước bus trong khung; rain 65–75, wetness 70. Thêm xe con ở vùng quan sát được. Cho người băng qua từ sau bus, giữ silhouette không chìm trong nền.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Giao lộ đô thị ban đêm, bus chắn ngang; người đi bộ ở trước bus và xe con nhỏ ở xa. Đèn giao thông/đèn đường tạo phản quang, mặt đường hơi bóng nhưng mưa không rõ. Đây là bố cục gần S-01, song bus chắn phần lớn giao lộ và người lộ rõ.
- Nhận xét nhãn: Bus và person có box/mask khá sát. Xe con nhỏ ở xa có visibility thấp; giữ trong tập phụ nếu mask còn chính xác, không dùng làm mẫu dương chính nếu bị che gần hết. Kiểm tra mọi người đi bộ ở xa có nhãn đầy đủ.
- Cần cải thiện kịch bản: Tăng rain 65–75 và wetness 70–80; đưa xe con gần hơn để visibility trên 0.3. Giảm số cảnh bus chắn ngang hoàn toàn; thêm frame xe buýt cách camera 10–12 m và người vừa ló ra.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: Mưa không hiện rõ dù S-01 yêu cầu mưa; xe buýt thường chiếm gần hết ảnh và chắn ngang đường thiếu tự nhiên; visibility của người/xe bị che chưa nhất quán với phần thực sự nhìn thấy.
- Tình huống còn thiếu: Mặt đường ướt rõ, hạt mưa/giọt nước, xe con đủ lớn để nhận diện, nhiều mức người khuất sau bus, góc nhìn dashcam và đa dạng vị trí/độ xa.
- Đề xuất kịch bản cho lần chạy sau: Tăng rain lên 65–75 và wetness 70–80; giữ trời tối nhưng tăng sáng chủ thể bằng đèn xe/đèn đường; đặt bus cách xe 10–12 m và chắn một phần làn; thêm xe con phía trước; sinh chuỗi frame người ló từ sau bus với visibility thấp, trung bình và cao. Lọc khỏi tập train chính các đối tượng visibility gần 0, nhưng giữ metadata để audit occlusion.
