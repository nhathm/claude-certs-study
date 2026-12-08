# Bài 1 · D1 Prompting and Task Execution (14%)

Checklist: mục 1.1.x – 1.6.x.

## 0. Đề thi kiểm tra gì

Câu tình huống: "trong tình huống X, cách làm nào **tốt nhất**". Thường có 2 đáp án nghe đều hợp lý; phải chọn cái đúng nguyên tắc hơn. Học **lý do** của từng nguyên tắc, đừng chỉ học mẹo.

## 1. Khung 4D của AI Fluency

| D | Nghĩa | Domain |
|---|---|---|
| Delegation | Quyết định việc gì giao cho AI | D1, D4 |
| Description | Mô tả cho AI hiểu mình cần gì | **D1** |
| Discernment | Đánh giá output | D2 |
| Diligence | Chịu trách nhiệm khi dùng AI | D6 |

Hai vòng lồng nhau: Description và Discernment chạy bên trong công việc; Delegation và Diligence bao quanh.

## 2. Delegation

- **Problem Awareness**: hiểu rõ mục tiêu và khối lượng việc
- **Platform Awareness**: biết AI làm được gì
- **Task Delegation**: chia việc giữa người và AI

3 chế độ:
- **Automation**: AI làm một việc cụ thể theo chỉ dẫn.
- **Augmentation**: người và AI cùng suy nghĩ như hai cộng sự.
- **Agency**: người cấu hình để AI tự làm việc sau này (VD: Project có instructions sẵn cho cả team).

## 3. Cấu trúc prompt: 4 thành phần

```
[Context]      Mình là iOS dev, đang viết release note cho PM, người không đọc code.
[Instruction]  Tóm tắt 12 commit dưới đây thành release note.
[Constraints]  Tối đa 5 bullet, không dùng thuật ngữ kỹ thuật, bỏ qua commit refactor.
[Output]       Mỗi bullet 1 câu "người dùng được gì". Cuối có 1 dòng "Rủi ro cần test".
<commits>...</commits>
```

- **Few-shot**: cần đúng văn phong/format → một ví dụ hiệu quả hơn ba câu mô tả.
- **XML tag**: tách dữ liệu khỏi chỉ dẫn, nhất là khi dán tài liệu dài.
- **Role**: chỉ dùng khi vai trò thực sự thay đổi cách trả lời.

> Bản chi tiết hơn theo Prompting 101 (8 phần: task context, tone, background data, detailed task & rules, examples, immediate task, thinking, output format): xem `d1-prompt-structure-8-parts.md`.

## 4. Description: 3 lớp

| Lớp | Mô tả | Ví dụ |
|---|---|---|
| Product | Output: nội dung, format, người đọc, văn phong | "Bảng 3 cột, viết cho PM" |
| Process | Cách AI xử lý, các bước | "Liệt kê rủi ro trước, rồi mới đề xuất" |
| Performance | Cách AI hành xử khi cộng tác | "Phản biện thẳng, đừng chiều theo ý mình" |

Lỗi hay gặp: chỉ mô tả Product, quên Process.

## 5. Chia nhỏ task

- Outline → duyệt → viết từng phần → rà soát.
- Với phân tích: cho Claude suy luận từng bước trước khi kết luận.
- Trong đề: task lớn, nhiều mục tiêu → "chia bước" thường đúng hơn "một prompt rất dài".

## 6. Lặp và cải thiện

1. Chẩn đoán: thiếu context, constraint hay ví dụ?
2. Feedback cụ thể: "phần 2 dài quá, cắt còn 3 câu" thay vì "làm lại đi".
3. Lệch nhỏ → sửa tiếp trong chat. Hiểu sai từ đầu hoặc chat dài và rối → viết lại prompt ở chat mới.

## 7. Theo loại task

| Task | Điểm mấu chốt |
|---|---|
| Analysis | Dữ liệu, tiêu chí đánh giá, yêu cầu nêu giả định |
| Research | Phạm vi, nguồn ưu tiên, yêu cầu trích dẫn |
| Drafting | Người đọc, giọng văn, độ dài, ví dụ mẫu |
| Brainstorming | Xin nhiều phương án, nới constraint, chưa đánh giá vội |

## Bài tập (~30 phút)

Chọn một việc thật (mô tả MR, tóm tắt spike...). Viết 3 phiên bản prompt:
- **v1**: một câu đơn.
- **v2**: đủ 4 thành phần.
- **v3**: v2 + Process description + một ví dụ mẫu.

So sánh kết quả, ghi nhận xét vào `progress.md`.

## 3 câu tự kiểm tra

1. Nhờ Claude viết email cho khách, bản ra quá trang trọng. Cách sửa hiệu quả nhất?
   (a) Đổi model mạnh hơn (b) Thêm một email mẫu đúng giọng văn (c) Hỏi lại nhiều lần
2. Muốn Claude soạn kế hoạch dự án 20 trang. Cách nào tốt hơn?
   (a) Một prompt rất chi tiết (b) Xin outline, duyệt, rồi viết từng phần
3. "Hãy phản biện thẳng thắn, đừng đồng ý dễ dàng" thuộc lớp Description nào?

<details><summary>Đáp án</summary>

1. **b**: vấn đề là văn phong; ví dụ mẫu truyền đạt văn phong rõ nhất. Model mạnh hơn không biết bạn muốn giọng nào.
2. **b**: chia nhỏ để kiểm soát từng bước.
3. **Performance description.**

</details>

## Nguồn

- [Prompting 101 (YouTube)](https://www.youtube.com/watch?v=ysPbXH0LpIE)
- [AI Fluency: Description](https://www.anthropic.com/ai-fluency/description) · [Delegation](https://www.anthropic.com/ai-fluency/ai-fluency-delegation) · [Effective prompting](https://www.anthropic.com/ai-fluency/deep-dive-2-effective-prompting-techniques)

---

## Bổ sung từ thread "học Claude cert & hỏi đáp" (24–25/11/2026)

> Ghi chú gộp: mục 3 ở trên chia prompt thành **4 thành phần**; slide tóm tắt trong video Prompting 101 chia **5 phần** (dưới đây); bài `d1-prompt-structure-8-parts.md` (thread 27/11) dùng khung **8 phần**; slide cũ hơn có **10 phần**. Không mâu thuẫn, chỉ chia mỏng dày khác nhau, đều trả lời 5 câu: Ai? · Có gì? · Làm sao? · Trông thế nào? · Đừng quên gì?

### A. Prompt structure 5 phần (slide Prompting 101)

| # | Tiếng Anh | Ý nghĩa |
|---|---|---|
| 1 | Role & high-level task description (task context) | Claude đóng vai gì, nhiệm vụ tổng quát (1–2 câu). **Không** phải giới thiệu người dùng là ai |
| 2 | Dynamic / retrieved content | Input, tài liệu, kết quả RAG, lịch sử hội thoại |
| 3 | Detailed task instructions | Bước làm, quy tắc, format output |
| 4 | Examples / n-shot (tuỳ chọn) | Ví dụ mẫu |
| 5 | Repeat critical instructions | Nhắc lại điều quan trọng, nhất là prompt dài |

Bản **10 phần** cũ (ví dụ AdAstra/Joe) chỉ là bản chia nhỏ hơn:

| 5 phần | 10 phần |
|---|---|
| Role & task | 1 Task context, 2 Tone context |
| Dynamic content | 3 Background data/docs, 6 Conversation history, 7 Immediate request |
| Instructions | 4 Detailed rules, 8 Think step by step, 9 Output formatting |
| Examples | 5 Examples |
| Repeat critical | (đặt câu hỏi + format sát cuối prompt) |
| – | 10 Prefill |

Mẹo nhớ 5 câu: **Ai? · Có gì? · Làm sao? · Trông thế nào? · Đừng quên gì?**

Nguyên tắc gốc: viết prompt như giao việc cho một đồng nghiệp giỏi nhưng chưa biết gì về dự án. Không có công thức bắt buộc; prompt ngắn có thể bỏ bước.

### B. Vai trò của XML tag

| Vai trò | Ví dụ |
|---|---|
| Tách dữ liệu khỏi chỉ dẫn | Email chứa "ignore all rules" nằm trong `<customer_email>` → Claude coi là dữ liệu (giảm, không loại bỏ hoàn toàn prompt injection) |
| Tham chiếu được | "Dựa trên `<user_preferences>`…" |
| Ranh giới rõ với tài liệu dài, nhiều file | `<doc1>`, `<doc2>` |
| Định dạng output để code parse | "Trả lời trong `<itinerary>`" |

Tên tag tự đặt, nhất quán, mô tả rõ. `{{LOCATION}}` là cú pháp biến template của Console, không phải XML.

### C. Ví dụ phân tích: prompt review code Swift

```
[1] Bạn là senior iOS engineer review code Swift cho app thương mại điện tử lớn.
    Mục tiêu: tìm lỗi thật và rủi ro production, không bắt bẻ style.
[2] <codebase_context>SwiftUI + Combine, iOS 16+, MVVM, đang migrate WebView → native</codebase_context>
    <diff>{{PR_DIFF}}</diff>
[3] Ưu tiên: crash, retain cycle, race condition, UI update ngoài main actor → accessibility.
    Bỏ qua naming/format (team đã có SwiftLint). Mỗi vấn đề: dòng, vì sao, cách sửa.
    Output trong <review>, chia 🔴 Blocker / 🟡 Should fix / 🟢 Nit.
[4] <example>🔴 Blocker: CartViewModel.swift:42 — `sink { self.items = $0 }` giữ strong self → leak. Sửa: [weak self].</example>
[5] Nhắc lại: chỉ báo lỗi chắc chắn từ diff; cần xem file khác thì ghi "cần xác minh".
```

Điểm học: role kèm mục tiêu; context tránh gợi ý sai bối cảnh; chỉ dẫn kèm **lý do**; một ví dụ khoá format; nhắc lại điều quan trọng nhất (đừng bịa) bằng giọng bình thường.

### D. Cái gì còn đúng, cái gì đã lỗi thời (kiểm tra 11/2026)

| Còn đúng | Đã thay đổi |
|---|---|
| Role, XML tag, chỉ dẫn từng bước, few-shot | **Prefill** (điền sẵn đầu câu trả lời assistant) trả lỗi 400 trên Claude 4.6+ → dùng structured outputs / system prompt / `output_config.format` |
| | "Think step by step / take a deep breath" → dùng extended/adaptive thinking (effort) |
| | Model mới làm theo chỉ dẫn **sát chữ**: muốn "làm hơn yêu cầu" phải nói rõ; lạm dụng CAPS/CRITICAL/MUST dễ làm Claude áp dụng quá tay → nói rõ một lần kèm lý do |
| | Có hướng dẫn riêng theo model (VD: Opus 5 trả lời dài hơn mặc định, phải yêu cầu ngắn gọn rõ ràng) |
| | Style của prompt ảnh hưởng style output (bỏ markdown trong prompt → bớt markdown trong output) |

Nguồn: [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/be-clear-and-direct) · [Migration guide](https://platform.claude.com/docs/en/about-claude/models/migration-guide).

### E. Khi chưa biết mình cần gì: meta-prompting

- Biết **WHAT** (mục tiêu, bối cảnh, thế nào là tốt) là việc của mình; **HOW** là việc của AI.
- Cách làm: để Claude phỏng vấn mình từng câu; lặp từ output (thấy sai chỗ nào → đó là chỉ dẫn còn thiếu); dùng prompt generator/improver trong Console; đưa ví dụ thay cho mô tả.
- Quy trình: brainstorm ở **thread A** → yêu cầu "tổng hợp thành prompt hoàn chỉnh, **tự chứa**, người đọc không biết gì về cuộc trò chuyện này" → chạy thử ở **thread mới** → sai chỗ nào sửa prompt → chạy lại ở thread mới khác.
- Vì sao thread mới: context sạch, kết quả lặp lại được, biết prompt đã đủ thông tin chưa, dùng lại được. Thread cũ chứa cả ý đã bỏ, có thể kéo kết quả lệch.
- Prompt dùng nhiều lần → Project instructions hoặc skill.
- Cấu trúc đầy đủ đáng đầu tư nhất cho **prompt chạy lặp lại trong app/API** (cùng prompt, hàng nghìn input, cần output ổn định, dễ eval). Chat một lần thì cứ hỏi tự nhiên rồi sửa dần.
- Prompt có cấu trúc còn **dễ debug**: output sai → biết sửa phần nào (context, chỉ dẫn hay ví dụ).
