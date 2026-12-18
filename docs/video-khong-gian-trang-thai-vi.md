# Bài giảng & Biên tập đầy đủ: Mô hình Không gian Trạng thái (State-Space Model)

- **Tiêu đề gốc (YouTube):** *Mô hình không gian trạng thái ( state-space model ) | control theory* ([Xem trên YouTube](https://www.youtube.com/watch?v=V4WB_1K4H4I))
- **Kênh:** **CAA** | **Thời lượng:** `29:24` | **Ngôn ngữ gốc:** Tiếng Việt
- **Mô tả video gốc:** Video giới thiệu khái niệm mô hình không gian trạng thái — phương pháp biểu diễn hệ thống động lực học mang tính tổng quát và nền tảng trong nhiều lĩnh vực kỹ thuật; tập trung vào ý nghĩa biểu diễn bằng tập biến trạng thái, mối quan hệ giữa đầu vào – trạng thái – đầu ra, chuyển đổi qua lại với hàm truyền và vai trò trong phân tích, thiết kế hệ thống điều khiển hiện đại. *(Ghi chú: link tài liệu rút gọn `bom.so/fyCtsg` trong mô tả video hiện không còn phân giải được DNS.)*
- **Ghi chú biên tập:** Tài liệu được chuyển thể từ lời giảng đầy đủ theo mốc thời gian kết hợp đối chiếu trực tiếp toàn bộ công thức, sơ đồ và bảng trên các slide trình chiếu trong video, đồng thời hiệu đính các lỗi phụ đề nhận diện giọng nói tự động (ASR) (ví dụ: *phương phân* $\to$ *phương trình vi phân*, *is chia cho us* $\to$ *$Y(s)/U(s)$*, *bộ điều chỉnh toàn phương bậc hai* $\to$ *LQR*, *điều khiển mạnh mẽ* $\to$ *Robust Control*). Các lỗi ký hiệu toán học nhỏ xuất hiện trên slide gốc được ghi chú đính chính riêng ở **Mục 8**.

---

## Mục lục

1. [Tổng quan & Khái niệm Mô hình Không gian Trạng thái (`00:00 – 02:19`)](#1-tổng-quan--khái-niệm-mô-hình-không-gian-trạng-thái-0000--0219)
2. [Ví dụ Hệ Vật nặng – Lò xo & Ý nghĩa phương trình trạng thái (`02:19 – 10:00`)](#2-ví-dụ-hệ-vật-nặng--lò-xo--ý-nghĩa-phương-trình-trạng-thái-0219--1000)
3. [Các khái niệm cơ bản & Mặt phẳng trạng thái (`10:00 – 13:49`)](#3-các-khái-niệm-cơ-bản--mặt-phẳng-trạng-thái-1000--1349)
4. [Dạng toán học chuẩn: Liên tục & Rời rạc (`13:49 – 17:50`)](#4-dạng-toán-học-chuẩn-liên-tục--rời-rạc-1349--1750)
5. [Bản chất của Biến trạng thái (`17:50 – 23:46`)](#5-bản-chất-của-biến-trạng-thái-1750--2346)
6. [Chuyển đổi qua lại giữa Hàm truyền và Không gian Trạng thái (`23:46 – 28:40`)](#6-chuyển-đổi-qua-lại-giữa-hàm-truyền-và-không-gian-trạng-thái-2346--2840)
7. [Bảng so sánh Không gian Trạng thái vs. Hàm truyền (`28:40 – 29:24`)](#7-bảng-so-sánh-không-gian-trạng-thái-vs-hàm-truyền-2840--2924)
8. [Đính chính & Lưu ý toán học so với slide/buổi giảng](#8-đính-chính--lưu-ý-toán-học-so-với-slidebuổi-giảng)

---

## 1. Tổng quan & Khái niệm Mô hình Không gian Trạng thái (`00:00 – 02:19`)

- **Định nghĩa (trích nguyên văn từ slide):**
  > **Mô hình không gian trạng thái (*State-Space Model*)** là một cách tiếp cận hiện đại và tổng quát để mô tả và phân tích các hệ thống động học, đặc biệt hữu ích trong lý thuyết điều khiển. Nó thay thế cho biểu diễn truyền thống bằng hàm truyền (*transfer function*) trong miền Laplace, đặc biệt thích hợp với hệ **nhiều đầu vào – nhiều đầu ra (MIMO — *Multiple-Input Multiple-Output*)**, cũng như **hệ phi tuyến (*nonlinear*)**, **thời gian rời rạc (*discrete-time*)** hoặc **biến thiên theo thời gian (*time-varying*)**.
- **Ưu thế so với hàm truyền:** Với hệ thống phi tuyến, ta không thể xác định trực tiếp hàm truyền Laplace; trong khi mô hình không gian trạng thái biểu diễn được cả hệ MIMO lẫn hệ phi tuyến một cách tự nhiên.
- **Hai lưu ý nền tảng:**
  1. Biểu diễn hệ thống động lực học bằng **các phương trình vi phân**.
  2. Cho biết hệ thống biến đổi như thế nào dựa vào **hàm của trạng thái hiện tại**.

---

## 2. Ví dụ Hệ Vật nặng – Lò xo & Ý nghĩa phương trình trạng thái (`02:19 – 10:00`)

### 2.1. Thiết lập mô hình vật lý (`02:19 – 06:55`)
- Xét một vật nặng khối lượng $M$ đặt trên mặt phẳng nằm ngang không ma sát, một đầu gắn vào lò xo có độ cứng $k$ neo vào tường cố định, đầu còn lại chịu ngoại lực kéo $u(t)$. Gọi $p(t)$ là **vị trí** của vật đo từ vị trí cân bằng.
- Khi kéo hoặc đẩy vật ra khỏi vị trí cân bằng rồi thả tay, lò xo tác dụng lực đàn hồi kéo/đẩy vật ngược lại, làm vật dao động quanh vị trí cân bằng: vận tốc đạt cực đại khi đi qua điểm cân bằng và giảm dần về 0 khi tiến ra hai biên; sự biến thiên vận tốc đó sinh ra **gia tốc**.
- Vòng liên hệ nhân quả được minh họa thành chu trình khép kín:
  $$\text{Vị trí } p \longrightarrow \text{Gia tốc } \ddot{p} \longrightarrow \text{Vận tốc } \dot{p} \longrightarrow \text{Vị trí } p$$
- Áp dụng **Định luật II Newton** ($\vec{F} = m \cdot \vec{a}$) cho hệ tự do không ngoại lực:
  $$M \cdot \ddot{p}(t) = -k \cdot p(t) \quad \Longrightarrow \quad \ddot{p}(t) = -\frac{k}{M} \cdot p(t)$$
- Coi trạng thái của vật là biến $x$, ta khái quát hóa thành dạng tổng quát gọi là **phương trình trạng thái (*state equation*)**:
  - **Hệ tự trị (chưa xét ngoại lực):**
    $$\dot{x} = f(x)$$
    $\rightarrow$ *Xác định hệ thống tự thay đổi như thế nào theo trạng thái hiện tại.*
  - **Khi xét thêm tác động đầu vào $u(t)$ (lực kéo ban đầu / ngoại lực):**
    $$\dot{x} = f(x, u)$$
    $\rightarrow$ *Đạo hàm trạng thái của một hệ thống động là hàm của **trạng thái hiện tại ($x$)** và **đầu vào bên ngoài ($u$)**.*

### 2.2. Ba ý nghĩa cốt lõi của phương trình trạng thái (`07:40 – 10:00`)
1. **Đánh giá tính ổn định của hệ thống:** Xem xét mối liên hệ giữa trạng thái và đạo hàm của nó (hoặc sự biến đổi **năng lượng** của hệ):
   - Năng lượng bị **tiêu tán** theo thời gian $\rightarrow$ hệ ổn định; năng lượng tiêu tán càng nhanh $\rightarrow$ hệ càng ổn định.
   - Năng lượng **tăng không giới hạn** theo thời gian $\rightarrow$ hệ mất ổn định.
2. **Hạ bậc hệ phương trình vi phân:** Biểu diễn không gian trạng thái thực chất là việc **"đóng gói" các phương trình vi phân bậc cao** (như phương trình bậc hai $\ddot{p} = -\frac{k}{M}p$) thành **tập hợp các phương trình vi phân bậc nhất**, giúp giải và phân tích hệ thống dễ dàng hơn nhiều.

---

## 3. Các khái niệm cơ bản & Mặt phẳng trạng thái (`10:00 – 13:49`)

Mô hình không gian trạng thái mô tả hệ thống động lực học bằng tập hợp các phương trình vi phân bậc nhất theo thời gian, biểu diễn mối quan hệ giữa **3 thành phần**:
- **Trạng thái (*State* — $x$):** Đại lượng nội tại biểu thị "trạng thái hiện tại" của hệ (ví dụ vị trí, vận tốc).
- **Đầu vào (*Input* — $u$):** Tín hiệu / tác động điều khiển từ bên ngoài (ví dụ lực kéo).
- **Đầu ra (*Output* — $y$):** Tín hiệu quan sát, đo được từ hệ thống phản ứng lại đầu vào.

Thông thường $x, u, y$ đều là các **vector** (chỉ các hệ rất đơn giản mới là đại lượng vô hướng).

### Minh họa trên mặt phẳng pha (`11:32 – 13:03`)
Với hệ vật – lò xo gồm 2 trạng thái là vị trí ($x_1$) và vận tốc ($x_2$):
$$x = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} \text{vị trí} \\ \text{vận tốc} \end{bmatrix}$$
Trên hệ trục tọa độ $(x_1, x_2)$, tại mỗi thời điểm, trạng thái hệ thống là một **điểm** trên mặt phẳng; mũi tên nối từ gốc tọa độ tới điểm đó là **vector trạng thái**.

### Một số kỹ thuật điều khiển hiện đại dựa trên Không gian Trạng thái (`13:03 – 13:49`)
1. **Linear Quadratic Regulator (LQR):** Bộ điều chỉnh toàn phương tuyến tính.
2. **Kalman Filter:** Bộ lọc Kalman (ước lượng trạng thái).
3. **Model Predictive Control (MPC):** Điều khiển dự báo mô hình.
4. **Robust Control:** Điều khiển bền vững (*"điều khiển mạnh mẽ"* theo lời giảng).

---

## 4. Dạng toán học chuẩn: Liên tục & Rời rạc (`13:49 – 17:50`)

### 4.1. Mô hình Không gian Trạng thái Liên tục, Tuyến tính, Bất biến theo thời gian (LTI)
$$\begin{cases}
\dot{x}(t) = A\,x(t) + B\,u(t) & \text{(Phương trình trạng thái)} \\
y(t) = C\,x(t) + D\,u(t) & \text{(Phương trình đầu ra)}
\end{cases}$$

Sơ đồ khối tổng quát gồm nhiều tín hiệu đầu vào `in 1, in 2, ..., in i` đi vào khối động học $(\dot{x} = Ax + Bu,\; y = Cx + Du)$ và cho ra các đầu ra `out 1, out 2, ..., out o`.

| STT | Thành phần | Tên gọi | Ý nghĩa trong mô hình |
|---|---|---|---|
| 1 | $x(t) \in \mathbb{R}^n$ | **Vector trạng thái** (*State vector*) | Tập hợp $n$ trạng thái hiện tại của hệ thống (ví dụ vị trí, vận tốc). |
| 2 | $u(t) \in \mathbb{R}^m$ | **Vector đầu vào** (*Input vector*) | Tập hợp $m$ tín hiệu điều khiển tác động vào hệ thống. |
| 3 | $y(t) \in \mathbb{R}^p$ | **Vector đầu ra** (*Output vector*) | Tập hợp $p$ giá trị đầu ra phản ứng lại các tín hiệu đầu vào. |
| 4 | $A \in \mathbb{R}^{n \times n}$ | **Ma trận trạng thái** (*State matrix*) | Mô tả cách các trạng thái bên trong được kết nối và tự tác động lẫn nhau. |
| 5 | $B \in \mathbb{R}^{n \times m}$ | **Ma trận điều khiển** (*Input/Control matrix*) | Mô tả cách đầu vào đi vào hệ thống và ảnh hưởng tới các biến trạng thái. |
| 6 | $C \in \mathbb{R}^{p \times n}$ | **Ma trận đầu ra** (*Output matrix*) | Mô tả cách các trạng thái được tổ hợp tuyến tính để tạo nên đầu ra đo được. |
| 7 | $D \in \mathbb{R}^{p \times m}$ | **Ma trận truyền thẳng** (*Feedthrough / Direct transmission matrix*) | Cho phép tín hiệu đầu vào tác động trực tiếp tới đầu ra bỏ qua động học trạng thái (thường bằng $0$ với nhiều hệ vật lý thực). |

### 4.2. Mô hình Không gian Trạng thái Rời rạc theo thời gian (`16:54 – 17:50`)
Khi rời rạc hóa theo các bước thời gian $k$, phương trình vi phân chuyển thành phương trình sai phân:
$$\begin{cases}
x[k + 1] = A\,x[k] + B\,u[k] \\
y[k] = C\,x[k] + D\,u[k]
\end{cases}$$

---

## 5. Bản chất của Biến trạng thái (`17:50 – 23:46`)

- Đặt câu hỏi: *"Nếu tác động lực kéo vào vật nặng–lò xo, sau $3$ giây vật sẽ nằm ở đâu?"*
  - Không thể trả lời nếu thiếu **điều kiện đầu (*initial conditions*)** và **tham số hệ thống**: tải trọng kéo tối đa của lò xo, khối lượng vật $M$ (có đổi khi di chuyển không), và độ cứng lò xo $k$.
- Cần biết **vận tốc** để suy ra **vị trí** tương lai $\rightarrow$ **Vận tốc** là một biến trạng thái.
- Lực đàn hồi phụ thuộc vị trí ($\text{Lực} = k \times \text{khoảng cách tới điểm cân bằng}$), từ đó **gia tốc** hoàn toàn xác định qua vị trí:
  $$\text{Gia tốc} = \frac{\text{Lực}}{M} = k \cdot \frac{\text{Vị trí}}{M}$$
  Vì gia tốc không phải đại lượng độc lập mới mà suy trực tiếp từ vị trí ($k, M$ hằng số), ta chỉ cần **2 biến trạng thái tối thiểu là Vị trí và Vận tốc** $\Rightarrow$ **Hệ thống bậc 2**.
- **Định nghĩa chuẩn:**
  > **Biến trạng thái (*State variables*)** là **tập hợp các đại lượng tối thiểu** mô tả đầy đủ trạng thái tức thời của một hệ động học tại một thời điểm bất kỳ; chúng là các ẩn số trong mô hình không gian trạng thái.
- **Cách hiểu trực quan:** Biến trạng thái chính là **"bộ nhớ của hệ thống"** tại thời điểm hiện tại. Chỉ cần biết bộ nhớ hiện tại ($x(t_0)$) và tác động đầu vào từ $t_0$ trở đi ($u(t), t \ge t_0$), ta dự đoán và điều khiển chính xác được toàn bộ hành vi tương lai của hệ **mà không cần nhớ lại lịch sử quá khứ**. Trong kỹ thuật, biến trạng thái thường là: vị trí, vận tốc, dòng điện (qua cuộn cảm), điện áp (trên tụ điện)...

---

## 6. Chuyển đổi qua lại giữa Hàm truyền và Không gian Trạng thái (`23:46 – 28:40`)

### 6.1. Từ Không gian Trạng thái $\longrightarrow$ Hàm truyền (`24:34 – 27:20`)
Xuất phát từ hệ LTI liên tục và thực hiện **biến đổi Laplace** với điều kiện đầu bằng không ($x(0) = 0$):
$$\begin{cases}
\dot{x}(t) = A\,x(t) + B\,u(t) \\
y(t) = C\,x(t) + D\,u(t)
\end{cases}
\;\xrightarrow[\;x(0)=0\;]{\text{Laplace}}\;
\begin{cases}
s\,X(s) = A\,X(s) + B\,U(s) & (1) \\
Y(s) = C\,X(s) + D\,U(s) & (2)
\end{cases}$$

- Từ phương trình $(1)$, chuyển $A X(s)$ sang vế trái và nhóm $X(s)$ (dùng ma trận đơn vị $I$ cùng cỡ với $A$):
  $$(sI - A)\,X(s) = B\,U(s) \quad \Longrightarrow \quad X(s) = (sI - A)^{-1}\,B\,U(s) \qquad \text{(I)}$$
- Thay $\text{(I)}$ vào phương trình $(2)$:
  $$Y(s) = C\,(sI - A)^{-1}\,B\,U(s) + D\,U(s) = \Big(C\,(sI - A)^{-1}\,B + D\Big)\,U(s) \qquad \text{(II)}$$
- Chia hai vế cho $U(s)$ *(trên slide tác giả ghi vắn tắt là "Lấy (II) chia (I)")*, ta thu được **công thức hàm truyền**:
  $$G(s) = \frac{Y(s)}{U(s)} = C\,(sI - A)^{-1}\,B + D$$

### 6.2. Từ Hàm truyền $\longrightarrow$ Không gian Trạng thái (`27:20 – 28:40`)
Giả sử có hàm truyền tổng quát (được viết trên slide như sau):
$$G(s) = \frac{b_0 s^m + b_1 s^{m-1} + \dots + b_m}{s^n + a_1 s^{n-1} + \dots + a_n}$$

Trong bài giảng trình bày chuyển sang **dạng chuẩn điều khiển (*Controllable Canonical Form*)** với các ma trận $A, B, C, D$ hiển thị trên slide:
$$A = \begin{bmatrix}
0 & 1 & 0 & \cdots & 0 \\
0 & 0 & 1 & \cdots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & 1 \\
-a_n & -a_{n-1} & -a_{n-2} & \cdots & -a_1
\end{bmatrix}, \qquad
B = \begin{bmatrix}
0 \\ 0 \\ \vdots \\ 0 \\ 1
\end{bmatrix}$$

- **Ma trận $C$ theo slide:**
  - Nếu $m = n$ (tử cùng bậc mẫu): trên slide viết $C = \begin{bmatrix} b_0 - a_1 d & b_1 - a_2 d & \cdots & b_{n-1} - a_n d & b_n - d a_n \end{bmatrix}$.
  - Trường hợp đơn giản hóa hay dùng (khi $m < n$, $D = 0$): trên slide viết $C = \begin{bmatrix} b_0 & b_1 & \cdots & b_{n-1} \end{bmatrix}$ *(thêm $0$ cho đủ bậc nếu $m < n$)*.
- **Ma trận $D$ theo slide:** Slide ghi *"D = bậc thấp nhất trên tử"* (lời giảng giải thích trường hợp bậc tử nhỏ hơn bậc mẫu $D = 0$, xem thêm đính chính chuẩn ở Mục 8 bên dưới).

---

## 7. Bảng so sánh Không gian Trạng thái vs. Hàm truyền (`28:40 – 29:24`)

Bảng đối chiếu 4 tiêu chí trích nguyên văn từ slide cuối bài giảng:

| Đặc điểm | Mô hình không gian trạng thái | Mô hình hàm truyền |
|---|---|---|
| **Dạng biểu diễn** | Vector, ma trận | Hàm truyền Laplace (1D) |
| **Áp dụng cho hệ MIMO** | Có | Khó hoặc không thể |
| **Mô tả hệ phi tuyến, thời gian biến thiên** | Có thể mở rộng | Không áp dụng |
| **Phù hợp với điều khiển hiện đại** | Rất phù hợp | Chủ yếu cho phân tích hệ tuyến tính |

---

## 8. Đính chính & Lưu ý toán học so với slide/buổi giảng

Để đảm bảo chính xác tuyệt đối khi áp dụng công thức vào MATLAB/Simulink hoặc làm bài tập điều khiển tự động, cần lưu ý 4 điểm chỉnh nhỏ so với nội dung hiển thị trên slide và lời nói trong video:

| Vị trí trong video / slide | Nội dung gốc trên slide / lời giảng | Đính chính chuẩn xác |
|---|---|---|
| **Ví dụ lò xo (`~06:55`)** | Ở ô trên cùng của sơ đồ tam giác chỉ chu trình nhân quả ghi ký hiệu `ṗ : gia tốc` (chỉ có 1 dấu chấm). | **Gia tốc** là đạo hàm bậc hai của vị trí, phải ký hiệu là **$\ddot{p}$** (2 dấu chấm); $\dot{p}$ là vận tốc. |
| **Biến đổi sang $G(s)$ (`~27:00`)** | Slide ghi `"Lấy (II) chia (I)"`. | Thực tế đã thế biểu thức $\text{(I)}$ của $X(s)$ vào phương trình $(2)$ để ra $\text{(II)}$, sau đó **rút tỉ số $\dfrac{Y(s)}{U(s)}$ trực tiếp từ $\text{(II)}$** (không phải phép chia $\text{(II)}/\text{(I)}$). |
| **Ma trận $D$ từ $G(s)$ (`~28:27`)** | Slide ghi `$D = \text{bậc thấp nhất trên tử}$`; lời giảng nói bậc 0 thì $D=0$, bậc $s^2$ thì $D=2$. | Hệ số $D = \lim_{s \to \infty} G(s)$ chỉ khác $0$ khi **bậc tử số bằng bậc mẫu số ($m = n$)** (hệ hợp thức chuẩn / *proper*), và giá trị của $D$ bằng **hệ số đứng trước $s^n$ trên tử số** ($D = b_0$ nếu mẫu đã chuẩn hóa $s^n + \dots$). Nếu $m < n$ (*strictly proper*), luôn có **$D = 0$**. |
| **Thứ tự chỉ số của $C$ ở dạng chuẩn điều khiển (`~28:20`)** | Với ma trận $A$ có hàng cuối $[-a_n,\; -a_{n-1},\; \dots,\; -a_1]$ và $G(s) = \dfrac{b_0 s^m + \dots + b_m}{s^n + a_1 s^{n-1} + \dots + a_n}$, slide xếp $C$ theo chiều $b_0, b_1, \dots$ | Trong dạng chuẩn điều khiển này, phần tử trạng thái $x_1$ ứng với lũy thừa $s^0$ còn $x_n$ ứng với $s^{n-1}$. Nếu viết chuẩn tổng quát $G(s) = \dfrac{\tilde{b}_n s^n + \tilde{b}_{n-1} s^{n-1} + \dots + \tilde{b}_1 s + \tilde{b}_0}{s^n + a_1 s^{n-1} + \dots + a_n}$, khi đó $D = \tilde{b}_n$ và **$C = \begin{bmatrix} \tilde{b}_0 - a_n \tilde{b}_n & \tilde{b}_1 - a_{n-1} \tilde{b}_n & \dots & \tilde{b}_{n-1} - a_1 \tilde{b}_n \end{bmatrix}$** (tức các hệ số xếp từ bậc $s^0$ đến bậc $s^{n-1}$, theo chiều tăng dần của bậc $s$). |
| **Tài liệu chuyển tiếp (`00:46`)** | Video nhắc góc màn hình gắn video về Hàm truyền; lời nói ghi *"mô hình không gian trạng thái rời rạc thì thay t bằng k"*. | Khi rời rạc hóa mô hình liên tục với chu kỳ lấy mẫu $T_s$, các ma trận $(A_d, B_d)$ khác với $(A, B)$ liên tục (ví dụ $A_d = e^{A T_s}$), chứ không giữ nguyên giá trị số của $(A, B)$. |
