# FoodExpress — Admin Web

> **Texnologiya:** Vue 3 (Vite) · Port `5174`
> **Markaziy hujjatlar:** [foodexpress-docs](https://github.com/javlonbek16/foodexpress-docs) · **Umumiy kod:** [foodexpress-shared-ui](https://github.com/javlonbek16/foodexpress-shared-ui)

## 1. Maqsad
Admin panel: foydalanuvchi va rollarni boshqarish, restoran/menyu nazorati, barcha buyurtmalarni kuzatish.

## 2. Talablar
### Funksional
- [ ] Login (faqat `ADMIN` roli kira oladi).
- [ ] Foydalanuvchilar ro'yxati va rol o'zgartirish (`user.manage`, `role.manage` — Auth `:3001`).
- [ ] Restoran/menyu nazorati (`menu.manage` — Restaurant `:8001`).
- [ ] Barcha buyurtmalar va holatlar (`order.read.all` — Order `:8081`).
- [ ] Buyurtma holatini/kuryerni boshqarish (`order.update.status`).

### Texnik
- [ ] Servislarga to'g'ridan murojaat, JWT header. Token refresh (shared-ui).
- [ ] Route guard: `ADMIN` bo'lmasa kirish yo'q.
- [ ] `.env` da servis URL'lari.

## 3. Acceptance criteria
- ✅ ADMIN login qilib, foydalanuvchi rolini o'zgartira oladi.
- ✅ Barcha buyurtmalar ko'rinadi va holat boshqariladi.
- ✅ ADMIN bo'lmagan token bilan panelga kirib bo'lmaydi.

## 4. Chegaralar
- ❌ API Gateway yo'q. ✅ Faqat lokal.

## 5. O'rganish maqsadi
Rol asosida himoyalangan admin UI, RBAC'ni frontendда qo'llash, ko'p servisli ma'lumotlarni bitta panelда birlashtirish.
