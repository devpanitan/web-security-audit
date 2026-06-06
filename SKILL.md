---
name: web-security-audit
description: "Use this skill whenever the user wants to audit, review, or harden the security of a web application — especially apps built on Next.js, Laravel, MongoDB, Drizzle/PostgreSQL, NextAuth, Socket.IO, or payment integrations like Omise/PromptPay. Triggers include: 'ตรวจความปลอดภัยเว็บ', 'security review', 'audit my code', 'หาช่องโหว่', 'pentest checklist', 'is this secure', 'OWASP', 'รั่วไหม', requests to check authentication/authorization/injection/payment flows, or reviewing API routes, env files, headers, or dependency vulnerabilities. Use to produce a structured findings report with severity ratings and concrete fixes. Do NOT use for offensive attacks against systems the user does not own, or for generating exploits/malware."
---

# Web Security Audit (Next.js + Laravel + MongoDB + Omise)

## Purpose
ตรวจสอบความปลอดภัยของเว็บแอปแบบเป็นระบบ โดยอ้างอิง OWASP Top 10 และ tailor เฉพาะ stack:
**Next.js 14 (App Router + API routes/Server Actions) · Laravel · MongoDB · Drizzle/PostgreSQL · NextAuth.js · Socket.IO · Omise/PromptPay · ESP32/MQTT (IoT)**

> ใช้สำหรับตรวจระบบที่ตัวเองเป็นเจ้าของหรือได้รับอนุญาตเท่านั้น (defensive only)

## How to run an audit
1. **Scope** — ถามว่าจะตรวจส่วนไหน (frontend / API / payment / auth / infra ทั้งหมด) และมี source code ให้อ่านไหม
2. **Recon** — ระบุ framework, version, dependency (`package.json`, `composer.json`), env vars, route map
3. **เช็คทีละหมวด** — ไล่ตาม 50 ข้อด้านล่าง อ่านจาก code จริง + ลอง behavior ถ้าทำได้
4. **จัดระดับ severity** — Critical / High / Medium / Low / Info (อิง CVSS แบบหยาบ: impact × likelihood)
5. **รายงานผล** — แต่ละ finding ระบุ: ข้อที่ # / severity / หลักฐาน (ไฟล์+บรรทัด) / ผลกระทบ / วิธีแก้
6. **จัดลำดับการแก้** — Critical/High ก่อนเสมอ โดยเฉพาะอะไรที่แตะ payment หรือ auth

## Severity guide
| ระดับ | ความหมาย | ตัวอย่าง |
|---|---|---|
| Critical | ยึดระบบ/ขโมยเงิน/leak ข้อมูลจำนวนมากได้ทันที | RCE, SQLi/NoSQLi ผ่าน auth, ปลอม webhook payment |
| High | ขโมย session/ข้าม auth/เข้าถึงข้อมูลคนอื่น | IDOR, stored XSS, JWT secret รั่ว |
| Medium | ต้องมีเงื่อนไขเพิ่ม หรือ impact จำกัด | CORS หลวม, missing rate limit, verbose error |
| Low / Info | hardening, best practice | missing security header, banner leak |

---

# ✅ Checklist (50 ข้อ)

## A. Authentication & Session (1–7)

**1. Password storage**
ตรวจว่า hash ด้วย bcrypt/argon2 ไม่ใช่ md5/sha1/plaintext.
- Laravel: ใช้ `Hash::make()` (bcrypt default) ✅ — ห้ามเจอ `md5($password)` ❌
- เช็ค migration/seeder ว่าไม่มี password ดิบ

**2. Brute-force / rate limit ที่หน้า login**
- Laravel: มี `throttle` middleware หรือ `RateLimiter` บน route login ไหม
- Next.js: API route `/api/auth/*` มี rate limit (upstash, middleware) ไหม
- ❌ login endpoint ที่ยิงได้ไม่จำกัด = High

**3. NextAuth config**
- `NEXTAUTH_SECRET` ตั้งค่าและไม่ commit ลง git
- `session.strategy` เหมาะสม (jwt vs database)
- callback `signIn`/`session` ไม่ leak ข้อมูลเกินจำเป็น
- ❌ ใช้ default secret หรือ secret สั้น/เดาได้ = High

**4. JWT handling**
- algorithm ไม่ใช่ `none`; ใช้ HS256/RS256 ที่ verify จริง
- ไม่ใส่ข้อมูล sensitive (password, full PII) ใน payload (JWT แค่ base64 ไม่ได้เข้ารหัส)
- มี expiry (`exp`) สมเหตุสมผล

**5. Session cookie flags**
- `HttpOnly`, `Secure`, `SameSite=Lax/Strict`
- Next.js: ตรวจ `cookies().set(...)` options
- Laravel: `config/session.php` → `secure`, `http_only`, `same_site`

**6. Logout & session invalidation**
- logout ลบ session ฝั่ง server จริง (ไม่ใช่ลบ cookie ฝั่ง client อย่างเดียว)
- เปลี่ยน password แล้ว invalidate session เก่า

**7. Multi-factor / account recovery**
- flow reset password ใช้ token แบบ single-use + หมดอายุ + ผูกกับ user
- ❌ reset token เดาได้ / ไม่หมดอายุ / reuse ได้ = High

## B. Authorization / Access Control (8–12)

**8. IDOR (Insecure Direct Object Reference)** ⚠️ พบบ่อยสุด
- ทุก endpoint ที่รับ `id` ต้องเช็คว่า resource นั้นเป็นของ user ที่ login
- Laravel: ใช้ Policy/Gate (`$this->authorize('view', $donation)`)
- ❌ `Donation::find($request->id)` โดยไม่เช็ค owner = High/Critical
- ทดสอบ: login เป็น user A แล้วลองเรียก id ของ user B

**9. Function-level authorization**
- route admin มี middleware `auth` + `role/permission` ครบ
- Next.js: เช็ค role ใน Server Action / API route ไม่ใช่แค่ซ่อนปุ่มใน UI

**10. Privilege escalation ผ่าน mass assignment**
- Laravel: ตั้ง `$fillable` (ไม่ใช่ `$guarded = []`) — กัน user ส่ง `is_admin=1` มาทาง form
- Next.js/Mongoose: ไม่ spread `req.body` ตรงเข้า `.create()` / `.updateOne()`

**11. Path traversal / force browsing**
- ไม่รับ filename จาก user มาต่อ path ตรงๆ (`../../etc/passwd`)
- route ที่ไม่ควร public ต้องมี auth (เช่น `/admin`, `/api/internal`)

**12. CSRF (สำคัญถ้าใช้ cookie-based auth)**
- Laravel: `@csrf` ใน form + VerifyCsrfToken middleware เปิด
- Next.js Server Actions: มี CSRF protection ในตัว แต่ custom API route ที่ใช้ cookie ต้องเพิ่มเอง

## C. Injection & Input Validation (13–20)

**13. SQL Injection**
- Laravel: ใช้ Eloquent/Query Builder (parameterized) ✅ — ระวัง `DB::raw()` / `whereRaw()` ที่ต่อ string ❌
- Drizzle: ใช้ placeholder ไม่ใช่ template string ดิบ

**14. NoSQL Injection (MongoDB)** ⚠️ ตรงกับ DevDonate
- ❌ `User.findOne({ username: req.body.username })` — ถ้า body ส่ง `{"$ne": null}` มาจะ bypass ได้
- แก้: cast เป็น string ก่อน หรือ validate ด้วย zod; ใช้ `$eq` ชัดเจน
- ปิด operator injection: sanitize key ที่ขึ้นต้นด้วย `$` / มี `.`

**15. XSS — Stored**
- ข้อมูลจาก DB ที่ render ออกหน้าเว็บถูก escape ไหม
- React escape ให้ default ✅ — ระวัง `dangerouslySetInnerHTML` ❌
- Blade: `{{ }}` escape, `{!! !!}` ไม่ escape ⚠️

**16. XSS — Reflected / DOM**
- ค่าจาก URL query/param ที่เอามาใส่ DOM โดยตรง
- ระวัง `innerHTML`, `document.write`, `eval`

**17. Command Injection**
- ไม่เอา user input ต่อเข้า `exec`, `shell_exec`, `child_process.exec`
- ใช้ array form / escapeshellarg ถ้าจำเป็น

**18. SSRF (Server-Side Request Forgery)**
- endpoint ที่ fetch URL ตาม user input (เช่น webhook tester, image proxy) ต้อง whitelist domain + block internal IP (169.254.x, 127.0.0.1, metadata endpoint)

**19. Input validation layer**
- มี schema validation ทุก input (zod/Laravel FormRequest) ไม่ใช่เชื่อ client
- validate ทั้ง type, length, format, range

**20. Open redirect**
- พารามิเตอร์ `redirect`/`callbackUrl`/`next` ต้อง whitelist หรือเช็คว่าเป็น relative path
- ❌ `res.redirect(req.query.url)` = Medium (ใช้ทำ phishing ได้)

## D. Security Headers & Config (21–26)

**21. Content-Security-Policy (CSP)**
- Next.js: ตั้งใน `next.config.js` headers หรือ middleware
- ลด XSS impact ได้มาก — อย่างน้อยกัน inline script ที่ไม่ตั้งใจ

**22. HSTS** — `Strict-Transport-Security` บังคับ HTTPS

**23. X-Frame-Options / frame-ancestors** — กัน clickjacking (สำคัญถ้ามีหน้า payment/donation)

**24. CORS misconfiguration**
- ❌ `Access-Control-Allow-Origin: *` คู่กับ `Allow-Credentials: true` = อันตราย
- whitelist origin จริง; Laravel ดู `config/cors.php`

**25. ข้อมูลรั่วจาก header/banner**
- ปิด `X-Powered-By`, server version
- Next.js: `poweredByHeader: false`

**26. Directory listing & exposed files**
- `.env`, `.git/`, `composer.lock`, backup `.sql` ต้องเข้าไม่ได้จาก public
- ทดสอบ: เปิด `https://site/.env` , `/.git/config`

## E. Data Protection & Crypto (27–31)

**27. TLS config** — บังคับ HTTPS ทุกหน้า, redirect http→https, ไม่มี mixed content

**28. Secrets management** ⚠️
- ไม่ commit `.env`, API key, Omise secret key ลง git
- ทดสอบ: `git log -p | grep -i "secret\|key\|password"` และเช็ค GitHub history
- ใช้ env var ฝั่ง server; **Next.js: key ลับห้ามขึ้นต้น `NEXT_PUBLIC_`** (มันไปอยู่ฝั่ง client!)

**29. Sensitive data ใน log**
- ไม่ log password, token, เลขบัตร, Omise token
- error tracking (Sentry) มี data scrubbing

**30. PII handling**
- เก็บข้อมูลส่วนบุคคลเท่าที่จำเป็น, เข้ารหัสตอน rest ถ้าจำเป็น (PDPA ของไทย)
- มี policy ลบข้อมูล

**31. Randomness** — token/id ที่ต้องเดาไม่ได้ใช้ CSPRNG (`crypto.randomBytes`, `Str::random`) ไม่ใช่ `Math.random()`

## F. API Security (32–36)

**32. Rate limiting ระดับ API** — กัน abuse/scraping/DoS โดยเฉพาะ endpoint แพง (search, export)

**33. Mass data exposure**
- API ไม่ส่ง field เกินจำเป็น (password hash, internal flag) — ใช้ Resource/DTO/select เฉพาะ field
- ❌ `return User::all()` ส่งทั้ง object

**34. Broken object property auth**
- field ที่ user ไม่ควรแก้ (balance, role, verified) ต้องกรองออกจาก update payload

**35. API authentication ทุก endpoint**
- ไม่มี endpoint ลับๆ ที่ลืมใส่ auth; เช็ค route list ทั้งหมด

**36. GraphQL/REST introspection & verbose**
- ถ้ามี GraphQL: ปิด introspection ใน prod, จำกัด query depth

## G. Payment Security — Omise/PromptPay (37–42) ⚠️ Critical zone

**37. Secret key อยู่ฝั่ง server เท่านั้น**
- เฉพาะ `pkey_` (public) อยู่ frontend ได้; `skey_` (secret) **ห้ามหลุดไป client เด็ดขาด**
- ทดสอบ: ดู bundle JS ฝั่ง client ว่ามี `skey_` ไหม

**38. Webhook signature verification** ⚠️ สำคัญสุด
- Omise webhook ต้อง verify ว่ามาจาก Omise จริง (ตรวจ source IP / signature) ไม่ใช่เชื่อ payload ตรงๆ
- ❌ ใครก็ยิง POST มาบอกว่า "จ่ายแล้ว" ได้ = Critical (ของฟรี/เงินหาย)

**39. ตรวจยอดเงินฝั่ง server**
- ราคา/จำนวนเงินคำนวณฝั่ง server เสมอ ไม่เชื่อค่าที่ส่งมาจาก client
- ❌ รับ `amount` จาก request body แล้ว charge ตามนั้น = Critical (แก้ราคาเองได้)

**40. Idempotency & race condition**
- กันจ่ายซ้ำ/charge ซ้ำด้วย idempotency key
- update สถานะ order แบบ atomic (กัน double-spend / coupon ใช้ซ้ำ)

**41. ผูก transaction กับ user/order จริง**
- charge สำเร็จต้อง map กลับไปที่ order ที่ถูกต้อง ไม่ให้ replay charge ของคนอื่น

**42. PromptPay QR**
- จำนวนเงินใน QR ตรงกับ order, มี timeout, verify การจ่ายผ่าน webhook ไม่ใช่ให้ user กดยืนยันเอง

## H. File Upload & Handling (43–45)

**43. File type validation** — เช็ค MIME + extension + magic bytes (ไม่เชื่อ extension อย่างเดียว); กันอัปโหลด `.php`/`.svg` ที่ฝัง script

**44. เก็บไฟล์นอก web root / ใช้ object storage** — random ชื่อไฟล์, ไม่ให้ execute, serve ผ่าน controlled route

**45. ขนาด/จำนวนจำกัด** — max size, rate limit, กัน zip bomb / image bomb

## I. Dependency & Supply Chain (46–48)

**46. Dependency audit**
- รัน `npm audit` / `pnpm audit` และ `composer audit` เป็นประจำ
- เช็ค package ที่ unmaintained / มี CVE

**47. Lockfile & integrity**
- commit `pnpm-lock.yaml` / `composer.lock`
- ระวัง typosquatting (ชื่อ package คล้ายของจริง)

**48. SRI สำหรับ CDN** — script จาก CDN ใส่ `integrity` hash; ระวัง CDN ที่ control ไม่ได้

## J. Error Handling, Logging & Business Logic (49–50)

**49. Error handling**
- prod ไม่โชว์ stack trace / SQL error / path เต็มให้ user (Laravel: `APP_DEBUG=false` ใน prod ⚠️)
- มี audit log สำหรับ action สำคัญ (login, payment, role change) แต่ไม่ log ข้อมูลลับ

**50. Business logic abuse**
- race condition (กดซ้ำเร็วๆ ได้ของซ้ำ), workflow bypass (ข้าม step), quota/coupon abuse
- IoT (FarmConnect): MQTT topic มี auth/ACL, ไม่ให้ใครก็ subscribe/publish ไปสั่ง ESP32 ได้; broker ไม่เปิด anonymous

---

## Output template (ใช้ตอนรายงานผล)
```
## Security Audit Report — [ชื่อโปรเจกต์]
วันที่: [date] | Scope: [...]

### สรุป
Critical: X | High: X | Medium: X | Low: X

### Findings
#### [SEVERITY] #ข้อ — ชื่อช่องโหว่
- ตำแหน่ง: path/to/file.ts:line
- หลักฐาน: [code snippet / behavior]
- ผลกระทบ: [...]
- วิธีแก้: [...]

### ลำดับการแก้ที่แนะนำ
1. ...
```

## หมายเหตุ
- ข้อที่ mark ⚠️ คือจุดเสี่ยงสูงเฉพาะ stack นี้ ให้ตรวจก่อน
- หมวด G (Payment) ถือเป็น Critical zone เสมอ — bug เดียวอาจเสียเงินจริง
- ตรวจจาก code เป็นหลัก ถ้ามี running instance ให้ verify behavior ประกอบ
