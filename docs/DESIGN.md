# RDK Studio: pravila dizajna

Važi za dve stvari: za sam alat i za objave koje iz njega izlaze. Vrednosti tokena su u `src/app/globals.css`. Stanje: 25. 12. 2026.
Bez oznake je već odlučeno (izvor je u zagradi), **Predlog** čeka Igorovu potvrdu, **❓** je pitanje za Igora. Repo je javan.

## Alat

**Toplo, jednostavno, veliko.** Krem podloga, šljiva za radnju, zlatna samo kao naglasak (`src/app/globals.css`).

1. **Prvo iPhone, jednom rukom.** Alat živi na početnom ekranu telefona (`CLAUDE.md`, Style). Dugme je visoko najmanje 44 px.
2. **Jedan korak, jedna odluka.** Na telefonu je vođen tok, na računaru editor. Povratak nazad ne briše uneto
   (`.claude/skills/verify/SKILL.md`).
3. **Uvek se vidi kako će izgledati.** Pregled je deo svakog koraka (`.claude/commands/simple.md`).
4. **Reči su srpske i obične**, na „ti“. Bez stranih izraza iz dizajna i tehnike (`CLAUDE.md`, Ko je ko).

## Objave

5. **Fotografija kolača je glavna.** Dizajn je uokviruje, ne bori se s njom (`.claude/commands/brand.md`).
6. **Tekst preko slike je uvek čitljiv**, uz zatamnjenje slike i unutar bezbedne zone, da ga Instagram ne pokrije
   (`.claude/commands/template.md`).
7. **Toplo, domaće, ručno pravljeno.** Nikad hladno ni korporativno (`.claude/commands/brand.md`).
8. **Isti brend u svim formatima** (`.claude/commands/brand.md`). Najviše dva fonta po objavi. Druga rečenica je **Predlog**.

## Izgled brenda

**Merodavan je sajt** ruzinidomacikolaci (Igor, 25. 12. 2026): čokoladno crna, krem i roze, sa fontovima Instrument Serif i Manrope. Studio je još krem,
šljiva i zlatna. Prelaz je poseban posao: ne menjaj boje usput i ne uvodi nove.

## Zastarelo, ne prati

`design-ref/tokens.css` (crvena, siva, bez zaobljenja) je polazni predložak, a ne izgled Studija. Važi `src/app/globals.css`.
`README.md` kaže da su fontovi Fraunces i Inter; alat koristi Playfair Display i Archivo (`src/app/layout.tsx`), a ostali fontovi su izbor za
tekst na objavi.

## Pitanja za Igora

- ❓ Zlatno dugme ima tekst sa kontrastom 3,6:1, a za sitan tekst WCAG AA traži 4,5:1. Tamniji tekst ili svetlija zlatna?
