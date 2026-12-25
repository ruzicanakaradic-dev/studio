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

## 5. Pregled koda, pre svakog PR-a

Obavezan je i za malu izmenu. Preskače se jedino kad izmena sadrži samo `*.md` ili slike.

1. Prvo prođi korak 1 i komituj na svojoj grani. Pregled ispod ne vidi nekomitovane izmene.
2. Pokreni komandu, uvek sa upisanim nivoom (bez njega uzima poslednji koji je korišćen):

   ```text
   /code-review low origin/main...HEAD       # mala izmena: izgled ili jedan ekran
   /code-review medium origin/main...HEAD    # sve sa spiska ispod i svaka izmena preko oko 200 redova koda
   ```

   `medium` je obavezan kad menjaš: `src/app/api/**` i Instagram tokene; `src/lib/store.ts` i `src/lib/exporter.ts`;
   `supabase/migrations/`; i kad nadograđuješ paket. Kad se dvoumiš, uzmi `medium`.

   Viši nivo samo kad Igor traži, a `ultra` nikad bez njegovog „da“: radi u oblaku i posle nekoliko besplatnih
   pokretanja se naplaćuje.
3. Nalaz je tvrdnja, pa svaki proveri u kodu pre nego što nešto menjaš. Zato ne koristi `--fix` ni `--comment`.
   - **Tačan, iz ove izmene:** popravi i ponovi korak 1. Ako popravka menja logiku, pregledaj još jednom, najviše dva kruga.
   - **Tačan, ali stariji od ove izmene:** ne popravljaj usput, navedi ga za Igora.
   - **Netačan:** napiši zašto, u jednoj rečenici.
   - Ako ozbiljan nalaz ostane nerešen, PR otvori kao draft i reci to Igoru odmah.
   - **Repo je javan:** bezbednosni nalaz ne ide u PR, commit ni issue. U PR piše samo broj, a opis dobija Igor u razgovoru.
4. U PR upiši jedan red: `Pregled koda: medium, 8 nalaza: 3 popravljena, 1 netačan (zašto), 4 za Igora (koja).`
5. Nema `/code-review` u sesiji? Probaj `/review`, to je ista komanda. Ako nema ni nje, pročitaj ceo
   `git diff origin/main...HEAD` kao tuđ kod, najbolje u posebnom agentu koji ga nije pisao. Traži pogrešan uslov, progutanu
   grešku, prava pristupa, gubitak podataka i obrisano što se još koristi. U PR upiši `Pregled koda: ručni, bez /code-review`.
   Ništa ne instaliraj zbog ovoga.

## 6. Preview deploy

Posle otvaranja PR-a sačekaj da Vercel provera (projekat `studio`) bude zelena. Preview je iza Vercel prijave; ako ne možeš
da ga otvoriš, reci da ga Igor pogleda.

## 7. Izveštaj

Na srpskom, kratko: šta je provereno i sa kojim ishodom, šta nije i zašto, red o pregledu koda iz koraka 5, i šta Igor ili Ružica treba da probaju na
telefonu. Pravila o tajnama i objavljivanju: `docs/SECURITY.md`.
