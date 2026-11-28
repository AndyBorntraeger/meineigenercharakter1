# Bruce Wayne / Batman – Dice-Throne-Spielerboard

Digitales Spielerboard für den selbst entworfenen Helden **Bruce Wayne / Batman**. Würfel, Fähigkeiten, Deck, Status und Formwechsel laufen im Browser – die Mitspieler spielen ganz normal am Tisch.

Alle Regeln, Fähigkeiten und Karten: siehe [CHARAKTER.md](CHARAKTER.md).

## Auf GitHub Pages veröffentlichen
1. Auf github.com einloggen → oben rechts **+** → **New repository**.
2. Name z. B. `batman-dice-throne`, Sichtbarkeit **Public** → **Create repository**.
3. Auf der Repo-Seite **uploading an existing file** anklicken, `index.html`, `README.md` und `CHARAKTER.md` hineinziehen → **Commit changes**.
4. **Settings** → **Pages** → bei *Source* **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → **Save**.
5. Nach 1–2 Minuten ist das Board erreichbar unter
   `https://DEIN-GITHUB-NAME.github.io/batman-dice-throne/`

Tipp fürs Handy: Link öffnen → „Zum Home-Bildschirm hinzufügen“.

## Eigene Bilder (optional)
Lege im Repo einen Ordner `img` an und lade dort `bruce.jpg` und `batman.jpg` hoch. Sie erscheinen dann als Hintergrund im Kopfbereich der jeweiligen Form.

## Bedienung
- **▶ Zug starten** – Einkommen (+1 CP, 1 Karte) wird verbucht.
- **Würfeln** – bis zu 3 Versuche, Würfel antippen zum Halten.
- Leuchtende Fähigkeit **ausführen** – beim Schaden fragt das Board, wie viel der Gegner verhindert.
- **⏹ Zug beenden** – Handlimit, Wechselzähler und Formwechsel laufen automatisch.
- **🛡 Abwehren** – eingehenden Schaden eingeben, Verteidigung würfeln, ggf. Smoke Bomb.
- **↶** macht die letzte Aktion rückgängig, − / + korrigiert jeden Wert.

Der Spielstand wird im Browser des jeweiligen Geräts gespeichert.
