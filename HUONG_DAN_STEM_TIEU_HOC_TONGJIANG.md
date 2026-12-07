# CẨM NANG HƯỚNG DẪN ỨNG DỤNG BỘ MÔ PHỎNG 3D TONGJIANG-LAB CHO GIÁO DỤC STEM TIỂU HỌC
*(Đã chuẩn hóa chuyển ngữ Tiếng Việt 100% theo Chương trình GDPT 2018 - Bộ GD&ĐT)*

---

## I. TỔNG QUAN VÀ BẢN VIỆT HÓA DÀNH CHO TIỂU HỌC

Để giải quyết rào cản tiếng Trung giúp giáo viên và các em học sinh tiểu học dễ dàng thao tác trên lớp, toàn bộ giao diện điều khiển, câu hỏi định hướng, các bước thực hành và thông báo hiện tượng đã được **Việt hóa chuẩn mực, ngôn từ trong sáng, gần gũi với lứa tuổi thiếu nhi**.

### Danh sách các bài giảng 3D đã được Việt hóa sẵn trong thư mục `courses_vn/`:

| STT | Tên bài học Tiếng Việt | File mô phỏng Việt hóa (Click để mở) | Môn học & Lớp (GDPT 2018) | Hoạt động STEM tích hợp |
|:---:|---|---|---|---|
| **1** | **Vòng tuần hoàn của nước trong tự nhiên** | [`courses_vn/water-cycle-step-vn.html`](file:///d:/projects/tongjiang-lab/courses_vn/water-cycle-step-vn.html) | **Khoa học Lớp 4** | STEM: Chế tạo *Túi Zip Vòng tuần hoàn nước mini* |
| **2** | **Sự chuyển động của Trái Đất, Ngày và Đêm** | [`courses_vn/earth-motion-step-vn.html`](file:///d:/projects/tongjiang-lab/courses_vn/earth-motion-step-vn.html) | **Tự nhiên & Xã hội 3**<br>**Khoa học Lớp 5** | STEM: Chế tạo *Mô hình Trái Đất quay & Đèn pin Mặt Trời* |
| **3** | **Lắp ráp mô hình phân tử 3D (Quả cầu - Que nối)** | [`courses_vn/ball-stick-step-vn.html`](file:///d:/projects/tongjiang-lab/courses_vn/ball-stick-step-vn.html) | **Khoa học Lớp 4** | STEM: *Nặn phân tử Nước & Khí Oxy bằng đất nặn* |

> **Cách dùng ngay:** Bạn chỉ cần **nháy đúp chuột vào bất kỳ file nào ở trên** (hoặc mở bằng trình duyệt Chrome/Edge/Cốc Cốc), bài học sẽ chạy ngoại tuyến (Offline) ngay lập tức với **giao diện 100% Tiếng Việt** mà không cần mạng Internet.

---

## II. NGUYÊN TẮC SƯ PHẠM: "CHUYỂN HÓA MÔ PHỎNG 3D THÀNH GIÁO CỤ TIỂU HỌC"

Bộ mô phỏng nguyên bản có nhiều bài tập và phương trình hóa học/vật lý nâng cao của cấp 3. Khi áp dụng cho lứa tuổi Tiểu học (6 – 11 tuổi), thầy cô chỉ cần thực hiện quy tắc **"3 GIỮ - 3 BỎ"**:

```mermaid
flowchart LR
    subgraph GIU ["★ 3 ĐIỀU GIỮ LẠI (Tập trung khai thác)"]
        G1["1. Khung cảnh 3D trực quan<br>(Xoay 360°, phóng to/thu nhỏ)"]
        G2["2. Thanh gạt thần kỳ<br>(Đổi ngày/đêm, nắng nóng, mưa to, gió thổi)"]
        G3["3. Hiện tượng tự nhiên thực tế<br>(Quan sát mây ngưng tụ, nước chảy, bóng nắng đổ)"]
    end

    subgraph BO ["✕ 3 ĐIỀU LƯỢC BỎ (Tránh gây quá tải)"]
        B1["1. Bỏ qua công thức toán / lý / hóa chuyên sâu"]
        B2["2. Bỏ qua các bài thi kiểm tra trắc nghiệm cấp 3"]
        B3["3. Bỏ qua các thuật ngữ kỹ thuật trừu tượng"]
    end

    GIU --> CLASS["TIẾT HỌC TRÊN LỚP TIỂU HỌC:<br>Chiếu Smart TV / Màn hình tương tác / Máy chiếu<br>Học sinh lên chạm màn hình hoặc di chuột để điều khiển"]
```

### Phương thức tổ chức lớp học:
- **Giáo viên đóng vai trò "Cơ trưởng":** Mở mô phỏng trên màn hình lớn (Smart TV, Bảng tương tác thông minh, Máy chiếu).
- **Học sinh thao tác trực tiếp:** Mời từng nhóm học sinh lên bảng vuốt màn hình cảm ứng hoặc dùng chuột để xoay chuyển không gian Trái Đất, kéo thanh trượt tạo gió, thả giọt mưa...
- **Kết nối thành hoạt động STEM thực tế:** Mô phỏng 3D đóng vai trò **"Khám phá kiến thức nền" (Bước E2 trong mô hình 5E)**, sau đó học sinh tự tay chế tạo mô hình thật bằng bìa carton, đất nặn, chai nhựa, túi zip.

---

## III. CHI TIẾT 3 GIÁO ÁN BÀI DẠY STEM TIỂU HỌC ĐIỂN HÌNH

---

### BÀI DẠY STEM SỐ 1: "VÒNG TUẦN HOÀN CỦA NƯỚC TRONG TÚI ZIP"
* **Môn học chủ đạo:** Khoa học Lớp 4 (Bài: *Nước trên Trái Đất và vòng tuần hoàn của nước*).
* **Công cụ 3D:** File đã Việt hóa [`courses_vn/water-cycle-step-vn.html`](file:///d:/projects/tongjiang-lab/courses_vn/water-cycle-step-vn.html)
* **Câu hỏi mở đầu bài học:** *"Nước sông ngày đêm đổ ra biển, tại sao nước biển không bao giờ tràn đầy?"*

#### Tiến trình hoạt động:
1. **Khám phá cùng mô phỏng 3D Tiếng Việt (15 phút):**
   - Giáo viên bấm vào **Bước 1: Toàn cảnh** $\rightarrow$ Cho cả lớp xem không gian 3D gồm biển xanh, mây trắng và dãy núi cao.
   - Bấm vào **Bước 2: Nước bốc hơi** $\rightarrow$ Kéo thanh trượt *"Ánh nắng Mặt Trời"*: Học sinh reo hò thích thú khi thấy những luồng hơi nước dày đặc từ mặt biển bay vút lên trời!
   - Bấm vào **Bước 4: Gió đưa mây** $\rightarrow$ Kéo thanh *"Gió thổi mây vào đất liền"*: Những đám mây xám xịt bay vào rừng cây và trút mưa xối xả.
   - Bấm vào **Bước 5: Nước ngấm đất** $\rightarrow$ Quan sát dòng nước ngầm trong lòng đất bí mật chảy về lại biển khơi.
2. **Nhiệm vụ thực hành STEM (35 phút):**
   - **Dụng cụ:** Mỗi nhóm nhận 1 túi Ziploc trong suốt (20x20 cm), bút dạ dầu màu xanh, 50ml nước pha màu thực phẩm xanh dương, băng keo trong.
   - **Thao tác:** Vẽ Mặt Trời, mây và mũi tên vòng tuần hoàn lên túi Zip $\rightarrow$ đổ nước màu vào đáy túi $\rightarrow$ kéo khóa miệng túi thật chặt $\rightarrow$ dán lên cửa kính lớp học nơi có ánh nắng.
   - **Kết quả quan sát:** Ánh nắng làm ấm nước trong túi, hơi nước bay lên đọng thành các hạt sương ở mép trên túi. Khi hạt nước đủ nặng, chúng trượt rơi xuống đáy túi tạo thành **"Cơn mưa nhân tạo mini"**.

---

### BÀI DẠY STEM SỐ 2: "TRÁI ĐẤT TỰ QUAY, HIỆN TƯỢNG NGÀY VÀ ĐÊM"
* **Môn học chủ đạo:** Tự nhiên & Xã hội Lớp 3 (*Trái Đất và Mặt Trời*) hoặc Khoa học Lớp 5 (*Sự chuyển động của Trái Đất*).
* **Công cụ 3D:** File đã Việt hóa [`courses_vn/earth-motion-step-vn.html`](file:///d:/projects/tongjiang-lab/courses_vn/earth-motion-step-vn.html)
* **Câu hỏi mở đầu bài học:** *"Cùng một thời điểm, tại sao nơi này là ban ngày, nơi khác là ban đêm?"*

#### Tiến trình hoạt động:
1. **Khám phá cùng mô phỏng 3D Tiếng Việt (15 phút):**
   - Mở màn hình: Trái Đất màu xanh biếc đang lơ lửng trong vũ trụ 3D, bên phải là các tia nắng vàng của Mặt Trời chiếu tới.
   - Bấm vào **Bước 1: Trái Đất tự quay quanh trục**: Cho học sinh kéo thanh gạt để thấy Trái Đất quay từ Tây sang Đông.
   - Bấm vào **Bước 3: Nửa Ngày - Nửa Đêm**: Một nửa Trái Đất đón ánh nắng là **Ban ngày** (trời sáng), nửa bị khuất bóng là **Ban đêm** (trời tối).
   - Xác định dải đất Việt Nam: Khi Trái Đất quay, Việt Nam bước ra khỏi bóng tối đón bình minh rực rỡ, trong khi nước Mỹ ở nửa bên kia đang là nửa đêm yên giấc.
2. **Nhiệm vụ thực hành STEM (35 phút):**
   - **Dụng cụ:** 1 quả bóng xốp tròn đường kính 8–10 cm, 1 que tre xiên qua tâm bóng làm trục nghiêng, bút sáp màu vẽ bản đồ Việt Nam, 1 chiếc đèn pin nhỏ làm Mặt Trời.
   - **Thực hành:** Tắt bớt đèn lớp học. Một bạn cầm đèn pin rọi cố định, một bạn xoay nhẹ que tre. Cả nhóm quan sát bóng tối di chuyển trên quả bóng và ghi nhận kết quả.

---

### BÀI DẠY STEM SỐ 3: "NẶN MÔ HÌNH PHÂN TỬ 3D BẰNG ĐẤT NẶN"
* **Môn học chủ đạo:** Khoa học Lớp 4 (*Thành phần của không khí*, *Khí Oxy, Khí Carbonic và Hơi nước*).
* **Công cụ 3D:** File đã Việt hóa [`courses_vn/ball-stick-step-vn.html`](file:///d:/projects/tongjiang-lab/courses_vn/ball-stick-step-vn.html)

#### Tiến trình hoạt động:
1. **Khám phá cùng mô phỏng 3D Tiếng Việt (15 phút):**
   - Mở mô phỏng: Cho học sinh dùng chuột hoặc vuốt tay xoay vòng phân tử 3D.
   - Nhận diện các "hạt nguyên tử sắc màu":
     - Quả cầu màu đỏ to: Hạt Oxy ($O$).
     - Quả cầu màu trắng nhỏ: Hạt Hydro ($H$).
     - Quả cầu màu đen: Hạt Carbon ($C$).
   - Học sinh quan sát phân tử Nước ($H_2O$): Gồm 1 quả đỏ gắn 2 quả trắng hai bên, các em thường reo lên vì trông giống hệt **đầu chú gấu Mickey đáng yêu**!
2. **Nhiệm vụ thực hành STEM (35 phút):**
   - **Dụng cụ:** Hộp đất nặn nhiều màu sắc, tăm tre ngắn làm que nối.
   - **Thực hành:** Vo các viên đất nặn tròn xoe rồi dùng que tăm cắm nối lại để chế tạo các mô hình:
     - **Mô hình Phân tử Nước ($H_2O$)**: 1 viên đỏ + 2 viên trắng.
     - **Mô hình Khí Oxy ($O_2$)**: 2 viên đỏ nối đôi.
     - **Mô hình Khí Carbonic ($CO_2$)**: 1 viên đen ở giữa + 2 viên đỏ hai bên.
   - Học sinh đặt sản phẩm lên bàn trưng bày và tự tin thuyết trình về các phân tử do chính tay mình tạo ra.

---

## IV. BẢNG HƯỚNG DẪN THAO TÁC TIẾNG VIỆT THÂN THIỆN CHO TRẺ EM

| Nút bấm trên màn hình | Nghĩa Tiếng Việt thân thiện cho học sinh | Ý nghĩa & Hành động |
|:---:|---|---|
| **Các nút: Bước 1, Bước 2...** | **Lộ trình từng bước** | Bấm để đổi sang từng cảnh hiện tượng thiên nhiên khác nhau |
| **Thanh trượt Slider** | **Thanh gạt thần kỳ** | Kéo sang phải/trái để tăng ánh nắng, gió thổi mạnh hoặc Trái Đất quay |
| **Nút [ ⛶ ]** | **Toàn màn hình** | Bấm để mở bài học tràn ngập toàn bộ màn hình Tivi/Máy chiếu |
| **Nút ↺** | **Làm lại từ đầu** | Đưa mô hình về vị trí ban đầu nếu các em lỡ xoay nghiêng |
| **Vuốt 1 ngón / Chuột trái** | **Bàn tay xoay 360 độ** | Xoay nhìn vòng quanh Trái Đất từ mọi góc độ |
| **Chụm 2 ngón / Lăn chuột** | **Kính lúp Phóng to / Thu nhỏ** | Nhìn cận cảnh giọt nước mưa hoặc thu nhỏ nhìn toàn cảnh thế giới |

---

## V. CÔNG CỤ TỰ ĐỘNG VIỆT HÓA THÊM CÁC BÀI HỌC KHÁC

Nếu quý thầy cô muốn tự động Việt hóa thêm bất kỳ bài học nào khác trong tổng số 54 bài của Tongjiang Lab:
1. Mở PowerShell hoặc Terminal tại thư mục `d:\projects\tongjiang-lab`.
2. Chạy lệnh:
   ```bash
   python translate_all.py
   ```
Toàn bộ các file bài học sẽ được chuyển ngữ và tự động xuất ra thư mục `courses_vn/` để sử dụng ngay lập tức!
