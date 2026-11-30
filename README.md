# Showroom VLXD & Thiết Bị Vệ Sinh Trường Vân - Mô Hình 3D Siêu Chân Thực

> **Chủ đầu tư:** CÔNG TY TNHH VLXD TRƯỜNG VÂN (Đại diện: Chị Mai)  
> **Địa điểm:** Quốc lộ 1, P. Cái Răng, TP. Cần Thơ  
> **Quy mô mặt bằng:** $24.0\text{ m} \times 16.0\text{ m} = 384\text{ m}^2$ (Chiều cao thông thuỷ $4.2\text{ m}$)  
> **Đơn vị thiết kế & thi công:** Công ty TNHH Phú Quý An Nhiên  
> **Trang Web Trực Tuyến (GitHub Pages):** [https://tnpthinh.github.io/showroom-truongvan-3d/](https://tnpthinh.github.io/showroom-truongvan-3d/)

---

## 🌟 Giới Thiệu Dự Án

Ứng dụng WebGL 3D tương tác thời gian thực tái hiện 100% không gian kiến trúc, nội thất và ánh sáng của **Showroom Vật liệu xây dựng & Thiết bị vệ sinh Trường Vân** theo tiêu chuẩn đồ họa điện ảnh (Cinema Photorealism).

### Điểm Nổi Bật Về Đồ Họa & Tính Năng:
- **Phản Chiếu Gương Sàn Thực Tế (`THREE.Reflector`):** Sàn gạch Calacatta Gold bóng loáng phản chiếu chân thực ngược chiều toàn bộ trần đèn, cột đá và dãy thiết bị vệ sinh.
- **Vật Liệu PBR & Texture Thực Tế:** 100% vân đá cẩm thạch Calacatta, Nero Marquina tia vàng nẹp viền vàng 8K, vách lam gỗ sồi tự nhiên, mặt chậu rửa inox 304 và sen vòi mạ crom sáng bóng.
- **Hệ Thống Chiếu Sáng IBL & Phát Sáng Quang Học (Unreal Bloom):** Ánh sáng ấm áp từ dàn đèn tròn thả trần, dải LED hắt gương cảm ứng và bảng hiệu mica đỏ phát sáng.
- **Cơ Chế Kéo Trượt Kệ Lùa Thật (Interactive Sliding Racks):** Click chuột vào bất kỳ cánh kệ nào để kéo trượt ra ngoài xem cận cảnh từng tấm gạch khổ lớn.
- **Bản Vẽ Kỹ Thuật CAD 1:100 & Dự Toán BOQ Động:** Tích hợp trực tiếp công cụ tra cứu định vị tim trục kiến trúc và bảng dự toán so sánh phương án PA1 vs PA2 (tiết kiệm 95.8 triệu đồng).
- **Chế Độ Đi Dạo Thực Tế (WASD Walk Mode):** Trải nghiệm không gian với góc nhìn của khách hàng bước vào showroom.

---

## 🛠️ Công Nghệ Sử Dụng

- **WebGL Engine:** Three.js r128, OrbitControls, Reflector.js
- **Postprocessing Pipeline:** EffectComposer, UnrealBloomPass, LuminosityHighPassShader
- **Environment Lighting:** PMREMGenerator IBL (Image-Based Lighting)
- **UI & UX:** Modern Glassmorphism, CSS Backdrop Filters, Canvas 2D Vector CAD Generator
- **Deployment:** GitHub Pages (Serverless Static Hosting)

---

## 🚀 Hướng Dẫn Trải Nghiệm Trực Tuyến

Truy cập trực tiếp tại: **[https://tnpthinh.github.io/showroom-truongvan-3d/](https://tnpthinh.github.io/showroom-truongvan-3d/)**

- **Xoay góc nhìn:** Nhấp giữ chuột trái và rê chuột.
- **Thu phóng:** Cuộn bánh xe chuột.
- **Di chuyển góc nhìn:** Nhấp giữ chuột phải và rê chuột.
- **Tương tác vật thể:** Click chuột vào bất kỳ kệ gạch, quầy lễ tân hoặc thiết bị vệ sinh để xem thông số kỹ thuật và đơn giá.
- **Kéo trượt kệ lùa:** Click vào cánh kệ lùa để kéo ra ngoài lối đi.
