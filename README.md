# Track 1 · Day 17 — Problem Hypothesis & Conversation Guide

**Nội dung bài nộp**

1. [Thông tin cá nhân và nhóm](#phần-1--thông-tin-cá-nhân-và-nhóm)
2. [Problem Hypothesis Brief](#phần-2--problem-hypothesis-brief-chặng-1)
3. [Conversation Guide — phiên bản cuối](#phần-3--conversation-guide--phiên-bản-cuối)
4. [Practice Reflection](#phần-4--practice-reflection-chặng-4)
5. [AI Support Log](#phần-5--ai-support-log)

---

# Phần 1 · Thông tin nhóm

| | |
|---|---|
| **Tên nhóm** | 333 |
| **Case đã chọn** | **A — AI Tutor · Diagnostic Refresher** |
| **Sản phẩm** | VLearn |

**Thành viên nhóm**

| # | Họ và tên | MHV |
|---|---|---|
| 1 | Nguyễn Hoàng Minh | 2A202601764 |
| 2 | Nguyễn Việt Hải | 2A202601656 |
| 3 | Trịnh Hải Đăng | 2A202601602 |


---

# Phần 2 · Problem Hypothesis Brief (Chặng 1)

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

### Solution directive

> "Thêm nút 'Tôi chưa hiểu slide này', AI Tutor đọc slide bài học và giải thích lại cho học viên đúng chỗ họ đang kẹt."

### Phần nào trong directive đang mô tả hình thức triển khai

| Thành phần trong directive | Loại | Ghi chú |
|---|---|---|
| nút | Giao diện | Một entry point cụ thể, có thể thay bằng cử chỉ, lệnh, hoặc phát hiện tự động |
| Tôi chưa hiểu slide này | Tên feature / copy | Ràng buộc phạm vi kẹt vào đúng một slide |
| AI Tutor đọc slide | Công nghệ | Giả định nguồn tri thức là chính slide đó |
| giải thích lại | Cách can thiệp | Giả định biện pháp đúng là diễn giải lại, không phải ôn kiến thức nền, không phải nối với người thật |
| đúng chỗ họ đang kẹt | Kết quả kỳ vọng | Giả định hệ thống xác định được điểm kẹt |

### Ba giả định ngầm mà directive đang mang theo

1. Học viên **nhận ra** mình đang kẹt, ngay tại thời điểm họ bị kẹt.
2. Điểm kẹt **nằm trong phạm vi của slide đó**, không phải ở kiến thức nền của các bài trước.
3. Học viên **muốn được xử lý ngay tại chỗ**, thay vì ghi lại và quay lại sau.

### Capability trung tính

> Giúp một người học đang không hiểu tại một điểm trong bài học lấy lại đủ kiến thức về slide đó để tiếp tục, đủ nhanh để họ không phải rời khỏi bài học hoặc bỏ dở.


---

## 2. Change — Chuỗi thay đổi được kỳ vọng

### Chuỗi mắt xích

```
Solution
  → Learner nhận ra mình đang kẹt và chủ động yêu cầu hỗ trợ
  → Learner nhận được lời giải thích khớp với điểm kẹt thật
  → Learner tiếp tục bài học thay vì bỏ dở hoặc lướt qua
  → Outcome: tỷ lệ hoàn thành bài học tăng, lỗ hổng kiến thức không tích lũy
```

### Output và outcome

| | Nội dung |
|---|---|
| **Output team tạo ra** | Một nút trên màn hình bài học và một luồng AI sinh ra lời giải thích theo ngữ cảnh slide |
| **Outcome team chỉ có thể ảnh hưởng** | Học viên tiếp tục bài, hiểu đúng khái niệm, hoàn thành khóa, giảm số câu hỏi lặp lại gửi tới coach |

### Các thay đổi được kỳ vọng, viết rõ

1. **Thay đổi về nhận thức:** learner phải chuyển từ trạng thái mơ hồ (phần này hơi khó) sang trạng thái xác định (tôi đang kẹt ở đây) ngay trong lúc học.
2. **Thay đổi về hành vi:** learner phải dừng lại và yêu cầu hỗ trợ, thay vì lướt tiếp, hoặc mở tab khác để tự tra, hoặc ghi chú quay lại sau.
3. **Thay đổi về niềm tin:** learner phải tin lời giải thích của AI đủ để dựa vào nó mà đi tiếp, thay vì kiểm tra chéo với nguồn khác.
4. **Thay đổi ở phía vận hành:** coach và giảng viên phải chấp nhận rằng một phần câu hỏi sẽ được AI xử lý và họ không còn nhìn thấy trực tiếp.

### Nếu user không thay đổi hành vi thì sao?

Nếu learner không bấm nút, solution không tạo ra bất kỳ outcome nào. Toàn bộ chuỗi thay đổi đi qua **một mắt xích duy nhất là hành vi chủ động của learner**, và đây chính là mắt xích yếu nhất, vì directive giả định rằng learner tự nhận ra điểm kẹt của mình.

---

## 3. Actor — Các nhóm người có liên quan (Stakeholders)


| Actor | Họ đang làm gì | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào |
|---|---|---|---|
| **Learner** (người bấm nút) | Tự học bài trên VLearn, trong giờ và ngoài giờ, một mình | Mất mạch, tốn thời gian tự tra, hiểu sai mà không biết, bỏ dở bài | Đi tiếp được bài học mà không phải rời khỏi màn hình |
| **Lab coach / TA** | Kèm nhóm nhỏ, chữa bài, trả lời câu hỏi ngoài buổi lab | Bị hỏi lặp lại cùng vài khái niệm nền, trả lời thủ công từng người, mất thời gian ngoài giờ | Giảm tải lớp câu hỏi cơ bản, dành thời gian cho câu hỏi khó |
| **Giảng viên / đội nội dung** | Thiết kế slide, dạy, cập nhật tài liệu | Không có tín hiệu slide nào đang gãy; chỉ phát hiện lỗ hổng khi chấm bài hoặc khi learner đã bỏ | Có dữ liệu về điểm kẹt để viết lại nội dung |
| **Platform support** | Nhận và định tuyến yêu cầu hỗ trợ | Nhận ticket dạng "tôi không hiểu bài", vốn nằm ngoài phạm vi xử lý của họ; ticket treo làm hỏng SLA | Giảm loại ticket không giải được |


### Ai thực sự sở hữu pain?

Người nhận feature là learner, nhưng pain có thể đang nằm ở coach hoặc support. Nếu directive này xuất phát từ việc coach quá tải hoặc support nhận quá nhiều ticket học thuật, thì đây là một giải pháp **chuyển pain của bên trong sang hành vi của learner** — và nó chỉ hoạt động nếu learner chịu đổi hành vi.

Cần chú ý thêm một hậu quả ngược: nếu AI hấp thụ hết câu hỏi, coach mất đi tín hiệu chẩn đoán mà trước đây họ có được thông qua chính những câu hỏi đó.

### Actor nhóm chọn để điều tra trước

**Learner.**

### Vì sao chọn nhánh này thay vì actor khác

Không phải vì learner chắc chắn là người đau nhất, mà vì learner là **điểm nghẽn của toàn bộ chuỗi change**. Dù pain gốc nằm ở coach hay ở đội nội dung, mọi outcome đều phải đi qua hành vi chủ động của learner tại đúng khoảnh khắc kẹt. Nếu learner không nhận ra hoặc không chịu dừng lại yêu cầu hỗ trợ, giả thuyết nào ở các nhánh khác cũng không cứu được directive.


---

## 4. Situation & Job

### Chuỗi tình huống

```
Tình huống bắt đầu
  Learner đang tự học một bài trên VLearn, trong giờ học chính hoặc ngoài giờ,
  và gặp một đoạn không hiểu.

→ Việc họ đang cố hoàn thành
  Hiểu đủ nội dung để học tiếp và hoàn thành bài trong phiên học đang có.

→ Hiện tại họ làm như thế nào
  Đọc lại slide vài lần, tua lại video, mở tab tìm kiếm hoặc hỏi công cụ AI ngoài,
  hỏi bạn cùng lớp, hoặc đánh dấu để quay lại sau.

→ Điểm bắt đầu gặp vướng mắc
  Họ không xác định được chính xác mình đang thiếu gì, nên không biết phải tra cái gì;
  kết quả tìm được không khớp ngữ cảnh bài học và phiên học bị đứt.
```

### Mô tả Situation & Job

Khi **đang tự học một bài trên VLearn trong giờ hoặc ngoài giờ và gặp một đoạn không hiểu**, **learner** đang cố **hiểu đủ để học tiếp trong phiên đang có** bằng cách **đọc lại slide,  hoặc mở công cụ tìm kiếm bên ngoài**.

### JTBD Hypothesis

Khi **tôi mất mạch hiểu ở một điểm trong bài học và không có ai để hỏi ngay lúc đó**, tôi muốn **lấy lại đủ kiến thức để tiếp tục bài học**, để có thể **hoàn thành bài trong phiên học này thay vì bỏ dở và tích lũy lỗ hổng kiến thức của tôi**.

Job này vẫn tồn tại nếu bỏ hết AI và nút bấm khỏi bối cảnh: người tự học vẫn phải gỡ điểm kẹt để đi tiếp.

---

## 5. Pain — Các cách giải thích cạnh tranh

Cùng một hành vi quan sát được, thì learner dừng lại lâu bất thường ở một slide rồi hoặc bỏ phiên học hoặc lướt tiếp, thì ta có ít nhất ba cách giải thích.

### Pain Hypothesis A — Không tự chẩn đoán được mình thiếu gì

Khi **đang tự học và gặp một đoạn không hiểu**, **learner** gặp khó khăn trong việc **lấy lại mạch hiểu để đi tiếp** vì **họ không xác định được mình đang thiếu chính xác kiến thức nền nào, nên không biết phải tra cứu cái gì**, dẫn đến **việc họ mất nhiều phút tìm kiếm ra kết quả không khớp ngữ cảnh, phiên học bị đứt và bài thường bị bỏ dở**.

### Pain Hypothesis B — Kẹt nhưng chi phí cảm nhận được quá thấp để dừng lại

Khi **đang tự học và gặp một đoạn không hiểu**, **learner** gặp khó khăn trong việc **hiểu đúng bài** vì **việc lướt qua không gây hậu quả tức thì nào, trong khi dừng lại xử lý thì tốn công ngay lập tức**, dẫn đến **họ đánh dấu "quay lại sau" rồi không quay lại, và lỗ hổng chỉ lộ ra ở bài tập cuối hoặc kỳ thi**.

### Pain Hypothesis C — Rào cản là xã hội, không phải nhận thức

Khi **kẹt ở một chỗ trông có vẻ cơ bản trong lớp có kênh chung**, **learner** gặp khó khăn trong việc **hỏi để gỡ kẹt** vì **họ ngại bị đánh giá khi công khai thừa nhận chưa hiểu**, dẫn đến **họ im lặng, tự đoán, và đôi khi hiểu sai mà không ai phát hiện**.

### Ghi chú phân biệt

Ba giả thuyết này dẫn tới ba solution rất khác nhau. 

A cần công cụ chẩn đoán. 

B cần cơ chế làm cho hậu quả hiện ra sớm, chứ giải thích lại là vô ích. 

C cần kênh hỏi riêng tư, và ở đây AI có lợi thế tự nhiên mà không cần giỏi chẩn đoán.

Vậy nếu **directive hiện tại chỉ giải quyết A**, trong khi nó lại vô tình có lợi cho C, và hoàn toàn thất bại nếu B đúng.

### Pain có còn tồn tại nếu solution directive biến mất khỏi đầu nhóm không?

Có, ở A và C. Người tự học vẫn kẹt và vẫn phải xoay xở. Ở B thì pain không nằm ở learner mà nằm ở phía nhà trường và giảng viên, thì người chịu hậu quả là họ, không phải learner.

### Giả thuyết nhóm chọn để điều tra trước

**A**, nhưng thiết kế câu hỏi để phân biệt được A với B ngay trong cùng một câu chuyện.

### Lý do chọn

A là giả thuyết trực tiếp đứng sau directive; nếu A sai thì cả directive sụp đổ. Ngoài ra A là giả thuyết duy nhất có thể kiểm chứng bằng dấu vết hành vi cụ thể, thời gian bỏ ra, từ khóa đã tra, tab đã mở, người đã hỏi. Còn B và C thì phải suy ra gián tiếp từ cùng một câu chuyện, nên nhóm sẽ nghe chúng như tín hiệu phản chứng trong lúc điều tra A.

---

## 6. Evidence — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| **Situation có thật** | Learner kể được một lần cụ thể trong 7 ngày qua: bài nào, đoạn nào, đang học lúc mấy giờ, đang học một mình hay không | Không nhớ nổi một lần nào; phải nói chung chung "thỉnh thoảng cũng có"; hoặc lần gần nhất đã cách đây vài tháng |
| **Pain có ý nghĩa** | Họ mô tả được cảm giác mất mạch và nói rõ việc đó làm hỏng phiên học; thời gian bỏ ra đo được bằng phút | Họ nói "cũng bình thường thôi", lướt qua rồi học tiếp và không thấy phiền; pain chỉ xuất hiện khi được gợi ý |
| **Workaround tồn tại** | Kể được cụ thể: đã mở ChatGPT/Google, đã tra từ khóa gì, đã nhắn ai, đã tua lại video bao nhiêu lần | Không làm gì cả; hoặc chỉ nói "chắc là tôi sẽ tra Google" ở thì tương lai thay vì kể lại việc đã làm |
| **Consequence tồn tại** | Bỏ dở bài và không quay lại; nộp bài tập sai đúng phần đó; phải học lại buổi sau; mất buổi tối cho một khái niệm | Họ vẫn hoàn thành bài đúng hạn; điểm không bị ảnh hưởng; không có hậu quả nào kể được |
| **Pattern có lặp** | Kể được ít nhất hai lần trong tháng gần đây, ở các bài khác nhau; nhận ra nó xảy ra ở cùng một loại nội dung | Chỉ có duy nhất một lần và do một bài đặc biệt khó; hoặc nguyên nhân là lý do khác như mất tập trung, mạng chậm, học lúc quá mệt |

### Evidence sẽ khiến nhóm sửa hypothesis từ A sang B

Learner kể được sự kiện kẹt, nhưng không có workaround nào và không có hậu quả nào. Họ lướt qua một cách bình thản. Khi đó barrier không phải là "không chẩn đoán được", mà là "không đủ động lực để dừng lại".

### Evidence sẽ khiến nhóm sửa hypothesis từ A sang C

Learner có workaround, nhưng workaround đó né tránh người khác một cách có chủ ý — tự tra thay vì hỏi, dù biết rõ có coach sẵn sàng trả lời. Khi đó barrier là xã hội chứ không phải nhận thức.

---

## Chốt Problem Hypothesis và park solution

### Problem Hypothesis nhóm mang sang Chặng 2

> Khi learner tự học một bài trên VLearn trong giờ hoặc ngoài giờ và mất mạch hiểu tại một điểm, họ không xác định được mình đang thiếu chính xác kiến thức nền nào, nên workaround duy nhất là tìm kiếm bên ngoài với từ khóa không khớp ngữ cảnh bài học; hậu quả là phiên học bị đứt và bài thường bị bỏ dở, còn lỗ hổng thì chỉ lộ ra ở bài tập về sau.

### Điều gì phải đúng để giả thuyết đứng vững

1. Khoảnh khắc kẹt xảy ra đủ thường xuyên, và learner nhớ được nó như một sự kiện cụ thể.
2. Learner **nhận ra** mình đang kẹt tại thời điểm kẹt, chứ không phải chỉ phát hiện về sau khi làm bài tập.
3. Learner đã thực sự bỏ công xử lý — tồn tại workaround đo được bằng thời gian hoặc số lần thử.
4. Có hậu quả thật, quan sát được, không chỉ là cảm giác khó chịu.
5. Barrier nằm ở việc không xác định được điểm thiếu, chứ không phải ở động lực hay ở tâm lý ngại hỏi.

### Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết

1. Learner không nhớ được một sự kiện nào trong 7 ngày qua.
2. Learner kẹt nhưng không làm gì và cũng không thấy phiền giả thuyết chuyển sang B.
3. Learner biết rất rõ mình thiếu gì, vấn đề chỉ là không có thời gian quay lại học phần nền barrier là thời gian chứ không phải chẩn đoán.
4. Learner né hỏi người thật một cách có chủ ý giả thuyết chuyển sang C.
5. Nguyên nhân thật là mất tập trung: họ trôi mất vài slide trước đó, nên slide đang xem không phải nơi vấn đề bắt đầu.

### Solution Parking Lot

Nhóm dừng lại ở đây và không phát triển tiếp bất kỳ hướng nào cho tới khi có evidence.

| | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---|---|---|
| 1 | Nút "Tôi chưa hiểu" với AI chẩn đoán điểm thiếu rồi cho ôn lại khái niệm nền (directive gốc) | AI |
| 2 | Gắn sẵn link tới bài học nền cho từng khái niệm xuất hiện trong slide, do đội nội dung khai báo thủ công | Không AI |
| 3 | Một câu kiểm tra nhanh ở cuối mỗi phần; trả lời sai thì tự động mở lại phần nền tương ứng | Không AI |
| 4 | Thư viện câu hỏi thường gặp gắn theo từng slide; coach trả lời một lần, mọi learner sau đó đọc lại | Không AI |
| 5 | Đánh dấu điểm kẹt ẩn danh, gom thành Support Queue theo slide cho coach và đội nội dung xử lý theo lô | Không AI |
| 6 | AI tổng hợp các điểm kẹt theo slide thành báo cáo cho đội nội dung viết lại tài liệu, không can thiệp vào learner | AI |

Ghi chú: các hướng 2 đến 5 giải quyết cùng một capability trung tính mà không cần AI. Nếu evidence cho thấy pain thật nằm ở phía coach hoặc đội nội dung, hướng 5 và 6 sẽ phù hợp hơn directive gốc.

---

# Phần 3 · Conversation Guide — phiên bản cuối

**Trạng thái:** bản đã sửa sau khi luyện ở Chặng 3

> Mỗi thành viên trong nhóm phụ trách một actor riêng và có một Conversation Guide riêng. Cả ba guide dưới đây cùng phục vụ một Problem Hypothesis ở Phần 2, nhưng đi vào từ ba phía: người chứng kiến điểm kẹt (coach), người bị kẹt lúc tự học ngoài giờ, và người bị kẹt ngay trong giờ học.

| Guide | Người thực hiện | MHV | Actor phụ trách |
|---|---|---|---|
| 1 | Nguyễn Hoàng Minh | 2A202601764 | Lab coach / TA |
| 2 | Nguyễn Việt Hải | 2A202601656 | Learner — tự học ngoài giờ |
| 3 | Trịnh Hải Đăng | 2A202601602 | Learner — bị kẹt trong giờ học |

---

## Guide 1 · Nguyễn Hoàng Minh — Lab coach

**Case:** A — AI Tutor · Diagnostic Refresher (VLearn)

**Đối tượng phỏng vấn:** Lab coach / TA đang kèm learner

**Thời lượng:** 15 phút mỗi lượt

**Nguyên tắc:** Không nhắc tới nút, tới AI Tutor, tới bất kỳ solution nào. Đây là problem interview.

**Trạng thái:** bản đã sửa sau buổi luyện ở Chặng 3. Các mục có dấu **[sửa]** là chỗ được thay đổi; lý do của từng thay đổi ghi ở [Phần 4 · Câu 3](#câu-3--sau-khi-luyện-nhóm-đã-sửa-conversation-guide-ở-đâu-và-vì-sao).

---

### 0. Coach làm chứng cho điều gì, và không làm chứng cho điều gì

| Coach **có thể** làm chứng | Coach **không thể** làm chứng |
|---|---|
| Lần gần nhất một learner tìm đến họ vì không hiểu bài | Learner đã nghĩ gì trong đầu lúc kẹt |
| Learner mô tả điểm kẹt của mình chính xác đến đâu | Vì sao những learner khác đã im lặng |
| Coach mất bao lâu để xác định learner thực sự thiếu gì | Learner có bỏ dở bài hay không, nếu họ không hỏi |
| Tần suất, kênh liên lạc, thời điểm trong ngày | Cảm giác phiền của learner |
| Workaround coach đã dùng và hậu quả của nó | |

Vì vậy: mọi phát biểu của coach **về learner** được ghi vào Interview Record dưới nhãn `nghe lại` (second-hand), không phải `sự kiện đã xảy ra`. Chỉ những gì chính coach đã làm mới là evidence trực tiếp.

---

### 1. Big 3 điều học từ cuộc này

**B1 · Learner mô tả điểm kẹt như thế nào khi tìm đến coach?**

Nếu learner nói mơ hồ ("em không hiểu chỗ này", "em đọc mà không vào") và coach phải hỏi ngược nhiều lần → Pain A mạnh lên.
Nếu learner chỉ đúng khái niệm mình thiếu ("em không nhớ phần chuẩn hóa dữ liệu ở bài 3") → Pain A yếu đi, barrier là thời gian hoặc động lực chứ không phải chẩn đoán.

**B2 · Coach thực sự đã làm gì, mất bao nhiêu công, và đã thử cách nào khác?**

Đây là pain trực tiếp của coach, đồng thời là thước đo chi phí thật của việc chẩn đoán thủ công.

**B3 · Chuyện gì xảy ra với learner kẹt nhưng không hỏi?**

Coach phát hiện họ lúc nào và bằng cách nào. Đây là chỗ phân biệt B và C: learner im lặng vì không thấy phiền (B), hay vì ngại hỏi (C).

---

### 2. Mở đầu 

> "Chào anh/chị. Em đang trong một bài tập về product discovery, và em đang tìm hiểu cách các lab coach hỗ trợ learner trên VLearn. Nếu được, em xin phép ghi âm để không phải vừa nghe vừa ghi, bản ghi chỉ dùng trong nội bộ bài tập của nhóm em. Anh/chị thấy ổn không ạ?"

Không dùng các mở đầu sau: "Em muốn hỏi ý kiến anh/chị về một ý tưởng", "Nhóm em đang xây một tính năng", "Em muốn khảo sát nhu cầu hỗ trợ học tập".

---

### 3. Bộ câu hỏi

Ký hiệu: **[C]** = câu lõi, bắt buộc hỏi trong 15 phút. **[+]** = probe, hỏi khi có thời gian hoặc khi câu trả lời mở ra hướng đáng đào.

#### Khối 1 · Event — Neo vào một sự kiện gần nhất

**[C] 1.** Lần gần nhất có một learner tìm đến anh/chị vì không hiểu một phần bài học là khi nào? Anh/chị kể lại giúp em chuyện đó diễn ra thế nào ạ.

**[C] 1b. [sửa]** Buổi gần nhất đó là buổi nào ạ? Bạn nào hỏi, và câu đầu tiên bạn ấy nói là gì?

> **Luật chặn:** chưa có đủ một buổi cụ thể, một người cụ thể và một câu nói cụ thể thì **không đi tiếp sang Khối 2**. Nếu coach trả lời ở thì thói quen — "thường sẽ là", "đôi lúc", "có nhiều trường hợp" — thì hỏi lại câu 1b thêm một lần nữa trước khi chuyển khối.

- **[+] [sửa]** Lúc đó anh/chị đang ở đâu và đang làm gì ạ? *(thay câu cũ "trong buổi lab hay ngoài giờ" — câu cũ đưa sẵn hai lựa chọn)*
- **[+] [sửa]** Bạn ấy tìm tới anh/chị bằng cách nào ạ? *(thay câu cũ liệt kê sẵn nhắn riêng / hỏi trong group / đợi buổi gặp)*
- **[+]** Anh/chị còn nhớ bạn ấy nhắn gì không? Đại ý câu đầu tiên là gì ạ?

*Vì sao hỏi:* thay câu "thường thì learner hay hỏi anh/chị những gì" bằng một sự kiện có ngày giờ. Câu nguyên văn của learner chính là dữ liệu cho B1. Buổi luyện cho thấy chỉ một câu neo là không đủ — người trả lời trôi về thì thói quen ngay từ lượt đầu, nên phải có câu 1b và luật chặn đi kèm.

#### Khối 2 · Frequency — Đặt sự kiện vào bối cảnh

**[C] 2.** Trong một tuần điển hình, anh/chị nhận khoảng bao nhiêu câu hỏi kiểu như vậy ạ?

- **[+] [sửa]** Trong một tuần thì câu hỏi rơi vào lúc nào ạ? *(thay câu cũ "dồn vào một thời điểm hay rải đều" — câu cũ đưa sẵn hai lựa chọn)*
- **[+]** Có bài học hoặc phần nội dung nào bị hỏi nhiều hơn hẳn các phần khác không ạ?
- **[C] [sửa]** Ở phần setup môi trường, learner thường kẹt ở bước nào ạ? Ca gần nhất anh/chị xử lý thế nào?

*Vì sao hỏi:* tương ứng câu "40–50 quyết định mỗi ngày" của Phiên bản 2. Con số biến một câu chuyện đơn lẻ thành một pattern.
Câu setup môi trường được thêm vì buổi luyện cho thấy đây là phần bị hỏi nhiều nhất theo lời coach, trong khi guide cũ không có câu nào đi sâu vào nó — nhóm đã mặc định pain nằm ở việc hiểu khái niệm trong slide. Nếu phần lớn câu hỏi là lỗi kỹ thuật lúc thao tác chứ không phải chỗ không hiểu khái niệm, thì directive gốc đang nhắm sai loại pain.

#### Khối 3 · Behavior — Coach đã làm gì, và tốn bao nhiêu

**[C] 3.** Quay lại lần gần nhất đó, sau khi nhận được câu hỏi thì anh/chị làm gì tiếp theo ạ?

- **[C]** Anh/chị có phải hỏi lại bạn ấy để biết bạn ấy kẹt ở chỗ nào không? Mấy lượt qua lại ạ?
- **[C] [sửa]** Mất khoảng bao lâu để anh/chị biết được bạn ấy thực sự thiếu cái gì? *(nâng từ probe lên câu lõi)*
- **[+]** Chỗ nào trong quá trình đó làm anh/chị thấy mất thời gian nhất?

**[C] 3b. [sửa]** Có lần nào anh/chị hiểu sai ý hỏi của bạn ấy không ạ? Lần gần nhất là chuyện gì, và anh/chị phát hiện ra mình hiểu sai vào lúc nào?

- **[+]** Sau khi phát hiện thì anh/chị làm lại từ đâu ạ? Mất thêm bao lâu?
- **[+]** Anh/chị có nhớ bạn ấy đã diễn đạt câu hỏi đó như thế nào không?

*Vì sao hỏi:* đây là câu đắt nhất của cả cuộc. Số lượt hỏi ngược để định vị điểm kẹt là proxy đo được cho Pain A, và đồng thời là pain trực tiếp của coach.
Câu 3b được nâng thành câu lõi riêng sau buổi luyện: coach đã tự nói ra rằng **có nhiều trường hợp hiểu sai ý hỏi của learner**, nhưng ở guide cũ đây chỉ là một probe phụ nên bị bỏ qua khi thiếu thời gian. Đây là bằng chứng trực tiếp nhất cho Pain A — nếu người ngồi ngay cạnh, nhìn được màn hình, mà vẫn hiểu sai, thì việc learner không diễn đạt được điểm kẹt của mình là có thật.

#### Khối 4 · Workaround — Họ đã thử cách nào khác

**[C] 4. [sửa]** Anh/chị đã thử cách nào để **không phải trả lời lại cùng một câu từ đầu** chưa ạ?

- **[C]** Anh/chị kể thêm về cách đó giúp em. Nó chạy thế nào ạ?
- **[+]** Cách đó có đỡ được không? Bây giờ anh/chị còn dùng nữa không?
- **[+]** Nếu không dùng nữa thì vì sao ạ?

> **Lưu ý khi nghe:** nếu câu trả lời là "em còn trả lời qua tin nhắn, qua email" thì đó là **kênh khác**, không phải **cách làm khác** — coach vẫn đang trả lời thủ công từng người. Ghi nhận nhưng hỏi lại đúng vào việc lặp: *"Còn cách nào để lần sau không phải gõ lại từ đầu không ạ?"*

*Vì sao hỏi:* đây là cặp câu 4–5 của Phiên bản 2, chỗ mà bác sĩ tự khai ra "họ thường mắc lỗi và đôi khi còn không tiết kiệm được thời gian". Câu "kể thêm" mở ra chi phí thật của workaround. Đừng bỏ câu này.
Câu 4 được viết lại sau buổi luyện: bản cũ "đã thử cách nào khác chưa" quá rộng nên coach hiểu thành "kênh nào khác" và trả lời là tin nhắn với email. Bản mới nhắm thẳng vào việc lặp lại, tức là vào chi phí thật.

#### Khối 5 · Consequence — Hậu quả quan sát được

**[C] 5.** Có lần nào anh/chị không trả lời kịp không ạ? Sau đó chuyện gì xảy ra với bạn learner đó?

- **[C] [sửa]** Buổi gần nhất anh/chị nhận khoảng bao nhiêu câu ạ? Hôm đó anh/chị phải hoãn việc gì lại? *(thay câu cũ "chiếm khoảng bao nhiêu thời gian trong tuần")*
- **[+]** Việc bị hoãn hôm đó anh/chị làm bù vào lúc nào ạ?
- **[+]** Có câu hỏi nào anh/chị quyết định để đó, không trả lời không? Lần đó vì sao ạ?
- **[C] [sửa]** Những câu ngoài lề mà anh/chị không trả lời thường là loại nào ạ? Sau đó bạn learner đó xoay xở thế nào?

*Vì sao hỏi:* câu cuối cùng là câu phản chứng. Nếu coach thoải mái bỏ qua một số câu hỏi mà không thấy áy náy, pain phía coach nhỏ hơn nhóm tưởng.
Hai sửa đổi sau buổi luyện. **Một,** câu hỏi định tính bị bỏ: coach trả lời "rất nhiều thời gian và ảnh hưởng tới công việc khác", và một mệnh đề như vậy không dùng làm evidence được — câu mới buộc quy về một buổi cụ thể và một việc cụ thể bị hoãn. **Hai,** thêm câu về nhóm câu hỏi bị loại: coach cho biết có bỏ qua các câu ngoài lề, nên khối lượng câu hỏi thô không đồng nghĩa với khối lượng pain; cần tách phần coach đã lọc bỏ ra khỏi phần thực sự được hỗ trợ.

#### Khối 6 · Phân biệt A / B / C

**[C] 6.** Trong nhóm anh/chị kèm, có bạn nào anh/chị biết là đang kẹt nhưng chưa bao giờ hỏi không ạ?

- **[C]** Anh/chị nhận ra bạn ấy đang kẹt bằng cách nào?
- **[+]** Lúc đó anh/chị có chủ động hỏi bạn ấy không? Bạn ấy trả lời thế nào ạ?
- **[+] [sửa]** Anh/chị phát hiện ra vào lúc nào ạ? *(thay câu cũ đưa sẵn hai lựa chọn "trong buổi lab hay lúc chấm bài")*

**[C] 6b. [sửa]** Anh/chị nhìn vào là biết bạn ấy đang gặp lỗi gì. Lần gần nhất anh/chị thấy nhưng **quyết định không nói gì** là khi nào ạ?

- **[C]** Lúc đó vì sao anh/chị chọn không can thiệp ạ?
- **[+]** Sau đó bạn ấy tự gỡ được không? Mất bao lâu?
- **[+]** Có lần nào anh/chị để im rồi sau đó thấy tiếc vì lẽ ra nên nói không ạ?

*Vì sao hỏi:* nếu learner im lặng và coach chỉ phát hiện lúc chấm bài, và learner nói kiểu "em thấy cũng không cần thiết phải hỏi" → nghiêng về B. Nếu learner nói "em ngại hỏi vì sợ câu hỏi ngớ ngẩn" → nghiêng về C.
Câu 6b là phát hiện lớn nhất của buổi luyện: coach cho biết **nhìn vào là biết learner gặp lỗi gì, nhưng thường ít hỏi để learner chủ động hơn**. Đây là một lựa chọn sư phạm có chủ đích, không phải một khoảng trống công cụ — nghĩa là kênh hỏi người thật đang bị chặn từ cả hai đầu, và nó làm đổi cả bản đồ pain của case. Guide cũ không có chỗ nào chạm tới khả năng này.

**[+] 7.** Giữa các bạn hay hỏi và các bạn không bao giờ hỏi, anh/chị thấy khác nhau ở điểm gì không ạ?

---

### 4. Đóng 

Theo Mom Test, cuộc phỏng vấn nên kết thúc bằng một bước tiếp theo có chi phí thật đối với người trả lời, chứ không phải bằng lời cảm ơn suông.

> **[sửa] Mốc thời gian bắt buộc:** còn **3 phút** là dừng khối đang hỏi giữa chừng, không cố hỏi nốt, chuyển thẳng sang câu xin giới thiệu dưới đây.

> "Em muốn nghe thêm từ phía learner nữa. Anh/chị giới thiệu giúp em một hai bạn trong nhóm anh/chị đang kèm được không ạ?"

Nếu coach đồng ý và thực sự gửi liên hệ → tín hiệu cho thấy chủ đề này quan trọng với họ. Nếu coach ậm ừ rồi không gửi → đó cũng là một dữ liệu về mức độ quan trọng của pain.

Mốc 3 phút được thêm sau buổi luyện, vì bước này đã bị bỏ do hết giờ — mất một nguồn phỏng vấn tiếp theo, đồng thời mất luôn phép thử về mức độ quan trọng của chủ đề đối với coach.

---

### 5. Câu tuyệt đối không hỏi, và câu thay thế

| Không hỏi | Vì sao hỏng | Hỏi thay bằng |
|---|---|---|
| "Anh/chị thấy nếu có AI giải thích lại bài cho learner thì có hay không?" | Lộ solution, và chỉ thu được opinion | "Lần gần nhất bạn learner hỏi anh/chị vì không hiểu bài là khi nào?" |
| "Anh/chị có muốn giảm bớt số câu hỏi lặp lại không?" | Ai cũng muốn cái tốt hơn, câu trả lời luôn là có | "Anh/chị đã thử cách nào để không phải trả lời lại từ đầu chưa?" |
| "Thường thì learner hay kẹt ở đâu?" | "Thường thì" mời gọi khái quát hóa, không phải trí nhớ | "Trong lần gần nhất đó, bạn ấy kẹt ở đâu?" |
| "Anh/chị có nghĩ learner tự biết mình thiếu gì không?" | Xin dự đoán về người khác | "Anh/chị phải hỏi lại mấy lượt mới biết bạn ấy thiếu gì?" |
| "Nếu có công cụ X thì anh/chị dùng chứ?" | Mọi thứ thuộc về tương lai đều là dự đoán quá lạc quan | "Bây giờ anh/chị đang xử lý việc đó bằng cách nào?" |
| "Việc này chắc mệt lắm nhỉ?" | Câu hỏi dẫn dắt, mớm sẵn cảm xúc | **[sửa]** "Buổi gần nhất anh/chị nhận bao nhiêu câu? Hôm đó phải hoãn việc gì lại?" |
| **[sửa]** "Anh/chị trả lời trực tiếp hay qua tin nhắn, hay để learner tự tra?" | Câu multiple-choice: lựa chọn do người hỏi nghĩ ra trước, người trả lời chỉ việc chọn một cái cho xong | "Sau khi nhận được câu hỏi thì anh/chị làm gì tiếp theo ạ?" |
| **[sửa]** "Việc này chiếm bao nhiêu thời gian của anh/chị trong tuần?" | Hỏi về "một tuần điển hình" cho ra câu trả lời định tính kiểu "rất nhiều" — không dùng làm evidence được | "Buổi gần nhất là bao nhiêu câu, và anh/chị phải hoãn việc gì?" |

---

### 6. Ba tình huống cần xử lý ngay trong lúc phỏng vấn

| Coach nói | Loại | Người phỏng vấn làm gì |
|---|---|---|
| "Ý tưởng của em nghe hay đấy" / "Chắc là hữu ích lắm" | Compliment | **Deflect.** "Dạ em cảm ơn, mà em chưa có ý tưởng gì đâu ạ. Em quay lại chuyện lần gần nhất được không ạ..." |
| "Nói chung là learner hay hỏi mấy câu cơ bản" | Fluff | **Anchor.** "Lần gần nhất là bạn nào, hỏi câu gì ạ?" |
| "Giá mà hệ thống tự gợi ý câu trả lời cho anh" | Feature request | **Dig.** "Anh/chị hình dung nó thay cho việc gì mà anh/chị đang phải làm bằng tay ạ?" rồi quay về khối 3 và 4 |
| Coach kể sang chuyện khác không liên quan | Lạc đề | Để họ nói hết một mạch, rồi kéo về: "Em quay lại chuyện lúc nãy chút ạ..." |
| **[sửa]** Coach thú nhận một điều ngắn gọn rồi im ("có nhiều trường hợp em hiểu sai ý bạn ấy", "thường em ít hỏi để bạn ấy tự chủ") | Tín hiệu đắt | **Dừng lại và đào.** Đây là chỗ evidence mạnh nhất xuất hiện. Không chuyển câu. Hỏi "Lần gần nhất là chuyện gì ạ?" rồi **im lặng 3–5 giây** để coach tự nói tiếp. |

Nguyên tắc chung: **nói ít hơn và nghe nhiều hơn.** Khi coach dừng lại, đừng vội hỏi câu tiếp theo. Hỏi "Sau đó chuyện gì xảy ra ạ?" và im lặng.

**[sửa] Im lặng có chủ đích.** Sau mỗi câu trả lời ngắn hoặc mỗi lời thú nhận, đếm thầm 3–5 giây trước khi nói. Buổi luyện của cả nhóm cho thấy lỗi lặp lại nhiều nhất là vội chuyển sang câu tiếp theo ngay khi người trả lời vừa hé ra rào cản thật.

---

### 7. Interview Record — ghi facts trước, diễn giải sau

Điền ngay sau khi kết thúc, tách hai cột theo luật 4 của bài lab.

---

## Guide 2 · Nguyễn Việt Hải — Learner tự học ngoài giờ

**Case:** A — AI Tutor · Diagnostic Refresher (VLearn)

**Đối tượng phỏng vấn:** Learner đang tự học trên VLearn

**Nguyên tắc:** Không nhắc tới nút, tới AI Tutor, tới bất kỳ solution nào. Đây là problem interview.

### Tiêu chí tuyển người

- **Đối tượng:** Chúng tôi cần nói chuyện với người đã **tự học ít nhất 1 bài học trực tuyến (trên VLearn hoặc nền tảng tương tự)** và **gặp đoạn/slide không hiểu** ngoài giờ trên lớp trong vòng **7 ngày** gần đây.
- **Recruitment check:** *"Trong 7 ngày qua, bạn có nhớ lần nào bạn đang tự học một bài trực tuyến mà phải dừng lại/khựng lại ở một slide hoặc đoạn nội dung vì chưa hiểu không?"*
  *(Câu này chỉ dùng để xác nhận đúng đối tượng phỏng vấn, không tính là bằng chứng chính. Nếu YES, hỏi ngắn tên bài học/môn học để làm neo bối cảnh).*

### Lời mở đầu

> *"Chào bạn, cảm ơn bạn đã dành thời gian trao đổi. Bọn mình đang làm một nghiên cứu nhỏ để hiểu rõ hơn về thói quen và trải nghiệm tự học trực tuyến hàng ngày của học viên. Bạn cứ chia sẻ thật nhất những gì bạn đã trải qua nhé."*

### Story opener

> *"Kể mình nghe về lần gần nhất bạn đang ngồi tự học một bài trên VLearn (hoặc online) mà gặp một đoạn/slide bạn thấy chưa hiểu hoặc bị khựng lại?"*

### Big 3 Questions

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| **1. Workaround & Diagnostic Barrier** | *"Lúc nhận ra chỗ đó chưa hiểu, bạn đã xử lý thế nào? Bạn đã mở tab nào tra cứu, gõ từ khóa gì, hoặc hỏi những ai?"* |
| **2. Real-time Awareness (Scary Question)** | *"Khoảnh khắc bạn phát hiện ra mình chưa hiểu chỗ đó là lúc bạn đang xem đúng slide đó, hay phải tới lúc làm bài tập/quiz phía sau mới nhận ra?"* |
| **3. Consequence Severity** | *"Sau khi bị khựng lại ở chỗ đó, phiên học buổi tối hôm đó của bạn diễn ra tiếp như thế nào? Việc đó kéo theo hậu quả gì cho tiến độ học hoặc bài tập sau đó của bạn?"* |

### Probe bank — dùng khi cần đào sâu câu chuyện

- *"Lúc đó chuyện gì xảy ra tiếp theo?"*
- *"Bạn đã làm gì cụ thể?"*
- *"Vì sao bạn lại chọn cách làm đó mà không làm cách khác?"*
- *"Phần nào trong lúc tra cứu/hỏi đó làm bạn thấy khó khăn nhất?"*
- *"Bạn đã thử cách nào khác trước đó chưa?"*
- *"Việc bị khựng lại đó kéo theo hậu quả gì cho buổi học hôm đó?"*
- *"Lần gần nhất trước đó bạn gặp tình trạng tương tự là khi nào?"*

### Ba phản xạ khi data bắt đầu lệch (Mom Test Framework)

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| **Lời khen**<br>*(Ví dụ: "Nếu có AI giải thích ngay trên slide thì tốt quá!")* | **Deflect**<br>(Gạt đi) | Cảm ơn ngắn rồi kéo về hành vi quá khứ:<br>*"Cảm ơn bạn! Nhưng ở lần học gần nhất tuần trước, lúc kẹt ở slide đó bạn đã thực sự làm gì để gỡ?"* |
| **Câu chung chung / Lời hứa tương lai**<br>*(Ví dụ: "Thường thì mình hay tra Google...")* | **Anchor**<br>(Neo thời gian) | Neo chặt vào sự kiện quá khứ cụ thể:<br>*"Lần gần nhất chuyện đó xảy ra là khi nào? Lúc đó cụ thể bạn đã gõ từ khóa gì trên Google?"* |
| **Ý tưởng / Feature request**<br>*(Ví dụ: "Nên có nút hỏi đáp riêng với coach...")* | **Dig**<br>(Đào sâu bài toán) | Tìm hiểu động lực và cách xử lý hiện tại:<br>*"Điều đó sẽ giúp bạn làm được gì khác so với hiện tại? Lần gần nhất bạn muốn hỏi coach thì bạn đã làm thế nào?"* |

---

## Guide 3 · Trịnh Hải Đăng — Learner bị kẹt trong giờ học

**Case:** A — AI Tutor · Diagnostic Refresher (VLearn)

**Đối tượng phỏng vấn:** Học viên bị kẹt ngay trong giờ học trực tiếp

**Nguyên tắc:** Không nhắc tới nút, tới AI Tutor, tới bất kỳ solution nào. Đây là problem interview.

### 1. Chốt Big 3

Đặc điểm riêng của "trong giờ" so với tự học ngoài giờ: có áp lực theo kịp tiến độ lớp, có người khác xung quanh (giảng viên, bạn học), và không dễ tùy ý dừng lại để tra cứu lâu. Big 3 dưới đây khai thác đúng những khác biệt này.

| # | Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
|---|---|---|---|
| **1** *(đáng sợ)* | Khi bị kẹt trong giờ, học viên có tự xác định được chính xác mình đang thiếu khái niệm nền nào không, hay chỉ biết mơ hồ "tôi không hiểu"? | Một câu chuyện cụ thể: lúc đó họ có gọi tên được đúng khái niệm họ thiếu, hay chỉ thấy "rối", "không theo kịp" chung chung | Nếu học viên luôn biết rõ mình thiếu gì (chỉ là không có thời gian/cơ hội xử lý ngay) → vấn đề không nằm ở "chẩn đoán", AI Tutor giải sai bài toán |
| **2** *(đáng sợ)* | Việc bị kẹt giữa giờ có hậu quả thật (tụt lại phía sau, làm sai phần tiếp theo, phải học lại sau buổi) hay chỉ là bất tiện nhỏ họ tặc lưỡi cho qua? | Tần suất xảy ra + điều gì xảy ra ngay sau đó trong buổi học đó | Nếu họ nói "cũng kệ, học tiếp là được, cuối buổi xem lại sau" → pain không đủ lớn để đầu tư giải pháp riêng |
| **3** | Hiện tại, khi bị kẹt trong giờ, họ xử lý bằng cách nào — tự đoán, hỏi giảng viên ngay, hỏi bạn ngồi cạnh, hay im lặng bỏ qua? | Hành động cụ thể lần gần nhất, và họ mất bao lâu để xử lý xong | Nếu hỏi giảng viên/bạn học ngay tại chỗ đã đủ nhanh và hiệu quả → AI không tạo thêm giá trị so với workaround xã hội đang có sẵn |

### 2. Conversation Guide

**Tiêu chí tuyển người**

Chúng tôi cần nói chuyện với người đã từng khựng lại vì không hiểu một phần bài học **trong lúc đang học trực tiếp / trong giờ** (không phải lúc tự học ở nhà) trong vòng **7 ngày** gần đây.

**Recruitment check** *(chỉ để tuyển đúng người, không tính là evidence)*

> *"Trong 7 ngày gần đây, có buổi học nào trong giờ mà bạn cảm thấy mình bị khựng lại, không theo kịp phần giảng vì chưa hiểu một khái niệm không?"*

**Lời mở đầu**

> *"Chào bạn, mình đang tìm hiểu cách các bạn học viên xử lý những lúc bị vướng trong một buổi học trực tiếp — không phải để xin ý kiến về một tính năng cụ thể, mà muốn nghe thật về trải nghiệm của bạn. Mình sẽ hỏi về một lần cụ thể gần đây thôi, không cần chuẩn bị gì trước."*

**Story opener**

> *"Kể mình nghe về lần gần nhất, đang trong giờ học, bạn cảm thấy mình chưa hiểu một phần nào đó của bài?"*

**Big 3 Questions** (nối trực tiếp với bảng ở phần 1)

| # | Điều cần học | Câu hỏi sẽ dùng |
|---|---|---|
| 1 | Có tự xác định được lỗ hổng cụ thể không | *"Lúc đó bạn có biết chính xác mình đang không hiểu chỗ nào không, hay chỉ cảm thấy 'rối' nói chung?"* |
| 2 | Hậu quả thật hay bất tiện nhỏ | *"Sau đó, trong phần còn lại của buổi học, chuyện gì xảy ra tiếp?"* |
| 3 | Workaround hiện tại | *"Lúc đó bạn đã làm gì? Bạn có hỏi ai không, hay xử lý bằng cách nào?"* |

---
# Phần 4 · Practice Reflection (Chặng 4)

**Bản chung của cả nhóm.** Ba thành viên luyện phỏng vấn trên ba actor khác nhau, sau đó ngồi lại đối chiếu ba biên bản. Phần dưới đây là kết luận chung rút ra từ cả ba cuộc, không phải ba bản reflection cá nhân ghép lại.

| Người luyện | Actor / người được phỏng vấn | Bối cảnh khai thác |
|---|---|---|
| Nguyễn Hoàng Minh | Lab coach | Người chứng kiến điểm kẹt của nhiều learner |
| Nguyễn Việt Hải | Learner — Nguyễn Đức Đạt | Kẹt khi tự học và làm bài tập ngoài giờ |
| Trịnh Hải Đăng | Learner — anh Đức | Kẹt khi đọc slide trong giờ học |

**Ghi chú:** Đây là buổi luyện kỹ năng. Nhóm không tuyên bố bất kỳ giả thuyết nào đã được validated.

---

## Câu 1 — Câu hỏi nào đã giúp user kể một tình huống cụ thể?

Đối chiếu ba cuộc, nhóm thấy các câu hỏi có tác dụng rơi vào đúng ba loại, và chúng có vai trò khác nhau.

**a. Câu neo bối cảnh — mở cửa, nhưng chưa cho evidence.**
Cả ba cuộc đều mở được mạch chuyện bằng một câu neo vào lần gần nhất:

- *"Lần gần nhất có một learner tìm đến anh/chị vì không hiểu một phần bài học là khi nào?"* → coach xác nhận việc này xảy ra thường xuyên, phần lớn **trong giờ**, và learner **hỏi trực tiếp** thay vì qua kênh trung gian.
- *"Lần gần nhất bạn đang học bài về AI mà bị khựng lại ở một khái niệm khó hiểu ngoài giờ trên lớp là khi nào?"* → Đạt kể ngay tình huống kẹt ở các bài chuyên sâu về xây dựng ứng dụng AI.

Điểm chung: câu neo mở được cửa, nhưng câu trả lời đầu tiên gần như luôn ở mức khái quát.

**b. Câu đòi một chi tiết đếm được — chỗ evidence thật sự xuất hiện.**
Các chi tiết đắt nhất của cả ba cuộc đều đến từ câu hỏi buộc người trả lời đưa ra một thứ có thể đếm hoặc gọi tên:

- *"Có phần nội dung nào bị hỏi nhiều hơn hẳn không?"* → coach chỉ ra hai chi tiết nhóm không dự đoán trước: câu hỏi **dồn vào giữa và cuối buổi**, và **phần setup môi trường bị hỏi nhiều nhất**.
- *"Anh/chị có phải hỏi lại để biết bạn ấy kẹt ở đâu không? Mất bao lâu?"* → **khoảng 30 giây đến 1 phút**, kèm thừa nhận **có nhiều trường hợp hiểu sai ý hỏi của learner**.
- *"Lúc kẹt ở chỗ đó, bạn đã thực sự thử những cách nào để tự gỡ?"* → chuỗi hành vi đầy đủ của Đạt: đọc lại slide → hỏi bạn bè → dùng Claude/ChatGPT ngoài, và lý do không giơ tay hỏi coach là **sợ làm chậm mạch bài giảng của lớp**.
- *"Lúc đó, anh đã làm gì tiếp theo để xử lý phần slide không hiểu?"* → anh Đức kể một mạch: **AI tutor → không được thì dùng web ngoài → chụp slide ném thẳng lên ChatGPT**.

**c. Câu bám theo một câu buột miệng — chỗ mở ra hướng mới.**
Cuộc của Đăng cho thấy giá trị của việc dừng lại đúng lúc. Khi anh Đức buột miệng *"GPT thì nó trả lời đúng hết, anh buộc phải tin thôi"*, người phỏng vấn chớp lấy và hỏi *"Anh có bao giờ bị sai sót khi 'buộc phải tin' như vậy chưa?"* — mở ra cảm giác ức chế vì **không có cách xác thực kiến thức**, một hướng pain mà cả ba giả thuyết A/B/C ở Chặng 1 đều chưa chạm tới.
Cùng loại với nó là câu quy đổi hậu quả trong cuộc của Hải: *"Cách giải quyết đó để lại hậu quả gì?"* → **bạn bè chỉ trả lời đúng khoảng 80%**, và dùng AI ngoài thì **tốn token và tốn công giải thích lại ngữ cảnh slide**.

**Kết luận chung của nhóm:** câu neo sự kiện chỉ có tác dụng mở cửa. Evidence nằm ở hai loại câu tiếp theo — câu đòi một chi tiết đếm được (phần nào, mất bao lâu, mấy lượt, đúng bao nhiêu phần trăm) và câu bám theo một mệnh đề người trả lời vừa buột miệng nói ra. Cuộc nào thiếu hai loại này thì thu về toàn lời kể ở thì thói quen.

---

## Câu 2 — Chỗ nào nhóm cần làm tốt hơn ở lần phỏng vấn thật?

Sáu lỗi dưới đây lặp ở nhiều hơn một cuộc, nên nhóm coi đây là lỗi của cả nhóm chứ không phải của riêng ai.

**a. Không kéo được người trả lời về một sự kiện đơn lẻ.**
Lỗi phổ biến nhất, xuất hiện ở cả ba cuộc. Coach trả lời gần như toàn bộ ở thì thói quen — *"thường sẽ là"*, *"đôi lúc"*, *"có nhiều trường hợp"*; anh Đức cũng nói *"thường anh bị vấn đề là..."*; và cả ba người phỏng vấn đều chấp nhận rồi đi tiếp. Theo Mom Test đây là fluff chứ chưa phải evidence. Phải kéo lại ngay: *"Buổi gần nhất là buổi nào? Bạn nào hỏi, câu đầu tiên là gì?"* / *"Cụ thể tuần trước, ở môn nào anh đã phải ném slide lên ChatGPT?"*

**b. Nghe thấy tín hiệu đắt nhất nhưng không đào tiếp.**
Ba lần nhóm để tuột mất chi tiết quan trọng nhất ngay khi nó vừa xuất hiện:

- Coach nói **có nhiều trường hợp hiểu sai ý hỏi của learner** — bằng chứng trực tiếp nhất cho Pain A, vì nếu người ngồi ngay cạnh và nhìn được màn hình vẫn hiểu sai, thì việc learner không diễn đạt được điểm kẹt là có thật. Người phỏng vấn ghi nhận rồi chuyển câu.
- Coach nói **nhìn vào là biết learner gặp lỗi gì, nhưng thường ít hỏi để learner chủ động hơn** — đây là một lựa chọn sư phạm có chủ đích, không phải khoảng trống công cụ, và nó làm đổi cả bản đồ pain của case.
- Đạt nói không hỏi coach vì **sợ làm chậm mạch bài giảng của lớp** — tín hiệu thẳng vào Hypothesis C, lẽ ra phải hỏi tiếp *"Lần gần nhất bạn muốn hỏi nhưng quyết định im lặng là buổi nào? Sau đó câu hỏi đó được gỡ lúc nào?"*

**c. Nhận câu trả lời định tính mà không quy được thành con số.**
Coach nói việc này *"chiếm rất nhiều thời gian và ảnh hưởng tới công việc khác"*; Đạt nói *"tốn token và thời gian học lại"*. Cả hai đều dừng ở đó. Mệnh đề định tính không dùng làm evidence được. Cần: *"Buổi gần nhất anh/chị nhận khoảng bao nhiêu câu? Hôm đó phải hoãn việc gì lại?"* / *"Bạn mất bao nhiêu phút đọc lại slide, gõ mấy lượt prompt?"*

**d. Câu hỏi dẫn dắt, đưa sẵn đáp án cho người trả lời chọn.**
Cuộc của Đăng mở đầu bằng *"anh tra ChatGPT hay là hỏi lab code, hay là anh mặc kệ?"*. Câu này vẫn ra được hành vi thật, nhưng dữ liệu đã bị nhiễu vì lựa chọn do người hỏi đặt ra trước. Phải đổi thành câu mở hoàn toàn: *"Lúc bị vướng chỗ đó, anh đã làm gì tiếp theo?"*

**e. Nhầm kênh liên lạc với workaround, và vội chuyển câu thay vì im lặng.**
Ở khối workaround, coach trả lời là còn hỗ trợ qua tin nhắn và email — đó là **kênh khác**, không phải **cách làm khác**; coach vẫn đang trả lời thủ công từng người. Cùng nhóm lỗi này là việc vội chuyển câu: khi anh Đức thú nhận *"ngại hỏi lab coach"*, người phỏng vấn đi tiếp thay vì im lặng 3–5 giây hoặc hỏi chêm *"Ngại là sao anh?"* để người trả lời tự nói ra rào cản thật (sợ bị đánh giá? coach bận? hay không biết diễn đạt câu hỏi?).

**f. Không xin cam kết ở cuối cuộc, và suýt pitch solution.**
Bước xin coach giới thiệu learner đã bị bỏ do hết giờ — mất một nguồn phỏng vấn, đồng thời mất một phép thử về mức độ quan trọng của chủ đề với người trả lời. Ở chiều ngược lại, trong cuộc của Đăng đã suýt buột ra câu *"Vậy nếu nền tảng có nút kiểm chứng câu trả lời của AI thì anh có thích không?"* — kìm lại kịp, nhưng cho thấy áp lực muốn pitch solution là có thật và phải chuẩn bị trước để chặn.

---

## Câu 3 — Sau khi luyện, nhóm đã sửa Conversation Guide ở đâu và vì sao?

### a. Ba sửa đổi áp dụng cho cả ba guide

| # | Sửa gì cho cả ba guide | Vì sao |
|---|---|---|
| 1 | **Thêm một câu ép về sự kiện đơn lẻ ngay sau story opener**, và không được đi tiếp khi chưa có một buổi/một ngày/một người cụ thể | Cả ba cuộc đều trôi ở thì thói quen ngay từ lượt đầu. Đây là lỗi chung, nên phải chặn ở cùng một vị trí trong cả ba guide. |
| 2 | **Cắt bỏ mọi câu hỏi có sẵn lựa chọn** ("anh tra ChatGPT hay hỏi lab coach?") và thay bằng câu mở hoàn toàn ("anh đã làm gì tiếp theo?") | Câu multiple-choice làm bẩn dữ liệu vì lựa chọn do người hỏi nghĩ ra trước. Vi phạm luật "ghi fact trước, diễn giải sau". |
| 3 | **Đổi mọi câu hỏi định tính về chi phí thành câu đòi con số** (bao nhiêu phút, bao nhiêu câu, mấy lượt prompt, mất bao nhiêu điểm, chậm mấy ngày) | Nhóm tìm ra pain ở cả ba cuộc nhưng không lượng hóa được cost ở cuộc nào. Không có cost thì không chứng minh được pain đáng giải. |

### b. Sửa riêng theo từng guide

| # | Guide | Sửa ở đâu | Sửa thành gì | Vì sao |
|---|---|---|---|---|
| 1 | Coach | Khối 3, nâng tình huống hiểu sai ý thành câu lõi riêng | *"Có lần nào anh/chị hiểu sai ý hỏi của bạn ấy không? Lần gần nhất là chuyện gì, và anh/chị phát hiện ra lúc nào?"* | Đây là evidence mạnh nhất về Pain A, nhưng ở guide cũ nó chỉ là probe phụ nên bị bỏ khi thiếu thời gian. |
| 2 | Coach | Khối 4, viết lại câu hỏi workaround | Bỏ *"đã thử cách nào khác chưa"*, thay bằng *"anh/chị đã thử cách nào để không phải trả lời lại cùng một câu từ đầu chưa?"* | Câu cũ quá rộng nên coach hiểu thành "kênh nào khác" và trả lời là tin nhắn với email. Câu mới nhắm thẳng vào việc lặp lại, tức là vào chi phí thật. |
| 3 | Coach | Khối 6, thêm nhánh câu hỏi về việc **chủ động không can thiệp** | *"Anh/chị nhìn vào là biết bạn ấy gặp lỗi gì. Lần gần nhất anh/chị thấy nhưng quyết định không nói gì là khi nào? Sau đó bạn ấy tự gỡ được không?"* | Việc coach cố ý im lặng để learner tự chủ nghĩa là khoảng trống ở đây không phải khoảng trống công cụ, mà là một lựa chọn có chủ đích. Guide cũ không có chỗ nào chạm tới khả năng này. |
| 4 | Coach | Khối 5, thêm probe về nhóm câu hỏi bị loại | *"Những câu ngoài lề mà anh/chị không trả lời thường là loại nào? Sau đó bạn learner đó xoay xở thế nào?"* | Coach có bỏ qua các câu ngoài lề. Vậy khối lượng câu hỏi thô không đồng nghĩa với khối lượng pain — cần tách phần đã bị lọc bỏ ra khỏi phần thực sự được hỗ trợ. |
| 5 | Coach | Khối 2, thêm probe bám vào phần setup môi trường | *"Ở phần setup môi trường, learner thường kẹt ở bước nào? Anh/chị xử lý ca gần nhất thế nào?"* | Đây là phần bị hỏi nhiều nhất theo lời coach, nhưng guide cũ không có câu nào đi sâu vì nhóm đã mặc định pain nằm ở việc hiểu khái niệm trong slide. |
| 6 | Coach | Phần đóng, chuyển bước xin giới thiệu learner lên trước khi hết giờ | Đặt mốc: còn 3 phút thì dừng khối đang hỏi và chuyển sang câu xin giới thiệu | Bước này bị bỏ do hết giờ. Nó vừa là nguồn phỏng vấn tiếp theo, vừa là phép thử xem chủ đề có thật sự quan trọng với coach hay không. |
| 7 | Learner ngoài giờ | Tiêu chí tuyển và recruitment check | Bổ sung phạm vi: *"tự học bài học **hoặc làm bài tập** ngoài giờ trên lớp trong 7 ngày qua"* | Data thực tế cho thấy learner ít khi tự mở lại slide nếu không bị bài tập ép. Neo vào bài tập ngoài giờ mới tìm đúng bối cảnh kẹt độc lập, không có coach bên cạnh. |
| 8 | Learner ngoài giờ | Big 3 #1, thêm probe về công cụ AI bên ngoài | *"Khi bạn dùng ChatGPT/Claude hoặc hỏi bạn bè, phần nào tốn công nhất và vì sao vẫn chưa hoàn toàn yên tâm?"* | Learner đã có sẵn thói quen dùng AI ngoài và hỏi bạn, nhưng đau ở chỗ bạn chỉ đúng khoảng 80% và AI ngoài không có ngữ cảnh slide VLearn. |
| 9 | Learner ngoài giờ | Big 3 #2 (scary question), thêm câu phân tách thời điểm | *"Bạn phát hiện chưa hiểu lúc nghe giảng trên lớp, lúc làm bài tập về nhà, hay lúc mở slide xem lại?"* | Xác định điểm kẹt phát sinh lúc nào, thay vì mặc định là ngay tại slide. Đây là giả định ngầm số 1 của directive gốc. |
| 10 | Learner ngoài giờ | Phản xạ Mom Test, thêm nhánh Dig khi user khen AI ngoài | *"Điều gì ở ChatGPT hiện tại làm bạn thấy chưa tiện bằng việc có hỗ trợ ngay tại slide bài học?"* | Chuyển một feature request hoặc lời khen công cụ thành rào cản ngữ cảnh cụ thể: tốn token, mất công viết prompt mô tả lại slide. |
| 11 | Learner trong giờ | Lời mở đầu | Xóa hoàn toàn cụm "AI Tutor" khỏi lời chào; đổi thành *"Bọn mình nghiên cứu về cách các bạn sinh viên tự vượt qua khó khăn khi đọc slide trên lớp"* | Nhắc từ khóa AI ngay đầu cuộc khiến người trả lời bóp méo câu chuyện xoay quanh AI để chiều lòng người hỏi. |
| 12 | Learner trong giờ | Khối workaround, thêm nhánh 5 Whys | Khi người trả lời đưa ra workaround lấp liếm ("ngại nên bỏ qua"), bắt buộc đào tiếp *"Tại sao lại bỏ qua?"* cho tới khi chạm root cause | Phân biệt rào cản tâm lý với rào cản công nghệ. Nếu dừng ở "ngại" thì không biết đang đứng trước Hypothesis A hay C. |
| 13 | Learner trong giờ | Khối consequence, thêm câu lượng hóa cost | *"Việc bỏ qua đoạn kiến thức đó khiến anh mất bao nhiêu điểm trong bài quiz, hoặc làm chậm tiến độ bài tập lớn bao nhiêu ngày?"* | Buổi luyện tìm ra pain nhưng chưa gắn được với chi phí. Hậu quả phải quy về điểm số hoặc thời gian thì mới chứng minh được pain đáng giải. |
| 14 | Learner trong giờ | Thêm nhánh mới về **độ tin cậy của câu trả lời AI** | *"Có lần nào anh tin câu trả lời của ChatGPT rồi sau đó phát hiện nó sai không? Lúc đó anh xử lý thế nào?"* | Phát sinh từ câu buột miệng *"GPT trả lời đúng hết, anh buộc phải tin thôi"*. Guide cũ không có chỗ nào chạm tới việc learner không kiểm chứng được thứ mình vừa đọc. |

---

## Điều buổi luyện làm nhóm phải xem lại ở Chặng 1

Nhóm giữ lại cả những điểm làm giả thuyết yếu đi, thay vì bỏ qua.

**a. Xuất hiện một loại pain nằm ngoài cả ba giả thuyết A / B / C.**
Anh Đức nói *"GPT trả lời đúng hết, anh buộc phải tin thôi"*, và Đạt cho biết bạn bè chỉ đúng khoảng 80%. Vấn đề ở đây không phải **không chẩn đoán được mình thiếu gì** (A), cũng không phải **không đủ động lực dừng lại** (B) hay **ngại hỏi người thật** (C), mà là **không có cách xác thực câu trả lời vừa nhận được**. Nhóm cần bổ sung nhánh giả thuyết này trước khi đi phỏng vấn thật.

**b. Tín hiệu cho Hypothesis C mạnh hơn nhóm dự đoán, và nó đến từ cả hai phía.**
Phía learner: Đạt không giơ tay vì sợ làm chậm mạch bài giảng; anh Đức ngại hỏi lab coach. Phía coach: nhìn là biết learner đang lỗi gì nhưng chủ động không hỏi để learner tự chủ. Nghĩa là kênh hỏi người thật đang bị chặn từ cả hai đầu — trong khi Chặng 1 nhóm đã xếp C xuống hàng thứ yếu và chọn A để điều tra trước.

**c. Learner đã có sẵn workaround bằng AI, nên capability trung tính phải hẹp lại.**
Cả hai learner đều đang dùng AI tutor, ChatGPT hoặc Claude, thậm chí chụp slide ném thẳng lên chatbot. Vậy khoảng trống không phải là "chưa có AI giải thích", mà là "AI hiện có không sẵn ngữ cảnh slide, tốn công mô tả lại, và không kiểm chứng được". Capability trung tính viết ở Chặng 1 cần được siết lại theo hướng đó.

**d. Loại pain có thể không khớp với directive gốc.**
Phần bị hỏi nhiều nhất theo lời coach là **setup môi trường** — lỗi kỹ thuật trong lúc thao tác, không phải chỗ không hiểu một khái niệm trong slide. Một giải pháp đọc slide rồi giải thích lại nội dung slide sẽ không chạm tới nhóm câu hỏi này.

**e. Chi phí chẩn đoán có thể nhỏ hơn nhóm giả định, ít nhất là khi có coach.**
Coach chỉ mất **khoảng 30 giây đến 1 phút** để xác định learner cần gì. Con số này làm yếu phần "chẩn đoán tốn kém" của Pain A trong bối cảnh trong giờ. Pain A nếu còn đứng vững thì nhiều khả năng chỉ đứng vững ở bối cảnh learner tự học một mình.

**f. Bối cảnh gốc của Problem Hypothesis đang bị lung lay.**
Đạt cho biết *"việc xem lại slide ngoài buổi học còn chưa nhiều, chủ yếu học trên lớp"*. Problem Hypothesis ở Chặng 1 neo vào cảnh learner tự mở lại slide ngoài giờ; nếu hành vi đó hiếm, thì situation cần được viết lại quanh thời điểm **làm bài tập** chứ không phải thời điểm **xem lại slide**.

---

# Phần 5 · AI Support Log

**Nguyên tắc nhóm đặt ra:** AI được dùng cho phần **hình thức** — cấu trúc tài liệu, gộp bản, định dạng bảng, soát mâu thuẫn. Phần **nội dung** — chọn actor, viết giả thuyết, đặt câu hỏi, đi phỏng vấn, đọc evidence và quyết định sửa gì — do ba thành viên tự làm. Không có câu trả lời nào của người được phỏng vấn được sinh ra hoặc suy đoán bởi AI.

| # | Việc đã nhờ AI | AI đã giúp được gì | Điểm sai / hời hợt của AI | Nhóm tự sửa thế nào |
|---|---|---|---|---|
| 1 | Dựng lại README theo 5 phần bắt buộc của đề bài | Tách file Chặng 1 cũ thành Phần 1–5, thêm mục lục, thống nhất cấp heading | AI tự bịa đề bài cho ba câu của Chặng 4 dưới dạng placeholder, trong khi đề thật do lớp giao | Nhóm dán đúng đề và nội dung thật của Chặng 4 vào, bỏ toàn bộ phần AI tự nghĩ ra |
| 2 | Ghép ba Conversation Guide của ba thành viên vào cùng một phần | Chuyển bảng dạng tab sang bảng markdown, đánh số Guide 1–3, giữ nguyên câu chữ gốc | Lần đầu AI ghi actor của cả Hải và Đăng đều là "Learner", làm mất khác biệt quan trọng giữa **kẹt lúc tự học ngoài giờ** và **kẹt ngay trong giờ** | Nhóm yêu cầu tách rõ hai bối cảnh, vì đây chính là điểm phân biệt Pain A với Pain C trong dữ liệu thu được |
| 3 | Bổ sung bối cảnh "trong giờ" bên cạnh "ngoài giờ" ở Chặng 1 | Sửa đúng ba chỗ nói về learner, giữ nguyên chỗ nói về giờ làm thêm của coach | AI chỉ sửa những chỗ có đúng chữ "ngoài giờ", bỏ sót đoạn mô tả tình huống vẫn ghi "thường vào buổi tối sau giờ làm" — vẫn mâu thuẫn với bối cảnh mới | Nhóm tự đọc lại toàn bộ Chặng 1 và chỉnh nốt đoạn còn sót; rút ra là AI sửa theo từ khóa chứ không hiểu ý |
| 4 | Gộp ba bản Practice Reflection cá nhân thành một bản chung của nhóm | Nhóm sáu lỗi lặp ở nhiều hơn một cuộc thành lỗi chung, tách ba sửa đổi áp dụng cho cả ba guide ra khỏi phần sửa riêng | AI có xu hướng viết gọn cho mượt và làm nhạt các con số nguyên văn — "đúng khoảng 80%", "30 giây đến 1 phút", "buộc phải tin thôi" — vốn là evidence đắt nhất | Nhóm yêu cầu giữ nguyên văn mọi con số và câu trích, vì diễn giải lại là vi phạm luật "ghi fact trước, diễn giải sau" |
| 5 | Soát mâu thuẫn giữa Chặng 1 và dữ liệu thu được ở Chặng 3 | Chỉ ra chỗ Problem Hypothesis neo vào "xem lại slide ngoài giờ" trong khi người được phỏng vấn nói hành vi đó ít xảy ra | AI dừng ở mức nêu mâu thuẫn, không phân biệt được đâu là evidence trực tiếp, đâu là lời kể second-hand qua coach | Nhóm tự gắn nhãn `trực tiếp` / `nghe lại` cho từng dữ kiện trước khi đưa vào phần "Điều phải xem lại ở Chặng 1" |
| 6 | Nội dung phỏng vấn, chọn actor, viết Big 3, đọc evidence, quyết định sửa guide | **Không dùng AI.** Toàn bộ do ba thành viên tự làm và tự chịu trách nhiệm | — | — |

### Nhận xét chung về việc dùng AI trong bài này

AI hữu ích ở khâu gộp và trình bày: khi ba người viết ba bản rời nhau, AI rút ngắn được rất nhiều thời gian tìm chỗ trùng và chỗ mâu thuẫn về hình thức. Nhưng AI không thay được khâu quyết định — nó không phân biệt được câu nào là fact và câu nào là diễn giải, không biết chi tiết nào là đắt, và có xu hướng viết trơn tru khiến các con số cụ thể bị làm mờ. Nhóm giữ quyền quyết định ở ba chỗ: chọn giả thuyết để điều tra trước, chọn câu hỏi đưa vào guide, và chọn giữ lại những evidence làm giả thuyết của chính mình yếu đi.
