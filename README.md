# Vellor — جزم ومحافظ وأحزمة جلد طبيعي

موقع عرض وبيع، عربي RTL، HTML/CSS/JS بدون build وبدون سيرفر.
الصفحات: `index.html` (الرئيسية)، `shop.html` (كل المنتجات)، `admin/` (لوحة تحكم قابلة للتثبيت كتطبيق).

## التشغيل

```bash
python3 -m http.server 8080
# ثم http://localhost:8080
```

مفيش `npm install` ومفيش build.

## النشر

- موقع ثابت: GitHub Pages أو Cloudflare Pages أو أي استضافة ملفات.
- GitHub Pages: Settings → Pages → Deploy from a branch → main / root.

## الإعدادات (config.js)

| المفتاح | إيه هو |
|---|---|
| `whatsapp` | رقم واتساب صاحب المتجر (كود الدولة بدون +) |
| `instapay` | عنوان إنستاباي |
| `shipping` | مصاريف الشحن |
| `freeShippingOver` | حد الشحن المجاني |
| `demo` | `true` بيعرض شريط "تجريبي"؛ خليه `false` لما تحط أسعار حقيقية |

- المنتجات والأسعار في `products.js` — كلها placeholders.
- الصور في `img/` (منها نسخ `-s` المصغرة)، والفيديو في `media/film.mp4`.

## قاعدة البيانات (اختياري)

`supabase/schema.sql` لتشغيل المتجر بطلبات حقيقية، والخطوات في `ADMIN-SETUP.md`.
بدون Supabase بيعمل بالداتا المحلية في المتصفح.
