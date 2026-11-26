# Anleitung: Sicher ins Tor-Netzwerk mit Tails

Stand: 26.11.2026, Tails 7.18
Offizielle Hilfe: <https://tails.net/doc/> und <https://tb-manual.torproject.org/>

## 1. Vom Stick starten (HP-Laptop)

- Laptop ausschalten. Stick einstecken. Netzteil anschliessen.
- Einschalten und sofort mehrmals **F9** drücken. Das Boot-Menü erscheint.
- Den USB-Stick wählen (z. B. «USB DISK 3.0» oder «EFI USB Device») und Enter drücken.
- Im Tails-Startmenü «Tails» wählen oder 10 Sekunden warten.
- Startet Windows trotzdem: Im BIOS (**F10** beim Start) unter «Boot Options» prüfen, dass USB-Boot erlaubt ist.

## 2. Willkommensbildschirm

- Sprache «Deutsch» und Tastatur «Schweiz - Deutsch» wählen.
- «Tails starten» klicken. Zusätzliche Einstellungen sind für den Anfang nicht nötig.

## 3. Mit Tor verbinden

- Zuerst ins WLAN verbinden (Symbol oben rechts).
- Der Assistent «Mit Tor verbinden» öffnet sich. «Automatisch mit Tor verbinden» wählen.
- Ist Tor blockiert (z. B. Firmen- oder Hotelnetz): «Tor-Bridge verwenden» wählen.
- Danach «Tor Browser» starten (Menü «Anwendungen» oben links).
- Test: <https://check.torproject.org> aufrufen. Dort muss stehen, dass Tor genutzt wird.

## 4. Sicherheitsstufe einstellen

- Im Tor Browser auf das Schild-Symbol oben rechts klicken.
- Stufen: «Standard», «Sicherer», «Am sichersten».
- Empfehlung: **«Am sichersten»**. JavaScript ist dann aus, manche Seiten funktionieren nicht mehr. Bei Bedarf auf «Sicherer» wechseln.

## 5. .onion-Seiten

- .onion-Adressen funktionieren nur im Tor Browser.
- Adressen nur aus vertrauenswürdigen Quellen nehmen. Viele Linklisten enthalten Fälschungen (Phishing) von bekannten Seiten.
- Seriöse Dienste nennen ihre .onion-Adresse auf ihrer normalen Webseite (z. B. Zeitungen, DuckDuckGo). Der Tor Browser zeigt oft «.onion verfügbar» an.

## 6. Verhaltensregeln

- Keine persönlichen Daten angeben: kein echter Name, keine Adresse, keine Telefonnummer, keine E-Mail-Adresse, die zu Ihnen gehört.
- Nicht mit persönlichen Konten anmelden (Google, Microsoft, GitHub, Social Media).
- Keine Dateien herunterladen oder öffnen, besonders keine PDF-, Office- oder ausführbaren Dateien. Sie können Schadsoftware enthalten oder Ihre echte IP-Adresse verraten.
- Keine Add-ons im Tor Browser installieren. Fenstergrösse nicht maximieren.
- Nichts kaufen, nichts bezahlen, keine Kryptowährung senden.
- Nicht auf Firmen- oder Schulgeräten verwenden.

## 7. Illegale Inhalte und Betrug

- Tor zu benutzen ist in der Schweiz legal. Illegal bleibt, was auch sonst illegal ist: z. B. Drogen- und Waffenhandel, gestohlene Daten, Darstellungen von Kindesmissbrauch. Solche Seiten sofort verlassen.
- Sehr viele Angebote im Darknet sind Betrug (Fake-Shops, «Hacker-Dienste», Erpressung). Auf keine Angebote eingehen.
- Verdächtige oder strafbare Inhalte kann man melden, z. B. beim Bundesamt für Cybersicherheit (BACS) oder bei der Polizei.

## 8. Beenden

- Oben rechts auf das Ein/Aus-Symbol klicken, «Herunterfahren».
- Oder einfach den Stick abziehen: Tails fährt sofort herunter.
- Tails vergisst alles beim Herunterfahren (Verlauf, Downloads, Einstellungen). Das ist gewollt.

## 9. Optional: Dateien in Tails behalten

- Tails startet jedes Mal frisch.
- Wer Dateien dauerhaft behalten will, richtet den «Persistenten Speicher» ein (Anwendungen > Tails > Persistenter Speicher, mit Passwort). Dateien im Ordner «Persistent» bleiben dann erhalten.
- Updates: Tails meldet neue Versionen selbst. Updates immer installieren.
