# 🗺️ Advanced Red Teaming & APT Threat Emulation Roadmap

مرجع جامع و ساختاریافته ارتقای مهارت از تست نفوذ کلاسیک تا شبیه‌سازی حملات پیشرفته سایبری بر اساس متدولوژی **MITRE ATT&CK**.

---

### 🌐 پل‌های ارتباطی آکادمی RedTeamAPT
[![Website](https://img.shields.io/badge/Website-RedTeamAPT.ir-red?style=for-the-badge&logo=google-chrome&logoColor=white)](https://redteamapt.ir/roadmap/)
[![Telegram](https://img.shields.io/badge/Telegram-Channel-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/RedTeamAcademy)
[![YouTube](https://img.shields.io/badge/YouTube-Video_Roadmap-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@RedTeamAPT)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/redteamapt-academy/)

---

## 📊 دیاگرام کلی نقشه راه (Visual Roadmap)

![RedTeamAPT Roadmap](https://redteamapt.ir/wp-content/uploads/2026/08/Screenshot-2026-08-29-112843.png)

> 🎥 **مشاهده ویدیوی توضیحات کامل نقشه راه:** [تماشا در وب‌سایت آکادمی](https://redteamapt.ir/roadmap/)

---

## ⚖️ مقایسه رویکرد: تست نفوذ سنتی در برابر شبیه‌سازی APT

| مؤلفه ارزیابی | تست نفوذ کلاسیک (Penetration Testing) | عملیات رد تیم و شبیه‌سازی APT |
| :--- | :--- | :--- |
| **هدف اصلی** | کشف حداکثر آسیب‌پذیری‌ها در زمان محدود | سنجش قابلیت کشف، واکنش و تاب‌آوری سازمان |
| **وسعت ارزیابی** | محدود به دامنه و سامانه‌های از پیش تعیین‌شده | شبیه‌سازی کامل (فناوری، پرسنل، هویت و دسترسی) |
| **آگاهی مدافعان** | تیم آبی و کارشناسان SOC مطلع هستند | اجرای سناریو به‌صورت کاملاً کور (Black Box) |
| **زرادخانه تهاجمی** | اسکنرهای تجاری و ابزارهای آماده و عمومی | بدافزارها، لودرها و فریم‌ورک‌های C2 بازنویسی‌شده |
| **الگوی زمانی** | بازه‌های کوتاه چند روزه | حضور طولانی‌مدت چند ماهه با متد Low & Slow |

---

## 🧭 مراحل گام‌به‌گام نقشه راه تخصص

```mermaid
flowchart TD
    A[گام اول: Foundation & Active Directory] --> B[گام دوم: Post-Compromise & Credential Dumping]
    B --> C[گام سوم: Windows Internals & Defense Evasion]
    C --> D[گام چهارم: C2 Development & Malware Engineering]
    D --> E[گام پنجم: Adversary Emulation & APT Operations]

```

---

### 🔹 گام اول: ورود به عملیات تیم قرمز و شبیه‌سازی تهدیدات (Foundation)

* **تمرکز اصلی:** درک اصول شبیه‌سازی تهدید، مهندسی اجتماعی، دسترسی اولیه و بهره‌برداری از اکتیو دایرکتوری.
* **سرفصل‌های کلیدی:**
* نگاشت مأموریت در چارچوب MITRE ATT&CK
* جمع‌آوری اطلاعات و شناسایی پیشرفته (OSINT & Reconnaissance)
* مهندسی اجتماعی و سناریوهای فیشینگ هدفمند (Initial Access)
* مدیریت زیرساخت تهاجمی، ریدایرکتورها و امنیت عملیاتی (OPSEC)
* حملات احراز هویت Active Directory: Kerberoasting, AS-REP Roasting, DCSync, Delegation
* جعل هویت با تکنیک‌های Golden Ticket, Silver Ticket, Pass-the-Ticket, Pass-the-Hash
* بهره‌برداری از آسیب‌پذیری‌های دامین (Zerologon, PrintNightmare) و خروج امن داده (Data Exfiltration)



---

### 🔹 گام دوم: نفوذ عمیق، پایداری و جابجایی (Post-Compromise)

* **تمرکز اصلی:** استخراج اطلاعات هویتی، پایداری پنهان و جابجایی افقی (Lateral Movement).
* **سرفصل‌های کلیدی:**
* تحلیل پروتکل‌های احراز هویت (LSA, SSPI, NTLM, Kerberos)
* تخلیه حافظه پروسس LSASS، SAM محلی و متدهای Minidump
* سرقت پایگاه داده اکتیو دایرکتوری (`NTDS.dit`) و حملات DCSync
* استخراج کلیدهای DPAPI، پسوردهای GPP و WDigest
* تزریق به بسته‌های SSP و سرقت اعتبارات با ابزارهای بومی (LOLBins)
* کار با فریم‌ورک‌های C2 مدرن و ایجاد پایداری‌های پنهان (Persistence)



---

### 🔹 گام سوم: مهندسی معکوس و دور زدن مکانیزم‌های دفاعی (Evasion)

* **تمرکز اصلی:** کالبدشکافی ساختارهای داخلی ویندوز (Windows Internals)، رفتار EDR/XDR و تکنیک‌های Evasion.
* **سرفصل‌های کلیدی:**
* ساختار حافظه فرآیندها (PE Header, TEB, PEB)
* تفاوت User-mode و Kernel-mode و مکانیزم کارکرد EDR Hooking
* پیاده‌سازی Direct System Calls و Indirect Syscalls
* تکنیک‌های API Unhooking، تزریق کد در حافظه (Process Injection, Early Bird, Process Hollowing)
* فرار از دید اسکنرهای حافظه و مانیتورینگ امنیتی (AMSI & ETW Bypassing)



---

### 🔹 گام چهارم: توسعه ابزار و زیرساخت فرماندهی و کنترل (C2 Dev)

* **تمرکز اصلی:** برنامه‌نویسی اختصاصی ایمپلنت‌ها، لودرها و سرورهای C2 با زبان‌های سیستم‌سطح (C, C++, Rust, Go).
* **سرفصل‌های کلیدی:**
* معماری شبکه‌های ارتباطی C2 (HTTP/S, DNS, SMB, WebSockets)
* توسعه لودرهای بدون ردپا (In-Memory PE Loaders & Reflective DLL Injection)
* پنهان‌سازی و مبهم‌سازی رشته‌ها و کدها (String Obfuscation, API Hashing)
* رمزنگاری ترافیک و کانال‌های انتقال داده تهاجمی



---

## ⚠️ سلب مسئولیت قانونی (Disclaimer)

> کلیه مباحث، تکنیک‌ها و ابزارهای معرفی‌شده در این نقشه راه صرفاً با اهداف پژوهشی، آموزش تخصصی امنیت سایبری، تقویت لایه‌های دفاعی و تست نفوذ مجاز تهیه شده است. هرگونه استفاده غیرمجاز مشمول مسئولیت‌های قانونی خواهد بود.
مان

1. به صفحه اصلی سازمان (`[https://github.com/RedTeamAPT](https://github.com/RedTeamAPT)`) بروید.
2. در سمت راست روی گزینه **pin repositories** کلیک کنید.
3. تیک مخزن `RedTeam-Roadmap` را بزنید و روی **Save pins** کلیک کنید تا ریپازیتوری نقشه راه به صورت پین‌شده در صفحه اول سازمان قرار بگیرد.

```
