## Fáze vývoje (podle projekt)

### Fáze 1 – MVP (aktuální stav)
- [x] Medusa + Next.js běží
- [x] Supabase připojeno
- [ ] Stripe klíče
- [ ] Digitální produkty (Medusa recipe)
- [ ] Základní kategorie v Adminu

### Fáze 2 – Digitální produkty
- [ ] S3 nebo Cloudflare R2 pro soubory
- [ ] Secure download
- [ ] Limited downloads

### Fáze 3 – Multi-vendor (tvůrci)
- [ ] Creator registrace
- [ ] Creator dashboard
- [ ] Stránky /creator/[slug]
- [ ] Stripe Connect

### Fáze 4 – Rozšíření
- [ ] i18n (EN, DE, ES, FR, IT, PT)
- [ ] Listing fee, provize
- [ ] SEO (sitemap, structured data)




# Nastavení projektu Digital Products Marketplace
## Jak spustit projekt
### 1. Backend (Medusa)
```bash
cd digitalproducts-world
npm run dev
Běží na http://localhost:9000

2. Storefront (Next.js)
V novém terminálu:

cd digitalproducts-world-storefront
npm run dev
Běží na http://localhost:8000

URL adresy
Služba	URL
Storefront (obchod)	http://localhost:8000
Backend API	http://localhost:9000
Admin panel	http://localhost:9000
Přihlášení do Adminu
E-mail: (dostaneš zvlášť)
Heslo: (dostaneš zvlášť)
Struktura projektu
projektDigitalEshop/
├── digitalproducts-world/          # Medusa backend
│   ├── .env                        # Konfigurace (DATABASE_URL, atd.)
│   └── ...
├── digitalproducts-world-storefront/  # Next.js storefront
│   ├── .env.local                 # Konfigurace (publishable key, atd.)
│   └── ...
├── projekt                         # Specifikace projektu
└── NASTAVENI.md                    # Tento soubor
Důležité proměnné (.env)
Backend (digitalproducts-world/.env)
DATABASE_URL – Supabase connection string (Session pooler)
JWT_SECRET, COOKIE_SECRET – pro produkci změň na silná hesla
Storefront (digitalproducts-world-storefront/.env.local)
MEDUSA_BACKEND_URL – http://localhost:9000
NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY – z Admin → Settings → Developer
Známé problémy a tipy
Supabase připojení
Používej Session pooler, ne Direct connection
Connection string: Supabase Dashboard → Connect → Session pooler
Speciální znaky v hesle
Pokud heslo obsahuje *, &, @, zakóduj je v connection stringu:

* → %2A
& → %26
@ → %40
Hydration error v prohlížeči
Chyba „attributes didn't match“ často způsobují rozšíření prohlížeče. Zkus:

anonymní okno, nebo
vypnutí rozšíření (správce hesel, blokátory reklam)
Redis
Pro vývoj stačí fake Redis (není nutné instalovat).

Další kroky pro vývoj
Digitální produkty: https://docs.medusajs.com/recipes/digital-products
Stripe platby: Přidat NEXT_PUBLIC_STRIPE_KEY do storefront .env.local
Specifikace: Viz soubor projekt
Užitečné odkazy
Medusa Docs
Publishable API Keys
Digital Products Recipe
---
## Poznámka
Skutečné přihlašovací údaje (admin e-mail, heslo, Supabase connection string, publishable key) **nedávej do NASTAVENI.md**. Předaj je bratrovi bezpečně (např. osobně, přes šifrovaný kanál nebo password manager).


---
## Git a GitHub
### První push (ty)
```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/lilDvori/ProjektSasa.git
git push -u origin main
Klonování a nastavení (bratr)
git clone https://github.com/lilDvori/ProjektSasa.git
Získat od tebe: DATABASE_URL, admin přihlášení, publishable key
Vytvořit .env v backendu a .env.local ve storefrontu
npm install v obou složkách
npx medusa db:migrate v backendu
Spustit backend a storefront (viz výše)

---
## 5. Co bratrovi předat (mimo Git)
- Supabase connection string (Session pooler)
- Admin e-mail a heslo
- Publishable API key z Medusa Admin
---
## 6. Kontrola před pushem
- `.env` a `.env.local` jsou v `.gitignore` – nebudou v repozitáři
- `node_modules` jsou v `.gitignore` – nebudou v repozitáři
- Na GitHubu by měly být jen zdrojové soubory, konfigurace a dokumentace
---
## Shrnutí
| Otázka | Odpověď |
|--------|---------|
| Bude to bratrovi hned fungovat? | Ne – musí si nainstalovat závislosti a nastavit `.env` |
| Co má udělat? | Klonovat, `npm install`, vytvořit `.env`/`.env.local`, migrace, spustit |
| Je to v NASTAVENI.md? | Částečně – doplň sekci „Git a GitHub“ a postup pro bratra |
