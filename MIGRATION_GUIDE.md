# Backend Migration Guide - أبو برمان للمقاولات

## نسخة احتياطية من Backend كاملة

هذه النسخة تحتوي على كل ما تحتاجه لنقل Backend إلى منصة أخرى (Railway, Render, Heroku, etc.)

---

## 📋 محتويات الملفات

```
backend-backup/
├── server/                    # كل كود Backend
│   ├── _core/                # Core infrastructure
│   │   ├── index.ts          # Server entry point
│   │   ├── oauth.ts          # OAuth integration
│   │   ├── sdk.ts            # Manus SDK
│   │   ├── env.ts            # Environment variables
│   │   ├── context.ts        # tRPC context
│   │   ├── storage.ts        # File storage
│   │   ├── llm.ts            # LLM integration
│   │   ├── map.ts            # Maps integration
│   │   ├── notification.ts   # Notifications
│   │   ├── voiceTranscription.ts
│   │   ├── imageGeneration.ts
│   │   ├── dataApi.ts
│   │   ├── email.ts
│   │   └── ...
│   ├── routers.ts            # tRPC API endpoints
│   ├── db.ts                 # Database queries
│   └── *.test.ts             # Tests
├── drizzle/                  # Database schema
│   ├── schema.ts             # Tables definition
│   ├── relations.ts          # Table relations
│   └── migrations/           # Migration files
├── package.json              # Dependencies
├── pnpm-lock.yaml            # Lock file
├── drizzle.config.ts         # Database config
├── tsconfig.json             # TypeScript config
└── MIGRATION_GUIDE.md        # هذا الملف
```

---

## 🔧 متغيرات البيئة المطلوبة

### الإلزامية:
```env
# Database
DATABASE_URL=mysql://user:password@host:port/database

# Authentication
JWT_SECRET=your-secret-key-min-32-chars

# Node environment
NODE_ENV=production
PORT=3000
```

### اختيارية (حسب الميزات المستخدمة):
```env
# Email (إذا كنت تستخدم البريد)
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_EMAIL=your-email@gmail.com
SMTP_PASSWORD=your-app-password

# Manus OAuth (إذا أردت الاحتفاظ بـ Manus OAuth)
VITE_APP_ID=your-app-id
OAUTH_SERVER_URL=https://oauth.manus.im
OWNER_OPEN_ID=your-owner-id

# Manus Storage (إذا أردت الاحتفاظ بـ Manus Storage)
BUILT_IN_FORGE_API_URL=https://forge.manus.im
BUILT_IN_FORGE_API_KEY=your-api-key
```

---

## 🚀 خطوات النقل

### 1. على Railway/Render/Heroku:

```bash
# 1. انسخ هذا المجلد
git clone <your-repo>
cd backend-backup

# 2. اضبط متغيرات البيئة في لوحة التحكم

# 3. ثبت dependencies
pnpm install

# 4. طبّق database migrations
pnpm db:push

# 5. ابدأ الخادم
pnpm start
```

### 2. اختبر الاتصال:

```bash
# تحقق من الـ API
curl https://your-backend.com/api/trpc/ratings.getAll

# يجب أن ترى استجابة JSON
```

---

## 📊 API Endpoints

جميع الـ endpoints متاحة على `/api/trpc/`

### Public Endpoints:
- `ratings.getAll` - جميع التقييمات المعتمدة
- `ratings.create` - إضافة تقييم جديد
- `auth.me` - معلومات المستخدم الحالي

### Protected Endpoints (تحتاج تسجيل دخول):
- `subscriptions.login` - تسجيل الدخول
- `subscriptions.register` - التسجيل
- `subscriptions.logout` - تسجيل الخروج
- `user.getSettings` - إعدادات المستخدم
- `user.updateSettings` - تحديث الإعدادات

---

## 🔄 استبدال الاعتماديات على Manus

إذا أردت استقلالية كاملة:

### 1. بدل OAuth:
```typescript
// بدل Manus OAuth استخدم:
// - Google OAuth
// - GitHub OAuth
// - Custom JWT

// الملف: server/_core/oauth.ts
// احذف الاعتماد على OAUTH_SERVER_URL
```

### 2. بدل Storage:
```typescript
// بدل Manus Storage استخدم AWS S3:
// npm install @aws-sdk/client-s3

// الملف: server/storage.ts
// استخدم S3 مباشرة بدل BUILT_IN_FORGE_API
```

### 3. بدل LLM:
```typescript
// استخدم OpenAI مباشرة:
// npm install openai

// الملف: server/_core/llm.ts
```

---

## 📝 ملاحظات مهمة

1. **البيانات محفوظة:** جميع بيانات المستخدمين والتقييمات في TiDB
2. **لا فقدان:** عند النقل، ستحتفظ بكل البيانات
3. **الوقت:** النقل يستغرق 1-2 ساعة
4. **الاختبار:** اختبر كل endpoint بعد النقل

---

## 🆘 استكشاف الأخطاء

### خطأ: "Cannot find module"
```bash
pnpm install
```

### خطأ: "Database connection failed"
- تحقق من DATABASE_URL
- تأكد من أن قاعدة البيانات متاحة

### خطأ: "JWT_SECRET is missing"
- اضبط JWT_SECRET في environment variables

---

## 📞 الدعم

إذا واجهت مشاكل:
1. تحقق من متغيرات البيئة
2. اقرأ logs الخادم
3. تأكد من اتصال قاعدة البيانات

---

**تاريخ الإنشاء:** 2026-04-04
**الإصدار:** 1.0.0
**الحالة:** جاهز للنقل ✅
