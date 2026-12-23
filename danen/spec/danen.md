# SPECIFICATION: 3D LOW-POLY MOSSY ROCK PLATFORM (THỀM ĐÁ PHẲNG CÓ RÊU)

## 1. Thông tin tổng quan (Overview)
- **Tên tài sản (Asset Name):** `SM_MossyRockPlatform_LowPoly_01`
- **Loại đối tượng:** Environment Prop / Terrain Platform / Playable Plinth (Bệ đá phẳng thấp có thể đặt nhân vật, `SM_Seastack_LowPoly_01` hoặc `SM_TwinRock_LowPoly_01` lên trên)
- **Phong cách mỹ thuật (Art Style):** Stylized Low-Poly, **Flat-Shaded** (mảng đa giác lớn, góc cạnh sắc nét; không texture ảnh nhiễu, không làm mịn cạnh smooth).
- **Trình dựng mục tiêu:** Google Antigravity (dựng procedural bằng Three.js / WebGL hoặc mesh tĩnh xuất `.glb` / `.gltf`).
- **Bộ ảnh tham chiếu đi kèm (đặt cùng thư mục `refs/`):**
  - Hình dáng đa hướng gốc (Geometry Reference): `front_3.png`, `back_3.png`, `left_3.png`, `right_3.png`, `top.jpg`, `bottom.jpg`, `34_3.png`. *(Chú ý phần mở rộng `.jpg` ở `top.jpg` và `bottom.jpg`).*
  - Bảng đa hướng đã sắp xếp 7 góc nhìn: ảnh Multi-View nền xám có chú thích song ngữ.
  - Bảng mã màu chuẩn góc 3/4 nền trắng (Color Analysis Sheet): ảnh góc `3/4` có 5 mã màu Hex chính thức (`#7E973B`, `#C6C9CB`, `#9BA0A3`, `#6A6F72`, `#B6B9BB`).

---

## 2. Mô tả đối tượng (Subject Description)
> *(Trong dự án môi trường này, thềm đá phẳng đóng vai trò như đối tượng chính / bệ nền trung tâm).*

- **Hình thái tổng thể:** Một **khối thềm đá thấp dạng bầu dục méo** (*flat-topped plateau slab*), mặt trên rộng phẳng thoải để làm nền đứng hoặc kê prop, bao quanh mặt trước và hai bên hông bởi các **tảng đá ốp sườn (buttress boulders)** và vòng **đá sỏi nhỏ rời (perimeter pebbles)** nằm sát mặt đất `Y = 0.00 m`.
  - **Cấu trúc gồm 4 lớp chi tiết rõ rệt:**
    1. **Thân thềm đá chính (`Main_Slab`):** Dạng khối lăng trụ dẹp đa giác không đối xứng, đỉnh trên gần như phẳng ngang gồm các mảng đa giác tam giác/tứ giác lớn. **Mặt sau (`back_3.png`)** là vách đá phẳng vát đơn giản, ít gồ ghề; **mặt trước (`front_3.png`)** giật tầng và nhô phức tạp hơn.
    2. **Đá ốp sườn (`Buttress_Boulders`):** Khoảng **5–6 khối đá tảng vừa và lớn** áp sát vào sườn trước (`+Z`), sườn trái (`-X`) và sườn phải (`+X`) theo kiểu bậc thang thấp dần ra ngoài (tạo dáng vách đá tự nhiên không bị như cái đĩa tròn cắt thẳng).
    3. **Sỏi chân đế (`Perimeter_Pebbles`):** Khoảng **9–10 viên đá sỏi low-poly rời** hình đa diện dẹp, đáy cắt phẳng, rải thành vòng cung quanh **mặt trước (`+Z`), sườn trái (`-X`) và góc phải (`+X`)