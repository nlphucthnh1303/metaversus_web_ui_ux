# METAVERSUS — Modern Metaverse Landing Page

![Metaversus Banner](public/favicon.ico) <!-- Placeholder for banner if any, using favicon for now or just a badge -->

[![Next.js](https://img.shields.io/badge/Next.js-13-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.0-38B2AC?style=flat-square&logo=tailwind-css)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-7.0-ff69b4?style=flat-square&logo=framer)](https://www.framer.com/motion/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**METAVERSUS** là một dự án giao diện web hiện đại, được thiết kế để mang lại trải nghiệm người dùng (UX) đỉnh cao và UI bắt mắt theo chủ đề Metaverse. Dự án sử dụng sức mạnh của Next.js 13 kết hợp với các hiệu ứng chuyển động mượt mà của Framer Motion, tạo nên một trang landing page sống động và chuyên nghiệp.

---

## 🚀 Key Features (Tính năng nổi bật)

- 🎨 **Modern UI/UX:** Thiết kế theo xu hướng hiện đại với Glassmorphism, Gradient và Dark mode huyền ảo.
- ✨ **Smooth Animations:** Tích hợp Framer Motion cho các hiệu ứng cuộn trang (scroll reveal), di chuột (hover) và chuyển cảnh tinh tế.
- 📱 **Fully Responsive:** Giao diện tương thích hoàn hảo trên mọi thiết kế từ Mobile, Tablet đến Desktop.
- 🧊 **Immersive Sections:** 
    - **Hero Section:** Lời chào ấn tượng với phong cách Metaverse.
    - **Explore Worlds:** Khám phá các thế giới khác nhau qua hiệu ứng tương tác.
    - **Get Started & What's New:** Hướng dẫn và cập nhật tính năng mới với đồ họa bắt mắt.
    - **World Map:** Bản đồ hiển thị kết nối người dùng toàn cầu.
    - **Insights & Feedback:** Các bài viết chuyên sâu và phản hồi từ người dùng.
- ⚡ **Optimized Performance:** Tốc độ tải trang nhanh nhờ cơ chế Server-side Rendering của Next.js.

---

## 🛠 Tech Stack (Công nghệ sử dụng)

| Công nghệ | Mô tả |
| :--- | :--- |
| **Next.js 13** | Framework React mạnh mẽ với cấu trúc App Router mới nhất. |
| **Tailwind CSS** | Thư viện CSS-first giúp xây dựng UI nhanh chóng và tùy biến cao. |
| **Framer Motion** | Thư viện animation hàng đầu cho React, giúp tạo ra các chuyển động mượt mà. |
| **JavaScript (ES6+)** | Ngôn ngữ lập trình chính của dự án. |
| **ESLint** | Công cụ kiểm tra lỗi mã nguồn (theo tiêu chuẩn Airbnb). |

---

## 📂 Architecture (Cấu trúc dự án)

Dự án được tổ chức theo cấu trúc module rõ ràng, dễ bảo trì:

```text
metaversus_web_ui_ux/
├── app/                # Cấu trúc App Router (layout, page chính, head)
├── components/        # Các UI components tái sử dụng (Navbar, Footer, Search...)
├── sections/          # Các phần nội dung chính của landing page (Hero, About, Explore...)
├── styles/            # Các tệp CSS global và cấu hình Tailwind
├── constants/         # Dữ liệu tĩnh, mock data (thế giới, tính năng, insights)
├── utils/             # Các hàm bổ trợ (định nghĩa các variant cho Framer Motion)
├── public/            # Tài nguyên tĩnh (Hình ảnh, Icons, Fonts)
├── tailwind.config.js # Cấu hình tùy chỉnh Tailwind CSS
└── package.json       # Quản lý dependencies và kịch bản lệnh
```

---

## 🛠 Getting Started (Hướng dẫn cài đặt)

### Điều kiện tiên quyết (Prerequisites)
- Đã cài đặt **Node.js** (Phiên bản khuyến nghị: 16.x trở lên).
- Trình quản lý gói **npm** hoặc **yarn**.

### Các bước cài đặt
1. **Clone repository:**
   ```bash
   git clone https://github.com/your-username/metaversus-web-ui-ux.git
   cd metaversus-web-ui-ux
   ```

2. **Cài đặt các gói phụ thuộc:**
   ```bash
   npm install
   # hoặc nếu dùng yarn
   yarn install
   ```

3. **Cấu hình môi trường (Nếu cần):**
   *Tạo file `.env.local` nếu dự án có sử dụng biến môi trường (hiện tại dự án chạy chủ yếu với dữ liệu tĩnh).*

---

## 💻 Usage (Hướng dẫn sử dụng)

### Chạy dự án ở môi trường Local Development
Để khởi động server ảo và xem thay đổi trực tiếp:
```bash
npm run dev
# hoặc
yarn dev
```
Sau đó truy cập: [http://localhost:3000](http://localhost:3000)

### Build cho môi trường Production
Để tối ưu hóa mã nguồn và sẵn sàng deploy:
```bash
npm run build
npm run start
```

---

## 🤝 Contributing (Đóng góp)

Mọi đóng góp nhằm cải thiện dự án đều được trân trọng! Quy trình đóng góp như sau:
1. **Fork** dự án này.
2. Tạo một **Branch** mới cho tính năng của bạn (`git checkout -b feature/AmazingFeature`).
3. **Commit** thay đổi của bạn (`git commit -m 'Add some AmazingFeature'`).
4. **Push** lên branch đã tạo (`git push origin feature/AmazingFeature`).
5. Mở một **Pull Request**.

---

## 📄 License

Dự án này được cấp phép theo **MIT License**. Bạn có thể tự do sử dụng cho mục đích cá nhân và thương mại.

---

**Cảm ơn bạn đã quan tâm đến dự án METAVERSUS! Nếu thấy hay, hãy tặng cho mình một ⭐ trên GitHub nhé!** 🚀
