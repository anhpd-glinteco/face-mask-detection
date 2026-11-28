# Tích hợp bản demo local 29/11/2026

Nhánh `fix/integrate-local-demo` tích hợp `docs/submission-local-final`
(`2335b3c`) và `fix/detection-presentation` (`84758d8`). Commit mã chạy
`4c57348ce8f289da1a471efa3e5d840ba982b225` chứa frontend, bản cập nhật
dependency, API và phần huấn luyện fine-tune. Mã frontend và checkpoint
giữ cùng hành vi như lượt rehearsal #55. Xem [hướng dẫn chương trình](../report/program-link.md).

Kiểm tra trên worktree mới ở Windows với Node 22.23.5 và Python 3.12.14.
Kết quả Python sau khi cài xong dependencies: 39 ML, 25 API và 3 benchmark unit
tests PASS. Native HTTP smoke trả health/ready/detect lần lượt 200/503/503 khi
thiếu weights và 200/200/200 khi nạp checkpoint đúng SHA-256.
Hồ sơ lần chạy và các lần thử lại ở
`D:/Codex/outputs/face-mask-detection/integrate-local-demo-2026-11-29`.

Lượt rehearsal #55 từng chạy cả ba luồng với checkpoint thật, gồm webcam vật lý.
Để chốt #24/#43, đối chiếu chứng cứ của bản tích hợp và bổ sung ma trận 12 điều
kiện đeo khẩu trang, ánh sáng, khoảng cách. Cần thiết bị USB để kiểm tra rút
camera và người vận hành xác nhận đèn tắt. Kiểm tra riêng nút Bắt đầu trong
trình duyệt nhúng. #45 cần kiểm tra runtime Compose với Linux engine.

Bản bàn giao ZIP v2 ngày 08/11 được giữ làm hồ sơ gốc. Nhóm cần review báo
cáo/slide với hướng dẫn mới, xác nhận trạng thái nộp và yêu cầu BM124.
Video demo hoàn chỉnh cùng kiểm tra phát lại còn thuộc #27. Quyền dữ liệu,
tách tập theo cảnh và chất lượng mô hình là các phụ thuộc #2/#3/#44.
Deployment gate CLOSED. Giữ issue mở khi chưa đủ bằng chứng.
