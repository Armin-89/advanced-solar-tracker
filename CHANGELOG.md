# ☀️ Advanced Solar Tracker – Changelog

**Autoren:** Armin Müller & Claude (Anthropic)

---

## v1.6.25 – 2026-12-17
- Neu: Optionaler Regenrate-Sensor (Abschnitt Regen-Management). Gesetzt zählt der Regensensor erst als Regen, wenn zusätzlich die Regenrate über 0 liegt oder der Wetterdienst Regen meldet. Anlass: Am 17.12. kam bei Nebel ein Regenalarm, obwohl 0,0 mm fielen. Der Piezo meldete den ganzen Tag immer wieder „nass“, teils 60 Minuten am Stück. Auswertung der letzten 30 Tage: 33 von 54 Nass-Phasen ohne jede Regenrate. Bei echtem Regen stieg die Rate im Mittel nach etwa 10 Minuten über 0
- Neuer Trigger: Steigt die Regenrate über 0, während der Sensor nass ist, startet der Regen-Block sofort
- Geändert: „Wetter OK“-Push beim Trockenwerden des Regensensors nur noch, wenn das Panel wegen Regen eingefahren war (vorher auch nach langen Nass-Phasen ohne Regenfahrt, z. B. 12:24 am 17.12.)
- Leer gelassen = Verhalten wie v1.6.24. Ist der Sensor nicht verfügbar, wird er ignoriert
- Getestet in HA Core 2026.2.3 mit simulierten Entitäten: Tropfen 20 s und „Nebel“ 150 s nass ohne Rate ohne Push und Fahrt; echter Regen mit Rate ab 90 s sofort bestätigt, Einfahren nach Wartezeit, danach „Wetter OK“

## v1.6.24 – 2026-12-06
- Neu: Regen-Bestätigung (Standard 3 Minuten, Abschnitt Regen-Management). Der Regensensor zählt erst als Regen, wenn er so lange durchgehend nass ist oder der Wetterdienst gleichzeitig Regen meldet. Anlass: Bei Tauwetter tropfte Schmelzwasser auf den Regensensor und löste mehrmals am Morgen Regen-Push, Wartezeit und Ein-/Ausfahren aus
- Push, Regen-Wartezeit und Einfahren nur noch bei bestätigtem Regen. Kein „Wetter OK“-Push mehr, wenn der Sensor kürzer als die Bestätigungszeit nass war
- Die gleiche Bestätigung gilt für die 2. Regenprüfung nach der Wartezeit, die stille Wiederaufnahme, den Sicherheitsabbruch der Kalibrierung und die Regen-Sperre der Nullung
- 0 Minuten = Verhalten wie bis v1.6.23
- Fix: Mehrfach-Meldungen aus EINER Nass-Phase. Bei `mode: queued` rechnet HA die Variablen schon beim Auslösen aus. Sonnen-Trigger, die während der Regen-Wartezeit warteten, trugen noch „Regen“ mit sich und starteten danach den Regen-Block erneut (wieder Push, wieder 7 Min Wartezeit). Am 06.12. kamen so aus 2 Minuten Nässe zwei Zyklen „Regen erkannt / Regen vorbei“. Der Regen-Block prüft jetzt beim Start live, ob noch bestätigter Regen anliegt und das Panel noch nicht unten ist
- Getestet in HA Core 2026.2.3 mit simulierten Entitäten: 20 s nass ohne Push und Fahrt, Dauerregen nach 1 Min bestätigt mit Push und Einfahren, Wetterdienst „rainy“ plus Sensor nass sofort bestätigt, Tropfen mit zwei Sonnen-Triggern während der Wartezeit: vorher 3 Meldungs-Zyklen, jetzt einer (bei Bestätigung 0) bzw. keiner (Standard 3 Min)

## v1.6.23 – 2026-11-14
- Neu: Adaptiver Parkwinkel (Standard AN). Der Parkwinkel wird nur genutzt, wenn die Sonne abends bei der Referenz-Sonnenhöhe (Standard 5°) hinter die Panelebene wandert (Hinterlauf-Grenze, Standard 90°). Sonst folgt das Panel dem Sonnenverlauf normal bis zum Wandwinkel. Berechnet aus Datum und Standort (zone.home), passt sich also den Jahreszeiten an
- Neu: Ratsche beim weichen Abend-Absenken – das Panel fährt abends nur noch nach unten, kein Pendeln mehr
- Fix: Frost – Nachhol-Nullung erst, wenn wirklich kein Frost mehr anliegt (vorher wurde direkt nach der Frost-Meldung genullt)
- Neu: Nachhol-Nullung von der Nullungs-Uhrzeit bis Sonnenuntergang, sonst am nächsten Morgen
- Neu: Regen-, Sturm- und Unwetter-Sperre vor der Nullung (wie Frost: verschieben und nachholen)
- Fix: Veraltete `v_`-Variablen nach Wartezeiten (Regen-2.-Prüfung, Kalibrier-Sicherheitsabbruch, Endlagen-Prüfung, klassischer Abendmodus, Frost-Pause im ESP32-Modus)
- Fix: Drei tote Trigger über `trigger_variables` repariert: Verschmutzungs-Meldung (45 Min), Sensor-Wandcheck (nur Cover-Modus), stille Wiederaufnahme nach 1 Min
- Getestet in HA Core 2026.2.3 mit simulierten Entitäten (34 Abläufe)

## v1.6.22 – 2026-08-31
- Fix (gravierend): Anker-Kalibrierung fuhr in Runde 2 und 3 auf den bereits gelernten PROZENT-Wert statt auf die Gradzahl und speicherte anschließend genau diese Position wieder ab – ein Zirkelschluss. Die Runden bestätigten nur Runde 1, und die Nichtlinearität zwischen Hub und Winkel, die die Anker eigentlich abbilden sollen, wurde wieder auf die lineare Kurve zurückgemittelt
- Alle drei Runden fahren jetzt auf die Zielgradzahl. Im ESP32-Modus über die Zielwinkel-Entität (der ESP regelt selbst gegen den Winkelsensor), im Cover-Modus über Anfahren mit Winkel-Stopp
- Neu: Sicherheitsabbruch. Vor jeder Runde wird die Priorität geprüft – bei Wind, Regen, Frost, Notaus, Automatik aus oder Abend bricht die Fahrt sofort ab. Vorher blockierte die rund 90-minütige Kalibrierfahrt die gesamte Automation, inklusive der Sicherheitsfahrten (mode queued, max 3 – alles Weitere wurde still verworfen)
- Neu: Fortsetzbar. Gelernt werden nur noch offene Anker (Wert 0), bereits gelernte werden übersprungen. Nach einem Abbruch macht der nächste Lauf automatisch dort weiter. Die Ankerwerte selbst sind der Fortschrittsspeicher – kein zusätzlicher Helper nötig
- Fix: Startbedingung prüfte nur Anker 10/20/30. Waren nur 40/50/60 belegt, startete die Kalibrierung nie; waren 10–30 auf null und 40–60 gefüllt, wurden gute Werte überschrieben. Jetzt werden alle sechs geprüft
- Neu: Vorbedingungen – Winkelsensor muss verfügbar und der Ist-Winkel plausibel im Bereich Wandwinkel…Maximalwinkel sein. Sonst startet die Kalibrierung nicht (erst ESP-Endlagen kalibrieren)
- Neu: 5 s Einschwingzeit vor jeder Messung und Plausibilitätsprüfung. Weicht der erreichte Winkel mehr als 3° vom Ziel ab, wird die Runde verworfen statt ein falscher Wert gespeichert
- Anfahrt jedes Punktes konsequent von unten (Spielausgleich in Spindel und Gelenken)

## v1.6.21 – 2026-08-27
- Fix: "Weiches Abend-Absenken" hat seit Einführung (v1.6.19) nie gegriffen – es gab immer nur den harten Sprung auf Wandwinkel
- Ursache: Das Absenken lag im Abend-Block (Prio 5). Der wird aber erst nach Sonnenuntergang aktiv, wenn die PV-Leistung bereits bei 0 W liegt – die lineare Interpolation ergab damit sofort den Wandwinkel. Die Parkwinkel-Phase am Nachmittag, in der die Leistung tatsächlich langsam abfällt, läuft dagegen unter Prio 7 (Tracking)
- Lösung: Das Absenken sitzt jetzt in `v_target_angle`. Die Parkwinkel-Untergrenze sinkt linear mit der Restleistung, solange die Sonne seitlich steht (az_diff > 0). Damit entsteht die gewünschte Rampe über den Nachmittag statt eines Sprungs am Abend
- Kein vorzeitiges Absenken bei Wolken: Steht die Sonne noch hoch, gewinnt der echte Tracking-Winkel über die abgesenkte Untergrenze
- Vormittag unverändert (dort ist die Untergrenze weiterhin der Wandwinkel)
- Jinja-Scoping mit `namespace` gelöst, da `set` innerhalb `if` sonst nicht nach außen wirkt
- Parallel-Regel beachtet: PV-Summe inline in v_target_angle aufgelöst

## v1.6.20 – 2026-08-15
- Fix: Abend-Yo-Yo und Push-Spam behoben – neue Phasen-Sperre `v_einfahr_phase`
- Ursache: Jeder Trigger (alle 2–3 Min) startete den Abend-Block von vorn. Schritt 1 sendete erneut den Parkwinkel und überschrieb damit den Wandwinkel-Befehl aus dem vorherigen Lauf. Das Panel blieb auf Parkwinkel stehen, `v_bereits_eingefahren` blieb false, der Push feuerte im 2-Minuten-Takt. Erst wenn die Trigger abends ausliefen, blieb der letzte Wandwinkel-Befehl stehen – daher der harte Sprung statt eines sauberen Einfahrens
- Lösung: Steht der Zielwinkel bereits auf Wandwinkel (± 1°), wird der Abend-Block nicht mehr betreten, bis das Panel unten ist. Genau ein Push pro Abend, keine Gegenfahrt mehr
- Cover-Modus nutzt für die Phasen-Sperre die Cover-Position (≤ 2 %), ESP32-Modus die Zielwinkel-Entität
- Robustheit: Abfrage des Schalters "Weiches Abend-Absenken" string-sicher gemacht (`| string | lower in [...]` statt `| bool()`), damit sie unabhängig davon greift, ob HA den Wert als Boolean oder als String liefert
- Parallel-Regel beachtet: v_einfahr_phase löst alles inline auf

## v1.6.19 – 2026-08-05
- Neu: Optionales "Weiches Abend-Absenken" (Schalter, Default AUS – bestehendes Verhalten bleibt unverändert)
- Statt hartem Sprung Parkwinkel → Wandwinkel folgt der Winkel abends LINEAR der Restleistung: bei Absenk-Startleistung = Parkwinkel, bei 0 W = Wandwinkel, dazwischen gleitend
- Neuer Slider "Absenk-Startleistung (Watt)" (Default 35 W) – universell einstellbar, Faustregel Parkwinkel-Gradzahl in Watt; größere Anlagen höher
- Absenk-Bewegungen dürfen die Hysterese unterlaufen (Schwelle 1°), damit die feinen Grad-Schritte am Abend tatsächlich gefahren werden
- GitHub-tauglich gebaut: Feature komplett optional, sinnvolle Defaults, ausführliche Feld-Beschreibungen; klassischer Modus unverändert als Fallback
- Parallel-Regel beachtet: v_absenk_zielwinkel löst PV-Leistung inline auf, keine Variablen-Referenz

## v1.6.18 – 2026-08-05
- Fix: Abend-Endlosschleife im ESP32-Winkel-Modus behoben (Panel wechselte im 2-Min-Takt dauerhaft zwischen "fahre auf Parkwinkel" und "eingefahren", inkl. Push-Spam)
- Ursache: v_bereits_eingefahren prüfte die Cover-Position (current_position). Im ESP32-Modus wird diese aber nicht aktualisiert → blieb > 2 hängen → Abend-Block (Prio 5) feuerte bei jedem Trigger erneut
- Lösung: Im ESP32-Modus mit Ist-Winkel-Sensor wird "eingefahren" jetzt über den tatsächlichen MPU6050-Winkel geprüft (nahe Wandwinkel ± Drift-Toleranz); Cover-Modus nutzt unverändert die Cover-Position
- Trat saisonal auf: früherer Sonnenuntergang im August verlängert die Abendphase, dadurch wurde die Schleife lang genug zum Auffallen
- Parallel-Regel beachtet: v_esp32_modus und v_cover_aktuell inline aufgelöst, keine Variable referenziert eine andere

## v1.6.17 – 2026-06-19
- Doku: Hysterese-Eingabefeld mit Erklärung versehen – Werte unter 2° haben keinen Effekt (intern gilt immer max(Hysterese, 2°) zum Abfangen von Messrauschen)
- Slider-Minimum von 0,5° auf 2,0° angehoben, damit keine wirkungslosen Werte mehr einstellbar sind
- Hintergrund: Verlauf zeigt sauberes Tracking ohne Zittern; Treppenstufen (~2°) sind die technische Untergrenze und lassen sich nicht durch kleinere Hysterese verkleinern
- Empfehlung im Feld ergänzt: 2–5° (kleiner = feiner + mehr Fahrten, größer = schont Aktuatoren)

## v1.6.16 – 2026-06-13
- Neu: Verschmutzungs-Meldung erst nach 45 Min durchgehend unter Schmutzlimit (vorher sofort bei jeder 15-Min-Auswertung)
- Hintergrund: Abends bei flacher Sonne fiel die Effizienz kurzzeitig unter das Limit → Fehlmeldung "Panel reinigen" an mehreren Abenden
- Umsetzung: Eigener Trigger verschmutzung_check (template-Trigger auf v_verschmutzung mit for: 45 Min) – helper-frei, HA hält den Timer intern und setzt ihn bei Erholung automatisch zurück
- Verschmutzungs-Block aus effizienz_check (alle 15 Min) in eigenen Trigger-Block verschoben; Überhitzungs-Meldung bleibt im 15-Min-Takt
- Meldungstext zeigt jetzt "seit 45 Min unter Limit"

## v1.6.15
- Fix: POA-Schwelle für Effizienzberechnung von 50 auf 20 W/m² gesenkt (theoretische Leistung 10 → 5 W)
- Resultat: Effizienzwerte kommen jetzt auch abends bei flacher Sonne zustande
- Fix: Effizienz-Obergrenze von 150% auf 165% angehoben – gekappte ~157% (bifazial + Tracking) kommen jetzt durch

## v1.6.14
- Fix: /1000 in v_leistung_theoretisch entfernt – POA ist W/m², nicht kW/m²
- Hintergrund: Theoretische Leistung war um Faktor 1000 zu klein → Effizienz unrealistisch
- Korrekt: P(W) = POA(W/m²) × Fläche(m²) × η(%) / 100 → realistische ~100–165%

## v1.6.13
- Fix: Komma→Punkt Konvertierung in allen Dezimal-Variablen (replace(',', '.'))
- Betrifft: v_panel_flaeche, v_temp_korrektur, v_leistung_theoretisch, v_target_angle, v_aktuell_winkel
- Hintergrund: HA deutsches Locale speichert Komma → float() gibt 0 zurück → Effizienz = -1
- Neu: Wechselnde Abend-Push-Meldung (20 Varianten, rotiert nach Tageszahl)

## v1.6.12
- Fix: Hinweis auf Dezimaltrennzeichen Punkt (nicht Komma) bei allen Dezimal-Eingabefeldern
- Betrifft: Panel Länge, Panel Breite, Wirkungsgrad, Temperaturkoeffizient, Wandwinkel
- Hintergrund: HA-UI zeigt Komma aber float()-Parser erwartet Punkt → Fläche = 0 → Effizienz = -1

## v1.6.11
- Fix: Effizienz-Obergrenze von 130% auf 150% angehoben
- Hintergrund: Bifaziale Panels mit optimalem Tracking können realistische 140%+ erreichen
- Fix: Schmutzlimit-Standard von 82% auf 85% angehoben
- Fix: Schmutzlimit-Beschreibung erklärt jetzt dass bifaziale Panels über 100% normal sind

## v1.6.10
- Fix: Tracking fährt nachmittags nicht mehr unter Parkwinkel – Parkwinkel ist jetzt Untergrenze
- Fix: v_target_angle nutzt floor = park (nachmittags) statt wand als Minimum
- Resultat: Panel stoppt beim Einfahren von allein bei Parkwinkel – kein Umweg über Wandwinkel mehr

## v1.6.9
- Neu: Parkwinkel (°) – Panel bleibt bei seitlicher Sonne nachmittags (cos_az ≤ 0 und az_diff > 0) auf einstellbarem Winkel
- Neu: Einfahrschwelle PV (W) – Abends erst auf Wandwinkel einfahren wenn PV unter diesem Wert
- Neu: Prio 5 dreistufig: Panel fährt auf Parkwinkel → wartet auf PV < Schwelle → fährt auf Wandwinkel
- Fix: Kein fixer Timeout beim Abend-Einfahren – Panel wartet bis Leistung wirklich weg
- Fix: Parkwinkel morgens nicht mehr aktiv – az_diff < 0 (Sonne im Osten) → bleibt auf Wandwinkel
- Fix: v_target_angle: cos_az ≤ 0 → park nur wenn az_diff > 0, sonst wand
- Fix: Eingabefeld-Beschreibung Parkwinkel – kein "60 Minuten" Hinweis mehr
- Fix: UI-Kopf wieder im vollständigen v1.6.0-Stil mit Unterpunkten und detaillierter Helfer-Liste

## v1.6.8
- Fix: Bifazial-Bonus war durch angehängten Kommentar an endif immer 1.0 (keine Wirkung)
- Fix: POA-Formel korrigiert – kein Division durch sin(el) mehr, da Ecowitt Globalstrahlung misst
- Basis: v1.6.7 + Regencheck (v1.6.7-Fixes aufbauend)

## v1.6.7
- Neu: Nach Regen-Wartezeit 2. Prüfung ob Regen noch aktiv
- Wenn Regen vorbei → Tracking wird fortgesetzt statt einzufahren
- Wenn Regen noch aktiv → Sicherheitsfahrt wie bisher

## v1.6.6
- Neu: Effizienz & Bifazial Sektion (section_bifazial) komplett überarbeitet
- Neu: POA-Berechnung (Plane of Array) via Solar Radiation Sensor
- Neu: Albedo getrennt nach Wand und Boden (winkelabhängige Gewichtung)
- Neu: Bifazial-Faktor korrekt: bifazial_faktor/100 × albedo/100
- Neu: Temperaturkorrektur via Typenschild-Koeffizient Pmp
- Neu: Panel-Einzelleistung × Anzahl statt Gesamtnennleistung
- Neu: Panel-Abmessungen (Länge × Breite × Anzahl = Fläche)
- Neu: Wirkungsgrad-Feld (Module Efficiency laut Typenschild)
- Neu: Paneltemperatur-Sensor optional, Fallback NOCT-Schätzung
- Neu: Überhitzungs-Schwelle mit Push-Warnung (kein Einfahren)
- Neu: Verschmutzungs-Limit mit Push-Warnung wenn Effizienz unter Grenze
- Neu: Effizienz-Check alle 15 Minuten (trigger: effizienz_check)

## v1.6.5
- Neu: Solar Radiation Sensor für POA-Basis
- Neu: v_poa erste Implementierung (GHI-basiert)

## v1.6.0
- Neu: Sektion-basiertes UI (section_system, section_frost, etc.)
- Neu: Icons pro Sektion (mdi:identifier, mdi:snowflake, etc.)
- Neu: collapsed: true für weniger wichtige Sektionen
- Neu: Emoji-Präfixe bei allen Input-Namen
- Neu: panel_einzelleistung + panel_anzahl statt nennleistung direkt
- Neu: panel_laenge, panel_breite, panel_anzahl für Flächenberechnung
- Neu: temperaturkoeffizient, panel_temp_sensor, ueberhitzung_schwelle
- Neu: lux_sensor_panel (Direktmessung am Panel)
- Neu: wirkungsgrad als konfigurierbarer Input

## v1.5.1
- Fix: Cover 0% Nullcheck – Sensor-Verifikation nach Nullung robuster
- Fix: Relais-Watchdog Timing präzisiert

## v1.5.0
- Neu: ESP32 Grad-Modus (zielwinkel_entity)
- Blueprint schreibt Zielwinkel direkt in Grad auf number-Entität
- ESP32 übernimmt Motorsteuerung eigenständig
- Rückwärtskompatibel: ohne Entität läuft klassischer Cover % Modus

## v1.4.1
- Neu: Sensor-Wandcheck – Sensor zeigt Wandwinkel aber Cover nicht bei 0%
- Automatische Cover-Positionskorrektur + Logbuch + Push

## v1.4.0
- Neu: Relais-Watchdog (time_pattern /1 min)
- Zwangsabschaltung beider Relais nach 120s ohne manuellen Stop
- Push-Warnung bei Watchdog-Auslösung

## v1.3.9
- Neu: Auto-Kalibrierung Punkt-für-Punkt (3 Runden pro Ankerpunkt)
- Mittelwertbildung über 3 Messungen pro Ankerpunkt
- Kalibrierungsfahrt fährt jeden Punkt einzeln an und zurück

## v1.3.8
- Neu: Cover 0% Nullcheck
- Bei Ankunft in Cover 0% wird Sensor-Winkel geprüft
- Bei Abweichung > Toleranz: automatische Re-Nullung per Relais
- Ergebnis-Meldung (OK oder Warnung) im Logbuch + Push

## v1.3.0
- Neu: Automatisches Anker-Lernen während Ausfahrt (alle Schwellenwerte beim Durchfahren schreiben)
- Fix: Rekursive YAML-Referenz in Endlagen-Nullung behoben

## v1.2.1
- Neu: Endlagen-Kontrolle nach jeder Sensor-Fahrt (Ist vs. Soll ± drift_toleranz)
- Neu: Automatische Nullung wenn Endlage nicht stimmt + Push-Benachrichtigung

## v1.2.0
- Neu: Sensor-basiertes Tracking (fahren bis Zielwinkel erreicht, dann stoppen)
- Neu: Fallback auf Cover-Position wenn Sensor offline
- Fix: Cover-Spike bei Nullung behoben (Cover.stop vor Relais)

## v1.1.2 (nicht released)
- Neu: az_diff Debug-Info im Status-Push

## v1.1.1
- Fix: Wandwinkel/Maximalwinkel Selector-Grenzen korrigiert (0-90° voll nutzbar)
- Fix: Invertieren-Beschreibung deutlich verbessert
- Fix: Tracking-Formel auf physikalisch korrekte Basis (atan(tan(el)/cos(az_diff)))
- Fix: az_diff Schwelle von 90° auf 110° erweitert
- Neu: Sonnen-Azimut + az_diff im Status-Push für Diagnose
- Neu: Push-Format: Berechnet / Soll / Ist (Sensor oder % je nach Modus)

## v1.1.0
- Fix: Parkposition korrigiert – Sonne nicht im Blickfeld = Panel bleibt an der Wand
- Fix: mode queued statt single – Trigger gehen nicht mehr verloren während Nullung
- Aufgeräumt: cloud_anker entfernt

## v1.0.3
- Fix: v_abend PV-Check entfernt – nur noch Sonnenstand entscheidet

## v1.0.2
- Fix: Wetterdienst-Trigger mit 2 Min. Verzögerung
- Neu: Invertieren-Beschreibung verbessert

## v1.0.1
- Fix: Tracking startet wieder nach Regen-Ende
- Fix: Tracking startet wieder nach Wind-Unterschreitung
- Fix: Nach Sicherheitsfahrt direkt Tracking-Prüfung

## v1.0.0
- Erste stabile Version
- Relais-Sicherheitssystem (max. 150s + HA-Neustart-Schutz)
- Prio-System 0–7
- Frost-Nachhol-Logik
- Logbuch input_text
