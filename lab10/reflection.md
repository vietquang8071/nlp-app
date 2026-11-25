# Reflection — LAB 08, LAB 09 và LAB 10

```text
                     Pretrained Transformer
                              |
          +-------------------+-------------------+
          |                   |                   |
    [CLS] representation  Token representations  Token representations
          |                   |                   |
    Classification           NER              Start / End
       LAB 08               LAB 09               LAB 10
```

Qua ba bài lab, em hiểu hơn rằng cùng một Transformer có thể dùng cho nhiều bài toán nhờ thay đổi đầu dự đoán và nhãn dùng để huấn luyện. Backbone tạo ra biểu diễn theo ngữ cảnh, còn prediction head quyết định thông tin nào được lấy ra để giải quyết bài toán.

Ở LAB 08, bài toán phân loại cần một nhãn cho toàn bộ văn bản. Biểu diễn tổng hợp như `[CLS]` được đưa qua classification head để dự đoán nhãn. Sang LAB 09, NER cần xác định thực thể ở từng vị trí, nên model dùng biểu diễn của từng token để dự đoán nhãn tương ứng. Còn ở LAB 10, đầu vào gồm cả question và context; model dự đoán vị trí bắt đầu và kết thúc của answer span. Target vì thế là hai vị trí token, thay vì một nhãn cho cả câu hay một nhãn thực thể cho từng token.

Điều em dễ nhầm là sự khác nhau giữa vị trí ký tự trong dữ liệu và vị trí token mà model dự đoán. Offset mapping giúp nối hai loại vị trí này. Khi context dài, việc chia thành nhiều window cũng làm bước đánh giá phức tạp hơn: cần xét các window của cùng một câu hỏi trước khi chọn đáp án cuối cùng.

Kết quả thí nghiệm cho thấy context dài hơn không tự động tốt hơn. Trên tập test, `max_length = 128` đạt EM 17,90 và F1 27,56; cấu hình 256 đạt F1 12,43, còn 384 đạt 12,86. Mô hình được chọn cũng cao hơn baseline keyword overlap, vốn đạt EM 0,40 và F1 19,44. Tuy vậy, đây mới là kết quả của một lần chạy với tập con SQuAD và một epoch; em chưa thể kết luận rằng context ngắn luôn tốt hơn.

Nhóm có độ trùng từ cao đạt F1 30,66, cao hơn 23,55 của nhóm trùng từ thấp. Điều này phù hợp với dự đoán ban đầu của em, nhưng chưa chứng minh model chỉ dựa vào từ giống nhau. Với độ dài đáp án, nhóm 2–3 từ có F1 cao nhất, còn nhóm 4–6 và 7+ thấp hơn; nhóm một từ không cao nhất. Vì vậy, nhận định “đáp án càng dài càng khó” chỉ được ủng hộ một phần. Em chưa có thí nghiệm thay đổi thứ tự câu để kiểm tra prediction về thứ tự context.

Khi xem lỗi, em thấy model đôi khi tìm đúng vùng thông tin nhưng lấy thừa từ ở đầu hoặc cuối; có trường hợp lại chọn nhầm thực thể. Ứng dụng Document QA trả lời đúng “Paris” trong ví dụ đã thử, nhưng vẫn cần kiểm tra thêm. Hạn chế là mô hình SQuAD 1.1 đang dùng luôn chọn một đoạn, kể cả khi tài liệu không có đáp án. Em cũng phân biệt rõ hơn extractive QA nhận sẵn context, còn RAG cần bước truy xuất tài liệu trước khi trả lời.
