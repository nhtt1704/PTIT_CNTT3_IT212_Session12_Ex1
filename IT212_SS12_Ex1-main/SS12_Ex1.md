# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ (BUSINESS ANALYSIS DOCUMENT)
## Dự án: Số hóa quy trình mở tài khoản qua eKYC (ABC Bank Onboarding)
**Người thực hiện:** Senior Business Analyst (FinTech / Digital Banking)
**Mục tiêu:** Đạt tỷ lệ tự động hóa tối đa (Zero manual operation - STP: Straight-Through Processing)

---

## 1. Actors (Các Tác nhân tham gia hệ thống)

Để đạt được mục tiêu tự động hóa hoàn toàn, hệ thống cần có sự tham gia và tương tác chặt chẽ giữa các tác nhân người dùng và hệ thống tự động:

| Tác nhân (Actor) | Loại | Mô tả vai trò trong quy trình |
| :--- | :--- | :--- |
| **Khách hàng vãng lai (Customer/Prospect)** | Người dùng | Khách hàng mới chưa có thông tin tại ABC Bank, thực hiện đăng ký qua ứng dụng di động. |
| **Mobile Banking App (Frontend)** | Hệ thống | Ứng dụng trên điện thoại (iOS/Android), giao diện tương tác trực tiếp với khách hàng, thu thập hình ảnh và dữ liệu sinh trắc học. |
| **eKYC Engine / Gateway** | Hệ thống | Dịch vụ trung gian tích hợp các công nghệ AI: OCR (Trích xuất văn bản), Face Matching (So khớp khuôn mặt), Liveness Detection (Chống giả mạo sinh trắc học). |
| **Cơ sở dữ liệu Quốc gia / C06 / Telco / CIC** | Hệ thống ngoài | Hệ thống đối chiếu dữ liệu để xác thực tính hợp lệ của CCCD gắn chip (kết nối qua API Bộ Công an C06 hoặc các nhà mạng viễn thông/Trung tâm thông tin tín dụng). |
| **Core Banking System** | Hệ thống | Hệ thống lõi của ngân hàng, chịu trách nhiệm khởi tạo mã khách hàng (CIF) và cấp số tài khoản thanh toán (Current Account). |
| **Fraud & Risk System (AML/Blacklist)** | Hệ thống | Hệ thống tự động quét danh sách đen (Sanction list, PEP - Politically Exposed Persons) và chấm điểm rủi ro gian lận phòng chống rửa tiền. |
| **Kiểm soát viên Hậu kiểm (Back-office Agent)** | Người dùng | Nhân viên ngân hàng (chỉ tham gia xử lý các hồ sơ rơi vào luồng ngoại lệ/nghi vấn - Grey Zone). |

---

## 2. Business Flow (Luồng nghiệp vụ từng bước)

Dưới đây là luồng nghiệp vụ đi theo mô hình **Straight-Through Processing (STP)** hướng tới mục tiêu không cần con người phê duyệt nếu hồ sơ hợp lệ hoàn toàn.

### 2.1. Sơ đồ tuần tự (Sequence Flow)

```mermaid
sequenceDiagram
    autonumber
    actor Khách hàng as Customer
    participant App as Mobile App
    participant eKYC as eKYC Gateway
    participant Fraud as Fraud & AML System
    participant Core as Core Banking
    participant BO as Back-office (Exception)

    Khách hàng->>App: 1. Đăng ký SĐT/Email & xác thực OTP
    App->>Khách hàng: 2. Yêu cầu chụp CCCD (Mặt trước/sau)
    Khách hàng->>App: Chụp và gửi ảnh CCCD
    App->>eKYC: 3. Gửi ảnh CCCD để phân tích
    eKYC-->>App: Trả về thông tin OCR & kết quả kiểm tra thật/giả giấy tờ
    App->>Khách hàng: 4. Hiển thị thông tin OCR để khách hàng xác nhận/bổ sung
    Khách hàng->>App: Xác nhận thông tin chính xác
    App->>Khách hàng: 5. Yêu cầu quét Liveness (quay đầu, chớp mắt...)
    Khách hàng->>App: Thực hiện quét khuôn mặt trực tiếp
    App->>eKYC: Gửi video/ảnh Liveness & ảnh chân dung
    eKYC->>eKYC: So khớp khuôn mặt (Face Matching) & Kiểm tra thực thể sống (Liveness)
    
    rect rgb(240, 248, 255)
        Note over eKYC, Fraud: Đối chiếu chéo thông tin với Cơ sở dữ liệu Quốc gia (C06)
        eKYC-->>App: Trả về kết quả xác thực sinh trắc học
    end

    App->>Fraud: 6. Gửi thông tin định danh để quét rủi ro gian lận & AML
    
    alt Đạt điểm tin cậy cao (Green Zone)
        Fraud-->>App: Kết quả: An toàn (Pass)
        App->>Core: 7. Yêu cầu tạo CIF & Mở tài khoản tự động (STP)
        Core-->>App: Trả về Số tài khoản & Trạng thái kích hoạt thành công
        App->>Khách hàng: 8. Hiển thị thông tin tài khoản & Hướng dẫn sử dụng
    else Điểm tin cậy trung bình/nghi vấn (Grey Zone)
        Fraud-->>App: Kết quả: Cần kiểm tra (Review)
        App->>BO: Chuyển tiếp hồ sơ vào hàng đợi Hậu kiểm (Manual Approval)
        App->>Khách hàng: Thông báo hồ sơ đang được xử lý (Sẽ phản hồi trong 15-30 phút)
    else Điểm tin cậy thấp/Gian lận rõ ràng (Red Zone)
        Fraud-->>App: Kết quả: Từ chối (Reject)
        App->>Khách hàng: Thông báo từ chối mở tài khoản do không đáp ứng điều kiện
    end
```

### 2.2. Mô tả chi tiết luồng nghiệp vụ chính (Happy Path - STP)

1. **Bước 1: Xác thực Kênh liên lạc**: Khách hàng nhập SĐT và Email trên App. Hệ thống gửi OTP để kiểm tra quyền sở hữu thiết bị và kênh liên lạc.
2. **Bước 2: Thu thập tài liệu định danh (OCR)**: Khách hàng chụp 2 mặt CCCD gắn chip. Công nghệ OCR phân tích ký tự, đồng thời AI kiểm tra các dấu hiệu giả mạo giấy tờ vật lý (cắt ghép, chụp qua màn hình, scan...).
3. **Bước 3: Xác thực sinh trắc học & Đối chiếu**: Khách hàng quét khuôn mặt trực tiếp bằng camera trước. Công nghệ Liveness Detection đảm bảo đây là người thật đang thao tác. Hệ thống so khớp khuôn mặt này với ảnh trên CCCD (Face Matching) và gọi API đối chiếu với cơ sở dữ liệu quốc gia về dân cư (C06) hoặc dữ liệu sinh trắc học được NHNN quy định.
4. **Bước 4: Thẩm định rủi ro tự động (Risk & AML Screening)**: Hệ thống tự động đối chiếu thông tin khách hàng với cơ sở dữ liệu AML (Chống rửa tiền), danh sách cấm vận, PEP, và kiểm tra lịch sử thiết bị/hành vi để phát hiện gian lận.
5. **Bước 5: Kích hoạt dịch vụ tự động**: Khi điểm rủi ro ở mức tối thiểu và eKYC thành công 100%, Core Banking lập tức tạo mã CIF mới, mở tài khoản thanh toán và gửi thông tin đăng nhập dịch vụ ngân hàng số cho khách hàng.

---

## 3. Functional Requirements (Yêu cầu chức năng)

Để đáp ứng được luồng nghiệp vụ trên, các module hệ thống cần đáp ứng các chức năng cụ thể sau:

### 3.1. Module Đăng ký & Xác thực (Registration & OTP)
* **F-01**: Cho phép người dùng đăng ký thông tin liên hệ bằng Số điện thoại và Email định dạng chuẩn Việt Nam.
* **F-02**: Tự động tạo và gửi mã OTP qua SMS/Voice OTP/Email OTP với thời gian hiệu lực có cấu hình (ví dụ: 120 giây).
* **F-03**: Giới hạn số lần gửi lại OTP (Resend OTP) tối đa 3 lần/giờ để tránh spam và tấn công vét cạn.

### 3.2. Module Nhận diện Tài liệu (OCR & Fraud Document Detection)
* **F-04**: Tự động hướng dẫn khách hàng đặt CCCD vào đúng khung hình camera, hỗ trợ kiểm tra góc chụp trực tiếp (đủ ánh sáng, không mất góc, không lóa).
* **F-05**: Trích xuất toàn bộ trường dữ liệu trên CCCD (Số CCCD, Họ tên, Ngày sinh, Giới tính, Quê quán, Nơi thường trú, Ngày cấp, Ngày hết hạn).
* **F-06**: Cho phép khách hàng chỉnh sửa các trường thông tin sai lệch do OCR đọc lỗi nhưng lưu trữ lịch sử thay đổi để phân tích rủi ro.
* **F-07**: Tự động phát hiện giấy tờ giả mạo: phát hiện in ấn lại, chụp lại qua màn hình máy tính/điện thoại khác, hoặc giấy tờ bị tẩy xóa.

### 3.3. Module Nhận diện Khuôn mặt (Biometrics & Liveness Check)
* **F-08**: Thực hiện quét khuôn mặt động (Passive Liveness hoặc Active Liveness như yêu cầu khách hàng cử động đầu, chớp mắt, mỉm cười) để chứng minh chủ thể sống.
* **F-09**: So sánh ảnh tự chụp chân dung (Selfie) với ảnh trên CCCD gắn chip và trả về điểm tương đồng khuôn mặt (Confidence Score).
* **F-10**: Gọi kết nối API hệ thống Cơ sở dữ liệu quốc gia (C06) hoặc cơ sở dữ liệu lưu giữ chữ ký số/sinh trắc học tập trung để đối chiếu thông tin người dân.

### 3.4. Module Đánh giá Rủi ro & Phòng chống Rửa tiền (Risk Scoring & AML)
* **F-11**: Quét tự động danh sách PEP (Chính trị gia/người có liên quan) và Danh sách đen (Blacklist/Sanction List).
* **F-12**: Phát hiện các thiết bị giả mạo GPS, thiết bị đã root/jailbreak, hoặc chạy trên trình giả lập.
* **F-13**: Tự động phân loại hồ sơ thành 3 vùng xử lý dựa trên điểm tin cậy tổng hợp: Green (Duyệt tự động), Grey (Chờ kiểm tra thủ công), Red (Từ chối tự động).

### 3.5. Module Tích hợp Core Banking & Mở tài khoản
* **F-14**: Tự động kiểm tra trùng lặp thông tin (Số CCCD, SĐT) trên Core Banking trước khi khởi tạo.
* **F-15**: Thực hiện tạo mã CIF và Tài khoản thanh toán tự động theo thời gian thực (Real-time).
* **F-16**: Gửi SMS/Email chào mừng khách hàng kèm số tài khoản và liên kết kích hoạt ứng dụng.

### 3.6. Module Hậu kiểm (Back-office Portal - Hỗ trợ ngoại lệ)
* **F-17**: Cung cấp màn hình quản lý hồ sơ eKYC bị chuyển vào vùng xám (Grey Zone) để kiểm soát viên đối chiếu trực quan bằng mắt và bấm Duyệt/Từ chối.

---

## 4. Non-Functional Requirements (Yêu cầu phi chức năng)

Để đạt được mục tiêu số hóa hoàn toàn và đem lại trải nghiệm mượt mà không làm khách hàng rời bỏ ứng dụng (drop-off), hệ thống phải đáp ứng các tiêu chuẩn kỹ thuật khắt khe sau:

### 4.1. Hiệu năng & Khả năng chịu tải (Performance & Scalability)
* **NFR-01 (Thời gian phản hồi)**: 
  * Thời gian xử lý OCR: $\le 1.5$ giây.
  * Thời gian xử lý Face Match & Liveness Check: $\le 2.0$ giây.
  * Tổng thời gian từ lúc khách hàng hoàn tất đăng ký đến khi nhận được số tài khoản (luồng STP): $\le 60$ giây.
* **NFR-02 (Khả năng chịu tải)**: Hệ thống eKYC Gateway hỗ trợ tối thiểu $100\text{ TPS}$ (Transactions Per Second) tại thời điểm bình thường và chịu tải đỉnh (Peak load) lên tới $300\text{ TPS}$ mà không xảy ra lỗi nghẽn hệ thống.

### 4.2. Độ chính xác (Accuracy Metrics)
* **NFR-03 (FAR - False Acceptance Rate)**: Tỷ lệ chấp nhận sai (nhận diện nhầm người khác hoặc chấp nhận ảnh giả mạo) phải ở mức cực kỳ thấp: $\text{FAR} \le 0.001\%$ (1 trên 100,000 ca).
* **NFR-04 (FRR - False Rejection Rate)**: Tỷ lệ từ chối sai (người thật giấy tờ thật nhưng báo lỗi) cần tối ưu để không gây khó chịu cho người dùng: $\text{FRR} \le 1.5\%$.

### 4.3. Bảo mật & Tuân thủ pháp lý (Security & Compliance)
* **NFR-05 (Mã hóa truyền tải)**: Toàn bộ kết nối API giữa Mobile App -> API Gateway -> eKYC Engine -> Core Banking phải được mã hóa sử dụng giao thức HTTPS với mã hóa TLS 1.3.
* **NFR-06 (Bảo mật dữ liệu)**:
  * Hình ảnh CCCD và video chân dung lưu trữ tại máy chủ ngân hàng phải được mã hóa bằng thuật toán AES-256.
  * Không được lưu trữ ảnh chụp giấy tờ và dữ liệu sinh trắc học trực tiếp trên bộ nhớ đệm (Cache/Local Storage) của thiết bị di động của khách hàng sau khi phiên đăng ký kết thúc.
* **NFR-07 (Tuân thủ luật định)**: Hệ thống tuân thủ Luật An ninh mạng Việt Nam, Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân (GDPR của Việt Nam) và Thông tư 16/2020/TT-NHNN của Ngân hàng Nhà nước quy định về mở tài khoản thanh toán bằng phương thức điện tử.

### 4.4. Tính sẵn sàng & Khả năng phục hồi (Availability & Reliability)
* **NFR-08 (Uptime)**: Cam kết tính sẵn sàng của dịch vụ ở mức tối thiểu $99.9\%$, thời gian dừng hoạt động ngoài kế hoạch (Unplanned downtime) không quá 8.76 giờ/năm.

---

## 5. Assumptions & Business Rules (Giả định & Quy tắc nghiệp vụ)

### 5.1. Giả định nghiệp vụ (Assumptions)
* **A-01**: Khách hàng sở hữu điện thoại thông minh (Smartphone) có camera hoạt động bình thường, tối thiểu độ phân giải camera trước/sau từ 8MP trở lên để ảnh chụp đủ điều kiện OCR và Liveness Check.
* **A-02**: Hệ thống kết nối với Cơ sở dữ liệu quốc gia về dân cư (C06) hoạt động ổn định thông qua đơn vị trung gian được cấp phép, có SLA đảm bảo độ trễ phản hồi $\le 1.0$ giây.
* **A-03**: Khách hàng đang ở trong khu vực có kết nối mạng Internet ổn định (3G/4G/5G hoặc Wifi tốc độ tối thiểu 5 Mbps) khi thực hiện eKYC.

### 5.2. Quy tắc nghiệp vụ cốt lõi (Business Rules)

> [!IMPORTANT]
> Đây là các ràng buộc nghiệp vụ không thể thay đổi để đảm bảo tính pháp lý và giảm thiểu rủi ro vận hành của ngân hàng.

* **BR-01 (Độ tuổi hợp lệ)**: Chỉ chấp nhận công dân Việt Nam từ đủ 18 tuổi trở lên (tính theo ngày sinh trên CCCD đến ngày hiện tại) có năng lực hành vi dân sự đầy đủ.
* **BR-02 (Loại giấy tờ hợp lệ)**: Chỉ chấp nhận Căn cước công dân (CCCD) gắn chip còn thời hạn sử dụng. Không chấp nhận Chứng minh nhân dân (CMND) 9 số/12 số cũ hoặc Hộ chiếu (đối với luồng tự động số hóa hoàn toàn này).
* **BR-03 (Quy tắc duy nhất thông tin)**: Một số điện thoại chỉ được liên kết với một số định danh CCCD duy nhất trên toàn hệ thống ABC Bank. Một khách hàng (xác định bằng số CCCD) chỉ có một mã CIF duy nhất.
* **BR-04 (Hạn mức giao dịch tài khoản eKYC)**: Theo Thông tư 16/2020/TT-NHNN, tài khoản mở bằng eKYC trực tuyến chưa gặp mặt trực tiếp sẽ bị giới hạn tổng hạn mức giao dịch (ghi nợ - debit) qua tài khoản thanh toán ở mức tối đa **100 triệu đồng/tháng/khách hàng**. Nếu khách hàng muốn nâng hạn mức, họ bắt buộc phải ra quầy hoặc thực hiện cuộc gọi Video Call với nhân viên (Video KYC).
* **BR-05 (Quy tắc xử lý bất thường - Fallback)**:
  * Điểm tin cậy eKYC (OCR Confidence và Face Match Score) được chia thành:
    * **Từ $85\%$ trở lên**: Tự động chuyển qua luồng STP mở tài khoản không cần người duyệt.
    * **Từ $70\%$ đến dưới $85\%$ (Grey zone)**: Đẩy hồ sơ về hàng đợi duyệt của phòng Back-office. Khách hàng nhận thông báo chờ phê duyệt thủ công trong thời gian quy định (SLA tối đa 30 phút).
    * **Dưới $70\%$**: Từ chối trực tiếp trên ứng dụng, yêu cầu thực hiện lại quy trình hoặc ra quầy giao dịch gần nhất.

---

## 6. User Stories (Danh sách câu chuyện người dùng)

Các câu chuyện người dùng được phân loại theo từng đối tượng người dùng (Persona) để phục vụ cho việc phát triển các phân hệ Front-end, Back-end và các quy trình vận hành.

### 6.1. Phân hệ dành cho Khách hàng (Customer-Facing App)
* **US-01 (Xác thực OTP)**: 
  * **As a** Khách hàng vãng lai,
  * **I want to** nhận và nhập mã OTP gửi tới số điện thoại cá nhân của tôi khi bắt đầu đăng ký,
  * **So that** tôi có thể xác minh số điện thoại này thuộc quyền sở hữu của mình và tăng cường tính bảo mật cho hồ sơ.
  * *Tiêu chí nghiệm thu (Acceptance Criteria):*
    - Gửi OTP dạng SMS trong vòng $\le 10$ giây kể từ khi bấm gửi.
    - OTP gồm 6 chữ số, thời gian hiệu lực 120 giây.
    - Nếu nhập sai quá 3 lần liên tiếp, hệ thống khóa tạm thời luồng đăng ký của số điện thoại đó trong 15 phút.

* **US-02 (Chụp ảnh CCCD)**:
  * **As a** Khách hàng vãng lai,
  * **I want to** chụp ảnh 2 mặt của thẻ CCCD gắn chip bằng camera điện thoại của mình thông qua khung hình hướng dẫn trực quan,
  * **So that** hệ thống tự động nhận diện và điền các trường dữ liệu cá nhân của tôi mà tôi không cần gõ thủ công.
  * *Tiêu chí nghiệm thu (Acceptance Criteria):*
    - Hiển thị khung căn chỉnh tài liệu trên giao diện chụp ảnh.
    - Hệ thống tự động nhận biết độ mờ/nhòe, mất góc hoặc lóa sáng để yêu cầu khách hàng chụp lại ngay lập tức mà không cần gửi lên server phân tích.

* **US-03 (Xác nhận & Điều chỉnh OCR)**:
  * **As a** Khách hàng vãng lai,
  * **I want to** xem lại thông tin trích xuất từ CCCD hiển thị trên màn hình và sửa lại nếu hệ thống OCR nhận diện chưa chính xác,
  * **So that** hồ sơ thông tin cá nhân của tôi lưu tại ngân hàng hoàn toàn chính xác.
  * *Tiêu chí nghiệm thu (Acceptance Criteria):*
    - Hiển thị đầy đủ các trường thông tin trích xuất (Họ tên, số CCCD, Ngày sinh, Quê quán...).
    - Khách hàng được sửa các trường thông tin cơ bản, ngoại trừ Số CCCD, Ngày sinh, Giới tính (phải giữ nguyên theo kết quả OCR, nếu sai buộc chụp lại).
    - Lưu lại giá trị OCR gốc và giá trị khách hàng đã chỉnh sửa để phục vụ chấm điểm rủi ro.

* **US-04 (Xác thực sinh trắc học Liveness)**:
  * **As a** Khách hàng vãng lai,
  * **I want to** thực hiện quét chuyển động khuôn mặt trực tiếp bằng camera trước của điện thoại,
  * **So that** hệ thống xác thực tôi là người thật đang trực tiếp thao tác (không dùng ảnh chụp/video giả mạo) và so sánh khuôn mặt tôi với ảnh trên CCCD.
  * *Tiêu chí nghiệm thu (Acceptance Criteria):*
    - Hướng dẫn rõ ràng bằng âm thanh/văn bản/hình ảnh hoạt họa (ví dụ: quay trái, quay phải, nhìn thẳng).
    - Thời gian phản hồi kết quả so khớp khuôn mặt và thực thể sống không quá 3 giây.

* **US-05 (Nhận thông báo mở tài khoản thành công)**:
  * **As a** Khách hàng vãng lai,
  * **I want to** nhận được thông tin số tài khoản thanh toán và thông tin đăng nhập ứng dụng qua SMS/Email ngay khi eKYC được phê duyệt tự động,
  * **So that** tôi có thể đăng nhập vào ứng dụng và bắt đầu thực hiện giao dịch tài chính ngay lập tức.
  * *Tiêu chí nghiệm thu (Acceptance Criteria):*
    - Gửi tin nhắn chứa Số tài khoản, Tên đăng nhập và Hướng dẫn đăng nhập lần đầu ngay lập tức khi tạo tài khoản thành công trên Core Banking.

### 6.2. Phân hệ dành cho Nhân viên Vận hành (Back-office & Compliance)
* **US-06 (Danh sách chờ hậu kiểm)**:
  * **As a** Kiểm soát viên Hậu kiểm,
  * **I want to** xem danh sách các hồ sơ đăng ký mở tài khoản bị rơi vào vùng xám (Grey Zone) được sắp xếp theo thời gian thực và độ ưu tiên,
  * **So that** tôi có thể dễ dàng tiếp nhận và thẩm định hồ sơ cần xử lý thủ công.
  * *Tiêu chí nghiệm thu (Acceptance Criteria):*
    - Hiển thị danh sách hồ sơ với các thông tin: Mã hồ sơ, Họ tên, SĐT, Thời gian chờ, Điểm tin cậy sinh trắc học.
    - Thời gian cập nhật danh sách tự động theo thời gian thực (Real-time polling/Websocket).

* **US-07 (Đối chiếu & Ra quyết định phê duyệt)**:
  * **As a** Kiểm soát viên Hậu kiểm,
  * **I want to** xem chi tiết một hồ sơ nghi vấn bao gồm: ảnh chụp CCCD gốc, ảnh chụp chân dung live, thông tin OCR và các cảnh báo rủi ro từ hệ thống Fraud/AML,
  * **So that** tôi có thể đưa ra quyết định phê duyệt (Approve) hoặc từ chối (Reject) mở tài khoản cho khách hàng.
  * *Tiêu chí nghiệm thu (Acceptance Criteria):*
    - Giao diện đối chiếu hiển thị song song ảnh thẻ và ảnh selfie động để so sánh trực quan.
    - Cung cấp lý do từ chối mẫu từ hệ thống hoặc cho phép nhập lý do chi tiết gửi cho khách hàng.

* **US-08 (Cấu hình bộ quy tắc rủi ro)**:
  * **As a** Chuyên viên Quản trị rủi ro,
  * **I want to** cấu hình các ngưỡng điểm tin cậy eKYC (Thresholds) để tự động hóa phân luồng hồ sơ (Green, Grey, Red Zone) trực tiếp trên trang quản trị,
  * **So that** tôi có thể điều chỉnh nhanh chính sách rủi ro của ngân hàng mà không cần can thiệp mã nguồn.
  * *Tiêu chí nghiệm thu (Acceptance Criteria):*
    - Giao diện quản lý tham số: Ngưỡng STP (ví dụ: >= 85%), Ngưỡng Reject (ví dụ: < 70%).
    - Nhật ký lịch sử thay đổi tham số được lưu vết (Audit Trail) chi tiết để thanh tra nội bộ.

---

## 7. Use Cases (Danh sách ca sử dụng)

Các Use Case thể hiện tương tác chi tiết giữa các Actor và Hệ thống trong quy trình mở tài khoản eKYC.

### 7.1. UC-01: Đăng ký Mở tài khoản trực tuyến (Happy Path - STP)

* **Tác nhân chính (Primary Actor):** Khách hàng vãng lai.
* **Tác nhân hỗ trợ (Supporting Actors):** Mobile App, eKYC Gateway, Fraud & AML System, Core Banking.
* **Tiền điều kiện (Preconditions):** Khách hàng chưa có mã khách hàng (CIF) hay tài khoản thanh toán tại ABC Bank. Khách hàng đã tải App và kết nối mạng.
* **Hậu điều kiện (Postconditions):** Khách hàng được tạo CIF, mở tài khoản thanh toán thành công, và được gửi SMS/Email thông báo thông tin tài khoản.
* **Luồng chính (Basic Flow):**
  1. Khách hàng mở App, chọn chức năng "Mở tài khoản trực tuyến".
  2. Khách hàng nhập Số điện thoại, Email và bấm gửi.
  3. Hệ thống gửi mã OTP về số điện thoại; Khách hàng nhập OTP chính xác để xác thực.
  4. Hệ thống yêu cầu chụp ảnh CCCD gắn chip (Mặt trước, mặt sau). Khách hàng chụp và tải lên.
  5. Hệ thống gọi API OCR trích xuất thông tin cá nhân và hiển thị lên màn hình. Khách hàng xác nhận thông tin khớp đúng.
  6. Hệ thống yêu cầu thực hiện quét khuôn mặt để xác định thực thể sống (Liveness Check). Khách hàng làm theo hướng dẫn chuyển động khuôn mặt trước camera.
  7. Hệ thống so khớp khuôn mặt live và ảnh trên CCCD (Face Matching). Điểm tin cậy trả về đạt mức $90\%$ (đạt ngưỡng Green Zone $\ge 85\%$).
  8. Hệ thống gửi dữ liệu định danh của khách hàng sang hệ thống đối chiếu Cơ sở dữ liệu quốc gia (C06) để xác nhận giấy tờ thật và còn giá trị sử dụng.
  9. Hệ thống gửi thông tin định danh qua Fraud & AML System để quét danh sách đen (Blacklist/Sanction/PEP). Kết quả trả về: Hợp lệ (Pass).
  10. Hệ thống gọi API Core Banking thực hiện tạo CIF và tạo Số tài khoản thanh toán tự động cho khách hàng.
  11. Hệ thống gửi SMS/Email thông báo thông tin số tài khoản và thông tin đăng nhập. Giao diện ứng dụng chuyển sang màn hình thông báo mở tài khoản thành công.

* **Luồng thay thế & Ngoại lệ (Alternative & Exception Flows):**
  * **Alt 4a - Giấy tờ giả mạo/không hợp lệ:** Ở bước 4, nếu eKYC Gateway phát hiện giấy tờ bị chụp lại từ màn hình hoặc có vết tẩy xóa:
    * Hệ thống hiển thị cảnh báo lỗi giấy tờ không hợp lệ.
    * Yêu cầu khách hàng chụp lại giấy tờ gốc (Tối đa 3 lần). Nếu vượt quá số lần chụp lại, chuyển tiếp sang trạng thái từ chối (Từ chối mở tài khoản).
  * **Alt 7a - Sinh trắc học nằm trong vùng Grey Zone ($70\% \le \text{Score} < 85\%$):** 
    * Hệ thống ghi nhận trạng thái hồ sơ là "Chờ duyệt thủ công".
    * Chuyển hồ sơ vào hàng đợi hậu kiểm trên Portal Back-office (Kích hoạt UC-02).
    * Hiển thị thông báo trên App: *"Thông tin của quý khách đang được xử lý hậu kiểm, kết quả sẽ được gửi tới số điện thoại trong vòng tối đa 30 phút."*
  * **Alt 7b - Sinh trắc học nằm trong vùng Red Zone ($< 70\%$):**
    * Hệ thống từ chối tự động. Ghi nhận nhật ký lỗi.
    * Giao diện App hiển thị thông báo: *"Xác thực không thành công. Do điểm nhận diện khuôn mặt thấp, vui lòng thực hiện lại quy trình ở nơi đủ ánh sáng hoặc tới phòng giao dịch của ABC Bank để được hỗ trợ trực tiếp."*
  * **Alt 9a - Phát hiện nằm trong danh sách đen (PEP/AML Blacklist):**
    * Hệ thống từ chối mở tài khoản tự động.
    * Đánh dấu cờ nghi vấn gian lận trên cơ sở dữ liệu để kiểm soát chặt chẽ các yêu cầu đăng ký sau này.

### 7.2. UC-02: Phê duyệt hồ sơ hậu kiểm vùng xám (Manual Review & Approval)

* **Tác nhân chính (Primary Actor):** Kiểm soát viên Hậu kiểm (Back-office Agent).
* **Tác nhân hỗ trợ (Supporting Actors):** Portal Back-office, Core Banking, Notification System.
* **Tiền điều kiện (Preconditions):** Hồ sơ eKYC của khách hàng đã hoàn thành các bước quét thông tin và bị chuyển vào trạng thái "Chờ duyệt thủ công" (Grey Zone).
* **Hậu điều kiện (Postconditions):** Hồ sơ được duyệt thành công (tạo tài khoản khách hàng) hoặc bị từ chối mở tài khoản.
* **Luồng chính (Basic Flow):**
  1. Kiểm soát viên đăng nhập vào Portal Back-office.
  2. Hệ thống hiển thị danh sách hồ sơ cần hậu kiểm theo thứ tự thời gian nộp cũ nhất lên trước.
  3. Kiểm soát viên chọn xem chi tiết một hồ sơ khách hàng cụ thể.
  4. Hệ thống hiển thị:
     - Dữ liệu ảnh chụp CCCD gốc mặt trước/sau và thông tin OCR trích xuất tương ứng.
     - Ảnh chân dung selfie gốc và ảnh cắt chụp từ camera live khi thực hiện Liveness Check.
     - Điểm tin cậy so khớp (Face Matching Score) của hệ thống (Ví dụ: $78\%$).
     - Danh sách các cảnh báo (nếu có, ví dụ: "Khuôn mặt chụp thiếu sáng", "Khách hàng chỉnh sửa Ngày sinh so với OCR gốc").
  5. Kiểm soát viên tiến hành đối chiếu trực quan: nhận diện khuôn mặt của khách hàng có khớp với ảnh thẻ CCCD hay không.
  6. Kiểm soát viên đưa ra quyết định:
     * *Nếu quyết định Phê duyệt (Approve):* Kiểm soát viên nhấn nút "Approve". Hệ thống yêu cầu xác nhận. Hệ thống gọi API tự động tạo CIF và Tài khoản thanh toán trên Core Banking.
     * *Nếu quyết định Từ chối (Reject):* Kiểm soát viên chọn lý do từ chối (ví dụ: *"Thông tin cá nhân không khớp đúng"*, *"Ảnh chụp giấy tờ quá mờ không thể nhận diện"*) và nhấn nút "Reject".
  7. Hệ thống tự động kích hoạt gửi SMS/Email thông báo kết quả tương ứng cho khách hàng.
  8. Hệ thống lưu vết thao tác của Kiểm soát viên (User ID, hành động Approve/Reject, thời gian xử lý, lý do từ chối) vào Audit Log.

