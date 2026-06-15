# bauXstein GmbH – Naturstein-Website

Eine professionelle One-Page-Website mit der gesamten Natursteinkollektion (Schweizer & europäische Natursteine, Granit, Schiefer), Oberflächenübersicht und einem passwortgeschützten **Host-Bereich** zum Ändern der Preise.

---

## Inhalt des Projekts

```
index.html        → die komplette Website (HTML, CSS, JS in einer Datei)
prices.json       → die Katalogpreise (werden hier dauerhaft gespeichert)
vercel.json       → Vercel-Konfiguration (Caching, saubere URLs)
images/           → Logo + alle Steinfotos (logo.png, soglio-0.jpg, …)
README.md         → diese Anleitung
```

---

## Online stellen mit Vercel

Es gibt drei Wege – der einfachste zuerst.

### A) Drag & Drop (am schnellsten, ohne Konto-Setup)
1. Auf <https://vercel.com> einloggen (kostenloses Konto).
2. **Add New… → Project → Deploy** und den **gesamten Ordner** (mit `index.html`, `prices.json`, `images/`, `vercel.json`) in das Upload-Feld ziehen.
3. Vercel erkennt automatisch eine statische Seite. Auf **Deploy** klicken – fertig. Die Seite ist unter `https://<projektname>.vercel.app` online.

### B) Vercel CLI (für Updates per Befehl)
```bash
npm i -g vercel
cd bauxstein-website      # in diesen Ordner wechseln
vercel                    # Vorschau-Deployment
vercel --prod             # Live schalten
```

### C) Über GitHub (empfohlen für laufende Pflege)
1. Den Ordner als GitHub-Repository hochladen.
2. In Vercel **Add New… → Project → Import** das Repo wählen.
3. Framework Preset: **Other** (es ist eine statische Seite, kein Build nötig).
4. **Deploy.** Jeder zukünftige `git push` deployt automatisch neu.

> Eigene Domain (z. B. `naturstein.bauxstein.ch`) später in Vercel unter **Settings → Domains** hinzufügen.

---

## Preise ändern (Host-Bereich)

1. Auf der Seite ganz nach unten scrollen zum Abschnitt **Host** (oder oben im Menü auf «Host»).
2. Passwort eingeben: **`gb2023`**
3. Es erscheint die Preisliste – jeder Stein ist nach **Oberflächen** gegliedert, und jede Oberfläche hat ihr eigenes **Bild, ihren Namen** und ein Eingabefeld für den Preis (CHF pro m²). So kann z. B. «Soglio Poliert» einen anderen Preis haben als «Soglio Pallinato».
4. Preise eintragen und auf **Speichern** klicken.
   - Die neuen Preise werden **sofort auf der Seite angezeigt** (gespeichert im Browser).
   - Leeres Feld = «Preis auf Anfrage».

### Damit alle Besucher die neuen Preise sehen
Da die Seite statisch ist, werden die im Browser gespeicherten Preise nur auf Ihrem Gerät angezeigt. Um sie für **alle** zu veröffentlichen:

1. Im Host-Bereich auf **«prices.json exportieren»** klicken → die Datei `prices.json` wird heruntergeladen.
2. Diese Datei im Projekt die alte `prices.json` **ersetzen**.
3. Neu deployen:
   - Drag & Drop: Ordner erneut hochladen, **oder**
   - GitHub: `prices.json` ersetzen und `git push`, **oder**
   - direkt in Vercel unter dem Projekt die Datei austauschen / neu deployen.

Alternativ kann `prices.json` auch direkt mit einem Texteditor bearbeitet werden. Der Schlüssel ist `<stein-id>-<oberflächen-nummer>` (0 = erste Oberfläche, 1 = zweite usw.):
```json
{
  "soglio-0": "120",
  "soglio-5": "240",
  "jura-0": "95",
  "jura-1": "110"
}
```
(Zahl = CHF pro m². Leerer Text `""` = «Preis auf Anfrage».)

---

## Bilder austauschen
Die Steinfotos liegen in `images/` und heissen `<stein-id>-<nummer>.jpg`
(z. B. `soglio-0.jpg` = erste Oberfläche von Soglio, `soglio-1.jpg` = zweite usw.).
Einfach eine Datei durch ein gleichnamiges, quadratisches Bild ersetzen. Das Logo ist `images/logo.png`.

---

## Wichtiger Hinweis zur Sicherheit
Das Passwort `gb2023` ist ein **einfacher Zugangsschutz auf Client-Seite** – es schützt vor zufälligem Zugriff, ist aber technisch im Seitenquelltext sichtbar und damit **keine echte Verschlüsselung**. Für sensible Daten oder einen echt geschützten Login wäre ein Server-/Datenbank-Backend nötig (z. B. Vercel KV oder Firebase) – das lässt sich bei Bedarf nachrüsten.
