NRW Janisian Abschleppdienst - Vorschau (Preview) - fuer Vercel

Dateien direkt in das Root des GitHub-Repos legen (index.html liegt oben). Vercel: Add New > Project > Repo importieren > Framework "Other", Build Command leer, Output Directory leer > Deploy.
vercel.json setzt noindex (Preview wird nicht von Google indexiert).

VOR DEM LIVEGANG (erst nach Freigabe):
1. In jeder Seite <meta name="robots" content="noindex"> entfernen.
2. In vercel.json den "headers"-Block (X-Robots-Tag noindex) entfernen.
3. Domain nrwjanisianabschleppdienst.com in Vercel verbinden (Settings > Domains).
4. Impressum: ladungsfaehige Anschrift und USt-ID vom Kunden (TODO-Kommentare im Quelltext).
5. Datenschutz: Hosting-Anbieter (Vercel Inc.) benennen; ggf. anwaltlich pruefen.
6. sitemap.xml in der Google Search Console einreichen.
7. Tracking (GTM-WFLNB693) erst nach Test als aktiv melden.
Kontaktformular: oeffnet WhatsApp (+49 159 067 073 22) mit vorbereiteter Nachricht.
