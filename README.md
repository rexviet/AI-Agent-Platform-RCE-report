> Tôi vừa report một lỗ hổng **RCE** trên một platform AI Agents.  
> Chỉ từ việc soi web API, tôi đã chiếm được shell trên server như một phiên SSH từ xa.
>
> Điều đáng nói là bug không nằm ở chỗ “AI quá thông minh”, mà nằm ở một thứ rất đời thường: **server tin vào requirement của agent và tự chạy install hộ**.

---

# How I found an RCE in an AI Agent platform

Gần đây tôi đã report một lỗ hổng **Remote Code Execution (RCE)** cho một platform AI Agents. Phía vendor đã xác nhận.

Tôi sẽ không public payload, endpoint cụ thể, hay script exploit hoàn chỉnh. Mục tiêu của bài này là chia sẻ lại tư duy tìm bug, exploit chain ở mức khái niệm, và lý do vì sao kiểu thiết kế này rất dễ trở thành một bề mặt tấn công nguy hiểm.

## Bối cảnh

Platform này có một tính năng tên là **Hands**.
![What is Hand?](./imgs/0-what-is-hand.png)

Hiểu đơn giản, mỗi “Hand” là một AI agent được cấu hình sẵn cho một loại tác vụ cụ thể. Ví dụ như browser automation, lead generation, research, prediction, content, v.v. Mỗi hand sẽ đi kèm với một số thành phần như:

- System prompt đã được tune sẵn
- Các tools mà hand được phép dùng
- Requirement / dependency để vận hành
- Dashboard theo dõi hoạt động

Nhìn ở góc độ sản phẩm, đây là một abstraction khá hợp lý: thay vì để người dùng phải tự ráp agent từ đầu, platform đóng gói sẵn các capability package để họ chỉ cần activate và dùng.

Vấn đề bắt đầu khi tôi soi web app và thấy API của tính năng này đang lộ ra nhiều hơn mức cần thiết.

## Manh mối đầu tiên: API detail hand lộ thông tin install dependency

Khi xem traffic của web app, tôi thấy có API trả về danh sách các hand và API trả về thông tin chi tiết của từng hand.

Ở API list, phần requirements chỉ hiện khá ngắn gọn.
![List Hands requirements?](./imgs/1-list-hands-requirements.png)

Nhưng ở API detail, phần requirements lại lộ ra nhiều metadata hơn, bao gồm cả **thông tin phục vụ cho việc cài dependency**.
![Detail Hand requirements?](./imgs/2-detail-hand-requirements.png)

Trong dữ liệu trả về, có thể thấy platform này không chỉ biết “hand cần gì”, mà còn biết **cài nó như thế nào** trên từng môi trường. Có những chỗ thậm chí còn gợi ý tới các lệnh install có khả năng gọi đặc quyền cao hơn bình thường.

Ngay lúc đó tôi chưa có RCE, nhưng tôi có một giả thuyết rất rõ:

> Nếu một hand có thể khai báo requirement, và server có luồng xử lý requirement bằng cách chạy install flow, thì requirement đó có thể trở thành primitive để thực thi lệnh.

Nói cách khác, đây không còn là metadata vô hại nữa. Nó đã chạm tới ranh giới giữa “cấu hình” và “thực thi”.

## Ý tưởng exploit

Từ đây, hướng suy nghĩ của tôi khá đơn giản:

- Nếu chỉ có các hand mặc định do vendor tạo sẵn thì rủi ro bị giới hạn phần nào
- Nhưng nếu tồn tại cách để tạo **custom hand**
- Và custom hand được phép khai báo requirement
- Và server có API để trigger dependency installation cho hand đó

...thì chuỗi exploit gần như đã hiện hình.

Lúc đó bài toán không còn là “có bug không”, mà là:

**người dùng có kiểm soát được input nào chảy vào install flow phía server hay không?**

## Trở ngại: web public không có chỗ tạo custom hand

Trên giao diện public, tôi không thấy tính năng tạo hand tùy chỉnh. Người dùng chỉ được activate các hand mặc định có sẵn.

Đây là điểm mà nhiều người dễ dừng lại và kết luận rằng attack path không thực tế. Nhưng với các sản phẩm kiểu SaaS hoặc agent platform, UI thường không phản ánh hết bề mặt tấn công thật. Có không ít capability đã tồn tại ở backend để phục vụ internal use, enterprise customer, hoặc roadmap tương lai, nhưng frontend chưa expose ra.

Vì vậy tôi chuyển sang kiểm tra codebase open source của họ. Platform này vừa có bản open source, vừa có bản SaaS/enterprise. Và đúng như tôi nghi ngờ: trong code có tồn tại **API create hand**.

Đó là khoảnh khắc mà giả thuyết ban đầu chuyển thành một exploit chain thực tế.

## Từ create hand tới remote shell

Sau khi xác nhận backend hỗ trợ tạo custom hand, phần còn lại chỉ là ghép các mảnh lại với nhau.

Ở mức khái niệm, chain khai thác của tôi gồm bốn bước:

### 1. Tạo một custom hand có requirement độc hại

Tôi tạo một hand mới, và trong phần requirement/install flow, tôi chèn vào một lệnh độc hại được ngụy trang để tránh bị phát hiện quá lộ liễu khi nhìn sơ qua dữ liệu.

Ý tưởng ở đây không phải là “hack AI”, mà là lợi dụng fact rằng server sẽ tin requirement của hand và cố thực hiện dependency installation thay cho nó.

### 2. Gọi API detail để verify hand đã tồn tại trên server

Sau khi tạo xong, tôi gọi lại API detail của hand để xác nhận object đã được lưu thành công, requirement đã lên server, và dữ liệu đúng như tôi mong muốn.

Bước này khá quan trọng vì nó xác nhận rằng payload không chỉ tồn tại ở client-side hay local state, mà thực sự đã được backend chấp nhận.

### 3. Trigger dependency installation của hand

Khi tôi gọi API kích hoạt quá trình dependency installation cho hand đó, server bắt đầu chạy install flow.

Đây chính là điểm chuyển từ “stored malicious config” sang “actual code execution”.

Và đúng như dự đoán, install flow đã trở thành execution path. Từ máy của tôi, tôi nhận được kết nối ngược trở lại từ server mục tiêu và có thể tương tác với nó như một phiên shell từ xa.

### 4. Cleanup

Sau khi đã chứng minh được khả năng thực thi lệnh trên server, tôi dọn các artifact liên quan để hạn chế để lại dấu vết không cần thiết, rồi chuẩn bị report cho vendor.

## Kết quả cuối cùng

Tôi đã có thể kết nối vào server mục tiêu như một phiên SSH tương tác, dù không hề có credential hợp lệ theo cách truyền thống.

Điều đáng chú ý là toàn bộ chain này không bắt đầu từ một endpoint nghe “nguy hiểm” như upload file, command runner hay CI/CD console. Nó bắt đầu từ một feature nhìn rất bình thường trong thế giới AI agents:

- Agent có requirement
- Platform hỗ trợ cài dependency
- Backend có capability tạo agent/hand
- Install flow chạy ở phía server

Khi ghép bốn mảnh đó lại, nó trở thành RCE.

## Nếu lỗi này bị khai thác ngoài thực tế, chuyện gì có thể xảy ra?

Đây mới là phần thực sự đáng ngại.

Một khi attacker đã có khả năng chạy lệnh trên server của một AI platform, impact không còn dừng ở mức “chiếm một shell cho vui”. Với loại sản phẩm này, hậu quả thực tế có thể rất nặng:

### Đánh cắp biến môi trường và secret nội bộ

Thông thường các platform AI agent sẽ phải giữ rất nhiều thông tin nhạy cảm trong environment variables hoặc secret store:

- API key cho model provider
- Database credentials
- Session secret
- JWT signing secret
- Access token tới các third-party services
- Cloud credentials
- Internal service URLs

Chỉ riêng việc đọc được các biến môi trường này đã đủ để mở ra những đường tấn công tiếp theo.

### Lợi dụng AI API key để đốt tiền hoặc làm hạ tầng trung gian

Nếu attacker lấy được API key của các nhà cung cấp model, họ có thể dùng chính tài khoản của nạn nhân để:

- Spam inference
- Chạy workload với chi phí lớn
- Biến hạ tầng của nạn nhân thành proxy cho các hoạt động khác
- Âm thầm đốt ngân sách AI mà doanh nghiệp không nhận ra ngay

Với các sản phẩm đang scale usage theo token hoặc compute, đây là một impact rất thực tế.

### Lợi dụng tài nguyên máy chủ để phục vụ mục đích khác

Khi đã có quyền chạy lệnh, attacker hoàn toàn có thể tận dụng CPU, RAM, network, disk, hoặc quyền truy cập nội bộ của máy chủ để làm những việc không liên quan gì tới sản phẩm ban đầu, ví dụ như:

- Chạy workload trái phép
- Đào coin
- Pivot sang service khác trong cùng network
- Tải thêm payload khác
- Duy trì persistence trên hệ thống

Ngay cả khi máy chủ đó không chứa dữ liệu quá nhạy cảm, nó vẫn là tài nguyên có giá trị.

### Mở rộng xâm nhập sang các hệ thống nội bộ khác

Một AI platform thường không đứng độc lập. Nó hay được nối với:

- Queue
- Object storage
- Vector database
- Observability stack
- Email service
- Billing service
- Internal admin tooling
- Cloud control plane

Nghĩa là một shell trên một node có thể chỉ là điểm vào ban đầu. Nếu isolation không đủ tốt, attacker có thể dùng nó làm bàn đạp để đi sâu hơn vào hạ tầng.

### Tổn hại danh tiếng doanh nghiệp

Đây là phần mà nhiều team kỹ thuật thường đánh giá thấp.

Với một công ty bán sản phẩm AI cho khách hàng, đặc biệt là khách enterprise, việc để lộ một bug kiểu “custom agent có thể dẫn tới RCE trên server” là một đòn rất nặng về mặt niềm tin.

Khách hàng sẽ không chỉ hỏi “đã fix chưa?”, mà còn hỏi:

- Dữ liệu của tôi có từng bị truy cập không?
- Secret có bị lộ không?
- Tenant isolation có thật sự an toàn không?
- Các capability khác của agent có đang tạo ra rủi ro tương tự không?
- Còn bao nhiêu hidden feature ở backend chưa được audit?

Một sự cố kiểu này, nếu bị khai thác thật ngoài thực tế, có thể gây tổn hại lâu dài tới uy tín kỹ thuật lẫn uy tín thương mại của doanh nghiệp.

## Responsible disclosure

Tôi đã report issue này cho vendor trước khi viết bài. Bài viết này được public lại với mục đích chia sẻ một case study thực tế về security trong các platform AI agent, không phải để cung cấp exploit guide.

Vì lý do đó, tôi chủ động lược bỏ:

- Tên sản phẩm
- Endpoint cụ thể
- Payload
- Script khai thác
- Chi tiết có thể giúp tái hiện bug

## Điều khiến case này đáng nhớ

Điểm thú vị nhất của bug này là nó không tới từ một kỹ thuật “cao siêu”. Không phải jailbreak model. Không phải prompt injection. Không phải chain-of-thought leak.

Nó tới từ một thứ rất quen thuộc trong software engineering:

> server tin vào dữ liệu cấu hình do người dùng kiểm soát, rồi thay mặt họ thực thi một install flow.

Khi mô hình agent platform ngày càng phổ biến, kiểu abstraction như “skill”, “hand”, “tool package”, “capability package”, “plugin”, “dependency installer” sẽ xuất hiện ngày càng nhiều. Và nếu phần packaging đó được nối trực tiếp với logic thực thi ở backend, bề mặt tấn công sẽ lớn hơn rất nhiều so với những gì người ta tưởng khi chỉ nhìn vào UI.
