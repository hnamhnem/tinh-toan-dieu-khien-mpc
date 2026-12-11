# Bản dịch & Tài liệu kỹ thuật đầy đủ: Mô phỏng toàn xe để lựa chọn hệ truyền động điện hóa

- **Tên gốc (MathWorks):** *Full Vehicle Simulation for Electrified Powertrain Selection* ([Trang video MathWorks](https://www.mathworks.com/videos/full-vehicle-simulation-for-electrified-powertrain-selection--1558699980124.html))
- **Tài liệu slide trình chiếu chính thức (PDF, 38 trang):** *Full Vehicle Simulation for Electrified Powertrain Selection* ([Tải slide PDF từ MathWorks](https://www.mathworks.com/content/dam/mathworks/mathworks-dot-com/company/events/conferences/automotive-conference-stuttgart/2019/proceedings/full-vehicle-simulation-for-electrified-powertrain-selection.pdf))
- **Diễn giả / Tác giả:** **Eva Pelster** — Application Engineer, MathWorks (`Eva.Pelster@mathworks.com`)
- **Sự kiện & Ngày ghi hình:** MathWorks Automotive Conference (Stuttgart Proceedings), ngày **11/04/2019**
- **Thời lượng video:** `27:07`
- **Sản phẩm liên quan:** *Powertrain Blockset*, *Vehicle Dynamics Blockset*, *Model-Based Calibration Toolbox*, *Simulink*, *GT-POWER / GT-SUITE*
- **Ghi chú nguồn dữ liệu:** Video trên trang MathWorks không cung cấp phụ đề đóng (CC) hay bản *Transcript* lời thoại tách rời (cũng không có bản mirror có phụ đề trên YouTube). Do đó, tài liệu tiếng Việt này chuyển ngữ **đầy đủ phần mô tả chính thức của video** và **toàn bộ nội dung kỹ thuật từ bộ slide trình chiếu gốc 38 trang (đánh số Slide 1–41, bỏ qua số 6, 16, 33 trong bản PDF chính thức)** của diễn giả Eva Pelster.

---

## Mô tả chính thức của video (MathWorks)

Các mô hình mô phỏng toàn xe (*full vehicle simulation models*) là cần thiết để đánh giá các chỉ tiêu như mức tiêu thụ nhiên liệu (*fuel economy*) và hiệu năng tăng tốc (*performance*) cho từng phương án kiến trúc hệ truyền động ứng viên. Trong thực tế, việc này thường đòi hỏi tích hợp các mô hình từ nhiều nhóm kỹ sư khác nhau vào một mô phỏng cấp hệ thống (*system-level simulation*) thống nhất. Việc tích hợp các hệ thống con này cùng nhiều mô hình hoặc mã nguồn bộ điều khiển trong một môi trường kiểm thử vòng kín (*closed-loop testing environment*) là một thách thức lớn. Trong bài trình bày này, bạn sẽ tìm hiểu cách sử dụng các công cụ mô hình hóa ô tô và nền tảng tích hợp mô phỏng của MathWorks cho các bài toán nghiên cứu lựa chọn hệ truyền động điện hóa (*powertrain selection studies*).

---

## Phần 1: Các điểm cốt lõi & Mục tiêu bài toán (Slides 1–3)

### Slide 1–2: Các điểm chính (*Key Points*)
1. **Mô phỏng toàn xe phục vụ nghiên cứu đánh đổi (*trade-off studies*):** Đánh giá đồng thời nhiều kiến trúc hybrid song song một mô-tơ điện (**P0, P1, P2, P3, P4**) so với xe động cơ đốt trong truyền thống (**Conventional**) trên mặt phẳng đánh đổi giữa **Mức tiêu thụ nhiên liệu kết hợp (`Combined Fuel Economy [L/100km]`)** và **Thời gian tăng tốc `0–100 km/h [s]`**.
2. **Giá trị của biểu đồ Pareto trong bài trình bày:**
   - **Xe truyền thống (Conventional):** ~`12,45 s` (`0–100 km/h`), ~`5,78 L/100km`
   - **HEV P0:** ~`10,75 s`, ~`5,35 L/100km`
   - **HEV P1:** ~`9,25 s`, ~`5,29 L/100km`
   - **HEV P2:** ~`9,23 s`, ~`5,32 L/100km`
   - **HEV P3:** ~`9,98 s`, ~`5,03 L/100km`
   - **HEV P4:** ~`9,51 s`, ~`5,07 L/100km`
3. **Trụ cột kỹ thuật:** Kết hợp thư viện chuyên dụng (*Powertrain Blockset*, *GT-POWER*), quản lý biến thể cấu hình (*Vehicle Configuration*), kiểm soát cân bằng năng lượng công bằng bằng thuật toán tối ưu **ECMS**, và năng lực chạy nhanh hơn thời gian thực.

---

## Phần 2: Bối cảnh — Tại sao cần mô phỏng toàn xe và vai trò của Simulink? (Slides 4–5)

### Slide 4: Định nghĩa Mô phỏng toàn xe (*Full Vehicle Simulation*)
- Một mô phỏng toàn xe cho bài toán lựa chọn hệ truyền động gồm sự kết hợp khép kín giữa **Mô hình đối tượng (Plant Model)** và **Thuật toán điều khiển vòng kín (Closed-loop Control Algorithms)**.
- **Phạm vi mô hình hóa:** Tập trung vào các bài toán hệ thống (tiêu thụ nhiên liệu, tăng tốc, phân phối năng lượng); các chi tiết ở tầng phần mềm sản xuất (*production code*) như chẩn đoán lỗi **OBD** hay định thời tác vụ vi điều khiển (*timing*) nằm ngoài phạm vi khảo sát ở bước này.
- **Cân bằng giữa Độ chính xác và Tốc độ (*Right balance of accuracy / speed*):** Mô hình cần đủ chính xác cho tiêu chuẩn đánh giá hệ thống nhưng phải chạy **nhanh hơn rất nhiều so với thời gian thực (*much faster than real-time*)** để quét được nhiều kiến trúc và nhiều chu trình lái.

### Slide 5: Simulink là Nền tảng Tích hợp Mô phỏng (*Simulation Integration Platform*)
- Hệ sinh thái kỹ thuật ô tô mang tính **không đồng nhất (*heterogeneous modeling environment*)**: các nhóm khác nhau phát triển hệ thống con bằng nhiều công cụ bên thứ ba như **S-function**, **FMU/FMI**, **Modelica**, **GT-POWER**, **Delft-Tyre**, mã **C++**, **IPG Automotive**, **ROS**...
- **Simulink** đóng vai trò nền tảng trung tâm tích hợp các mô hình đó nhờ 5 năng lực trụ cột:
  1. **Quản lý dữ liệu (*Data Management*)**
  2. **Công nghệ bộ giải (*Solver Technology*)**
  3. **Cấu hình phương tiện (*Vehicle Configuration*)**
  4. **Kịch bản đa tác nhân (*Multi-actor Scenarios*)**
  5. **Trực quan hóa kết quả (*Visualization*)**

---

## Phần 3: Bài toán nghiên cứu tình huống — Kiến trúc HEV P0 đến P4 (Slides 7–9)

### Slide 7: So sánh 5 cấu hình Hybrid song song một mô-tơ (*Single-Motor Parallel Hybrids*)
Bài nghiên cứu đặt ra câu hỏi: Cùng một nền tảng động cơ xăng 1.5L và các thành phần tương đương, việc **đặt máy điện tại vị trí nào dọc theo hệ truyền động** sẽ mang lại sự cân bằng tốt nhất?
- **Conventional:** Xe dẫn động hoàn toàn bằng động cơ đốt trong (mốc đối chuẩn).
- **HEV P0:** Máy phát – khởi động dẫn động bằng dây đai (*belt-starter/generator*), đặt phía trước động cơ đốt trong (công suất giới hạn do truyền động đai, ở bài nghiên cứu dùng mô-tơ `10 kW`).
- **HEV P1:** Máy điện gắn đồng trục trực tiếp lên trục khuỷu động cơ đốt trong (không tách rời khỏi động cơ khi phanh tái sinh).
- **HEV P2:** Máy điện đặt sau ly hợp ngắt động cơ (**P2 Clutch**) và trước hộp số (cho phép tách hoàn toàn động cơ đốt trong khi chạy thuần điện hoặc phanh tái sinh).
- **HEV P3:** Máy điện đặt tại đầu ra hộp số / vi sai cầu trước (*transmission output / front axle differential*).
- **HEV P4:** Máy điện đặt tại cầu sau (*rear axle e-axle*), tạo thành hệ dẫn động 4 bánh toàn thời gian **AWD** kết hợp cầu trước chạy động cơ đốt trong và cầu sau chạy điện.

### Slide 8: Phát biểu bài toán tối ưu & các ràng buộc đánh giá
- **Mục tiêu kép:**
  1. Tối ưu mức tiêu thụ nhiên liệu (**L/100km**) trên các chu trình **City (FTP75)**, **Highway (HWFET)** và **US06**.
  2. Tối ưu hiệu năng tăng tốc (**$t_{0\text{–}100\,\text{km/h}}$** khi đạp hết ga — *Wide Open Throttle / WOT*).
- **Các ràng buộc kỹ thuật bắt buộc:**
  - Tuân thủ giới hạn vật lý của cơ cấu chấp hành (mô-tơ điện và động cơ đốt trong).
  - Bám sát biên dạng vận tốc của chu trình lái mục tiêu trong dung sai $\pm 3{,}2\text{ km/h}$ ($\pm 2\text{ mph}$).
  - Trạng thái sạc pin nằm trong dải vận hành cho phép: $\text{SOC} \in [\text{SOC}_{\text{low}}, \text{SOC}_{\text{high}}]$.
  - **Cân bằng năng lượng (Charge-sustaining / Charge-neutral):** $|\text{SOC}_{\text{final}} - \text{SOC}_{\text{init}}| < \text{tol}$ (trong bài nghiên cứu yêu cầu $\Delta\text{SOC} \le 1\%$), đòi hỏi phải **lặp hiệu chỉnh tham số bộ điều khiển giám sát (*supervisory control parameter*)** cho từng kiến trúc $P_i$ và từng chu trình lái để việc so sánh tiêu thụ nhiên liệu được công bằng tuyệt đối.

---

## Phần 4: Công cụ sử dụng — Powertrain Blockset (Slides 10–19)

### Slides 10–12: Mục tiêu & Thư viện khối của Powertrain Blockset
- **Triết lý thiết kế:** *"Hạ thấp rào cản gia nhập Thiết kế dựa trên mô hình (Lower the barrier to entry for Model-Based Design)"* bằng cách cung cấp:
  - Điểm khởi đầu chất lượng cao cho cả mô hình đối tượng (*plant*) và bộ điều khiển (*controller*).
  - Hệ thống mô hình **mở hoàn toàn và có tài liệu đầy đủ** (*open & documented models* — không phải hộp đen).
  - Tốc độ mô phỏng **cực nhanh** và **sẵn sàng cho HIL** (*very fast-running & HIL-ready*).
- **Các nhóm thư viện khối chính (`autolib`):**
  1. *Energy Storage & Auxiliary Drive* (lưu trữ năng lượng và dẫn động phụ trợ)
  2. *Drivetrain* (hệ truyền lực)
  3. *Propulsion* (cụm tạo lực đẩy: động cơ đốt trong, máy điện)
  4. *Transmission* (hộp số)
  5. *Vehicle Dynamics* (động lực học xe)
  6. *Vehicle Scenario Builder* (tạo chu trình lái và môi trường kịch bản)

### Slides 13, 18–19: Các ứng dụng tham chiếu dựng sẵn (*Shipping Reference Applications*) & Tính năng mới
- **Mô hình toàn xe hoàn chỉnh (*Full Vehicle Models*):**
  - Xe truyền thống (*Conventional Vehicle*)
  - HEV đa chế độ P1/P3 (*Multimode HEV*, ví dụ tham chiếu như Hybrid Honda Accord — phát hành từ **R2016b**)
  - HEV chia công suất đầu vào (*Input Power-Split HEV*, ví dụ tham chiếu như Toyota Prius / Lexus / Ford Escape — **R2017b**)
  - HEV song song P2 (*P2 HEV*, ví dụ tham chiếu như Nissan Pathfinder / Hyundai Sonata / Kia Optima — **R2018b**)
  - Xe thuần điện (*Pure EV*, ví dụ tham chiếu như Nissan Leaf / Tesla Roadster / Chevy Bolt — **R2016b**)
- **Bệ thử động cơ ảo (*Virtual Engine Dynamometers*):** cho động cơ đánh lửa cưỡng bức (**SI**) và động cơ nén cháy (**CI**).
- **Tính năng nhập dữ liệu thử nghiệm động cơ (R2018b):** Nhập trực tiếp bảng dữ liệu thực nghiệm (như `SIEngineData.xlsx`) để tự động tham số hóa khối động cơ ánh xạ (*Mapped SI Engine*).
- **Tính năng Hạch toán & Báo cáo Năng lượng (R2019a):** Sử dụng API `autoblks.pwr.PlantInfo('HevIpsReferenceApplication')`, cùng các phương thức `.run`, `.dispSysSummary`, `.dispSignalSummary`, xuất báo cáo Excel, vẽ *Efficiency Histogram* (biểu đồ phân bố hiệu suất) và xem trên *Simulation Data Inspector* (SDI).

---

## Phần 5: Xây dựng Mô hình Đối tượng (Plant Model) & Điều khiển ECMS (Slides 20–30)

### Slides 20–24: Kế thừa từ EcoCAR & Quản lý biến thể P0–P4
- Nghiên cứu tái sử dụng và mở rộng mô hình kiến trúc từ cuộc thi **EcoCAR Mobility Challenge** (quy tụ 12 trường đại học Bắc Mỹ, được tài trợ bởi Bộ Năng lượng Mỹ DOE, General Motors, MathWorks và Phòng thí nghiệm Quốc gia Argonne).
- Mô hình cấp hệ thống sử dụng cơ chế **Variant Subsystem / Configuration** điều khiển qua biến `Powertrain Mode`, cho phép chuyển đổi tức thì giữa **Conventional** và **HEV P0, P1, P2, P3, P4** (`DrivetrainCon`, `DrivetrainHevP0` … `DrivetrainHevP4`) ngay trên cùng một khung kiểm thử vòng kín.

### Slides 25–28: Các hệ thống con của Plant Model
1. **Cụm động cơ (*Engine Subsystem*):**
   - Động cơ xăng **1.5L** được chuyển đổi từ mô hình vật lý chi tiết 1D trong **GT-POWER (`GT-SUITE v2019`)** thông qua ứng dụng tham chiếu *Engine Dynamometer Reference Application*.
   - Mục đích: Chuyển mô hình định hướng thiết kế chi tiết (*detailed design-oriented*) thành mô hình **bảng tra 2 chiều (2-D lookup tables)** định hướng điều khiển tốc độ cao (*fast controls-oriented Mapped Engine*).
2. **Hệ thống điện (*Electrical Subsystem*):**
   - Bộ pin Lithium-Ion **650 V** kết hợp bộ biến đổi **DC-DC Converter**.
   - Máy điện công suất **30 kW** cho các cấu hình P1, P2, P3, P4; riêng cấu hình **P0** dùng máy điện công suất nhỏ hơn là **10 kW** do giới hạn truyền mô-men qua dây đai.
3. **Hệ truyền lực (*Driveline Subsystem*):**
   - Lựa chọn biến thể tương ứng `0..4`: Ví dụ ở kiến trúc **HEV P4**, cầu trước dùng hộp số tự động biến mô thủy lực (*Torque Converter Automatic Transmission*), cầu sau ghép vi sai cầu P4 (*P4 Diff*) tạo thành hệ dẫn động bốn bánh (**All Wheel Drive — AWD**).

### Slides 29–30: Bộ điều khiển giám sát (*Hybrid Control Module*) & Chiến lược ECMS
- **Các hàm chức năng chính trong `Hybrid Control Module`:**
  - Chuyển đổi tín hiệu bàn đạp ga (*Accel Pedal*) thành yêu cầu mô-men kéo tại bánh xe (*Traction Wheel Torque Request*).
  - Phanh tái sinh nối tiếp (*Series Regenerative Braking*).
  - Quản lý năng lượng (*Energy Management*) bằng chiến lược **ECMS (*Equivalent Consumption Minimization Strategy*)** — xây dựng dựa trên hợp tác nghiên cứu với **TS. Simona Onori** (Đại học Stanford; sách tham khảo chuyên khảo Springer, ISBN `9781447167792`).
- **Công thức mục tiêu tức thời của ECMS:**
  $$\min P_{\text{equivalent}}(t) = P_{\text{fuel}}(t) + s(t) \cdot P_{\text{battery}}(t)$$
  Trong đó **$s(t)$ là hệ số tương đương (*equivalence factor*)**:
  - **Ở chế độ kéo (*Drive Mode*):** $s(t)$ quy đổi điện năng xả từ pin thành lượng nhiên liệu tương đương mà động cơ phải đốt sau này để sạc bù lại cho pin.
  - **Ở chế độ phanh tái sinh (*Regen Mode*):** $s(t)$ đại diện cho lượng nhiên liệu tương đương tiết kiệm được nhờ phần năng lượng thu hồi về pin để sử dụng trong tương lai.

---

## Phần 6: Phương pháp luận, Kết quả so sánh P0–P4 & Bước tiếp theo (Slides 32–41)

### Slides 32, 34–35: Quy trình thí nghiệm & Tiêu chuẩn công bằng
1. Tạo mô hình động cơ bảng tra nhanh cho *Powertrain Blockset* từ dữ liệu chạy mô phỏng *GT-POWER*.
2. Với mỗi biến thể cấu hình $P_i \in \{\text{Conv}, P_0, P_1, P_2, P_3, P_4\}$, chạy lặp tinh chỉnh hệ số tương đương $s$ của ECMS để đảm bảo sai lệch trạng thái sạc cuối chu trình đạt chuẩn **cân bằng năng lượng ($\Delta\text{SOC} \le 1\%$)** trên cả 3 chu trình chuẩn:
   - Chu trình đô thị **City (FTP75)**
   - Chu trình cao tốc **Highway (HWFET)**
   - Chu trình hỗn hợp khắc nghiệt **US06**
3. Chạy kịch bản **đạp ga hết cỡ (Wide Open Throttle — WOT)** từ đứng yên để đo thời gian tăng tốc **`0–100 km/h`**.

### Slides 36–39: Kết quả định lượng chi tiết & Phân tích đánh đổi Pareto
- **Chu trình đô thị City (FTP75):** Xe truyền thống tiêu thụ ~`6,38 L/100km`; các biến thể HEV đạt ~`5,19 – 5,73 L/100km`.
- **Chu trình cao tốc Highway (HWFET):** Xe truyền thống tiêu thụ ~`5,04 L/100km`; các biến thể HEV đạt ~`4,84 – 4,91 L/100km` (chênh lệch hẹp hơn vì chạy ổn định tốc độ cao ít phanh tái sinh).
- **Chu trình khắc nghiệt US06:** Xe truyền thống tiêu thụ ~`8,17 L/100km`; các biến thể HEV đạt ~`6,53 – 7,28 L/100km`.
- **Biểu đồ kết hợp (55% City / 45% Highway) vs Thời gian tăng tốc `0–100 km/h` — Kết luận kỹ thuật rút ra từ ECMS:**
  - Việc sử dụng **ECMS** bảo đảm điều kiện tối ưu công bằng cho mọi kiến trúc thay vì bị thiên lệch bởi một bộ luật (*rule-based*) chỉ hiệu chỉnh tốt cho riêng một cấu hình.
  - **Quy luật vật lý quan trọng:** Khi đặt máy điện càng **gần bánh xe chủ động** (từ P0/P1/P2 tiến về P3/P4), hiệu quả **tiết kiệm nhiên liệu càng cao** (do ít tổn thất cơ khí qua hộp số khi thu hồi năng lượng phanh tái sinh). Tuy nhiên, đánh đổi lại là **khả năng tăng tốc chậm hơn** so với đặt trước hộp số (như P1/P2), vì máy điện bị mất **lợi thế khuếch đại mô-men cơ học qua các cấp số truyền** của hộp số.

### Slides 40–41: Các bước phát triển tiếp theo (*Next Steps*)
1. Mở rộng bài toán khảo sát sang **kiến trúc HEV 2 mô-tơ điện (2-motor HEVs)** với chiến lược **ECMS cải tiến (*modified ECMS*)**.
2. Tối ưu hóa đồng thời các tham số thiết kế phần cứng như **tỷ số truyền cầu cuối (*final drive ratio*)** và **dung lượng pin (*battery capacity*)**.
3. Nâng cao độ trung thực của mô hình ở các khía cạnh chuyên sâu: hệ thống **xử lý khí thải sau đốt (*aftertreatment*)**, độ êm dịu chuyển chế độ/lái (*drivability*).
4. Tiếp tục triển khai xuyên suốt **chu trình chữ V (*V-cycle*)**: mô hình hóa chi tiết hơn cho máy điện/pin, rồi chuyển sang giai đoạn hiệu chỉnh trên xe thật (*vehicle calibration*).
