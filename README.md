# ScriptVani – Backend (Phase 1)

## चलाने के चरण
1. Node.js 18+ इंस्टॉल करें
2. `env-example.txt` को `.env` नाम से कॉपी करके JWT_SECRET, FAL_KEY, ADMIN_EMAIL भरें
3. `npm install && npm start`
4. ADMIN_EMAIL वाले ईमेल से register करने पर वह Admin बनेगा

## API
- POST /api/auth/register, /api/auth/login → {token}
- GET /api/me, /api/features
- POST /api/estimate {type, seconds} → credits
- POST /api/videos {type: text_to_video|image_to_video, prompt, imageUrl?, seconds, aspectRatio}
- GET /api/videos, GET /api/videos/:id (status poll करें, 'done' पर resultUrl)
- Admin: GET /api/admin/users, POST /api/admin/users/:id/credits {amount}, POST .../ban {banned}, PUT /api/admin/features/:key {enabled}, GET /api/admin/logs

Header: `Authorization: Bearer <token>`

## टेस्ट
curl -X POST localhost:4000/api/auth/register -H 'Content-Type: application/json' -d '{"email":"a@b.com","password":"12345678"}'

## नोट
- DB अभी SQLite है (आसान शुरुआत); प्रोडक्शन में PostgreSQL पर ले जाएँ
- fal.ai मॉडल ID और क्रेडिट कीमत server.js/.env में बदलें
- Payments (Razorpay/Stripe) अगले चरण में
- 
