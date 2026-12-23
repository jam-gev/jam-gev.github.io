# Workflow và agent

Ghi lại buổi học ngày 23/12/2026. Diễn giải bằng lời riêng, ví dụ tự đặt. Bài gốc: [Building effective agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents).

**Một câu để nhớ:** bắt đầu đơn giản. Biết trước các bước thì dùng workflow, không biết trước thì dùng agent, và chỉ thêm phức tạp khi đo thấy tốt hơn.

## 1. Workflow hay agent

Câu hỏi phân biệt: **ai quyết định bước tiếp theo?**

- **Workflow:** code quyết định. Giống nấu theo công thức.
- **Agent:** LLM quyết định. Giống đầu bếp tự nhìn tủ lạnh mà nấu.

Có gọi tool chưa chắc là agent. Chatbot luôn tìm tài liệu rồi mới trả lời vẫn là workflow, vì LLM không được chọn đường đi.

> **Ví dụ**
>
> - Mỗi sáng lấy doanh thu, viết tóm tắt, gửi sếp: **workflow**, ngày nào cũng đi đúng các bước đó.
> - Tìm lý do doanh thu giảm đột ngột: **agent**, bước sau phụ thuộc vào thứ vừa tìm ra.

### Hỏi lần lượt trước khi xây

1.  Một prompt tốt kèm vài ví dụ đã đủ chưa? Đủ thì dừng.
2.  Viết sẵn được các bước không? Được thì dùng workflow.
3.  Các bước thay đổi theo từng ca? Lúc này mới nghĩ tới agent.
4.  Có cách nào biết kết quả đúng hay sai không?
5.  Sai thì hậu quả tới đâu? Nặng thì phải có người duyệt.

### Cái giá của agent

Chậm hơn, tốn hơn, khó debug hơn, và lỗi cộng dồn: nếu mỗi bước đúng 95% và sai bước nào cũng hỏng, 10 bước chỉ còn khoảng 60%.

### Chuyển agent thành workflow

Cho agent chạy vài chục ca và lưu log. Đường nào lặp lại nhiều thì viết cứng thành workflow, ca lạ còn lại mới đưa cho agent. Nếu cứ phải thêm if/else mãi mà ca mới vẫn lọt thì để agent lo.

## 2. Viên gạch cơ bản

LLM gắn thêm những thứ nó cần (augmented LLM):

- **Retrieval:** tra thông tin, như bảng giá.
- **Tool:** làm hành động, như gắn tag, lưu nháp.
- **Memory:** nhớ thông tin, như khách từng khiếu nại.

Chỉ gắn thứ mà bước đó cần, vì thừa tool thì dễ chọn nhầm.

**Về framework:** nên thử gọi API trực tiếp trước. Nếu dùng framework, phải xem được chính xác prompt nào đã gửi đi.

## 3. Năm kiểu workflow

| Kiểu                 | Nhớ nhanh       | Dùng khi                                  |
|----------------------|-----------------|-------------------------------------------|
| Prompt chaining      | Dây chuyền      | Chia được thành các bước cố định          |
| Routing              | Ngã rẽ          | Có nhiều loại đầu vào cần xử lý khác nhau |
| Parallelization      | Làm cùng lúc    | Cần nhanh, kỹ hoặc chắc hơn               |
| Orchestrator-workers | Sếp chia việc   | Không biết trước có những việc con nào    |
| Evaluator-optimizer  | Viết, chấm, sửa | Tiêu chí rõ và sửa thêm thì tốt lên       |

### Prompt chaining

Bước sau dùng kết quả bước trước, ở giữa có thể đặt cổng kiểm tra.

> Viết dàn ý → thiếu phần giá thì dừng → đủ ý mới viết bài.

### Routing

Phân loại trước rồi đưa sang nhánh riêng. Câu dễ dùng model nhỏ, câu khó dùng model lớn. Luôn có nhánh "không chắc" chuyển cho người.

> Tin nhắn → hỏi giá / khiếu nại / spam / không chắc.

### Parallelization

- **Sectioning:** khác việc, chia ra làm. Một lượt soi giọng văn, một lượt soi đơn hàng, một lượt soi chính sách.
- **Voting:** cùng việc, làm nhiều lần cho chắc. Ba lượt cùng xét một tin có phải spam không; chỉ cần một lượt nói không phải thì chuyển cho người.

**Làm sao để 3 lượt khác nhau?** Từ yếu tới mạnh: tăng temperature (nếu model cho chỉnh), đổi góc nhìn trong prompt, dùng model khác nhau. Các lượt không được xem kết quả của nhau.

> **Ba góc nhìn cho một tin nghi là spam**
>
> 1.  Tìm dấu hiệu đây là spam.
> 2.  Tìm dấu hiệu đây là khách thật cần giúp.
> 3.  Nếu bỏ qua tin này, shop có thể mất gì?
>
> Cả ba đều kết luận "spam" hoặc "không spam" để đếm phiếu được.

### Orchestrator-workers

Một LLM đọc yêu cầu, tự chia việc, giao cho LLM khác rồi gộp lại. Khác sectioning ở chỗ LLM chia lúc chạy, không phải mình chia sẵn. Nên giới hạn số việc tối đa.

> Khách báo thiếu áo, giao trễ và mã giảm giá lỗi → sếp giao 3 thợ tra 3 chuyện → gộp thành một câu trả lời.

### Evaluator-optimizer

Một bên viết, một bên chấm và nói rõ sai ở đâu, lặp tới khi đạt. Đặt tối đa khoảng 3 vòng, quá thì chuyển cho người.

> Vòng 1: "Chưa xin lỗi, chưa nói bao giờ có hàng đổi." → viết lại.  
> Vòng 2: "Đủ ý, đạt." → lưu nháp.

Đếm chữ hay so giá thì dùng code, LLM chỉ chấm phần cần đọc hiểu.

## 4. Ví dụ trọn vẹn: tin nhắn của shop

    Nhận tin
     └ Phân loại (routing)
        ├ Hỏi giá    → tra bảng giá → nháp trả lời
        ├ Spam       → 3 lượt cùng xét → gắn tag
        ├ Khiếu nại  → tóm tắt → viết → chấm, sửa → nháp
        └ Không chắc → chuyển cho người

    Nhân viên đọc, sửa và gửi

- Không cần bước dịch riêng, chỉ dặn trả lời bằng ngôn ngữ của khách.
- Bước cuối là lưu nháp chờ duyệt, không tự gửi.
- Tin có hai ý thì gắn nhiều tag, xử lý khiếu nại trước.
- Lỗi đáng sợ nhất là khiếu nại rơi vào spam, nên thỉnh thoảng phải ngó lại tag spam.
- Đừng xây hết một lượt. Làm phân loại trước, đo, rồi mới thêm.

## 5. Làm agent cho an toàn

Agent là LLM dùng tool trong vòng lặp: nhận mục tiêu → hành động → **nhìn kết quả thật** → quyết định bước tiếp.

> Doanh thu giảm → tra vùng, thấy miền Nam giảm → tra sản phẩm, thấy áo khoác tụt → tra kho, hết hàng từ thứ Ba → báo cáo kèm số liệu.

- Giới hạn số bước và chi phí.
- Cấp quyền vừa đủ. Việc phân tích thì chỉ cho đọc.
- Người duyệt trước việc khó đảo ngược, như hoàn tiền.
- Chạy ở môi trường test trước.
- Lưu log từng bước, cho thấy nó đang định làm gì.

> **Agent đổi trả:** tra đơn và xem chính sách thì tự làm. Hoàn tiền phải duyệt. Nhắn tin thì tách đôi: hỏi mã đơn tự gửi được, còn tin có hứa hẹn phải duyệt.

## 6. Viết tool

Coi như đang viết hướng dẫn cho nhân viên mới.

- Tên rõ nghĩa: `ma_don_hang` tốt hơn `id`.
- Nói rõ khi nào dùng và khi nào không dùng.
- Chặn sai bằng code, đừng chỉ dặn trong prompt.
- Báo lỗi giúp nó tự sửa: "Không thấy đơn DH-123, mã phải có 5 số" tốt hơn "Error 400".

> **Chưa tốt:** "Hoàn tiền cho khách."  
> **Tốt:** "Tạo đề xuất hoàn tiền chờ duyệt. Cần mã đơn (dạng DH-12345) và số tiền VND, không vượt giá trị đơn. Không dùng khi khách chỉ muốn đổi size."

## 7. Cải thiện theo thời gian

LLM không tự học từ các lần chạy trước, nó chỉ biết thứ có trong prompt lần này. Muốn tốt lên thì mình phải cập nhật.

1.  Lưu lại các ca bị người sửa, kèm đáp án đúng.
2.  Tìm điểm chung của các lỗi.
3.  Thêm luật hoặc ví dụ vào prompt (few-shot).
4.  Chạy lại trên bộ kiểm tra khoảng 50 ca, tốt hơn mới dùng.

**Chọn ví dụ:** có đủ các loại, ưu tiên ca khó, ghi kèm lý do. Không lấy ca trong bộ kiểm tra làm ví dụ, vì như vậy là cho xem trước đề.

> "Hàng lỗi, xem ảnh ở link này" → **không spam**, vì nhắc tới món đã mua.

## 8. Tận dụng sức của AI

AI mạnh nhất khi tự biết được mình đúng hay sai. Các demo AI tự làm game chủ yếu sống nhờ vòng lặp này:

    viết code → chạy → nhìn kết quả → tự sửa → lặp lại

- **Cho nó mắt và tay:** tự chạy, đọc log, chụp màn hình, bấm thử.
- **Đích đến kiểm tra được:** "chạm quái mất 1 máu, hết máu hiện Game Over", không phải "làm game hay".
- **Làm từng lát nhỏ:** di chuyển → bắn → quái → điểm, lát nào ổn thì lưu lại.
- **Người chốt hai đầu:** nói muốn gì và đánh giá kết quả, ở giữa để nó tự làm.

**Vài năm tới (phỏng đoán):** khi ai cũng build được thì build không còn là lợi thế. Thứ có giá hơn là biết nên làm gì, biến ý mơ hồ thành yêu cầu rõ, dựng hệ thống để AI làm đúng và nhận ra khi nó sai.

## 9. Tự kiểm tra

Tự trả lời trước rồi mới nhìn dòng đáp án.

**Hỏi:** Chatbot luôn tìm tài liệu rồi mới trả lời là gì?  
**Đáp:** Workflow. LLM không quyết định đường đi.

**Hỏi:** Ba lượt cùng chấm một bài có vi phạm quy định không?  
**Đáp:** Voting: cùng một việc, làm nhiều lần cho chắc.

**Hỏi:** Sản phẩm nào cũng cần tiêu đề, mô tả và hashtag?  
**Đáp:** Sectioning: luôn đúng 3 phần, chia sẵn được.

**Hỏi:** So sánh shop với các đối thủ đang nổi, chưa biết là ai?  
**Đáp:** Orchestrator-workers: phải tìm ra đối thủ mới biết cần chia mấy việc.

**Hỏi:** Gắn tag tin nhắn có nên dùng evaluator-optimizer không?  
**Đáp:** Không. Tag chỉ có đúng hoặc sai, không có gì để trau chuốt. Muốn chắc hơn thì dùng voting hoặc thêm ví dụ.

**Hỏi:** Tool viết tốt có biến agent thành workflow không?  
**Đáp:** Không. Chỉ khi các bước được định sẵn thì nó mới là workflow.

**Hỏi:** Vì sao không để AI tự hoàn tiền?  
**Đáp:** Vì khó đảo ngược và sai là mất tiền, nên cần người duyệt.

