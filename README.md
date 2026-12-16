# Showroom Companion – Prototypen

Klickbare Prototypen des Showroom Companion (H100). Statische Seiten ohne Build-Schritt.

| Ordner | Inhalt |
|---|---|
| `lieferkosten-auto/` | SCD-234: Lieferkosten automatisch aus Kundenadresse (Google Maps, Demo-Daten) und Warenkorb – 1-Mann, 2-Mann, Flash (Zonen/Grössenklassen), Postversand, EU/Ausland mit manueller Eingabe |
| `checkout-kundenabgleich/` | Checkout mit Kunden-Abgleich über Bogen33, Memorie.ch und Viadukt*3, inkl. 7 geführter Touren («Geführte Tour» → «Alle Touren starten» oder einzeln wählen) |
| `screensaver-varianten/` | 15 Screensaver-Varianten (Rotation, Möbel-Silhouetten, Logo-Satz, Ideen für mehr Sichtbarkeit im Shop) im Raster, Grossansicht mit Pfeilen, Slider und ← / → |

## Lokal ansehen

```
python3 -m http.server 8000
```

Dann http://localhost:8000 öffnen.

## Deploy

Cloudflare Pages: Framework «None», Build-Befehl leer, Ausgabeordner `/`. Jeder Push auf `main` wird automatisch veröffentlicht.

Neuer Prototyp: eigenen Ordner anlegen und auf der Startseite `index.html` verlinken.
