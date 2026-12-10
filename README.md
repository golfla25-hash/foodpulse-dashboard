# FoodPulse · dashboard KPI del pilota

Pagina in sola lettura con i numeri del pilota FoodPulse (San Lazzaro di Savena, dal 25/11/2026).

- **Supabase:** la pagina chiama la funzione `dashboard_stats()` con la chiave publishable dell'app. La funzione restituisce solo numeri aggregati (nessun nome, email o dettaglio degli ordini). Si aggiorna ogni minuto.
- **Google Analytics:** la Edge Function `ga-sync` legge GA4 ogni ora con un service account in sola lettura e salva i totali in Supabase.

Per modificare la pagina basta cambiare `index.html`: GitHub Pages la ripubblica da solo.
