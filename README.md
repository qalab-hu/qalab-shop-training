# QALab Shop - Magyar Dokumentáció

> 🇺🇸 **English version**: See [README_EN.md](./README_EN.md) for English documentation focused on Playwright testing scenarios.

## 📖 Tartalom

1. [Áttekintés](#áttekintés)
2. [Telepítés](#telepítés)
3. [Használat](#használat)
4. [Funkciók](#funkciók)
5. [API Dokumentáció](#api-dokumentáció)
6. [Fejlesztői Információk](#fejlesztői-információk)
7. [Hibaelhárítás](#hibaelhárítás)

---

## 🎯 Áttekintés

A **QALab Shop** egy modern e-kereskedelmi demó alkalmazás, amely Next.js 15 technológiával készült. Az alkalmazás célja, hogy átfogó tanulási környezetet biztosítson QA mérnökök számára a Playwright automatizált tesztelés elsajátításához.

### Technológiai Stack

| Technológia | Verzió | Leírás |
|-------------|--------|---------|
| **Next.js** | 15.5 | React-alapú full-stack framework |
| **React** | 19.3 | Frontend könyvtár |
| **TypeScript** | 5.9 | Típusos JavaScript |
| **Prisma** | 6.19 | Adatbázis ORM |
| **PostgreSQL** | 16 (Docker) | Adatbázis (`docker-compose.yml`) |
| **Tailwind CSS** | 4.3 | Utility-first CSS framework |
| **jsonwebtoken** | 9.0 | JWT autentikáció |
| **bcryptjs** | 3.0 | Jelszó titkosítás |
| **Zod** | 4.6 | Validáció |

---

## 💻 Telepítés
### Ajánlott — Docker Compose (with-docker branch)

Ez a repó `with-docker` branch-én tartalmaz egy komplett Docker Compose konfigurációt (PostgreSQL + app). Ha konténerizált környezetet szeretnél, ez a javasolt, elsődleges indítási mód — nincs szükség a lokális előkészítő lépésekre.

Gyors indítás:

```bash
# válts a docker branch-re
git checkout with-docker

# build és indítás (első indításnál eltarthat egy ideig)
docker compose up --build -d

# nézd a konténerek állapotát
docker compose ps
```

Leállítás (adatok megtartásával):

```bash
docker compose down
```

Leállítás és volume törlése (adatok eltávolítása):

```bash
docker compose down -v
```

Hozzáférés az alkalmazáshoz: http://localhost:3000

Adatbázis elérése (lokálisan vagy GUI klienssel):

- Host: `localhost`
- Port: `5432`
- Database: `qalab_shop`
- User: `qalab`
- Password: `qalab_secret`

> Megjegyzés: a Docker setup automatikusan futtatja a migrációkat és a seed-et egy `migrate` szolgáltatáson keresztül.

---

### Opcionális — Lokális fejlesztés (ha nem Dockerrel dolgozol)

#### Előfeltételek

- **Node.js** 20 vagy újabb (ajánlott: 22 vagy 24 LTS)
- **npm** csomagkezelő
- **Git** verziókezelő
- **Docker** (a PostgreSQL adatbázis konténerben fut)

#### Lépésről lépésre (lokálisan)

1. Repository klónozása

```bash
git clone https://github.com/qalab-hu/qalab-shop-training
cd qalab-shop-training
```

2. Függőségek telepítése

```bash
npm install
```

> Az újabb npm verziók (11+) figyelmeztetést írhatnak ki a csomagok telepítési scriptjeiről (`allow-scripts` / `install-scripts`). Ez nem hiba: a Prisma kliens a következő lépésben, a `npx prisma db push` alatt generálódik.

3. Adatbázis inicializálása

```bash
# Csak a PostgreSQL konténer indítása
docker compose up -d db

# Prisma séma alkalmazása (és a Prisma kliens generálása)
npx prisma db push

# Minta adatok betöltése (ugyanaz, mint az npm run db:seed)
npx prisma db seed
```

4. Fejlesztői szerver indítása

```bash
npm run dev
```

5. Böngészőben megnyitás

Nyisd meg a [http://localhost:3000](http://localhost:3000) címet.

### Production Build (lokális)

```bash
# Build létrehozása
npm run build

# Production szerver indítása
npm start
```
 
---

## 🐳 Docker Compose (PostgreSQL + App)

Ez a repó `with-docker` branch-én tartalmaz egy `docker-compose.yml`-t, ami PostgreSQL-t és a Next.js alkalmazást indítja.

Gyors indítás (a `migrate` service automatikusan lefuttatja a migrációkat és a seed-et):

```bash
# build és indítás (első indításnál eltarthat egy ideig)
docker compose up --build -d

# nézd a konténerek állapotát
docker compose ps
```

Leállítás (adatok megtartásával):

```bash
docker compose down
```

Leállítás és volume törlése (adatok eltávolítása):

```bash
docker compose down -v
```

Hozzáférés az alkalmazáshoz: http://localhost:3000

Adatbázis elérése (lokálisan vagy GUI klienssel):

- Host: `localhost`
- Port: `5432`
- Database: `qalab_shop`
- User: `qalab`
- Password: `qalab_secret`

Megjegyzés: ha a `main` branch-et használod, az alapértelmezett fejlesztői beállítás SQLite-ot használ. A Docker-setup a `with-docker` branch-en van — ha vissza akarod állítani az eredeti file-alapú DB-t, válts a `main` branch-re:

```bash
git checkout main
```

---
---

## 🎮 Használat

### Demó Felhasználók

| Felhasználó | Email | Jelszó | Szerepkör |
|-------------|-------|--------|-----------|
| **Admin** | admin@qalab.hu | admin123 | ADMIN |
| **User** | user@qalab.hu | user123 | USER |

### Demó termékek

A seed mindig ugyanazt a 8 terméket hozza létre, **fix azonosítókkal** és fix sorrendben, így a termék URL-ek és az API-ban látható ID-k minden reset után ugyanazok. A termékek listája (és a `GET /api/products` válasza) a legutóbb létrehozott terméktől indul:

| # | Termék | ID | Kategória |
|---|--------|----|-----------|
| 1 | Semicolon Recovery Kit | `cmkcw319w0009igiogrfyusyh` | Emergency Kit |
| 2 | Infinite Loop Detector | `cmkcw31940008igio6rp3y9qc` | Software |
| 3 | Lorem Ipsum Generator Deluxe | `cmkcw31920007igio8me4w1zk` | Software |
| 4 | Ctrl+Z Time Machine | `cmkcw31900006igio2hj8x6ub` | Hardware |
| 5 | Rubber Duck Debugger Enterprise | `cmkcw318y0005igio5tn7c3wf` | Hardware |
| 6 | Stack Overflow Subscription Premium | `cmkcw318w0004igio9qv2r8hd` | Subscription |
| 7 | Coffee-to-Code Converter v2.1 | `cmkcw318u0003igio3kl66ste` | Hardware |
| 8 | Bug Hunter Pro 3000 | `cmkcw318s0002igiox7k1m4pa` | Software |

### Főbb Funkciók

#### 🏠 Főoldal
- **Termékek böngészése**: Katalógus megtekintése
- **Keresés és szűrés**: Kategória, ár, értékelés szerint
- **Termék részletek**: Kép, leírás, ár megtekintése

#### 🔐 Autentikáció
- **Bejelentkezés**: Email/jelszó kombináció
- **Regisztráció**: Új felhasználó létrehozása
- **Profil kezelés**: Személyes adatok, API token generálás

#### 🛒 Rendelések
- **Rendelés leadás**: Termékek megrendelése
- **Rendelés történet**: Korábbi rendelések megtekintése
- **Státusz követés**: Rendelés állapotának nyomon követése

#### 📞 Kapcsolat
- **Kapcsolati űrlap**: Többlépcsős form validációval
- **Üzenet küldés**: Visszajelzés és kérdések

---

## 🚀 Funkciók

### Felhasználói Felület

#### Navigation
- **Reszponzív menü**: Mobil és desktop nézet
- **Breadcrumb**: Navigációs útvonal jelzés
- **Keresősáv**: Azonnali termék keresés

#### Termék Katalógus
- **Szűrők**:
  - Kategória (Software, Hardware, Subscription, Emergency Kit)
  - Árszint (csúszka)
  - Értékelés (1-5 csillag)
  - Készlet állapot
- **Rendezés**: Név, ár, értékelés szerint
- **Lapozás**: Teljesítmény optimalizált betöltés

#### Autentikáció Rendszer
- **JWT token alapú**: Biztonságos munkamenet kezelés
- **Szerepkör alapú hozzáférés**: Admin/User jogosultságok
- **Cookie kezelés**: Automatikus bejelentkezés megőrzés

#### Form Validáció
- **Frontend validáció**: Azonnali visszajelzés
- **Backend validáció**: Biztonságos adatellenőrzés
- **Zod schema**: Típusbiztos validáció

---

## 🔌 API Dokumentáció

### Autentikáció Módok

#### 1. JWT Token (Ajánlott)
```bash
# Bejelentkezés
curl -X POST "http://localhost:3000/api/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@qalab.hu", "password": "admin123"}'

# API hívás tokennel
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  "http://localhost:3000/api/orders"
```

#### 2. Legacy API Key
```bash
# API hívás X-API-Key headerrel
curl -H "X-API-Key: qalab-api-key-2024" \
  "http://localhost:3000/api/products"
```

**Érvényes API kulcsok:**
- `qalab-api-key-2024`
- `student-demo-key`
- `test-api-key-123`

### Endpoint Kategóriák

#### 🌐 Nyilvános Endpointok

##### GET /api/products
**Termékek listázása szűrési lehetőségekkel**

```bash
curl "http://localhost:3000/api/products?category=Software&minPrice=10&maxPrice=100&rating=4"
```

**Query paraméterek:**
- `category`: Kategória szűrés
- `search`: Termék név keresés
- `minPrice`: Minimum ár
- `maxPrice`: Maximum ár
- `rating`: Minimum értékelés
- `inStock`: Készleten van (true/false)

**Válasz:**
```json
{
  "success": true,
  "data": [
    {
      "id": "cmkcw319w0009igiogrfyusyh",
      "name": "Semicolon Recovery Kit",
      "description": "Sürgősségi készlet hiányzó pontosvesszőkhöz. ...",
      "price": 99.99,
      "category": "Emergency Kit",
      "stock": 0,
      "inStock": false,
      "image": "/uploads/free_ai_semicolon_recovery_kit.svg",
      "rating": 3.9,
      "reviewCount": 187,
      "createdAt": "...",
      "updatedAt": "..."
    }
  ]
}
```

##### GET /api/products/[id]
**Termék részletek lekérése**

```bash
curl "http://localhost:3000/api/products/cmkcw318u0003igio3kl66ste"
```

##### POST /api/auth/login
**Felhasználó bejelentkeztetés**

```bash
curl -X POST "http://localhost:3000/api/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@qalab.hu", "password": "admin123"}'
```

**Válasz:**
```json
{
  "success": true,
  "message": "Login successful",
  "user": {
    "id": "cm...",
    "email": "admin@qalab.hu",
    "name": "Admin User",
    "role": "ADMIN"
  }
}
```

##### POST /api/auth/register
**Új felhasználó regisztrálás**

#### 🔒 Védett Endpointok

##### GET /api/orders
**Rendelések listázása (szerepkör alapú)**

- **Admin**: Összes rendelés
- **User**: Csak saját rendelések

```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  "http://localhost:3000/api/orders"
```

##### GET /api/orders/[id]
**Rendelés részletek**

```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  "http://localhost:3000/api/orders/cm123..."
```

##### POST /api/orders
**Új rendelés leadása**

```bash
curl -X POST "http://localhost:3000/api/orders" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "items": [
      {"productId": "cm123...", "quantity": 2}
    ],
    "shippingAddress": "1234 Budapest, Példa utca 1."
  }'
```

##### GET /api/auth/profile
**Felhasználói profil adatok**

### Hibakezelés

**Standard hiba válasz:**
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required"
  },
  "timestamp": "2025-01-06T10:30:00.000Z"
}
```

**HTTP Státusz kódok:**
- `200`: Sikeres kérés
- `400`: Hibás kérés (validáció)
- `401`: Nincs autentikáció
- `403`: Nincs jogosultság
- `404`: Nem található
- `500`: Szerver hiba

---

## 👩‍💻 Fejlesztői Információk

### Projekt Struktúra

```
qalab-shop-training/
├── 📁 src/
│   ├── 📁 app/                     # Next.js App Router
│   │   ├── 📁 api/                 # API endpointok
│   │   │   ├── 📁 admin/           # Admin termékkezelés
│   │   │   ├── 📁 auth/            # Autentikáció (login, logout, register, profile, token)
│   │   │   ├── 📁 contact/         # Kapcsolati űrlap
│   │   │   ├── 📁 orders/          # Rendelések
│   │   │   ├── 📁 products/        # Termékek
│   │   │   ├── 📁 swagger/         # OpenAPI specifikáció
│   │   │   └── 📁 upload/          # Képfeltöltés
│   │   ├── 📁 admin/               # Admin dashboard
│   │   ├── 📁 cart/, checkout/     # Kosár és fizetés
│   │   ├── 📁 contact/             # Kapcsolat oldal
│   │   ├── 📁 login/, register/    # Bejelentkezés, regisztráció
│   │   ├── 📁 orders/              # Rendelések UI
│   │   ├── 📁 products/            # Termékek UI
│   │   ├── 📁 profile/             # Profil oldal
│   │   ├── 📁 docs/, api-docs/     # API dokumentáció oldalak
│   │   └── 📄 globals.css          # Globális stílusok
│   ├── 📁 components/              # React komponensek
│   │   ├── 📁 ui/                  # Alap UI komponensek
│   │   ├── 📄 Header.tsx           # Fejléc
│   │   └── 📄 Footer.tsx           # Lábléc
│   ├── 📁 contexts/                # React context-ek (kosár)
│   ├── 📁 lib/                     # Segéd könyvtárak
│   │   ├── 📄 auth.ts              # Autentikáció logika
│   │   ├── 📄 auth-utils.ts        # JWT segédek
│   │   ├── 📄 db.ts, prisma.ts     # Adatbázis kapcsolat
│   │   └── 📄 utils.ts             # Közös segédek
│   └── 📁 types/                   # TypeScript típusok
├── 📁 prisma/                      # Adatbázis séma és seed
│   ├── 📄 schema.prisma            # Adatbázis séma
│   ├── 📄 seed.js                  # Minta adatok
│   └── 📁 migrations/              # PostgreSQL migrációk
├── 📁 scripts/                     # Adatbázis reset és Docker entrypoint script
├── 📁 public/                      # Statikus fájlok
│   └── 📁 uploads/                 # Termék képek
├── 📄 package.json                 # NPM konfiguráció
├── 📄 prisma.config.ts             # Prisma konfiguráció (seed parancs)
├── 📄 tsconfig.json                # TypeScript konfiguráció
├── 📄 docker-compose.yml           # PostgreSQL + app + migrate szolgáltatás
├── 📄 Dockerfile                   # Az app image-e
├── 📄 .env.example                 # Minta környezeti változók
└── 📄 .env                         # Környezeti változók
```

### Környezeti Változók

A használt változókat a [.env.example](./.env.example) mutatja. Lokális futtatáshoz (`npm run dev`, adatbázis Dockerben) a lényeges értékek:

```env
# JWT titkosítási kulcs
JWT_SECRET="your-super-secret-jwt-key-replace-in-production"

# A Dockerben futó PostgreSQL elérése a gépről
DATABASE_URL="postgresql://qalab:qalab_secret@localhost:5432/qalab_shop"
```

A teljes Docker Compose indításnál az app konténer a `DATABASE_URL`-t a `POSTGRES_*` változókból kapja, ott ezt nem kell beállítani.

A `NODE_ENV`-et a Next.js állítja be (`npm run dev` → development, `npm run build` / `npm start` → production).

> **Megjegyzés:** production módban (`npm run build` + `npm start`, és a Docker Compose-szal indított app is ilyen) a login süti `Secure` jelzőt kap. Safari / WebKit böngészőben ezért `http://localhost`-on nem működik a bejelentkezés, Chromiumban és Firefoxban igen. Teszteléshez ajánlott a `npm run dev`.

### Adatbázis Séma

A teljes séma a [prisma/schema.prisma](./prisma/schema.prisma) fájlban található. Röviden:

| Tábla | Model | Fontosabb mezők |
|-------|-------|-----------------|
| `users` | `User` | `id`, `email` (egyedi), `password` (bcrypt hash), `name`, `role` (`USER` / `ADMIN`), `createdAt`, `updatedAt` |
| `products` | `Product` | `id`, `name`, `description`, `price`, `category`, `stock`, `inStock`, `image`, `rating`, `reviewCount`, `createdAt`, `updatedAt` |
| `orders` | `Order` | `id`, `userId`, `status` (`PENDING`, `PROCESSING`, `SHIPPED`, `DELIVERED`, `CANCELLED`), `totalAmount`, `customerInfo` (JSON), `shipping` (JSON), `createdAt`, `updatedAt` |
| `order_items` | `OrderItem` | `id`, `orderId`, `productId`, `quantity`, `price` |

### NPM Scriptek

```json
{
  "scripts": {
    "dev": "next dev --turbopack",           // Fejlesztői szerver
    "build": "next build",                   // Production build
    "start": "next start",                   // Production szerver
    "lint": "eslint src",                    // Kód ellenőrzés
    "db:seed": "node prisma/seed.js",        // Adatbázis feltöltés
    "db:reset": "node scripts/reset-database.js --clean",        // Teljes DB reset
    "db:reset-orders": "node scripts/reset-database.js --orders-only",   // Csak rendelések törlése
    "db:reset-user": "node scripts/reset-database.js --user-orders"      // Csak user rendelések törlése
  }
}
```

### Adatbázis Kezelés

**⚠️ FONTOS: A teljes reset az ÖSSZES egyéni adatot eltávolítja!**

```bash
# Cross-platform Node.js scriptek (Windows, macOS, Linux)

# Teljes adatbázis reset (CSAK eredeti állapot marad)
npm run db:reset
# Ez törli:
# • Összes manuálisan regisztrált felhasználót
# • Összes egyéni terméket
# • Összes rendelést
# • Minden egyéni adatot
# 
# Ez megmarad:
# • admin@qalab.hu (ADMIN jogosultság)
# • user@qalab.hu (USER jogosultság)
# • 8 eredeti demo termék

# Csak rendelések törlése (felhasználók és termékek megmaradnak)
npm run db:reset-orders

# Felhasználó-specifikus rendelés törlés
npm run db:reset-user

# Közvetlenül Node.js-sel (cross-platform)
node scripts/reset-database.js --help    # Összes opció megtekintése
node scripts/reset-database.js --clean   # Teljes reset (interaktív megerősítéssel)
```

### Cross-Platform Támogatás

A reset scriptek Node.js-ben készültek, így **Windows**, **macOS** és **Linux** alatt ugyanúgy működnek (Command Prompt, PowerShell vagy terminál):

```bash
npm run db:reset
npm run db:reset-orders
npm run db:reset-user
```

### Prisma Parancsok

```bash
# Adatbázis séma push
npx prisma db push

# Minta adatok betöltése
npx prisma db seed

# Adatbázis böngésző
npx prisma studio

# Prisma kliens újragenerálása
npx prisma generate
```

---

## 🔧 Hibaelhárítás

### Gyakori Problémák

#### ❌ Port már használatban van
```bash
# Port 3000 ellenőrzése
lsof -ti:3000

# Process leállítása
kill -9 $(lsof -ti:3000)

# Vagy másik porton indítás
npm run dev -- -p 3001
```

#### ❌ Adatbázis hiba
```bash
# Adatbázis újralétrehozása az eredeti adatokkal
npm run db:reset
```

Ha a reset script sem fut le, a PostgreSQL adatai a Docker volume-mal együtt törölhetők, majd újraépíthetők:
```bash
docker compose down -v
docker compose up -d db
npx prisma db push
npx prisma db seed
```

#### 🧹 Tiszta adatbázis létrehozása (teszt adatok nélkül)
```bash
# 1. Teljes reset: csak az eredeti 2 felhasználó és 8 termék marad
npm run db:reset

# 2. Csak rendelések törlése (felhasználók és termékek megőrzése)
npm run db:reset-orders

# 3. Csak az admin vagy csak a sima felhasználók rendeléseinek törlése (interaktív választás)
npm run db:reset-user
```

#### ❌ JWT token problémák
- Ellenőrizd a `.env` fájlban a `JWT_SECRET` változót
- Böngésző cookie-k törlése: DevTools → Application → Cookies

#### ❌ Dependency hibák
```bash
# Tiszta telepítés a package-lock.json alapján
rm -rf node_modules
npm ci
```

#### ❌ Build hibák
```bash
# TypeScript hibák ellenőrzése
npx tsc --noEmit

# Linting futtatása
npm run lint

# Cache törlése
rm -rf .next
npm run build
```

### Debug Módok

#### Fejlesztői Tools
```bash
# Verbose mód
DEBUG=* npm run dev

# Prisma debug
DEBUG=prisma:* npm run dev
```

#### Logolás
```typescript
// API hibakezelés
console.error('API Error:', error);

// Adatbázis lekérdezések
console.log('DB Query:', query);
```

### Performance Optimalizáció

#### Next.js Turbopack
A `npm run dev` már Turbopack-kel indul (`next dev --turbopack`), külön kapcsoló nem kell.

#### Adatbázis indexelés
```sql
-- Gyakran keresett mezők indexelése
@@index([category])
@@index([price])
@@index([rating])
```

---

## 🎓 Tanulási Célok

Ez az alkalmazás a következő készségek elsajátítását támogatja:

### QA/Testing
- **Playwright automatizált tesztek** írása
- **API tesztelés** REST endpointokkal
- **Form validáció** tesztelése
- **Autentikáció flow** tesztelése
- **Responsív design** tesztelése
- **Cross-browser tesztelés**

### Fejlesztés
- **Next.js App Router** használata
- **TypeScript** fejlesztés
- **Prisma ORM** adatbázis kezelés
- **JWT autentikáció** implementálás
- **RESTful API** tervezés
- **React komponensek** fejlesztése

---

## 🚀 Deployment

Az alkalmazás lokális futtatásra, tanulási célra készült. Szerveren a legegyszerűbb a Docker Compose használata (lásd fent): a `migrate` szolgáltatás lefuttatja a migrációkat és a seedet, az `app` pedig a production buildet indítja.

```bash
docker compose up --build -d
```

---

## 📚 További Források

- [Next.js Dokumentáció](https://nextjs.org/docs)
- [Prisma Dokumentáció](https://www.prisma.io/docs)
- [Playwright Dokumentáció](https://playwright.dev/)
- [Tailwind CSS Dokumentáció](https://tailwindcss.com/docs)

---

## 🤝 Közreműködés

Ez egy oktatási projekt. Szívesen fogadunk:
- Új tesztelési forgatókönyveket
- UI komponensek fejlesztését
- API endpoint bővítéseket
- Dokumentáció javításokat

---

## 📝 Licenc

Ez a projekt oktatási célokra készült. Szabadon felhasználható a Playwright tanulási folyamatban!

---

**Boldog Tesztelést!** 🎭🧪

*Készítve ❤️ -tel a QA közösség számára*
