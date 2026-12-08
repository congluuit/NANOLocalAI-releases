# NANOLocalAI

Ứng dụng chạy AI ngay trên máy tính của bạn: chat với model local, tạo ảnh, quản lý model và một API local tương thích OpenAI và Anthropic. Không cần Python, không cần tài khoản.

Repo này chỉ chứa bộ cài và ghi chú phát hành. Mã nguồn để ở repo riêng.

![Màn hình chat](screenshots/chat.png)

## Tải về

Vào trang [Releases](https://github.com/congluuit/NANOLocalAI-releases/releases/latest) và chọn file theo máy:

| Hệ điều hành | File |
| --- | --- |
| Windows 10/11 64-bit | `NANOLocalAI_x.y.z_x64-setup.exe` (hoặc `.msi`) |
| macOS Apple Silicon | `.dmg` (có từ các bản phát hành sau) |

App lấy bản mới từ trang Releases này. Vào Cài đặt, bấm "Kiểm tra bản cập nhật mới": nếu có bản mới, app tải về, kiểm chữ ký rồi khởi động lại.

Windows SmartScreen có thể báo "ứng dụng không rõ nhà phát hành" vì bộ cài chưa có chứng chỉ ký mã. Bấm More info rồi Run anyway để cài.

## Lần đầu mở app

Ba bước có hướng dẫn:

1. Cài công cụ: `llama.cpp` để chạy model chat và API local, `stable-diffusion.cpp` để tạo ảnh, và bộ GBNF Booster giúp model nhỏ (3B đến 8B) trả đúng JSON. Mỗi công cụ ghi rõ dùng để làm gì.
2. Quét máy: GPU, VRAM dùng được, RAM, CPU, backend tăng tốc, dung lượng ổ trống, kèm nhận xét máy hợp model cỡ nào.
3. Chọn model: app gợi ý model chat lớn nhất còn chạy mượt và model tạo ảnh nhẹ nhất đủ dùng. Dán link Hugging Face bất kỳ (repo, file `.gguf`, hoặc `repo:Q4_K_M`) để app đọc kích thước, quant và chấm độ vừa với máy trước khi tải.

## Chạy model lớn trên card yếu

Khi model không vừa VRAM, app đọc cấu trúc tensor trong file GGUF rồi chia tải qua ba tầng: VRAM, RAM và SSD. Với model MoE, phần dense và KV cache nằm trên GPU, còn các expert nằm trong RAM. Trước khi nạp, app báo cách chia và tốc độ ước tính.

Số đo trên laptop RTX 4050 6 GB VRAM, RAM 32 GB:

| Model | Cách chia | VRAM | Tốc độ |
| --- | --- | --- | --- |
| Qwen2.5-3B Q4_K_M | Toàn bộ trên GPU | 2.3 GB | khoảng 83 tok/s |
| Qwen3-30B-A3B Q4_K_M | GPU + RAM (expert trong RAM) | 4.8 GB | khoảng 28 tok/s |

Cùng model 30B đó, nạp kiểu cũ (đẩy hết lớp lên GPU) chỉ được khoảng 8 tok/s.

## Tính năng

![Kho model gợi ý theo cấu hình máy](screenshots/models.png)

- Agent chat theo phiên. Câu hỏi thường được trả lời thẳng. Yêu cầu làm app, web hay game chuyển sang chế độ kỹ thuật: lập plan, chờ bạn duyệt, đọc source, sửa code, build kiểm tra.
- Mỗi phiên có bộ nhớ riêng. Thanh context chia 5 nhóm và tự nén khi đầy 78% và 90%.
- Nhiều model trong một giao diện: model local (llama.cpp), Codex CLI, Claude Code, Gemini CLI, Grok. Khi model đang dùng bị giới hạn lượt hoặc hết quota, model kế tiếp nhận lại mục tiêu, plan và bộ nhớ để làm tiếp.
- HUD theo dõi CPU, RAM, VRAM, nhiệt GPU, có nút Dừng khẩn và Xả VRAM. Ctrl+K mở bảng lệnh nhanh.
- Chấm model Nhanh, Vừa, Chậm hay Dễ tràn bộ nhớ trước khi tải, và chặn model vượt sức máy (vẫn tải được sau một bước xác nhận).
- Image Studio: tải trọn gói một lần bấm, dịch và nâng cấp prompt từ tiếng Việt sang tiếng Anh, xem tiến trình từng bước, so sánh A/B cùng seed. App tự dọn model chat khỏi VRAM khi tạo ảnh.
- API local tương thích OpenAI (`/v1/chat/completions`, `/v1/images/generations`, `/v1/embeddings`) và Anthropic (`/v1/messages`), dùng được với các công cụ đang gọi hai API này.
- Quản lý dung lượng, cảnh báo rủi ro ba mức trước khi xoá file.
- Giao diện tiếng Việt (mặc định) và tiếng Anh, chế độ sáng, tối hoặc theo hệ thống.

![Image Studio](screenshots/image-studio.png)

![Cài đặt và lưu trữ](screenshots/settings.png)

![Giao diện tối](screenshots/models-dark.png)

## Yêu cầu máy

- Windows 10/11 64-bit. GPU NVIDIA (CUDA) hoặc GPU hỗ trợ Vulkan giúp chạy nhanh hơn, không có GPU vẫn chạy được bằng CPU.
- macOS trên chip Apple Silicon (Metal).
- RAM từ 8 GB. Model và công cụ được tải về thư mục bạn chọn, nên cần vài GB ổ trống cho mỗi model.

## Báo lỗi

Mở issue ở repo này, ghi phiên bản app (xem trong Cài đặt), cấu hình máy và các bước gây lỗi.
