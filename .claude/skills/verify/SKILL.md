---
name: verify
description: Provera izmene u RDK Studiju (pravljenje Instagram sadržaja) pre nego što kažeš da je gotova. Koristi je posle svake izmene editora, izvoza, AI tekstova ili API ruta, pre otvaranja PR-a i kad Igor pita „jel radi“ ili „proveri“.
---

# Provera pre „gotovo je“

Repo nema testove, pa klik kroz ceo tok nije opcija nego obavezan deo. Ako korak ne možeš da izvršiš, napiši to u
izveštaju. Studio koristi Ružica na iPhone-u: ako nešto traži objašnjenje, nije gotovo.

## 1. Automatske provere (uvek)

```bash
git branch --show-current     # ne sme da bude main
npm ci                        # ako nema node_modules
npm run lint
npm run build                 # proverava i tipove
npx tsc --noEmit              # posle build-a
```

Ako nešto pada, proveri da li pada i na svežem `main`-u. Staru grešku prijavi, ne pripisuj je sebi i ne prećuti je.

## 2. Pokreni u demo režimu

Bez Supabase i AI ključeva Studio radi sa primerima i ništa se ne čuva, pa je to bezbedno mesto za klikanje:

```bash
ls -a | grep "^\.env"          # ako .env.local postoji, radiš sa pravom bazom i pravim AI ključem
npm run dev                    # http://localhost:3000/studio
```

Sa pravim `.env.local` i na preview-u ne briši i ne menjaj postojeće projekte.

## 3. Klik kroz tok

Na oko 390 px (vođeni tok) i na desktopu (editor):

1. **Studio → Nova objava**: izaberi svaki format koji tvoja izmena dodiruje (Objava, Story, Reels, Carousel).
2. **Slike i video → Tekst → Izgled** (za više strana i **Animacija**) **→ Sačuvaj**: svaki korak radi i vraća se nazad bez
   gubitka unetog.
3. **„Sačuvaj u Photos“**: otvori izvezeni fajl. Tekst je oštar, font je pravi, ništa nije isečeno, a mere su prave za
   format. Pregled na ekranu nije dokaz da je izvoz dobar.
4. **„Sačuvaj kao nacrt“**: u demo režimu važi samo do osvežavanja strane.
5. **AI predlog teksta**: bez ključa vraća primer (`demo: true`); greška mora da ima jasnu poruku na srpskom.
6. **Dnevnik** beleži šta se desilo; u konzoli nema novih grešaka.

Izvoz na iOS Safariju ne možeš da vidiš iz pregledača na računaru. Ako si dirao `src/lib/exporter.ts`, napiši da Igor mora
da ga proba na iPhone-u pre spajanja.

## 4. API rute

- `/api/proxy` sme da dovuče samo sa Supabase hosta: drugi host vraća `403`.
- `/api/instagram/status` nikad ne vraća token.
- `/api/instagram/publish`, `connect` i `disconnect` ne pozivaj tokom provere.
- Nova migracija je nov numerisan fajl u `supabase/migrations/`; pokreće je Igor.

## 5. Preview deploy

Posle otvaranja PR-a sačekaj da Vercel provera (projekat `studio`) bude zelena. Preview je iza Vercel prijave; ako ne možeš
da ga otvoriš, reci da ga Igor pogleda.

## 6. Izveštaj

Na srpskom, kratko: šta je provereno i sa kojim ishodom, šta nije i zašto, i šta Igor ili Ružica treba da probaju na
telefonu. Pravila o tajnama i objavljivanju: `docs/SECURITY.md`.
