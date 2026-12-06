# Persönliche Bewerbungswebsite

Statische Website (HTML, CSS, JavaScript) ohne Build-Schritt, gedacht für GitHub Pages.

## Struktur

```
index.html            Startseite mit allen Sektionen
impressum.html        Impressum & Datenschutz
assets/css/style.css  Styles (Farben über CSS-Variablen in :root)
assets/js/main.js     Mobile Navigation, aktiver Menüpunkt
assets/img/           Bilder (z. B. Profilfoto)
documents/            PDFs: Lebenslauf, Zeugnisse, Zertifikate
projects/             Projekte, die direkt über die Seite laufen
```

## Lokal ansehen

`index.html` im Browser öffnen oder einen kleinen Server starten:

```
python -m http.server 8000
```

Dann <http://localhost:8000> aufrufen.

## Veröffentlichen (GitHub Pages)

Repository-Einstellungen → Pages → Source: Branch `main`, Ordner `/ (root)`.
