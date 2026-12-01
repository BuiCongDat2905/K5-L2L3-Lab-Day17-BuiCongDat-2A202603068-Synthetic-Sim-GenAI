# Ảnh sinh bằng AI

- Model / công cụ: Google Colab, Stable Diffusion 1.5, Diffusers, GPU RTX 3070.
- Prompt (ghi các prompt đã dùng):
```python
prompts = {
    "g1": "dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus",
    "g2": "dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections",
    "g3": "dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime",
    "g4": "dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside",
    "g5": "dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians",
}
```
- Số ảnh sinh ra: 25          Số ảnh giữ lại: 25
- Lỗi thường gặp ở ảnh AI: Một số ảnh lệch prompt hoặc thiếu vật thể chính: G1 có ảnh không có bus; G2 thiếu người đi bộ rõ; G4 có ảnh chỉ có đường sương mù trống; G5 có góc nhìn trên cao thay vì dashcam. Xe và người có chỗ méo, chồng lấn hoặc nhòe. Nhãn box trong `ai_images/boxes.xml` cần sửa: g1_00 đánh dấu xe bị cắt ở biên là `truncated=false`; g1_01 box bus không ôm xe van lớn; g1_02 trẻ đi xe đạp nhưng nhãn ghi car. Bộ có 25 ảnh `g1_00.png`–`g5_04.png`; fallback 8 ảnh là lô riêng, không tính vào đây. XML có box và cờ `occluded`/`truncated`, không có mask.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: Ảnh AI có bối cảnh Việt Nam đa dạng hơn, như ngõ hẹp, biển hiệu và giao thông dày. CARLA giữ vật thể và nhãn nhất quán hơn. Ảnh AI cần lọc theo prompt và sửa box trước khi dùng; không nên giữ cả 25 ảnh chỉ dựa trên số lượng.
