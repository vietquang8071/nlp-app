### Prediction 1 — Lexical Overlap

- **Prediction:** Có, model dễ chọn nhầm answer span.
- **Reason:** Model có thể phụ thuộc vào sự trùng khớp từ vựng thay vì hiểu chính xác ngữ nghĩa và ngữ cảnh.
- **Confidence:** 90%.

### Prediction 2 — Answer Span Length

- **Prediction:** Answer span càng dài, boundary prediction có xu hướng càng khó.
- **Reason:** Model phải xác định chính xác cả vị trí bắt đầu và kết thúc. Answer dài có thể làm tăng sự mơ hồ tại các vị trí biên.
- **Confidence:** 85%.

### Prediction 3 — Irrelevant Information

- **Prediction:** Performance có xu hướng giảm khi lượng thông tin không liên quan và distractor tăng lên.
- **Reason:** Model gặp nhiều khó khăn hơn trong việc phân biệt thông tin hữu ích với thông tin gây nhiễu, dẫn đến giảm EM và F1-score.
- **Confidence:** 90%.

### Prediction 4 — Context Sentence Order

- **Prediction:** Performance có thể thay đổi mặc dù answer không đổi.
- **Reason:** Việc thay đổi thứ tự câu làm thay đổi positional information và biểu diễn ngữ cảnh, từ đó có thể ảnh hưởng đến answer span prediction.
- **Confidence:** 80%.