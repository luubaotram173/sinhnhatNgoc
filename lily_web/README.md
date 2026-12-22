# Lily bouquet – chạy Python trực tiếp trên trình duyệt

Đây là bản đóng gói Pygbag của chương trình Python/Pygame gốc. Không xuất MP4: thuật toán tạo hình, hạt, hoa, ánh sáng và chuyển động vẫn được thực thi từ `main.py` trong WebAssembly trên trình duyệt.

## Chạy thử trên máy

Cài Python 3.11 (khuyến nghị), sau đó trong thư mục `lily_web` chạy:

```bash
python -m pip install pygbag
python -m pygbag --ume_block 0 --build .
```

Đầu ra web được tạo tại `lily_web/build/web/`. Để thử bằng máy chủ cục bộ:

```bash
python -m pygbag .
```

Mở URL local mà Pygbag in ra. Không mở `index.html` bằng cách double-click vì WebAssembly cần được tải qua HTTP.

## Đưa lên GitHub Pages

Repo đã kèm workflow `.github/workflows/pages.yml` ở thư mục gốc. Khi push lên nhánh `main`, GitHub Actions cài Pygbag, build `lily_web`, rồi deploy cả website cùng thư mục `lily_web/build/web` lên Pages.

Trong GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

Nếu repo dùng nhánh mặc định khác `main`, sửa `branches` trong workflow.

## Lưu ý hiệu năng

Bản web dùng canvas 540×960 và chạy tính toán tuần tự trong WebAssembly (không dùng `ThreadPoolExecutor`, vì thread pool desktop không tương thích ổn định với trình duyệt). Trình duyệt/điện thoại yếu có thể cần thời gian khởi tạo vài giây; lần đầu tải Python runtime và NumPy cũng cần mạng.
