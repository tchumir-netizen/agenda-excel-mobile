# Agenda Excel — PRD

## Problem statement
Créer une application mobile : sur une base de données Excel, en fonction de la durée, quand je clique sur un événement, l'ajouter à mon agenda.

## User choices
- Excel: import .xlsx/.csv depuis le téléphone + fichier par défaut intégré
- Colonnes: Titre, Date, Heure début, Durée (min), Lieu, Description
- Ajout au calendrier natif (Google/Apple) via expo-calendar
- Extras: recherche + filtres de date, rappel avant l'événement, rappel 5 min avant la fin

## Architecture
- Backend FastAPI + MongoDB (`events`): GET /api/events, GET /api/events/{id}, POST /api/events/import (multipart `file`), POST /api/events/load-default. Parsing openpyxl/csv (dates dd/mm/yyyy ou ISO, heures 14:00/14h30, durées 90 / 1h30). Fichier par défaut `backend/data/evenements_par_defaut.xlsx` (chargé au démarrage si la base est vide).
- Frontend Expo Router: `app/index.tsx` (liste, recherche, chips), `app/event/[id].tsx` (détail, heure de fin calculée, rappels, ajout calendrier), `src/components/import-sheet.tsx`, `src/calendar.ts`.
- Rappels: alarme calendrier avant le début; fin −5 min = alarme calendrier (iOS) / notification locale (Android).

## Implemented (Dec 2026)
- MVP complet, testé backend 11/11 + flux web.

## Backlog
- P1: Ajouter tous les événements filtrés en un clic
- P1: Choix du calendrier cible
- P2: Fusion d'import (au lieu de remplacement), export .ics à partager

## Iteration 2 (Dec 2026)
- 3 tabs: Modèles (#Estimate lists, CC→#Project, estimates, suggestions du jour, créneau libre, no duplicates), Agenda (phone Google calendars via expo-calendar/legacy, target calendar picker, dedup), Excel (previous list + import par lien Google Sheets/Dropbox/direct).
- Fix: expo-calendar root API throws in SDK 58 → switched to expo-calendar/legacy (cause of "enregistrement non effectif").
- Weekly limits: templates.weekly_limit (from #limitN tag / "Limite hebdo" column / weekday count), PATCH /api/templates/{id}; events "Limite hebdo" column; enforced when adding to calendar.
- Emergent Google sign-in + guest mode ("Continuer sans compte").
- Backlog: per-user data, recurring events from tags, bulk add of today's suggestions.

## Iteration 3 (Dec 2026)
- Agenda tab: tap an existing calendar event → "Répliquer" sheet (starts now by default, ± 15 min, same duration/location/notes, end reminder) → created in the target calendar (duplicate check kept, no weekly limit).

## Iteration 4 (Dec 2026)
- Template editing before adding (title, min/max duration with explicit choice, hashtags, lists), saved via PATCH with `overrides` kept across re-imports.
- Manual template creation (POST /api/templates), duplicates rejected (409); a template can belong to several lists (`lists`).
- Attach a template (or a whole list) to a specific calendar (calendar_id/calendar_name; POST /api/templates/attach-category).
- Refresh button on Modèles; filters sheet: agenda, hashtags, duration min/max.
- Export whole DB to .xlsx (GET /api/export.xlsx, sheets Evenements + Modeles) → share sheet → Google Drive; re-import by file or link (templates import-url added).
- End alerts: 5 min before end and exact end time, mode Sonnerie / Vibration / Les deux (local notifications, Android channels).

## Iteration 5 (Dec 2026)
- Excel base without dates (Date column optional & indicative: its day-of-month maps to the current month); default file regenerated without dates.
- "Pas encore dans l'agenda ce mois" filter on Excel tab (default) and "Hors agenda ce mois" chip on Modèles: hides items whose title is already in any phone calendar this month (refresh every 30 s).
- Default address (setting, used when an event has none, included in export); template `location` field; Drive-linked file: one-tap "Mettre à jour depuis le fichier Drive lié".
- Agenda tab: hashtags shown on events, "Classer" copies calendar hashtags onto matching templates; auto-refresh 30 s + on focus.
- Offline: events/templates cached; template create/edit queued offline and replayed (flushQueue on list).
- Fixes from iteration 3 report: title-based duplicate check (rename-safe), manual templates keep source on re-import, editing lists no longer moves category, attach-category uses matched_count + secondary lists, toasts visible above modals, tags input size, save button hides after save, filtered count in header, export button tap area.

## Iteration 6 (Dec 2026)
- Rename keeps stable `orig_name` key (re-import/export safe), PATCH sends only changed fields.
- Template sheet: "Créneau probable" = first free gap today after existing calendar events (min/max fit shown), start auto-set to it.
- Modèles: "Possibles aujourd'hui" chip, day-of-week filter, simplified cards.
- Agenda: calendars listed as one-tap chips (no dropdown), quick search, "Passés (30 j)" / "À venir" to duplicate past events.
- Offline: react-query networkMode "always" so cached fallbacks run offline.

## Iteration 7 (Dec 2026)
- Bulk edit on Modèles (select button or long-press): add hashtags first, remove hashtags, assign/clear calendar for many templates (POST /api/templates/bulk).
- Agenda tab: calendars shown grouped by account, all visible (wrapped), no horizontal scrolling.
- Replicating a calendar event also saves it as a template (list "Agenda", duration rounded to 5 min, hashtags from title/notes).
- Re-import precedence fixed: exact names win over orig_name; overridden titles update name on re-import.

## Iteration 8 (Dec 2026)
- Agenda tab: dropdown to select the calendar (accounts chips kept), "À dupliquer" (default, 90 past days) shows one entry per title = most recent version; upcoming deduped too.

## Iteration 9 (Dec 2026)
- Agenda fix: null titles normalised, stale target id fallback (visible+synced first), errors shown, AppState refresh, Android window widened, hidden calendars marked, search before dedupe.
- Templates: delete (soft, kept deleted across re-imports) from sheet (inline confirm) and bulk bar; DELETE /api/templates/{id}, POST /api/templates/bulk-delete; offline queued.
- native tabs import moved to expo-router/native-tabs.
- Iteration 10: Agenda picker/search moved into the list header so the whole tab scrolls; replicate/add targets a writable calendar; duration steppers ±15 min + manual minutes input; export/PATCH/bulk ignore deleted templates.
- Iteration 11: Agenda flow = Google account buttons -> calendars of that account -> events (dropdown removed, refresh button, previous data kept while switching); duration inputs fixed width, editable text with clamp on blur, max never below min; PATCH deleted check first.
- Iteration 12: clear (x) buttons on search bars; agenda hides events already saved as templates; replica sheet offers "event (+template)" or "template only"; no calendar hidden/labelled in agenda menu.
- Iteration 13: StartPicker (date + time; native pickers, web day ±/typed time) in template/replica sheet; fetch timeouts (6s) for offline launch incl. auth/me 5s; agenda upcoming 60 days, toggle to show events already in templates, hint for unsynced calendars.
- Iteration 14: duplicate template button (template-duplicate-button, "… (copie)"); user-picked start no longer overwritten by probable slot; timeouts on remaining template requests.
