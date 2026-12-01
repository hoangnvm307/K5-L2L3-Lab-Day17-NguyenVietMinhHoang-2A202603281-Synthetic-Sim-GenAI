# Ảnh sinh bằng AI

## Công cụ và cách thực hiện

- Sử dụng ImageGen tích hợp  để sinh từng ảnh độc lập từ mô tả văn bản. Công cụ không trả về tên model hoặc phiên bản cụ thể, nên báo cáo ghi theo tên công cụ thực tế sử dụng.
- Ảnh giữ nguyên đầu ra PNG, góc nhìn từ trong xe hướng ra đường. Bối cảnh yêu cầu là đường phố Việt Nam, với nhà ống, cửa hàng, cây và dây điện. Tên phố, chữ và biển số trong ảnh là nội dung tổng hợp của model.
- Chọn 20 ảnh, chia đều 4 ảnh cho mỗi nhóm G1–G5. Đổi màu xe, vị trí xe, trang phục, số người và điều kiện chiếu sáng giữa các prompt để bù độ lặp của lô CARLA.
- Có 21 yêu cầu sinh ảnh, trong đó 1 yêu cầu đầu tiên bị hệ thống từ chối trước khi trả về tệp. Đã diễn đạt lại thành cảnh sinh hoạt bình thường và sinh lại. Tổng số ảnh nhận được là 20, giữ 20, loại thủ công 0 ảnh. Yêu cầu lỗi được ghi riêng ở cuối báo cáo để phân biệt với ảnh bị loại sau khi xem.

## Phân bố bộ ảnh

| Nhóm | Kịch bản | Số ảnh giữ | Tệp |
|---|---|---|---|
| G1 | Trẻ em xuất hiện từ sau xe buýt đang đỗ | 4 | g1_01.png, g1_02.png, g1_03.png, g1_04.png |
| G2 | Đêm mưa, người băng qua đường | 4 | g2_01.png, g2_02.png, g2_03.png, g2_04.png |
| G3 | Ngõ hẹp ban ngày, nhiều người và xe đỗ | 4 | g3_01.png, g3_02.png, g3_03.png, g3_04.png |
| G4 | Sương mù hoặc ngược sáng | 4 | g4_01.png, g4_02.png, g4_03.png, g4_04.png |
| G5 | Giờ tan tầm đông đúc | 4 | g5_01.png, g5_02.png, g5_03.png, g5_04.png |

## Gán nhãn và kiểm tra

- Nhãn lưu ở `ai_images/boxes.xml`, định dạng CVAT for images 1.1, tên task `Day17-ai-images`. Mỗi ảnh có đúng tên tệp và kích thước ảnh gốc để mở lại bằng công cụ của repo.
- Lớp person gồm người đi bộ và người điều khiển xe hai bánh. Lớp car gồm xe con, van và xe tải. Lớp bus gồm xe buýt và xe khách. Gán box theo phần nhìn thấy, mỗi vật một box, bỏ qua vật có chiều rộng hoặc chiều cao dưới khoảng 20 px.
- Với người cầm ô, box bao người, phần tay và trang phục nhìn thấy. Với người lái xe hai bánh, box bao phần người nhìn thấy. Xe máy, xe đạp và người chỉ xuất hiện trong cửa kính xe được bỏ qua theo phạm vi lớp của bài.
- Đánh dấu occluded cho vật bị vật khác che một phần, truncated cho vật chạm mép và bị cắt bởi ảnh. Các vật ở xa quá nhỏ hoặc chỉ còn mảnh không rõ được bỏ qua.
- Đã tạo overlay từ XML để rà box theo từng ảnh, kiểm tra lớp, biên ảnh, box không rỗng và danh sách ảnh khớp XML bằng parser của repo. Kiểm tra lại qua lệnh `python -X utf8 scripts/label_ai.py --resume ai_images/boxes.xml`.

Tổng cộng 170 box gồm 93 person, 61 car và 16 bus trên 20 ảnh. Kích thước ảnh gốc là 1672×941 px.

## Nhận xét chất lượng ảnh AI

- G1 bổ sung trẻ em và góc nhìn phía sau xe buýt đang đỗ. Mức che thay đổi giữa các ảnh, có ảnh trẻ đã bước ra gần như toàn thân và có ảnh còn nằm sát mép xe. Ảnh đơn chỉ thể hiện một thời điểm, diễn biến bước ra cần được hiểu theo bố cục và prompt.
- G2 có hạt mưa, mặt đường ướt và phản chiếu đèn rõ hơn phần lớn ảnh CARLA đã review. Người cầm ô hoặc mặc áo mưa tạo biến thể hình dáng, một số chi tiết bàn tay và bàn chân hơi nhòe.
- G3 bổ sung ngõ hẹp ban ngày với nhà ống, xe đỗ và người đi bộ. Xe van được gán car theo quy tắc của đề. Các mẫu vẫn có xu hướng bố trí người và xe khá rõ ràng, ít tình huống che phức tạp.
- G4 bổ sung suy giảm tương phản do sương và ngược sáng. Ranh giới xe hoặc người xa có thể khó xác định, cần dựa vào phần thực sự nhìn thấy khi gán box.
- G5 bổ sung nhiều xe và người trong cùng ảnh, có xe cắt biên và người lái xe máy bị che một phần. Vật ở xa dễ bị dính hoặc thiếu chi tiết, nên chỉ gán vật nhận diện được và đủ lớn.

### Lỗi và giới hạn thường gặp

- Chữ trên bảng hiệu, số tuyến, biển số có thể sai hoặc mang bố cục không nhất quán. Các chi tiết này không được dùng làm bằng chứng về địa điểm thật.
- Bàn tay, chân, gương xe và vùng giao nhau giữa các vật có thể thiếu tự nhiên. Các vệt phản chiếu và mưa đôi khi có độ đều hoặc độ sắc chưa giống camera thực tế.
- Số người và xe thực tế có thể lệch prompt. Gán nhãn dựa vào ảnh trả về, bao gồm cả vật được model tự thêm.
- Cùng phong cách ảnh có thể tạo độ tương đồng về bố cục. Chưa có số liệu đánh giá chất lượng huấn luyện hoặc độ cải thiện của mô hình nhận diện từ bộ ảnh này.

## So với ảnh CARLA

| Khía cạnh | Nhận xét |
|---|---|
| Bối cảnh | AI thể hiện cửa hàng, ngõ và phương tiện gần bối cảnh Việt Nam hơn lô Town03 được cung cấp. |
| Thời tiết và đa dạng | AI bổ sung mưa rõ, sương, ngược sáng, ban ngày và cảnh đông. Lô CARLA đang tập trung vào bus ngang đường trong cảnh tối. |
| Nhãn | CARLA có sẵn mask instance, mask lớp và visibility. Ảnh AI cần gán box theo quan sát, không có ground truth về hình học 3D hoặc phần vật bị che. |
| Tính nhất quán | CARLA cho phép điều khiển camera, actor, seed và lấy chuỗi frame. AI có thể sai hình học, thay đổi số vật và khó giữ cùng một cảnh qua nhiều ảnh. |
| Sử dụng | Bộ AI có thể bổ sung tình huống thiếu cho dữ liệu mô phỏng. Cần kiểm tra với ảnh thực và thực nghiệm mô hình trước khi kết luận hiệu quả. |

## Prompt theo từng ảnh

Các ảnh đều yêu cầu khung hình ngang, nhìn từ trong xe ra đường phố Việt Nam, trông giống ảnh chụp thật. Người và xe cần có hình dáng tự nhiên, cảnh giao thông bình thường, không có tai nạn, chữ chú thích hay khung nhãn trên ảnh. Từ g1_02 đến g5_04, camera được yêu cầu đặt cao khoảng 1,6 m, các nhân vật chính rõ hình và cao ít nhất 60 px trong ảnh.

### g1_01.png

Tạo ảnh từ camera hành trình trên một con phố khu dân cư Việt Nam vào buổi sáng. Xe đưa đón học sinh màu xanh đỗ sát lề phải, một em nhỏ đeo ba lô đỏ bước ra từ phía sau xe, có người lớn ở gần đó. Bên trái có ô tô màu bạc đang đỗ, hai bên đường là nhà ống và dây điện. Góc nhìn từ một ô tô đang dừng, khung hình rộng và ánh sáng tự nhiên.

![g1_01.png](../ai_images/g1_01.png)

### g1_02.png

Tạo ảnh camera hành trình trên đường khu dân cư Việt Nam vào buổi sáng. Một xe đưa đón học sinh màu vàng đỗ bên trái, em nhỏ mặc áo đỏ vừa bước ra từ phía sau xe. Bên phải có ô tô màu trắng đang đỗ.

![g1_02.png](../ai_images/g1_02.png)

### g1_03.png

Tạo ảnh camera hành trình ở một con đường ngoại ô Việt Nam vào ban ngày, trời nhiều mây. Xe buýt màu xanh lá đỗ bên phải, em nhỏ mặc áo xanh đứng ở góc sau xe và còn bị xe che một phần. Phía trước có một ô tô màu xám.

![g1_03.png](../ai_images/g1_03.png)

### g1_04.png

Tạo ảnh camera hành trình trên đường khu dân cư Việt Nam vào cuối buổi chiều. Một xe buýt màu trắng đỗ bên trái, em nhỏ mặc áo vàng và một người lớn ở ven đường, cạnh phía sau xe. Bên phải có ô tô màu đen.

![g1_04.png](../ai_images/g1_04.png)

### g2_01.png

Tạo ảnh camera hành trình trên phố Hà Nội vào một đêm mưa lớn. Một người đang băng qua đường từ trái sang phải, phía trước có ô tô màu bạc và xe buýt màu đỏ ở xa hơn bên phải. Mặt đường ướt, phản chiếu ánh đèn.

![g2_01.png](../ai_images/g2_01.png)

### g2_02.png

Tạo ảnh camera hành trình trên đường phố Việt Nam vào đêm mưa. Hai người cầm ô đi qua vạch sang đường, xe buýt màu xanh dương đang chờ phía trước bên trái. Bên phải có một ô tô màu trắng.

![g2_02.png](../ai_images/g2_02.png)

### g2_03.png

Tạo ảnh camera hành trình trên đường khu dân cư Việt Nam vào đêm mưa. Một người mặc áo mưa đang sang đường cạnh xe buýt đỗ bên phải, bên trái có ô tô màu tối. Ánh đèn đường phản chiếu trên mặt đường ướt.

![g2_03.png](../ai_images/g2_03.png)

### g2_04.png

Tạo ảnh camera hành trình trên một tuyến đường lớn ở Hà Nội vào đêm mưa. Một người mặc áo sáng màu đang sang đường ngay phía trước, xa hơn có xe buýt màu vàng và hai ô tô. Thấy rõ các vệt mưa và vũng nước trên đường.

![g2_04.png](../ai_images/g2_04.png)

### g3_01.png

Tạo ảnh camera hành trình trong ngõ hẹp ở Việt Nam vào ban ngày. Hai người đi bộ bên phải, hai ô tô đỗ bên trái. Hai bên ngõ là những căn nhà ống đã cũ.

![g3_01.png](../ai_images/g3_01.png)

### g3_02.png

Tạo ảnh camera hành trình trong một ngõ khu dân cư Việt Nam vào ban ngày. Có ba người đi bộ dọc hai bên ngõ, một xe van màu trắng đỗ bên phải và một ô tô nhỏ đỗ bên trái.

![g3_02.png](../ai_images/g3_02.png)

### g3_03.png

Tạo ảnh camera hành trình trong ngõ ở Việt Nam vào buổi trưa. Một người xách túi đồ đang băng qua phía trước xe, người khác đứng cạnh cửa nhà. Trong ngõ có hai ô tô con đang đỗ.

![g3_03.png](../ai_images/g3_03.png)

### g3_04.png

Tạo ảnh camera hành trình trên một ngõ nhỏ gần chợ ở Việt Nam vào ban ngày. Có ba người lớn đi bộ, một xe van giao hàng và một ô tô con đang đỗ. Hai bên có cửa hàng, phía trên là dây điện chằng chịt.

![g3_04.png](../ai_images/g3_04.png)

### g4_01.png

Tạo ảnh camera hành trình trên đường ở Việt Nam vào buổi sáng có sương mù dày. Phía trước là xe buýt màu xanh dương, bên lề phải có ô tô màu bạc. Một người đi bộ dọc lề trái.

![g4_01.png](../ai_images/g4_01.png)

### g4_02.png

Tạo ảnh camera hành trình trên đường ngoại ô Việt Nam, nhìn về phía mặt trời thấp với ánh nắng vàng chiếu ngược. Xe buýt ở phía trước bên trái, ô tô màu tối ở bên phải. Một người đang băng qua đường, dáng người tối lại do ngược sáng.

![g4_02.png](../ai_images/g4_02.png)

### g4_03.png

Tạo ảnh camera hành trình trên một con phố ở Việt Nam có sương mờ. Xe buýt màu vàng đỗ bên phải, hai người đi bộ trên vỉa hè trái và một ô tô màu trắng ở phía trước.

![g4_03.png](../ai_images/g4_03.png)

### g4_04.png

Tạo ảnh camera hành trình trên đường ở Việt Nam vào cuối buổi chiều, có nắng chiếu ngược khá mạnh. Một người lớn đứng bên lề phải cạnh xe buýt màu trắng, ô tô màu bạc ở làn trái. Có vùng chói sáng và bóng đổ dài trên đường.

![g4_04.png](../ai_images/g4_04.png)

### g5_01.png

Tạo ảnh camera hành trình trên phố đông ở Việt Nam vào giờ tan tầm. Xe buýt màu đỏ ở bên phải, nhiều ô tô con đang di chuyển chậm. Có bốn người gần vạch sang đường, hai bên phố là nhà ống và cửa hàng.

![g5_01.png](../ai_images/g5_01.png)

### g5_02.png

Tạo ảnh camera hành trình tại một giao lộ ở Việt Nam vào giờ tan tầm. Xe buýt màu vàng ở phía trước, ô tô xếp kín hai làn. Ba người đang sang đường gần camera, phía xa có người đi xe máy.

![g5_02.png](../ai_images/g5_02.png)

### g5_03.png

Tạo ảnh camera hành trình trên một con phố trung tâm Việt Nam vào giờ tan tầm buổi chiều. Xe buýt màu xanh lá ở bên trái, phía trước có xe van màu trắng và nhiều ô tô. Bốn người đi bộ trên vỉa hè phải, dòng xe đông và đi chậm.

![g5_03.png](../ai_images/g5_03.png)

### g5_04.png

Tạo ảnh camera hành trình trên đường lớn ở Việt Nam vào giờ tan tầm, ban ngày và trời nhiều mây. Xe buýt màu xanh dương ở phía trước, xung quanh có nhiều ô tô và người đi xe máy. Ba người đang đi qua vạch sang đường.

![g5_04.png](../ai_images/g5_04.png)

## Yêu cầu không tạo được ảnh

Yêu cầu đầu tiên cho g1_01.png bị từ chối ở bước sinh đầu ra. Không có tệp ảnh được giữ từ yêu cầu này. Prompt được diễn đạt lại trong mục g1_01.png phía trên.

Tạo một ảnh camera hành trình trên đường khu dân cư Việt Nam vào ban ngày, camera cao khoảng 1,6 m và nhìn dọc theo đường. Xe buýt nhỏ màu xanh đỗ sát lề phải, một em nhỏ mặc đầy đủ quần áo bước rõ ra từ phía sau xe vào đường. Bên trái có một ô tô đang đỗ. Cảnh sinh hoạt bình thường, an toàn, người và xe có hình dạng hợp lý, nhân vật chính cao ít nhất 60 px. Khung hình ngang rộng, chất ảnh tự nhiên, không ghép nhiều ảnh, không có box, chữ chú thích hay watermark.
