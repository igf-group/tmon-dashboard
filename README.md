# TMon-Dashboard (IGF)

Öffentliche, rein lesende Anzeigeseite für das technische Monitoring (DGNB PRO2.3).
Die Seite enthält **keine Daten und keine Schlüssel**. Sie lädt die Werte nur mit einem
geheimen Zugangstoken im Link-Anker (`#k=…`) aus einer Supabase Edge Function.

Link-Schema: `https://igf-group.github.io/tmon-dashboard/#k=<TOKEN>`
Links werden in Supabase (Tabelle `tmon_dashboard_links`) angelegt und gesperrt.
