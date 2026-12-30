<p align="center"><img src="images/banner-vi.png" alt="ACE-Step 1.5 cho DGX Spark"></p>

# Showcase: ACE-Step 1.5 cho DGX Spark

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Tạo nhạc bằng ACE-Step 1.5 trong container arm64 cho NVIDIA DGX Spark.

Tải về: [PowerPoint](acestep-spark-ai-hub-vi.pptx) · [PDF](acestep-spark-ai-hub-vi.pdf)

## Lớp đóng gói này lo việc gì

| Trước đây | Với dự án này |
| --- | --- |
| Phần lớn ảnh mô hình âm thanh được build cho x86 | Ảnh này là linux/arm64, dành cho chip GB10 |
| Tự cài CUDA, Python và PyTorch rất mất thời gian | Tất cả đã có trong ảnh, với các phiên bản chạy được cùng nhau |
| Tạo container mới lại phải tải mô hình từ đầu | Hai volume giữ checkpoint và cache Hugging Face |

## Trong ảnh có gì

<img src="images/features-vi.png" alt="ACE-Step 1.5; CUDA 13 trên arm64; Đã sửa phần lưu âm thanh; Giữ lại mô hình">

## Từ docker run đến bản nhạc đầu tiên

<img src="images/flow-vi.png" alt="Container khởi động → Tải mô hình → Nạp dịch vụ → Bạn tạo nhạc">

## Các tệp trong kho

| Thành phần | Nhiệm vụ |
| --- | --- |
| Dockerfile | Nền CUDA 13, Python 3.12, PyTorch, mã nguồn ACE-Step và thư viện |
| launch.py | Vá torchaudio.save lúc khởi động rồi chạy ứng dụng gốc |
| .github/workflows/publish.yml | Build ảnh arm64 và đẩy lên GHCR |

## Chạy trên DGX Spark

1. Kiểm tra máy chạy được docker run --gpus all
2. Chạy container với hai volume như lệnh trong tài liệu
3. Đợi tải mô hình lần đầu rồi mở cổng 7860

```bash
docker run --gpus all -p 7860:7860 \
  -v acestep-checkpoints:/app/checkpoints \
  -v acestep-hf-cache:/root/.cache/huggingface \
  ghcr.io/hitechcloudvn/acestep-spark-ai-hub:latest

# then open http://localhost:7860
```

## Lưu ý trước khi dùng

- **Chưa ghim phiên bản gốc.** Bản build lấy nhánh main của ACE-Step 1.5 nên hai lần build có thể khác nhau
- **Tệp tạo ra nằm trong container.** Thư mục kết quả không thuộc hai volume, hãy tải về những gì cần giữ
- **Trang không có đăng nhập.** Chỉ mở cổng 7860 trong mạng tin cậy hoặc sau proxy có xác thực

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](acestep-spark-ai-hub-vi.pdf)
