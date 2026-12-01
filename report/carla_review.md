# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đèn đường chiếu sáng; mặt đường chỉ hơi ẩm, không thấy vệt mưa hay vũng nước, có lớp sương mỏng. Xe buýt nằm ngang chắn cả hai làn. Người đi bộ (áo liền quần kaki) đi ngang ngay trước thân xe, không bị che. Không thấy xe con nào dù kịch bản cho tối đa 40 xe. Bố cục đúng S-01, nhưng mưa và mật độ sai.
- Nhận xét nhãn: Mask bus và person ôm sát viền. Box bus kéo sang phải tới gương chiếu hậu nên rộng hơn thân xe khoảng 30 px; chấp nhận được nếu quy ước có tính gương.Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa từ 42 lên 70–80, thêm vệt mưa và vũng phản chiếu. Dời xe buýt ra tầm 10–12 m cho đúng spec.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Chập tối, đèn đường phía sau; mặt đường ướt, phản chiếu ánh đèn rõ. Lỗi mô phỏng: xe buýt spawn đè lên cây, gốc cây xuyên qua gầm, tán lá đâm vào cửa sổ. Bên phải là tường đá chắn. Người đi bộ đứng sát bánh trước bên phải, đang bước ra.
- Nhận xét nhãn: Bus vis 0.94 vì tán lá che phần cửa sổ trái; mask đã khoét lá, đúng về pixel. Nhưng cảnh phi vật lý (cây mọc xuyên xe) nên loại ảnh hoặc gắn cờ.
- Cần cải thiện kịch bản: Kiểm tra va chạm trước khi đặt xe buýt (so bounding box của xe với static mesh, bỏ điểm spawn có cây hoặc vỉa hè). Giữ mức mặt đường ướt như ảnh này cho tất cả.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, nhiều cột đèn, đèn tín hiệu đỏ phía xa; đường gần như khô, chỉ có sương mỏng. Xe buýt nằm ngang giữa giao lộ, người đàn ông áo kaki đi qua trước xe ở phía trái-giữa khung. Cảnh rất trống: không có xe, không có người khác, trong khi đèn đỏ đáng lẽ phải có xe chờ.
- Nhận xét nhãn: Box và mask của bus, person khớp nhau; Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư là chỗ hợp lý nhất để có xe chờ đèn: cho traffic manager đặt 10–15 xe quanh giao lộ, thêm 3–5 người đi trên vạch qua đường.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đuôi xe buýt chồng lên vỉa hè và gốc cây (cây đứng chen vào thân xe, không thật). Người đi bộ đứng trên mép vỉa hè cạnh bánh sau, chưa thật sự băng ra trước xe. Bên phải có một xe con đỏ bật đèn đang chạy, tường đá có đèn hắt. Đường hơi ướt.
- Nhận xét nhãn: Car #16 (129×39, vis 1.0) box sát, giữ. Bus thân cây che phần đuôi, mask khoét đúng thân cây. Person chồng lên đuôi xe nhưng đứng trước nên vis 1.0 là đúng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm trọn trong làn xe chạy, cách lề ≥ 0,5 m. Đặt điểm xuất phát của người ở mép đường bên kia để frame bắt được lúc đang băng qua, không phải lúc còn trên vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần, đuôi sát mép trái, đầu xe leo lên vỉa hè lát gạch có bồn hoa. Sau đầu xe là một ki-ốt màu đỏ (vật tĩnh, không phải xe). Đường khô, nền toà nhà cao tầng; người đi bộ ở giữa khung trước xe. Không thấy mưa.
- Nhận xét nhãn: Car #4 chỉ là dải, lộ qua gầm xe buýt, nên lọc hoặc đặt vùng ignore. Bus và person sát. ki-ốt đỏ không cần nhãn nhưng dễ gây false positive lớp bus, nên giữ làm negative.
- Cần cải thiện kịch bản: Dời xe buýt ra khoảng 10–12 m; kiểm tra cả 4 bánh nằm trên mặt đường chứ không trên vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu nhà dân 2 tầng, đường rộng nhiều vạch, mặt đường khô có vài mảng tối; tường rào bê tông bên trái. Người đi bộ ở phía phải trước xe. Không có xe hay người khác, không thấy mưa.
- Nhận xét nhãn: Box bus kéo đến gương, rộng hơn thân xe. Person sát,  10 đối tượng ẩn cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Khu dân cư nên có xe đỗ ven đường và 2–3 người trên vỉa hè. Tăng mưa để thấy hạt mưa dưới ánh đèn đường.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường cạnh toà nhà gạch đỏ, có đèn tín hiệu. Bên trái có một xe con màu xanh đen ở làn bên kia. Dưới gầm xe buýt có ánh đèn hậu đỏ hắt xuống đường: xe con dẫn đầu bị xe buýt che gần hết. Mặt đường ẩm nhẹ, người đi bộ ở giữa-phải trước xe.
- Nhận xét nhãn: Car sát, giữ dù bị cắt ở mép trái ảnh. Car #7 nên lọc hoặc đặt ignore vì mô hình không học được gì từ một dải bánh xe. Person và bus tốt.
- Cần cải thiện kịch bản: Đặt xe con dẫn đầu lệch làn để ở một số frame nó lộ 30–60% thân, thay vì luôn nằm gọn sau xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm/bãi đỗ ngầm: trần bê tông, tường gạch trắng chiếu đèn huỳnh quang. Ở đây không thể có mưa, sai S-01. Đuôi xe buýt đâm xuyên vào trụ bê tông bên trái. Sàn có vũng nước loang (do thông số wetness, trong hầm thì không hợp lý). Người đi bộ đứng sát trụ, trước đuôi xe.
- Nhận xét nhãn: Car #2 là dải 38×9 px, vis 0.03, cần lọc. Bus vis 0.99 dù phần đuôi nằm lọt trong trụ: phần bị trụ "nuốt" không được tính là che khuất, nên visibility sai về bản chất. Person tốt
- Cần cải thiện kịch bản: Loại các điểm spawn trong hầm/dưới mái che. Kiểm tra va chạm xe buýt với static mesh trước khi chụp.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có dãy nhà trắng gắn cục nóng điều hoà; đường có lớp bóng ướt nhẹ ở bên trái. Đầu xe buýt chạm mép vỉa hè; người đi bộ đi qua gần đầu xe bên phải. Hoàn toàn không có xe cộ khác.
- Nhận xét nhãn: Box và mask khớp; person vis 1.0, giữ. 6 đối tượng ẩn cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cho xe đỗ dọc lề phải; thêm người đi bộ khác kiểu (trẻ em, người mặc áo mưa, che ô) cho hợp cảnh mưa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu ngoại ô đường cong, bãi cỏ, nhà gỗ, cây; bánh trước xe buýt nằm trên lối vào nhà và bãi cỏ. Đường khô, loang mảng, sương nhẹ. Người đi bộ ở phía trái-giữa, ngay trước bánh sau. Nền ngoại ô này khác các ảnh còn lại, tốt cho đa dạng.
- Nhận xét nhãn: Box và mask sát; person 45×129, vis 1.0. 3 đối tượng ẩn cần lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đường cong khu dân cư hẹp: nên đặt xe buýt dọc làn như đang dừng đón khách, thay vì ngang đường.Giữ nền này

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường ven tường gạch, cây lá vàng, cột đèn; mặt đường loang bóng ướt và sương khá rõ, gần không khí đêm mưa nhất trong nhóm ảnh ngoài trời, nhưng vẫn không thấy hạt mưa. Đầu xe buýt sát lề cỏ, người đi giữa khung.
- Nhận xét nhãn: Bus 544×239, person 38×115 sát. Trong file chỉ có 3 actor (1 ẩn), tức gần như không có giao thông. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bật traffic manager cho khu vực này. Thử mưa 80 + sương 25 ở một phần frame để có dải điều kiện thời tiết.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố chung cư nhiều tầng có cửa cuốn; xe buýt rất gần (~5 m), người đi bộ đi ngay trước bánh sau bên trái. Đường khô, vạch vàng đôi. File có 36 actor nhưng chỉ bus và người chính lọt vào khung.
- Nhận xét nhãn: Person chồng lên bánh xe buýt, mask tách đúng; box 52×146. Bus box sát mép trái (x=46) nhưng không bị cắt. 34 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Đưa xe buýt ra 10–12 m. Spawn xe ngay trong FOV camera (bán kính 50 m quanh ego) thay vì rải ngẫu nhiên khắp bản đồ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường cạnh tường đá, đèn hắt tạo vòng sáng chói trên tường; mặt đường ướt phản chiếu đèn. Đầu xe buýt gần chạm tường. Sau đuôi xe có một xe con bật đèn pha, chỉ lộ phần đầu. Người đi bộ ở giữa-phải.
- Nhận xét nhãn: Car #17 chỉ 23×29 px, vis 0.27: nhỏ và bị che phần lớn, nhưng đèn pha nhìn rõ, nên giữ kèm cờ occluded (hoặc lọc nếu đặt ngưỡng vis ≥ 0.3). Car #2 là dải 80×6, vis 0.03, cần lọc.
- Cần cải thiện kịch bản: Nền tường đá + đèn hắt này lặp lại ở ảnh 02, 04, 14, 15, 30. Giảm số frame ở cùng vị trí, rải điểm spawn ra nhiều đoạn đường của Town03.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Cùng khu tường đá như ảnh 13 (nền lặp). Bên phải có xe thể thao đỏ bật đèn đang chạy; cột đèn và vỉa hè bên trái. Người đi bộ ở phía trái, trước bánh sau. Đường tương đối khô.
- Nhận xét nhãn: Car #14 181×59, vis 0.97, nhưng bị cắt ở mép phải ảnh (x+w=960). Vis 0.97 không phản ánh việc bị cắt khung, nên cần thêm cờ truncated. Bus và person sát.
- Cần cải thiện kịch bản: Thêm thuộc tính truncated vào nhãn. Đổi sang vị trí cảnh khác vì nền này đã quá nhiều.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại khu tường đá (nền lặp). Đầu xe buýt áp sát tường; người đi bộ ở mép phải, sát bánh trước, gần như đã đi hết thân xe. Đường ướt có phản chiếu. Không có xe khác (41 actor đều khuất).
- Nhận xét nhãn: Person 38×122 sát đầu xe, mask tách tốt. Bus vis 0.98. Ổn, không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm frame lúc người vừa ló ra từ sau đầu xe (vis 0.3–0.6). Đây là ca nguy hiểm nhất của S-01 mà lô chưa có.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Phố nhà đá, công viên có ghế, bụi cây. Ngoài người áo kaki ở bánh trước còn có một người nữ áo xanh lá đứng trên vỉa hè bên phải; đây là một trong hai ảnh có người thứ hai. Đường hơi ướt, có đốm sáng.
- Nhận xét nhãn: Person #7 53×187, vis 1.0, sát. Box bus kéo tới gương (x≈771) chồng lên box person #7; nếu box bus không tính gương thì hai box sẽ tách bạch hơn khi train và chạy NMS. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tạo thêm frame có 2–5 người khác ngoại hình. Cho người #7 bước xuống lòng đường ở một vài frame.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng, tường gạch và giàn thép phía sau; mặt đường có vết ướt loang. Xe buýt gần (~5 m). Người đi bộ ở bánh sau bên trái, quay mặt sang phải như phần lớn các ảnh khác.
- Nhận xét nhãn: Person 53×148, bus 656×298 sát. Chỉ có 3 actor (1 ẩn). Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ giao thông. Cho người đi cả hai chiều (trái→phải và phải→trái); hiện gần như toàn bộ lô đi cùng một hướng.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Khu dân cư có hàng rào gỗ, bụi cây, mũi tên rẽ trên đường. Xe buýt gần nhất lô (~4,8 m, box rộng 726 px); người đi giữa khung. Mặt đường khô, có đốm sáng phản chiếu.
- Nhận xét nhãn: Person 52×163, bus box chiếm 76% chiều ngang. Box và mask sát. 26 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Xe buýt quá gần nên khung hình chỉ còn xe buýt. Đẩy ra 10–12 m để thấy bối cảnh và các xe phía sau.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư khu nhà gạch, đèn tín hiệu đỏ ở cả hai phía; xe buýt nằm ngay trên vạch dừng giữa giao lộ. Người đứng nghiêng người, gần như đứng yên. Đường hơi ướt.
- Nhận xét nhãn: Person chỉ 27×126 (dáng nghiêng), vẫn trên ngưỡng 20 px, giữ. Bus 582×237 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư đang đèn đỏ mà không có xe chờ: spawn xe dừng ở vạch, thêm người đang qua đường.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn/đường trên cao; đầu xe buýt cắm xuyên vào trụ cầu bên phải. Đường ướt bóng. Người đi qua gần đầu xe. Dưới mái cầu thì mưa không rơi tới, không hợp S-01.
- Nhận xét nhãn: Bus vis 0.99 dù đầu xe lẫn vào trụ; giống ảnh 08, visibility không phản ánh lỗi xuyên vật thể. Person 41×128 tốt.
- Cần cải thiện kịch bản: Kiểm tra xe buýt có chồng lên static geometry không trước khi chụp; loại vùng dưới cầu cạn.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường rộng, phía sau có đường ray trên cao; bên trái có xe con bật đèn pha đi ra từ sau đuôi xe buýt, ca che khuất xe con khá tốt. Đường ướt phản chiếu đèn pha. Người đi bên trái, trước bánh sau.
- Nhận xét nhãn: Car #4 129×77, vis 0.58, hợp lý, giữ kèm cờ occluded. Car #2 chỉ 6×2 px (9 px, vis 0.001), bắt buộc lọc; nhãn chữ "car #2" vẫn hiện trên overlay gây nhiễu.
- Cần cải thiện kịch bản: Ảnh tốt cho ca xe con bị che; nên tạo thêm frame xe con lộ 30–70% thân.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm (tường gạch men, đèn ống trên trần), không thể có mưa, sai S-01. Đuôi xe buýt ngập vào vách bê tông bên trái. Người đi phía phải trước bánh trước. Ánh sáng là đèn hầm trắng vàng, không phải ánh chập tối.
- Nhận xét nhãn: Bus vis 0.86 do vách che, mask khoét đúng, nhưng bản chất là xe xuyên tường. Person 44×137 sát. 19 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Loại các điểm spawn trong hầm Town03; kiểm tra va chạm xe buýt.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới kết cấu đường trên cao, có ghế đá, hàng cây bụi, cửa kính cửa hàng bên phải; đầu xe buýt trên vỉa hè. Đường bóng ướt phản chiếu rõ. Người đi giữa khung. Có mái che phía trên nên không có lý do để đường ướt.
- Nhận xét nhãn: Box và mask sát; person 49×153. Chỉ 3 actor (1 ẩn), gần như trống.
- Cần cải thiện kịch bản: Thêm xe và người; hạn chế vị trí dưới cầu cạn hoặc chỉ dùng vị trí ở mép, chỗ mưa vẫn hắt tới.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm tối, dãy trụ phía sau; một trụ bê tông lớn xuyên qua giữa thân xe buýt, lỗi va chạm rõ nhất lô. Người đi bộ đứng trong bóng tối trước trụ, mắt thường gần như không phân biệt được. Không có mưa, sai S-01.
- Nhận xét nhãn: Bus vis 0.66, bị trụ tách làm hai mảnh, box gộp cả hai: đúng quy ước. Person vis 1.0, 53×150: mẫu khó về độ tương phản thấp, có giá trị nhưng cảnh phi vật lý. Đề xuất loại ảnh.
- Cần cải thiện kịch bản: Loại điểm spawn trong garage. Nếu cần ca tối, tương phản thấp thì dùng đoạn đường phố ít đèn ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối và nhiều sương nhất, có vạch qua đường (zebra), sát S-01 nhất: người đang đi trên vạch trước xe buýt, phía sau có xe con đỏ bật đèn pha, ánh đỏ phản chiếu trên mặt đường ướt. Vẫn không thấy vệt mưa.
- Nhận xét nhãn: Car #6 57×36, vis 0.46, giữ kèm cờ occluded. Car #2 3×3 px, vis 0.002, cần lọc. Person 33×117 sát dù ảnh tối.
- Cần cải thiện kịch bản: Lấy ảnh này làm mẫu chuẩn về độ tối, sương và vạch qua đường, áp cho phần lớn lô; chỉ cần thêm mưa thật.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường ray trên cao, đầu xe buýt sát toà nhà bên phải; đường bóng ướt. Xa phía trái có một xe rất nhỏ. Người đi giữa khung.
- Nhận xét nhãn: Car #4 chỉ 9×4 px (vis 1.0), dưới ngưỡng 20×20, cần lọc. Person 48×146, bus 654×279 tốt.
- Cần cải thiện kịch bản: Spawn xe ở cự ly 15–40 m trong FOV để có xe cỡ trung, thay vì chỉ có xe tí hon ở xa hoặc xe bị che dưới gầm.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối; khối tường đen bên trái che đuôi xe buýt, đuôi xe như chui vào tường. Người đi bộ đứng sát tường ở bánh sau, tương phản thấp. Đường ướt có vệt đèn. Ego không bật đèn pha nên mặt đường phía trước tối hẳn.
- Nhận xét nhãn: Bus vis 0.80 do tường che; box 492×243 nhỏ nhất lô. Person 29×131, mask sát dù nằm đè lên bánh xe. Có thể giữ như ca khó về ánh sáng nhưng phải ghi chú lỗi xuyên tường.
- Cần cải thiện kịch bản: Bật đèn pha cho xe ego và các xe khác. Kiểm tra va chạm xe buýt với tường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố toà nhà, có thêm người đàn ông áo sơ mi caro đứng trên vỉa hè bên phải; xa bên trái có kiosk màu vàng (vật tĩnh). Người chính đứng ở đầu xe, quay về phía camera. Đường khô và khá sáng, không giống đêm mưa.
- Nhận xét nhãn: Person #29 40×92, vis 1.0, giữ. Kiosk không cần nhãn. Person #3 53×152 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cho người phụ như #29 bước xuống lòng đường; đa dạng trang phục (áo mưa, ô).

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư, đèn vàng; cột đèn đứng ngay trước đầu xe buýt. Đường khô, sương nhẹ. Người đi giữa-trái, trước bánh sau. Không có xe nào ở ngã tư.
- Nhận xét nhãn: Bus box bao cả gương, cột đèn không bị tính vào mask: đúng. Person 40×131 sát. 10 đối tượng ẩn cần lọc.
- Cần cải thiện kịch bản: Thêm xe chạy qua và xe chờ ở ngã tư; tăng mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đúng khu tường đá + đèn hắt của ảnh 13. Xe dẫn đầu nằm sau xe buýt, chỉ thấy ánh đèn hậu đỏ hắt dưới gầm. Người đi phía phải, trước bánh trước. Đường hơi ướt.
- Nhận xét nhãn: Car #2 là dải 81×11, vis 0.09, cần lọc. Bus và person sát.
- Cần cải thiện kịch bản: Giới hạn ≤ 3 frame cho mỗi đoạn đường để giảm trùng nền.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không ra được "đêm mưa":** 30/30 ảnh không có vệt mưa hay giọt nước trên ống kính; chỉ khoảng một nửa có mặt đường ướt. 3 ảnh ở trong hầm/garage (08, 22, 24) và 3 ảnh dưới cầu cạn (20, 23, 26), là những nơi mưa không rơi tới. Không ảnh nào có đèn pha của xe ego, phần lớn ảnh sáng đều như ban ngày âm u.
  2. **Xe buýt đặt phi thực tế:** cùng một mẫu xe, cùng tư thế vuông góc với đường, cùng góc chụp hông xe ở 30/30 ảnh. Cự ly ước 5–7 m (box rộng , xe dài ~7 m), gần hơn mức 10–12 m yêu cầu. Xe xuyên vào cây, trụ hoặc tường ở các ảnh 02, 04, 08, 20, 22, 24, 27 và leo lên vỉa hè ở 05, 09, 10, 23.
  3. **Người và giao thông nghèo nàn:** người chính là cùng một nhân vật (áo liền quần kaki) ở 30/30 ảnh, luôn vis 1.0, nên không có ca nào bị xe buýt che một phần, trái với mục đích của S-01. Chỉ 2 ảnh có người thứ hai (16, 28), đều đứng trên vỉa hè. 19/30 ảnh không có xe con nào nhìn thấy. Trong 14 box car, chỉ 5 box dùng được ; 8 box là mảnh vụn dưới gầm hoặc xe tí hon cần lọc (2b359456 #4, 3c3a5540 #7, 40394169 #2, 659549ba #2, a3cc7d29 #2, cac46a37 #2, d5f2d73a #4, f49a4e3a #2), 659549ba #17 ở sát ngưỡng.
- Tình huống còn thiếu: Người ló ra một phần từ đầu/đuôi xe buýt (vis 0.2–0.7); người đi từ phải sang trái, chạy, trẻ em, người che ô hoặc mặc áo mưa; nhiều người cùng lúc trên vạch qua đường. Xe buýt dọc làn đang dừng đón khách hoặc đặt chéo. Xe con cỡ trung ở 15–40 m và xe ngược chiều bật đèn pha gây chói. Mưa thật có vệt mưa và vũng nước; nhiều mức tối khác nhau. Xe bị cắt ở mép khung.
- Đề xuất kịch bản cho lần chạy sau:
  - **Thời tiết/ánh sáng:** mưa 70–90, precipitation_deposits 60–80, wetness 80–100, sương ngẫu nhiên 10–30, mây 80; độ cao mặt trời ngẫu nhiên từ −5° đến −20°. Bật đèn pha cho xe ego và mọi xe khác; nếu được thì thêm hiệu ứng giọt nước trên ống kính.
  - **Xe buýt:** cự ly ngẫu nhiên 10–14 m; 50% frame đặt dọc hoặc chéo (yaw lệch đường 0–30°), 50% nằm ngang. Chỉ spawn trên waypoint lane_type = Driving, kiểm tra bounding box không chồng lên static mesh (cây, trụ, tường, vỉa hè). Loại vùng hầm, garage và dưới cầu cạn
  - **Người đi bộ:** chọn ngẫu nhiên từ toàn bộ blueprint walker (≥ 10 kiểu, có trẻ em), đi cả hai chiều, có người chạy. Canh thời điểm chụp để ~30% frame người đang ló ra từ sau xe buýt (vis 0.2–0.7); thêm 2–5 người phụ, một phần đi xuống lòng đường.
  - **Mật độ và nền:** spawn 5–10 xe trong bán kính 50 m quanh ego (không rải khắp bản đồ), có xe chờ ở ngã tư và xe ngược chiều. Tối đa 3 frame cho mỗi vị trí, ít nhất 30 vị trí khác nhau.
  - **Nhãn:** tự động bỏ object có bbox null; lọc hoặc đặt ignore cho box vis < 0.2 hoặc nhỏ hơn 20×20 px; thêm cờ occluded và truncated;ghi rõ quy ước.
