# Report review lô ảnh CARLA

Review 30 ảnh theo [kịch bản S-01](../SCENARIO.md). Trong mỗi mục, ảnh đầu là ảnh gốc, ảnh sau hiển thị [nhãn mô phỏng](../labels_carla/README.md). Các số visibility và kích thước box được đối chiếu với `labels_carla/objects.json`.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ đứng rõ trước thân xe. Cảnh đủ tối như S-01, mặt đường có phản sáng nhưng khó thấy mưa và khá vắng xe.
- Nhận xét nhãn: Box người sát đầu và chân, mask tách được người khỏi xe buýt. Hai nhãn chính nhìn chung ổn.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên khoảng 65. Chụp thêm lúc người vừa ló ra ở mép xe.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt nằm sát tường đá, người ở gần đầu xe. Cành cây che một phần mái bên trái, ánh đèn rõ nhưng mưa chưa nổi bật.
- Nhận xét nhãn: Mask xe buýt chừa phần bị cành cây che, visibility khoảng 0,94. Box người khá sát và đủ lớn để giữ.
- Cần cải thiện kịch bản: Dịch xe ra xa tường khoảng 1 m, tăng mưa lên 60 và chụp người từ lúc còn sau đầu xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt chắn giữa giao lộ rộng, người đi trước nửa trái thân xe. Đúng bố cục S-01 nhưng đường quá trống, chưa thấy xe con rõ.
- Nhận xét nhãn: Mask người tách được tay chân trên nền xe. Box xe buýt bao cả gương, các góc còn nền trống là bình thường.
- Cần cải thiện kịch bản: Thêm 3–5 xe ở các nhánh giao lộ và xoay xe buýt lệch 15–30° so với góc hiện tại.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây bên trái che một phần đuôi xe buýt. Người đứng gần bánh sau, bên phải có xe đỏ. Cảnh tối và đường phản sáng, người đã lộ toàn thân.
- Nhận xét nhãn: Mask xe buýt chừa thân cây đúng chỗ. Xe đỏ có nhãn car, box người tách khỏi bánh xe dù quần áo khá tối.
- Cần cải thiện kịch bản: Giữ ảnh này, thêm vài ảnh người bị cây hoặc xe che 30–60%. Có thể dịch camera ngang 0,5 m để đổi mức che.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chiếm gần hết chiều ngang ảnh, bên phải có chậu cây và bậc vỉa hè. Người đi trước thân xe, bánh xe trông hơi lơ lửng so với mặt đường.
- Nhận xét nhãn: Nhãn người rõ. Xe con dưới gầm chỉ lộ dải 77×5 px, visibility 0,012, nên lọc mảnh này khi làm tập nhận diện.
- Cần cải thiện kịch bản: Kiểm tra độ cao đặt xe và bánh tiếp đất. Thử tăng khoảng cách từ 10–12 m lên 14–16 m để xe bớt chiếm khung hình.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn đoạn đường cong, người đi ở phía phải. Đường có phản chiếu, trời tối đúng S-01 nhưng ít xe và khó thấy mưa.
- Nhận xét nhãn: Box người sát đầu, tay và chân. Mask xe buýt chừa phần người đứng phía trước khá rõ.
- Cần cải thiện kịch bản: Thêm 4–6 xe trên đoạn cong. Chụp xe buýt ở các khoảng cách 10, 14 và 18 m.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có xe con bị cắt ở mép trái, xe buýt ở giữa và người đi trước thân xe. Ảnh có thêm giao thông nhưng vẫn còn vắng so với cảnh mong muốn.
- Nhận xét nhãn: Box xe trái chạm biên đúng phần bị cắt. Xe dưới gầm chỉ lộ 82×18 px, visibility 0,183, nên cân nhắc lọc.
- Cần cải thiện kịch bản: Lùi camera để có thêm ảnh thấy trọn xe trái. Thay thời điểm xe con vào giao lộ để tránh lặp vị trí.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh có mái che và đèn trần, người đi trước phía trái xe buýt. Mặt đường ướt thấy khá rõ, còn mưa ngoài trời của S-01 thì khó nhận ra.
- Nhận xét nhãn: Box người và xe buýt đúng vị trí. Xe dưới gầm chỉ còn 38×9 px, visibility 0,031, nên bỏ mảnh nhãn quá nhỏ này khi huấn luyện.
- Cần cải thiện kịch bản: Chụp phần lớn ảnh ngoài mái che, giữ khoảng 20% ảnh ở cửa hầm để có cảnh chuyển sáng tối.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chắn trước dãy nhà trắng, người ở gần đầu xe bên phải. Người dễ nhìn, mặt đường hơi bóng nhưng mưa và xe cộ đều ít.
- Nhận xét nhãn: Box người bao đủ phần nhìn thấy, mask tách khỏi thân xe. Box xe buýt có lấy cả gương bên phải.
- Cần cải thiện kịch bản: Giảm tốc độ người để chụp thêm lúc còn khuất, vừa ló ra và đã đi qua đầu xe. Tăng mưa lên 65, thêm xe ở làn đối diện.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong cạnh bãi cỏ, người đi trước bánh sau xe buýt. Xe chắn ngang như S-01 nhưng phần xe lấn mép cỏ trông chưa tự nhiên.
- Nhận xét nhãn: Box người sát thân và chân. Mask xe buýt bám phần nhìn thấy, cần nhìn kỹ vùng bóng tối dưới gầm.
- Cần cải thiện kịch bản: Đặt xe gọn trên mặt đường, kiểm tra bánh tiếp đất và thử góc xe 70–90° so với hướng camera.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt chắn đường cạnh tường gạch, người ở làn phải. Có vệt phản chiếu dài trên đường nhưng chưa thấy mưa rõ, chỉ có một người chính.
- Nhận xét nhãn: Box người gọn, box xe buýt bao cả gương. Các vật chính đủ lớn và nên giữ.
- Cần cải thiện kịch bản: Thêm người sau đầu hoặc đuôi xe, lấy các mức che 25%, 50%, 75%. Tăng mưa để thời tiết dễ nhận biết hơn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt lớn nằm gần mép trái, người đi trước bánh sau. Nền chung cư khá sáng, cảnh vẫn ít xe dù S-01 có yêu cầu thêm xe con.
- Nhận xét nhãn: Box người đủ đầu chân, mask xe buýt chừa vùng người che. Chưa thấy lỗi nhãn rõ ở hai vật chính.
- Cần cải thiện kịch bản: Thử mặt trời −12° bên cạnh −8°. Đặt xe buýt xa hơn ở một số ảnh và cho xe con xuất hiện gần đầu xe.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt ở sát tường đá, người đi trước nửa đầu xe. Đốm sáng trên tường rất mạnh, mặt đường ướt nhưng mưa chưa rõ.
- Nhận xét nhãn: Xe con dưới gầm chỉ lộ dải cao 6 px. Xe ở mép trái xe buýt cũng nhỏ và bị che nhiều, visibility 0,265. Nên giữ người và xe buýt, cân nhắc lọc hai mảnh xe con.
- Cần cải thiện kịch bản: Dịch xe buýt xa tường 1–2 m, đổi hướng đèn. Cho xe con đi ra khỏi vùng bị che để thấy rõ thân xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người đi trước nửa trái xe buýt, xe đỏ nằm ở mép phải. Đã có thêm xe đúng ý S-01, còn dấu hiệu mưa vẫn khá yếu.
- Nhận xét nhãn: Box xe đỏ chạm biên phải, mask bám thân xe. Nhãn người và xe buýt tách đúng lớp, nên giữ ảnh có xe bị cắt biên này.
- Cần cải thiện kịch bản: Đổi thời điểm xe đỏ chạy qua để có cả ảnh trọn xe và cắt biên. Tăng mưa lên 65, thêm người sau xe buýt.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người đi gần đầu xe buýt, sát phía tường phải. Cảnh tối, đường có phản sáng nhưng người gần như lộ hết, chưa phải ca vừa xuất hiện từ chỗ khuất.
- Nhận xét nhãn: Box người sát phần nhìn thấy, visibility 0,999. Người vẫn đủ lớn để giữ.
- Cần cải thiện kịch bản: Chụp sớm hơn khi người còn sau đầu xe, rồi lấy thêm ảnh lúc đã ra giữa làn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người, một người trước đầu xe buýt và một người áo xanh trên vỉa hè phải. Cảnh nhiều chi tiết hơn, nhưng cả hai đều đã lộ rõ.
- Nhận xét nhãn: Cả hai người đều có nhãn person. Box người trên vỉa hè tách khỏi cây nền, nên giữ ảnh này để bổ sung cảnh nhiều người.
- Cần cải thiện kịch bản: Cho người áo xanh đi gần đầu xe để bị che một phần. Đổi trang phục và vóc dáng người chính giữa các lần chạy.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi trước bánh sau bên trái, xe buýt chắn đường cạnh tường gạch. Đúng cảnh tối của S-01 nhưng chưa thấy xe con hay người phụ rõ.
- Nhận xét nhãn: Người mặc đồ sẫm vẫn thấy được toàn thân, box sát chân. Mask xe buýt chừa người phía trước đúng vị trí.
- Cần cải thiện kịch bản: Thêm xe con ở làn cạnh xe buýt và người thứ hai sau đuôi xe. Chụp người chính ở vài vị trí khác nhau trên đường.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt lớn chắn chỗ có mũi tên rẽ, người ở nửa phải ảnh. Mặt đường phản chiếu mạnh, mưa khó thấy và bánh xe có cảm giác chưa sát đất.
- Nhận xét nhãn: Box người đủ đầu chân, mask tách khỏi thân xe buýt. Hai nhãn chính nhìn chung ổn.
- Cần cải thiện kịch bản: Kiểm tra độ cao đặt xe, chờ mô phỏng ổn định rồi mới lưu ảnh. Thử khoảng cách 10–18 m để thay đổi kích thước xe trong ảnh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt nằm ngang giao lộ có đèn đỏ, người ở gần giữa ảnh. Đường bóng ướt hợp S-01, nhưng giao lộ gần như trống.
- Nhận xét nhãn: Box người hẹp đúng dáng nhìn nghiêng. Mask xe buýt chừa vùng người đứng phía trước.
- Cần cải thiện kịch bản: Thêm 5–8 xe chờ ở các nhánh giao lộ, đổi chu kỳ đèn và cho hai người cùng sang đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt chắn đường dưới cầu cạn, người ở gần đầu xe bên phải. Đèn và mặt đường phản sáng rõ, còn mái che làm cảnh mưa khó nhận biết.
- Nhận xét nhãn: Box người và xe buýt khớp vị trí. Ở góc này cột nằm sau xe, người vẫn lộ rõ.
- Cần cải thiện kịch bản: Chụp thêm ở ngoài gầm cầu, cách cửa cầu 5–15 m, để thấy cả vùng mưa và vùng tối.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Có xe con bật đèn pha bên trái, người ở gần đuôi xe buýt. Cảnh có thêm xe như S-01 nhưng mật độ vẫn thấp.
- Nhận xét nhãn: Xe trái bị che một phần, visibility 0,58, box bám phần còn thấy. Nhãn car khác chỉ là mảnh 6×2 px, nên lọc.
- Cần cải thiện kịch bản: Đổi thời điểm xe con tiến lên để có mức lộ khoảng 30%, 60% và toàn bộ. Chụp thêm người vừa bước khỏi chỗ khuất.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm sáng đèn, cột trái che một phần đuôi xe buýt. Người đi gần đầu xe, cảnh chắn đường rõ nhưng chưa thể hiện được mưa ngoài trời.
- Nhận xét nhãn: Mask xe buýt chừa cột, visibility khoảng 0,86. Người lộ toàn thân, box khá sát.
- Cần cải thiện kịch bản: Thêm ảnh ở cửa hầm thấy trọn xe. Giữ khoảng 20% ảnh có cột che và tăng mưa ở phần cảnh ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang dưới cầu thép, người đi trước giữa thân xe. Nền cảnh có đổi nhưng bố cục và dáng người vẫn giống nhiều ảnh khác, ít thấy xe con.
- Nhận xét nhãn: Mask người bám dáng, mask xe buýt chừa vùng bị người che. Khoảng nền trong box dưới gầm là do hình dạng xe.
- Cần cải thiện kịch bản: Đổi mẫu người, hướng đi và khoảng cách camera. Thử xe buýt nghiêng 15–30° so với góc hiện tại.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột cầu lớn che giữa thân xe buýt, người trước cột rất tối. Phía phải sáng hơn nhiều do đèn trần và đường ướt, mưa vẫn khó thấy.
- Nhận xét nhãn: Mask xe buýt chừa cột, visibility chỉ 0,66. Người có visibility 1,0 nhưng khó nhìn trong ảnh gốc vì thiếu sáng.
- Cần cải thiện kịch bản: Giữ ảnh tối này, thêm ảnh sáng hơn bằng đèn phụ hoặc chỉnh phơi sáng. Cho người đi lệch cột 0,5–1 m để so sánh.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt chắn vạch sang đường ở giao lộ cong, người ở gần đầu xe. Có phần xe đỏ lộ bên phải, toàn cảnh tối hơn nhiều ảnh khác và đường phản sáng rõ.
- Nhận xét nhãn: Xe đỏ bị che một phần, visibility khoảng 0,46. Mảnh car dưới gầm chỉ 3×3 px nên lọc, người vẫn đủ rõ để giữ.
- Cần cải thiện kịch bản: Tăng sáng ở vạch sang đường, cho xe đỏ tiến thêm và tăng mưa để nhìn rõ trên nền tối.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt nằm ngang dưới cầu thép, người ở trước giữa thân xe. Đường cong về trái, xe con phía xa quá nhỏ nên cảnh vẫn có cảm giác vắng.
- Nhận xét nhãn: Xe xa chỉ có box 9×4 px dù visibility 1,0, nên lọc theo kích thước. Nhãn người và xe buýt rõ.
- Cần cải thiện kịch bản: Đưa xe con lại gần khoảng 15–25 m, tập trung bố trí xe trong vùng camera chụp được.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tường bên trái che một phần đuôi xe buýt, người đứng rất tối gần chân tường. Đèn chiếu mạnh lên tường phải, còn mưa chưa rõ.
- Nhận xét nhãn: Mask xe buýt chừa tường, visibility khoảng 0,80. Người có visibility 1,0 nhưng màu gần với nền, nên giữ làm ảnh khó do thiếu sáng.
- Cần cải thiện kịch bản: Dịch chỗ người băng qua xa tường khoảng 1 m. Chụp thêm lúc người từ vùng tối bước ra vùng đèn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt chắn đường trước tòa nhà có gara. Người chính ở cạnh đầu xe, người phụ trên vỉa hè phải, cả hai đều đã lộ rõ.
- Nhận xét nhãn: Cả hai người có box. Người phụ gần mép phải nhưng vẫn nằm trong ảnh, mask xe buýt tách khỏi người chính.
- Cần cải thiện kịch bản: Cho người phụ đi sau đầu xe, chụp lúc chỉ lộ đầu hoặc nửa thân. Đổi vị trí và trang phục người chính.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Người đi trước nửa trái xe buýt, bên phải có cột đèn tín hiệu. Cảnh tối và đường hơi bóng đúng một phần S-01, nhưng góc xe ngang đường lặp lại khá nhiều.
- Nhận xét nhãn: Box người hẹp theo dáng nghiêng và có đủ chân. Box xe buýt bao cả gương, chưa thấy lỗi lớp rõ.
- Cần cải thiện kịch bản: Đổi góc xe buýt xuống 60–80° so với hướng camera. Thêm xe con cùng chiều ở phía đầu xe.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm cạnh tường đá, người ở gần bánh trước. Tường có vùng sáng mạnh, dưới đuôi xe chỉ lộ một mảnh xe con, cảnh vẫn vắng và khó thấy mưa.
- Nhận xét nhãn: Mảnh car dưới gầm cao 11 px, visibility 0,094, nên lọc. Nhãn người và xe buýt khớp vị trí.
- Cần cải thiện kịch bản: Cho xe con sang làn trống để lộ thân xe. Tăng mưa và chụp thêm lúc người vừa ra khỏi phía khuất đầu xe.

## Tổng kết cả lô

### 3 vấn đề lặp lại nhiều nhất

1. Bố cục khá giống nhau, chủ yếu là xe buýt nằm ngang và một người đi trước thân xe. Có 32 nhãn người nhìn thấy trong 30 ảnh, visibility đều từ 0,999 đến 1,0. Chỉ hai ảnh 8a6f0943.png và e04b23dc.png có thêm người. Như vậy vẫn thiếu cảnh người vừa ló ra sau xe buýt, vốn là trọng tâm của S-01.
2. Cảnh tối và đường bóng ướt xuất hiện nhiều, nhưng khó thấy hạt mưa. Các ảnh trong hầm hoặc dưới cầu thể hiện ánh đèn rõ hơn thời tiết. Cần xem lại log để biết các thông số mưa 42, mây 66 và sương 12 đã được áp dụng ra sao.
3. Ít xe con nhìn thấy rõ. Trong 14 nhãn car có box, một số chỉ còn vài pixel như 6×2, 3×3 hoặc 9×4 px. Giới hạn 40 xe và 20 người trên bản đồ chưa đảm bảo cảnh trong camera đủ đông. Một vài ảnh còn có cảm giác bánh xe buýt chưa sát mặt đường.

### Tình huống còn thiếu

- Người bị xe buýt che một phần, vừa ló ra ở mép xe hoặc đã bước vào làn xe camera.
- Trẻ em, người khác vóc dáng và trang phục, nhóm người đi cùng nhau, người điều khiển xe hai bánh.
- Mưa lớn rõ hơn, sương dày, ngược sáng, ngõ hẹp ban ngày và giờ tan tầm đông đúc trong bối cảnh Việt Nam.
- Xe con thấy rõ toàn thân, nhiều khoảng cách và góc xe buýt khác nhau. Cũng cần thêm ảnh người tối nhưng không bị che để so với ảnh người thực sự bị vật cản che.

### Đề xuất kịch bản cho lần chạy sau

- Giữ seed 1729 để đối chiếu, thử thêm 1730 và 1731. Giữ camera 960×540, cao 1,6 m, FOV 90°. Ghi lại cấu hình và vị trí xe để kiểm tra cùng ảnh.
- Thử mặt trời −8° và −12°, mưa 42 và 65–80, sương 12 và 40. Chụp phần lớn ở ngoài trời, giữ khoảng 20% cảnh dưới cầu hoặc cửa hầm.
- Đặt xe buýt cách camera 10, 14 và 18 m, góc 60°, 75° và 90° so với hướng camera. Kiểm tra bánh tiếp đất và chờ xe ổn định trước khi chụp.
- Lấy chuỗi ảnh người còn khuất, lộ 25%, 50%, 75% rồi toàn thân. Đổi mẫu người, trang phục, hướng đi và thêm người phụ sau xe buýt.
- Bố trí khoảng 3–8 xe và 2–5 người trong vùng camera, tùy cảnh và trong giới hạn tổng số của đề. Cho xe con chạy ra khỏi chỗ bị xe buýt che.
- Giữ nhãn gốc để đối chiếu. Khi làm tập huấn luyện, lọc riêng những mảnh quá nhỏ hoặc visibility thấp sau khi xem ảnh và overlay. Với người thiếu sáng, cần nhìn cả ảnh gốc vì visibility cao vẫn có thể rất khó nhận ra.
