# Error Analysis

## Cách phân tích

Em phân tích dự đoán trên 1.000 mẫu test của mô hình DistilBERT với `max_length = 128`. Đây là mô hình có validation F1 cao nhất trong ba cấu hình đã chạy. Kết quả được lấy từ `result/error_analysis/all_boundary_errors.csv` và `boundary_counts.json`.

Em so sánh vị trí bắt đầu và kết thúc theo ký tự của dự đoán với các vị trí đáp án được gán nhãn. Nếu có nhiều đáp án tham chiếu, đoạn code chọn vị trí có ít biên sai nhất. Do đó, một dự đoán có cùng nội dung nhưng ở một vị trí khác trong context vẫn có thể bị tính là sai biên. Các nhận xét về nguyên nhân bên dưới là suy đoán của em khi đọc ví dụ, chưa đủ để kết luận nguyên nhân thực sự bên trong model.

## Thống kê chung

| Trường hợp | Số mẫu trên 1.000 mẫu test |
|---|---:|
| Wrong start | 746 |
| Wrong end | 740 |
| Sai cả start và end | 655 |
| Chỉ sai start | 91 |
| Chỉ sai end | 85 |
| Đúng cả hai biên | 169 |

Hai dòng wrong start và wrong end có phần trùng nhau: 655 mẫu sai cả hai biên được tính vào cả hai dòng. Số lỗi start và end khá gần nhau. Theo em, model gặp khó khăn ở cả việc tìm đúng thông tin lẫn chọn ranh giới của câu trả lời. Những số này dựa trên vị trí ký tự, nên không nên hiểu chúng là số mẫu có EM bằng 0.

## 1. Wrong start

Năm ví dụ sau chỉ sai start, còn end trùng với một vị trí đáp án tham chiếu. Một số prediction dài được rút gọn bằng `…` để bảng dễ đọc.

| Question | Gold | Prediction | Error type | Explanation |
|---|---|---|---|---|
| What Lake in a German island Mainau receives a fraction of the Rhine's flow? | Lake Überlingen | Überlingen | Wrong start; partial answer | Model bỏ sót từ “Lake”, nên đoạn dự đoán ngắn hơn gold. Tuy vậy, “Überlingen” vẫn chỉ đúng tên hồ và có thể được xem là một câu trả lời hợp lý khi đọc bình thường. |
| When were Joseph Schumpeter and Norman Angell at their most prolific writing period? | before World War I | Norman Angell (1872–1967). … before World War I | Wrong start; wrong boundary | Model có tìm đến cụm chỉ thời gian nhưng bắt đầu từ tên người ở câu trước. Dự đoán lấy cả một phần context không cần thiết. |
| What are examples of economic actors? | worker, capitalist/business owner, landlord | marginal value added of each economic actor (worker, capitalist/business owner, landlord | Wrong start; wrong boundary | Các ví dụ cần tìm đều nằm trong prediction, nhưng model lấy thêm phần giải thích trước dấu ngoặc. |
| What does Kitab Rudjdjar mean in English? | The Book of Roger | Kitab Rudjdjar" ("The Book of Roger | Wrong start; wrong boundary | Model lấy cả tên gốc và dấu câu trước bản dịch. Tên gốc nằm sát bản dịch nên có thể đã làm model khó chọn điểm bắt đầu. |
| Who formed the government in Kenya? | Kenya African National Union (KANU) of Jomo Kenyatta | 1957. Despite British hopes … Kenya African National Union (KANU) of Jomo Kenyatta | Wrong start; long context | Prediction chứa đáp án nhưng bắt đầu từ năm và phần mô tả trước đó. Model chưa tách được phần tên tổ chức khỏi câu dài. |

## 2. Wrong end

Năm ví dụ sau có start đúng nhưng end sai. Trong bảng, `…` cho biết prediction dài đã được rút gọn; nội dung đầy đủ nằm trong file CSV kết quả.

| Question | Gold | Prediction | Error type | Explanation |
|---|---|---|---|---|
| How many Examination Boards exist in India? | 30 | 30 different Examination Boards or academic authorities … | Wrong end; wrong boundary | Model chọn đúng con số nhưng tiếp tục lấy thêm phần mô tả. Câu hỏi “How many” chỉ cần số lượng. |
| Which network broadcasted the 50th Super Bowl game? | CBS | CBS broadcast Super Bowl 50 | Wrong end; wrong boundary | Model bắt đầu đúng tại tên đài nhưng không dừng sau “CBS”. Phần còn lại lặp lại thông tin trong câu hỏi. |
| How many fraternities are apart of the university? | fifteen | fifteen fraternities and seven sororities … Interfraternity Council | Wrong end; long context | Model tìm đúng số lượng ở đầu nhưng kéo dài qua nhiều thông tin về fraternities và sororities. |
| What magnetic and electric force acts on a charge? | unified electromagnetic | unified electromagnetic force that acts on a charge. This force can be written … | Wrong end; wrong boundary | Prediction bắt đầu đúng tại cụm được gán nhãn nhưng kéo dài sang phần giải thích. Ở đây “unified electromagnetic force” cũng có ý nghĩa khi đọc, dù dài hơn gold. |
| What additional srevice did BSkyB offer besides Video on Demand that they claimed offered "substantially more value"? | HD channels | HD channels and Video On Demand content which was not previously carried by cable | Wrong end; distractor | Model lấy cả “Video On Demand”, trong khi câu hỏi hỏi dịch vụ bổ sung ngoài dịch vụ đó. Hai dịch vụ xuất hiện cạnh nhau trong context. |

## 3. Wrong span

Các ví dụ dưới đây sai cả start và end; mỗi ví dụ khác với mười ví dụ ở trên.

| Question | Gold | Prediction | Error type | Explanation |
|---|---|---|---|---|
| In 1890, who did the university decide to team up with? | several regional colleges and universities | 1896 | Wrong span; distractor | Câu hỏi hỏi đối tượng hợp tác nhưng model trả về một năm ở câu sau. Context có nhiều mốc thời gian và nhiều tên trường, có thể khiến model chọn nhầm. |
| Who started rumors in 2008 that ABC would sell its ten owned-and-operated stations? | Caris & Co. | Disney | Wrong span; distractor | Disney là bên phủ nhận tin đồn, còn Caris & Co. là bên tạo ra tin đồn. Model chọn nhầm hai thực thể cùng xuất hiện trong một câu. |
| Why was this short termed organization created? | coordinate the response to the embargo | William E. Simon | Wrong span | Câu hỏi yêu cầu lý do thành lập nhưng model trả về tên một người. Có vẻ model chưa xác định đúng loại thông tin cần trả lời. |
| What does LGM stands for? | Last Glacial Maximum | 21,000 years through the Last Glacial Maximum (LGM) … the Amazon Fan | Wrong span; wrong boundary | Prediction có chứa cụm mở rộng của LGM nhưng lấy thêm rất nhiều nội dung trước và sau đó, thậm chí sang câu tiếp theo. |
| What is the paper written by Richard Karp in 1972 that ushered in a new era of understanding between intractability and NP-complete problems? | "Reducibility Among Combinatorial Problems" | Manuel Blum | Wrong span; distractor | Model chọn tên một nhà nghiên cứu xuất hiện ở đầu context thay vì tên bài báo của Richard Karp ở câu sau. |

## Nhận xét

Em thấy có hai kiểu lỗi nổi bật trong các mẫu đã xem. Kiểu thứ nhất là model tìm được vùng chứa đáp án nhưng lấy thêm hoặc bỏ bớt từ ở biên. Những câu trả lời này có thể có F1 lớn hơn 0 dù không khớp hoàn toàn với gold. Kiểu thứ hai là model chọn hẳn một thông tin khác trong context, chẳng hạn chọn Disney thay cho Caris & Co. hoặc chọn tên người cho câu hỏi “Why”.

Một số context có nhiều thực thể, mốc thời gian hoặc câu dài. Đây là các yếu tố có thể gây nhiễu, nhưng chỉ dựa trên những ví dụ này em chưa thể khẳng định chúng là nguyên nhân trực tiếp. Em cũng chưa xác định được lỗi nào chắc chắn do truncation, tokenization hay context không đủ; cần xem thêm các window và token tương ứng trước khi gắn nhãn đó.
