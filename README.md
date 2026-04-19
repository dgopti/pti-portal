# PTI Business Portal

HR Management Suite cho bảo hiểm nhóm — thiết kế cho HR Manager Việt Nam.

## 📦 Modules

| Module | File | Nội dung |
|--------|------|----------|
| Dashboard | `index.html` | Landing page + navigation |
| HR Dashboard | `pti_hr_dashboard.html` | KPI, claim list, utilization chart |
| Claim Management | `pti_claim_screens.html` | Claim list, detail + AI scoring, new claim wizard 4 bước OCR |
| Members & Analytics | `pti_members_analytics.html` | CRUD members, bulk Excel upload, analytics drill-down 7 module |
| Renewal Flow | `pti_renewal_flow.html` | Đàm phán điều khoản, e-signature, OTP, confetti |
| Settings & Core | `pti_core_completion.html` | Settings 8 panels, permission matrix, mobile responsive, onboarding |
| Advanced | `pti_group2_3.html` | Notification center, Invoice/VAT, Wellness dashboard, API docs |

## 🚀 Deploy lên Vercel

### Cách 1 — GitHub + Vercel (khuyên dùng)

```bash
# 1. Giải nén và khởi tạo git
cd pti-portal
git init
git add .
git commit -m "feat: initial PTI Business Portal"

# 2. Push lên GitHub
git remote add origin https://github.com/YOUR_USERNAME/pti-portal.git
git push -u origin main

# 3. Import vào Vercel
# → vercel.com/new → Import Git Repository → chọn pti-portal
# → Framework Preset: Other → Root Directory: ./ → Deploy
```

### Cách 2 — Vercel CLI

```bash
npm i -g vercel
cd pti-portal
vercel --prod
```

### Cách 3 — Drag & Drop

Vào [vercel.com/new](https://vercel.com/new) → kéo thả thư mục `pti-portal/` vào.

## 💻 Chạy local

```bash
# Không cần cài đặt gì — mở thẳng file HTML
open public/index.html

# Hoặc dùng serve (Node.js)
npm install
npm start
# → http://localhost:3000
```

## 🏗 Cấu trúc thư mục

```
pti-portal/
├── public/
│   ├── index.html                  ← Landing page
│   ├── pti_hr_dashboard.html
│   ├── pti_claim_screens.html
│   ├── pti_members_analytics.html
│   ├── pti_renewal_flow.html
│   ├── pti_core_completion.html
│   └── pti_group2_3.html
├── vercel.json                     ← Vercel config
├── package.json
└── README.md
```

## 🛠 Tech Stack

- **Pure HTML/CSS/JS** — không framework, không build step
- **IBM Plex Sans + Mono** — Google Fonts
- **CSS Variables** — design system nhất quán, dark theme
- **Vanilla JS** — tất cả interactions không cần thư viện
- **Static files** — deploy bất kỳ nơi nào hỗ trợ static hosting

## 📱 Responsive

- Desktop: 1280px+ (full layout)
- Tablet: 768–1024px (2-column)
- Mobile: 375px+ (bottom nav, card list)

## ✨ Features

- ✅ Claim management với 48h SLA tracking
- ✅ AI OCR simulation cho hóa đơn bệnh viện
- ✅ Member CRUD + bulk Excel upload
- ✅ Analytics drill-down 7 module (click vào chart)
- ✅ Renewal wizard với e-signature + OTP
- ✅ Permission matrix RBAC
- ✅ Notification inbox với filter
- ✅ Invoice history + VAT download
- ✅ Wellness dashboard ẩn danh
- ✅ API documentation với syntax highlighting
- ✅ Onboarding wizard 6 bước + tour overlay
- ✅ Mobile responsive phone frame demo

---

Designed for **PTI (Post and Telecommunication Joint Stock Insurance Corporation)** · Vietnam
