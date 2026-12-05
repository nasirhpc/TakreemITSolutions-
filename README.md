# Takreem IT Solutions — Modernized Website (takreemits.com)

আধুনিকায়িত single-page ওয়েবসাইট — পুরোনো `index.html`-এর সব আসল বাংলা কনটেন্ট, যোগাযোগের তথ্য ও Formspree ফর্ম অপরিবর্তিত রেখে নতুন করে তৈরি।

## ফাইল তালিকা / Files

| File | Description |
|---|---|
| `index.html` | সম্পূর্ণ ওয়েবসাইট (একটাই ফাইল — CSS ও JS ভেতরেই) |
| `robots.txt` | Search engine-এর জন্য robots ফাইল (sitemap-এর লিংকসহ) — repo/hosting root-এ রাখতে হবে |
| `sitemap.xml` | Sitemap (শুধু homepage: https://takreemits.com/) — repo/hosting root-এ রাখতে হবে |
| `assets/logo.png` | অফিসিয়াল ফুল লোগো লকআপ (648×470, সাদা ব্যাকগ্রাউন্ড) — footer-এ সাদা কার্ডে ও og:image হিসেবে ব্যবহৃত। Source: https://www.ems.takreemits.com/nasir/logo.png |
| `assets/logo-full.png` | অফিসিয়াল লোগোর মূল 1024×1024 version (archive) |
| `assets/icon.png` | আইকন-শুধু mark (512×512) — navigation-এ wordmark-এর পাশে ব্যবহৃত; favicon গুলো এখান থেকেই তৈরি |
| `assets/favicon.ico`, `favicon-16/32/180/192/512.png` | Favicon set (icon থেকে generated) |
| `assets/founder.jpg` | প্রতিষ্ঠাতা হোজ্জা মো. নাসির উদ্দিনের ছবি (374×600) |
| `assets/hamdard.jpg` | হামদর্দ পাবলিক কলেজের লোগো (220×240) |

## v2-তে যা যোগ হয়েছে / v2 changelog (2026-12-05)

- **সব সেবা এখন main domain-এ:** Services সেকশন নতুন করে ৬টি বিস্তারিত কার্ডে সাজানো — (১) EMS — শিক্ষা প্রতিষ্ঠান ব্যবস্থাপনা (৮টি bullet: ভর্তি, হাজিরা, ফলাফল, ফি, শিক্ষক ব্যবস্থাপনা, রুটিন/নোটিশ, SMS, বিকাশ/নগদ পেমেন্ট), (২) কাস্টম মডিউল, (৩) ওয়েবসাইট — বিজনেস পোর্টফোলিও, (৪) আইটি সাপোর্ট, (৫) হোস্টিং ও VPS, (৬) ডিজিটাল মার্কেটিং। সব তথ্য কোম্পানির নিজের EMS subdomain (ems.takreemits.com) থেকে যাচাই করে নেওয়া। Contact form-এর সেবা select-এও এখন এই ৬টি সেবা + "অন্যান্য" আছে।
- **নতুন #ems-features সেকশন:** তিনটি access portal (অ্যাডমিন প্যানেল / শিক্ষক প্যানেল / ছাত্র-অভিভাবক), "খাতা-কলম বনাম EMS" তুলনা টেবিল (accessible: `th scope`, মোবাইলে scroll), SMS নোটিফিকেশন ও বিকাশ/নগদ অনলাইন পেমেন্ট benefit কার্ড, এবং লাইভ ডেমো CTA (https://ems.takreemits.com/demo/)।
- **নতুন "কেন Takreem IT Solutions?" সেকশন:** ৪টি পয়েন্ট — বাংলায় সম্পূর্ণ সাপোর্ট / প্রতিষ্ঠান অনুযায়ী তৈরি / নিরাপদ ও নির্ভরযোগ্য (নিয়মিত ব্যাকআপ) / সবসময় পাশে থাকি।
- **আসল testimonial:** আগের trust strip-এর বদলে "ক্লায়েন্টরা যা বলেন" সেকশনে EMS সাইটে প্রকাশিত ৪টি আসল মতামত (নাম ও পদবিসহ) — মো. নজরুল ইসলাম (অধ্যক্ষ, হামদর্দ পাবলিক কলেজ), গোলাম মোস্তফা, আব্দুল কাহহার সিদ্দিকী, মাহবুব আলম। ক্লায়েন্ট grid আগের মতোই আছে।
- **নতুন #faq সেকশন:** EMS সাইটের ৪টি আসল প্রশ্নোত্তর (কম্পিউটার জানা লাগবে কিনা / পুরনো তথ্য আনা / খরচ / ফ্রি ডেমো) — accessible `<details>/<summary>` accordion দিয়ে।
- **SEO আরও সম্পূর্ণ:** meta keywords যোগ; meta description-এ এখন সব ৬টি সেবার নাম; LocalBusiness JSON-LD-তে `hasOfferCatalog` (৬টি সেবা, কোনো দাম নয়); আলাদা **FAQPage JSON-LD**; নতুন `robots.txt` ও `sitemap.xml`।
- **দাম সরানো হয়েছে (গুরুত্বপূর্ণ):** v1-এর #projects EMS কার্ডে থাকা "মাসিক ৳৪,৯৯৯ থেকে / সেটআপ ফি ৳৯,৯৯৯" লেখাটি **মুছে দেওয়া হয়েছে** — EMS সাইটে কোনো নির্দিষ্ট দাম নেই; খরচ প্রতিষ্ঠানের আকার ও সুবিধা অনুযায়ী নির্ধারিত হয় (FAQ-র উত্তরেও তাই বলা আছে)। এখন কার্ডে লেখা আছে "খরচ প্রতিষ্ঠানের আকার ও সুবিধা অনুযায়ী — বিস্তারিত জানতে যোগাযোগ করুন"।
- **Nav হালনাগাদ:** হোম / প্রতিষ্ঠাতা / সেবা / প্রজেক্ট / ক্লায়েন্ট / জিজ্ঞাসা (#faq) / যোগাযোগ — "মিশন ও ভিশন" nav থেকে বাদ (সেকশনটি পেজে আগের মতোই আছে)।

## পুরোনো version-এর তুলনায় যা বদলেছে / What changed (v1)

- **কোনো Tailwind Play CDN বা AOS নেই** — এখন পরিষ্কার custom CSS (CSS variables: `--green`, `--green-dark`, `--gold`) ও vanilla JavaScript। Scroll-animation এখন IntersectionObserver দিয়ে; JavaScript বন্ধ থাকলেও সব কনটেন্ট পুরোপুরি দেখা যাবে।
- **SEO সম্পূর্ণ করা হয়েছে:** Bengali meta description, canonical (`https://takreemits.com/`), Open Graph + Twitter Card, `theme-color`, এবং JSON-LD LocalBusiness schema (আসল ঠিকানা, ফোন, ইমেইলসহ)।
- **Favicon:** কোম্পানির অফিসিয়াল লোগোর icon থেকে তৈরি সম্পূর্ণ favicon set।
- **সব ছবি এখন local** — postimg/flaticon hotlink সম্পূর্ণ বাদ। বাকি ক্লায়েন্ট স্কুলগুলোর জন্য একই ভুল আইকনের বদলে CSS monogram tile ব্যবহার করা হয়েছে।
- **নতুন #projects সেকশন:** Hero-র "আমাদের প্রজেক্ট" বাটন এখন আসল প্রজেক্ট সেকশনে যায় — EMS কার্ড (মডিউল ও https://ems.takreemits.com ও লাইভ ডেমোর লিংকসহ), ওয়েবসাইট ও মার্কেটিং কার্ড। (দ্রষ্টব্য: v1-এ এই কার্ডে একটি দাম লেখা ছিল — v2-তে তা সরিয়ে দেওয়া হয়েছে, উপরের v2 changelog দেখুন।)
- **সেবা সম্প্রসারিত:** ৩টি সেবার প্রতিটিতে ২–৩টি bullet point ও contact CTA।
- **"আস্থা রেখেছেন যারা" trust strip** — ক্লায়েন্ট প্রতিষ্ঠানগুলোর নাম (কোনো বানোয়াট testimonial quote নয়)।
- **Contact form উন্নত:** নতুন ফোন/WhatsApp field ও সেবা select (শিক্ষা ম্যানেজমেন্ট / ওয়েবসাইট / মার্কেটিং / অন্যান্য) যোগ; honeypot (`_gotcha`) আগের মতোই; সফল/ব্যর্থ বার্তা এখন পেজের ভেতরেই দেখায় (কোনো `alert()` নয়)। Formspree endpoint অপরিবর্তিত: `https://formspree.io/f/mzdgjqyl`
- **Counter fix:** প্রতিটি counter এখন ঠিক একবারই চলে (unobserve + started flag, `requestAnimationFrame`), `prefers-reduced-motion` সম্মান করে।
- **Accessibility:** `<main>`, skip link, সঠিক heading order (প্রতিষ্ঠাতার নাম এখন h3), menu বাটনে `aria-expanded/aria-controls/aria-label`, Escape দিয়ে মেনু বন্ধ, মেনু খোলা থাকলে body scroll lock, form label–input `for/id` জোড়া, সব ছবিতে সঠিক alt text, focus-visible style।
- **ছোট fix:** ইমেইল এখন `mailto:` লিংক; Facebook URL lowercase (`https://www.facebook.com/takreemits`); footer-এর সাল JavaScript দিয়ে স্বয়ংক্রিয়; প্রতিষ্ঠাতার bio-তে "একজন শিক্ষক হিসেবে" পুনরাবৃত্তি সরানো হয়েছে।
- **Responsive:** 960px / 860px / 600px breakpoint, মোবাইলে কম vertical padding।

## প্রকাশের ধাপ / Publishing steps

**Option A — GitHub (বর্তমান পদ্ধতি):**
1. Repo `nasirhpc/TakreemITSolutions-`-তে যান।
2. পুরোনো `index.html` এই নতুন `index.html` দিয়ে replace করুন (Upload files / Edit)।
3. পুরো `assets/` ফোল্ডারটাও একই repo-তে upload করুন — যাতে `index.html`-এর পাশে `assets/logo.png`, `assets/icon.png`, favicon গুলো, `founder.jpg`, `hamdard.jpg` থাকে।
4. **`robots.txt` ও `sitemap.xml` repo-র root-এ upload করুন** (index.html-এর পাশে, কোনো ফোল্ডারের ভেতরে নয়) — যাতে https://takreemits.com/robots.txt ও https://takreemits.com/sitemap.xml ঠিকানায় পাওয়া যায়।
5. Commit করুন। Vercel deploy সম্পন্ন হলে live সাইট আপডেট হয়ে যাবে।

**Option B — সরাসরি hosting:**
1. `takreemits.com`-এর hosting root (public_html)-এ `index.html`, `robots.txt`, `sitemap.xml` ও পুরো `assets/` ফোল্ডার upload করুন।
2. Browser-এ https://takreemits.com খুলে যাচাই করুন — লোগো, favicon (browser tab-এ), ছবি ও ফর্ম ঠিকমতো আসছে কিনা।

> নোট: ফাইলগুলো আপলোডের পর live সাইটে পরিবর্তন দেখা যাবে; deploy/cache-এর কারণে কয়েক মিনিট লাগতে পারে। Hard refresh (Ctrl+F5) করে যাচাই করুন।
