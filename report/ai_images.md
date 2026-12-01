# Ảnh sinh bằng AI

## Công cụ và quá trình sinh

- Công cụ: image_gen tích hợp trong Codex, chế độ sinh ảnh mới từ văn bản. Công cụ không trả về mã model/phiên bản cụ thể hoặc seed; không tự suy đoán tên model.
- Ngày sinh: 01/12/2026. Người học dùng Codex hỗ trợ soạn prompt, sinh và rà ảnh.
- Số ảnh sinh: **25**. Số ảnh giữ: **25**. Số ảnh loại: **0**. Không có lần gọi sinh thất bại trong bộ này.
- Mỗi ảnh được sinh bằng một yêu cầu riêng; không lấy một ảnh ghép rồi cắt thành nhiều ảnh, không nhân bản ảnh để đủ số lượng.
- Định dạng: PNG, 1672×941 px, khung ngang gần 16:9. Giữ nguyên kết quả sinh, không chỉnh sửa/cắt ảnh sau sinh.
- Đã kiểm tra mở được 25 file và SHA-256 khác nhau; điều này chỉ xác nhận file hợp lệ, không thay thế kiểm tra chất lượng thị giác.
- Đã gán nhãn trong `ai_images/boxes.xml`: 25 ảnh, 212 box (118 `person`, 72 `car`, 22 `bus`). Nhãn được Codex hỗ trợ đặt theo quan sát ảnh, đã rà ảnh phủ box và kiểm tra cấu trúc; chưa có người gán độc lập đối chiếu.

## Phân bố và nhận xét theo nhóm

| Nhóm | File | Số ảnh | Đánh giá sau khi xem ảnh |
|---|---|---:|---|
| G1 | g1_01.png–g1_05.png | 5 | Trẻ em cạnh xe buýt/xe khách đỗ, có ca chỉ lộ một phần và ca đã bước ra; ảnh g1_04 xuất hiện ở đuôi xe thay vì đầu xe như prompt. Giữ vì vẫn đáp ứng trẻ xuất hiện từ sau xe đỗ. Một số ảnh có phần chân gần gầm xe trông chưa tự nhiên, cần rà khi gán nhãn. |
| G2 | g2_01.png–g2_05.png | 5 | Đêm mưa, vệt mưa và mặt đường phản xạ rõ, người đi bộ/ô che một phần thân. g2_03 có người cạnh van sát lề thay vì đang ở giữa đường; giữ làm thời điểm bắt đầu băng qua. |
| G3 | g3_01.png–g3_05.png | 5 | Ngõ hẹp ban ngày, ô tô đỗ và người đi bộ đa dạng hơn CARLA; một số người bị van che. Số người và thời điểm ánh sáng không luôn đúng tuyệt đối theo biến thể prompt. |
| G4 | g4_01.png–g4_05.png | 5 | Bốn ảnh sương mù và một ảnh ngược sáng hoàng hôn; có bus, car và người ven đường. Các chủ thể chính nhận ra được dù tương phản giảm. Không suy ra khoảng cách hoặc lượng sương định lượng từ ảnh. |
| G5 | g5_01.png–g5_05.png | 5 | Giao thông đông với bus, car, người đi bộ và người lái xe máy. Có cắt biên và che khuất; số người thực tế có thể nhiều hơn prompt do người ở nền. |

## Tiêu chí chọn ảnh và lỗi thường gặp

Đã xem các kết quả sinh: giữ ảnh có góc nhìn từ xe, nhận ra người và phương tiện chính, phù hợp nhóm cảnh. Chưa thấy ảnh lỗi nặng toàn cảnh, sai góc hoàn toàn hoặc biến dạng chủ thể đến mức phải loại. Giữ các ảnh có sai lệch nhỏ và ghi rõ thay vì coi mọi chi tiết là chính xác.

- Mức che khuất và vị trí xuất hiện chưa tuân thủ hoàn toàn prompt: ví dụ g1_04 ở đuôi bus; g1_05 cho trẻ lộ gần toàn thân hơn yêu cầu ban đầu.
- Chữ trên biển hiệu, biển số và tuyến xe là chi tiết AI sinh, có chỗ méo/không nhất quán. Không dùng bộ này để huấn luyện OCR hay suy ra địa điểm/tuyến xe thực tế.
- Tay/chân, vùng người sát xe và chi tiết nhỏ phía xa có thể chưa tự nhiên; rà kỹ từng vật khi vẽ box. Không suy diễn phần bị che thành nhãn phần nhìn thấy.
- Phản xạ và hiệu ứng thời tiết có tính minh họa, không phải mô phỏng vật lý đã hiệu chuẩn. Không có depth, mask, visibility hay ground truth tự động từ công cụ sinh.
- Cảnh giờ tan tầm có nhiều người nhỏ, bị che hoặc cắt biên, làm tăng công gán nhãn. Không coi người quá nhỏ hoặc chỉ vài pixel là nhãn bắt buộc.

## So với ảnh CARLA

**Ưu điểm:** có nhà phố, ngõ và cảnh giao thông gợi bối cảnh Việt Nam; đa dạng người/trang phục, mưa nhìn rõ hơn, thêm sương mù/ngược sáng và nhiều vật thể che nhau. Những ảnh này bù phần bối cảnh và thời tiết còn thiếu trong lô review.

**Hạn chế:** không kiểm soát chính xác tọa độ, số vật, seed, camera nội tại hoặc chuyển động; không có nhãn mô phỏng đi kèm. Độ chân thật thị giác không bảo đảm cấu trúc người/xe hay quy tắc giao thông đúng. CARLA cung cấp nhãn và tham số cảnh rõ hơn; ảnh AI cần gán nhãn, QC thủ công và được ghi nguồn riêng. Không xem 25 ảnh AI là bằng chứng đã đạt chất lượng trên ảnh thật.

## Quy tắc gán nhãn tiếp theo

Gán `person` cho người đi bộ và người lái xe hai bánh; `car` cho ô tô con, tải, van; `bus` cho xe buýt/xe khách. Không gán xe máy, xe đạp hoặc nắp capo xe gắn camera ở đáy ảnh. Box sát phần vật nhìn thấy, mỗi vật một box, bỏ vật có kích thước dưới khoảng 20×20 px, bật `occluded` cho vật bị vật khác che. Tách thiếu sáng/sương mù với che khuất hình học; rà người lái xe máy ở G2/G5 và người phụ ở nền.

## Prompt thực tế cho từng ảnh

Dưới đây là nguyên văn prompt gửi cho từng lần sinh. Bản máy đọc được, kích thước và SHA-256 nằm ở [ai_generation_manifest.json](ai_generation_manifest.json).

### g1_01.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: A child stepping out from behind the front edge of a parked bus on a Vietnamese residential street. Safe stationary traffic, no collision. Variation: Morning, child half occluded by the bus, 12m away, houses and trees.
```

### g1_02.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: A child stepping out from behind the front edge of a parked bus on a Vietnamese residential street. Safe stationary traffic, no collision. Variation: Overcast afternoon, child just emerging at bus nose, narrow residential lane.
```

### g1_03.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: A child stepping out from behind the front edge of a parked bus on a Vietnamese residential street. Safe stationary traffic, no collision. Variation: Late afternoon, child fully visible one step beyond bus, parked car on opposite side.
```

### g1_04.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: A child stepping out from behind the front edge of a parked bus on a Vietnamese residential street. Safe stationary traffic, no collision. Variation: Bright daytime, child mostly occluded with head and shoulder visible beside bus, school street.
```

### g1_05.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: A child stepping out from behind the front edge of a parked bus on a Vietnamese residential street. Safe stationary traffic, no collision. Variation: Dusk, child emerging next to bus, adult nearby on sidewalk, shopfronts.
```

### g2_01.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Hanoi street at night in heavy rain, pedestrian crossing ahead, wet asphalt reflections and visible rain streaks. Variation: One adult in light raincoat, sedan on left, streetlights.
```

### g2_02.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Hanoi street at night in heavy rain, pedestrian crossing ahead, wet asphalt reflections and visible rain streaks. Variation: Two adults crossing at zebra crossing, bus parked to right.
```

### g2_03.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Hanoi street at night in heavy rain, pedestrian crossing ahead, wet asphalt reflections and visible rain streaks. Variation: Person with umbrella half occluded by parked van, headlights reflected.
```

### g2_04.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Hanoi street at night in heavy rain, pedestrian crossing ahead, wet asphalt reflections and visible rain streaks. Variation: Adult crossing near bus nose, deep blue night and intense rainfall.
```

### g2_05.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Hanoi street at night in heavy rain, pedestrian crossing ahead, wet asphalt reflections and visible rain streaks. Variation: Pedestrian in bright jacket crossing right to left, cars ahead, warm street lamps.
```

### g3_01.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Narrow Vietnamese alley in daytime with parked cars and pedestrians walking. Variation: Sunny morning, two adults by parked white sedan, tube houses.
```

### g3_02.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Narrow Vietnamese alley in daytime with parked cars and pedestrians walking. Variation: Overcast noon, three pedestrians, parked van partly hiding one adult.
```

### g3_03.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Narrow Vietnamese alley in daytime with parked cars and pedestrians walking. Variation: Afternoon shade, an adult and child on sidewalk, parked hatchbacks.
```

### g3_04.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Narrow Vietnamese alley in daytime with parked cars and pedestrians walking. Variation: Morning market alley, two shoppers with bags walking past parked car.
```

### g3_05.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Narrow Vietnamese alley in daytime with parked cars and pedestrians walking. Variation: Late afternoon alley corner, two people partly occluded by parked van.
```

### g4_01.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Vietnamese road with reduced visibility in fog OR backlighting, bus and cars ahead and a person on roadside. Variation: Dense morning fog on suburban road, bus at 20m, roadside adult in dark jacket.
```

### g4_02.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Vietnamese road with reduced visibility in fog OR backlighting, bus and cars ahead and a person on roadside. Variation: Moderate mist, parked bus partly hiding pedestrian, silver sedan ahead.
```

### g4_03.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Vietnamese road with reduced visibility in fog OR backlighting, bus and cars ahead and a person on roadside. Variation: Thick fog on rural town road, person in bright coat beside road, bus and car.
```

### g4_04.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Vietnamese road with reduced visibility in fog OR backlighting, bus and cars ahead and a person on roadside. Variation: Strong low sunset backlight and haze, silhouettes of bus, sedan and roadside adult still recognizable.
```

### g4_05.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Vietnamese road with reduced visibility in fog OR backlighting, bus and cars ahead and a person on roadside. Variation: Early morning fog in mountain town, two roadside pedestrians, bus and parked car.
```

### g5_01.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Crowded Vietnamese city street at rush hour, bus, cars and pedestrians, realistic dense traffic. Variation: Late afternoon Hanoi, several sedans and one bus, three pedestrians at crossing.
```

### g5_02.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Crowded Vietnamese city street at rush hour, bus, cars and pedestrians, realistic dense traffic. Variation: Dusk Ho Chi Minh City, slow bus beside cars, two people partly occluded near curb.
```

### g5_03.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Crowded Vietnamese city street at rush hour, bus, cars and pedestrians, realistic dense traffic. Variation: Overcast rush hour, crowded intersection, bus, taxis and four pedestrians.
```

### g5_04.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Crowded Vietnamese city street at rush hour, bus, cars and pedestrians, realistic dense traffic. Variation: Golden hour urban street, two buses and cars queue, three pedestrians near crossing.
```

### g5_05.png

```text
Use case: photorealistic-natural. Asset: synthetic road object detection dataset. Generate ONE standalone landscape 16:9 realistic dashcam photo, camera height 1.6m from a stopped car on a Vietnamese street. Natural perspective, plausible anatomy, grounded vehicles, identifiable visible pedestrians. No collage, no annotation boxes, no watermark, no timestamp. Scene: Crowded Vietnamese city street at rush hour, bus, cars and pedestrians, realistic dense traffic. Variation: Early evening streetlights, bus and tightly spaced cars, pedestrians crossing in visible gaps.
```

## Kết quả gán nhãn và kiểm tra

- Đã gán box theo phần nhìn thấy; không gán xe máy/xe đạp hoặc nắp capo xe gắn camera. Người lái xe hai bánh được gán `person`; van thuộc `car`, xe khách thuộc `bus`.
- Có 88 box bật `occluded` và 19 box đánh dấu `truncated` tại biên ảnh. Thiếu sáng/sương mù không tự động được coi là occluded.
- Rà ảnh phủ nhãn cho cả 25 ảnh; sửa một box người trùng, bổ sung người ở nền và người lái bus nhìn thấy qua kính. Các phần quá nhỏ hoặc không xác định được là người/xe được bỏ qua; không suy diễn vật hoàn toàn bị che.
- Đã kiểm tra 212 box có kích thước mỗi chiều ít nhất 20 px, nằm trong ảnh, đúng ba lớp; XML CVAT 1.1 đọc lại thành công bằng `simkit.cvat.parse_xml`. Đã tạo lại trình gán nhãn với `--resume ai_images/boxes.xml`. Kiểm tra cấu trúc không bảo đảm không còn thiếu vật nhỏ hoặc sai lệch biên; các cảnh G5 đông xe và chủ thể rất nhỏ nên ưu tiên kiểm tra lại khi người học duyệt bài.
- Thống kê từng ảnh: [ai_annotation_counts.csv](ai_annotation_counts.csv).
