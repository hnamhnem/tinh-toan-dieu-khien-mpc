# Bản dịch đầy đủ video: Mô hình hóa và mô phỏng hệ thống ô tô bằng Powertrain Blockset

- **Tên video (MathWorks):** *Model and Simulate Automotive Systems Using Powertrain Blockset* ([Trang MathWorks](https://www.mathworks.com/videos/model-and-simulate-automotive-systems-using-powertrain-blockset-1506349847101.html))
- **Bản chính thức trên YouTube:** *How to Model and Simulate Automotive Systems Using Powertrain Blockset* — Kênh **MATLAB** ([Xem trên YouTube](https://www.youtube.com/watch?v=O3loJ0OSRGI))
- **Diễn giả:** TS. **Mike Sasena** (Product Manager phụ trách các sản phẩm ô tô tại MathWorks, văn phòng Novi, Michigan)
- **Thời lượng:** 32 phút 19 giây (237 phân đoạn transcript, 31 chương)
- **Ghi chú biên tập:** Bản dịch được chuyển ngữ trực tiếp từ toàn bộ transcript gốc theo từng chương và từng mốc thời gian. Một số lỗi nhận diện giọng nói tự động (ASR) của YouTube ở các thuật ngữ kỹ thuật đã được hiệu đính chuẩn theo ngữ cảnh MATLAB/Simulink (ví dụ: *Mike Cecina* → **Mike Sasena**, *hill* → **HIL**, *dino* → **dyno**, *Nok limit* → **giới hạn kích nổ / knock limit**, *sim scape* → **Simscape**, *parson* → **parsim**, *USO six* → **US06**, *speed goat/code* → **Speedgoat**, *can cable* → **cáp CAN**).

---

## Tóm tắt nhanh nội dung chính

Video giới thiệu **Powertrain Blockset** thông qua **5 ứng dụng nổi bật ("Five Cool Things You Can Do With Powertrain Blockset")**:
1. **Thiết kế điều khiển và hiệu chỉnh động cơ (Engine Control Design & Calibration):** Dùng mô hình bệ thử động cơ ảo (*virtual engine dynamometer*) và *Stateflow* để tự động tạo bản đồ điều khiển (map), tiết kiệm thời gian trên bệ thử dyno và chuyển đổi mô hình CAE chi tiết thành mô hình bảng tra chạy nhanh hơn ~50 lần với sai số mức tiêu thụ nhiên liệu trong khoảng 0,5%.
2. **Nghiên cứu tối ưu hóa thiết kế & phân tích độ nhạy (Design Optimization & Sensitivity Analysis):** Nhờ mô phỏng nhanh hơn 50–100 lần so với thời gian thực, kỹ sư có thể chạy tối ưu hóa thông số điều khiển/tỷ số truyền trên laptop cá nhân (với *Simulink Design Optimization* + *Parallel Computing Toolbox*) và chạy Monte Carlo / biểu đồ Tornado để phân tích độ nhạy.
3. **Tích hợp mô hình đa miền bằng Simscape:** Kết hợp *Powertrain Blockset* (mạnh về mô hình thực nghiệm và khung xe hoàn chỉnh) với *Simscape* (mạnh về mô hình vật lý đa miền phi nhân quả), ví dụ thay thế hộp số/hệ dẫn động tùy chỉnh hoặc ghép thêm mạch làm mát chất lỏng – tản nhiệt động cơ.
4. **Thiết kế và kiểm chứng bộ điều khiển hệ thống con (Subsystem Control Design):** Kiểm chứng bộ điều khiển động cơ điện với mô hình PMSM phi tuyến có xét bão hòa từ thông (*flux-based PMSM*), phát hiện mất ổn định trên chu trình khắc nghiệt (US06) và khắc phục bằng *dynamic gain scheduling* cho bộ điều khiển PI trên trục dòng $I_d, I_q$.
5. **Kiểm thử Phần cứng trong vòng lặp (Hardware-in-the-Loop — HIL):** Tái sử dụng chính bộ mô hình xe đó xuyên suốt chu trình chữ V (*V-cycle*), nạp lên hệ thống thời gian thực Speedgoat (một máy giả lập ECU, một máy giả lập đối tượng xe) kết nối qua cáp CAN và tinh chỉnh trực tiếp qua *Simulink Real-Time Explorer*.

---

## Bản dịch chi tiết toàn bộ 31 chương

### Chương 1: Giới thiệu (`0:03 – 0:46`)
- **`0:03`** Xin chào buổi sáng mọi người, chào buổi chiều với các bạn ở múi giờ khác và chào buổi tối. Tôi tên là Mike Sasena, Quản lý sản phẩm cho một số sản phẩm lĩnh vực ô tô mà chúng tôi phát triển tại văn phòng MathWorks ở Novi, Michigan.
- **`0:12`** Hôm nay tôi sẽ chia sẻ với các bạn về **5 điều thú vị bạn có thể làm với Powertrain Blockset**.
- **`0:20`** Nhắc nhanh một chút: nếu bạn gặp sự cố kỹ thuật, hãy liên hệ với ban tổ chức qua cửa sổ chat trong WebEx. Nếu có câu hỏi kỹ thuật nào nảy sinh trong quá trình trình bày, hãy gõ vào mục Hỏi & Đáp (Q&A).
- **`0:39`** Vâng, nếu bạn không nhìn thấy slide hoặc gặp trục trặc về âm thanh, hãy dùng các cửa sổ chat đó. Nào, hãy bắt đầu!
- **`0:46`** Những gì bạn đang thấy ở đây là một trong các mô hình ứng dụng tham chiếu hoàn chỉnh cho xe (*vehicle reference applications*) từ...

### Chương 2: Mô phỏng chu trình lái FTP75 (`0:52 – 1:55`)
- **`0:52`** ...Powertrain Blockset. *(Lưu ý nếu bạn không nghe thấy âm thanh, hãy di chuột lên phía trên cùng màn hình.)*
- **`1:02`** Bạn có thể thấy mô phỏng đang chạy ở đây: chúng ta đang xem xét chu trình lái **FTP75**, đây là chu trình lái đô thị tại Mỹ.
- **`1:09`** Các con số tiêu thụ nhiên liệu mà bạn đang thấy: đây là loại mô phỏng bạn sẽ dùng để quan sát mức tiêu thụ nhiên liệu tức thời và xem xe vận hành như thế nào xuyên suốt một chu trình lái.
- **`1:18`** Nhưng điều chúng tôi làm — không hề có mánh khóe nào cả, tôi chỉ đang phát lại video ghi hình theo thời gian thực thực tế:
- **`1:25`** Đây là một chu trình lái dài **40 phút**, nhưng chúng tôi chạy xong chỉ trong khoảng **25 giây**. Điều đó có nghĩa là tốc độ mô phỏng nhanh hơn khoảng **100 lần so với thời gian thực**.
- **`1:33`** Đây chính là một trong những giá trị cốt lõi của Powertrain Blockset: mang lại các mô phỏng tiêu thụ nhiên liệu sát thực tế nhưng nhanh hơn rất nhiều lần so với thời gian thực.
- **`1:40`** Xuyên suốt bài thuyết trình hôm nay, chúng tôi sẽ cho bạn thấy khả năng thực hiện các mô phỏng tiêu thụ nhiên liệu nhanh hơn từ **50 đến thậm chí 100 lần** thời gian thực; cách bạn có thể khám phá và tùy chỉnh các ứng dụng tham chiếu dựng sẵn này;
- **`1:55`** và cách bạn có thể tái sử dụng các mô hình đó trong suốt toàn bộ chu trình phát triển. Vậy nội dung chương trình hôm nay sẽ bắt đầu với phần giới thiệu về sản phẩm...

### Chương 3: Nội dung chương trình (`2:04 – 3:36`)
- **`2:04`** ...để giúp bạn nắm được sản phẩm này ra đời khi nào, nó làm được gì, và những khía cạnh chính nào của sản phẩm mà bạn có thể quan tâm. Sau đó chúng ta sẽ đi qua 5 điều thú vị bạn có thể làm với nó.
- **`2:11`** Những điều thú vị đó gồm những gì? Đối với đội ngũ thiết kế động cơ và điều khiển muốn giảm thời gian thử nghiệm trên **HIL, dyno và xe thật**:
- **`2:19`** Đối với các nghiên cứu tối ưu hóa thiết kế (*design optimization studies*), đây là cách giúp bạn khảo sát một không gian tìm kiếm rộng hơn nhiều.
- **`2:28`** Ngoài ra còn có khả năng gắn thêm các mô hình **Simscape** để tích hợp các mô hình hệ thống con đa miền (*multi-domain subsystem models*) vào hệ thống xe mà Powertrain Blockset cung cấp.
- **`2:36`** Đối với thiết kế điều khiển hệ thống con (*subsystem control design*), bạn sẽ thấy cách kiểm chứng thuật toán điều khiển thông qua mô phỏng.
- **`2:45`** Và sau đó chúng ta có thể thực hiện kiểm thử **Hardware-in-the-Loop (HIL)** để kiểm chứng ảo các bộ điều khiển đó. Hy vọng bạn sẽ thích các nội dung này. Hãy bắt đầu với phần đầu tiên: phần giới thiệu.
- **`2:53`** Sản phẩm này được phát hành lần đầu trong phiên bản **R2016b**. Mục tiêu của chúng tôi là giúp các kỹ sư bắt tay vào việc nhanh chóng.
- **`3:01`** Khi trao đổi với nhiều nhóm kỹ sư, có nhóm đã có sẵn mô hình động cơ rất tốt nhưng lại thiếu phần mô hình xe còn lại để ghép vào; hoặc có nhóm phụ trách hộp số lại đang cần bộ điều khiển cho động cơ đốt trong hay bộ điều khiển cho mô hình động cơ điện của họ.
- **`3:10`** Vì vậy, chúng tôi muốn lấp đầy những khoảng trống đó cho các nhóm bằng cách cung cấp sẵn các khối mô hình họ cần.
- **`3:18`** Nhưng các mô hình chúng tôi cung cấp **không phải** là các hàm "hộp đen" (*black-box*); chúng hoàn toàn mở (*open*), bạn có thể mở vào bên trong mặt nạ khối (*look under the mask*), xem chính xác cách chúng được xây dựng và đọc tài liệu để tìm hiểu sâu hơn.
- **`3:27`** Và như chúng ta đã thấy lúc đầu, chúng chạy rất nhanh: không chỉ tốt cho mô phỏng nhanh trên máy tính để bàn (*desktop simulation*), mà còn tương thích tốt với các hệ thống HIL phổ biến nữa.

### Chương 4: Các tính năng của Powertrain Blockset (`3:43 – 6:18`)
- **`3:43`** Các thành phần chính bạn nhận được trong sản phẩm là **thư viện khối (library blocks)** và một số **ứng dụng tham chiếu dựng sẵn (pre-built reference applications)**. Hãy xem kỹ hơn các phần này.
- **`3:50`** Về phần khối thư viện, bạn có thể thấy chúng tôi có nhiều thư viện con khác nhau: các khối cho hệ dẫn động (*drivetrain*),
- **`3:58`** các khối cho hệ thống lưu trữ năng lượng (*energy storage*), bộ phận tạo lực đẩy (*propulsion*) cho cả động cơ đốt trong lẫn máy điện, nhiều loại hộp số (*transmissions*),
- **`4:06`** cùng các khối động lực học xe (*vehicle dynamics*) và kịch bản người lái (*driver/scenario*).
- **`4:13`** Một người dùng điển hình có thể bắt đầu từ phần *propulsion*: họ lấy ra các thành phần như bộ tăng áp (*turbocharger*), bướm ga (*throttle body*), bộ trao đổi nhiệt (*heat exchanger*) rồi ghép lại thành mô hình động cơ họ định xây dựng.
- **`4:21`** Sau khi có mô hình động cơ, họ bắt đầu phát triển thuật toán điều khiển cho động cơ đó. Tiếp theo, họ đóng gói động cơ vào một hệ thống con (*subsystem*) rồi kéo thêm các phần còn lại cần thiết như lốp xe, hộp số;
- **`4:29`** hoặc nếu đang mô hình hóa xe điện, họ sẽ kéo thêm máy điện và bộ pin, ghép tất cả lại để chạy phân tích mức tiêu thụ nhiên liệu trên hệ thống vòng kín này.
- **`4:36`** Nhưng rất may là bạn **không cần phải tự xây từ con số 0** — đó là lý do chúng tôi cung cấp sẵn các **ứng dụng tham chiếu**.
- **`4:44`** Ý tưởng ở đây là chúng tôi đã cung cấp sẵn **4 mô hình xe hoàn chỉnh** với các cấu hình hệ truyền động khác nhau, cùng với các **bệ thử động cơ ảo (virtual engine dynamometers)**.
- **`4:59`** Đối với các mô hình xe hoàn chỉnh, chúng ta có:
  - Một cấu hình hệ truyền động truyền thống (có thể dùng động cơ đánh lửa cưỡng bức - xăng, hoặc động cơ tự cháy do nén - diesel);
  - Một mô hình xe thuần điện (*pure electric vehicle*);
  - Một cấu hình xe điện lai (HEV) đa chế độ dựa trên kiến trúc **Honda Accord Hybrid**;
  - Và một cấu hình xe điện lai khác tương tự như **Toyota Prius**.
- **`5:21`** Bên cạnh các mô hình toàn xe, chúng tôi còn có các **bệ thử động cơ ảo** cho cả động cơ xăng (*spark ignition*) và động cơ diesel (*compression ignition*), giúp bạn phát triển thuật toán điều khiển và thực hiện công tác hiệu chỉnh (*calibration*) cho động cơ.
- **`5:30`** Có rất nhiều cách khác nhau để mọi người sử dụng sản phẩm này:
- **`5:37`** Thứ nhất, có những nhóm làm **tối ưu hóa thiết kế hệ thống** — chẳng hạn họ xem xét tỷ số truyền trong hệ thống để tìm ra bộ tỷ số truyền cầu xe (*final drive ratio*) tối ưu cho xe của mình.
- **`5:46`** Có những nhóm làm **tối ưu hóa tham số bộ điều khiển** — ví dụ xem xét bản đồ chuyển số (*shift maps*) và tìm bộ hệ số khuếch đại (*gains*) tối ưu trong các bộ điều khiển.
- **`5:54`** Có những nhóm khác tập trung vào **kiểm thử tích hợp hệ thống** khi đi ngược lên nhánh bên phải của **sơ đồ chữ V (V-diagram)**: họ muốn đưa hệ thống con của mình vào một mô hình xe lớn hơn để kiểm thử, và tiến tới **kiểm thử HIL**.
- **`6:09`** Sản phẩm của chúng tôi hỗ trợ toàn bộ các trường hợp sử dụng đó. Bây giờ chúng ta hãy đi vào 5 điều thú vị bạn có thể làm với nó, bắt đầu từ **thiết kế điều khiển & hiệu chỉnh động cơ**.
- **`6:18`** Với mỗi mục, bạn sẽ thấy nó nằm ở đâu trong chuỗi ứng dụng mà tôi vừa mô tả. Ở phần đầu tiên này, chúng ta sẽ nói về các bài toán điều khiển động cơ và cách sử dụng **dyno ảo** để giảm thời gian trên hệ thống HIL, trên bệ thử dyno thật cũng như khi thử nghiệm xe thực tế.
- **`6:35`** Lúc mở đầu bạn đã thấy ứng dụng tham chiếu cho mô hình toàn xe chạy mô phỏng tiêu thụ nhiên liệu. Còn đây là loại ứng dụng tham chiếu thứ hai: **bệ thử dyno cho động cơ xăng (Spark Ignition Engine Dyno)**.
- **`6:50`** Chúng tôi đưa các bệ thử dyno này vào như một công cụ để bạn chạy nhiều thí nghiệm khác nhau với bộ điều khiển ngay trên chính động cơ.
- **`6:57`** Vậy các nút bấm ở phía dưới là gì? Đó chính là cách bạn chạy một số thí nghiệm chỉ bằng một cú nhấp chuột để làm nhiều tác vụ khác nhau với mô hình.

### Chương 5: Các thí nghiệm dựng sẵn để tự động hóa phân tích (`7:14 – 7:47`)
- **`7:14`** Chẳng hạn nút màu xanh lá là cách để thu được bản đồ trạng thái xác lập (*steady-state map*) từ bất kỳ mô hình động cơ và bộ điều khiển nào bạn đang gắn vào cụm hệ thống động cơ ở trung tâm.
- **`7:22`** Nút tiếp theo dành cho những ai làm về **Điều khiển dự báo mô hình (Model Predictive Control - MPC)**: nó giúp tạo ra các quỹ đạo dữ liệu quá độ (*transient data trajectories*) phục vụ cho bài toán nhận dạng hệ thống (*system identification*).
- **`7:31`** Nút kế tiếp thực hiện quy trình **hiệu chỉnh tự động (automatic calibration)** — tôi sẽ trình diễn kỹ ở các slide ngay sau đây.
- **`7:38`** Và nút cuối cùng là tính năng chúng tôi mới bổ sung trong phiên bản **R2017b** vừa ra mắt sáng nay: giúp bạn **tự động co giãn quy mô động cơ (automatically scale the engine)**. Động cơ mặc định đi kèm ứng dụng tham chiếu này là động cơ 1,5 lít, và bạn có thể phóng to hoặc thu nhỏ dung tích/công suất của nó trong phạm vi cả một bậc độ lớn (*order of magnitude*) — rất tiện để nhanh chóng có bộ dữ liệu động cơ hợp lý nếu bạn chưa có sẵn dữ liệu đo từ dyno.

### Chương 6: Thí nghiệm hiệu chỉnh tự động (`7:57 – 8:47`)
- **`7:57`** Hình ảnh chúng ta đang xem ở đây là quy trình hiệu chỉnh (*calibration*). Khi tôi nhấn vào nút đó, mô hình sẽ bắt đầu chạy các thí nghiệm: đặt tốc độ quay cho bệ dyno và ra lệnh mô-men xoắn mong muốn cho động cơ.
- **`8:06`** Lúc này, với bộ điều khiển động cơ hiện có, các bản đồ điều khiển truyền thẳng (*feedforward maps*) có thể chưa tạo ra đúng mô-men xoắn mà bạn đang yêu cầu.
- **`8:15`** Do đó, bộ điều khiển bệ dyno của chúng tôi sẽ tiếp quản việc điều chỉnh bướm ga (*throttle*) và van xả áp bộ tăng áp (*wastegate*), tinh chỉnh hai đầu vào này sao cho mô-men xoắn thực đạt gần nhất với giá trị đặt mà **không chạm vào giới hạn kích nổ (knock limit)**.
- **`8:31`** Bạn có thể thấy hệ thống quét qua lần lượt hàng loạt điểm tốc độ và mô-men xoắn đặt, đi qua từng điểm làm việc một.
- **`8:39`** Và khi hoàn tất, kết quả trả về là một **bản đồ hiệu chỉnh mới** — trong trường hợp này là bản đồ phần trăm độ mở *wastegate*. Đây chính là bản đồ *feedforward* mới mà bạn có thể đưa thẳng vào bộ điều khiển của mình. Chúng ta vừa tạo ra nó một cách tự động chỉ bằng một cú bấm nút. Chúng tôi đã làm điều đó bằng cách nào? Câu trả lời là dùng **Stateflow**.

### Chương 7: Đặc tả kiểm thử thực thi được (`8:55 – 10:01`)
- **`8:55`** Ý tưởng ở đây là: khi thiết kế động cơ, bạn cũng phải thiết kế quy trình hiệu chỉnh, và thông thường các nhóm sẽ mô tả quy trình đó bằng một tài liệu Word để hướng dẫn kỹ sư thử nghiệm thực hiện.
- **`9:03`** Thay vì viết một tài liệu Word tĩnh, chúng ta tạo ra một **đặc tả kiểm thử có thể thực thi được (executable test specification)**: viết toàn bộ logic và các quy tắc kinh nghiệm (*heuristics*) vào bên trong một biểu đồ **Stateflow** để có thể chạy thử ảo.
- **`9:18`** Lý do là khi nghĩ trên giấy bạn tưởng mình muốn hiệu chỉnh động cơ theo một cách nhất định, nhưng chỉ đến khi chạy thử thật mới nhận ra: *"À, mình quên đo một tín hiệu nào đó"*, hoặc *"Bài test mình đặt ra chạy mất tới 18 tiếng, trong khi mình chỉ có 8 tiếng trên bệ thử thực tế."*
- **`9:35`** Vì vậy, bạn có thể thử nghiệm các ý tưởng này trong môi trường ảo trước khi mang ra phần cứng thật. Nhờ đó, khi bước vào thử nghiệm phần cứng, bạn đã có sẵn một quy trình tinh gọn và một bộ giá trị hiệu chỉnh ban đầu để khởi chạy.
- **`9:44`** Dĩ nhiên các biểu đồ Stateflow có sẵn được viết riêng cho động cơ mẫu của chúng tôi; nếu muốn hiệu chỉnh động cơ của riêng bạn, bạn có thể đưa logic riêng vào bằng cách tự tạo biểu đồ Stateflow để quy định các luật và phương pháp hiệu chỉnh của mình.

### Chương 8: Khung kiểm thử linh hoạt (`10:09 – 10:50`)
- **`10:09`** Vậy bên trong bệ dyno này thực chất đang hiệu chỉnh cái gì? Hệ thống động cơ ở đây thực chất chỉ gồm một **bộ điều khiển động cơ** và một **mô hình đối tượng động cơ (engine plant model)** — bạn có thể đưa bất cứ thứ gì mình muốn vào đó.
- **`10:18`** Powertrain Blockset hỗ trợ nhiều dạng mô hình động cơ khác nhau: chúng tôi có **biến thể dạng bản đồ (mapped variant)** — nếu bạn có sẵn dữ liệu thử nghiệm từ dyno thật, bạn chỉ việc nạp các bảng tra (*lookup tables*) đó vào khối map.
- **`10:27`** Chúng tôi cũng cho phép tạo các **động cơ động lực học (dynamic engines)** — chính là kiểu ghép các khối như bộ tăng áp (hoặc tự dựng tăng áp 2 cấp *dual-stage turbo*) mà ta nhắc lúc đầu để xây dựng mô hình động cơ riêng.
- **`10:34`** Thậm chí bạn có thể kết nối với các công cụ bên thứ ba: có thể bạn đang có sẵn mô hình động cơ CAE trong **GT-POWER** hay **Ricardo WAVE**, bạn hoàn toàn có thể cắm mô hình đó vào cụm hệ thống động cơ và chạy chính những thí nghiệm này trên mô hình của bạn.

### Chương 9: Kiểm chứng điều khiển bằng đồng mô phỏng mô hình động cơ (`10:59 – 12:18`)
- **`10:59`** Một ứng dụng rất giá trị của Powertrain Blockset là **kiểm chứng bộ điều khiển (controls validation)**: bạn đang phát triển một bộ điều khiển động cơ trong Simulink và muốn kiểm chứng nó trên mô hình động cơ CAE độ chi tiết cao.
- **`11:06`** Khi đó bạn lấy toàn bộ phần mô hình xe từ Powertrain Blockset, kết hợp các bộ điều khiển đang phát triển, rồi cắm mô hình động cơ CAE của bạn vào khung kiểm thử này để chạy thử.
- **`11:14`** Cách đó rất hay để kiểm chứng thuật toán điều khiển, nhưng nhược điểm là các mô hình CAE thường chạy **rất lâu** vì chúng chứa quá nhiều chi tiết vật lý và thành phần tần số cao.
- **`11:22`** Vì vậy, với ứng dụng tham chiếu dyno này, chúng tôi cung cấp khả năng tạo ra một **biến thể dạng bản đồ (mapped variant)** từ chính mô hình gốc của bạn.
- **`11:31`** Hãy nhớ lại thí nghiệm hiệu chỉnh lúc nãy: nó đi qua từng điểm làm việc (tốc độ và mô-men xoắn đặt) và tìm tổ hợp đầu vào đạt được mô-men xoắn yêu cầu. Trong quá trình đi qua từng điểm đó, nó đồng thời đo được **đặc tính trạng thái xác lập (steady-state behavior)** của động cơ.
- **`11:54`** Do đó, bạn có thể dùng chính dữ liệu thu được để tạo ra một **mô hình tựa tĩnh (quasi-steady model)**.
- **`12:02`** Nghĩa là chỉ với một cú nhấp chuột, bạn có thể chuyển đổi mô hình định hướng thiết kế chi tiết cao thành một **mô hình định hướng điều khiển chạy cực nhanh** — bàn giao ngay mô hình dựa trên bảng tra cho đội ngũ điều khiển phát triển và thử nghiệm ý tưởng nhanh hơn nhiều; và mỗi khi mô hình thiết kế chi tiết có cập nhật mới, bạn chỉ cần tạo lại bộ bản đồ (*maps*) đó.

### Chương 10: Độ chính xác của mô hình động cơ dạng bản đồ như thế nào? (`12:27 – 13:00`)
- **`12:27`** Vậy mô hình bản đồ tạo ra có đủ chính xác không? Chúng tôi đã kiểm chứng bằng cách thử mô hình CAE gốc nối vào mô hình xe truyền thống, rồi chạy cùng chu trình lái **FTP** với biến thể dạng bản đồ được sinh tự động từ dyno ảo.
- **`12:43`** Kết quả cho thấy: biến thể động cơ dạng bản đồ có mức tiêu thụ nhiên liệu sai khác **chỉ trong phạm vi 0,5%** so với mô hình CAE gốc, nhưng **chạy nhanh hơn gấp 50 lần**.
- **`12:51`** Điều này mang lại sự tự tin rất lớn rằng việc chuyển từ mô hình thiết kế chi tiết sang các biến thể chạy nhanh là hướng đi rất hiệu quả cho các nghiên cứu về mức tiêu thụ nhiên liệu.

### Chương 11: Tổng kết mục 1 — Thiết kế & hiệu chỉnh điều khiển động cơ (`13:07 – 13:32`)
- **`13:07`** Trong phần này, chúng ta đã nói về cách tự động hiệu chỉnh các tham số như bướm ga và *wastegate*, cũng như cách bạn có thể tự định nghĩa và mô phỏng quy trình hiệu chỉnh tùy biến với bất kỳ đầu vào điều khiển và logic/heuristic nào bạn muốn;
- **`13:24`** đồng thời sinh ra các bản đồ động cơ chạy nhanh ngay từ mô hình CAE thông qua quy trình hiệu chỉnh có sẵn.
- **`13:32`** Sang điều thú vị thứ hai: chúng ta sẽ nói về các **nghiên cứu tối ưu hóa thiết kế (design optimization studies)** và cách chúng giúp bạn khảo sát không gian tìm kiếm rộng lớn hơn.

### Chương 12: Khả năng tối ưu hóa dễ tiếp cận (`13:40 – 14:06`)
- **`13:40`** Ngay từ đầu tôi đã trình diễn rằng các mô phỏng xe có thể chạy nhanh hơn 50 đến 100 lần so với thời gian thực. Điều đó đồng nghĩa bạn có thể thực hiện việc **tối ưu hóa cực kỳ hiệu quả**:
- **`13:49`** cho phép kiểm tra nhiều chu trình lái hơn, khảo sát nhiều tham số thiết kế hơn hoặc tốn ít tài nguyên tính toán hơn để ra kết quả.
- **`13:57`** Bạn hoàn toàn có thể thực hiện các phân tích này **ngay trên laptop**, không cần đến siêu máy tính cấu hình khủng; và với giao diện người dùng như **Simulink Design Optimization (SDO)**, bạn thậm chí không cần nền tảng lập trình chuyên sâu vẫn thực hiện được.

### Chương 13: Điểm lại cấu trúc xe lai đa chế độ (Multi-Mode HEV) (`14:13 – 14:53`)
- **`14:13`** Hãy xem một ví dụ: đây là kiến trúc của ứng dụng tham chiếu **xe điện lai đa chế độ (Multi-Mode HEV)** trong Powertrain Blockset, được xây dựng dựa trên dòng xe **Honda Accord Hybrid** (bạn có thể thấy bài báo khoa học SAE mà họ đã công bố về kiến trúc này).
- **`14:22`** Ý tưởng của hệ thống là xe có nhiều chế độ vận hành khác nhau tùy theo cơ cấu chấp hành nào đang tham gia:
  - Ở công suất thấp, tốc độ thấp: chỉ có **động cơ điện (motor)** dẫn động trực tiếp bánh xe.
  - Khi nhu cầu công suất hoặc tốc độ tăng lên: **động cơ đốt trong** sẽ khởi động để kéo **máy phát điện**, cung cấp thêm năng lượng cho động cơ điện kéo bánh xe (chế độ lai nối tiếp).
  - Cuối cùng, khi chạy tốc độ cao hoặc tải lớn: hệ thống đóng **ly hợp động cơ (engine clutch)** để chuyển sang **chế độ chia công suất song song (parallel engine power-split mode)**.

### Chương 14: Phát biểu bài toán tối ưu hóa thiết kế (`15:02 – 16:18`)
- **`15:02`** Bây giờ hãy làm một bài toán tối ưu hóa thiết kế với kiến trúc này. Thông thường bạn sẽ muốn **tối đa hóa hiệu suất nhiên liệu (fuel economy)** — ở đây chúng ta kết hợp hai chu trình lái để tính chỉ số dặm/gallon quy đổi (*MPGe*) theo trung bình có trọng số giữa chu trình đô thị và chu trình cao tốc.
- **`15:11`** Các biến thay đổi trong bài toán là gì? Chúng ta khảo sát **5 tham số điều khiển** (là các ngưỡng chuyển đổi chế độ vận hành trong chiến lược điều khiển) và **1 tham số phần cứng** (tỷ số truyền cuối / *final drive ratio* của xe).
- **`15:28`** Tôi chỉ dùng chiếc laptop ThinkPad bình thường của mình, không có cụm máy chủ tính toán (*computing cluster*), nhưng tôi kết hợp **Simulink Design Optimization** với **Parallel Computing Toolbox** để tăng tốc.
- **`15:44`** Với Simulink Design Optimization, bạn chỉ cần khai báo: đây là mô hình tôi muốn chạy, đây là các tham số cần thay đổi, và đây là tín hiệu mục tiêu cần tối ưu.
- **`15:51`** Sau đó bạn có thể tăng tốc thêm nữa bằng cách: bật chế độ **Accelerator mode**, bật **Fast Restart** để không phải biên dịch lại mô hình sau mỗi lần chạy;
- **`16:09`** tận dụng đa nhân CPU ngay trên laptop bằng cách tích chọn tùy chọn **chạy song song (parallel)**; và đặt **thời gian chờ giới hạn (timeout)** — ví dụ nếu sau 3 phút mô phỏng chưa xong thì coi như có vấn đề và bỏ qua để quá trình tối ưu chạy trơn tru.

### Chương 15: Kết quả tối ưu hóa & Phân tích độ nhạy Monte Carlo (`16:27 – 18:00`)
- **`16:27`** Kết quả diễn ra như thế nào? Tôi bắt đầu với một bộ đường biên vùng điều khiển và tỷ số truyền ban đầu, cho máy chạy qua đêm trên laptop.
- **`16:35`** Sáng hôm sau quay lại, tôi thấy được mức tiết kiệm nhiên liệu đã cải thiện dần qua các vòng lặp như thế nào và các biến đầu vào thay đổi ra sao.
- **`16:42`** Kết quả trả về các ranh giới điều khiển mới (một số vùng bị thu hẹp lại, kích thước các vùng khác thay đổi), tỷ số truyền cầu xe điều chỉnh nhẹ, và tôi đã **tăng thêm được vài phần trăm hiệu suất nhiên liệu** cho chiếc xe này.
- **`17:01`** Nhưng thiết kế tìm được có thực sự vững vàng hay không? Làm sao biết nó nhạy cảm đến mức nào với sai lệch tham số?
- **`17:09`** Bạn cũng có thể dùng chính công cụ **Simulink Design Optimization** để **phân tích độ nhạy (sensitivity analysis)**: chọn các tham số xe như độ dốc kim phun (*injector slope*), đường kính họng bướm ga (*throttle bore*), áp suất khí quyển (*barometric pressure*), khối lượng xe hoặc bán kính bánh xe; gán cho chúng các phân phối xác suất (phân phối chuẩn hoặc phân phối đều);
- **`17:26`** rồi chạy **phân tích Monte Carlo** bằng cách rải ngẫu nhiên nhiều điểm trong không gian thiết kế để xem tác động của chúng lên chỉ số tiêu thụ nhiên liệu.
- **`17:34`** Một lần nữa bạn có thể tăng tốc bằng *Parallel Computing Toolbox* (hoặc mở rộng lên cụm máy chủ với *Distributed Computing Server*). Nếu thích viết kịch bản lệnh, trong **R2017a** chúng tôi đã giới thiệu lệnh **`parsim`**, tự động thiết lập và khởi tạo pool chạy song song giúp việc viết script song song dễ dàng hơn rất nhiều.

### Chương 16: Kết quả phân tích độ nhạy (`18:08 – 18:33`)
- **`18:08`** Ta thu được gì từ phân tích này? Bắt đầu với chu trình đô thị: mức tiêu thụ nhiên liệu biến thiên khá đáng kể, từ **24 đến 33 dặm/gallon (mpg)** tùy tổ hợp tham số, và ta có thể xem **biểu đồ Tornado (tornado plots)** để biết ngay tham số nào ảnh hưởng mạnh nhất đến tiêu thụ nhiên liệu.
- **`18:25`** Làm tương tự cho chu trình cao tốc: biên độ biến thiên của mức tiêu thụ nhiên liệu nhỏ hơn nhiều, nhưng lại cho thấy độ nhạy rất cao đối với **áp suất khí quyển** — điều đó gợi ý rằng bộ điều khiển có lẽ cần phải bù trừ/xét đến yếu tố này.

### Chương 17: Tổng kết mục 2 — Nghiên cứu tối ưu hóa thiết kế (`18:42 – 19:06`)
- **`18:42`** Qua các nghiên cứu tối ưu hóa thiết kế vừa rồi, ta thấy bạn có thể thiết lập bài toán rất nhẹ nhàng, bật tính toán song song chỉ bằng một ô tích trong SDO, chạy tối ưu hóa qua đêm ngay trên laptop, và thực hiện phân tích Monte Carlo để đánh giá độ nhạy của hệ thống.
- **`18:58`** Nào, sang **điều thú vị thứ ba**: hãy nói về **Simscape** và cách dùng nó để tích hợp các mô hình hệ thống con đa miền vào Powertrain Blockset.

### Chương 18: Tùy chỉnh hệ dẫn động hoặc hộp số bằng Simscape (`19:15 – 20:58`)
- **`19:15`** Trước tiên hãy làm rõ mối quan hệ giữa Powertrain Blockset và Simscape: hai công cụ này có phần giao nhau về khả năng mô hình hóa tùy theo mục tiêu của bạn.
- **`19:22`** Powertrain Blockset tập trung rất mạnh vào mô hình hóa động cơ đốt trong và điều khiển động cơ, còn **Simscape** là công cụ đa miền có phạm vi rộng hơn nhiều.
- **`19:37`** Người dùng Powertrain Blockset thường phân tích trên phần cứng có sẵn dữ liệu đo đạc nên hay dùng các **mô hình thực nghiệm (empirical models)** bên trong Powertrain Blockset. Trong khi đó người dùng Simscape thường thiết kế dựa trên **phương trình vật lý nguyên lý đầu tiên (first-principles equation-based)** — mô hình phi nhân quả (*acausal modeling*) rất mạnh để dựng các mạng lưới vật lý phức tạp. Tất nhiên bạn vẫn có thể làm cả hai hướng ở cả hai công cụ, chỉ khác ở trọng tâm chính.
- **`20:09`** Bạn có thể kết hợp cả hai theo nhiều cách: chẳng hạn bắt đầu từ mô hình xe tham chiếu của Powertrain Blockset, rồi tùy chỉnh phần **hệ dẫn động (drivetrain)** hoặc **hộp số (transmission)** bằng các khối Simscape (như *Simscape Driveline* với ly hợp và bộ bánh răng hành tinh theo cách mô hình hóa phi nhân quả).
- **`20:42`** Bạn có thể tạo các **biến thể (variants)** bên trong các hệ thống con của Powertrain Blockset để chuyển đổi qua lại giữa các mô hình đó. Như vậy, Powertrain Blockset đóng vai trò là **khung kiểm thử toàn xe** cho các mô hình Simscape của bạn.

### Chương 19: Hệ thống làm mát động cơ (`21:07 – 21:24`)
- **`21:07`** Đi thêm một bước nữa: trong ví dụ này, chúng tôi bổ sung thêm một **mạch làm mát (cooling circuit)** vào hệ thống.
- **`21:15`** Powertrain Blockset không bao gồm nhiều mô hình nhiệt – chất lỏng (*thermal-fluid*), và đó là lúc **Simscape** phát huy tác dụng: chúng tôi lấy một mô hình mẫu về hệ thống làm mát động cơ từ *Simscape Fluids* và gắn thêm thành một hệ thống con vào mô hình xe du lịch truyền thống của Powertrain Blockset.

### Chương 20: Xe truyền thống tích hợp mạch làm mát động cơ Simscape (`21:34 – 22:48`)
- **`21:34`** Đây là mạch Simscape dùng để làm mát: phần động cơ nhận năng lượng từ nhiên liệu, trừ đi công cơ học truyền ra trục, toàn bộ phần năng lượng hao phí còn lại sẽ truyền thành nhiệt vào xi-lanh và thân máy (*engine block*) nên ta phải tản lượng nhiệt này đi.
- **`21:52`** Nhiệt đi qua cả **vòng tuần hoàn nước làm mát (coolant loop)** lẫn **vòng tuần hoàn dầu (oil loop)** trong mô hình.
- **`22:00`** Nhờ vậy, ta có thể kiểm thử thiết kế két nước (*radiator*) hoặc bộ trao đổi nhiệt làm mát dầu xem khi xe chạy qua nhiều chu trình lái khác nhau, nhiệt độ thành xi-lanh có được giữ trong giới hạn cho phép hay không.
- **`22:14`** Tóm lại, bạn thiết kế hệ thống con đa miền trong Simscape, đưa vào mô hình cấp hệ thống của Powertrain Blockset, rồi kiểm chứng hiệu năng của hệ thống con bằng mô phỏng vòng kín qua nhiều điều kiện vận hành khác nhau.

### Chương 21: Thách thức đối với kỹ sư điều khiển động cơ điện (`22:48 – 23:10`)
- **`22:48`** Sang **điều thú vị thứ tư**: chúng ta sẽ nói về **thiết kế điều khiển hệ thống con (subsystem control design)** và cách kiểm chứng các bộ điều khiển đó.
- **`22:54`** Hãy tưởng tượng bạn là một kỹ sư điều khiển động cơ điện (*motor control engineer*). Những câu hỏi bạn thường đối mặt là:
  - *"Tôi có một bộ điều khiển motor, liệu nó có đạt hiệu năng mong muốn không?"*
  - *"Tương tác giữa motor đó với phần còn lại của chiếc xe như thế nào?"*
  - *"Liệu bộ điều khiển motor của tôi có hoạt động ổn định trong các trường hợp tải khắc nghiệt hay không?"*
- **`23:10`** Chúng ta sẽ dùng **Thiết kế dựa trên mô hình (Model-Based Design)** để trả lời những câu hỏi này.

### Chương 22: Các mức độ mô hình động cơ điện cho các nhu cầu khác nhau (`23:17 – 24:08`)
- **`23:17`** Tùy nhu cầu mà chọn loại mô hình motor phù hợp:
  - Nếu làm tối ưu hóa cấp hệ thống hoặc khảo sát tiêu thụ nhiên liệu, bạn chỉ cần mô hình motor **chạy thật nhanh** — tham số hóa đơn giản bằng dữ liệu đo trên bệ dyno máy điện dưới dạng bảng tra thực nghiệm (bỏ qua động lực học tần số cao nhưng vẫn giữ đủ đặc tính tựa tĩnh).
  - Tuy nhiên, khi chuyển sang **thiết kế điều khiển hệ thống con**, tương tác giữa bộ điều khiển và đối tượng vật lý quan trọng hơn nhiều: bạn cần độ chính xác cao hơn và phải xét đến các hiệu ứng như **bão hòa phi tuyến (nonlinear saturation effects)**.
- **`24:08`** Làm sao có được mô hình đó? Một cách là dùng mô phỏng phần tử hữu hạn (**FEA**) hoặc dữ liệu đo dyno để thu quan hệ phi tuyến giữa từ thông và dòng điện.

### Chương 23: Mô hình motor chi tiết độ trung thực cao trong Simscape / Powertrain Blockset (`24:16 – 24:40`)
- **`24:16`** Khi đã có các bảng dữ liệu đó, bạn đưa vào mô hình để tạo ra thứ chúng tôi gọi ở đây là **mô hình PMSM dựa trên từ thông (flux-based PMSM model)** nhằm nắm bắt chính xác các hiệu ứng phi tuyến đó khi thiết kế điều khiển.
- **`24:34`** Bạn có thể tự xây mô hình này bằng Simscape, và ngay trong phiên bản **R2017b**, chúng tôi đã đưa thẳng khối **flux-based PMSM** này vào Powertrain Blockset luôn.

### Chương 24: Đưa các biến thể hệ thống con chi tiết vào mô hình toàn xe (`24:48 – 25:53`)
- **`24:48`** Dù bạn lấy mô hình motor độ trung thực cao từ đâu (dựng bằng Simulink, dùng Simscape, hay thậm chí đóng gói bằng S-Function), bạn đều có thể đưa nó vào Powertrain Blockset để kiểm chứng thành phần.
- **`25:06`** Ban đầu ta thử một phép kiểm tra đơn giản: trước đó ta đang dùng mô hình motor dạng bản đồ (*mapped motor*) đi cùng bộ điều khiển giám sát (*supervisory control*) và bộ điều khiển motor. Giờ khi thay bằng mô hình motor bão hòa phi tuyến chi tiết cao này, liệu bộ điều khiển giám sát có còn hoạt động đúng kỳ vọng không?
- **`25:23`** Khi chạy mô phỏng tiêu thụ nhiên liệu với cả bản *mapped motor* và bản *detailed motor*, xe vẫn bám sát biên dạng tốc độ chu trình lái ở cả hai trường hợp; động cơ đốt trong có thể đóng/ngắt ở thời điểm hơi khác nhau do dòng điện qua hai mô hình motor khác nhau, nhưng nhìn chung bộ điều khiển giám sát vẫn xử lý tốt.
- **`25:46`** Bây giờ hãy phóng to kỹ hơn vào bộ điều khiển motor để chắc chắn nó đáp ứng tốt yêu cầu.

### Chương 25: Hiệu năng điều khiển mô-men xoắn & xử lý mất ổn định trên US06 (`26:01 – 27:45`)
- **`26:01`** Khi phóng to các đường đáp ứng thời gian trên chu trình FTP75, ta thấy mô-men xoắn thực tế bám theo mô-men xoắn đặt rất tốt — dù có nhiều dao động quá độ, motor vẫn đáp ứng kịp trên nhiều dải tốc độ khác nhau.
- **`26:16`** Mọi thứ trông rất ổn — nhưng một đồng nghiệp nhắc tôi rằng: *"FTP75 là chu trình lái khá nhẹ nhàng về mặt tốc độ; anh nên thử trên một chu trình khắc nghiệt hơn."*
- **`26:31`** Thế là tôi thử trên chu trình **US06** — và quả nhiên cô ấy nói đúng! Chu trình này làm lộ ra **sự mất ổn định (instabilities)** trong bộ điều khiển motor: khi bước vào các vùng công suất cao, bộ điều khiển motor không đáp ứng nổi yêu cầu và bị mất ổn định.
- **`26:47`** Soi kỹ vào cấu trúc bộ điều khiển motor: bên trong có khối làm suy giảm từ thông (*flux-weakening controller*) để tránh sinh ra sức phản điện động (*back-EMF*) quá lớn, sinh ra các giá trị dòng đặt $I_d, I_q$ đưa vào khâu điều khiển dòng điện dùng **bộ điều khiển PI** theo sai số $I_d, I_q$.
- **`27:08`** Vấn đề nằm ở chỗ tôi đã dùng **cùng một bộ hệ số khuếch đại (gains)** cố định cho toàn dải, trong khi với mô hình đối tượng phi tuyến mới này ta không thể dùng một bộ hệ số cho mọi điểm làm việc!
- **`27:17`** Vì vậy tôi bổ sung kỹ thuật **lập lịch hệ số khuếch đại động (dynamic gain scheduling)**, trong đó các hệ số của bộ điều khiển PI thay đổi tùy theo vị trí trong không gian trạng thái (*state space*).
- **`27:31`** Sau khi thêm *dynamic gain scheduling*, bộ điều khiển motor đã **ổn định trở lại**, xử lý tốt các vùng công suất cao và cấp mô-men xoắn bám sát giá trị đặt. Nhờ kiểm chứng vòng kín, tôi đã phát hiện và khắc phục được lỗi ngay trên mô hình.

### Chương 26: Tổng kết mục 4 — Thiết kế điều khiển hệ thống con (`27:54 – 28:18`)
- **`27:54`** Qua ví dụ này, ta thấy bạn có thể dễ dàng tích hợp mô hình motor và bộ điều khiển chi tiết vào mô hình toàn xe của Powertrain Blockset, kiểm tra tương tác giữa motor/bộ điều khiển với phần còn lại của xe vòng kín và xác minh bộ điều khiển hệ thống con đạt yêu cầu cấp hệ thống.
- **`28:11`** Và bây giờ là chặng cuối cùng (**điều thú vị thứ năm**): **kiểm thử Phần cứng trong vòng lặp — Hardware-in-the-Loop (HIL)** để kiểm chứng ảo bộ điều khiển.

### Chương 27: Kiểm thử HIL với mô hình HEV của Powertrain Blockset (`28:27 – 29:19`)
- **`28:27`** Một điểm cực kỳ quan trọng: chúng ta quay lại dùng **chính bộ mô hình đã sử dụng từ đầu** — không phải tạo một mô hình khác riêng cho HIL so với mô hình phân tích tiêu thụ nhiên liệu hay kiểm chứng điều khiển; tất cả cùng chung một bộ mô hình duy nhất, bởi nó vừa đủ tốc độ thời gian thực vừa có độ chính xác phù hợp.
- **`28:44`** Trong thiết lập này, tôi dùng một bộ tạo mẫu điều khiển nhanh **Speedgoat** để đóng vai **ECU ảo** cho bộ điều khiển giám sát xe lai (*hybrid supervisory controller*) — tức nạp bộ điều khiển lên hệ thống thời gian thực này.
- **`29:01`** Sau đó tôi dùng một hộp **Speedgoat** thứ hai làm máy **HIL** giả lập chiếc xe thực tế: nạp mô hình đối tượng xe (*vehicle plant*) lên hệ thống thời gian thực này, rồi nối **cáp CAN** giữa hai máy để trao đổi dữ liệu điều khiển.

### Chương 28: Thiết lập phần cứng kiểm thử HIL thực tế (`29:25 – 30:58`)
- **`29:25`** Đây là đoạn video ngắn cho thấy thiết lập ngoài đời thực:
  - Ở góc dưới bên phải là **máy tính chủ (host PC)** — cũng chỉ là một chiếc ThinkPad tôi đang làm việc.
  - Ở góc trên bên phải là **máy chạy mô hình đối tượng (plant)** — hệ thống thời gian thực HIL chạy mô hình xe.
  - Ở góc trên bên trái là **bộ điều khiển (controller)** giả lập ECU.
  - Sợi **cáp CAN** được đánh dấu nối tín hiệu giữa đối tượng xe và bộ điều khiển.
  - Cả hai máy thời gian thực nối về một bộ chia mạng **Ethernet switch** để tạo mạng cục bộ kết nối qua adapter về máy tính chủ đang chạy **Simulink Real-Time Explorer**.
- **`30:09`** Bạn làm được gì với *Simulink Real-Time Explorer*? Bạn có thể can thiệp và quan sát tác động của các giá trị tham số khác nhau ngay **theo thời gian thực** khi mô phỏng đang chạy, cũng như dùng các API của *Simulink Real-Time* để lưu lại các bộ hiệu chỉnh khác nhau và so sánh trực tiếp ngay trong phòng thí nghiệm.
- **`30:32`** Tóm lại, bạn có thể dùng HIL để kiểm chứng thuật toán điều khiển trước khi có nguyên mẫu xe vật lý, **tái sử dụng cùng một mô hình xe xuyên suốt toàn bộ chu trình chữ V**, tinh chỉnh tham số theo thời gian thực và thiết lập xong bài test HIL chỉ trong vài giờ (kỹ sư dựng phòng lab trong video đã hoàn thành chỉ trong khoảng nửa ngày).

### Chương 29: Tóm tắt (`31:05 – 31:21`)
- **`31:05`** Tổng kết lại, chúng ta đã thấy Powertrain Blockset có thể phục vụ nhiều hoạt động Thiết kế dựa trên mô hình trong một môi trường tích hợp liền mạch:
- **`31:13`** từ điều khiển & hiệu chỉnh động cơ, đến tối ưu hóa thiết kế, thiết kế điều khiển hệ thống con, mô hình hóa đa miền với Simscape và kiểm thử HIL.

### Chương 30: Giá trị cốt lõi của Powertrain Blockset (`31:30 – 31:37`)
- **`31:30`** Giá trị cốt lõi mà chúng tôi nhấn mạnh từ đầu là khả năng chạy mô phỏng nhanh hơn **50 đến 100 lần** so với thời gian thực, khả năng khám phá và tùy biến các ứng dụng tham chiếu theo đúng nhu cầu riêng, và tái sử dụng mô hình xuyên suốt toàn bộ vòng đời phát triển.
- **`31:37`** Tôi là Mike Sasena, Quản lý sản phẩm cho Powertrain Blockset, rất vui lòng giải đáp bất kỳ câu hỏi nào của các bạn.

### Chương 31: Tài nguyên bổ sung & Hỏi đáp (`31:45 – 32:07`)
- **`31:45`** Bạn cũng có thể liên hệ thông qua các kênh dịch vụ khách hàng hoặc hỗ trợ kỹ thuật thông thường của MathWorks; hôm nay còn có **Brad Heep**, kỹ sư ứng dụng chuyên trách sản phẩm, sẵn sàng hỗ trợ giải đáp. Ngay bây giờ tôi sẽ tiếp nhận các câu hỏi từ các bạn. Xin cảm ơn!
