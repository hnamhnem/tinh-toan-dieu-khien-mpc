Điền vào <strong>[biểu mẫu](https://www.mathworks.com/academia/student-challenge/mathworks-excellence-in-innovation-signup.html?tfa_1=Energy%20Management%20for%20a%202-Motor%20BEV%20using%20Model-Predictive%20Control&tfa_2=246)</strong> này để **đăng ký** ý định thực hiện dự án.

Điền vào <strong>[biểu mẫu](https://www.mathworks.com/academia/student-challenge/mathworks-excellence-in-innovation-submission-form.html?tfa_1=Energy%20Management%20for%20a%202-Motor%20BEV%20using%20Model-Predictive%20Control&tfa_2=246)</strong> này để **nộp** giải pháp của bạn cho dự án và đủ điều kiện nhận phần thưởng.

<table>
<td><img src="https://gist.githubusercontent.com/robertogl/e0115dc303472a9cfd52bbbc8edb7665/raw/BEV.jpg"  width=500 /></td>
<td><p><h1>Quản lý năng lượng cho xe điện BEV 2 động cơ sử dụng Điều khiển dự báo mô hình (MPC)</h1></p>
<p>Phát triển thuật toán Điều khiển dự báo mô hình (Model-Predictive Control - MPC) để phân bổ mô-men xoắn tối ưu trong hệ truyền động của xe điện dùng pin (BEV) 2 động cơ.</p>
</table>

## Động lực

Sản lượng xe điện (EV) đang tăng nhanh nhờ nhu cầu của khách hàng, các thay đổi chính sách toàn cầu và những cải tiến trong công nghệ pin. Ước tính doanh số EV có thể đạt 33% thị phần toàn cầu vào năm 2028 [Reuters](https://www.reuters.com/business/autos-transportation/electric-vehicles-could-take-33-global-sales-by-2028-alixpartners-2022-06-22/).  
Nhiều kiến trúc hệ truyền động của EV hiện đang tích hợp nhiều hơn 1 động cơ điện để bổ sung dẫn động bốn bánh, cải thiện khả năng tăng tốc hoặc thêm khả năng điều khiển phương ngang cho xe.  
Để giảm mức tiêu thụ năng lượng và tối đa hóa quãng đường di chuyển của EV, việc vận hành đồng thời nhiều động cơ điện một cách tối ưu nhất có thể trên nhiều điều kiện vận hành và môi trường khác nhau là điều rất cần thiết.  
Các chiến lược điều khiển giám sát quản lý năng lượng hiện tại có thể chưa áp dụng các phương pháp tối ưu hóa chính quy. Thuật toán Điều khiển dự báo mô hình (MPC) đã cho thấy nhiều triển vọng trong bài toán quản lý năng lượng cho các hệ truyền động điện hóa [1].

## Mô tả dự án

Đối với dự án này, kiến trúc xe điện 2 động cơ sau đây được đề xuất:

<img align="center" src="pics/EVmodel.png" width="600">

Làm việc với các công cụ [Powertrain Blockset™](https://www.mathworks.com/products/powertrain.html) và [Model-Predictive Control Toolbox™](https://www.mathworks.com/products/model-predictive-control.html) để phát triển mô hình xe và thuật toán Điều khiển dự báo mô hình bằng MATLAB® và Simulink®. Kiểm thử và mô phỏng mô hình trên nhiều chu trình lái khác nhau để định lượng mức độ cải thiện so với bộ điều khiển cơ sở (baseline controller).

Các bước gợi ý:
1. Làm quen với các ví dụ của Powertrain Blockset được liệt kê trong mục Tài liệu nền tảng bên dưới.
2. Tải/tạo mô hình xe BEV 2 động cơ từ Powertrain Blockset. Bạn sẽ cần MATLAB phiên bản R2023a trở lên và giấy phép (license) cho Powertrain Blockset. Dưới đây là các bước để tạo mô hình:
    1. Mở MATLAB và vào tab **Apps**. Trong mục **Automotive**, mở ứng dụng **Virtual Vehicle Composer (VVC)**.
    2. Trong ứng dụng VVC, chọn **‘New’**. Sau đó chọn **‘Electric Vehicle 2EM’** cho kiến trúc hệ truyền động (*Powertrain architecture*).

       <img align="center" src="pics/VVCapp_model.png" width="600">

    3. Chọn **Simulink** cho mẫu mô hình (*Model template*) và động lực học dọc (*longitudinal vehicle dynamics*) như hình minh họa. Sau đó nhấn nút **Configure**.
    4. Trong tab **Data and Calibration** của ứng dụng VVC, người dùng có thể tùy chọn thiết lập tham số cho xe hoặc sử dụng các giá trị mặc định.
    5. Nhấn nút **‘Virtual Vehicle’** trên menu của ứng dụng VVC để tạo mô hình xe BEV 2 động cơ.
3. Chạy mô hình và xem kết quả đầu ra trong khối scope nằm trong hệ thống con **Visualization**. Làm quen với các đáp ứng động học của mô hình vòng kín này khi mô phỏng theo một chu trình lái.
4. Thiết kế thuật toán MPC tuyến tính hoặc phi tuyến bằng Model-Predictive Control Toolbox.
    - Ví dụ: bộ điều khiển MPC có thể được thiết kế để phân bổ mô-men xoắn tối ưu, giảm tiêu thụ năng lượng đồng thời tối đa hóa quãng đường di chuyển.
5. Tích hợp thuật toán MPC vào một *model reference* hoạt động với bước thời gian cố định (*fixed-time step*) 10 ms (sử dụng bộ điều khiển xe hiện có làm tham chiếu).
6. Đánh giá thuật toán MPC của bạn trong mô hình xe với các chu trình lái WLTP Class 3 và HWFET thông qua khối [Drive Cycle Source](https://www.mathworks.com/help/autoblks/ref/drivecyclesource.html) trong Simulink (bạn cũng có thể cần cài đặt thêm tiện ích bổ sung Drive Cycle Source để tải các chu trình WLTP3 và HWFET). Trình bày mức cải thiện theo các chỉ số tiêu thụ năng lượng hoặc MPGe so với bộ điều khiển cơ sở. Đồng thời chứng minh rằng các ràng buộc đã thiết lập của thuật toán MPC không bị vi phạm. Như một bước kiểm chứng (*validation*), hãy chạy bộ điều khiển trên các chu trình lái khác (ví dụ: FTP75, US06).

Các hướng mở rộng dự án:
1. Khám phá các cách khác để tối ưu hóa các thành phần hệ truyền động, bao gồm tỷ số truyền vi sai, đường đặc tính mô-men xoắn theo tốc độ của động cơ và lựa chọn kích cỡ/dung lượng pin.

Các nội dung nghiên cứu nâng cao:
1. Khảo sát khả năng chạy thời gian thực (*real-time*) của thuật toán MPC bằng hệ thống mô phỏng Phần cứng trong vòng lặp (*Hardware-In-Loop* - HIL) như Speedgoat, dSPACE hoặc National Instruments. Các thuật toán MPC thường đòi hỏi nhiều tài nguyên tính toán hơn và bắt buộc phải thực thi được theo thời gian thực để điều khiển xe thực tế. Hãy thử triển khai MPC lên một bộ vi xử lý nhúng.
2. Thử nghiệm các kiến trúc hệ truyền động khác. Dưới đây là 2 gợi ý:
    1. Hai động cơ điện lắp trên cùng một trục (mỗi động cơ dẫn động một bánh xe). Nghiên cứu các phương pháp điều khiển động lực học phương ngang gọi là điều hướng mô-men xoắn (*torque vectoring*), trong đó các động cơ được điều khiển để tạo ra mô-men xoay thân xe (*yaw moment*) khi vào cua. Phát triển bộ điều khiển MPC cho trường hợp này.
    2. Triển khai hộp số 2 cấp trên động cơ cầu sau. Biến điều khiển cấp số sẽ được đưa ra từ bộ điều khiển MPC, biến bài toán này trở thành bài toán tối ưu hỗn hợp số nguyên (*mixed-integer problem*).

## Tài liệu nền tảng

- [Mô hình hóa và mô phỏng hệ thống ô tô bằng Powertrain Blockset](https://www.mathworks.com/videos/model-and-simulate-automotive-systems-using-powertrain-blockset-1506349847101.html) ([Bản dịch tiếng Việt đầy đủ](docs/video-powertrain-blockset-vi.md))
- [Chuỗi video Xe điện lai (Hybrid Electric Vehicles) của MathWorks (6 tập)](https://www.mathworks.com/videos/series/hybrid-electric-vehicles.html) ([Bản dịch Tập 1–3](docs/series-hev-part1-3-vi.md) | [Bản dịch Tập 4–6 & File Exchange #72323](docs/series-hev-part4-6-vi.md))
- [Mô phỏng toàn xe để lựa chọn hệ truyền động điện hóa](https://www.mathworks.com/videos/full-vehicle-simulation-for-electrified-powertrain-selection--1558699980124.html) ([Bản dịch tiếng Việt từ mô tả & bộ slide chính thức 38 trang](docs/video-electrified-powertrain-selection-vi.md))
- [Chuỗi bài giảng kỹ thuật về Điều khiển dự báo mô hình (Model Predictive Control Tech Talks — 10 phần)](https://www.mathworks.com/videos/series/understanding-model-predictive-control.html) ([Bản dịch Phần 1–7](docs/series-understanding-mpc-part1-7-vi.md) | [Bản dịch Phần 8–10](docs/series-understanding-mpc-part8-10-vi.md))
- [Mô hình không gian trạng thái (State-Space Model) — kênh CAA](https://www.youtube.com/watch?v=V4WB_1K4H4I) ([Bài giảng & biên tập đầy đủ công thức](docs/video-khong-gian-trang-thai-vi.md))
- [Điều khiển dự báo (Model Predictive Control - MPC) — kênh CAA](https://www.youtube.com/watch?v=NqKUZbF3WYA) ([Bài giảng & biên tập đầy đủ công thức](docs/video-dieu-khien-du-bao-mpc-vi.md))
- [Tài liệu Model Predictive Control Toolbox](https://www.mathworks.com/help/mpc/)

Tài liệu đọc thêm gợi ý:

[1] Luca Cavanini et al, “Processor-In-the-Loop Demonstration of MPC for HEV’s Energy Management System”, 10th IFAC Symposium Advances in Automotive Control, August 28-31 2022, The Ohio State University, Columbus Ohio, USA

## Tác động

Giảm mức tiêu thụ năng lượng trong khi vẫn duy trì hiệu suất động cơ tốt nhất.

## Chuyên môn đạt được

Phát triển bền vững và Năng lượng tái tạo, Ô tô, Điều khiển, Điện khí hóa, Mô hình hóa và Mô phỏng

## Độ khó dự án

Thạc sĩ, Tiến sĩ

## Thảo luận dự án

[Diễn đàn thảo luận chuyên biệt](https://github.com/mathworks/MathWorks-Excellence-in-Innovation/discussions/83) để đặt/trả lời câu hỏi, bình luận hoặc chia sẻ ý tưởng giải pháp cho dự án này.

## Mã số dự án

246
