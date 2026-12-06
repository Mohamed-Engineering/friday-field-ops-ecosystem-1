# مركز الكون لإدارة العمليات الميدانية

**Universe Center for Field Operations Management**

تطبيق ويب عام لاستعراض مشاريع العمليات الميدانية واستقبال طلبات الزيارات، مع بوابة خلفية للتكامل مع بيئة العمليات الخاصة. يحافظ المشروع على بنية monorepo الحالية ليعمل مباشرة من GitHub أو GitHub Codespaces.

A public web application for presenting field-operations projects and receiving visit requests, backed by a NestJS gateway for integration with the private operations environment. The existing monorepo structure is preserved so the project can run directly from GitHub or GitHub Codespaces.

## بنية المشروع | Project structure

- `apps/web-dashboard` — واجهة Next.js العامة ونموذج طلب الزيارة.
- `services/backend-gateway` — بوابة NestJS للـAPI والتكامل والأحداث عبر WebSocket.
- `docs/database` — مخطط PostgreSQL/PostGIS.
- `docker-compose.yml` — خدمات PostgreSQL/PostGIS وRedis المحلية.

## المتطلبات | Requirements

- Node.js 20 أو أحدث.
- npm مع دعم workspaces.
- Docker Desktop أو Docker Engine اختياريًا لتشغيل قاعدة البيانات وRedis.

## التشغيل المحلي | Local startup

ثبّت الاعتماديات من جذر المستودع:

```bash
npm install
```

شغّل خدمات البنية التحتية اختياريًا:

```bash
docker compose up -d
```

في الطرفية الأولى، شغّل واجهة الويب على **المنفذ 300**:

```bash
sudo env PATH="$PATH" PORT=300 HOSTNAME=0.0.0.0 npm run dev:web
```

في البيئات التي تسمح للمستخدم العادي بالاستماع على المنفذ 300 يمكن حذف `sudo env PATH="$PATH"`.

افتح الواجهة عبر:

```text
http://localhost:300
```

في طرفية ثانية، شغّل بوابة الـGateway على المنفذ 3001:

```bash
PORT=3001 npm run dev:gateway
```

لإنشاء نسخة إنتاجية والتحقق من الكود:

```bash
npm run build:web
npm run build:gateway
```

To run the same setup in English:

```bash
npm install
docker compose up -d                         # optional infrastructure
sudo env PATH="$PATH" PORT=300 HOSTNAME=0.0.0.0 npm run dev:web # web dashboard on port 300
PORT=3001 npm run dev:gateway                 # gateway on port 3001
```

## الإعدادات | Configuration

تستخدم الواجهة المتغير `GATEWAY_API_URL` لإرسال طلبات الزيارة إلى البوابة، وقيمته الافتراضية:

```text
http://localhost:3001/api
```

تحتاج البوابة عادةً إلى المتغيرات التالية عند ربطها ببيئة العمليات الخاصة:

- `PUBLIC_TENANT_ID` — معرّف المستأجر العام.
- `PRIVATE_INSTANCE_WEBHOOK_URL` — عنوان استقبال أحداث التكامل في البيئة الخاصة.
- `PRIVATE_INSTANCE_WEBHOOK_TOKEN` — رمز Bearer اختياري إذا كان المستقبل يتطلب مصادقة.

تُرسل طلبات الزيارة كأحداث `B2BVisitRequested` من نطاق `PUBLIC_WORKFLOW` إلى نطاق `PRIVATE_FRIDAY`. استخدم HTTPS في النشر الفعلي، خصوصًا لأن الوصول إلى موقع المستخدم من المتصفح يتطلب سياقًا آمنًا.

The web app proxies visit submissions through `GATEWAY_API_URL` (default: `http://localhost:3001/api`). Configure `PUBLIC_TENANT_ID`, `PRIVATE_INSTANCE_WEBHOOK_URL`, and optionally `PRIVATE_INSTANCE_WEBHOOK_TOKEN` for private-instance delivery. The gateway emits `B2BVisitRequested` integration events and exposes the `/api` prefix.

## فحوص التشغيل | Validation

```bash
npm run build:web
npm run build:gateway
git diff --check
```

The repository intentionally keeps the web dashboard and gateway as separate workspaces. Docker Compose provides only the local PostgreSQL/PostGIS and Redis services; the web and gateway processes are started with the npm commands above.
