# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 11 car, 3 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.6%. Có 2 instance có bbox và 14 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Thêm biến thể người đi bộ đi từ vỉa hè xuống lòng đường hoặc băng ngang trước đầu bus; thay đổi vị trí người và khoảng cách bus để tránh luôn xuất hiện gần giữa khung hình.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 29 car, 10 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 93.8%. Có 2 instance có bbox và 39 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Cho người đi bộ di chuyển cắt ngang phía trước hoặc phía sau bus thay vì đứng sát phần hông xe; bổ sung tình huống bus che khuất một phần người để kiểm tra điểm mù.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 5 car có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.7%. Có 2 instance có bbox và 5 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Thay đổi hướng chuyển động của người đi bộ (đi về phía camera, đi ngang, quay lưng) và thêm phương tiện phụ ở làn bên cạnh để cảnh không chỉ có một bus và một người.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 car, 1 bus; 23 car, 11 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 92.6%. Có 3 instance có bbox và 34 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Xe con ở làn bên phải đang khá nhỏ và xa; tạo thêm biến thể xe tiến gần camera hoặc đi cắt ngang, đồng thời cho người đi bộ băng qua từ vỉa hè bên trái.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 car, 1 bus; 2 car, 7 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.7%. Có 3 instance có bbox và 9 instance bbox=null. Cần kiểm tra overlay các bbox rất nhỏ: car (77x5px).
- Cần cải thiện kịch bản: Xe con chỉ lộ một dải rất mỏng ở sát phần dưới ảnh; cần tạo tình huống xe xuất hiện rõ hơn với nhiều mức che khuất có chủ đích, tránh đối tượng quá nhỏ khó đánh giá.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 8 car, 2 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.5%. Có 2 instance có bbox và 10 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Bổ sung người đi bộ thứ hai ở phía đối diện đường và một xe đi cùng chiều/ngược chiều; thay đổi vị trí bus trong làn để tăng độ đa dạng bố cục.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 2 car, 1 bus; 8 car, 2 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.6%. Có 4 instance có bbox và 10 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Xe con ở mép trái bị cắt bởi khung hình; nên có cả biến thể xe xuất hiện đầy đủ và biến thể chỉ lộ một phần, kèm người đi bộ đi từ lề đường sang.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 car, 1 bus; 13 car, 5 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.6%. Có 3 instance có bbox và 18 instance bbox=null. Cần kiểm tra overlay các bbox rất nhỏ: car (38x9px).
- Cần cải thiện kịch bản: Người đi bộ nằm sát vùng tối và mép trái cạnh bus nên dễ bị che khuất; tạo thêm tình huống người bước ra khỏi vùng khuất với mức sáng đủ để quan sát.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 2 car, 4 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.8%. Có 2 instance có bbox và 6 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Bối cảnh nhà phố hai bên khá rõ nhưng tương tác giao thông còn đơn giản; thêm người đi bộ băng qua đường và xe con chạy ở làn kế bên.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 1 car, 2 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.0%. Có 2 instance có bbox và 3 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Đường cong tạo cơ hội thử nghiệm tốt; bổ sung bus đang vào cua, xe khác xuất hiện ở đoạn khuất phía trước và người đi bộ đứng/di chuyển ở lề ngoài khúc cua.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 1 car có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.9%. Có 2 instance có bbox và 1 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Bổ sung thêm người đi bộ ở vỉa hè hoặc gần điểm dừng bus, đồng thời thay đổi hướng và tư thế người để tránh lặp lại một dáng đứng cạnh thân xe.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 21 car, 13 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 97.8%. Có 2 instance có bbox và 34 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Hai người ở gần phía trước/hông bus cần được đa dạng hóa khoảng cách và mức độ che khuất; thêm tình huống một người đi trước bus, người còn lại đứng chờ ở lề.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 2 car, 1 bus; 13 car, 11 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.9%. Có 4 instance có bbox và 24 instance bbox=null. Cần kiểm tra overlay các bbox rất nhỏ: car (80x6px), car (23x29px).
- Cần cải thiện kịch bản: Xe con ở phía trái xuất hiện một phần; tạo thêm tình huống xe đi ngang qua bus hoặc tiến vào giao lộ, đồng thời thay đổi vị trí người đi bộ khỏi vị trí trung tâm.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 car, 1 bus; 20 car, 10 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.7%. Có 3 instance có bbox và 30 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Xe con ở phía phải khá xa; bổ sung xe tiến gần hơn và người đi bộ băng qua giữa hai làn, có cả trường hợp bị bus che khuất một phần.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 30 car, 11 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.1%. Có 2 instance có bbox và 41 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Người đi bộ nằm sát đầu/đuôi bus ở phía phải; thêm tình huống người bất ngờ bước ra từ sau bus và thay đổi khoảng cách để kiểm tra khả năng phát hiện sớm.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đối tượng có bbox: 2 person, 1 bus; 2 car, 2 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 97.8%. Có 3 instance có bbox và 4 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Ảnh có nhiều người hơn các frame khác; nên mở rộng thành nhóm người đi bộ với hướng di chuyển và khoảng cách khác nhau, bao gồm một người bị che khuất một phần bởi bus.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 1 car có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.4%. Có 2 instance có bbox và 1 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Người đi bộ ở gần mép trái thân bus; bổ sung tình huống người đi bộ xuất hiện từ sau vật cản bên đường và đi cắt ngang trước mũi xe.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 14 car, 12 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.6%. Có 2 instance có bbox và 26 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Thay đổi vị trí người đi bộ khỏi vùng giữa thân bus; tạo tình huống người bước qua trước đầu xe và thêm phương tiện phụ để tăng tương tác trong cảnh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 4 car có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.8%. Có 2 instance có bbox và 4 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Bối cảnh ban đêm có ánh sáng đường phố; bổ sung mưa, mặt đường ướt và ánh đèn pha ở nhiều cường độ, nhưng vẫn giữ người đi bộ đủ rõ để đánh giá nhãn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 9 car, 5 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.6%. Có 2 instance có bbox và 14 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Bối cảnh đường hẹp giữa các tòa nhà phù hợp để thử điểm mù; thêm người đi bộ đi từ lối bên hông ra và xe con/xe máy đi ngược chiều.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 2 car, 1 bus; 1 car có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.5%. Có 4 instance có bbox và 1 instance bbox=null. Cần kiểm tra overlay các bbox rất nhỏ: car (6x2px).
- Cần cải thiện kịch bản: Xe con ở mép trái và bus ở giữa tạo bố cục nhiều phương tiện; bổ sung tình huống xe con cắt ngang đường hoặc bị bus che khuất một phần, cùng người đi bộ di chuyển ngang.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 14 car, 5 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 86.2%. Có 2 instance có bbox và 19 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Cột/hốc tối trong đường hầm che khuất đáng kể vùng bên trái; tạo thêm biến thể người đi bộ bước ra khỏi vùng khuất và bus đi qua vùng sáng–tối để kiểm tra độ ổn định quan sát.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 1 car có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.4%. Có 2 instance có bbox và 1 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Bổ sung xe con hoặc xe máy ở làn đối diện và thay đổi hướng đi của người; hiện tương tác chính vẫn tập trung vào một người đứng cạnh bus.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 1 car có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 66.0%. Có 2 instance có bbox và 1 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Trong đường hầm, một phần bus và người bị cột lớn che khuất; nên tạo các mức che khuất khác nhau và tình huống người đi bộ xuất hiện từ sau cột, tránh chỉ có một vị trí che cố định.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 2 car, 1 bus; 12 car, 1 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.7%. Có 4 instance có bbox và 13 instance bbox=null. Cần kiểm tra overlay các bbox rất nhỏ: car (3x3px).
- Cần cải thiện kịch bản: Vạch qua đường đã xuất hiện nhưng thiếu tình huống người đi bộ đang thực sự băng qua; bổ sung người đi từ hai phía, nhiều vị trí trên vạch và xe đang tiến đến gần.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 car, 1 bus; 1 car, 3 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.7%. Có 3 instance có bbox và 4 instance bbox=null. Cần kiểm tra overlay các bbox rất nhỏ: car (9x4px).
- Cần cải thiện kịch bản: Thêm người đi bộ ở hai bên đường và xe chạy ở làn đối diện; thay đổi vị trí bus để có cả cảnh bus ở xa, ở gần và lệch khỏi trung tâm.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 6 car, 6 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 79.7%. Có 2 instance có bbox và 12 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Người đi bộ nằm sát mép trái và vùng tối; tạo thêm biến thể người bước ra vùng sáng, đi ngang trước bus và xuất hiện ở các khoảng cách khác nhau.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đối tượng có bbox: 2 person, 1 bus; 22 car, 13 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.0%. Có 3 instance có bbox và 35 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Ảnh có người ở gần bus và một người ở rìa phải; cần bổ sung tương tác rõ giữa các người đi bộ, chẳng hạn một người băng qua còn người kia chờ ở lề.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 bus; 8 car, 2 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.2%. Có 2 instance có bbox và 10 instance bbox=null. Không phát hiện bbox cực nhỏ theo ngưỡng kiểm tra tự động.
- Cần cải thiện kịch bản: Người đi bộ đứng cạnh bus trên đường rộng; thêm xe con/xe máy ở làn bên cạnh và tình huống người đi bộ cắt ngang trước đầu bus thay vì chỉ đứng sát thân xe.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đối tượng có bbox: 1 person, 1 car, 1 bus; 25 car, 9 person có bbox=null theo metadata.
- Nhận xét nhãn: bus có bbox, visibility 98.5%. Có 3 instance có bbox và 34 instance bbox=null. Cần kiểm tra overlay các bbox rất nhỏ: car (81x11px).
- Cần cải thiện kịch bản: Bối cảnh ban đêm có vùng sáng mạnh bên phải; bổ sung biến thể mưa hoặc ánh sáng yếu hơn, đồng thời đặt người đi bộ ở cả hai bên bus để kiểm tra ảnh hưởng của chói sáng và bóng tối.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Bố cục xe buýt và người đi bộ lặp lại giữa nhiều frame, làm giảm tính đa dạng của dữ liệu.
  2. Một số đối tượng phụ xuất hiện ở rìa ảnh hoặc bị che khuất, cần chú ý tính đầy đủ và chính xác của annotation.
  3. Điều kiện ánh sáng ban đêm không đồng đều; một số frame có vùng tối làm giảm khả năng quan sát đối tượng nhỏ.

- Tình huống còn thiếu:
  1. Người đi bộ bước ra đột ngột từ phía sau xe buýt.
  2. Người đi bộ băng qua đường trong điều kiện mưa ban đêm rõ rệt.
  3. Hẻm đô thị hẹp có người đi bộ và xe đỗ hai bên.
  4. Sương mù và ánh sáng ngược.
  5. Giao thông đông đúc vào giờ cao điểm.

- Đề xuất kịch bản cho lần chạy sau:
  Tăng sự đa dạng về vị trí, hướng di chuyển và mức độ che khuất của người đi bộ. Thay đổi vị trí camera, khoảng cách xe buýt, mật độ phương tiện và điều kiện thời tiết. Bổ sung các tình huống người đi bộ xuất hiện bất ngờ, giao thông đông đúc, sương mù và mưa ban đêm để tăng khả năng tổng quát hóa của dữ liệu.
