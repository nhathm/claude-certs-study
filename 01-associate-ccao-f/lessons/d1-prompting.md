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
