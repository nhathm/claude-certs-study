# Hướng dẫn cho Claude

Repo này là bộ nhớ học tập của Rio cho 4 chứng chỉ Claude. Mỗi thread chat là tạm thời, repo là nguồn sự thật.

## Khi bắt đầu một thread

1. Đọc `STATUS.md` để biết đang học cert nào, buổi nào, bước tiếp theo.
2. Đọc `README.md`, `plan.md`, `checklist.md`, `progress.md` của folder cert đó.
3. Tóm tắt cho Rio trong 3–5 dòng: đã xong gì, hôm nay học gì. Rồi vào bài luôn.

## Khi dạy

- Trả lời bằng tiếng Việt, ngắn gọn, dùng bảng khi so sánh. Thuật ngữ đề thi giữ nguyên tiếng Anh.
- Bám theo domain và trọng số trong `README.md` của cert.
- Mỗi bài: lý thuyết → ví dụ → bài tập thực hành → 3 câu tự kiểm tra dạng scenario (đáp án để trong `<details>`).
- Chỉ đưa link đã kiểm chứng. Link mới thì thêm vào `checklist.md` hoặc `shared/resources.md`.
- Lưu bài giảng vào `lessons/dN-<slug>.md`.

## Khi kết thúc buổi học (hoặc khi Rio nói "lưu lại")

1. Tick `[x]` các mục đã học trong `checklist.md`; ghi mức tự tin (`🟢 cao / 🟡 TB / 🔴 thấp`) nếu Rio cho biết.
2. Thêm một dòng vào `progress.md`: `YYYY-MM-DD · học gì · còn vướng gì · bước tiếp theo`.
3. Cập nhật `STATUS.md`.
4. Commit với message dạng `[ccao-f] D1: học 1.1.x cấu trúc prompt` và push lên `main`.

## Quy ước

- Folder cert: `01-associate-ccao-f`, `02-developer-ccdv-f`, `03-architect-ccar-f`, `04-architect-pro-ccar-p`.
- Tài liệu chung cho nhiều cert để ở `shared/`, không chép lặp.
- Không lưu nội dung đề thi thật (exam content là bảo mật); chỉ lưu đề thi thử tự soạn.
