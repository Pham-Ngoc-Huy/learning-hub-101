# Hướng dẫn đóng góp nội dung

Trang này hướng dẫn từng bước để một người mới clone repo, thêm/sửa nội dung và gửi thay đổi lên GitHub.

![Quy trình đóng góp nội dung](img/contributing-flow.excalidraw.png)

*Hình: Sáu bước từ clone repo đến Pull Request.*

## 1. Yêu cầu trước khi bắt đầu

Cài đặt các công cụ sau:

- [Git](https://git-scm.com/downloads)
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (dùng để quản lý Python và dependencies)
- Python **3.12+** (uv có thể tự tải về nếu máy chưa có)
- Một editor bất kỳ, ví dụ [VS Code](https://code.visualstudio.com/)

Kiểm tra lại:

```bash
git --version
uv --version
```

## 2. Clone repo về máy

Mở terminal và chạy một trong hai lệnh sau.

Dùng SSH (khuyến nghị nếu đã cấu hình SSH key với GitHub):

```bash
git clone git@github.com:Pham-Ngoc-Huy/learning-hub-101.git
```

Hoặc dùng HTTPS:

```bash
git clone https://github.com/Pham-Ngoc-Huy/learning-hub-101.git
```

Sau đó di chuyển vào thư mục repo:

```bash
cd learning-hub-101
```

## 3. Cài dependencies và chạy thử

```bash
uv sync
uv run mkdocs serve
```

Mở trình duyệt tại http://127.0.0.1:8000 để xem docs. Mỗi khi sửa file, trang sẽ tự động reload.

Để kiểm tra bản build giống lúc deploy:

```bash
uv run mkdocs build --strict
```

> Nếu lệnh build báo warning, hãy sửa hết warning trước khi gửi Pull Request.

## 4. Cấu trúc thư mục docs

```text
docs/
├── index.md
├── guidelines.md
├── contributing.md
├── understanding-mathematics.md
├── FFT_optimizer.md
├── img/
├── javascripts/
└── neural-network/
    ├── index.md
    ├── auto-encoder/
    │   ├── index.md
    │   ├── architecture.md
    │   ├── encoder-network-design.md
    │   ├── decoder-network-design.md
    │   └── latent-space-network-design.md
    └── multi-layer-perceptron/
        └── index.md
```

Quy ước:

- Mỗi chủ đề lớn là một thư mục trong `docs/neural-network/`.
- Trang chính của mỗi thư mục nên đặt tên `index.md`.
- Hình ảnh đặt trong `docs/img/`.
- Không commit thư mục `site/` hoặc `.venv/` vì đã có trong `.gitignore`.

## 5. Quy trình thêm nội dung mới

### Bước 1: Cập nhật `main`

Luôn bắt đầu từ phiên bản mới nhất:

```bash
git switch main
git pull origin main
```

### Bước 2: Tạo branch riêng

Đặt tên branch ngắn gọn, mô tả nội dung, ví dụ `add-optimizer-notes`:

```bash
git switch -c add-optimizer-notes
```

> Có thể dùng `git checkout -b add-optimizer-notes` nếu Git phiên bản cũ.

### Bước 3: Thêm hoặc sửa file Markdown

Tạo file mới trong thư mục phù hợp, ví dụ:

```text
docs/neural-network/auto-encoder/optimizer.md
```

Sau đó khai báo trang mới trong mục `nav` của `mkdocs.yml`:

```yaml
nav:
  - Neural Network:
      - Auto-Encoder:
          - Optimizer: neural-network/auto-encoder/optimizer.md
```

Nếu không thêm vào `nav`, trang vẫn build nhưng sẽ khó tìm thấy trên site.

### Bước 4: Viết nội dung

Một số quy ước Markdown đang dùng trong repo:

**Tiêu đề:**

```markdown
# Tiêu đề trang

## Mục lớn

### Mục nhỏ
```

**Admonition (khung ghi chú):**

```markdown
!!! note "Ghi chú"

    Nội dung bên trong phải indent 4 spaces.

!!! tip "Mẹo"

    Dùng `!!! info`, `!!! warning`, `!!! tip`... cho từng loại thông tin.
```

**Công thức toán:**

Inline:

```markdown
$z = f(x)$
```

Block:

````markdown
```math
\hat{x} = g(z)
```
````

**Hình ảnh:**

Đặt ảnh vào `docs/img/`, sau đó tham chiếu bằng đường dẫn tương đối.

Với file nằm ở `docs/neural-network/auto-encoder/`:

```markdown
![mô tả ảnh](../../img/ten-anh.png)
```

Với file nằm ngay trong `docs/`:

```markdown
![mô tả ảnh](img/ten-anh.png)
```

**Liên kết giữa các trang:**

```markdown
[Xem trang Auto-Encoder](index.md)
[Xem MLP](../multi-layer-perceptron/index.md)
```

### Bước 5: Preview và kiểm tra

```bash
uv run mkdocs serve
```

Kiểm tra:

- Nội dung hiển thị đúng.
- Link không bị 404.
- Ảnh hiển thị đúng.
- Công thức toán render đúng.
- Không có warning khi build strict:

```bash
uv run mkdocs build --strict
```

## 6. Commit và push thay đổi

### Bước 1: Xem các file đã thay đổi

```bash
git status
```

### Bước 2: Stage các file

```bash
git add .
```

Hoặc stage từng file cụ thể:

```bash
git add docs/neural-network/auto-encoder/optimizer.md mkdocs.yml
```

### Bước 3: Commit

Viết commit message ngắn gọn, mô tả rõ thay đổi:

```bash
git commit -m "docs: add optimizer notes for auto-encoder"
```

Một số tiền tố gợi ý:

- `docs:` thêm hoặc sửa tài liệu
- `fix:` sửa lỗi
- `chore:` cập nhật cấu hình, dependencies

### Bước 4: Push branch lên GitHub

```bash
git push -u origin add-optimizer-notes
```

Lần push đầu tiên cần `-u` để branch local theo dõi branch remote. Các lần sau chỉ cần:

```bash
git push
```

## 7. Tạo Pull Request

Sau khi push, GitHub sẽ hiển thị link để tạo Pull Request. Hoặc dùng GitHub CLI:

```bash
gh pr create --base main --head add-optimizer-notes \
  --title "docs: add optimizer notes" \
  --body "Thêm ghi chú về optimizer cho Auto-Encoder."
```

Sau đó:

1. Chờ review.
2. Sửa nếu có góp ý, rồi commit và push lại vào cùng branch.
3. Khi được approve, merge Pull Request vào `main`.

## 8. Tóm tắt nhanh

```bash
# 1. Clone (chỉ làm một lần)
git clone git@github.com:Pham-Ngoc-Huy/learning-hub-101.git
cd learning-hub-101

# 2. Cài dependencies
uv sync

# 3. Cập nhật main và tạo branch
git switch main
git pull origin main
git switch -c ten-branch

# 4. Sửa nội dung trong docs/ và mkdocs.yml, sau đó preview
uv run mkdocs serve

# 5. Commit
git add .
git commit -m "docs: mô tả thay đổi"

# 6. Push
git push -u origin ten-branch

# 7. Tạo Pull Request
gh pr create --base main --head ten-branch
```

Cảm ơn bạn đã đóng góp nội dung cho **learning-hub-101**!
