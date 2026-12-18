# Bài giảng & Biên tập đầy đủ: Điều khiển Dự báo Mô hình (Model Predictive Control — MPC)

- **Tiêu đề gốc (YouTube):** *Điều khiển dự báo | Model Predictive Control - MPC* ([Xem trên YouTube](https://www.youtube.com/watch?v=NqKUZbF3WYA))
- **Kênh:** **CAA** | **Thời lượng:** `13:32` | **Ngôn ngữ gốc:** Tiếng Việt *(YouTube hiển thị thêm bản lồng tiếng/phụ đề dịch tự động `Auto-dubbed en-US`)*
- **Mô tả video gốc:** Video giới thiệu về Điều khiển dự báo (*Model Predictive Control — MPC*), phương pháp điều khiển hiện đại dựa trên dự đoán hành vi tương lai của hệ thống bằng mô hình toán học; tối ưu hóa theo từng khoảng thời gian ngắn (*receding horizon*), xử lý tốt các ràng buộc vận hành và đạt hiệu quả cao trong các hệ thống phức tạp. *(Ghi chú: link tài liệu rút gọn `bom.so/T9YS0Y` trong mô tả video hiện không còn phân giải được DNS.)*
- **Ghi chú biên tập:** Tài liệu được biên tập từ lời giảng đầy đủ theo mốc thời gian kết hợp đối chiếu trực tiếp toàn bộ công thức, sơ đồ khối, biểu đồ nguyên lý và lưu đồ thuật toán trên các slide gốc của bài giảng, đồng thời hiệu đính các lỗi phụ đề tự động ASR (ví dụ: *model prative* $\to$ *Model Predictive*, *đầu da* $\to$ *đầu ra*, *red reference* $\to$ *Ref (Reference)*, *đường LED Đức* $\to$ *đường nét đứt*, *dàng buộc* $\to$ *ràng buộc*, *từ toán* $\to$ *thuật toán*, *khoảng dự báo LP* $\to$ *$N_p$*, *GH U* $\to$ *$G U \le h$*, *LQR / NQR* $\to$ *LQR*). Các lưu ý chi tiết về ký hiệu toán học trên slide gốc được tổng hợp tại **Mục 5**.

---

## Mục lục

1. [Điều khiển dự báo là gì? & Sơ đồ cấu trúc MPC (`00:02 – 03:09`)](#1-điều-khiển-dự-báo-là-gì--sơ-đồ-cấu-trúc-mpc-0002--0309)
2. [Nguyên lý hoạt động của thuật toán MPC & Tầm dự báo (`03:09 – 07:46`)](#2-nguyên-lý-hoạt-động-của-thuật-toán-mpc--tầm-dự-báo-0309--0746)
3. [Cơ sở toán học của MPC: Mô hình, Dự báo, Hàm mục tiêu & Dạng QP (`07:46 – 12:30`)](#3-cơ-sở-toán-học-của-mpc-mô-hình-dự-báo-hàm-mục-tiêu--dạng-qp-0746--1230)
4. [Ràng buộc thực tế & Bài toán tối ưu cuối cùng (`12:30 – 13:32`)](#4-ràng-buộc-thực-tế--bài-toán-tối-ưu-cuối-cùng-1230--1332)
5. [Đính chính & Lưu ý ký hiệu toán học so với slide/buổi giảng](#5-đính-chính--lưu-ý-ký-hiệu-toán-học-so-với-slidebuổi-giảng)

---

## 1. Điều khiển dự báo là gì? & Sơ đồ cấu trúc MPC (`00:02 – 03:09`)

### 1.1. Định nghĩa (*Slide 1*)
- **MPC (*Model Predictive Control* — Điều khiển dự báo mô hình)** là một **chiến lược tối ưu hóa cho điều khiển phản hồi**.
- Là thuật toán điều khiển **dự đoán hành vi tương lai** của hệ thống dựa trên **mô hình toán học**, sử dụng mô hình toán đó để tối ưu hóa và tạo ra các hành động điều khiển (*control actions*).
- Nhờ khả năng dự đoán và tối ưu trên khoảng thời gian ngắn, MPC trở thành chiến lược điều khiển mạnh mẽ và được sử dụng rộng rãi trong công nghiệp cũng như nghiên cứu.

### 1.2. Cấu trúc vòng kín & các thành phần trên sơ đồ (`00:49 – 03:09`)
Sơ đồ vòng kín gồm khối tham chiếu `Ref` $\to$ bộ điều khiển `MPC` $\xrightarrow{u}$ khối đối tượng $\xrightarrow{y}$ phản hồi về `MPC`:

- **Khối phương trình động học và động lực học (Đối tượng — *Plant*):**
  $$\begin{cases} \dot{x} = f(x) \\ y = g(x) \end{cases}$$
  Dùng để tính toán phản ứng và dự đoán các đầu ra điều khiển tối ưu trong một khoảng thời gian xác định trước; cho biết các đầu vào điều khiển ảnh hưởng thế nào đến chuyển động (hành vi) của hệ thống.
- **`y` (Đầu ra — *Output*):** Tín hiệu đầu ra của hệ thống thu được từ quỹ đạo điều khiển đã áp dụng thông qua các phương trình động học/động lực học.
- **`u` (Đầu vào — *Input / Control signal*):** Tín hiệu điều khiển được áp dụng cho hệ thống theo kết quả từ thuật toán tối ưu hóa.
- **`Ref` (Khối tham chiếu — *Reference*):** Biểu thị hành vi mong muốn mà hệ thống cần bám theo (ví dụ: hướng, vị trí, điện áp đầu ra, vận tốc...).
- **Bên trong khối `MPC`** gồm hai khối phối hợp vòng lặp với nhau:
  1. **`Model` (Mô hình):** Mô hình toán nội bộ dùng để dự báo quỹ đạo tương lai.
  2. **`Optimization` (Tối ưu hóa):** Xác định các hành động điều khiển tốt nhất để đạt hành vi hệ thống mong muốn bằng cách xem xét **trạng thái hiện tại của hệ thống**, **các ràng buộc vận hành**, và **mục tiêu trình tự** (kế hoạch điều khiển).

---

## 2. Nguyên lý hoạt động của thuật toán MPC & Tầm dự báo (`03:09 – 07:46`)

### 2.1. Ý tưởng tầm lùi (*Horizon*) & áp đặt ràng buộc (`03:09 – 07:02`)
- **Xử lý ràng buộc:** MPC cho phép áp đặt trực tiếp các ràng buộc lên **trạng thái hệ thống** và đặt **giới hạn cho tín hiệu điều khiển** $u$ (minh họa bằng hai đường nét đứt màu đỏ giới hạn trên/dưới trên đồ thị $u(t)$).
- **Cơ chế dịch tầm dự báo (*Horizon*):**
  1. Tại thời điểm hiện tại $k$ (chấm đỏ thứ nhất), bộ điều khiển dự đoán trước và tính toán **một chuỗi tín hiệu điều khiển** trong một khoảng thời gian hữu hạn gọi là **`horizon`** (tầm/chân trời dự báo – điều khiển) để xem đáp ứng $y = x(t)$ tiến tới giá trị đặt ra sao.
  2. **Chỉ triển khai đúng bước điều khiển đầu tiên** $u(k)$ trong chuỗi vừa tính cho đối tượng thực (vòng lặp `(I)`), toàn bộ các bước sau tạm bỏ qua.
  3. Hệ thống bước sang thời điểm tiếp theo **`k + 1`**, đo/cập nhật trạng thái thực tế $x(k+1)$, **dịch cửa sổ `horizon` tiến lên một bước** và lặp lại quá trình tối ưu để tìm chuỗi điều khiển mới — lặp lại cho tới khi hệ đạt mục tiêu mong muốn hoặc kết thúc chu trình dừng.

### 2.2. Lưu đồ 7 bước & Sơ đồ thuật toán trên slide (`07:02 – 07:46`)
> *Lưu ý thuật ngữ trong bài giảng:* Hình khối các bước nối vòng tuần hoàn là **sơ đồ thuật toán** (biểu diễn thứ tự vận hành lặp), không gọi nhầm là lưu đồ rẽ nhánh thông thường.

**7 bước của thuật toán MPC (hộp bên trái trên slide):**
1. Đo trạng thái hiện tại $x(k)$.
2. Dự báo đầu ra trong `horizon`: $Y = \Phi x(k) + \Gamma U$.
3. Lập hàm mục tiêu: $J = U^T H U + 2 f^T U$.
4. Thêm ràng buộc: $G U \le h$.
5. Giải bài toán **QP** $\rightarrow$ lấy dãy điều khiển tối ưu $U^*$.
6. **Chỉ áp dụng** bước đầu tiên $u(k)$ cho hệ thống.
7. Dịch `horizon` $\rightarrow$ quay lại bước 1 (tại thời điểm $k + 1$).

**Chu trình khép kín tương ứng:**
$$\text{Đo trạng thái tại } k \longrightarrow \text{Dự báo} \longrightarrow \text{Tối ưu} \longrightarrow \text{Chọn tín hiệu điều khiển} \longrightarrow \text{Áp dụng cho hệ thống} \longrightarrow \text{Sang bước } (k+1) \longrightarrow \text{Quay lại Đo trạng thái}$$

---

## 3. Cơ sở toán học của MPC: Mô hình, Dự báo, Hàm mục tiêu & Dạng QP (`07:46 – 12:30`)

### 3.1. Mô hình hệ thống (*System Model*, `07:46 – 08:32`)
MPC sử dụng mô hình không gian trạng thái rời rạc tuyến tính làm **mô hình dự báo** *(xem thêm bài giảng nền tảng tại [video-khong-gian-trang-thai-vi.md](video-khong-gian-trang-thai-vi.md))*:
$$\begin{cases}
x(k + 1) = A\,x(k) + B\,u(k) \\
y(k) = C\,x(k)
\end{cases}$$
trong đó: $x(k)$ là vector trạng thái, $u(k)$ là vector tín hiệu điều khiển, $y(k)$ là vector đầu ra, còn $A, B, C$ là các ma trận hệ thống.

### 3.2. Các bước dự báo (*Prediction Steps*, `08:32 – 09:40`)
Từ trạng thái hiện tại $x(k)$, dự báo chuỗi đầu ra trong **khoảng dự báo $N_p$** *(trong lời giảng phát âm thành "LP")* bằng cách lặp thế phương trình trạng thái:
$$\begin{aligned}
y(k + 1) &= C A\,x(k) + C B\,u(k) \\
y(k + 2) &= C A^2\,x(k) + C A B\,u(k) + C B\,u(k + 1) \\
&\;\;\vdots \\
y(k + N_p) &= C A^{N_p}\,x(k) + \sum_{j = 0}^{N_p - 1} C A^j B\,u(k + N_p - 1 - j)
\end{aligned}$$

Viết gọn lại dưới dạng ma trận–vector cột:
$$Y = \Phi\,x(k) + \Gamma\,U$$
trong đó:
$$Y = \begin{bmatrix} y(k + 1) \\ y(k + 2) \\ \vdots \\ y(k + N_p) \end{bmatrix}, \qquad
U = \begin{bmatrix} u(k) \\ u(k + 1) \\ \vdots \\ u(k + N_c - 1) \end{bmatrix}$$
với $N_p$ là **tầm dự báo**, $N_c$ là **tầm điều khiển**, ma trận $\Phi$ phụ thuộc vào $(C, A)$ và ma trận $\Gamma$ phụ thuộc vào $(C, A, B)$.

### 3.3. Hàm mục tiêu (*Objective Function*, `09:40 – 10:49`)
MPC tìm dãy điều khiển $U$ sao cho đồng thời đạt **hai mục tiêu**: (1) **sai số bám nhỏ nhất** và (2) **tín hiệu điều khiển mượt nhất** (tránh biến thiên đột ngột):
$$J = \sum_{i = 1}^{N_p} \big\| y(k + i) - r(k + i) \big\|_Q^2 + \sum_{j = 0}^{N_c - 1} \big\| \Delta u(k + j) \big\|_R^2$$
- $r(k + i)$ *(hay vector gộp $R$)* là giá trị đặt mong muốn (*reference*).
- $\Delta u(k + j)$ là độ biến thiên tín hiệu điều khiển giữa các bước (giúp tránh đánh lái/thay đổi điều khiển giật đột ngột).
- $Q$ và $R$ là các **ma trận trọng số (*weight matrices*)** do người thiết kế tự khai báo để cân bằng mức độ ưu tiên giữa độ chính xác bám quỹ đạo và độ mượt tín hiệu điều khiển (tương đồng với ý nghĩa trọng số trong bộ điều khiển **LQR — *Linear Quadratic Regulator***).

### 3.4. Đưa về bài toán Quy hoạch Toàn phương — QP (`10:49 – 12:30`)
Thay biểu thức dự báo $Y = \Phi x(k) + \Gamma U$ vào hàm chi phí $J$ (viết trên slide ở dạng chuẩn ma trận):
$$J = \big(\Phi\,x(k) + \Gamma\,U - R\big)^T Q\,\big(\Phi\,x(k) + \Gamma\,U - R\big) + U^T R\,U$$

Khai triển biểu thức trên theo biến $U$:
$$J = U^T H U + 2 f^T U + \text{hằng số}$$
trong đó:
$$H = \Gamma^T Q\,\Gamma + R, \qquad f = \Gamma^T Q\,\big(\Phi\,x(k) - R\big)$$
Vì $\text{hằng số}$ chỉ phụ thuộc vào $x(k), R$ đã biết (không ảnh hưởng tới điểm cực tiểu theo $U$), bài toán cực tiểu hóa hàm bậc hai luôn có dạng parabol lồi (khi $H \succ 0$) với một cực tiểu toàn cục duy nhất. Đây chính là **bài toán tối ưu bậc hai / Quy hoạch toàn phương (QP — *Quadratic Programming*)**.

---

## 4. Ràng buộc thực tế & Bài toán tối ưu cuối cùng (`12:30 – 13:32`)

### 4.1. Các nhóm ràng buộc thực tế
MPC cho phép đưa trực tiếp **3 loại giới hạn** vào bài toán tối ưu:
1. **Giới hạn tín hiệu điều khiển (*Input limits*):**
   $$u_{\min} \le u(k + j) \le u_{\max}$$
2. **Giới hạn tốc độ thay đổi tín hiệu điều khiển (*Input rate limits*):**
   $$\Delta u_{\min} \le \Delta u(k + j) \le \Delta u_{\max}$$
3. **Giới hạn đầu ra (*Output limits*):**
   $$y_{\min} \le y(k + i) \le y_{\max}$$

Toàn bộ các bất đẳng thức tuyến tính trên được gom gọn lại thành một dạng bất đẳng thức ma trận duy nhất:
$$G\,U \le h$$

### 4.2. Phát biểu bài toán tối ưu cuối cùng (*Slide cuối*)
Tại mỗi bước thời gian $k$, bộ điều khiển MPC giải bài toán **QP có ràng buộc**:
$$\min_{U} \; J = U^T H U + 2 f^T U \qquad \text{sao cho:} \quad G\,U \le h$$

- Nghiệm thu được là **dãy điều khiển tối ưu**:
  $$U^* = \begin{bmatrix} u(k), & u(k+1), & \dots, & u(k + N_c - 1) \end{bmatrix}$$
- **Chỉ áp dụng đúng giá trị đầu tiên $u(k)$** vào hệ thống thực.
- **Lặp lại toàn bộ quá trình** ở bước thời gian kế tiếp $k + 1$ với phép đo trạng thái mới $x(k+1)$.

---

## 5. Đính chính & Lưu ý ký hiệu toán học so với slide/buổi giảng

Nhằm giúp bạn triển khai trực tiếp vào code MATLAB/Simulink mà không gặp lỗi kích thước ma trận hay trùng ký hiệu, dưới đây là 4 lưu ý đối chiếu so với slide trình chiếu:

| Điểm trên slide / lời giảng | Hiển thị / phát âm gốc | Lưu ý chuẩn hóa khi cài đặt |
|---|---|---|
| **Ký hiệu tầm dự báo (`08:15`)** | Phụ đề ASR tiếng Việt ghi `LP` do đọc lướt. | Trên slide viết rõ là **$N_p$** (tầm dự báo) và **$N_c$** (tầm điều khiển). |
| **Trùng ký hiệu $R$ (`09:50 – 11:00`)** | Slide viết $J = (\Phi x(k) + \Gamma U - R)^T Q (\dots) + U^T R U$ và $H = \Gamma^T Q \Gamma + R$. | Cần phân biệt **$R_{\text{ref}}$** (vector tín hiệu tham chiếu dài $N_p \cdot p$) với **$R_{\text{w}}$** (ma trận trọng số điều khiển vuông cỡ $N_c m \times N_c m$). Đồng thời $Q, R_{\text{w}}$ ở dạng ma trận gộp là **ma trận đường chéo khối** ($\text{blkdiag}$) trên suốt $N_p$ và $N_c$ bước. |
| **Số hạng $\Delta u$ vs. $U$ (`10:30 – 11:00`)** | Công thức tổng ghi $\| \Delta u(k+j) \|_R^2$, nhưng khi thế ma trận xuống dưới lại viết thành $+ U^T R U$. | Nếu hàm mục tiêu thực sự phạt **gia số $\Delta U$** (chứ không phạt biên độ $U$), khi chuyển sang biến $U$ phải viết dưới dạng $\Delta U^T R_{\text{w}} \Delta U$ (với $\Delta u(k+j) = u(k+j) - u(k+j-1)$, kéo theo thêm số hạng tuyến tính phụ thuộc $u(k-1)$ vào vector $f$), **hoặc** giải trực tiếp theo biến tối ưu $\Delta U$ bằng cách ghép $u(k-1)$ vào trạng thái mở rộng. |
| **Tổng dự báo khi $N_c < N_p$ (`09:00`)** | Phương trình cuối viết tổng theo $j = 0 \dots N_p - 1$. | Khi tầm điều khiển $N_c < N_p$, các tín hiệu điều khiển từ bước $k + N_c$ tới $k + N_p - 1$ thường được giữ không đổi bằng $u(k + N_c - 1)$ (như trong [chuỗi bài giảng MathWorks Phần 3](series-understanding-mpc-part1-7-vi.md)), do đó ma trận $\Gamma$ có kích thước $(N_p \cdot p) \times (N_c \cdot m)$ chỉ nhân với vector $U$ độ dài $N_c$. |
