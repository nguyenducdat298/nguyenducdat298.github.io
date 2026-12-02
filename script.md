# LocateAnything-Vision: Cắt Bỏ LLM Để Nhận Diện Thời Gian Thực

## TỔNG QUAN
- **Chủ đề:** Vấn đề của LocateAnything-3B, giải pháp tách nhánh Vision-Only (`LocateAnything-Vision`), và benchmark đối chiếu với YOLOv8, YOLO26, và MoonViT-SO-400M gốc.
- **Đối tượng khán giả:** Kỹ sư AI / Computer Vision và học viên AI20k Track 4.
- **Tổng thời lượng dự kiến:** ~4 phút · ~560 từ · 10 slides.
- **Tone:** Thẳng thắn, đảo ngược kỳ vọng, thực chiến kỹ thuật.
- **Style mặc định:** Nền trắng, chữ đen, font `Bahnschrift` (đỏ/tối + gạch bỏ cho phủ định; xanh lá cho giải pháp).

---

### Slide 1 — Hook (~15s)
- **Bố cục:** Câu khẳng định
- **Màu sắc:** Trắng mặc định
- **Hiển thị trên slide:**
  - *Câu khẳng định:* `3.6 tỷ tham số chỉ để tìm… một chiếc xe buýt?`
- **Lời nói:**

  Hãy tưởng tượng bạn cần tìm đúng một chiếc xe buýt trong ảnh camera giao thông.

  Nhưng thay vì dùng một bộ dò gọn nhẹ, bạn lại bế nguyên một mô hình ngôn ngữ 3 tỷ tham số vào GPU.

---

### Slide 2 — Nghịch lý VLM (~20s)
- **Bố cục:** Câu khẳng định
- **Màu sắc:** Đỏ + gạch bỏ
- **Hiển thị trên slide:**
  - *Câu khẳng định:* `~~VLM càng to càng tốt~~` · `9.48 GB VRAM · 984 ms / ảnh · OOM khi GPU bận`
- **Lời nói:**

  **[Chuyển Slide — Nền đỏ, gạch bỏ chữ]**

  Tưởng rằng mô hình càng lớn thì càng ngon, nhưng thực tế lại phũ phàng hơn nhiều.

  LocateAnything-3B ngốn 9.48 GB VRAM và mất gần 1 giây cho một tấm ảnh trên RTX 3090 — thậm chí văng luôn lỗi hết bộ nhớ khi GPU đang chia sẻ tác vụ khác.

---

### Slide 3 — Thực tế hai thái cực (~30s)
- **Bố cục:** Tiêu đề + 2 Hình ảnh
- **Màu sắc:** Trắng mặc định
- **Hiển thị trên slide:**
  - **Tiêu đề:** `**Một bên nhìn kỹ nhưng chậm — Một bên nhanh nhưng mù class mới**`
  - **Visual & Caption:**
    1. `[Hình 1: ảnh zidane.jpg]` — *Caption:* `LocateAnything-3B bắt đủ 2 cà vạt (~1s)`
    2. `[Hình 2: ảnh bus.jpg]` — *Caption:* `YOLO chạy ~30ms nhưng khóa cứng 80 class`
- **Lời nói:**

  **[Chỉ Hình 1: zidane.jpg]**

  Công bằng mà nói, LocateAnything-3B nhìn rất tinh — trên tấm ảnh Zidane, nó bắt trọn cả 2 chiếc cà vạt trong khi các mẫu YOLO đều sót mất một chiếc.

  **[Click — Chỉ Hình 2: bus.jpg]**

  Thế nhưng ở chiều ngược lại, YOLOv8 và YOLO26 chỉ mất 30 đến 35 mili-giây và chưa tới 140 MB VRAM — đổi lại, bạn bị khóa cứng trong 80 class của COCO.

---

### Slide 4 — Thủ phạm thật sự (~15s)
- **Bố cục:** Câu khẳng định
- **Màu sắc:** Nền tối
- **Hiển thị trên slide:**
  - *Câu khẳng định:* `Vấn đề không nằm ở con mắt. Mà ở… cái miệng 3 tỷ tham số.`
- **Lời nói:**

  **[Chuyển Slide — Nền tối]**

  Nhưng nếu nhìn kỹ vào bên trong LocateAnything-3B, vấn đề không hề nằm ở con mắt Moon-ViT.

  Thứ kéo chậm toàn hệ thống chính là cái miệng Qwen2.5-3B — khi bài toán của bạn không hề cần nói chuyện bằng văn bản.

---

### Slide 5 — Motion Graphics Kiến Trúc (~35s)
- **Bố cục:** Motion Graphics (không tiêu đề, không caption)
- **Màu sắc:** Trắng mặc định (`Bahnschrift`, `easeInOutExpo`)
- **Hiển thị trên slide:** Animation 4 bước:
  - Bước 1: Pipeline gốc `Target Image → Moon-ViT → Qwen2.5-3B LLM`.
  - Bước 2: Gạch bỏ `Qwen2.5-3B LLM` (đỏ, mờ dần).
  - Bước 3: Xuất hiện nhánh `Class Input (Mode A Crop / Mode B ID)` nối cùng `Moon-ViT` vào `Vision Decoder (5.17M · O(1))`.
  - Bước 4: Xuất song song `100 Boxes` trong 1 forward pass, không cần NMS.
- **Lời nói:**

  **[Anim Bước 1: Hiện pipeline gốc]**

  Thay vì đẩy visual tokens đi qua Qwen2.5-3B và lặp từng block box,

  **[Anim Bước 2: Gạch bỏ Qwen2.5-3B]**

  ta cắt bỏ hoàn toàn bộ giải mã ngôn ngữ và tokenizer.

  **[Anim Bước 3–4: Hiện Class Input + Vision Decoder → 100 Boxes]**

  Ta giữ nguyên Moon-ViT 417 triệu tham số đã được pretrain, ghép thêm đầu vào chỉ định class bằng ảnh mẫu hoặc Class ID, rồi dùng một Transformer Decoder 3 tầng chỉ 5.17 triệu tham số để xuất song song toàn bộ 100 box trong đúng một bước.

---

### Slide 6 — Chốt Giải Pháp (~15s)
- **Bố cục:** Câu khẳng định
- **Màu sắc:** Xanh lá
- **Hiển thị trên slide:**
  - *Câu khẳng định:* `Cắt 3.1 tỷ tham số LLM. Giữ lại Moon-ViT. Detect song song O(1).`
- **Lời nói:**

  **[Chuyển Slide — Nền xanh]**

  Giữ phần thị giác đắt giá nhất, vứt phần ngôn ngữ dư thừa nhất — tổng kích thước mô hình giảm 88%, chỉ còn 422 triệu tham số.

---

### Slide 7 — Benchmark RTX 3090 (~30s)
- **Bố cục:** Tiêu đề + 2 Biểu đồ
- **Màu sắc:** Trắng mặc định
- **Hiển thị trên slide:**
  - **Tiêu đề:** `**Trên RTX 3090: VRAM giảm 9.7×, tốc độ tăng 10–15×**`
  - **Visual & Caption:**
    1. `[Hình 1: Biểu đồ Latency ms]` — *Caption:* `Nhanh hơn bản gốc 10–15 lần`
    2. `[Hình 2: Biểu đồ Peak VRAM MB]` — *Caption:* `Dưới 1 GB VRAM cho 422M tham số`
- **Lời nói:**

  **[Chỉ Hình 1: Biểu đồ Latency]**

  Kết quả đo thực tế trên RTX 3090 cho thấy độ trễ rơi thẳng từ 984 mili-giây xuống còn 66.5 mili-giây ở cấu hình 532px — tức khoảng 15 FPS, nhanh gấp 10 đến 15 lần bản gốc.

  **[Click — Chỉ Hình 2: Biểu đồ VRAM]**

  Và lượng VRAM đỉnh tụt từ 9.7 GB xuống dưới 1 GB, nhẹ hơn gần 10 lần.

---

### Slide 8 — Đảo Ngược Sang Benchmark Kaggle VOC 2007 (~15s)
- **Bố cục:** Câu khẳng định
- **Màu sắc:** Nền tối
- **Hiển thị trên slide:**
  - *Câu khẳng định:* `Nhanh chưa đủ. Độ chính xác thế nào trên tập độc lập ngoài COCO?`
- **Lời nói:**

  **[Chuyển Slide — Nền tối]**

  Thế nhưng nhanh thôi chưa đủ — điều ai cũng hỏi tiếp theo là độ chính xác.

  Vì vậy chúng ta đưa toàn bộ các mô hình lên Kaggle Tesla T4, thi đấu trực diện trên một tập độc lập ngoài COCO là PASCAL VOC 2007 — và kiểm chứng luôn xem Moon-ViT của LocateAnything có thực sự hơn MoonViT gốc hay không.

---

### Slide 9 — Bảng Kết Quả PASCAL VOC 2007 (~30s)
- **Bố cục:** Tiêu đề + Bảng số liệu
- **Màu sắc:** Trắng mặc định
- **Hiển thị trên slide:**
  - **Tiêu đề:** `**PASCAL VOC 2007 (Kaggle T4)**`
  - **Bảng đối chiếu:** YOLOv8n/s, YOLO26n/s, LocateAnything-3B, LA-Vision (LA MoonViT), LA-Vision (Normal MoonViT-SO-400M). *(Cập nhật số liệu ngay khi Kaggle job hoàn tất.)*

---

### Slide 10 — Kết Luận (~20s)
- **Bố cục:** Câu khẳng định
- **Màu sắc:** Xanh lá
- **Hiển thị trên slide:**
  - *Câu khẳng định:* `YOLO thắng tốc độ & thiết bị biên. LocateAnything-Vision thắng linh hoạt — nhẹ hơn bản gốc gần 10 lần.`
- **Lời nói:**

  **[Chuyển Slide — Nền xanh]**

  Tóm lại, nếu cần tối đa FPS trên thiết bị biên với tập class cố định, YOLO vẫn là tiêu chuẩn vàng.

  Nhưng nếu chạy trên GPU và cần tận dụng biểu diễn của Moon-ViT hoặc lọc class bằng ảnh mẫu không cần text, LocateAnything-Vision giúp bạn giữ lại tinh hoa thị giác mà nhẹ hơn gần 10 lần.

---

## 4 CÂU HỎI CHO KHÁN GIẢ
1. Vì sao `Qwen2.5-3B` lại là nút thắt cổ chai khi áp dụng LocateAnything-3B cho bài toán detect một vài class cố định?
2. Trong Mode A (Visual Exemplar), mẹo nào giúp tốc độ suy luận ngang bằng Mode B mà không phải chạy lại backbone cho ảnh mẫu ở mỗi frame?
3. Với `416.87M` tham số ở backbone Moon-ViT, tại sao LocateAnything-Vision vẫn chậm hơn YOLOv8/YOLO26 ở độ phân giải 640px, và cần bổ sung gì nếu muốn bắt vật thể siêu nhỏ?
4. Nếu bạn triển khai hệ thống kiểm tra lỗi linh kiện mới trên dây chuyền có GPU server nhưng không muốn gán nhãn lại hàng nghìn ảnh để train YOLO từ đầu, bạn sẽ chọn Mode A, Mode B, hay LocateAnything-3B?
