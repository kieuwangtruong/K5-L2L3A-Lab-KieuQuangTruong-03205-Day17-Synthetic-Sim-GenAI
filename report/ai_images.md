# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5 (qua Google Colab / HuggingFace Pipeline)
- Prompt (ghi các prompt đã dùng):
  - G1: dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus
  - G2: dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections
  - G3: dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime
  - G4: dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside
  - G5: dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians
- Số ảnh sinh ra: 30            Số ảnh giữ lại: 25
- Lỗi thường gặp ở ảnh AI:
  - Một số ảnh bị biến dạng cấu trúc xe buýt hoặc tỷ lệ người đi bộ không tự nhiên.
  - Chi tiết biển số xe và vạch kẻ đường bịa đặt, phong cách đôi khi lai tạp không hoàn toàn thuần Việt.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: Bối cảnh phong phú, không gian đô thị có hồn hơn, cây cối và ánh sáng tự nhiên, đa dạng góc nhìn và trang phục nhân vật.
  - Kém: Thiếu tính chính xác vật lý nghiêm ngặt (bounding box và khoảng cách thực tế), không kiểm soát được chính xác các thông số kịch bản mô phỏng như CARLA Simulator.
