# Quan-tri-tac-nghiep-TMDT
Bai tap quan tri tac nghiep tmdt
# SILVORA — Website Thương mại điện tử Trang sức Bạc (Bài tập môn Thiết kế/Triển khai Website TMĐT)

> Xây dựng website bán hàng trang sức bạc hoàn chỉnh trên nền tảng **Odoo** (e-commerce mã nguồn mở), từ trang chủ, danh mục sản phẩm, giỏ hàng đến các trang chính sách khách hàng.

🔗 Website: [silvora.space](https://www.silvora.space/)

---

## 1. Mục tiêu / Bối cảnh

**Silvora** ("Vừa Bạc vừa Aura") là một thương hiệu trang sức bạc hư cấu, được xây dựng như bài tập thực hành triển khai một website thương mại điện tử hoàn chỉnh trên nền tảng **Odoo** — khác với cách làm thủ công bằng HTML/CSS/JS, dự án này tập trung vào việc khai thác các module có sẵn của Odoo (Website Builder, eCommerce, Blog, Event) để dựng nhanh một cửa hàng online chuyên nghiệp.

**Mục tiêu cụ thể:**

- Thiết lập một cửa hàng trực tuyến đầy đủ chức năng: danh mục sản phẩm, trang chi tiết sản phẩm, giỏ hàng, wishlist, đăng nhập/tài khoản.
- Xây dựng bộ nhận diện thương hiệu riêng (logo, bảng màu, tông giọng nội dung) cho một dòng sản phẩm trang sức bạc hướng đến khách hàng trẻ, tối giản, hiện đại.
- Soạn thảo đầy đủ các trang chính sách bắt buộc của một sàn TMĐT: đổi trả/hoàn tiền, bảo hành, vận chuyển, bảo mật thông tin, thanh toán.
- Thực hành cấu hình một hệ thống quản trị nội dung (CMS) thực tế thay vì code thủ công, làm quen với tư duy "no-code/low-code" trong triển khai website doanh nghiệp.

**Đối tượng người dùng mục tiêu:** Khách hàng yêu thích trang sức bạc phong cách tối giản – tinh tế, mua sắm online, quan tâm đến sản phẩm khắc tên/cá nhân hóa.

---

## 2. Quy trình thực hiện

### Bước 1 — Nghiên cứu & lên ý tưởng thương hiệu

- Xác định định vị thương hiệu: "Vừa Bạc vừa Aura" — nhấn mạnh chất liệu bạc 925 kiểm định kết hợp phong cách cá tính, hiện đại.
- Khảo sát các sàn trang sức online tham chiếu để xác định cấu trúc danh mục và luồng mua hàng chuẩn (Trang chủ → Danh mục → Chi tiết sản phẩm → Giỏ hàng → Thanh toán).

### Bước 2 — Thiết lập nền tảng Odoo

- Khởi tạo website trên Odoo Website/eCommerce, cấu hình tên miền, logo, thông tin công ty (địa chỉ, hotline, email).
- Cấu hình menu điều hướng chính: Trang chủ, Sản phẩm, Sự kiện, Blog, Liên hệ, Policy, Hướng dẫn bảo quản.

### Bước 3 — Xây dựng danh mục & sản phẩm

- Tạo 6 danh mục sản phẩm chính: **Hoa tai bạc, Nhẫn bạc, Vòng tay bạc, Charm bạc, Dây chuyền bạc, Lắc tay bạc**.
- Nhập liệu từng sản phẩm với mã SKU riêng (ví dụ `VT-BAC-CZ-002`, `HT-BAC-MOON-007`), hình ảnh, giá bán, mô tả; đánh dấu sản phẩm "Mới!" cho hàng mới về.
- Thiết lập bộ lọc sản phẩm theo danh mục và khoảng giá, sắp xếp theo Nổi bật / Hàng mới về / Tên / Giá.

### Bước 4 — Soạn nội dung trang tĩnh & chính sách

- Trang chủ: banner giới thiệu, khối "Bạn đang tìm gì hôm nay?" dẫn nhanh đến từng danh mục, khối cam kết thương hiệu (Bạc 925 kiểm định, Đổi trả dễ dàng, Giao hàng toàn quốc).
- Trang **Policy** tổng hợp 5 nhóm chính sách: Đổi trả/Hoàn tiền, Bảo hành, Vận chuyển, Bảo mật thông tin, Thanh toán — trình bày dạng mục lục có neo-link (anchor) để điều hướng nhanh trong cùng một trang.
- Trang Liên hệ, Hướng dẫn bảo quản, Blog, Sự kiện phục vụ mục tiêu giữ chân và chăm sóc khách hàng.

### Bước 5 — Kiểm thử & hoàn thiện

- Kiểm tra luồng thao tác: thêm giỏ hàng, thêm wishlist, chuyển trang danh mục ↔ sản phẩm.
- Rà soát tính nhất quán nội dung chính sách (thời gian đổi trả, mức hoàn tiền theo từng trường hợp, phí vận chuyển theo khu vực).
- Kiểm tra hiển thị responsive và các thẻ SEO cơ bản (meta title, meta description, Open Graph) do Odoo tự sinh.

---

## 3. Cấu trúc website

```
silvora.space/
├── /                                # Trang chủ
├── /shop                            # Danh sách tất cả sản phẩm (lọc, sắp xếp)
│   ├── /shop/category/hoa-tai-bac-3       # Hoa tai bạc
│   ├── /shop/category/nhan-bac-1          # Nhẫn bạc
│   ├── /shop/category/vong-tay-bac-4      # Vòng tay bạc
│   ├── /shop/category/charm-bac-5         # Charm bạc
│   ├── /shop/category/day-chuyen-bac-6    # Dây chuyền bạc
│   └── /shop/category/lac-tay-bac-7       # Lắc tay bạc
├── /shop/<slug-san-pham>            # Trang chi tiết từng sản phẩm
├── /shop/cart                       # Giỏ hàng
├── /shop/wishlist                   # Danh sách yêu thích
├── /event                           # Trang sự kiện
├── /blog                            # Blog thương hiệu
├── /contactus                       # Liên hệ
├── /policy                          # Chính sách khách hàng (5 mục: đổi trả, bảo hành,
│                                     #   vận chuyển, bảo mật, thanh toán)
├── /huong-dan-bao-quan              # Hướng dẫn bảo quản trang sức bạc
├── /cookie-policy                   # Chính sách cookie
└── /web/login                       # Đăng nhập tài khoản
```

---

## 4. Ảnh minh họa

![Ảnh trang chủ ]
<img width="1912" height="1050" alt="image" src="https://github.com/user-attachments/assets/7192d0fc-2c70-499a-ace6-3b9a5f60a094" />
![Ảnh Danh Mục Sản Phẩm]
<img width="1878" height="1053" alt="image" src="https://github.com/user-attachments/assets/0168bfdb-f508-48c7-b389-ff85217fb596" />

![Ảnh Chi Tiết Sản Phẩm]
<img width="1883" height="1048" alt="image" src="https://github.com/user-attachments/assets/7c517930-3fab-41f0-ad9b-0c728328b273" />

![Ảnh Policy]
<img width="1860" height="1042" alt="image" src="https://github.com/user-attachments/assets/a6278270-9f34-475a-bd27-6ba2424f9038" />

![Ảnh A+ Content]
<img width="1470" height="796" alt="image" src="https://github.com/user-attachments/assets/245ceb00-1ffe-4142-94c9-1263983321a0" />

---

## 5. Kết quả đạt được

- Vận hành thử nghiệm một cửa hàng online **6 danh mục sản phẩm** với 30 sản phẩm trang sức bạc, đầy đủ mã SKU, ảnh, giá, và trạng thái "Mới!".
- Hoàn thiện đầy đủ hệ thống trang tĩnh cần thiết cho một sàn TMĐT: chính sách đổi trả/hoàn tiền, bảo hành, vận chuyển, bảo mật thông tin, thanh toán — trình bày rõ ràng theo dạng mục lục có anchor-link.
- Xây dựng được luồng mua sắm cơ bản: khám phá danh mục → xem sản phẩm → thêm giỏ hàng/wishlist, tận dụng module eCommerce có sẵn của Odoo thay vì code từ đầu.
- Thiết lập bộ nhận diện thương hiệu nhất quán: tên gọi, tagline, tông màu bạc – tối giản, thông tin liên hệ và mạng xã hội đồng bộ trên toàn site.

## 6. Bài học rút ra

- **Về nền tảng**: Sử dụng Odoo giúp rút ngắn đáng kể thời gian dựng một website TMĐT đầy đủ chức năng so với code thuần, nhưng đòi hỏi hiểu đúng cấu trúc dữ liệu (category, product, website page) để cấu hình đúng ngay từ đầu, tránh phải sửa lại nhiều lần.
- **Về nội dung chính sách**: Chính sách khách hàng (đổi trả, bảo hành, vận chuyển...) cần được viết cụ thể theo từng trường hợp (ví dụ mức hoàn tiền 100%/70%/không hoàn) thay vì chung chung, giúp giảm tranh chấp và tăng độ tin cậy cho khách hàng thực tế.
- **Về quản lý sản phẩm**: Đặt mã SKU có quy tắc rõ ràng theo danh mục (VT-, HT-, VC-, NH-, CH-...) giúp việc quản lý và tìm kiếm sản phẩm trong hệ thống dễ dàng hơn khi số lượng sản phẩm tăng lên.
- **Về trải nghiệm người dùng**: Trang chủ với khối "Bạn đang tìm gì hôm nay?" dẫn thẳng vào từng danh mục giúp rút ngắn hành trình mua hàng, phù hợp với hành vi lướt nhanh của khách hàng trẻ trên di động.

---

