# HƯỚNG DẪN CHI TIẾT SỬ DỤNG VÀ PHÂN TÍCH ỨNG DỤNG GIÁO DỤC DỰ ÁN TONGJIANG-LAB

> **Dự án gốc:** [Tongjiang Lab (GitHub: smithjohn78390/tongjiang-lab)](https://github.com/smithjohn78390/tongjiang-lab)  
> **Trang trải nghiệm trực tuyến:** [https://lab.tongjiang.app](https://lab.tongjiang.app)  
> **Bản quyền:** [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)  
> **Tác giả:** Tongjiang (铜匠十点睡觉 / [@CopperForgeAI](https://x.com/CopperForgeAI))

---

## 1. TỔNG QUAN DỰ ÁN VÀ ĐẶC ĐIỂM CỐT LÕI

**Tongjiang Lab** là một bộ học liệu tương tác 3D khoa học mã nguồn mở đột phá, được xây dựng nhằm phục vụ giảng dạy các môn Khoa học tự nhiên và Địa lí. Hiện tại, dự án bao gồm **54 bài học tương tác hoàn chỉnh** thuộc 4 bộ môn:
- **Hóa học (Chemistry):** 25 bài
- **Địa lí (Geography):** 14 bài
- **Vật lí (Physics):** 10 bài
- **Sinh học (Biology):** 5 bài

### Các ưu điểm kỹ thuật và sư phạm vượt trội:
1. **Thiết kế Single-File HTML độc lập (Offline-first):**
   - Mỗi bài giảng là đúng **một file HTML duy nhất** có dung lượng chỉ khoảng 0.9 MB - 1.2 MB.
   - **Hoàn toàn không có phụ thuộc mạng ngoài (Zero External CDN):** Toàn bộ thư viện đồ họa 3D (Three.js), bộ giải thuật toán mô phỏng vật lí/hóa học, font, stylesheet, âm thanh, biểu đồ và icon đều được đóng gói trực tiếp bên trong file.
   - Nháy đúp chuột là mở được ngay trên trình duyệt (Chrome, Edge, Cốc Cốc, Firefox, Safari) mà không cần internet, không cần cài đặt Node.js hay máy chủ web.
2. **Mô phỏng 3D thời gian thực (Real-time Physics/Chemistry Engine):**
   - Không phải là video quay sẵn hay ảnh động GIF/mp4 đơn thuần, mà là một **thế giới mô phỏng 3D thực tế ảo**.
   - Người học và giáo viên có thể tự do dùng chuột hoặc màn hình cảm ứng để xoay 360 độ (Orbit), phóng to/thu nhỏ (Zoom), dịch chuyển góc nhìn (Pan).
3. **Bảng điều khiển tương tác tham số (Live Interactive Console):**
   - Cho phép tinh chỉnh trực tiếp các biến số thực nghiệm: thanh trượt nhiệt độ, áp suất, điện áp, lực kéo, góc nghiêng, lưu lượng khí, nồng độ dung dịch...
   - Toàn bộ đồ thị, dòng hạt, phản ứng và đồng hồ đo hiển thị biến đổi ngay lập tức theo thuật toán khoa học.
4. **Mô hình sư phạm định hướng giải quyết vấn đề (Inquiry-based Learning):**
   - Mỗi bài học bắt đầu bằng một **Câu hỏi chủ đạo (Guiding Question)** kích thích tò mò và tư duy phản biện.
   - Lộ trình bài học chia nhỏ thành **6 - 9 bước (Steps)** từ nhận diện thiết bị, phân tích chuỗi nguyên nhân - kết quả (Causal chain), quan sát hiện tượng vi mô/vĩ mô đến bước thử thách đánh giá cuối bài.
   - **Chế độ kiểm tra đóng vai (Role-play Exam):** Học sinh vào vai kỹ sư vận hành nhà máy ("Làm trưởng ca"), nhân viên phòng thí nghiệm, chuyên viên dự báo khí tượng để giải quyết sự cố, giữ ổn định hệ thống và nhận điểm đánh giá.
5. **Chế độ mặt cắt kỹ thuật & phân rã 3D (Exploded & Section View):**
   - Cung cấp tính năng tách rời từng bộ phận theo trục (Exploded view) của các thiết bị công nghiệp nặng (Lò cao luyện gang, Tháp tổng hợp amoniac Haber, Bình tiếp xúc sản xuất H2SO4) kèm bản vẽ thuyết minh kỹ thuật dạng axonometric (bản vẽ trục đo), giúp học sinh "nhìn xuyên" vào bên trong điều mà phòng thí nghiệm trường học không bao giờ làm được.

---

## 2. HƯỚNG DẪN CÀI ĐẶT VÀ SỬ DỤNG TẠI TRƯỜNG HỌC

### Cách 1: Sử dụng Ngoại tuyến (Offline) trực tiếp trên máy tính phòng học (Khuyên dùng)
Đây là phương án tối ưu nhất cho các trường học tại Việt Nam, đặc biệt là các phòng học chưa có đường truyền internet ổn định hoặc dùng máy tính kết nối máy chiếu / màn hình tương tác thông minh (Smart Board / TV thông minh):
1. Tải toàn bộ thư mục bài giảng trong thư mục `courses/` của dự án (hoặc tải gói zip từ [Releases](https://github.com/smithjohn78390/tongjiang-lab/releases/latest)).
2. Chép thư mục vào ổ cứng máy tính phòng học (ví dụ: `D:\BaiGiang3D\courses\`).
3. Nháy đúp chuột vào file HTML tương ứng (ví dụ: `haber-step.html` để học bài Tổng hợp Amoniac, `titration-step.html` để học bài Chuẩn độ acid-base). Trình duyệt mặc định sẽ lập tức mở bài học chạy mượt mà ở 60 FPS.

### Cách 2: Trải nghiệm Trực tuyến (Online) hoặc Nhúng vào Website trường học
- **Truy cập trực tiếp:** Mở trang web [https://lab.tongjiang.app](https://lab.tongjiang.app) và chọn bài học muốn xem.
- **Nhúng vào Website / Cổng thông tin điện tử trường học / Blog giáo viên:**
  Sử dụng thẻ `<iframe>` chuẩn HTML5:
  ```html
  <iframe 
    src="https://lab.tongjiang.app/haber-step" 
    width="100%" 
    style="aspect-ratio: 16/9; border: none; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);" 
    allow="fullscreen">
  </iframe>
  ```

### Cách 3: Triển khai trên Mạng nội bộ trường học (LAN School Server) hoặc Hệ thống LMS
Nếu trường có mạng nội bộ hoặc hệ thống học tập trực tuyến (Moodle, Canvas, Azota, Google Classroom, VNPT E-Learning, Viettel K12):
1. **Dùng Web Server nội bộ siêu nhẹ bằng Python:**
   Mở terminal tại thư mục `tongjiang-lab` và gõ:
   ```bash
   python -m http.server 8080
   ```
   Giáo viên và học sinh trong toàn trường truy cập qua địa chỉ: `http://<IP_MÁY_CHỦ>:8080/courses/`
2. **Đưa lên LMS (Moodle / Canvas):**
   Đăng tải các file HTML dưới dạng "File học liệu độc lập" hoặc nhúng URL nội bộ. Học sinh có thể tự thao tác trên máy tính bảng hoặc máy tính phòng vi tính trường.

### Cách 4: Hướng dẫn Việt hóa / Chuyển ngữ sang Tiếng Việt
Hiện tại giao diện các bài học đang dùng tiếng Trung (dự án hỗ trợ mở rộng ngôn ngữ). Để dịch sang Tiếng Việt phục vụ dạy học tại Việt Nam:
- Mỗi file HTML chứa chuỗi văn bản điều khiển dạng chuỗi Unicode UTF-16 escape (`\uXXXX`) hoặc chuỗi UTF-8 thông thường trong phần cấu hình đối tượng JavaScript (`C`, `T`, `K`, `steps`, `labels`, `intent`).
- Có thể dùng một script Python tự động quét và thay thế các từ khóa giao diện cốt lõi:
  - `目录` -> `Danh mục bài học`
  - `玩法` / `帮助` -> `Hướng dẫn tương tác`
  - `全屏` -> `Toàn màn hình`
  - `得分` -> `Điểm số`
  - `步骤` -> `Bước thực hành`
  - `考核` -> `Thử thách đánh giá`
  - `重置` -> `Làm lại`
  - Các nhãn thiết bị và câu hỏi định hướng của từng bài học.

---

## 3. PHÂN TÍCH PHẠM VI ÁP DỤNG TRONG GIÁO DỤC VIỆT NAM (THEO CHƯƠNG TRÌNH GDPT 2018)

Dựa trên chuẩn đầu ra và cấu trúc nội dung của **Chương trình Giáo dục Phổ thông 2018 (GDPT 2018)** do Bộ Giáo dục và Đào tạo ban hành, **Tongjiang Lab phù hợp từ 90% - 95% trực tiếp với cấp Trung học Phổ thông (THPT)**, đồng thời có thể khai thác rất hiệu quả ở **cấp THCS (môn KHTN & Lịch sử - Địa lí)** và **bậc Đại học / Cao đẳng Sư phạm, Kỹ thuật**.

### A. CẤP THPT (LỚP 10, LỚP 11, LỚP 12) — ĐỐI TƯỢNG TRỌNG TÂM LÝ TƯỞNG NHẤT

Chương trình GDPT 2018 ở cấp THPT phân hóa sâu sắc thành các môn học lựa chọn định hướng nghề nghiệp: Vật lí, Hóa học, Sinh học, Địa lí. Đây chính là không gian ứng dụng hoàn hảo nhất của Tongjiang Lab:

#### 1. Môn Hóa học THPT (Độ phủ: 25/25 bài học — Rất cao)
Trong chương trình Hóa học phổ thông Việt Nam, có nhiều nội dung mang tính trừu tượng cực cao, các thí nghiệm với khí độc nguy hiểm (Clo, NO2, SO2, Brom) hoặc các quy trình công nghiệp nặng mà nhà trường Việt Nam không thể tổ chức tham quan hay thực nghiệm:
- **Hóa học Lớp 10:**
  - *Tốc độ phản ứng hóa học (`rate-step`):* Khảo sát trực quan ảnh hưởng của nồng độ, nhiệt độ, chất xúc tác đến va chạm hiệu quả giữa các phân tử.
  - *Halogen (`chlorine-step`, `bromine-step`):* Điều chế và tính chất clo, khai thác brom từ nước biển bằng thổi khí. Giúp học sinh quan sát màu sắc, bình phản ứng và hệ thống hấp thụ khí độc an toàn tuyệt đối.
  - *Cấu tạo nguyên tử & Quang phổ (`flame-step`):* Thí nghiệm thử màu ngọn lửa của ion kim loại kiềm/kiềm thổ và quang phổ phát xạ nguyên tử.
- **Hóa học Lớp 11:**
  - *Cân bằng hóa học & Tổng hợp Ammonia (`haber-step`, `ammonia-step`, `equilibrium-step`):* Đây là bài học kinh điển trong SGK Hóa 11. Mô phỏng của Tongjiang Lab cho phép điều chỉnh nhiệt độ (450°C), áp suất (200 bar), xúc tác Fe và xem chu trình tuần hoàn khí N2, H2 chưa phản ứng. Thí nghiệm đài phun nước của NH3 minh họa độ tan khổng lồ của amoniac trong nước.
  - *Cân bằng ion trong dung dịch & Chuẩn độ (`titration-step`, `hydrolysis-step`, `conductivity-step`):* Học sinh được tự tay vặn khóa buret chuẩn độ dung dịch HCl - NaOH, theo dõi bước nhảy pH, đổi màu chỉ thị và khảo sát sự thủy phân của muối, bản chất phản ứng ion.
  - *Hợp chất Lưu huỳnh & Nitơ (`sulfur-step`, `sulfuric-step`, `nitric-lab-step`):* Quy trình tiếp xúc sản xuất H2SO4 3 giai đoạn (đốt quặng pyrite/S -> oxy hóa SO2 trên xúc tác V2O5 -> hấp thụ SO3 bằng H2SO4 đặc tạo oleum); Phản ứng của HNO3 đặc và loãng với Cu sinh ra khí nâu đỏ NO2 hoặc khí không màu NO.
  - *Cấu trúc hợp chất hữu cơ (`ball-stick-step`):* Lắp ráp mô hình quả cầu - que nối (ball-and-stick) của hydrocarbon và dẫn xuất, trực quan hóa cấu trúc không gian 3D, đồng phân hình học.
- **Hóa học Lớp 12:**
  - *Đại cương kim loại & Luyện kim (`blast-furnace-step`, `smelting-step`):* Toàn bộ cấu trúc bên trong của lò cao luyện gang (nạp quặng hematit, than cốc, đá vôi, luồng gió nóng, phân tầng nhiệt độ, xỉ gang và gang lỏng tháo ra ở đáy lò) và phương pháp nhiệt nhôm, điện phân Al2O3 nóng chảy.
  - *Điện hóa học (`galvanic-step`, `electrolysis-step`, `chlor-alkali-step`):* Cấu tạo và cơ chế hoạt động của Pin Volta, Pin Daniell có cầu muối; Điện phân dung dịch CuCl2; Quy trình điện phân màng trao đổi cation sản xuất xút (NaOH) và clo trong công nghiệp clo-kiềm.
  - *Ăn mòn kim loại & Dự án STEM (`corrosion-step`):* Cơ chế ăn mòn điện hóa hấp thụ oxy và chế tạo miếng dán giữ nhiệt (hand warmer) từ bột sắt, than hoạt tính, muối ăn — rất khớp với yêu cầu dạy học STEM trong GDPT 2018.
  - *Kim loại kiềm & Sắt (`sodium-step`, `iron-step`, `hou-soda-step`):* Tính chất của Na, cách xử lý đám cháy kim loại kiềm; Chuyển hóa số oxi hóa Fe(0) -> Fe(+2) -> Fe(+3); Phương pháp sản xuất soda của Hầu Đức Bảng (bài toán tuần hoàn NH4Cl và NaHCO3).

#### 2. Môn Địa lí THPT (Độ phủ: 14/14 bài học — Xuất sắc)
Phần Địa lí tự nhiên đại cương (Lớp 10) và Chuyên đề biến đổi khí hậu (Lớp 11, 12) là nơi Tongjiang Lab phát huy sức mạnh đồ họa 3D mạnh mẽ nhất:
- **Địa lí Lớp 10 (Chương trình cốt lõi):**
  - *Hệ quả chuyển động của Trái Đất (`earth-motion-step`, `insolation-step`):* Trực quan hóa góc nghiêng trục Trái Đất (66°33'), chuyển động biểu kiến hàng năm của Mặt Trời giữa hai đường chí tuyến, hiện tượng ngày đêm dài ngắn theo mùa và 5 vành đai nhiệt.
  - *Khí quyển (`heating-step`, `thermal-step`, `wind-step`, `circulation-step`):* Quá trình truyền nhiệt bức xạ mặt trời - mặt đất; Mô hình đối lưu nhiệt sinh ra gió đất - gió biển; Hoàn lưu 3 vòng kinh tuyến (Hadley, Ferrel, Vòng cực) cùng các đai khí áp và gió Tín phong, gió Tây ôn đới.
  - *Thủy quyển (`water-cycle-step`, `currents-step`, `enso-step`):* Vòng tuần hoàn nước quy mô toàn cầu; Các dòng hải lưu nóng/lạnh và tác động đến khí hậu duyên hải; Cơ chế tương tác đại dương - khí quyển sinh ra hiện tượng El Niño và La Niña dị thường.
  - *Thạch quyển & Địa mạo (`tectonic-step`, `river-step`, `karst-step`):* Vận động nội lực uốn nếp tạo núi, đứt gãy sụt lún; Quá trình dòng chảy xâm thực tạo thung lũng chữ V ở thượng lưu, bãi bồi khúc quanh ở trung lưu và tam giác châu ở hạ lưu; Quá trình hòa tan đá vôi tạo hang động Karst (rất thực tế cho học sinh Việt Nam khi liên hệ với Di sản Vịnh Hạ Long, Vườn quốc gia Phong Nha - Kẻ Bàng).
  - *Thổ nhưỡng (`soil-step`):* Phẫu diện thẳng đứng của đất, phân tầng đất từ đá mẹ, tầng phong hóa, tầng tích tụ đến tầng thảm mục hữu cơ.
- **Chuyên đề Địa lí Lớp 10 & 12:**
  - *An ninh môi trường & Biến đổi khí hậu (`carbon-step`):* Kịch bản phát thải khí nhà kính, mực nước biển dâng, vòng tuần hoàn carbon và an ninh toàn cầu.

#### 3. Môn Vật lí THPT (Độ phủ: 10/10 bài học — Chuẩn mực thí nghiệm thực hành)
Các bài Vật lí trong dự án bám sát trực tiếp vào các bài thực hành định lượng và hiện tượng khó quan sát bằng mắt thường:
- **Vật lí Lớp 10:**
  - *Động lực học chất điểm (`accel-force-step`):* Thí nghiệm xe lăn trên đệm khí khảo sát định luật 2 Newton ($a = F/m$), có bảng số liệu và đồ thị khớp nối lý thuyết.
  - *Bảo toàn cơ năng (`energy-step`):* Khảo sát chuyển hóa giữa thế năng trọng trường và động năng, nghiệm định luật bảo toàn cơ năng khi bỏ qua ma sát.
  - *Chuyển động ném ngang (`projectile-step`):* Phân tích chuyển động ném ngang thành hai chuyển động thành phần: thẳng đều theo phương ngang Ox và rơi tự do theo phương thẳng đứng Oy.
  - *Lực hướng tâm (`centripetal-step`):* Khảo sát mối liên hệ giữa lực hướng tâm với khối lượng, bán kính quay và tốc độ góc ($F_{ht} = m\omega^2 r$).
- **Vật lí Lớp 11:**
  - *Điện tích & Điện trường (`capacitor-step`):* Khảo sát mạch nạp và phóng điện của tụ điện, điện tích và năng lượng điện trường dự trữ.
  - *Dòng điện không đổi (`emf-step`):* Bài thực hành bắt buộc đo suất điện động $E$ và điện trở trong $r$ của nguồn điện bằng phương pháp vôn-kế và ampe-kế (đồ thị $U - I$).
  - *Từ trường (`current-field-step`):* Mô phỏng vector cảm ứng từ $ec{B}$ và đường sức từ 3D bao quanh dây dẫn thẳng, cuộn dây tròn và ống dây hình trụ mang dòng điện.
- **Vật lí Lớp 12 (Chương trình GDPT 2018 mới):**
  - *Lượng tử ánh sáng (`photoelectric-step`):* Thí nghiệm hiệu ứng quang điện ngoài với tế bào quang điện kim loại (chùm sáng đơn sắc, hiệu điện thế hãm $U_h$, công thoát $A$, tần số giới hạn $f_0$).
  - *Vật lí nhiệt & Thuyết động học phân tử (`brownian-step`):* Quan sát hạt phấn hoa dao động hỗn loạn dưới kính hiển vi do các phân tử nước va chạm bất đối xứng, hiện tượng khuếch tán giữa hai chất khí.
  - *Cảm ứng điện từ (`self-induction-step`):* Hiện tượng tự cảm khi đóng/ngắt mạch cuộn cảm, dòng điện Foucault trong khối kim loại và hiệu ứng phanh điện từ.

#### 4. Môn Sinh học THPT (Độ phủ: 5/5 bài học — Sinh học tế bào & Sinh lí học)
- **Sinh học Lớp 10:**
  - *Tế bào học (`plasmolysis-step`, `transport-step`):* Quan sát tế bào biểu bì lá cây khi cho vào môi trường ưu trương (co nguyên sinh - màng sinh chất tách khỏi thành cellulose) và môi trường nhược trương (phản co nguyên sinh); Cơ chế khuếch tán đơn giản, khuếch tán tăng cường qua kênh protein và vận chuyển chủ động tiêu tốn ATP.
  - *Phân bào (`mitosis-step`):* Mô phỏng bài thực hành tiêu bản hiển vi rễ hành: Học sinh dịch chuyển vi trường kính hiển vi để nhận diện các kì của nguyên phân (kì đầu, kì giữa, kì sau, kì cuối).
  - *Enzyme (`enzyme-step`):* Khảo sát ảnh hưởng của nhiệt độ và độ pH đến tốc độ phản ứng xúc tác của enzyme catalase hoặc amylase.
- **Sinh học Lớp 11:**
  - *Cảm ứng ở động vật (`impulse-step`):* Cơ chế phát sinh điện thế nghỉ (bơm Na-K), đảo cực và tái phân cực tạo điện thế hoạt động, sự lan truyền xung thần kinh trên sợi trục có bao myelin và không có bao myelin.

---

### B. CẤP TRUNG HỌC CƠ SỞ (THCS — LỚP 6, 7, 8, 9) — HỌC LIỆU MỞ RỘNG VÀ HỖ TRỢ TRỰC QUAN

Ở cấp THCS, học sinh học các môn tích hợp **Khoa học Tự nhiên (KHTN)** và **Lịch sử & Địa lí**. Tongjiang Lab có thể được sử dụng chọn lọc làm công cụ minh họa sinh động:
1. **Môn Lịch sử & Địa lí 6:**
   - Sử dụng các bài: `earth-motion-step` (chuyển động tự quay và quanh Mặt Trời của Trái Đất, ngày đêm), `water-cycle-step` (vòng tuần hoàn nước), `tectonic-step` (núi lửa, động đất, mảng kiến tạo), `karst-step` (hang động đá vôi).
2. **Môn Khoa học Tự nhiên 8 & 9:**
   - *KHTN 8:* Các bài về lực và biến dạng, áp suất khí quyển, tốc độ phản ứng, sự phân hủy/tổng hợp chất, chuyển động nhiệt của phân tử.
   - *KHTN 9:* Các bài về sản xuất gang thép (`blast-furnace-step`), năng lượng cơ học và công cơ học (`energy-step`), từ trường của dòng điện và nam châm điện (`current-field-step`), quan sát nhiễm sắc thể và nguyên phân (`mitosis-step`).
- *Lưu ý với cấp THCS:* Học sinh THCS chưa cần đi sâu vào các công thức vi phân, phương trình nhiệt động phức tạp; giáo viên chỉ cần sử dụng giao diện 3D để học sinh quan sát chuyển động và hiện tượng bản chất.

---

### C. BẬC CAO ĐẲNG / ĐẠI HỌC VÀ ĐÀO TẠO GIÁO VIÊN

1. **Khối trường Sư phạm (ĐH Sư phạm Hà Nội, ĐH Sư phạm TP.HCM, ĐH Giáo dục - ĐHQGHN...):**
   - Là nguồn học liệu số mẫu chuẩn mực để sinh viên sư phạm Vật lí, Hóa học, Sinh học, Địa lí học tập cách thiết kế bài giảng điện tử, bài giảng STEM/STEAM, và nghiên cứu phương pháp dạy học tương tác hiện đại.
2. **Khối Đại học Kỹ thuật, Công nghệ Hóa học, Môi trường, Địa chất, Y Dược:**
   - Dùng làm mô hình giới thiệu nhập môn (Introductory Simulator) về các tháp phản ứng công nghiệp (Haber, lò cao luyện kim, điện phân màng ngăn clo-kiềm, khí hóa than) và sinh lí thần kinh (xung thần kinh, synap).

---

## 4. BẢNG DANH MỤC TOÀN BỘ 54 BÀI HỌC VÀ ÁNH XẠ CHƯƠNG TRÌNH VIỆT NAM

Dưới đây là bảng tổng hợp toàn bộ 54 bài giảng 3D, phân chia chi tiết theo 4 môn học:


### VẬT LÍ (10 Bài)

| STT | Tên bài học (Tiếng Việt) | File mô phỏng | Số bước | Phù hợp cấp lớp (GDPT 2018) | Nội dung & Khả năng áp dụng thực tế |
|:---:|---|---|:---:|:---:|---|
| 1 | **Hiệu ứng quang điện & Lượng tử ánh sáng**<br>_(光电效应)_ | `courses/photoelectric-step.html` | 9 | **Lớp 12** | Vật lí hạt nhân & Lượng tử ánh sáng (Thuyết lượng tử, hiện tượng quang điện ngoài, tế bào quang điện) |
| 2 | **Khảo sát quá trình nạp và phóng điện của tụ điện**<br>_(观察电容器的充放电)_ | `courses/capacitor-step.html` | 9 | **Lớp 11** | Điện trường - Điện dung, Tụ điện & Năng lượng điện trường |
| 3 | **Thực hành: Khảo sát mối quan hệ giữa Gia tốc, Lực và Khối lượng**<br>_(实验：探究加速度与力、质量的关系)_ | `courses/accel-force-step.html` | 8 | **Lớp 10** | Động lực học - Định luật II Newton (Bài thực hành bắt buộc) |
| 4 | **Thực hành: Nghiệm định luật bảo toàn cơ năng**<br>_(实验：验证机械能守恒定律)_ | `courses/energy-step.html` | 8 | **Lớp 10** | Năng lượng, Công cơ học và Định luật bảo toàn cơ năng |
| 5 | **Thực hành: Khảo sát chuyển động ném ngang**<br>_(实验：探究平抛运动的特点)_ | `courses/projectile-step.html` | 9 | **Lớp 10** | Động học - Chuyển động trong mặt phẳng (Chuyển động ném) |
| 6 | **Khảo sát lực hướng tâm (bán kính, tốc độ góc, khối lượng)**<br>_(探究向心力大小与半径、角速度、质量的关系)_ | `courses/centripetal-step.html` | 8 | **Lớp 10** | Động học và Động lực học chuyển động tròn đều, Lực hướng tâm |
| 7 | **Hiện tượng tự cảm và dòng điện xoáy (Foucault)**<br>_(自感与涡流)_ | `courses/self-induction-step.html` | 9 | **Lớp 11, Lớp 12** | Hiện tượng cảm ứng điện từ, Suất điện động tự cảm, Dòng Foucault |
| 8 | **Thực hành: Đo suất điện động và điện trở trong của nguồn điện**<br>_(测电源电动势和内阻)_ | `courses/emf-step.html` | 9 | **Lớp 11** | Dòng điện không đổi - Nguồn điện, Định luật Ohm cho toàn mạch |
| 9 | **Từ trường của dòng điện chạy trong các dây dẫn có hình dạng đặc biệt**<br>_(电流的磁场)_ | `courses/current-field-step.html` | 9 | **Lớp 11** | Từ trường - Cảm ứng từ của dòng điện thẳng dài, dòng điện tròn, ống dây |
| 10 | **Chuyển động Brown và hiện tượng khuếch tán**<br>_(布朗运动与扩散)_ | `courses/brownian-step.html` | 9 | **Lớp 12** | Vật lí nhiệt - Mô hình động học phân tử chất khí |

### HÓA HỌC (25 Bài)

| STT | Tên bài học (Tiếng Việt) | File mô phỏng | Số bước | Phù hợp cấp lớp (GDPT 2018) | Nội dung & Khả năng áp dụng thực tế |
|:---:|---|---|:---:|:---:|---|
| 1 | **Quy trình công nghiệp tổng hợp Ammonia (Haber-Bosch)**<br>_(合成氨工业)_ | `courses/haber-step.html` | 7 | **Lớp 11** | Nitrogen và hợp chất; Cân bằng hóa học & Các yếu tố chuyển dịch cân bằng trong sản xuất thực tế |
| 2 | **Các yếu tố ảnh hưởng đến tốc độ phản ứng hóa học**<br>_(化学反应速率的影响因素)_ | `courses/rate-step.html` | 8 | **Lớp 10** | Tốc độ phản ứng hóa học (Nồng độ, nhiệt độ, diện tích bề mặt, chất xúc tác) |
| 3 | **Lắp ráp mô hình phân tử hợp chất hữu cơ (Mô hình quả cầu - que nối)**<br>_(搭建球棍模型认识有机化合物分子结构)_ | `courses/ball-stick-step.html` | 9 | **Lớp 11** | Đại cương hóa học hữu cơ - Cấu trúc phân tử hợp chất hữu cơ, đồng phân, lập thể |
| 4 | **Thực hành: Chuẩn độ acid mạnh - base mạnh**<br>_(强酸与强碱的中和滴定)_ | `courses/titration-step.html` | 9 | **Lớp 11** | Cân bằng trong dung dịch nước - Chuẩn độ acid-base (Sử dụng buret, chỉ thị pH) |
| 5 | **Điều chế và khảo sát tính chất của Chlorine (Clo)**<br>_(氯气的制备及性质)_ | `courses/chlorine-step.html` | 9 | **Lớp 10** | Nhóm nguyên tố Halogen - Tính chất vật lí, hóa học và điều chế Chlorine |
| 6 | **Quy trình luyện gang trong lò cao (Blast Furnace)**<br>_(高炉炼铁)_ | `courses/blast-furnace-step.html` | 8 | **Lớp 12** | Đại cương kim loại - Hợp kim của sắt, Quy trình sản xuất gang thép |
| 7 | **Luyện kim: Điện phân nóng chảy muối & Phản ứng nhiệt nhôm**<br>_(金属冶炼：电解熔融盐 + 铝热)_ | `courses/smelting-step.html` | 8 | **Lớp 12** | Tách và điều chế kim loại (Nhiệt luyện, nhiệt nhôm, điện phân nóng chảy) |
| 8 | **Sử dụng tổng hợp than: Khí hóa than (Coal Gasification)**<br>_(煤的综合利用：以煤的气化为主线)_ | `courses/coal-gas-step.html` | 8 | **Lớp 12** | Chuyên đề Hóa học & Năng lượng / Môi trường - Khí hóa than tổng hợp Syngas |
| 9 | **Sản xuất Sulfuric Acid bằng phương pháp tiếp xúc**<br>_(接触法制硫酸)_ | `courses/sulfuric-step.html` | 7 | **Lớp 11** | Sulfur và hợp chất - Quy trình 3 giai đoạn sản xuất axit sunfuric công nghiệp |
| 10 | **Sự thủy phân của muối và ứng dụng**<br>_(盐类的水解及其应用)_ | `courses/hydrolysis-step.html` | 9 | **Lớp 11** | Cân bằng trong dung dịch nước - Phản ứng thủy phân ion muối, môi trường pH dung dịch |
| 11 | **Quy trình công nghiệp sản xuất xi măng**<br>_(工业制水泥)_ | `courses/cement-step.html` | 8 | **Lớp 11, Lớp 12** | Công nghiệp Silicat và vật liệu vô cơ (Clinker, xi măng Portland) |
| 12 | **Sắt và hợp chất: Chuyển dịch các số oxi hóa của Sắt (0, +2, +3)**<br>_(铁及其化合物：铁的价态转化)_ | `courses/iron-step.html` | 9 | **Lớp 12** | Kim loại chuyển tiếp dãy thứ nhất - Sắt và các hợp chất Fe(II), Fe(III) |
| 13 | **Nguyên lí điện phân: Điện phân dung dịch CuCl2 và nước muối bão hòa**<br>_(电解原理：电解氯化铜溶液与饱和食盐水)_ | `courses/electrolysis-step.html` | 9 | **Lớp 12** | Điện hóa học - Quá trình điện phân dung dịch, thứ tự phóng điện ở các điện cực |
| 14 | **Điều chế và tính chất của Ammonia (Thí nghiệm đài phun nước)**<br>_(氨的制备与性质（含喷泉实验）)_ | `courses/ammonia-step.html` | 9 | **Lớp 11** | Hợp chất của Nitrogen - Khí Ammonia, độ tan lớn và tính base của NH3 |
| 15 | **Khảo sát các yếu tố chuyển dịch cân bằng hóa học (Le Chatelier)**<br>_(探究影响化学平衡移动的因素)_ | `courses/equilibrium-step.html` | 9 | **Lớp 11** | Cân bằng hóa học - Ảnh hưởng của nhiệt độ, nồng độ, áp suất |
| 16 | **Thí nghiệm thử màu ngọn lửa và quang phổ nguyên tử**<br>_(焰色试验与原子光谱)_ | `courses/flame-step.html` | 8 | **Lớp 10, Lớp 12** | Cấu tạo vỏ nguyên tử (Lớp 10) & Nhận biết ion kim loại kiềm/kiềm thổ (Lớp 12) |
| 17 | **Pin điện hóa: Từ pin đơn dịch đến pin hai dịch (cầu muối Daniell)**<br>_(原电池：单液到双液)_ | `courses/galvanic-step.html` | 9 | **Lớp 12** | Pin điện hóa và thế điện cực chuẩn (Pin Volta, Pin Daniell, Cầu muối) |
| 18 | **Sự điện li, độ dẫn điện của dung dịch và bản chất phản ứng ion**<br>_(电解质的电离与溶液导电性、离子反应的实质)_ | `courses/conductivity-step.html` | 9 | **Lớp 11** | Cân bằng trong dung dịch nước - Khái niệm chất điện li mạnh/yếu, phương trình ion thu gọn |
| 19 | **Tính chất của Nitric Acid đặc/loãng và sự chuyển hóa Nitrogen Oxides**<br>_(浓、稀硝酸的性质与氮氧化物的转化)_ | `courses/nitric-lab-step.html` | 9 | **Lớp 11** | Nitric acid (HNO3) - Tính oxi hóa mạnh, sự tạo thành khí NO/NO2 khi tác dụng với Cu |
| 20 | **Khai thác Bromine từ nước biển: Phương pháp thổi khí**<br>_(海水提溴：空气吹出法)_ | `courses/bromine-step.html` | 7 | **Lớp 10** | Halogen - Ứng dụng và điều chế Halogen từ nguồn khoáng sản/nước biển |
| 21 | **Tính chất của kim loại Natri (và quy tắc dập tắt đám cháy Natri)**<br>_(金属钠的性质（含钠着火扑救）)_ | `courses/sodium-step.html` | 9 | **Lớp 12** | Kim loại nhóm IA (Kim loại kiềm) - Tính khử rất mạnh, an toàn phòng thí nghiệm |
| 22 | **Chuyển dịch các số oxi hóa của Lưu huỳnh: S, SO2, H2SO4**<br>_(硫、二氧化硫、浓硫酸的性质与不同价态含硫物质的转化)_ | `courses/sulfur-step.html` | 9 | **Lớp 11** | Sulfur và hợp chất - Sơ đồ chuyển hóa số oxi hóa (-2, 0, +4, +6) |
| 23 | **Ăn mòn hấp thụ Oxy và thiết kế miếng dán giữ nhiệt (Hand Warmer)**<br>_(吸氧腐蚀与暖贴的设计)_ | `courses/corrosion-step.html` | 9 | **Lớp 12** | Sự ăn mòn kim loại & Dự án STEM: Chế tạo túi giữ nhiệt từ phản ứng oxi hóa Fe |
| 24 | **Công nghiệp Clo - Kiềm: Điện phân dung dịch NaCl có màng ngăn**<br>_(氯碱工业)_ | `courses/chlor-alkali-step.html` | 8 | **Lớp 10, Lớp 12** | Sản xuất NaOH, Cl2, H2 trong công nghiệp bằng thùng điện phân màng ngăn |
| 25 | **Phương pháp sản xuất Soda liên hợp của Hầu Đức Bảng (Hou's Process)**<br>_(侯氏制碱)_ | `courses/hou-soda-step.html` | 8 | **Lớp 11, Lớp 12** | Hợp chất của Kim loại kiềm - Sản xuất Na2CO3, tối ưu hóa nguyên liệu tuần hoàn |

### SINH HỌC (5 Bài)

| STT | Tên bài học (Tiếng Việt) | File mô phỏng | Số bước | Phù hợp cấp lớp (GDPT 2018) | Nội dung & Khả năng áp dụng thực tế |
|:---:|---|---|:---:|:---:|---|
| 1 | **Hiện tượng co và phản co nguyên sinh ở tế bào thực vật**<br>_(植物细胞的吸水和失水)_ | `courses/plasmolysis-step.html` | 8 | **Lớp 10** | Sinh học tế bào - Sự trao đổi chất qua màng tế bào, áp suất thẩm thấu |
| 2 | **Vận chuyển các chất qua màng sinh chất**<br>_(物质跨膜运输)_ | `courses/transport-step.html` | 8 | **Lớp 10** | Cấu trúc và chức năng màng sinh chất - Vận chuyển thụ động, chủ động, xuất nhập bào |
| 3 | **Cơ chế hình thành và lan truyền xung thần kinh**<br>_(神经冲动的产生和传导)_ | `courses/impulse-step.html` | 9 | **Lớp 11** | Cảm ứng ở động vật - Điện thế nghỉ, điện thế hoạt động, synap thần kinh |
| 4 | **Thực hành: Quan sát nguyên phân ở tế bào mô phân sinh rễ hành**<br>_(观察根尖分生区组织细胞的有丝分裂)_ | `courses/mitosis-step.html` | 9 | **Lớp 10** | Chu kì tế bào và phân bào - Các kì của quá trình nguyên phân |
| 5 | **Khảo sát các yếu tố ảnh hưởng đến hoạt tính của Enzyme**<br>_(影响酶活性的条件)_ | `courses/enzyme-step.html` | 8 | **Lớp 10** | Năng lượng và trao đổi chất ở tế bào - Enzyme (Ảnh hưởng của nhiệt độ, pH, cơ chất) |

### ĐỊA LÍ (14 Bài)

| STT | Tên bài học (Tiếng Việt) | File mô phỏng | Số bước | Phù hợp cấp lớp (GDPT 2018) | Nội dung & Khả năng áp dụng thực tế |
|:---:|---|---|:---:|:---:|---|
| 1 | **Sự phát triển địa mạo lòng sông và lưu vực**<br>_(河流地貌的发育)_ | `courses/river-step.html` | 8 | **Lớp 10** | Địa mạo học - Quá trình bóc mòn, vận chuyển, bồi tụ (thung lũng chữ V, bãi bồi, khúc quanh uốn khúc, tam giác châu) |
| 2 | **Chuyển động biểu kiến hàng năm của Mặt Trời, các mùa và vành đai nhiệt**<br>_(太阳直射点的回归运动与四季、五带)_ | `courses/insolation-step.html` | 9 | **Lớp 10** | Hệ quả các chuyển động của Trái Đất - Góc chiếu Mặt Trời, Mặt Trời lên thiên đỉnh, 4 mùa, 5 vành đai nhiệt |
| 3 | **Quy luật phân bố và tác động của các dòng hải lưu thế giới**<br>_(世界洋流的分布规律与影响)_ | `courses/currents-step.html` | 9 | **Lớp 10** | Thủy quyển - Dòng biển nóng và lạnh, vòng hoàn lưu đại dương, ảnh hưởng khí hậu |
| 4 | **Tương tác Đại dương - Khí quyển: Hiện tượng El Niño và La Niña**<br>_(海—气相互作用与厄尔尼诺、拉尼娜)_ | `courses/enso-step.html` | 7 | **Lớp 10, Lớp 12** | Hoàn lưu Walker, nhiệt độ nước biển mặt xích đạo TBD, tác động thời tiết dị thường toàn cầu |
| 5 | **Quá trình truyền nhiệt và sưởi ấm khí quyển**<br>_(大气受热过程)_ | `courses/heating-step.html` | 9 | **Lớp 10** | Khí quyển - Bức xạ mặt trời, bức xạ mặt đất, hiệu ứng nhà kính tự nhiên, phân bố nhiệt độ |
| 6 | **Quá trình hình thành và nhận dạng địa mạo Karst (Đá vôi)**<br>_(喀斯特地貌的形成与识别)_ | `courses/karst-step.html` | 7 | **Lớp 10** | Ngoại lực - Quá trình phong hóa hóa học hòa tan đá vôi, hang động, tháp karst, thạch nhũ (Rất tiêu biểu ở VN: Vịnh Hạ Long, Phong Nha - Kẻ Bàng) |
| 7 | **Biến đổi khí hậu toàn cầu và an ninh môi trường**<br>_(全球气候变化与国家安全)_ | `courses/carbon-step.html` | 8 | **Lớp 10, Lớp 12** | Chuyên đề Địa lí - Phát thải khí nhà kính, mực nước biển dâng, an ninh lương thực và khí hậu |
| 8 | **Sự hình thành địa mạo kiến tạo (Nội lực mảng kiến tạo)**<br>_(构造地貌的形成)_ | `courses/tectonic-step.html` | 6 | **Lớp 10** | Thuyết kiến tạo mảng - Vận động uốn nếp tạo núi, vận động đứt gãy sụt lún, ranh giới mảng |
| 9 | **Ý nghĩa địa lí của các chuyển động tự quay và quanh Mặt Trời của Trái Đất**<br>_(地球运动的地理意义)_ | `courses/earth-motion-step.html` | 9 | **Lớp 10** | Sự luân phiên ngày đêm, giờ trên Trái Đất (giờ địa phương, múi giờ), lực Coriolis, ngày đêm dài ngắn theo mùa |
| 10 | **Các nhân tố hình thành đất và quan sát phẫu diện đất**<br>_(土壤的主要形成因素与土壤剖面观察)_ | `courses/soil-step.html` | 8 | **Lớp 10** | Thổ nhưỡng quyển - Nhân tố hình thành đất (đá mẹ, khí hậu, sinh vật, địa hình, thời gian), tầng đất phẫu diện |
| 11 | **Hoàn lưu nhiệt cục bộ của khí quyển (Gió đất - gió biển, gió núi - thung lũng)**<br>_(大气热力环流)_ | `courses/thermal-step.html` | 9 | **Lớp 10** | Khí quyển - Chênh lệch nhiệt độ bề mặt đệm sinh ra chênh lệch khí áp và đối lưu nhiệt |
| 12 | **Chuyển động ngang của khí quyển: Gió và các lực chi phối**<br>_(大气的水平运动——风)_ | `courses/wind-step.html` | 8 | **Lớp 10** | Gió - Lực gradient áp suất, Lực Coriolis làm lệch hướng gió, Lực ma sát bề mặt |
| 13 | **Vòng tuần hoàn nước và ý nghĩa địa lí**<br>_(水循环的过程与地理意义)_ | `courses/water-cycle-step.html` | 9 | **Lớp 10** | Thủy quyển - Vòng tuần hoàn nhỏ và lớn của nước (bốc hơi, ngưng tụ, giáng thủy, dòng chảy mặt và ngầm) |
| 14 | **Các vành đai khí áp, đới gió và hoàn lưu ba vòng kinh tuyến**<br>_(气压带、风带与三圈环流)_ | `courses/circulation-step.html` | 7 | **Lớp 10** | Khí quyển - Hoàn lưu khí quyển quy mô hành tinh: Vòng Hadley, Ferrel, Cực; Gió Tín phong, Gió Tây ôn đới, Gió Đông cực |


---

## 5. ĐÁNH GIÁ TỔNG KẾT VÀ KHUYẾN NGHỊ TRIỂN KHAI CHO GIÁO DỤC VIỆT NAM

### Các thế mạnh then chốt khi áp dụng tại Việt Nam:
1. **Giải quyết bài toán "Thiếu trang thiết bị phòng thí nghiệm":** Rất nhiều trường THPT tại Việt Nam, đặc biệt ở khu vực nông thôn hoặc các trường còn khó khăn, chưa có đầy đủ phòng thí nghiệm đạt chuẩn hoặc thiếu hóa chất chuyên dụng. Tongjiang Lab mang đến một phòng thí nghiệm ảo 3D chuẩn xác, hoàn toàn miễn phí.
2. **An toàn tuyệt đối trong dạy học Hóa học & Sinh học:** Giúp học sinh trải nghiệm các phản ứng nguy hiểm (kim loại kiềm cháy, khí Clo, Brom, HNO3 bốc khói, nhiệt nhôm) mà không lo nguy cơ cháy nổ hay ngộ độc hóa chất.
3. **Trực quan hóa các khái niệm trừu tượng:** Biến những khái niệm khó hình dung trong SGK (chuyển động Brown, lực Lorentz/hướng tâm, hoàn lưu khí quyển 3 vòng, tháp tổng hợp amoniac) thành các hình ảnh trực quan sinh động có thể cầm nắm, xoay chuyển và tác động.
4. **Không lo vấn đề bản quyền thương mại:** Giấy phép CC BY-NC 4.0 cho phép các thầy cô giáo và trường học tại Việt Nam tự do sao chép, chỉnh sửa, dịch thuật và phục vụ phi thương mại cho học sinh của mình.

### Những lưu ý cần chuẩn bị khi sử dụng:
1. **Rào cản ngôn ngữ:** Hiện tại nội dung chữ bên trong các bài học đang là tiếng Trung. Để giáo viên và học sinh Việt Nam dễ tiếp cận nhất, các trường có thể thực hiện một dự án nhỏ chuyển ngữ các file HTML sang Tiếng Việt (hoặc Tiếng Anh).
2. **Yêu cầu phần cứng máy tính:** Dù file rất nhẹ (~1MB) nhưng vì sử dụng WebGL/3D, máy tính phòng học hoặc máy tính cá nhân nên có card đồ họa tích hợp cơ bản (Intel HD Graphics đời 4000 trở lên là đã chạy mượt mà ở mức 40-60 FPS).
