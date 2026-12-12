# GolfRangeDrills – Datenschutz- & Support-Seite für GitHub Pages

Übergangsseite für TestFlight / App Store Connect, bis nach dem Test die richtige Marketing-Landingpage kommt.
Nur HTML, CSS und ein kleines JavaScript – **keine Cookies, kein Tracking, keine externen Schriften oder Skripte**. Deutsch und Englisch (Umschalter oben rechts; direkt aufrufbar mit `#en` oder `?lang=en`).

```
github-pages-privacy/
├── index.html      Datenschutz + Support & Feedback + Impressum   → Support-URL
├── privacy.html    eigenständige Datenschutzerklärung            → Datenschutz-URL
├── icon-180.png    App-Icon v9 (Kopfbereich, Apple-Touch-Icon)
├── favicon.png     App-Icon v9, 32×32 (Browser-Tab)
└── README.md       diese Anleitung (muss nicht mit hochgeladen werden)
```

**Nichts ist veröffentlicht.** Die Dateien liegen nur lokal; es wurde kein Repository angelegt und nichts gepusht.

## In 4 Schritten live schalten (ca. 2 Minuten)

1. **Repository anlegen:** Auf <https://github.com/new> mit Deinem Konto `slassak` ein **öffentliches** Repository `golfrangedrills` anlegen (kostenlose GitHub Pages brauchen ein öffentliches Repo). Optional „Add a README file“ anhaken.
2. **Dateien hochladen:** Im Repository **Add file → Upload files** wählen und `index.html`, `privacy.html`, `icon-180.png` und `favicon.png` aus diesem Ordner hineinziehen → **Commit changes**.
3. **Pages einschalten:** **Settings → Pages → Build and deployment**: *Source* = **Deploy from a branch**, *Branch* = `main`, Ordner **/ (root)** → **Save**.
4. **Prüfen:** Nach etwa 1 Minute sind die Seiten erreichbar:
   - Support-URL: **https://slassak.github.io/golfrangedrills/**
   - Datenschutz-URL: **https://slassak.github.io/golfrangedrills/privacy.html**

   Beide URLs öffnen und einmal den DE/EN-Umschalter testen. Danach trägst Du sie in App Store Connect ein (App-Informationen → Datenschutzrichtlinien-URL bzw. TestFlight/Version → Support-URL).

*Alternative ohne Browser:* `git init -b main`, `git add .`, `git commit -m "Datenschutz & Support"`, `git remote add origin https://github.com/slassak/golfrangedrills.git`, `git push -u origin main` – danach Schritt 3.

## Hinweise

- Alle Kontakt- und Impressumsangaben (Siegfried Lassak, Dorfstraße 32, 40629 Düsseldorf, golfrangedrills@slassak.de) stammen aus dem bestehenden Impressum der Landingpage (`landingpage-neu/impressum.html`). Es gibt keine offenen Platzhalter.
- Wenn später die Marketing-Landingpage kommt, kann sie diese Seiten unter derselben Adresse ersetzen – die Datenschutz-URL sollte dabei erhalten bleiben (z. B. weiterhin `privacy.html`), damit der Eintrag in App Store Connect gültig bleibt.
- Lokal ansehen: `python3 -m http.server 8000` in diesem Ordner, dann <http://localhost:8000> öffnen.
- Keine Rechtsberatung: Vor dem App-Store-Start die Texte bei Bedarf rechtlich prüfen lassen.
