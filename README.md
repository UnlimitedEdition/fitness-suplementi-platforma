# Fitness Suplementi Platforma

Prototip onlajn prodavnice suplemenata i trenerskih programa. Frontend je u React-u i TypeScript-u, a prijava, baza i serverske funkcije su na Supabase-u.

## Stanje projekta

| Deo | Stanje |
|---|---|
| Početna, katalog proizvoda, korpa | urađeno |
| Prijava i registracija | urađeno |
| Zaštita ruta po ulozi (klijent, trener, teretana, prodavnica) | urađeno |
| Treninzi, napredak, narudžbine, profil | stranice su rezervisane, sadržaj nije urađen |
| Paneli trenera, teretane i prodavnice | stranice su rezervisane, sadržaj nije urađen |

**Projekat se iz ovog repozitorijuma trenutno ne može izgraditi.** Nedostaje direktorijum `src/lib` (`supabase.ts` i `utils.ts`), jer ga je `.gitignore` izostavio. SQL šema baze takođe nije u repozitorijumu.

## Tehnologije

- React 18, TypeScript, Vite 6
- Tailwind CSS 3, Radix UI
- React Router, TanStack Query, Zustand
- Supabase: prijava, PostgreSQL, Edge Functions
- Stripe za plaćanje karticom

## Struktura

```text
src/
  components/   komponente i osnovni UI elementi
  contexts/     prijava i uloge korisnika
  hooks/        korpa i pomoćni hukovi
  pages/        stranice
supabase/
  functions/    serverske funkcije
  cron_jobs/    zakazani poslovi
docs/           istraživanje tržišta
```

## Serverske funkcije

| Funkcija | Namena |
|---|---|
| `user-init` | otvara profil, ulogu i početne poene novog korisnika |
| `create-payment-intent` | upisuje porudžbinu i pokreće plaćanje |
| `calculate-priorities` | računa prioritet korisnika na osnovu kupovina i treninga |
| `evaluate-trainer` | računa ocenu trenera iz napretka klijenata, recenzija i treninga |
| `upload-image` | otprema slike |

## Istraživanje

- [Prodavnice suplemenata](docs/ecommerce_suplementi_analiza.md)
- [Platforme za trenere](docs/fitness_coaching_analiza.md)
- [Ocenjivanje i praćenje napretka](docs/rating_tracking_analiza.md)
- [Paneli za više uloga](docs/multi_role_dashboards_analiza.md)
- [ProCoach](docs/procoach_analiza.md)

## Autor

Milan Tošić, [@UnlimitedEdition](https://github.com/UnlimitedEdition)
