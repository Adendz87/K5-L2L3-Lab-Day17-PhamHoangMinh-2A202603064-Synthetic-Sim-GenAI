# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

\1- Hiện trạng: Bus màu vàng chiếm phần lớn trung tâm khung hình; một người đứng sát hông xe. Đường đô thị có vạch kẻ và các công trình hai bên.\n- Nhận xét nhãn: Bus có box 579×242 px, visibility 98.6%; person có box 42×128 px, visibility 100%. Các instance car/person không có bbox được ghi nhận visibility 0, phù hợp trường hợp bị che khuất hoàn toàn.\n- Cần cải thiện kịch bản: Thêm biến thể người đi bộ đi từ vỉa hè xuống lòng đường hoặc băng ngang trước đầu bus; thay đổi vị trí người và khoảng cách bus để tránh luôn xuất hiện gần giữa khung hình.

\1- Hiện trạng: Bus ở gần camera, chiếm phần lớn khung hình; một người đứng cạnh thân xe. Bên phải là tường/công trình sát đường.\n- Nhận xét nhãn: Bus có box 659×271 px, visibility 93.8%; person có box 48×145 px, visibility 100%. Nhiều instance car/person có bbox null và visibility 0; không nên xem mặc định là lỗi bỏ sót.\n- Cần cải thiện kịch bản: Cho người đi bộ di chuyển cắt ngang phía trước hoặc phía sau bus thay vì đứng sát phần hông xe; bổ sung tình huống bus che khuất một phần người để kiểm tra điểm mù.

\1- Hiện trạng: Bus nằm giữa đường đô thị vào buổi tối; một người đứng gần phần giữa thân xe. Hai bên có nhà và hệ thống chiếu sáng.\n- Nhận xét nhãn: Bus có box 569×240 px, visibility 98.7%; person có box 40×120 px, visibility 99.9%. Các instance car không có bbox hiển thị; dữ liệu ghi visibility 0.\n- Cần cải thiện kịch bản: Thay đổi hướng chuyển động của người đi bộ (đi về phía camera, đi ngang, quay lưng) và thêm phương tiện phụ ở làn bên cạnh để cảnh không chỉ có một bus và một người.

\1- Hiện trạng: Bus nằm lệch về bên trái trên đường phố; một người đứng sát đầu xe. Một xe con màu xanh xuất hiện ở phía phải, khá thấp trong khung hình.\n- Nhận xét nhãn: Bus có box 533×230 px, visibility 92.6%; person có box 44×123 px, visibility 100%. Car phía phải có box 129×39 px, visibility 100%; các instance còn lại có bbox null.\n- Cần cải thiện kịch bản: Xe con ở làn bên phải đang khá nhỏ và xa; tạo thêm biến thể xe tiến gần camera hoặc đi cắt ngang, đồng thời cho người đi bộ băng qua từ vỉa hè bên trái.

\1- Hiện trạng: Bus rất lớn và gần camera, một người đứng sát thân xe; một phần xe khác chỉ lộ ở sát mép dưới ảnh.\n- Nhận xét nhãn: Bus có box 713×316 px, visibility 98.7%; person có box 46×156 px, visibility 99.9%. Car có box 77×5 px nhưng visibility chỉ 1.2%, cần lưu ý đây là vùng hiển thị rất mỏng.\n- Cần cải thiện kịch bản: Xe con chỉ lộ một dải rất mỏng ở sát phần dưới ảnh; cần tạo tình huống xe xuất hiện rõ hơn với nhiều mức che khuất có chủ đích, tránh đối tượng quá nhỏ khó đánh giá.

\1- Hiện trạng: Bus chiếm phần lớn chiều ngang ảnh trên đoạn đường đô thị; một người đứng gần giữa thân xe. Bối cảnh có nhà và đường nhánh hai bên.\n- Nhận xét nhãn: Bus có box 628×255 px, visibility 98.5%; person có box 44×138 px, visibility 100%. Các instance car/person còn lại có bbox null và visibility 0.\n- Cần cải thiện kịch bản: Bổ sung người đi bộ thứ hai ở phía đối diện đường và một xe đi cùng chiều/ngược chiều; thay đổi vị trí bus trong làn để tăng độ đa dạng bố cục.

\1- Hiện trạng: Bus ở giữa đường, một người đứng gần thân xe; một xe con màu xanh bị cắt ở mép trái khung hình.\n- Nhận xét nhãn: Bus có box 554×228 px, visibility 98.6%; person có box 38×119 px, visibility 100%. Car ở mép trái có box 207×71 px, visibility 93.5%; một box car khác chỉ 82×18 px, visibility 18.3%.\n- Cần cải thiện kịch bản: Xe con ở mép trái bị cắt bởi khung hình; nên có cả biến thể xe xuất hiện đầy đủ và biến thể chỉ lộ một phần, kèm người đi bộ đi từ lề đường sang.

\1- Hiện trạng: Bus xuất hiện trong khu vực đường tối, một người đứng gần phía trước thân xe; ánh sáng giữa vùng tối và vùng sáng khá chênh lệch.\n- Nhận xét nhãn: Bus có box 606×260 px, visibility 98.6%; person có box 49×138 px, visibility 100%. Một instance car có box 38×9 px, visibility 3.1%, rất nhỏ và khó đánh giá; các instance khác không có bbox.\n- Cần cải thiện kịch bản: Người đi bộ nằm sát vùng tối và mép trái cạnh bus nên dễ bị che khuất; tạo thêm tình huống người bước ra khỏi vùng khuất với mức sáng đủ để quan sát.

\1- Hiện trạng: Bus nằm trên đường phố giữa các tòa nhà; một người đứng sát thân xe. Bối cảnh nhà phố hai bên khá rõ.\n- Nhận xét nhãn: Bus có box 614×275 px, visibility 98.8%; person có box 43×133 px, visibility 100%. Các instance car/person khác có bbox null và visibility 0.\n- Cần cải thiện kịch bản: Bối cảnh nhà phố hai bên khá rõ nhưng tương tác giao thông còn đơn giản; thêm người đi bộ băng qua đường và xe con chạy ở làn kế bên.

\1- Hiện trạng: Bus chạy trên đoạn đường cong; một người đứng sát thân xe. Hai bên đường có cây xanh và khu dân cư.\n- Nhận xét nhãn: Bus có box 604×255 px, visibility 98%; person có box 45×129 px, visibility 100%. Có thêm instance person không có bbox hiển thị, visibility 0.\n- Cần cải thiện kịch bản: Đường cong tạo cơ hội thử nghiệm tốt; bổ sung bus đang vào cua, xe khác xuất hiện ở đoạn khuất phía trước và người đi bộ đứng/di chuyển ở lề ngoài khúc cua.

\1- Hiện trạng: Bus nằm giữa đường, một người đứng gần bánh sau và thân xe; phía sau có cây và công trình ven đường.\n- Nhận xét nhãn: Bus có box 544×239 px, visibility 98.9%; person có box 38×115 px, visibility 100%. Instance car không có bbox hiển thị, visibility 0.\n- Cần cải thiện kịch bản: Bổ sung thêm người đi bộ ở vỉa hè hoặc gần điểm dừng bus, đồng thời thay đổi hướng và tư thế người để tránh lặp lại một dáng đứng cạnh thân xe.

\1- Hiện trạng: Bus ở rất gần camera, một người đứng sát phần trước/hông xe; phía sau là đường phố với các tòa nhà.\n- Nhận xét nhãn: Bus có box 680×302 px, visibility 97.8%; person có box 52×146 px, visibility 100%. Nhiều instance car/person có bbox null, visibility 0; cần hiểu theo trạng thái che khuất trong dữ liệu.\n- Cần cải thiện kịch bản: Hai người ở gần phía trước/hông bus cần được đa dạng hóa khoảng cách và mức độ che khuất; thêm tình huống một người đi trước bus, người còn lại đứng chờ ở lề.

\1- Hiện trạng: Bus ở giữa khung hình, một người đứng cạnh thân xe; vùng đèn sáng mạnh ở phía phải tạo tương phản rõ với nền tối.\n- Nhận xét nhãn: Bus có box 533×216 px, visibility 98.9%; person có box 36×113 px, visibility 100%. Một car có box 80×6 px, visibility 2.8%; một car khác 23×29 px, visibility 26.5%, đều là đối tượng hiển thị hạn chế.\n- Cần cải thiện kịch bản: Xe con ở phía trái xuất hiện một phần; tạo thêm tình huống xe đi ngang qua bus hoặc tiến vào giao lộ, đồng thời thay đổi vị trí người đi bộ khỏi vị trí trung tâm.

\1- Hiện trạng: Bus nằm giữa đường, một người đứng sát thân xe; một xe con màu xanh xuất hiện ở rìa phải ảnh.\n- Nhận xét nhãn: Bus có box 615×263 px, visibility 98.7%; person có box 48×140 px, visibility 100%. Car ở rìa phải có box 181×59 px, visibility 96.8%, các instance car khác không có bbox.\n- Cần cải thiện kịch bản: Xe con ở phía phải khá xa; bổ sung xe tiến gần hơn và người đi bộ băng qua giữa hai làn, có cả trường hợp bị bus che khuất một phần.

\1- Hiện trạng: Bus nằm lệch về bên trái, một người đứng gần phần đuôi xe ở phía phải; vỉa hè và tường chạy dọc bên đường.\n- Nhận xét nhãn: Bus có box 564×230 px, visibility 98.1%; person có box 38×122 px, visibility 99.9%. Các instance car/person khác có bbox null và visibility 0.\n- Cần cải thiện kịch bản: Người đi bộ nằm sát đầu/đuôi bus ở phía phải; thêm tình huống người bất ngờ bước ra từ sau bus và thay đổi khoảng cách để kiểm tra khả năng phát hiện sớm.

\1- Hiện trạng: Bus chiếm phần lớn khung hình; có hai người đi bộ ở phía bên phải xe, một người gần thân xe và một người ở sát lề.\n- Nhận xét nhãn: Bus có box 629×271 px, visibility 97.8%; hai person có bbox lần lượt 48×145 px và 53×187 px, đều visibility gần 100%. Các instance khác không có bbox hiển thị.\n- Cần cải thiện kịch bản: Ảnh có nhiều người hơn các frame khác; nên mở rộng thành nhóm người đi bộ với hướng di chuyển và khoảng cách khác nhau, bao gồm một người bị che khuất một phần bởi bus.

\1- Hiện trạng: Bus ở giữa đường; một người đứng gần phía trái thân xe. Bối cảnh đường phố có cây và công trình ven đường.\n- Nhận xét nhãn: Bus có box 656×298 px, visibility 98.4%; person có box 53×148 px, visibility 100%. Dữ liệu không ghi nhận bbox car hiển thị trong ảnh.\n- Cần cải thiện kịch bản: Người đi bộ ở gần mép trái thân bus; bổ sung tình huống người đi bộ xuất hiện từ sau vật cản bên đường và đi cắt ngang trước mũi xe.

\1- Hiện trạng: Bus rất lớn ở giữa khung hình, một người đứng sát thân xe; nền đường và vạch kẻ nhìn rõ.\n- Nhận xét nhãn: Bus có box 726×292 px, visibility 98.6%; person có box 52×163 px, visibility 100%. Các instance car/person khác có bbox null và visibility 0.\n- Cần cải thiện kịch bản: Thay đổi vị trí người đi bộ khỏi vùng giữa thân bus; tạo tình huống người bước qua trước đầu xe và thêm phương tiện phụ để tăng tương tác trong cảnh.

\1- Hiện trạng: Bối cảnh ban đêm với đèn đường và nhà phố; bus nằm giữa ảnh, một người đứng sát thân xe.\n- Nhận xét nhãn: Bus có box 582×237 px, visibility 98.8%; person có box 27×126 px, visibility 100%. Box người tương đối hẹp; các instance car còn lại không có bbox hiển thị.\n- Cần cải thiện kịch bản: Bối cảnh ban đêm có ánh sáng đường phố; bổ sung mưa, mặt đường ướt và ánh đèn pha ở nhiều cường độ, nhưng vẫn giữ người đi bộ đủ rõ để đánh giá nhãn.

\1- Hiện trạng: Bus chạy trên đoạn đường hẹp giữa các công trình; một người đứng gần phía phải thân xe. Không gian hai bên đường khá sát.\n- Nhận xét nhãn: Bus có box 594×258 px, visibility 98.6%; person có box 41×128 px, visibility 100%. Các instance car/person khác có bbox null và visibility 0.\n- Cần cải thiện kịch bản: Bối cảnh đường hẹp giữa các tòa nhà phù hợp để thử điểm mù; thêm người đi bộ đi từ lối bên hông ra và xe con/xe máy đi ngược chiều.

\1- Hiện trạng: Bus ở giữa đường; một người đứng sát phần đầu xe. Một xe con màu xanh xuất hiện ở mép trái, bị cắt một phần bởi khung hình.\n- Nhận xét nhãn: Bus có box 687×271 px, visibility 98.5%; person có box 54×154 px, visibility 100%. Car bên trái có box 129×77 px, visibility 58%; một box car khác chỉ 6×2 px, visibility 0.1%, cần lưu ý chất lượng vùng hiển thị.\n- Cần cải thiện kịch bản: Xe con ở mép trái và bus ở giữa tạo bố cục nhiều phương tiện; bổ sung tình huống xe con cắt ngang đường hoặc bị bus che khuất một phần, cùng người đi bộ di chuyển ngang.

\1- Hiện trạng: Bus và người đi bộ nằm trong đường hầm; một cột lớn ở bên trái che khuất một phần cảnh, tạo vùng tối rõ rệt.\n- Nhận xét nhãn: Bus có box 552×249 px, visibility 86.2%; person có box 44×137 px, visibility 100%. Box bus có visibility thấp hơn đa số ảnh khác, phù hợp với hiện tượng che khuất bởi cấu trúc đường hầm.\n- Cần cải thiện kịch bản: Cột/hốc tối trong đường hầm che khuất đáng kể vùng bên trái; tạo thêm biến thể người đi bộ bước ra khỏi vùng khuất và bus đi qua vùng sáng–tối để kiểm tra độ ổn định quan sát.

\1- Hiện trạng: Bus nằm giữa đường phố, một người đứng sát phần thân xe; hai bên có công trình và vỉa hè.\n- Nhận xét nhãn: Bus có box 683×282 px, visibility 98.4%; person có box 49×153 px, visibility 100%. Không có bbox car hiển thị trong dữ liệu của ảnh này.\n- Cần cải thiện kịch bản: Bổ sung xe con hoặc xe máy ở làn đối diện và thay đổi hướng đi của người; hiện tương tác chính vẫn tập trung vào một người đứng cạnh bus.

\1- Hiện trạng: Bus đi qua đường hầm; một cột lớn ở giữa ảnh che khuất phần đáng kể thân xe và người đi bộ nằm gần vùng tối.\n- Nhận xét nhãn: Bus có box 628×274 px, visibility 66%, thấp nhất trong nhóm; person có box 53×150 px, visibility 100%. Box bus cần được hiểu trong bối cảnh bị che khuất, không kết luận sai chỉ từ phần mask nhìn thấy.\n- Cần cải thiện kịch bản: Trong đường hầm, một phần bus và người bị cột lớn che khuất; nên tạo các mức che khuất khác nhau và tình huống người đi bộ xuất hiện từ sau cột, tránh chỉ có một vị trí che cố định.

\1- Hiện trạng: Bus xuất hiện trên đường có vạch qua đường; một người đứng cạnh xe và một xe con màu xanh lộ ra ở phía phải.\n- Nhận xét nhãn: Bus có box 547×248 px, visibility 98.7%; person có box 33×117 px, visibility 100%. Car bên phải có box 57×36 px, visibility 45.7%; một instance car khác chỉ 3×3 px, visibility 0.2%, rất khó quan sát.\n- Cần cải thiện kịch bản: Vạch qua đường đã xuất hiện nhưng thiếu tình huống người đi bộ đang thực sự băng qua; bổ sung người đi từ hai phía, nhiều vị trí trên vạch và xe đang tiến đến gần.

\1- Hiện trạng: Bus nằm giữa đường phố, một người đứng sát thân xe; một phần xe con rất nhỏ xuất hiện ở mép trái phía dưới.\n- Nhận xét nhãn: Bus có box 654×279 px, visibility 98.7%; person có box 48×146 px, visibility 100%. Một car có box 9×4 px; dữ liệu ghi visibility 100% nhưng kích thước box rất nhỏ nên cần thận trọng khi đánh giá khả năng nhận diện.\n- Cần cải thiện kịch bản: Thêm người đi bộ ở hai bên đường và xe chạy ở làn đối diện; thay đổi vị trí bus để có cả cảnh bus ở xa, ở gần và lệch khỏi trung tâm.

\1- Hiện trạng: Bus nằm trong đường hầm, một người đứng ở phía trái thân xe; vùng tối và cột lớn che khuất một phần bus.\n- Nhận xét nhãn: Bus có box 492×243 px, visibility 79.7%; person có box 29×131 px, visibility 100%. Nhiều instance person/car không có bbox hiển thị, visibility 0; box person khá hẹp.\n- Cần cải thiện kịch bản: Người đi bộ nằm sát mép trái và vùng tối; tạo thêm biến thể người bước ra vùng sáng, đi ngang trước bus và xuất hiện ở các khoảng cách khác nhau.

\1- Hiện trạng: Bus chiếm phần lớn khung hình; có người ở sát phía phải xe và một người khác xuất hiện ở rìa phải ảnh.\n- Nhận xét nhãn: Bus có box 670×274 px, visibility 98%; hai person có bbox 53×152 px và 40×92 px, visibility lần lượt 100% và 99.9%. Các instance khác có bbox null và visibility 0.\n- Cần cải thiện kịch bản: Ảnh có người ở gần bus và một người ở rìa phải; cần bổ sung tương tác rõ giữa các người đi bộ, chẳng hạn một người băng qua còn người kia chờ ở lề.

\1- Hiện trạng: Bus nằm giữa đường rộng, một người đứng gần phía trái thân xe; hai bên có cây và công trình ven đường.\n- Nhận xét nhãn: Bus có box 598×245 px, visibility 98.2%; person có box 40×131 px, visibility 100%. Các instance car/person khác có bbox null và visibility 0.\n- Cần cải thiện kịch bản: Người đi bộ đứng cạnh bus trên đường rộng; thêm xe con/xe máy ở làn bên cạnh và tình huống người đi bộ cắt ngang trước đầu bus thay vì chỉ đứng sát thân xe.

\1- Hiện trạng: Bus nằm giữa đường vào buổi tối; một người đứng sát thân xe. Một phần xe con chỉ lộ ở sát mép dưới ảnh.\n- Nhận xét nhãn: Bus có box 539×226 px, visibility 98.5%; person có box 38×117 px, visibility 100%. Car có box 81×11 px nhưng visibility 9.4%, là vùng hiển thị rất mỏng.\n- Cần cải thiện kịch bản: Bối cảnh ban đêm có vùng sáng mạnh bên phải; bổ sung biến thể mưa hoặc ánh sáng yếu hơn, đồng thời đặt người đi bộ ở cả hai bên bus để kiểm tra ảnh hưởng của chói sáng và bóng tối.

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
