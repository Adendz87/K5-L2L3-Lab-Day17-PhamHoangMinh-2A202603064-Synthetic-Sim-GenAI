# Báo cáo ảnh sinh bằng AI – Day17

## 1. Công cụ và cấu hình

- **Model:** Stable Diffusion 1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`).
- **Framework:** Hugging Face Diffusers.
- **Môi trường:** Google Colab, GPU NVIDIA Tesla T4.
- **Độ phân giải:** 512 × 288 pixels.
- **Inference steps:** 20.
- **Guidance scale:** 7.0.
- **Tổng số ảnh sinh:** 24 ảnh.
- **Số ảnh giữ lại:** 23 ảnh.
- **Số ảnh loại:** 1 ảnh thử nghiệm (`G1_test.png`).

## 2. Các nhóm ảnh và prompt

### G1 – Child stepping out from behind a bus

Prompt:

`realistic dashcam photograph, Vietnamese residential street, a child stepping out from behind a parked bus, authentic Vietnamese urban environment, natural daylight`

- Số ảnh giữ lại: 5.
- Nhận xét: Một số ảnh có xe buýt và người đi bộ nhưng chưa thể hiện rõ hành động trẻ em bước ra từ phía sau xe buýt.

### G2 – Rainy night pedestrian crossing

Prompt:

`realistic dashcam photograph, Hanoi street at night, heavy rain, pedestrian crossing the road, wet road reflections, headlights, realistic rainy night atmosphere`

- Số ảnh giữ lại: 5.
- Nhận xét: Có hiệu ứng ánh sáng ban đêm và mặt đường phản chiếu. Tuy nhiên, một số ảnh chưa thể hiện rõ người đi bộ đang băng qua đường. Hiện tượng đèn pha loá làm giảm khả năng nhận diện xe.

### G3 – Narrow Vietnamese alley

Prompt:

`realistic dashcam photograph, narrow Vietnamese alley, parked cars, people walking, daytime, dense residential buildings`

- Số ảnh giữ lại: 5.
- Nhận xét: Tương đối phù hợp với bối cảnh ngõ nhỏ Việt Nam, có xe đỗ và người đi bộ.

### G4 – Foggy road

Prompt:

`realistic dashcam photograph, Vietnamese road in dense fog, bus and cars ahead, person standing on roadside, low visibility, atmospheric perspective`

- Số ảnh giữ lại: 4.
- Nhận xét: Có bối cảnh sương mù và tầm nhìn hạn chế. Một số ảnh chưa thể hiện đầy đủ các đối tượng được mô tả trong prompt.

### G5 – Crowded rush-hour traffic

Prompt:

`realistic dashcam photograph, crowded Vietnamese city street at rush hour, buses, cars, motorcycles, pedestrians, busy urban traffic`

- Số ảnh giữ lại: 4.
- Nhận xét: Thể hiện tương đối tốt bối cảnh giao thông đông đúc, có nhiều loại phương tiện và người đi bộ.

## 3. Tổng hợp số lượng

| Nhóm | Số ảnh giữ lại |
|---|---:|
| G1 | 5 |
| G2 | 5 |
| G3 | 5 |
| G4 | 4 |
| G5 | 4 |
| **Tổng** | **23** |

## 4. Các lỗi thường gặp

- Bố cục và vị trí phương tiện giữa một số ảnh còn tương đối giống nhau.
- Một số đối tượng không xuất hiện đầy đủ như mô tả trong prompt.
- Người đi bộ đôi khi bị che khuất hoặc không thể hiện rõ hành động.
- Ảnh ban đêm có hiện tượng đèn pha quá sáng, gây mất chi tiết thân xe.
- Một số chi tiết phương tiện và môi trường có thể không hoàn toàn tự nhiên.

Các ảnh không đủ khả năng nhận diện đối tượng được bỏ qua khi gán nhãn, không suy đoán bounding box từ vùng ánh sáng hoặc vật thể không rõ ràng.

## 5. So sánh ảnh AI với ảnh CARLA

**Ưu điểm của ảnh AI:**
- Có thể điều khiển bối cảnh thông qua prompt.
- Dễ dàng tạo nhiều tình huống khác nhau như ngõ nhỏ, sương mù, giao thông đông đúc và đường ban đêm.
- Tạo ảnh nhanh, phù hợp để bổ sung dữ liệu cho những tình huống hiếm.

**Hạn chế của ảnh AI:**
- Một số chi tiết vật thể chưa chính xác hoặc thiếu tính nhất quán.
- Không phải ảnh nào cũng đáp ứng đầy đủ nội dung prompt.
- Khó kiểm soát chính xác vị trí và trạng thái của từng đối tượng.

**So với CARLA:**
- CARLA có khả năng kiểm soát môi trường mô phỏng và tạo dữ liệu có tính nhất quán cao hơn.
- Ảnh AI đa dạng về hình thức và thuận tiện để bổ sung các tình huống hiếm.
- CARLA có lợi thế về khả năng kiểm soát kịch bản, trong khi ảnh AI cần được kiểm tra kỹ về tính hợp lý và chất lượng nhãn.

## 6. Annotation

Toàn bộ 23 ảnh được đưa lên CVAT và gán nhãn bounding box cho ba lớp:

- `person`: 53 bounding boxes.
- `car`: 140 bounding boxes.
- `bus`: 4 bounding boxes.

**Tổng cộng: 197 bounding boxes.**

Định dạng xuất: CVAT for images 1.1.

File annotation được lưu tại:

`ai_images/boxes.xml`

Các bounding box chỉ được tạo cho đối tượng có thể nhận diện được. Những đối tượng quá nhỏ, bị loá hoặc không đủ thông tin để xác định được bỏ qua nhằm hạn chế nhãn sai.

## 7. Kết luận

Đã hoàn thành quá trình tạo 23 ảnh AI thuộc 5 nhóm tình huống, sử dụng Stable Diffusion 1.5 và thực hiện gán nhãn bằng CVAT.

Dữ liệu AI có thể được sử dụng để bổ sung các tình huống đa dạng cho bộ dữ liệu CARLA. Tuy nhiên, cần tiếp tục kiểm tra chất lượng ảnh và annotation trước khi sử dụng cho huấn luyện mô hình.

**Nguồn công cụ:** Stable Diffusion 1.5 – CreativeML OpenRAIL-M.
