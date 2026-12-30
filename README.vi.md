<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="ACE-Step 1.5 cho DGX Spark: Tạo nhạc bằng ACE-Step 1.5 trong container arm64 cho NVIDIA DGX Spark"></p>

# ACE-Step 1.5 cho DGX Spark

[English](README.md) · **Tiếng Việt**

Lớp đóng gói container gọn để chạy [ACE-Step 1.5](https://github.com/ACE-Step/ACE-Step-1.5) trên NVIDIA DGX Spark. Ảnh được build cho `linux/arm64` với CUDA 13 và PyTorch nên không phải biên dịch gì trên máy. Bạn cần Docker có NVIDIA container runtime và đủ ổ đĩa cho checkpoint của mô hình.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/acestep-spark-ai-hub-vi.pptx), [PDF](docs/presentation/acestep-spark-ai-hub-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Trong ảnh có gì: ACE-Step 1.5; CUDA 13 trên arm64; Đã sửa phần lưu âm thanh; Giữ lại mô hình"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Container khởi động → Tải mô hình → Nạp dịch vụ → Bạn tạo nhạc"></p>

## Chạy nhanh

```bash
docker run --gpus all -p 7860:7860 \
  -v acestep-checkpoints:/app/checkpoints \
  -v acestep-hf-cache:/root/.cache/huggingface \
  ghcr.io/hitechcloudvn/acestep-spark-ai-hub:latest
```

Mở <http://localhost:7860>. Mô hình được tải ở lần chạy đầu và lưu trong hai volume, nên lần khởi động đầu tiên sẽ lâu.

## Ảnh container

| Mục | Giá trị |
|---|---|
| Ảnh nền | `nvcr.io/nvidia/cuda:13.0.1-devel-ubuntu24.04` |
| Nền tảng | `linux/arm64` (DGX Spark, GB10) |
| Python / PyTorch | 3.12 / 2.10.0 (cu130) |
| Giao diện | Gradio ở cổng 7860 |
| Tag | `latest`, `sha-<commit>`, và tag Git khi build theo tag |

Ảnh cố ý cài `nvidia-cublas` từ 13.1 trở lên, vì bản 13.0.2 có sẵn trong ảnh nền bị lỗi crash trên GB10.

## Thiết lập

Ảnh đặt sẵn các biến môi trường sau. Đổi bằng `docker run -e TÊN=giá_trị`.

| Biến | Mặc định | Ý nghĩa |
|---|---|---|
| `PORT` | `7860` | Cổng của trang Gradio |
| `ACESTEP_CONFIG_PATH` | `acestep-v15-turbo` | Mô hình tạo nhạc được nạp |
| `ACESTEP_LM_MODEL_PATH` | `acestep-5Hz-lm-4B` | Mô hình ngôn ngữ được nạp |
| `ACESTEP_LLM_BACKEND` | `pt` | Backend của mô hình ngôn ngữ |
| `ACESTEP_INIT_SERVICE` | `true` | Nạp mô hình ngay khi khởi động |

## Volume

| Volume | Đường dẫn trong container | Nội dung |
|---|---|---|
| `acestep-checkpoints` | `/app/checkpoints` | Checkpoint của ACE-Step |
| `acestep-hf-cache` | `/root/.cache/huggingface` | Cache Hugging Face |

Âm thanh tạo ra được ghi trong container (`/app/gradio_outputs`). Hãy tải về tệp cần giữ, hoặc gắn thêm volume vào đường dẫn đó.

## Build và phát hành

GitHub Actions build ảnh trên runner arm64 và đẩy lên GHCR mỗi khi có push vào `main` hoặc tag `v*`: [.github/workflows/publish.yml](.github/workflows/publish.yml). Build argument `ACESTEP_REF` chọn nhánh hoặc commit gốc (mặc định `main`).

## Dự án gốc và giấy phép

- Ứng dụng là [ACE-Step 1.5](https://github.com/ACE-Step/ACE-Step-1.5) của các tác giả dự án gốc. Hãy xem giấy phép gốc của mã nguồn và mô hình trước khi sử dụng kết quả.
- Lớp đóng gói này: mã nguồn công khai cho mục đích phi thương mại theo Pho Tue Non-Commercial Use License v1.0, xem [LICENSE](LICENSE).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
