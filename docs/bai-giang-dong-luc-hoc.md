# Bài giảng: phương trình động lực học của xe BEV hai động cơ

Tài liệu này giải thích các phương trình mô-men, bánh xe và trượt trong mô hình Simulink của nhóm (`SIMULATION_FILES/o to.slx` và `main.m`). Mọi thông số đều lấy từ hai file đó. Những con số chỉ dùng để minh họa được ghi rõ là minh họa.

Bản tóm tắt phương trình dạng LaTeX nằm ở [`tom-tat-dong-luc-hoc.tex`](tom-tat-dong-luc-hoc.tex).

## Mục lục

1. [Dự án giải bài toán gì](#1-dự-án-giải-bài-toán-gì)
2. [Mô hình Simulink làm gì](#2-mô-hình-simulink-làm-gì)
3. [Mô-men và chuyển động quay của bánh xe](#3-mô-men-và-chuyển-động-quay-của-bánh-xe)
4. [Động cơ: trễ bậc nhất và giới hạn mô-men](#4-động-cơ-trễ-bậc-nhất-và-giới-hạn-mô-men)
5. [Tỉ số trượt](#5-tỉ-số-trượt)
6. [Lực lốp: Magic Formula](#6-lực-lốp-magic-formula)
7. [Chuyển tải trọng](#7-chuyển-tải-trọng)
8. [Thân xe và lực cản](#8-thân-xe-và-lực-cản)
9. [Cách chia mô-men hiện tại](#9-cách-chia-mô-men-hiện-tại)
10. [MPC và vị trí của nó trong mô hình](#10-mpc-và-vị-trí-của-nó-trong-mô-hình)
11. [Những điểm cần sửa trong mô hình](#11-những-điểm-cần-sửa-trong-mô-hình)
12. [Đính chính so với buổi giảng](#12-đính-chính-so-với-buổi-giảng)
13. [Câu hỏi tự kiểm tra](#13-câu-hỏi-tự-kiểm-tra)

---

## 1. Dự án giải bài toán gì

Xe có hai động cơ điện: một kéo cầu trước, một kéo cầu sau. Ở mỗi thời điểm, bộ điều khiển phải quyết định mỗi động cơ gánh bao nhiêu mô-men.

Ví dụ xe cần tổng 1000 N·m. Có thể chia 1000/0, 700/300 hay 500/500. Xe tăng tốc gần như giống nhau, nhưng điện tiêu hao khác nhau, vì một phần tổn hao động cơ tăng theo bình phương mô-men:

- Chia 1000/0: $1000^2 + 0^2 = 1\,000\,000$
- Chia 500/500: $500^2 + 500^2 = 500\,000$

(Đây là số minh họa cơ chế, chưa phải tổn hao thật.)

Chia đều không phải lúc nào cũng tốt nhất. Động cơ còn tổn hao theo tốc độ quay, mỗi động cơ có giới hạn riêng, và trên đường trơn bánh có thể quay trượt. Cách chia tốt nhất thay đổi theo tình huống, nên cần một thuật toán quyết định liên tục. Đề bài yêu cầu dùng MPC (điều khiển dự báo mô hình).

## 2. Mô hình Simulink làm gì

`o to.slx` là một chiếc xe ảo chạy theo **chu trình lái**: bảng tốc độ yêu cầu theo thời gian. Mô hình đang dùng chu trình HWFET (lái đường cao tốc của EPA, Mỹ): dài 765 s, khoảng 16 km, tốc độ tối đa khoảng 96 km/h. Đề bài yêu cầu đánh giá trên WLTP Class 3 và HWFET.

Mô hình có bốn khối lớn nối thành vòng kín:

| Khối | Tên trong model | Việc làm |
|---|---|---|
| Chu trình lái | `Drive Cycle Source` | Cho tốc độ yêu cầu $V_\text{ref}$ |
| Tài xế ảo | `Velocity control` | Tính mô-men tổng $T^*$ để bám $V_\text{ref}$ |
| Chia mô-men | `Energy Management & Motion Control Strategy` | Chia $T^*$ cho hai cầu |
| Xe ảo | `Vehicle Dynamics Model` | Bánh xe, lốp, thân xe, pin |

Khối `Scope` ghi kết quả. Bước thời gian cố định là `Sim.Ts = 0,002 s`, thời gian dừng trong cài đặt model là 765 s, nên vòng lặp chạy khoảng 382 500 lần.

### Tài xế ảo tính $T^*$ thế nào

Lực kéo yêu cầu là tổng của ba phần (đọc từ cấu trúc khối trong model):

1. Nhìn trước (feedforward): khối lượng tương đương nhân gia tốc của kịch bản. Khối lượng tương đương là $M + (J_{w,f} + J_{w,r})/R^2 \approx 907$ kg.
2. Sửa sai (PI): theo chênh lệch $V_\text{ref} - V_x$. Hệ số P trong model là $1{,}4 \cdot 2 \cdot 0{,}8 \cdot 880 \approx 1971$ N/(m/s).
3. Bù lực cản lăn và cản gió.

Tổng lực bị giới hạn ở $(500 + 530)/0{,}302 \approx 3411$ N, rồi nhân $R$ để ra $T^*$.

Ví dụ: kịch bản muốn 5 m/s và đang tăng tốc 0,5 m/s², xe đang chạy 4,8 m/s. Nhìn trước $907 \cdot 0{,}5 \approx 454$ N, sửa sai (phần P) $1971 \cdot 0{,}2 \approx 394$ N, bù cản khoảng 128 N. Tổng khoảng 976 N, tức $T^* \approx 976 \cdot 0{,}302 \approx 295$ N·m.

### Bên trong xe ảo

| Bộ phận | Việc làm | Số liệu trong model |
|---|---|---|
| `Front Wheel`, `Rear Wheel` | Động cơ, phương trình quay, mô hình lốp | $T_\max$ = 500 / 530 N·m; $J_w$ = 1,24 / 1,26 kg·m² |
| `Vehicle Body1` | Lực cản, gia tốc, vận tốc | $M$ = 880 kg |
| `Vehicle Position1` | Quãng đường | |
| `Load Model1` | Tải đè xuống mỗi cầu | Tĩnh: 1808 N (trước), 2509 N (sau), tính cho một bánh |
| `Road friction coefficient1` | Hệ số bám $\mu$ theo quãng đường | Xem mục 6 |
| `Battery` | Dòng, điện áp, SOC | 110 cell nối tiếp × 47 nhánh song song |

Mô hình gộp bốn bánh thành hai (**mô hình xe đạp**): khối `Front Wheel` đại diện cầu trước, `Rear Wheel` đại diện cầu sau. Khi xe chạy thẳng, bánh trái và bánh phải làm việc như nhau nên gộp được.

## 3. Mô-men và chuyển động quay của bánh xe

Ở mỗi bánh có hai mô-men ngược chiều: động cơ vặn bánh quay tới với mô-men $T$, mặt đường níu mép bánh lại bằng lực $F_x$, tạo mô-men $R F_x$.

Ví dụ cầu trước: $T$ = 350 N·m, $F_x$ = 1000 N, $R$ = 0,302 m.

- Mô-men níu: $0{,}302 \cdot 1000 = 302$ N·m
- Phần dư: $350 - 302 = 48$ N·m
- Gia tốc góc: $48 / 1{,}24 \approx 38{,}7$ rad/s²

Nếu $F_x \approx 1159$ N thì $R F_x \approx 350$ N·m, hai phía cân nhau và bánh quay đều. $F_x$ lớn hơn nữa thì bánh quay chậm dần.

$$
J_{w,i}\,\dot{\omega}_i = T_i - R\,F_{x,i}, \qquad i \in \{f, r\}
$$

$J_w$ là **mô-men quán tính** của bánh: độ "ì" chống lại việc thay đổi tốc độ quay. Trong model, phương trình này là khối `Integrator` trong mỗi khối bánh xe.

Lực $F_x$ níu bánh cũng chính là lực đẩy xe đi tới: lốp đẩy đường ra sau, đường đẩy xe ra trước.

## 4. Động cơ: trễ bậc nhất và giới hạn mô-men

Mô-men động cơ điện tỉ lệ với dòng điện, mà dòng trong cuộn dây không tăng tức thì. Vì thế mô-men thật đuổi theo lệnh chứ không nhảy ngay tới lệnh.

Ví dụ lệnh nhảy từ 0 lên 200 N·m, với $\tau$ = 0,01 s:

| Thời gian | Mô-men thật | % lệnh |
|---|---|---|
| 0,01 s | 126 N·m | 63% |
| 0,02 s | 173 N·m | 86% |
| 0,03 s | 190 N·m | 95% |
| 0,05 s | 199 N·m | gần 100% |

$$
\tau\,\dot{T}_i = T_i^* - T_i
\quad\Leftrightarrow\quad
T_i = \frac{1}{\tau s + 1}\,T_i^*,
\qquad |T_i| \le T_{i,\max}
$$

$\tau$ là **hằng số thời gian**: sau $\tau$ giây, mô-men đạt 63% lệnh. Trong model là khối `Transfer Fcn` (mẫu số `[Motor.tau 1]`) và khối `Torque limit`.

So với chu trình 765 s, độ trễ 0,01 s rất nhỏ. Nhưng một bước mô phỏng là 0,002 s, nên phải mất 5 bước động cơ mới đạt 63% lệnh. Với các hiện tượng nhanh như bánh bắt đầu quay trượt, độ trễ này vẫn có ảnh hưởng.

## 5. Tỉ số trượt

Lốp cao su phải bị xoắn và nhích nhẹ trên mặt đường thì mới tạo được lực. Không trượt chút nào thì lực đẩy bằng 0.

Độ trượt đo bằng cách so tốc độ mép bánh $R\omega$ với tốc độ xe $V_x$. Ví dụ $V_x$ = 10 m/s, $\omega$ = 34 rad/s:

- $R\omega = 0{,}302 \cdot 34 \approx 10{,}27$ m/s
- $\lambda = (10{,}27 - 10)/10{,}27 \approx 0{,}026$, tức trượt 2,6%

$$
\lambda_i = \frac{R\,\omega_i - V_x}{\max\left(R\,\omega_i,\; V_x,\; \varepsilon\right)},
\qquad -1 \le \lambda_i \le 1
$$

| Tình huống | $\lambda$ |
|---|---|
| Lăn tự do | 0 |
| Đang kéo | dương |
| Đang phanh | âm |
| Xe đứng yên, bánh quay tít | 1 |
| Phanh gấp, bánh bó cứng | −1 |

$\varepsilon$ = 0,05 tránh chia cho 0 khi xe và bánh cùng đứng yên. Trong model, phép tính nằm ở khối `Slip ratio calculation`.

## 6. Lực lốp: Magic Formula

Lực lốp tăng nhanh khi trượt ít, đạt đỉnh, rồi giảm khi trượt quá mức. Công thức Pacejka (Magic Formula) mô tả đường cong này. Pacejka xây dựng nó bằng cách khớp với số đo lốp thật, chứ không suy ra từ định luật vật lý.

$$
F_{x,i} = \mu\,F_{z,i}\,D\,\sin\!\Big(C \arctan\big(B\lambda_i - E\,(B\lambda_i - \arctan B\lambda_i)\big)\Big)
$$

Thông số trong model: $B$ = 10, $C$ = 1,9, $D$ = 1, $E$ = 0,97. Với tải 1808 N (cầu trước, tính cho một bánh):

| $\lambda$ | $F_x$ khi $\mu$ = 0,8 | $F_x$ khi $\mu$ = 0,25 |
|---|---|---|
| 1% | 271 N | 85 N |
| 2,6% | 659 N | 206 N |
| 5% | 1064 N | 332 N |
| 10% | 1382 N | 432 N |
| 18% (đỉnh) | 1446 N | 452 N |
| 50% | 1387 N | 434 N |
| 100% | 1322 N | 413 N |

Đỉnh luôn bằng $\mu F_z$ (vì $D$ = 1). $\mu F_z D$ quyết định độ cao đỉnh, còn $B$, $C$, $E$ chỉ quyết định dáng cong.

Hệ số bám $\mu$ trong model đổi theo vị trí $X$ của xe:

| Quãng đường | $\mu$ |
|---|---|
| 0–50 m | 0,8 |
| 50–100 m | 0,25 (đường trơn) |
| 100–1000 m | 0,8 |
| 1000–1200 m | 0,6 |
| Sau 1200 m | 0,8 |

Ghép với mục 3 thành vòng tự cân bằng: $\omega$ tăng làm $\lambda$ tăng, $F_x$ tăng, mô-men níu tăng, $\omega$ tăng chậm lại. Bánh chỉ quay trượt khi $T$ vượt quá $R$ nhân đỉnh $F_x$.

## 7. Chuyển tải trọng

Khi tăng tốc, quán tính kéo trọng tâm ra sau nên cầu sau đè mạnh hơn, cầu trước nhẹ đi. Khi phanh thì ngược lại.

Ví dụ tăng tốc 2 m/s²:

- Lực quán tính: $880 \cdot 2 = 1760$ N, đặt ở độ cao $h_g$ = 0,46 m
- Mô-men lật: $1760 \cdot 0{,}46 \approx 810$ N·m
- Tải dời đi: $810 / 1{,}7 \approx 476$ N cho cả cầu, tức 238 N cho mỗi bánh

| | Đứng yên | Tăng tốc 2 m/s² |
|---|---|---|
| Mỗi bánh trước | 1808 N | 1570 N |
| Mỗi bánh sau | 2509 N | 2747 N |

$$
F_{z,f} = N_f - \frac{M h_g}{2l}\,a_x, \qquad
F_{z,r} = N_r + \frac{M h_g}{2l}\,a_x
$$

$$
N_f = \frac{M}{2}\,g\,\frac{l_r}{l}, \qquad N_r = \frac{M}{2}\,g\,\frac{l_f}{l}
$$

Lúc đứng yên, bánh sau đã nặng hơn vì trọng tâm gần cầu sau hơn ($l_r$ = 0,712 m so với $l_f$ = 0,988 m). Khối `Load Model1` dùng khối `Memory` để lấy gia tốc của bước trước, tránh vòng tính khép kín trong cùng một bước.

## 8. Thân xe và lực cản

$$
M\,\dot{V}_x = F_{x,f} + F_{x,r} - \mu_0 M g - \tfrac{1}{2}\rho\,C_d\,A\,V_x^2
$$

- Cản lăn: $0{,}0128 \cdot 880 \cdot 9{,}81 \approx 110$ N, gần như không đổi. Khối `Switch` trong `Driving resistance` tắt cản lăn khi $|V_x| \le 10^{-5}$ m/s.
- Cản gió: $\tfrac{1}{2} \cdot 1{,}205 \cdot 0{,}48 \cdot 2{,}4 \cdot V_x^2 \approx 0{,}694\,V_x^2$

| Tốc độ | Cản lăn | Cản gió | Tổng |
|---|---|---|---|
| 5 m/s (18 km/h) | 110 N | 17 N | 127 N |
| 15 m/s (54 km/h) | 110 N | 156 N | 266 N |
| 25 m/s (90 km/h) | 110 N | 434 N | 544 N |

Hai lực cản bằng nhau ở khoảng 12,6 m/s (45 km/h). HWFET có tốc độ trung bình khoảng 78 km/h, nên cản gió chiếm phần lớn.

## 9. Cách chia mô-men hiện tại

Khối chia mô-men chỉ có hai phép nhân cố định: $T_f^* = 0{,}7\,T^*$, $T_r^* = 0{,}3\,T^*$ (`tdis_F`, `tdis_R` trong `main.m`).

Ví dụ tăng tốc mạnh với $T^*$ = 900 N·m: cầu trước được giao 630 N·m nhưng bị cắt còn 500, cầu sau chỉ được 270 N·m dù chịu được 530. Tổng thực tế 770 N·m, thiếu 130. Chia 450/450 thì đủ.

Ngoài ra, cầu sau vốn đè mạnh hơn và còn được dồn tải khi tăng tốc, nên bám đường tốt hơn. Giao 70% cho cầu trước làm bánh trước dễ quay trượt trên đường trơn.

## 10. MPC và vị trí của nó trong mô hình

MPC lặp lại bốn việc ở mỗi chu kỳ:

1. Dự báo một đoạn phía trước bằng mô hình xe (đoạn này gọi là **tầm dự báo**).
2. Tính thử nhiều kế hoạch chia mô-men.
3. Chọn kế hoạch tốn ít điện nhất mà không vi phạm giới hạn.
4. Chỉ áp dụng bước đầu tiên, rồi dự báo lại từ đầu ở chu kỳ sau.

Trong mô hình này, MPC sẽ thay hai phép nhân 0,7 và 0,3:

- Biến quyết định: phần mô-men cho cầu trước (cầu sau nhận phần còn lại, $T_f + T_r = T^*$).
- Mục tiêu: tổng tổn hao hai động cơ nhỏ nhất.
- Ràng buộc: $|T_f| \le 500$, $|T_r| \le 530$ N·m; $|\lambda|$ dưới một ngưỡng an toàn thấp hơn đỉnh lốp.

Với mô hình tổn hao hiện tại (`calc_efficiency`), mỗi động cơ hao $k_c T^2 + k_h \omega + k_{ed}\,\omega^2 + k_w\,\omega^3$. Hai cầu quay gần cùng tốc độ (chỉ chênh theo độ trượt), nên phần theo tốc độ gần như không đổi dù chia thế nào. Phần $k_c T^2$ nhỏ nhất khi chia đều. Ví dụ $T^*$ = 300 N·m: chia 70/30 hao $0{,}08\,(210^2 + 90^2) \approx 4176$ W, chia 50/50 hao 3600 W.

Vì hai động cơ đang dùng chung một bộ hệ số, đáp án tối ưu luôn gần 50/50 (trừ khi chạm giới hạn), không cần MPC. Muốn MPC có việc để làm, mô hình cần phân biệt hai động cơ (mỗi động cơ một bộ hệ số hoặc một bản đồ hiệu suất) và đưa giới hạn trượt vào bài toán.

Mức lợi của MPC thường khiêm tốn. Trong danh sách bài nộp của đề bài ([`submissions.md`](../submissions.md)), nhóm Arizona State University báo cáo giảm 1,07% tiêu thụ SOC so với phương pháp tối ưu Hamiltonian.

## 11. Những điểm cần sửa trong mô hình

1. **Tải trọng chỉ bằng tải một bánh.** `Vehicle.Nf = (M/2)·g·lr/l` và hệ số $M h_g/(2l)$ cho tải một bánh, nhưng mỗi khối bánh xe nhận mô-men cả cầu và $F_x$ được cộng thẳng vào thân xe. Lực bám tối đa vì thế chỉ bằng một nửa thực tế: trên đường $\mu$ = 0,25, xe chỉ tăng tốc được khoảng 1,2 m/s² thay vì khoảng 2,4 m/s². Có hai cách sửa tương đương:
   - Cách 1 (gọn hơn): mỗi khối bánh đại diện cả cầu. Bỏ hệ số $\tfrac{1}{2}$ trong $N_f$, $N_r$ và trong khối chuyển tải, đồng thời nhân đôi $J_w$.
   - Cách 2: mỗi khối bánh đại diện một bánh. Giữ tải một bánh, đưa vào mỗi khối một nửa mô-men cầu ($T_i/2$, giới hạn cũng chia đôi), giữ $J_w$ một bánh, rồi nhân đôi $F_x$ trước khi đưa vào thân xe và nhân đôi công suất trước khi đưa vào pin. Cách này phải sửa nhiều chỗ hơn nên dễ sót.
2. **Dấu tổn hao động cơ.** `calc_efficiency` đổi dấu tổn hao theo `ax ≥ 0`. Đúng ra phải theo dấu của $T\omega$ (động cơ đang kéo hay đang tái sinh). Khi xe giảm tốc mà động cơ vẫn kéo, năng lượng tính ra bị sai.
3. **Lốp khi xe gần đứng yên.** Hàm `lop` trả $F_x$ dương khi $|V| < 0{,}05$ m/s, không xét chiều quay của bánh.
4. **Biến `Q_init` chưa được khai báo.** Bộ tích phân điện tích của pin dùng điều kiện đầu `Q_init*3600`, nhưng `main.m` không định nghĩa `Q_init`. Nếu model vẫn chạy được, nghĩa là biến này đang có sẵn trong workspace từ lần chạy khác. Cần khai báo rõ trong `main.m`, ví dụ theo `Bat.CapInit`.
5. **`sim_result_plot.m` không khớp model.** Script gọi các biến như `DWPT_power`, `Fx_FL`, `delta_f`, `Pos_Y` mà model không có. Cần viết lại theo các biến thật trong khối `Scope` (`Vx`, `Vx_ref`, `T_F`, `T_R`, `Fx_F`, `Fx_R`, `w_F`, `w_R`, `lambda_F`, `lambda_R`, `W_in`, `SOC`…).
6. **`Sim.Tsim = 120` không được dùng.** Thời gian dừng mô phỏng đặt cứng 765 s trong cài đặt model.

## 12. Đính chính so với buổi giảng

| Chỗ đã nói | Sửa lại |
|---|---|
| Mô hình chạy 120 s, khoảng 60 000 vòng lặp | Chạy 765 s (theo HWFET), khoảng 382 500 vòng lặp |
| Hai cách sửa tải trọng "cho kết quả giống nhau", cách 2 chỉ cần nhân đôi $F_x$ | Chỉ nhân đôi $F_x$ thì phương trình quay bánh sai. Cách 2 phải đưa vào mỗi bánh một nửa mô-men cầu, dùng $J_w$ một bánh và nhân đôi công suất vào pin (mục 11) |
| Hệ số bám đổi "bằng các công tắc cài sẵn" | Đổi theo quãng đường, bảng ở mục 6 |
| Mô phỏng bắt đầu ở SOC khoảng 49% | Không chắc chắn: SOC đầu phụ thuộc `Q_init`, biến này chưa được khai báo (mục 11) |
| "Hai cầu luôn quay cùng tốc độ với xe" | Gần cùng tốc độ, chênh nhau theo độ trượt của từng cầu |

## 13. Câu hỏi tự kiểm tra

**1. Vì sao lốp phải trượt một chút mới đẩy được xe?**

Lốp cao su không bám cứng như bánh răng. Nó phải xoắn và nhích nhẹ trên mặt đường mới tạo được lực. Không trượt thì lực đẩy bằng 0.

**2. Động cơ vặn 350 N·m, đường níu 1159 N, $R$ = 0,302 m. Bánh quay thế nào?**

$0{,}302 \cdot 1159 \approx 350$ N·m, bằng mô-men động cơ, nên bánh quay đều.

**3. Vì sao chia 70/30 cho cầu trước bất lợi trên đường trơn?**

Lực lốp tối đa là $\mu F_z$. Cầu sau đè mạnh hơn (trọng tâm gần cầu sau, tải dồn về sau khi tăng tốc). Đường trơn hạ mức tối đa xuống, nên cầu trước nhẹ hơn mà gánh 70% sẽ quay trượt trước, trong khi cầu sau còn dư sức.
