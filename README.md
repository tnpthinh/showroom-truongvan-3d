# Showroom VLXD & Thiết Bị Vệ Sinh Trương Vân - Mô Hình 3D Siêu Chân Thực

> **Chủ đầu tư:** CÔNG TY TNHH VLXD TRƯƠNG VÂN (Đại diện: Chị Mai)  
> **Địa điểm:** Quốc lộ 1A, H. Cái Nước, Tỉnh Cà Mau  
> **Quy mô mặt bằng:** .0\text{ m} \times 16.0\text{ m} = 384\text{ m}^2$ (Chiều cao thông thuỷ .2\text{ m}$)  
> **Đơn vị thiết kế & thi công:** Công ty TNHH Phú Quý An Nhiên  
> **Trang Web Trực Tuyến (GitHub Pages):** [https://tnpthinh.github.io/showroom-truongvan-3d/](https://tnpthinh.github.io/showroom-truongvan-3d/)

---

## 🌟 Giới Thiệu Dự Án

Ứng dụng WebGL 3D tương tác thời gian thực tái hiện 100% không gian kiến trúc, nội thất và ánh sáng của **Showroom Vật liệu xây dựng & Thiết bị vệ sinh Trương Vân** theo tiêu chuẩn đồ họa điện ảnh (Cinema Photorealism).

Dự án tích hợp đầy đủ công nghệ đồ họa PBR (Physically Based Rendering), đổ bóng mềm thời gian thực (PCF Soft Shadows), phản chiếu gương sàn vật lý (Fresnel Planar Reflection Shader), cùng các tính năng tương tác chuyên sâu phục vụ trải nghiệm mua sắm thực tế ảo (Virtual Showroom Experience).

---

## 🚀 Các Tính Năng Đột Phá Mới Được Bổ Sung

1. **Dock Đổi Vật Liệu Sàn Tương Tác (Floor Material Swatches):**
   - Cho phép khách hàng chuyển đổi 5 loại gạch lát sàn cao cấp ngay trong thời gian thực:
     * *Calacatta Gold* (Ý, vân vàng hoàng gia)
     * *Nero Marquina* (Tây Ban Nha, đen chỉ trắng huyền bí)
     * *Travertine Kem* (Đá vôi La Mã cổ điển, ấm cúng)
     * *Emperador Nâu Đậm* (Đá marble Tây Ban Nha sang trọng)
     * *Terrazzo Xám Trắng* (Đá mài hiện đại phong cách Bắc Âu)
   - Tự động đồng bộ hóa phản chiếu gương và ron gạch 1200x1200 mm tương ứng.

2. **Mô Phỏng Dòng Nước Xả & Âm Thanh Thủ Tục (Interactive Water Flow & Sound):**
   - Click nút xả nước trên bảng điều khiển hoặc phím tắt W để kích hoạt dòng nước trong suốt đổ từ vòi lavabo cao cấp xuống lòng chậu.
   - Tích hợp bộ tổng hợp âm thanh nước chảy thực tế bằng **Web Audio API procedural sound synthesis** mà không cần tải file âm thanh ngoài nặng nề.

3. **Chuyển Đổi Nhiệt Độ Màu Gương LED Cảm Ứng (Smart LED Mirror Kelvin Cycle):**
   - Bấm nút hoặc nhấn phím M để chuyển đổi 4 chế độ ánh sáng viền gương thông minh:
     * *3000K* - Ánh sáng vàng ấm (Warm Light)
     * *4000K* - Ánh sáng trung tính tự nhiên (Neutral White)
     * *6500K* - Ánh sáng trắng ban ngày (Cool Daylight)
     * *Tắt LED* - Chế độ gương thông thường

4. **Thước Đo Khoảng Cách 3D Trực Tiếp (Interactive 3D Distance Measurement Tool):**
   - Nhấn phím R hoặc bấm nút Thước đo để kích hoạt chế độ đo đạc không gian.
   - Click 2 điểm bất kỳ trong showroom (ví dụ: mép đảo chậu chén đến quầy thu ngân, khoảng cách lối đi giữa 2 kệ gạch) để đo khoảng cách thực tế với đường thước neon 3D và nhãn số đo chính xác theo đơn vị mét (m).

5. **Chụp Ảnh Góc Nhìn 4K Ultra HD (4K Cinematic Snapshot):**
   - Nhấn phím K hoặc click icon Camera để chụp ảnh màn hình ở độ phân giải 4K sắc nét không răng cưa và tải trực tiếp file PNG về máy tính với watermark thương hiệu *VLXD TRƯƠNG VÂN*.

6. **Hệ Thống Âm Thanh Lounge Thư Giãn Thủ Tục (Ambient Lounge Synthesizer):**
   - Bật/tắt bằng phím L, tự động phát chuỗi hợp âm êm dịu phong cách showroom hiện đại, nâng tầm trải nghiệm của khách tham quan.

---

## 💎 Điểm Nhấn Kiến Trúc & Đồ Họa 3D

- **Hệ Thống Phản Chiếu Fresnel Planar Reflection:**
  * Sử dụng shader tùy biến kết hợp giữa map vân đá nguyên bản và mặt phẳng phản chiếu gương THREE.Reflector.
  * Công thức phản xạ Fresnel tự nhiên: góc nhìn nghiêng xa phản chiếu rõ nét bóng trần đèn và quầy kệ, góc nhìn thẳng đứng nhìn xuyên thấu bề mặt vân đá.
  * Đường ron gạch .2\text{ m} \times 1.2\text{ m}$ sắc nét bằng kỹ thuật width khử răng cưa.
- **Hệ Thống Đèn Thả & Chiếu Sáng Thực Tế:**
  * Tích hợp các nguồn sáng PointLight thực tế bên trong chụp đèn thả thủy tinh và chùm đèn lồng trên bàn tiếp khách.
  * Đèn rọi ray spotlight rọi chính xác vào các tấm slab đá và bệ trưng bày thiết bị vệ sinh.
- **Bóng Đổ Tiếp Xúc (Contact Shadows):**
  * Tấm tạo bóng tiếp xúc mềm mại dưới chân quầy lễ tân, bục lavabo, đảo chậu rửa chén và các cột đá cẩm thạch giúp vật thể hòa nhập hoàn hảo vào mặt sàn.

---

## 🎮 Hướng Dẫn Tương Tác & Phím Tắt

| Phím Tắt | Chức Năng |
| :---: | :--- |
| **Chuột trái + Kéo** | Xoay góc nhìn 360 độ xung quanh tâm quan sát |
| **Chuột phải + Kéo** | Tịnh tiến / Dịch chuyển camera ngang - dọc |
| **Lăn chuột (Scroll)** | Thu phóng (Zoom in / Zoom out) |
| **Phím 1, 2, 3, 4, 5** | Chuyển góc nhìn nhanh: Toàn cảnh, Quầy Lễ Tân, Kệ Gạch Men, Dãy TBVS, Đảo Chậu Chén |
| **Phím W** | Bật / Tắt mô phỏng dòng nước xả vòi lavabo & âm thanh róc rách |
| **Phím M** | Đổi màu LED viền gương (3000K -> 4000K -> 6500K -> Tắt) |
| **Phím R** | Kích hoạt chế độ Thước đo 3D (Click 2 điểm để đo khoảng cách) |
| **Phím K** | Chụp ảnh góc nhìn hiện tại ở độ phân giải 4K PNG |
| **Phím L** | Bật / Tắt nhạc nền không gian Lounge thư giãn |
| **Space (Cách)** | Bật / Tắt chế độ tự động quay vòng điện ảnh (Cinema Auto-Rotate) |
| **Phím D** | Chuyển đổi chế độ Ánh Sáng Ban Ngày (Daylight) / Ban Đêm (Night LED) |

---

## 🛠️ Hướng Dẫn Cài Đặt & Chạy Offline

1. Tải toàn bộ thư mục về máy tính.
2. Mở trực tiếp file Showroom_3D_TrươngVân.html hoặc index.html bằng trình duyệt Google Chrome, MS Edge, Safari hoặc Firefox.
3. Ứng dụng đã được nhúng sẵn toàn bộ thư viện Three.js, OrbitControls và Font Awesome offline trong thư mục libs/, hoạt động mượt mà không cần kết nối Internet.

---
*© 2026 Bản quyền thuộc về CÔNG TY TNHH VLXD TRƯƠNG VÂN & Công ty TNHH Phú Quý An Nhiên.*
