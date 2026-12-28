# Wi-Fi Doctor cho Windows

[English](README.md) | Tiếng Việt

Để trợ lý AI kiểm tra Wi-Fi nhà bạn ngay trên máy tính Windows, theo cách một kỹ sư mạng làm: **đo trước, tìm đúng nguyên nhân, thay đổi ít nhất có thể, rồi đo lại bằng đúng bài kiểm tra đó để chứng minh kết quả.**

Phù hợp khi: Wi-Fi chậm hoặc chập chờn, gọi video hay chơi game bị giật, xem phim bị dừng hình, rớt mạng, hoặc không biết nên đặt kênh nào trên router.

## Công cụ làm gì

- **Đo mà không thay đổi gì.** Chỉ chạy các lệnh có sẵn của Windows để đọc thông tin. Việc kiểm tra không cài thêm gì.
- **Xác định lỗi nằm ở đâu:** sóng Wi-Fi giữa máy tính và router, bản thân máy tính, router, hay đường truyền của nhà mạng. Nhiều "lỗi Wi-Fi" thật ra là do đường truyền, và khi đó chỉnh Wi-Fi không giúp được gì.
- **Đề xuất thay đổi nhỏ nhất,** ví dụ một kênh sạch hơn, kèm giải thích tác dụng phụ và cách hoàn tác.
- **Hỏi trước mỗi thay đổi.** Bạn là người quyết định.
- **Đo lại theo cùng cách** và đưa ra bảng so sánh trước và sau.

## Bạn cần gì

- Máy tính Windows 10 hoặc 11, đang kết nối vào Wi-Fi cần kiểm tra.
- Một trợ lý AI lập trình có thể chạy lệnh trên máy tính. Hướng dẫn dưới đây dùng Claude Code, cần gói Claude trả phí (Pro trở lên); gói miễn phí không có Claude Code. Các trợ lý cùng loại khác (ví dụ OpenAI Codex) cũng dùng được: chỉ cần gửi cho chúng câu lệnh ở bước 3. Không có gói trả phí? Xem [Cách miễn phí, làm thủ công](#cách-miễn-phí-làm-thủ-công) bên dưới.
- Nếu muốn đổi cài đặt router: tài khoản đăng nhập trang quản trị router. Bạn tự gõ mật khẩu. Trợ lý không bao giờ cần mật khẩu của bạn.

## Cách dùng

**1. Cài Claude Code.** Mở menu Start, gõ `PowerShell`, mở lên, dán dòng sau rồi nhấn Enter:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Không cần quyền Administrator. Hướng dẫn chính thức: <https://code.claude.com/docs/en/setup>

**2. Khởi động.** Đóng PowerShell, mở lại, gõ `claude`, nhấn Enter và đăng nhập khi được yêu cầu.

**3. Dán câu sau** rồi nhấn Enter:

```
Làm theo https://raw.githubusercontent.com/rhan1/wifi-doctor-windows/main/SKILL.md để kiểm tra và tối ưu Wi-Fi của tôi. Trả lời bằng tiếng Việt và giải thích từng bước bằng từ ngữ đơn giản.
```

**4. Làm theo hướng dẫn.** Trợ lý sẽ hỏi vài câu và xin phép trước khi chạy từng lệnh. Hãy ngồi ở vị trí Wi-Fi thường kém. Toàn bộ quá trình mất khoảng 15 đến 30 phút.

Để dùng lại sau này, hãy nói với trợ lý: "Lưu lại thành skill tên wifi-doctor-windows."

## Cách miễn phí, làm thủ công

Không có gói trả phí? Bài kiểm tra này vẫn dùng được với trợ lý chat miễn phí (Claude, ChatGPT hoặc Gemini, trên trình duyệt hoặc ứng dụng điện thoại). Ở đó trợ lý không tự chạy lệnh được, nên bạn chạy lệnh và dán kết quả lại cho nó. Cách này lâu hơn, khoảng 30 đến 45 phút.

**1.** Mở <https://raw.githubusercontent.com/rhan1/wifi-doctor-windows/main/SKILL.md>, chọn tất cả (Ctrl+A) và sao chép (Ctrl+C).

**2.** Mở trợ lý chat, dán đoạn văn bản vào, thêm câu sau ở bên dưới rồi gửi:

```
Làm theo hướng dẫn ở trên để kiểm tra và tối ưu Wi-Fi của tôi trên Windows. Bạn không thể chạy lệnh trên máy tính của tôi: hãy đưa cho tôi từng khối lệnh một, tôi sẽ chạy trong PowerShell và dán kết quả lại. Trả lời bằng tiếng Việt và giải thích từng bước bằng từ ngữ đơn giản.
```

**3.** Trên máy tính, mở menu Start, gõ `PowerShell` và mở lên. Với mỗi lệnh trợ lý đưa ra: sao chép, dán vào PowerShell, nhấn Enter, sau đó chọn phần kết quả, sao chép và dán lại vào cuộc trò chuyện.

**4.** Giữ nguyên một cuộc trò chuyện đến khi xong, để trợ lý so sánh được kết quả trước và sau khi thay đổi.

Kết quả có chứa tên mạng và địa chỉ thiết bị của bạn. Trong cuộc trò chuyện riêng thì không sao; đừng đăng công khai.

## An toàn

- Việc kiểm tra chỉ đọc thông tin. Chỉ thay đổi khi bạn đồng ý.
- Đổi cài đặt router: bạn tự mở trang router và tự đăng nhập. Trợ lý chỉ cho bạn cần đổi mục nào, hoặc đổi giúp bạn nếu nó điều khiển được trình duyệt và bạn yêu cầu.
- Trợ lý sẽ không đụng đến tài khoản Internet (PPPoE), tường lửa, mở cổng, truy cập từ xa, firmware hay khôi phục cài đặt gốc, trừ khi bạn yêu cầu riêng.
- Đổi cài đặt Wi-Fi sẽ làm mọi thiết bị mất kết nối trong giây lát. Hãy chọn lúc ít người dùng.
- Kết quả có chứa tên mạng và địa chỉ thiết bị của bạn. Trợ lý sẽ che các thông tin này trong báo cáo; hãy kiểm tra lại trước khi chia sẻ công khai.
- Chỉ dùng trên mạng do bạn sở hữu hoặc quản lý.

## Kết quả có thể mong đợi

Với router do nhà mạng cấp, số cài đặt chỉnh được khá ít. Cải thiện thường gặp là độ trễ ổn định hơn sau khi chuyển sang kênh sạch hơn. Nếu số đo cho thấy lỗi nằm ở đường truyền, báo cáo sẽ có số liệu để bạn gửi cho nhà mạng.

## Ghi nhận

Phương pháp được phát triển từ hai dự án giấy phép MIT: [zemul/wifi-optimizer](https://github.com/zemul/wifi-optimizer) và [iAmCorey/wifi-optimizer](https://github.com/iAmCorey/wifi-optimizer). Bản này được viết lại bằng tiếng Anh cho Windows và bổ sung bài kiểm tra đường truyền và kiểm tra khi tải nặng.

## Giấy phép

MIT. Cung cấp nguyên trạng, không kèm bảo hành.
