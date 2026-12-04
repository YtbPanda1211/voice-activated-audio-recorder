# Ghi âm tự động theo tiếng nói

Đây là trang web thuần HTML/CSS/JavaScript, không cần backend.

## Chức năng

- Nhấn **Bắt đầu nghe** để cấp quyền micro.
- Chỉ bắt đầu tạo bản ghi khi phát hiện tiếng nói; nếu bật audio trình duyệt, âm thanh từ micro hoặc trình duyệt đều có thể khởi động bản ghi.
- Khi không có tiếng nói đủ khoảng thời gian đã chọn (mặc định **5 giây**), `MediaRecorder.pause()` tự động tạm dừng.
- Khi phát hiện tiếng nói lại, `MediaRecorder.resume()` tiếp tục trên **cùng bản ghi**.
- Có thanh chỉnh thời gian im lặng từ **1 đến 15 giây**, đặt ngay bên dưới thanh độ nhạy âm thanh.
- Có nút chuyển đổi giao diện sáng/tối, lựa chọn được lưu lại trong trình duyệt.
- Có công tắc ghi âm thêm âm thanh từ tab/cửa sổ/màn hình cùng với micro; có thể bật/tắt trước hoặc trong phiên ghi.
- Có chế độ **chỉ ghi âm trình duyệt/thiết bị**, tự loại âm thanh micro khỏi bản ghi.
- Có công tắc **Ghi và xuất âm thanh thành văn bản** để bật/tắt Speech Recognition độc lập với việc ghi âm. Tắt công tắc chỉ dừng chép lời, không dừng bản ghi âm; văn bản đã nhận trước đó vẫn được giữ lại.
- Nhận dạng giọng nói tiếng Việt theo thời gian thực, hỗ trợ câu nói nhanh bằng kết quả tạm thời, nhiều phương án nhận dạng và tự khởi động lại nhanh khi trình duyệt kết thúc một lượt nhận dạng; các đoạn được sắp xếp theo thời điểm nhận được, gắn nhãn `(Mic)` hoặc `(Trình duyệt)` và tải văn bản `.txt` xuống.
- Văn bản được chuẩn hóa Unicode tiếng Việt, khoảng trắng và dấu câu cơ bản; các câu có dấu kết thúc câu tự động xuống dòng riêng. Khi Speech Recognition phát hiện người dùng ngừng nói hoặc bộ ghi tạm dừng vì im lặng, phần văn bản tạm thời cũng được chốt thành một dòng trước khi chờ câu tiếp theo. Độ chính xác chính tả/ngữ pháp vẫn phụ thuộc mô hình Speech Recognition của trình duyệt, chất lượng âm thanh và tốc độ nói; không thể bảo đảm tuyệt đối cho tiếng nói quá nhanh, chồng lấn hoặc khó nghe.
- Khi trình duyệt hỗ trợ `SpeechRecognition.start(MediaStreamTrack)`, audio track trình duyệt cũng được nhận dạng riêng; nếu không, văn bản `(Trình duyệt)` sẽ không có và bản ghi âm vẫn được giữ nguyên.
- Khi tab bị ẩn, bộ ghi vẫn tiếp tục chạy nền ở mức trình duyệt cho phép; có cơ chế theo dõi visibility, timer dự phòng và Wake Lock.
- Nghe lại, tải file âm thanh hoặc xóa hoàn toàn bản ghi.
- Có thanh chỉnh ngưỡng nhận tiếng nói để dùng trong môi trường yên tĩnh hoặc nhiều tiếng ồn.
- Audio trình duyệt có thêm nhánh gain/compressor riêng cho Speech Recognition để làm rõ tiếng nói; nhánh này không đi vào âm thanh được lưu.
- Âm thanh được xử lý trong trình duyệt và không gửi lên máy chủ.

## Chạy trên máy

Mở terminal tại thư mục chứa `index.html` rồi chạy:

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

Sau đó mở `http://localhost:8000` bằng Chrome, Edge, Firefox hoặc Safari bản mới và cho phép quyền micro.

> Nên chạy bằng `localhost` hoặc HTTPS. Nếu mở file trực tiếp bằng `file://`, một số trình duyệt có thể chặn quyền micro.
>
> Khi bật **Ghi âm âm thanh trình duyệt / thiết bị**, trình duyệt sẽ mở hộp thoại chia sẻ màn hình/tab/cửa sổ. Hãy chọn nguồn muốn ghi và bật **Chia sẻ âm thanh**. Đây là giới hạn bảo mật của trình duyệt; trang web không thể tự lấy âm thanh hệ thống nếu người dùng chưa cấp quyền.
>
> Ở chế độ **chỉ ghi âm trình duyệt/thiết bị**, trang không yêu cầu micro; bản ghi được tạo và tự tạm dừng dựa trên mức âm thanh của nguồn trình duyệt/thiết bị. Âm thanh phát trên thiết bị vẫn có thể tăng/giảm bình thường, còn đường ghi dùng audio track gốc riêng với gain cố định 1.0. Tuy nhiên, nếu chính trình duyệt/hệ điều hành cấp một audio track đã bị mute hoặc giảm âm lượng, JavaScript không thể khôi phục phần tín hiệu đã bị cắt.
>
> Chức năng `.txt` dùng Web Speech API để nhận dạng tiếng Việt trong lúc ghi. Một số trình duyệt mới hỗ trợ truyền `MediaStreamTrack` vào `SpeechRecognition.start(track)` để nhận dạng audio track trình duyệt; các trình duyệt khác chỉ nhận dạng micro. Đây là API có độ tương thích giới hạn, không phải file Blob hậu kỳ; muốn chép lời chắc chắn sau khi ghi cần thêm Whisper/server STT.

## Tệp

- `index.html`: toàn bộ giao diện, CSS và JavaScript trong một file độc lập.
