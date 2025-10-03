1. افتح حسابك في Stripe وخد المفاتيح:
   - Publishable Key (pk_test أو pk_live)
   - Secret Key (sk_test أو sk_live)

2. في index.html غير المفتاح العام:
   const stripe = Stripe("pk_test_xxxx");

3. في Netlify Dashboard:
   - افتح Project → Site Settings → Environment variables
   - أضف STRIPE_SECRET_KEY بقيمة sk_test_xxxx

4. ارفع المشروع بالكامل (الملف zip) إلى GitHub أو Netlify مباشرة.

5. بعد النشر، افتح الموقع وجرب الدفع باستخدام بيانات Stripe Test Card:
   4242 4242 4242 4242 (أي تاريخ صلاحية، أي CVC).
