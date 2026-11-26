<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0F19,45:059669,80:10B981,100:34D399&height=210&section=header&text=IPO%20Finance%20Tracker&fontSize=44&fontColor=F8FAFC&fontAlignY=38&desc=Full-Stack%20IPO%20Investment%20%E2%80%A2%20Cash%20Flow%20%E2%80%A2%20Profit-Share%20Platform&descSize=16&descAlignY=62&animation=fadeIn" width="100%" alt="IPO Finance Tracker Banner" />

<br/>

<!-- Typing Animation -->
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2600&pause=900&color=10B981&center=true&vCenter=true&width=780&lines=Next.js+16+%C2%B7+React+19+%C2%B7+TypeScript+%C2%B7+Supabase+Full-Stack+App;Role-Based+IPO+Tracking%2C+Cash+Ledger+and+Profit+Sharing;Halka+Arz+Ba%C5%9Fvuru%2C+SS+Kontrol%C3%BC+ve+K%C3%A2r+Payla%C5%9F%C4%B1m+Sistemi;Live+on+Vercel+%E2%86%92+arz-finans-takip.vercel.app" alt="Typing SVG" />

<br/><br/>

<!-- Quick Action Pills -->
<p>
  <a href="https://arz-finans-takip.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/Live_Demo-arz--finans--takip.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0B0F19" alt="Live Demo" />
  </a>
  <a href="#-tech-stack--teknoloji-yığını">
    <img src="https://img.shields.io/badge/Stack-Next.js_16_%C2%B7_Supabase-059669?style=for-the-badge&logo=nextdotjs&logoColor=white&labelColor=0B0F19" alt="Next.js 16 & Supabase" />
  </a>
  <a href="https://github.com/yorukokan" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-yorukokan-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=0B0F19" alt="GitHub" />
  </a>
  <a href="https://linkedin.com/in/okanyoruk" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-okanyoruk-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0B0F19" alt="LinkedIn" />
  </a>
  <a href="mailto:okanyoruk.tr@gmail.com">
    <img src="https://img.shields.io/badge/Email-okanyoruk.tr@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0B0F19" alt="Email" />
  </a>
</p>

</div>

---

## 🎯 Overview · Proje Özeti

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🇬🇧 English</h3>
      <p>
        <b>IPO Finance Tracker</b> (<i>Arz Finans Takip</i>) is a full-stack web application built with <b>Next.js 16 App Router</b>, <b>React 19</b>, <b>TypeScript</b>, <b>Tailwind CSS v4</b>, and <b>Supabase</b> to centralize multi-user IPO (Initial Public Offering) financing workflows.
      </p>
      <p>
        It separates <b>Admin</b> and <b>User</b> roles to track bank/brokerage accounts, IPO applications, allocated lots, sale entries, mandatory screenshot proofs (application, portfolio, sale, and repayment receipts), cash transfers, and per-user profit-share calculations in a single dashboard.
      </p>
      <p>
        🌐 <b>Live App:</b> <a href="https://arz-finans-takip.vercel.app">arz-finans-takip.vercel.app</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🇹🇷 Türkçe</h3>
      <p>
        <b>IPO Finance Tracker</b> (<i>Arz Finans Takip</i>), çok kullanıcılı halka arz finansman süreçlerini tek bir panelde toplamak için <b>Next.js 16 App Router</b>, <b>React 19</b>, <b>TypeScript</b>, <b>Tailwind CSS v4</b> ve <b>Supabase</b> ile geliştirilmiş full-stack bir web uygulamasıdır.
      </p>
      <p>
        <b>Yönetici (Admin)</b> ve <b>Kullanıcı (User)</b> rollerini ayırarak banka/aracı kurum hesaplarını, halka arz başvurularını, tahsis edilen lotları, satış kayıtlarını, zorunlu ekran görüntüsü kanıtlarını (başvuru, portföy, satış ve geri ödeme dekontları), para transferlerini ve kullanıcı bazlı kâr paylaşımını merkezi olarak takip eder.
      </p>
      <p>
        🌐 <b>Canlı Uygulama:</b> <a href="https://arz-finans-takip.vercel.app">arz-finans-takip.vercel.app</a>
      </p>
    </td>
  </tr>
</table>

---

## ✨ Key Features · Öne Çıkan Özellikler

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔐 Role-Based Auth &amp; Hub · Rol Bazlı Giriş ve Merkez</h4>
      <b>EN:</b> Email/password login and registration via Supabase Auth with automatic profile lookup (<code>admin</code> / <code>user</code>) and tailored quick-access dashboards.<br/>
      <b>TR:</b> Supabase Auth ile e-posta/şifre girişi ve kayıt, otomatik profil/rol kontrolü (<code>admin</code> / <code>user</code>) ve role özel hızlı erişim merkezi.<br/><br/>
      <code>app/page.tsx</code> · <code>lib/supabase.ts</code>
    </td>
    <td width="50%" valign="top">
      <h4>👤 User Operations Portal · Kullanıcı İşlem Ekranı</h4>
      <b>EN:</b> Create applications for open IPOs, update allocated lots and sale prices, upload JPG/PNG/WebP screenshots (up to 8 MB), and submit repayment receipts.<br/>
      <b>TR:</b> Açık halka arzlara başvuru oluşturma, tahsis edilen lot ve satış bilgisi girme, 8 MB'a kadar JPG/PNG/WebP SS yükleme ve geri ödeme dekontu bildirme.<br/><br/>
      <code>app/my/page.tsx</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🛠️ Users, Accounts &amp; Profit Share · Kullanıcı ve Hesap Yönetimi</h4>
      <b>EN:</b> Manage registered users, assign custom <code>profit_share_rate</code> percentages (0–100%), and register bank/brokerage accounts per user.<br/>
      <b>TR:</b> Kayıtlı kullanıcıları listeleme, kullanıcı bazlı kâr payı oranı (<code>profit_share_rate</code>) belirleme ve banka/aracı kurum hesabı tanımlama.<br/><br/>
      <code>app/admin/page.tsx</code>
    </td>
    <td width="50%" valign="top">
      <h4>📈 IPO Lifecycle Management · Halka Arz Yönetimi</h4>
      <b>EN:</b> Create and edit IPO offerings with stock codes, application date windows, offering prices, and status transitions (<code>upcoming</code>, <code>open</code>, <code>closed</code>, <code>listed</code>, <code>cancelled</code>).<br/>
      <b>TR:</b> Şirket adı, borsa kodu, başvuru tarih aralığı, arz fiyatı ve durum geçişleriyle halka arz oluşturma ve düzenleme.<br/><br/>
      <code>app/admin/offerings/page.tsx</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📋 Master Ledger &amp; SS Audit · Genel Tablo ve Belge Kontrolü</h4>
      <b>EN:</b> Filter all investments by user, IPO, status, sale state, or missing documents; inspect uploaded screenshots and manage investment states.<br/>
      <b>TR:</b> Tüm yatırımları kullanıcı, halka arz, durum, satış durumu ve eksik belgeye göre filtreleme; yüklenen SS'leri inceleme ve kayıt yönetimi.<br/><br/>
      <code>app/admin/table/page.tsx</code>
    </td>
    <td width="50%" valign="top">
      <h4>💸 Cash Flow Ledger · Para Hareketleri</h4>
      <b>EN:</b> Track <code>admin_to_user</code> and <code>user_to_admin</code> transfers, calculate per-account net outside cash, and preview repayment receipts.<br/>
      <b>TR:</b> <code>admin_to_user</code> ve <code>user_to_admin</code> transferlerini kaydetme, hesap bazında dışarıdaki net bakiyeyi hesaplama ve dekont önizleme.<br/><br/>
      <code>app/admin/cash/page.tsx</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📊 Per-IPO Summary · Halka Arz Özeti</h4>
      <b>EN:</b> Aggregated totals per offering: investment count, unique accounts, lots, cost, sales, gross profit, admin/user shares, and missing SS counters.<br/>
      <b>TR:</b> Her halka arz için toplam işlem, tekil hesap, lot, maliyet, satış, brüt kâr, admin/kullanıcı payı ve eksik SS sayıları.<br/><br/>
      <code>app/admin/offerings-summary/page.tsx</code>
    </td>
    <td width="50%" valign="top">
      <h4>🏠 Executive Overview · Yönetici Genel Bakış</h4>
      <b>EN:</b> System-wide KPI cards covering active/sold/closed investments, missing screenshots, total profit split, cash sent/returned, and open IPOs.<br/>
      <b>TR:</b> Aktif/satılan/kapalı işlemler, eksik ekran görüntüleri, toplam kâr dağılımı, nakit akışı ve açık halka arzlar için özet KPI ekranı.<br/><br/>
      <code>app/admin/overview/page.tsx</code>
    </td>
  </tr>
</table>

---

## 🏗️ Architecture · Mimari

```text
┌────────────────────────────────────────────────────────────────────────────┐
│                        Next.js 16 App Router (Client UI)                   │
│                                                                            │
│   / (app/page.tsx) ──── Auth (Login / Register) & Role-Based Hub           │
│         │                                                                  │
│         ├──► User Role ──► /my (app/my/page.tsx)                           │
│         │                    • IPO Applications & Lot/Sale Updates         │
│         │                    • Screenshot Uploads (SS & Repayment Receipt) │
│         │                                                                  │
│         └──► Admin Role ─► /admin                  (Users & Accounts)      │
│                            /admin/offerings        (IPO CRUD & Status)     │
│                            /admin/table            (Master Ledger & Audit) │
│                            /admin/cash             (Cash Flow & Receipts)  │
│                            /admin/offerings-summary(Per-IPO Aggregates)    │
│                            /admin/overview         (Executive KPIs)        │
└────────────────────────────────────┬───────────────────────────────────────┘
                                     │
                             lib/supabase.ts
                     (@supabase/supabase-js client)
                                     │
         ┌───────────────────────────┼───────────────────────────┐
         ▼                           ▼                           ▼
┌─────────────────┐      ┌───────────────────────┐      ┌─────────────────┐
│  Supabase Auth  │      │  Supabase PostgreSQL  │      │Supabase Storage │
│                 │      │                       │      │                 │
│ • Email/Pass    │      │ • profiles            │      │ Bucket:         │
│ • Session State │      │ • accounts            │      │   documents     │
│                 │      │ • offerings           │      │                 │
│                 │      │ • investments         │      │ • application_ss│
│                 │      │ • cash_transactions   │      │ • portfolio_ss  │
│                 │      │ • documents           │      │ • sale_ss       │
│                 │      │                       │      │ • repayment_    │
│                 │      │                       │      │   receipt       │
└─────────────────┘      └───────────────────────┘      └─────────────────┘
```

---

## 🛠️ Tech Stack · Teknoloji Yığını

<div align="center">

<p>
  <img src="https://img.shields.io/badge/Next.js-16.2.10-000000?style=for-the-badge&logo=nextdotjs&logoColor=white&labelColor=0D1117" alt="Next.js 16.2.10" />
  <img src="https://img.shields.io/badge/React-19.2.4-61DAFB?style=for-the-badge&logo=react&logoColor=black&labelColor=0D1117" alt="React 19.2.4" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white&labelColor=0D1117" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white&labelColor=0D1117" alt="Tailwind CSS 4" />
</p>

<p>
  <img src="https://img.shields.io/badge/Supabase-2.110.1-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white&labelColor=0D1117" alt="Supabase" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white&labelColor=0D1117" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/ESLint-9-4B32C3?style=for-the-badge&logo=eslint&logoColor=white&labelColor=0D1117" alt="ESLint 9" />
  <img src="https://img.shields.io/badge/Vercel-Production-000000?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0D1117" alt="Vercel" />
</p>

</div>

---

## 📂 Project Structure · Proje Yapısı

```text
ipo-finance-tracker/
├── app/
│   ├── admin/
│   │   ├── cash/
│   │   │   └── page.tsx              # Cash flow ledger (admin_to_user / user_to_admin) & receipt preview
│   │   ├── offerings/
│   │   │   └── page.tsx              # IPO offering creation, editing & lifecycle status
│   │   ├── offerings-summary/
│   │   │   └── page.tsx              # Per-IPO aggregated profit, cost, lots & missing SS report
│   │   ├── overview/
│   │   │   └── page.tsx              # Executive KPI dashboard across all modules
│   │   ├── table/
│   │   │   └── page.tsx              # Master investment ledger with multi-criteria filters & SS audit
│   │   └── page.tsx                  # User management, profit_share_rate & bank account assignment
│   ├── my/
│   │   └── page.tsx                  # User portal: IPO applications, lot/sale entry, SS & receipt uploads
│   ├── globals.css                   # Tailwind CSS v4 entry & theme tokens
│   ├── layout.tsx                    # Root layout (Geist & Geist Mono fonts, metadata)
│   └── page.tsx                      # Auth screen (login/register) & role-based home hub
├── lib/
│   └── supabase.ts                   # Supabase browser client initialization
├── eslint.config.mjs                 # ESLint 9 flat config (next/core-web-vitals + typescript)
├── next.config.ts                    # Next.js configuration
├── package.json                      # Dependencies & npm scripts
├── postcss.config.mjs                # PostCSS config (@tailwindcss/postcss)
├── tsconfig.json                     # TypeScript 5 configuration
└── README.md                         # Project documentation
```

---

## 🚀 Getting Started · Kurulum ve Çalıştırma

### 1. Clone the Repository · Repoyu Klonla

```bash
git clone https://github.com/yorukokan/ipo-finance-tracker.git
cd ipo-finance-tracker
```

### 2. Install Dependencies · Bağımlılıkları Yükle

```bash
npm install
```

### 3. Configure Environment Variables · Ortam Değişkenlerini Tanımla

Create a `.env.local` file in the project root with your Supabase credentials (`lib/supabase.ts` validates both variables at startup):

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

| Variable | Description (EN) | Açıklama (TR) |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project URL | Supabase proje URL'si |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your Supabase public anon key | Supabase public/anon anahtarı |

> **Note / Not:** Make sure your Supabase project has the `profiles`, `accounts`, `offerings`, `investments`, `cash_transactions`, and `documents` tables along with the `documents` storage bucket and appropriate Row Level Security (RLS) policies configured.

### 4. Run & Build Commands · Çalıştırma ve Derleme Komutları

```bash
# Development server (http://localhost:3000)
npm run dev

# Production build
npm run build

# Start production server
npm run start

# Run ESLint checks
npm run lint
```

---

<div align="center">

<!-- Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0F19,45:059669,80:10B981,100:34D399&height=100&section=footer" width="100%" alt="Footer Banner" />

<sub>⚡ <b>Okan Yörük</b> · Full-Stack IPO Finance Tracker · <a href="https://github.com/yorukokan">github.com/yorukokan</a></sub>

</div>
