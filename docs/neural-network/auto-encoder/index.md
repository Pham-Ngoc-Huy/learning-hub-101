# I. Overview


![autoencoder-flow](../../img/autoencoder_concept.excalidraw.png)

> 1. Slide này tập trung vào việc giải thích `Auto-Encoder` là gì ?
> 
> 2. `Auto-Encoder` được dùng để làm gì ? 
>
> 3. `Auto-Encoder` khác biệt gì so với các linear-approach (Eg: `PCA`, `Factor Analysis`) thông thường ?

## 1. `Auto-Encoder` là gì ?

`Auto-Encoder` là một mô hình học hai phép biến đổi toán học (toán tử) nối tiếp nhau để nén và khôi phục dữ liệu 

-  Toán tử mã hoá (`Encoder` - **$f$**): Ánh xạ vector dữ liệu đầu vào $x$ (số chiều lớn) sang một vector biểu diễn ẩn $z$ (số chiều nhỏ hơn)

```math
z = f_{x}
```
- Toán tử giải mã (`Decoder` - **$g$**): Ánh xạ ngược vector $z$ trở lại không gian ban đầu để tái tạo xấp xỉ $\hat{x}$:

```math
\hat{x} = g(z)
```
!!! note "Liên hệ với `PCA`"

    **Giống:** Nếu $f$ và $g$ chỉ là các toán tử tuyến tính (phép nhân ma trận (cross-product)), `Auto-encoder` về mặt bản chất tưởng đương với `PCA` hoặc `Factor Analysis`.

    **Khác biệt:** `Auto-encoder` sử dụng thêm các hàm kích hoạt (`activation function`) phi tuyến, biến $f$ và $g$ thành các toán tử phi tuyến tổng quát và mạnh mẽ hơn

## 2. Tại sao `Auto-Encoder` lại cần thiết:

> Thông thường, các phương pháp truyền thống (như `PCA`, `SVD` hay `Factor Analysis`) bị giới hạn ở **không gian tuyến tính**, trong khi dữ liệu thực tế hầu hết nằm trên các cấu trúc cong phức tạp (phi tuyến)

### 2.1 Phi tuyến hoá

Nhờ chén các hàm kích hoạt (`activation function`) phi tuyến vào giữ các lớp ma trận, hai toán tử $f$ và $g$ có khả năng "uốn cong" không gian

$\rightarrow$ Học được các biểu diễn đặc trưng bậc cao mà đại số tuyến tính thuần tuý không thể chạm tới.

### 2.2 UnSupervised-Learning

> Tự động trích xuất đặc trưng mà không cần gán nhãn

`Auto-Encoder` dùng chính dữ liệu đầu vào $x$ để làm đích đến ($\hat{x}$ $\approx$ $x$).

Mô hình tự ép mình phải tìm ra "quy luật ngầm" và các biến ẩn cốt lõi nấht để nén thông tin, giúp tận dụng được kho dữ liệu thô không lồ chưa qua xử lí.

### 2.3. Linh hoạt về Input và Constraints

- **Đổi kiến trúc toán tử**: có thể sử dụng tích chập (`Convolution`) cho dữ liệu không gian, dùng mạng hồi quy (`regression`|`Attention`) cho dữ liệu chuỗi thời gian hoặc bảng chiếu

- **Thêm điều kiện phạt (`Regularization`)**:
Dễ dàng bổ sung các số hạng vào `Loss-Function` để ép vector $z$ có tính chất mong muốn:
    > **ví dụ:** (AE = `Auto-Encoder`)
    > - thưa thớt với `Sparse AE`
    > - chống nhiễu với `Denoising AE`
    > - tuân theo phân phối chuẩn với `Variational AE`

### 2.4. Reconstruction

> Khả năng tái tạo để phải hiện bất thường

So với các phương pháp `Clustering` (như `K-Means`) hoặc chiều một chiều không có toán tử giải mã $g$.

Nhờ có $g(z)$, `Auto-Encoder` có thể đo lường sai số tái tạo 

```math
|| x - g(f(x)) || 
```

- Nếu dữ liệu tuân theo quy luật đã học, sai số tái tạo rất nhỏ

- Nếu xuất hiện diểm dữ liệu dị (`outliers`) mô hình sẽ tái tạo sai lệch lớn.

## 3. Chi-tiết 

- [1. Encoder Network Design](encoder-network-design.md)



