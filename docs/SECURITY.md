# Bezbednost: RDK Studio

Zajednički model pretnji i pravila za agente za sve RDK projekte su u repou `trust-app`:
<https://github.com/ruzicanakaradic-dev/trust-app/blob/main/docs/SECURITY.md>. Ovde je samo ono što je kod Studija drugačije.

> **Ovaj repo je javan.** Slabosti i vrednosti tajni ne idu u kod, PR, issue ni commit. Nalaz se javlja Igoru u razgovoru.

## Šta Studio čuva

- Projekte objava, slike i video brenda (Supabase, kad je podešen; inače ništa trajno).
- Instagram token brenda, samo ako je nalog povezan: tabela `ig_connection`, kojoj pristupa isključivo server.
- **Nema podataka kupaca, i tako mora da ostane.** Studio nema ekran za prijavu, a otpremljene slike i video imaju javne
  adrese. Ovde ne idu imena, adrese, porudžbine, prepiska ni slike kupaca bez njihovog pristanka.

## Zaštite koje moraju da ostanu

| Zaštita | Gde |
|---|---|
| Token nikad ne ide u pregledač; status vraća samo ime naloga i rok | `src/lib/instagram.ts`, `/api/instagram/status` |
| `ig_connection` ima uključen RLS bez ijednog pravila | `supabase/migrations/0002_instagram.sql` |
| Ključ koji zaobilazi RLS koristi samo server | `src/lib/supabase/admin.ts` |
| Proxy dovlači samo sa Supabase hosta | `/api/proxy` |
| Provera `state` vrednosti pri povezivanju naloga | `/api/instagram/callback` |

## Pravila za agente

- **Objavljivanje na Instagramu ostaje isključeno** dok Igor izričito ne kaže drugačije. Ne povezuj nalog i ne dodaj token.
- Uključivanje objavljivanja je posebna Igorova odluka i prvo traži prijavu korisnika u aplikaciju.
- `SUPABASE_SERVICE_ROLE_KEY`, `META_APP_SECRET`, `IG_ACCESS_TOKEN`, `GEMINI_API_KEY` i `ANTHROPIC_API_KEY` nikad ne dobijaju
  prefiks `NEXT_PUBLIC_`. Unosi ih samo Igor, u Vercel podešavanjima.
- Spajanje u `main` je produkcijski deploy, pa čeka Igora.

## Otvorena pitanja

- ❓ Da li se Supabase projekat iz `CLAUDE.md` još koristi, ili Studio može da ostane bez baze?
- ❓ Da li je „Objavi na Instagram“ i dalje u planu? Ako nije, kod i tabelu za token treba ukloniti.
