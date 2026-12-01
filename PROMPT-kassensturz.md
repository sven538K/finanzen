Bau bitte in die Finanz-App (src/app.html) einen „täglichen Kassensturz“ ein und stell ihn danach live (push auf main, so wie in CLAUDE.md beschrieben).

Falls ich die Datei kassensturz.patch mitschicke: leg sie ins Repo und wende sie mit `git apply kassensturz.patch` an, dann `python3 build.py`. Sie enthält genau die Änderungen unten (gegen Commit d52fa91). Sonst bau es nach dieser Beschreibung:

1. App speichert den Monatsstand mit in data.json:
   - normalize(): Feld `status` (Objekt oder null) übernehmen.
   - Neue Funktion statusSnap(): für den aktuellen und den nächsten Monat (nicht vor startMonth) calc(m) rechnen und speichern als
     `{months:{"YYYY-MM":{hasSal, avail, budget, spent, over:[[Kategorie, Betrag über Budget]]}}}` (auf Cent gerundet).
   - In sync() nach dem Merge: `merged.status=statusSnap()`. Der „nichts geändert“-Vergleich soll status ignorieren und zusätzlich prüfen, ob status gleich dem Remote-Stand ist. So wird nur gespeichert, wenn sich wirklich etwas ändert.
2. Einstellungen → Benachrichtigungen: zweiter Schalter „☀️ Täglicher Kassensturz“ mit Text „Kiko sagt euch jeden Morgen um 8, wie viel diesen Monat noch drin ist.“
   - Er speichert `daily:true/false` im eigenen Push-Abo (subs). Standard ist an. Er ist ausgegraut, wenn Push aus ist. Beim Neu-Abonnieren bleibt `daily` erhalten.
   - Englische Texte in I18N_EXACT ergänzen.
3. KEINE Zahl auf dem App-Symbol (kein setAppBadge) – ausdrücklich nicht gewünscht.
4. tools/benachrichtigungen.yml (GitHub Action fürs private Repo) erweitern:
   - Zusätzlich `schedule` mit den Crons '45 5 * * *' und '45 6 * * *' sowie `workflow_dispatch`.
   - Das Skript nimmt nur den Lauf, der zur deutschen Zeit passt (Winter/Sommer), also etwa 8 Uhr.
   - Morgens an alle Abos mit daily!==false, auf Deutsch oder Englisch je nach `lang`. Restliche Tage im Monat nach Zeit Europe/Berlin.
     - Kein Status: „Öffnet kurz die App“.
     - Gehalt fehlt: daran erinnern.
     - Minus: „😤 X im Minus“.
     - Unter 15 € pro Tag: „😰 Noch X für N Tage – nur Y pro Tag, wird knapp“.
     - Sonst: „🐼 Noch X für N Tage, Y pro Tag“ plus ein netter Spruch.
     - Kategorien über Budget jeweils als Zeile „⚠️ …-Budget überschritten (+Betrag)“.
   - Bei neuen Buchungen (bestehende Logik) an die Mitteilung den aktuellen Stand anhängen: „👛 Noch X für N Tage · Y pro Tag“, bzw. die 😰/😤-Variante. Neu überschrittene Budgets auch anhängen.
   - Bei workflow_dispatch den Kassensturz sofort senden (zum Testen).

Danach: Personendaten-Check, commit, push auf main. Gib mir dann eine Schritt-für-Schritt-Anleitung, wie ich die neue benachrichtigungen.yml im privaten Repo finanzen-daten unter .github/workflows/ einspiele und per Actions → „Run workflow“ teste.
