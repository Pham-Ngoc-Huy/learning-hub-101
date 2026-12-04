# Multi Layer Perceptron (MLP)

## 1. Perceptron là gì ?

![class-boundary](../../img/class-boundary.png)

`Perceptron` là 1 thuật toán phân loại (classification) cho trường hợp đơn giản nhất: chỉ có 2 lớp (`class`) (với các bài toán chỉ có 2 hai lớp được gọi là `binary-classifcation`):

```math
f(x_{n}, \theta) = \mathbb{I}(w^{T} * x_{n} + b > 0)

```
!!! info "Indicator function"
    $\mathbb{I}$ là `indicator-function` (hàm chỉ thị): trả về **$1$** nếu điều kiện bên trong ngoặc đúng, và **$0$** nếu sai

**_Notation:_**

- $x_{n}$: vector đầu vào của `biến` thứ n
- $w$: vector trọng số (weights) - quyết định độ nghiêng (hướng) của vách ngăn và mức độ quan trọng của từng `biến`
- $b$: hệ số tự do (bias) - giúp tịnh tiến lại gần hoặc ra xa gốc toạ độ
- $\theta = (w, b)$: tập hợp toàn bộ tham số mô hình học cần 
- $w^T x_{n} + b$: 
    - Phương trình đường thẳng (hoặc siêu phẳng) tuyến tính. 
    - Kết quả phép tính này cho biết điểm $x_n$ nằm về phía nào của vách ngăn (giá trị dương $>0$ ở một bên, giá trị âm $\le 0$ ở bên kia).
- $\mathbb{I}(\dots)$: Hàm chỉ thị (tương đương hàm bước nhảy Heaviside). Nó kiểm tra điều kiện bên trong ngoặc:
    - Trả về $1$ (thuộc Lớp 1) nếu $w^T x_n + b > 0$ (đúng)
    - Trả về $0$ (thuộc Lớp 0) nếu $w^T x_n + b \le 0$ (sai).

> Vậy đơn giản việc của chúng ta là tìm vách ngăn (`boundary`) giữa 2 lớp (`class`)
>
> [có thể là 1 đường | không gian 2 chiều]
>
> [có thể là 1 mặt phẳng (hyperplane) | không gian đa chiều]

**Note**: Những boundary này có thể biểu diễn dưới dạng toán học bằng 1 hàm đơn giản có dạng tuyến tính, tức linear

### Vậy thì bài toán ở đây là gì ?

> Cho 2 classes được gán nhãn -> hãy tìm đường thẳng ngăn cách 2 classes đó ? 

**Note**: đây là room cho các thuật toán đoán nghiệm - đa nghiệm (Eg: `Gradient Descent`, etc.)

## 2. Thuật toán Perceptron (Perceptron-Learning-Agorithm [PLA])

> **Idea:** ý tưởng là dự đoán nghiệm (tìm mò) - nhưng mà thay vì tìm tất cả nghiệm có thể tìm -> thì mình tìm có phương pháp :D (`Numerical Method`)
>
> **Merchanism:** 
> 1. Qua mỗi vòng lặp (`iteration`)
> 2. Dựa trên việc giảm giá trị của một hàm mất mát nào đó.
> 3. Nghiệm sẽ được cập nhật tới một ví trí tốt hơn

- 