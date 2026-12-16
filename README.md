# Showroom Companion – Prototypen

Klickbare Prototypen des Showroom Companion (H100). Statische Seiten ohne Build-Schritt.

| Ordner | Inhalt |
|---|---|
| `checkout-kundenabgleich/` | Checkout mit Kunden-Abgleich über Bogen33, Memorie.ch und Viadukt*3, inkl. 7 geführter Touren («Geführte Tour» → «Alle Touren starten» oder einzeln wählen) |
| `checkout-kundenabgleich/userflow/` | User-Flow-Beschreibung für das Dev-Team (Jira SCD-244). Alles läuft im Kunden-Panel rechts, nur «Kontakt erfassen» öffnet ein Popup |
| `screensaver-varianten/` | 15 Screensaver-Varianten (Rotation, Möbel-Silhouetten, Logo-Satz, Ideen für mehr Sichtbarkeit im Shop) im Raster, Grossansicht mit Pfeilen, Slider und ← / → |

## Lokal ansehen

```
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen.

## Deploy

Cloudflare Pages: Framework «None», Build-Befehl leer, Ausgabeordner `/`. Jeder Push auf `main` wird automatisch veröffentlicht.

Neuer Prototyp: eigenen Ordner anlegen und auf der Startseite `index.html` verlinken.
