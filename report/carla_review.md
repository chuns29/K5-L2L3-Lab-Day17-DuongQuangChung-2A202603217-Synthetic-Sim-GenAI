# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm ngang giữa đường, người ở bên phải tâm ảnh và lộ toàn thân; nền trời tối, mặt đường phản sáng nhưng hạt mưa không rõ. Đúng bố cục xe chắn đường của S-01, chưa thể hiện người vừa ló ra sau xe.
- Nhận xét nhãn: Giữ bus #1 (visibility 0,986) và person #3 (1,000); box ôm phần nhìn thấy, mask người tách khỏi thân xe. Không thấy đối tượng đủ rõ nào bị bỏ sót.
- Cần cải thiện kịch bản: Giữ góc này làm mẫu dễ; thêm frame người ở mép đầu xe với visibility 0,3–0,6 và tăng hiệu ứng mưa để phân biệt với đường chỉ bị ướt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cây tiền cảnh che một phần phía trái xe buýt; người đã sang gần đầu xe bên phải. Đèn đường tạo quầng và mặt đường ướt, nhưng xe nằm sát tường bên phải, bố trí chặn đường khá gượng.
- Nhận xét nhãn: Bus #1 visibility 0,938: mask loại phần cây che, box vẫn bao các phần xe còn thấy. Person #3 đủ đầu và chân, giữ cả hai; không gán cây vào lớp mục tiêu.
- Cần cải thiện kịch bản: Dịch xe buýt xa tường, kiểm tra va chạm với cây/lề; chụp thêm lúc người chưa vượt khỏi đầu xe và giảm quầng sáng nếu làm mất chi tiết.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh giao lộ có nhiều cột đèn, xe buýt chắn ngang và người gần vạch vàng giữa đường. Người rõ nhưng đường khá vắng, mưa khó nhận ra; mới đáp ứng một phần S-01.
- Nhận xét nhãn: Hai nhãn bus #1 và person #3 (0,999) bám hình vật thể; box người không kéo rộng sang bánh xe. Không có car nhìn rõ để bắt buộc thêm nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con ở vùng không bị bus che hết; thay thời điểm lấy frame để có cả người mới xuất hiện và người đã băng qua.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Người ở phía trái xe, gần bánh sau và sát lề có cây; một ô tô đỏ xuất hiện trên đường nhánh bên phải. Đèn đường sáng, đường ướt; cây che một phần xe, người vẫn rõ toàn thân.
- Nhận xét nhãn: Giữ bus #1 (0,926), person #3 và car #16 (129×39 px, visibility 1,000). Mask bus tránh thân cây; box ô tô chỉ bao chiếc xe đỏ, không bao vệt đèn trên đường.
- Cần cải thiện kịch bản: Dịch đường đi của người từ lề vào làn xe và lấy thêm frame giữa đường; đổi vị trí cây/camera để có nhiều mức che khuất thay vì lặp cảnh sát lề.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất lớn, đuôi gần sát mép trái; người ở giữa đường, nền có nhiều chậu hoa. Góc gần tăng độ rõ nhưng xe có cảm giác nhấc bánh khỏi mặt đường, cần kiểm tra vị trí đặt xe.
- Nhận xét nhãn: Giữ bus #1 và person #3; car #4 chỉ là dải 77×5 px, visibility 0,012 dưới thân xe, nên lọc khỏi tập phát hiện thông thường. Không mở box thành toàn chiếc car đang bị che.
- Cần cải thiện kịch bản: Kiểm tra cao độ spawn và cho vật lý ổn định trước khi chụp; lùi camera hoặc tăng khoảng cách xe để cân bằng kích thước vật và cảnh nền.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt ngang đường cong trước nhà tường trắng mái đỏ; người ở nửa phải, nhìn đủ đầu và chân. Đường có phản xạ, trời tối nhưng không thấy mưa rõ; ít giao thông trong khung.
- Nhận xét nhãn: Giữ bus #1 (0,985) và person #3 (1,000); mask và box người phân biệt được với thân xe. Không coi các phần nhà nhìn qua kính là car/person cần thêm.
- Cần cải thiện kịch bản: Thêm một xe con ở đường cong và đa dạng người đi bộ; lấy frame người vừa rời mép xe buýt, đồng thời tăng độ thể hiện của mưa ngoài trời.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe con tối màu nằm bên trái và bị cắt bởi mép ảnh; người chính ở giữa trước xe buýt. Có thêm phần xe lộ dưới gầm bus, hữu ích cho ca che khuất nhưng hình dạng rất ít.
- Nhận xét nhãn: Giữ bus, person và car #12 (207×71 px, visibility 0,935); ghi nhận car #12 bị cắt biên ảnh. Car #7 chỉ 82×18 px, visibility 0,183: nên lọc khỏi tập thường hoặc tách vào nhóm che khuất nặng.
- Cần cải thiện kịch bản: Điều chỉnh camera để có cả phiên bản car nằm trọn ảnh; đổi khoảng cách hai xe để phần car sau bus lộ rõ hơn, tối thiểu khoảng 20 px mỗi chiều.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm/công trình có mái che, xe buýt chắn ngang lối hẹp, người ở nửa trái. Nền gạch và đèn trần rất sáng; không dùng ảnh này làm bằng chứng mưa ngoài trời đạt S-01.
- Nhận xét nhãn: Bus và person có mask sát phần thấy, giữ lại. Car #2 chỉ 38×9 px, visibility 0,031 ở dưới phía trái xe buýt, nên lọc; phần cột hầm không thuộc bus.
- Cần cải thiện kịch bản: Giữ như nhóm hầm bổ sung, nhưng bổ sung cảnh ngoài trời để kiểm tra mưa; kiểm tra độ rộng lối và va chạm bus với tường trước khi xuất ảnh.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chếch nhẹ trước dãy nhà trắng, người ở phía phải tâm ảnh. Đường phản sáng, mật độ thấp; bánh xe có cảm giác nổi, bố cục vẫn là người rõ toàn thân trước bus.
- Nhận xét nhãn: Giữ bus #1 (0,988) và person #3 (1,000). Box bus gồm gương, box người bao đủ chân; không thấy thiếu vật thuộc ba lớp đủ rõ ở nền.
- Cần cải thiện kịch bản: Kiểm tra tiếp xúc lốp–mặt đường và cao độ xe; thêm lưu lượng ở giao lộ, tránh chỉ có bus và một người trong hầu hết frame.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong trong khu dân cư, người ở nửa trái gần bánh sau xe buýt. Nền tối, phản xạ mưa yếu; xe chắn ngang khúc cua nhưng chưa có ca người bị xe che.
- Nhận xét nhãn: Bus #1 visibility 0,980 và person #3 1,000 đều giữ. Mask người tách với bánh xe ngay phía sau; không cần thêm nhãn cho cây hoặc nhà.
- Cần cải thiện kịch bản: Thay hướng đi và tốc độ người ở khúc cua, chụp cả hai hướng băng qua; thêm frame có xe con ở đoạn cong và mức mưa nhìn thấy rõ hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Người nằm gần trung tâm, xe buýt chiếm phần lớn chiều ngang; bên phải là tường gạch và cột đèn. Mặt đường có các mảng phản sáng khá đều, cảnh ít vật thể và người không bị che.
- Nhận xét nhãn: Giữ bus #1 (0,989) và person #3 (38×115 px, visibility 1,000). Người nhỏ hơn ở các góc gần nhưng vẫn đủ kích thước để giữ, mask không dính cột đèn.
- Cần cải thiện kịch bản: Tăng đa dạng khoảng cách camera và ánh sáng, thêm xe ở hậu cảnh; thay nhân vật/trang phục để tránh lệ thuộc hình mẫu người đang lặp lại.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt gần camera, phần trái sát mép ảnh; người băng qua ở nửa trái trước bánh sau. Nền chung cư và đường vắng, ánh sáng đủ nhưng mưa không nổi bật.
- Nhận xét nhãn: Giữ bus #1 (0,978) và person #3 (52×146 px, 1,000); mask người tách đúng khỏi bánh xe. Chưa thấy đối tượng mục tiêu rõ nào thiếu nhãn.
- Cần cải thiện kịch bản: Lùi bus để còn khoảng trống hai bên; lấy thêm frame người ở đầu xe, bổ sung một xe con không bị che hoàn toàn để có tương tác ba lớp.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt sát tường phải có vùng đèn chiếu trắng mạnh; người ở giữa, một phần ô tô lộ bên trái. Mặt đường ướt nhưng bố trí xe gần tường cần kiểm tra tính hợp lý.
- Nhận xét nhãn: Giữ bus, person và car #17 (23×29 px, visibility 0,265) như ca che khuất khó vì còn đạt khoảng 20 px mỗi chiều; rà kỹ ở ảnh gốc. Lọc car #2 dạng dải 80×6 px, visibility 0,028.
- Cần cải thiện kịch bản: Dịch bus xa tường, giảm cháy sáng trên tường; tăng phần car #17 lộ ra và thêm frame người chỉ hiện nửa thân từ sau đầu xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người ở nửa trái, xe đỏ phía phải bị cắt bởi mép ảnh. Đường ướt, có ánh đèn hắt từ tường; cảnh có tương tác thêm xe nhưng người chính vẫn nhìn thấy hoàn toàn.
- Nhận xét nhãn: Giữ bus, person và car #14 (181×59 px, visibility 0,968). Box car kết thúc ở biên phải x=960 là phù hợp ảnh bị cắt; không kéo box ra ngoài khung.
- Cần cải thiện kịch bản: Đổi vị trí camera để có phiên bản xe đỏ trọn khung và phiên bản cắt biên; đa dạng khoảng cách người với đầu xe thay vì chỉ lặp vị trí trước thân bus.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người đã đến gần đầu xe buýt bên phải, cạnh vỉa hè và tường; phía trái có cây và đảo lề. Mặt đường ướt nhưng còn ít bằng chứng về mưa đang rơi.
- Nhận xét nhãn: Giữ bus #1 (0,981) và person #3 (0,999). Người sát bánh trước nhưng mask vẫn tách được; không suy ra bị che chỉ vì hai box giao nhau.
- Cần cải thiện kịch bản: Lấy thêm frame sớm hơn khi người còn sau đầu xe và frame muộn khi đã lên lề; thay khoảng cách camera để không chỉ có một kích thước người.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người: người chính cạnh bánh trước và một người áo xanh trên vỉa hè phải. Cảnh khu dân cư, ghế và thùng rác làm nền đa dạng hơn, nhưng cả hai người đều lộ rõ.
- Nhận xét nhãn: Giữ bus cùng person #3 (48×145 px) và person #7 (53×187 px); cả hai visibility gần 1. Box người trên lề không gộp với ghế/thùng rác, không bỏ sót người phụ.
- Cần cải thiện kịch bản: Cho người phụ đứng sau đầu bus hoặc di chuyển vào vùng che một phần; thay trang phục, vóc dáng và hướng đi để tăng đa dạng nhân vật.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người ở nửa trái ngay trước bánh sau, xe buýt lớn và gần camera; phía sau là tường gạch và mái nhà. Đường có phản xạ nhưng bố cục gần giống nhiều ảnh khác trong lô.
- Nhận xét nhãn: Giữ bus #1 (0,984) và person #3 (1,000). Mask người phân biệt được chân và thân với bánh xe; không thấy car đủ rõ cần thêm.
- Cần cải thiện kịch bản: Giảm số mẫu gần trùng bố cục; đổi góc bus sang các góc chéo, thêm chuyển động người từ sau đầu xe và tăng đa dạng kiểu người.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt ngang đường trong khu có hàng rào trắng và cây; người ở giữa lệch phải, lộ toàn thân. Vỉa hè rộng và đường có mũi tên rẽ, nhưng xe dường như chưa tiếp đất tự nhiên.
- Nhận xét nhãn: Giữ bus #1 (0,986) và person #3 (52×163 px, 1,000). Nhãn người đủ cả chân, không kéo box xuống bóng; mask bus không bao hàng rào.
- Cần cải thiện kịch bản: Kiểm tra vật lý và cao độ bánh xe; thay vị trí bus phù hợp làn rẽ, bổ sung xe con tiếp cận giao lộ và người bị che một phần.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Tại giao lộ có đèn tín hiệu, người đứng/bước theo góc nghiêng hẹp ở gần giữa đường. Trời tối, nền đường ướt; cảnh vẫn vắng và không thấy hạt mưa rõ.
- Nhận xét nhãn: Person #3 chỉ rộng 27 px nhưng cao 126 px, visibility 1,000: giữ vì là dáng nhìn nghiêng, không phải che khuất. Bus #1 (0,988) có mask theo thân xe; không kéo rộng box người theo phỏng đoán.
- Cần cải thiện kịch bản: Bổ sung các góc người quay mặt và quay lưng, chuỗi frame chuyển động để phân biệt tư thế với che khuất; thêm xe ở giao lộ theo tín hiệu phù hợp.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới cầu/cầu cạn, người cạnh bánh trước nửa phải, phía trên nhiều dầm và đèn. Đường phản sáng nhưng mái che làm ảnh không đại diện trực tiếp cho mưa ngoài trời của S-01.
- Nhận xét nhãn: Giữ bus #1 (0,986) và person #3 (1,000); box bus gồm phần gương, mask không lấn sang cột cầu. Không thấy thiếu car/person rõ ở nền.
- Cần cải thiện kịch bản: Giữ thành biến thể dưới cầu; chụp thêm ở đoạn ra khỏi mái che để có chuyển tiếp sáng–tối và mưa, kiểm tra bus có đủ khoảng trống với cột.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ô tô phía trái bị bus che phần phải, người chính đang băng ở nửa trái. Giao lộ và kết cấu cầu ở nền tạo thêm ngữ cảnh; có đèn xe phản xuống mặt đường.
- Nhận xét nhãn: Giữ bus, person và car #4 (129×77 px, visibility 0,580) làm ca che khuất vừa; box car bao phần thấy. Lọc car #2 chỉ 6×2 px, visibility 0,001, dù JSON có nhãn.
- Cần cải thiện kịch bản: Điều chỉnh độ chồng lấp car–bus để có cả mức che 20%, 50%, 80%; lấy thêm lúc người còn khuất để bổ sung loại che khuất đang thiếu.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột lớn bên trái che đuôi bus; người đứng trước phần đầu xe bên phải. Ánh sáng tương phản mạnh, nền bên trái tối và bên phải sáng; khác cảnh đêm mưa ngoài trời.
- Nhận xét nhãn: Bus #1 visibility 0,862: giữ mask các phần xe nhìn thấy, loại vùng cột che. Person #3 (1,000) vẫn hiện toàn thân; box bus có thể bao khoảng trống do cột che vì bao nhiều phần nhìn thấy.
- Cần cải thiện kịch bản: Giữ như ca che khuất bus bằng hạ tầng; đổi camera để cột che một phần người ở các frame bổ sung, đồng thời có phiên bản ngoài hầm đúng S-01.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới kết cấu cầu, xe buýt nằm ngang, người ở giữa; đường ướt và đèn vàng trên dầm sáng. Bố cục rõ nhưng vẫn thiếu người vừa ló ra và giao thông nền.
- Nhận xét nhãn: Giữ bus #1 (0,984), person #3 (49×153 px, 1,000). Mask bus tách khỏi dầm/cột và mask người tách bánh; không thấy vật mục tiêu rõ nào thiếu nhãn.
- Cần cải thiện kịch bản: Thay frame để người đi qua mép đầu bus; thêm xe con đi trên phần đường còn trống, giảm các mẫu chỉ khác nhẹ vị trí camera dưới cùng kiểu cầu.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột hầm lớn che phần giữa/thân sau bus; người ở trước cột nhưng rất tối, khó nhận ra ở ảnh gốc. Có phản xạ trên đường và nhiều đèn trần; đây là ca thiếu sáng, không phải người bị cột che.
- Nhận xét nhãn: Bus #1 visibility 0,660: mask loại vùng cột là hợp lý, box vẫn trải từ phần đuôi tới đầu xe còn thấy. Person #3 visibility 1,000, kích thước 53×150 px: giữ làm ca khó thiếu sáng, không đổi thành occluded chỉ vì tối.
- Cần cải thiện kịch bản: Giữ một phần mẫu tối này nhưng thêm mức phơi sáng/đèn lấp để đọc được người; thay camera cho cả ca người thực sự bị cột che và ghi tách với thiếu sáng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ có vạch qua đường, người ở nửa phải trong vùng tối; xe đỏ lộ sau đầu bus bên phải. Đường phản xạ mạnh, phù hợp sắc thái đêm ướt hơn nhiều ảnh khác nhưng mưa chưa rõ.
- Nhận xét nhãn: Giữ bus, person và car #6 (57×36 px, visibility 0,457) như ca che khuất vừa. Lọc car #2 chỉ 3×3 px, visibility 0,002. Người tối nhưng visibility 1,000, không đồng nhất tối với occluded.
- Cần cải thiện kịch bản: Giữ vạch qua đường và ánh đèn phản xạ; bổ sung mưa nhìn thấy được, chụp người ở nhiều mức sáng và tăng phần xe đỏ lộ ra trong một số frame.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu có dầm vàng, người gần tâm trước bus; ô tô ở rất xa bên trái. Đường ướt sáng nhưng lượng xe nhìn rõ thấp, chủ thể người và xe buýt tiếp tục lặp lại.
- Nhận xét nhãn: Giữ bus và person. Car #4 visibility 1,000 nhưng box chỉ 9×4 px: lọc vì quá nhỏ, cho thấy visibility cao không đồng nghĩa vật đủ lớn để huấn luyện phát hiện.
- Cần cải thiện kịch bản: Đưa một xe nền lại gần để box tối thiểu khoảng 20×20 px; thay khoảng cách bus và hướng đi người, kiểm tra cao độ xe trước khi chụp.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối đường hẹp, tường tiền cảnh bên trái che đuôi bus; người ở sát mép tường rất tối. Nền có tường cao và đèn xe hắt sáng, khác bố cục đường rộng trong nhiều ảnh.
- Nhận xét nhãn: Giữ bus #1 (0,797) với mask loại tường che; person #3 box 29×131 px, visibility 1,000, là người hẹp và tối chứ chưa bị che theo nhãn. Giữ mẫu khó nhưng cần rà thủ công khi dùng cho tập chuẩn.
- Cần cải thiện kịch bản: Dịch camera ngang để lấy chuỗi người từ sau tường bước ra; thêm mức đèn chiếu nhẹ và kiểm tra khoảng hở bus–tường để tránh cảnh chặn lối thiếu tự nhiên.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt lớn, người chính gần đầu xe bên phải và người thứ hai ở vỉa hè xa hơn bên phải. Có thêm người nhưng cả hai hiện rõ, đường vẫn khá vắng phương tiện.
- Nhận xét nhãn: Giữ bus, person #3 (53×152 px, 1,000) và person #29 (40×92 px, 0,999). Box người thứ hai sát mép phải nhưng còn trong ảnh; không gộp hai người vào một box.
- Cần cải thiện kịch bản: Cho người phụ đi qua sau đầu bus để tạo che khuất có kiểm soát; thêm xe con nền, đa dạng người và tránh chỉ tăng số người trên vỉa hè.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Người ở nửa trái trước bánh sau, phía phải có cột đèn sát đầu xe; nền là giao lộ rộng. Đường phản xạ rõ nhưng người vẫn lộ hoàn toàn và cảnh xe buýt chắn ngang lặp lại.
- Nhận xét nhãn: Giữ bus #1 (0,982) và person #3 (1,000). Mask bus tách cột đèn bên phải; box người bao thân và chân, không bao bóng đổ trên đường.
- Cần cải thiện kịch bản: Chuyển bus xa cột và thay góc chéo 60°–90° so với hướng camera; thêm frame người ở sát mép xe, cùng xe con tiếp cận giao lộ.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt sát tường phải có vùng đèn chiếu mạnh; người ở nửa phải, phần ô tô chỉ lộ dưới đuôi bus bên trái. Mặt đường phản sáng và trời tối, nhưng ca người che khuất vẫn chưa xuất hiện.
- Nhận xét nhãn: Giữ bus #1 (0,985), person #3 (38×117 px, 1,000). Car #2 dạng dải 81×11 px, visibility 0,094: nên lọc khỏi tập thường; không mở box theo hình xe suy đoán sau bus.
- Cần cải thiện kịch bản: Dịch bus ra khỏi tường và đổi vị trí car để lộ thân xe nhiều hơn; thêm frame người bắt đầu xuất hiện và tăng hiệu ứng mưa thay vì chỉ phản xạ mặt đường.

## Tổng kết cả lô

### Cơ sở đánh giá

Đã đối chiếu 30 ảnh RGB, 30 ảnh overlay và `labels_carla/objects.json`; dùng instance mask để kiểm tra biên box. Nhận xét độ sát vật dựa trên quan sát ảnh, không phải phép đo IoU với nhãn do người gán độc lập. Các thông số CARLA, khoảng cách 10–12 m và mật độ tối đa trên bản đồ không thể xác nhận chỉ từ ảnh; không suy ra số actor toàn bản đồ từ số vật nhìn thấy trong khung.

Có 30 bus, 32 person và 14 car có box khác null. Cả 76 box đều khớp hình chữ nhật bao các pixel của instance tương ứng. Điều này xác nhận tính nhất quán box–mask, không tự chứng minh mask hoàn toàn đúng về mặt thị giác. Các actor có box null và visible_pixels=0 không được coi là đối tượng nhìn thấy bị thiếu nhãn. Trong 30 ảnh, không phát hiện bằng quan sát đối tượng rõ thuộc ba lớp bị bỏ sót ngoài các nhãn đã nêu; các chi tiết rất nhỏ/qua kính không đủ căn cứ để khẳng định thêm nhãn.

### 3 vấn đề lặp lại nhiều nhất

1. **Thiếu biến thể nguy hiểm và đa dạng chủ thể:** person #3 có visibility 0,999–1,000 ở cả 30 ảnh; hai người phụ cũng gần như lộ hoàn toàn. Lô có người trước bus nhưng chưa có mẫu rõ về người đang bị bus che một phần rồi ló ra. Cùng kiểu bus và hình mẫu người chính lặp lại, ít tương tác xe nền; một số bố trí sát tường/cột và bánh có cảm giác nổi cần kiểm tra vật lý.
2. **Đêm mưa thể hiện chưa thuyết phục ở nhiều cảnh:** trời tối và mặt đường phản sáng khá nhất quán, nhưng hạt/vệt mưa khó nhận ra; cảnh hầm/dưới cầu không chứng minh được mưa ngoài trời. Một số vùng tường/đèn rất sáng trong khi người chìm trong bóng tối (đặc biệt ảnh 24, 27). Không thể xác nhận đúng mưa=42, mây=66, sương=12 từ hình ảnh đơn lẻ.
3. **Nhãn đúng theo phần nhìn thấy nhưng có car quá nhỏ/che gần hết:** 8/14 box car có ít nhất một chiều dưới 20 px, gồm ảnh 05, 07, 08, 13, 21, 25, 26, 30. Đề xuất loại các box này khỏi tập phát hiện thông thường, vẫn giữ nhãn mô phỏng gốc để truy vết. Car #17 ảnh 13 (23×29 px, visibility 0,265) giữ ở nhóm khó; các car đủ lớn nhưng che một phần tại ảnh 21 và 25 nên giữ. Ngưỡng mỗi chiều >=20 px là quy tắc QC đề xuất, không phải sửa nhãn gốc của lô.

### Tình huống còn thiếu

- Người chỉ lộ đầu, nửa thân hoặc chân ở mép bus; chuỗi trước–trong–sau khi xuất hiện, với nhiều mức visibility.
- Trẻ em, vóc dáng/trang phục khác, nhiều hướng băng qua và nhiều tốc độ; người phụ tương tác với bus thay vì chỉ đứng trên lề.
- Xe con nhìn rõ cạnh bus ở nhiều khoảng cách; cảnh đông xe/người trong khung. Mức tối đa 40 xe/20 người toàn bản đồ không bảo đảm mật độ hữu ích tại camera.
- Mưa ngoài trời có hạt/vệt rõ, mưa lớn và sương dày; ngược sáng và chuyển tiếp từ hầm ra đường. Các tình huống này có thể bù bằng 5 nhóm ảnh AI theo phần B của SCENARIO.md, ghi nguồn AI riêng.

### Đề xuất kịch bản cho lần chạy sau

- **Giữ mốc S-01 để đối chiếu:** Town03, seed 1729, camera 960×540, FOV 90°, cao 1,6 m, pitch −5°; sau đó chạy thêm seed khác. Ghi cấu hình và seed từng lượt, không thay nhiều yếu tố cùng lúc khi so sánh.
- **Vị trí và chuyển động:** thử khoảng cách bus 10, 12, 15 m; góc ngang/chéo khoảng 60°, 75°, 90° so với hướng nhìn. Kiểm tra va chạm với tường, cây, cột và tiếp xúc lốp–mặt đường, chờ vật lý ổn định rồi mới chụp. Cho người đi từ sau mép bus ra, lấy frame liên tiếp ở các mức visibility mục tiêu khoảng 0,2 / 0,5 / 0,8 / 1,0 thay vì chỉ toàn thân.
- **Ánh sáng và thời tiết:** giữ lượt chuẩn mặt trời −8°, mưa 42, mây 66, sương 12; bổ sung lượt mặt trời −12°, mưa 70–90, sương 30–50 để tạo biến thể khó. Kiểm tra hiệu ứng mưa nhìn thấy được ở ảnh ngoài trời; điều chỉnh đèn/phơi sáng để có cả mẫu tối khó và mẫu đọc rõ người. Những giá trị bổ sung là đề xuất thử nghiệm, không khẳng định đã chạy.
- **Mật độ và đa dạng:** bố trí xe nền gần vùng camera thay vì chỉ tăng tổng actor; thêm 1–3 xe nhìn thấy và 2–4 người trong một số cảnh. Đa dạng blueprint người, trang phục, hướng/tốc độ đi; lấy mẫu nhiều vị trí, cân bằng đường mở, giao lộ, dưới cầu và hầm, giảm mẫu gần trùng.
- **QC trước bàn giao:** kiểm tra mask với RGB, box theo phần nhìn thấy, phân biệt che khuất, cắt biên và thiếu sáng. Lọc/đánh dấu riêng box quá nhỏ, giữ các ca che khuất đủ lớn; không gán box cho actor hoàn toàn không nhìn thấy. Chọn một tập kiểm thủ công phân tầng theo cảnh, độ tối và visibility trước khi quyết định dùng cả lô.

### Kết luận sử dụng lô

Giữ lô làm dữ liệu cơ sở cho bus và người nhìn rõ trong cảnh tối, đường ướt; giữ riêng các ca hầm/thiếu sáng/che khuất bus để đánh giá độ khó. Chưa nên coi đây là lô đã bao phủ đủ ca người bất ngờ xuất hiện sau bus trong đêm mưa. Cần lọc box car quá nhỏ theo mục tiêu huấn luyện và sinh thêm các biến thể thiếu nêu trên. Báo cáo này đề xuất xử lý, chưa sửa ảnh hoặc nhãn mô phỏng gốc.
