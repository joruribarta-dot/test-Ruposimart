# রুপসী মার্ট — ই-কমার্স সাইট (ধাপ ১)

React + TypeScript + Tailwind (web/), Node + Express + TypeScript (server/), PostgreSQL।

## কী আছে, কী বাকি

| বিষয় | অবস্থা |
|---|---|
| ক্যাটাগরি/সাবক্যাটাগরি, পণ্য, ছবি (WebP), সাইজ×রং স্টক, স্টকের ইতিহাস | তৈরি, পরীক্ষিত |
| সার্চ, ফিল্টার, কার্ট, কুপন, গেস্ট চেকআউট, COD, ট্র্যাকিং | তৈরি, পরীক্ষিত |
| অ্যাডমিন: প্রথম লগইনে পাসওয়ার্ড বদল, রোল, অডিট লগ, অর্ডার, ইনভয়েস প্রিন্ট, CSV রিপোর্ট | তৈরি, পরীক্ষিত (প্রিন্ট বাদে) |
| SSLCommerz পেমেন্ট ও যাচাই | কোড তৈরি; **নকল গেটওয়ে দিয়ে পরীক্ষিত**, আসল স্যান্ডবক্সে নয় |
| Steadfast বুকিং ও স্ট্যাটাস | কোড তৈরি; **নকল সার্ভার দিয়ে পরীক্ষিত**, আসল API-তে নয় |
| ক্রেতা অ্যাকাউন্ট, রিভিউ, রিটার্ন অনুরোধ | API পরীক্ষিত; ব্রাউজারে পুরো যাত্রা পরীক্ষা হয়নি |
| উইশলিস্ট, নিউজলেটার সংগ্রহ, পণ্য কপি | তৈরি, পরীক্ষা হয়নি |
| SEO: মেটা, Open Graph, Product schema, sitemap, robots | তৈরি (Breadcrumb schema বাদে) |
| SMS / ইমেইল / WhatsApp নোটিফিকেশন, OTP, পাসওয়ার্ড রিসেট | **বাকি** |
| বাংলা ও ইংরেজি (দোকান অংশ; অ্যাডমিন বাংলায়) | তৈরি, পরীক্ষিত। Google-এর জন্য আলাদা ইংরেজি URL নেই |
| সরাসরি bKash/Nagad API, স্বয়ংক্রিয় রিফান্ড (এখন শুধু স্ট্যাটাস; টাকা গেটওয়ে প্যানেল থেকে ফেরত দিতে হবে) | **বাকি** |
| ফ্ল্যাশ সেল কাউন্টডাউন, ট্রেন্ডিং/রিকমেন্ডেড, হোমে রিভিউ, সোশ্যাল গ্যালারি, ব্যানার ছবি, লোগো/রং সেটিংস | **বাকি** |
| অ্যাডমিনে ক্রেতা সম্পাদনা, একাধিক ঠিকানা, বাল্ক ইমপোর্ট, PDF/Excel রিপোর্ট ও বিস্তারিত বিশ্লেষণ, পরিত্যক্ত কার্ট, ব্লগ | **বাকি** |
| GA4, Meta Pixel, Search Console | **বাকি** |
| ক্লাউড ইমেজ স্টোরেজ (এখন সার্ভারের ডিস্কে) | **বাকি** |

## নিজের কম্পিউটারে চালানো
Node 22 ও PostgreSQL 16 লাগবে।

    createdb ruposi
    cd server && cp .env.example .env     # DATABASE_URL, অ্যাডমিন পাসওয়ার্ড দিন; স্থানীয়ভাবে NODE_ENV=development, BASE_URL=http://localhost:4000, TRUST_PROXY=0
    npm ci
    npm run seed                          # ক্যাটাগরি; নমুনা পণ্যসহ: npm run seed -- --demo
    cd ../web && npm ci && npm run build
    cd ../server && npm start             # http://localhost:4000 , অ্যাডমিন: /admin

## পরীক্ষা

    createdb ruposi_test
    cd server && DATABASE_URL=postgres://localhost/ruposi_test npm test
সতর্কতা: পরীক্ষা ওই ডাটাবেসের সব তথ্য মুছে ফেলে; নাম `_test` দিয়ে শেষ না হলে চলবে না।

## VPS-এ লাইভ করা (Ubuntu)
1. Node 22, PostgreSQL, Nginx, certbot ইনস্টল করুন। আলাদা লিনাক্স ইউজার ও ডাটাবেস ইউজার বানান।
2. কোড `/opt/ruposi`-তে রাখুন, `.env` পূরণ করুন (`chmod 600`), উপরের ধাপে বিল্ড করুন (`--demo` ছাড়া)।
3. systemd সার্ভিস: `WorkingDirectory=/opt/ruposi/server`, `ExecStart=/usr/bin/npm start`, `Restart=always`।
4. Nginx থেকে `127.0.0.1:4000`-এ proxy দিন (`client_max_body_size 70m;`, `X-Forwarded-For` ও `Host` হেডারসহ), তারপর `certbot --nginx`। ফায়ারওয়ালে 4000 পোর্ট বন্ধ রাখুন।
5. **ডোমেইন চালুর আগেই** অ্যাডমিনে ঢুকে প্রাথমিক পাসওয়ার্ড বদলান।
6. রোজ ব্যাকআপ (cron), এবং অন্য মেশিনে কপি:
   `pg_dump -Fc ruposi > ruposi-$(date +%F).dump` ও `/var/lib/ruposi/uploads`

## মার্চেন্ট সেটআপ
- SSLCommerz: স্যান্ডবক্স Store ID/Password `.env`-এ দিন, প্যানেলে IPN URL `https://ruposimart.com/api/payments/sslcz/ipn`। সফল, ব্যর্থ, বাতিল, ভুল অঙ্ক পরীক্ষার পর `SSLCZ_LIVE=true`।
- Steadfast: মার্চেন্ট প্যানেল থেকে API Key ও Secret Key। প্রথমে একটি আসল পার্সেল দিয়ে যাচাই করুন। বুকিংয়ে টাইমআউট হলে আবার চাপার আগে Steadfast প্যানেল দেখে নিন।

## API
ক্রেতা (`/api`): `GET config, products, products/:slug, me` · `POST cart/quote, orders, orders/track, payments/start, payments/sslcz/{success,fail,cancel,ipn}, auth/{register,login,logout}, me/{password,wishlist/:id,reviews,returns}, newsletter`

অ্যাডমিন (`/api/admin`, সেশন + `x-csrf-token`): `login, logout, password, me, dashboard, reports/sales.csv, categories, products, products/:id/{duplicate,images,variants}, images/:id, variants/:id/{adjust,history}, orders, orders/:id/{status,tracking,ship,sync}, customers, coupons, reviews, settings, users, roles/:name`

অনুরোধ ও উত্তর JSON; ভুল হলে `{ "error": "..." }`। টাকার সব অঙ্ক পূর্ণ টাকা। ডাটাবেস স্কিমা: `server/migrations/`।
