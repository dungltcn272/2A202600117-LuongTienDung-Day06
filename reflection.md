# Individual reflection - Lương Tiến Dũng (2A202600117)

## 1. Role
Tôi phụ trách phần liên quan đến **chức năng tìm trạm sạc xe gần user nhất** trong project NEO VinFast AI Assistant. Ngoài ra, tôi cũng tham gia góp ý và feedback cho các team khác về các agent liên quan đến hệ sinh thái VinFast.

## 2. Đóng góp cụ thể
- Xây dựng backend tool `charging_station.py` để tìm 3 trạm sạc gần nhất dựa trên vị trí người dùng.
- Viết logic suy luận vị trí người dùng từ câu nhập tự nhiên, có hỗ trợ LLM và fallback bằng dữ liệu mock khi không có API key.
- Tính khoảng cách giữa user và từng trạm bằng công thức Haversine để xếp hạng kết quả chính xác hơn.
- Thiết kế dữ liệu trạm sạc mẫu gồm tên trạm, địa chỉ, loại sạc, số cổng trống, tổng số cổng và thời gian sạc dự kiến.
- Tích hợp tool vào API backend qua endpoint `/api/charging-stations` để frontend gọi trực tiếp.
- Hỗ trợ phần UI hiển thị danh sách trạm, khoảng cách, trạng thái còn trống hay không, và liên kết mở bản đồ chỉ đường.

## 3. Feedback cho các team khác
- Góp ý cho team xây dựng **agent tư vấn mua xe** về cách dẫn dắt hội thoại, tránh hỏi quá nhiều bước trong một lượt và cần chốt intent rõ ràng hơn ngay từ đầu.
- Góp ý cho team xây dựng **agent hỗ trợ lỗi cho kỹ thuật viên** về cách phân loại lỗi, trình bày triệu chứng rõ ràng hơn, và nên có fallback khi user mô tả lỗi quá chung chung.
- Đưa feedback về cách các agent nên giữ ngữ cảnh đồng nhất, vì người dùng VinFast có thể chuyển qua lại giữa tư vấn mua xe, lỗi xe, và trạm sạc.
- Tham gia review các luồng phản hồi để đảm bảo câu trả lời ngắn gọn, dễ hiểu và đúng với nhu cầu thực tế của người dùng.

## 4. SPEC mạnh/yếu
- Mạnh nhất của phần tôi là tính thực dụng: feature tìm trạm sạc giải quyết trực tiếp nhu cầu thật của người dùng xe điện, nên dễ demo và dễ kiểm chứng.
- Mạnh nữa là luồng xử lý khá rõ: nhập vị trí -> suy luận địa điểm -> tính khoảng cách -> sắp xếp kết quả -> trả về top trạm phù hợp.
- Yếu nhất là dữ liệu trạm sạc vẫn còn là mock data, nên độ phủ chưa phản ánh đầy đủ thực tế nếu đem dùng ở quy mô lớn.
- Một điểm cần cải thiện là phần suy luận vị trí từ ngôn ngữ tự nhiên vẫn phụ thuộc vào mapping mẫu hoặc LLM, nên độ chính xác sẽ khác nhau theo input của user.

## 5. Điều học được
Học được cách biến một ý tưởng UI thành một feature có thể chạy thật trong hệ thống backend/frontend. Khi làm phần trạm sạc, tôi hiểu rõ hơn cách một tool nhỏ vẫn có thể tạo ra giá trị lớn nếu nó được thiết kế đúng ngữ cảnh, có dữ liệu đầu vào hợp lý và hiển thị kết quả theo đúng nhu cầu của user.

## 6. Nếu làm lại
Nếu làm lại, tôi sẽ kết nối dữ liệu trạm sạc từ nguồn thật hoặc ít nhất là dataset lớn hơn để kết quả có tính thực tế cao hơn. Tôi cũng sẽ chuẩn hóa phần input vị trí người dùng tốt hơn, ví dụ tách riêng geocoding thay vì chỉ dựa vào mapping mẫu hoặc đoán từ câu nhập.

## 7. AI giúp gì / AI sai gì
- **Giúp:** AI hỗ trợ brainstorm nhanh các cách xử lý intent và cách trình bày kết quả cho user, đặc biệt trong giai đoạn nghĩ flow cho phần trạm sạc.
- **Giúp:** AI cũng hữu ích khi tôi cần rà lại cách viết response ngắn gọn và thân thiện hơn cho giao diện người dùng.
- **Sai / dễ gây lệch:** AI có thể gợi ý những giải pháp quá rộng hoặc quá phức tạp so với scope của project, nên vẫn cần mình tự chốt phạm vi trước.
- **Sai / dễ gây lệch:** Nếu không kiểm tra lại, AI có thể khiến phần phản hồi nghe hợp lý nhưng thiếu đúng bối cảnh VinFast hoặc thiếu tính thực thi trong code.
