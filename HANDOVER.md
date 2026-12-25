# Handover & Debugging-Dokumentation: ChurchTools Heating Binding

**Datum:** 17. November 2026  
**Projekt:** openHAB Binding `churchtoolsheating` (`org.openhab.binding.churchtoolsheating`)  
**Status:** Fehler behoben & neu kompiliert (`5.2.3-SNAPSHOT`)

---

## 1. Problemstellung (Der Vorfall am 01.11.2026)

* **Szenario:** Ein Raum war in ChurchTools für Sonntag ab **09:00 Uhr** gebucht mit einer Soll-Temperatur von **21 °C**.
* **Bedingung nachts um 04:00 Uhr:** Ist-Temperatur lag bei **15 °C** ($\Delta T = 6 ^\circ\text{C}$).
* **Eingestellte Kennlinie:** Bei mehr als 4 °C Differenz sollte **6 Stunden** vorgeheizt werden ($\Delta T4 = 4.0 \rightarrow \text{Vorlauf}4 = 6.0\text{ h}$).
* **Erwartetes Verhalten:** Heizbeginn um **03:00 Uhr** morgens ($09:00 - 6\text{ h}$).
* **Tatsächliches Verhalten:** Die Heizung schaltete erst um **07:00 Uhr** morgens ein (exakt 2 Stunden Vorlauf).

---

## 2. Ursachenanalyse (Root Cause Analysis)

### Ursache A: Ist-Temperatur wurde ignoriert (Defaultwert 20 °C)
* **Code-Stelle:** `RoomHeaterHandler.java` in `handleCommand(...)`
* **Problem:** `CHANNEL_CURRENT_TEMPERATURE` und `CHANNEL_TARGET_TEMPERATURE` akzeptierten ausschließlich `state instanceof QuantityType`.
* Wenn openHAB, das KNX-Binding oder eine Rule die Ist-Temperatur als `DecimalType` (z.B. `15.0`) oder `StringType` gesendet hat, wurde der Wert stillschweigend verworfen.
* `currentTemp` verblieb auf dem Defaultwert `20.0 °C`.
* **Folge:** Das Binding rechnete intern mit:
  $$\Delta T = 21{,}0 ^\circ\text{C} (\text{Soll}) - 20{,}0 ^\circ\text{C} (\text{Default-Ist}) = \mathbf{1{,}0 ^\circ\text{C}}$$
  Bei $1{,}0 ^\circ\text{C}$ Differenz entsprach der Wert exakt dem Stützpunkt 2 der Kennlinie mit **2 Stunden Vorlauf**:
  $$09:00\text{ Uhr} - 2\text{ Stunden} = \mathbf{07:00\text{ Uhr}}$$

### Ursache B: `ClassCastException` / `NullPointerException` beim Konfigurationsabruf
* **Code-Stelle:** `RoomHeaterHandler.java` in `evaluateHeatingLogic()`
* **Problem:** Die 8 Kennlinien-Parameter (`deltaT1-4`, `vorlauf1-4`) wurden direkt gecastet:
  `((BigDecimal) getConfig().get("deltaT4")).doubleValue();`
* openHAB speichert UI- oder Text-Eingaben ganzer Zahlen (`4` oder `6`) oft als `Integer`, `Long` oder `Double`. Der direkte Cast zu `BigDecimal` wirft eine `ClassCastException`. War ein Wert `null`, folgte eine `NullPointerException`.
* **Folge:** Sobald die Exception geworfen wurde, sprang die Methode in `catch (Exception e)`. Vorlaufberechnung und Relaissteuerung brachen komplett ab.

### Ursache C: Status-Updates vs. Commands in openHAB
* KNX-Sensoren senden in openHAB `postUpdate` (Statusaktualisierung), keine Befehle (`sendCommand`).
* Ohne das **Follow-Profil** (`[profile="follow"]`) in der Channel-Verknüpfung der Items wird `handleCommand` im Binding bei eingehenden Sensorwerten nicht aufgerufen.

### Ursache D: Fehlende Division-by-Zero Absicherung bei der Interpolation
* Hatten zwei benachbarte Stützpunkte der Kennlinie denselben Delta-T-Wert (`dt4 == dt3`), führte `(deltaT - dt3) / (dt4 - dt3)` zu `Double.NaN`, was in 0 Minuten Vorlauf resultierte.

---

## 3. Durchgeführte Änderungen & Behebungen

### Datei: `src/main/java/org/openhab/binding/churchtoolsheating/internal/RoomHeaterHandler.java`
1. **Robuster Parameterabruf:**
   * Alle 8 Parameter (`deltaT1-4`, `vorlauf1-4`) werden nun über `getDoubleConfig(key, defaultVal)` abgerufen.
   * Sicher vor `ClassCastException` (unterstützt `BigDecimal`, `Double`, `Integer`, `Long`, `String`) und liefert definierte Fallbacks bei `null`.
2. **Breite Typ-Unterstützung für Temperatur-Channels:**
   * In `handleCommand`: `currentTemperature` und `targetTemperature` akzeptieren nun `QuantityType`, `DecimalType` und `StringType`.
   * Ruft anschließend `updateState` auf, damit openHAB UI und Items synchron bleiben.
3. **Absicherung der linearen Interpolation:**
   * Division durch Null wird mit `(dtX > dtY) ? ... : fallback` verhindert.
4. **Erweitertes Debug-Logging:**
   * Jeder Berechnungsschritt protokolliert:
     `logger.debug("Heating evaluation: targetTemp={}, currentTemp={}, deltaT={}, vorlaufH={}h ({} min), eventStart={}, vorlaufZeit={}", ...)`

### Datei: `src/main/java/org/openhab/binding/churchtoolsheating/internal/ChurchToolsAPI.java`
1. **Erweitertes Datums-Parsing (`parseDate`):**
   * Erkennt nun auch ISO-Strings ohne Zeitzonen-Suffix oder mit Leerzeichen (`LocalDateTime`).
2. **Abruf-Zeitfenster ab Vortag:**
   * `from_date` und `from` starten jetzt bei `LocalDate.now().minusDays(1)`, um auch Termine über Mitternacht oder in den frühen Morgenstunden sauber zu erfassen.
3. **Cross-Version API-Parameter:**
   * Sendet sowohl `from_date`/`to_date` als auch `from`/`to`.

---

## 4. Build-Artefakt & Deployment

* **Kompiliert mit:** Maven 3.9 + Adoptium JDK 21
* **Befehl:** `mvn clean package -DskipTests` (Erfolgreich, BUILD SUCCESS)
* **JAR-Pfad:**
  `target/org.openhab.binding.churchtoolsheating-5.2.1-SNAPSHOT.jar`

### Installations-Schritte in openHAB:
1. Kopieren der Datei `org.openhab.binding.churchtoolsheating-5.2.1-SNAPSHOT.jar` in den openHAB `addons/`-Ordner.
2. Ältere Versionen des ChurchTools-JARs im `addons/`-Ordner löschen/überschreiben.
3. openHAB aktualisiert das Bundle automatisch im laufenden Betrieb.
4. **Alle bestehenden Konfigurationen (Things, Items, Kennlinien, Widgets) bleiben unverändert erhalten.**

### Wichtige openHAB Item-Konfiguration:
Sicherstellen, dass der Channel der Ist-Temperatur das Follow-Profil nutzt, falls der Messwert von einem KNX-Sensor oder anderem Binding stammt:
```java
Number:Temperature Raum_Saal_currentTemperature "Ist-Temperatur [%.1f °C]" { 
    channel="knx:device:bridge:saal:currentTemp",
    channel="churchtoolsheating:roomHeater:mychurch:saal:currentTemperature"[profile="follow"]
}
```

---

## 5. Update & Fehlerbehebung (10. November 2026)

### 5.1 Problemstellungen & Symptome
1. **Seminarraum schaltete nach Handbetrieb nicht aus:**
   * Beim Umschalten am KNX-Taster auf Nacht (3) sendete der Raumthermostat automatisch die Nachttemperatur (z. B. 12 °C). Die Temperaturänderung wurde fälschlicherweise als erneuter manueller Sollwert-Handbetrieb interpretiert.
2. **Automatik meldete nach Umschalten fälschlich Handbetrieb:**
   * Wenn die Automatik für einen anstehenden Termin auf Komfort (1) schaltete, interpretierte das Binding die KNX-Statusmeldung als manuellen Wandtaster-Klick und aktivierte die Handbetriebs-Sperre (6h).
3. **openHAB MainUI Widget reagierte nicht auf Komfort / Standby:**
   * Befehle aus dem Widget wurden durch eine Deaktivierung der externen KNX-Handerkennung abgewürgt und von der Automatik sofort wieder auf Nacht (3) zurückgesetzt.
4. **100% CPU-Last & KNX-Gateway-Verbindungsverlust (Der Event-Loop-Vorfall):**
   * Die CPU von openHAB stieg auf 100%, das KNX-IP-Gateway verlor durch Telegramm-Überflutung die Verbindung und die ChurchTools Bridge schaltete auf `DISABLED`.

---

### 5.2 Ursachenanalyse & Architektur-Erkenntnisse

#### A. Die Ursache des Event-Loops (100% CPU & KNX Absturz)
* In `ChurchToolsHandlerFactory.java` war das Binding als openHAB `EventSubscriber` für folgende Event-Typen registriert:
  `ItemStateChangedEvent.TYPE`, `ItemStateEvent.TYPE`, `ItemCommandEvent.TYPE`.
* **Der fatale Zirkelbezug:**
  Sobald das Binding einen Befehl an openHAB sandte (`getCallback().postCommand(...)`), generierte openHAB ein `ItemCommandEvent`.
  Die Factory fing diesen *eigenen* Befehl wieder ab, leitete ihn an `processChannelState` weiter, rief `evaluateHeatingLogic()` auf, sendete erneut `postCommand` – **eine unendliche Schleife mit tausenden Befehlen pro Sekunde**.
  Das KNX-IP-Gateway erlitt einen Pufferüberlauf (Buffer Overflow) und trennte die Verbindung.

#### B. Unterscheidung zwischen Automatik-Heizen und Handbetrieb
* Ein Tastendruck am KNX-Wandtaster erzeugt ein **`ItemStateChangedEvent`** auf dem KNX-Item.
* Das Binding verwaltet intern den erwarteten Zustand (`expectedHvacMode`, `expectedActuatorTargetTemp`, `targetRelayState`).
* **Unterscheidung:**
  * Wenn die Automatik heizt (`targetRelayState == ON`) und die Rückmeldung `1` (Komfort) eintrifft, ist das der reguläre Ablauf -> **kein Handbetrieb**.
  * Wenn die Automatik im Ruhezustand ist (Relais OFF, Nachtmodus 3) und die Meldung `1` (Komfort) oder `2` (Standby) oder ein erhöhter Sollwert eintrifft, stammt dies vom **Wandtaster** -> **Handbetrieb für 6h aktivieren**.

#### C. Unterscheidung zwischen Widget-Klick und KNX-Bus
* Ein Klick im MainUI-Widget ruft `handleCommand(channelUID, command)` auf.
* Dies wird als `isExplicitCommand = true` markiert:
  * Manuelle Klicks im openHAB Widget greifen **immer**, unabhängig davon, ob die Checkbox "KNX Handbetrieb erlauben" aktiv ist.
  * Der neue Modus wird sofort im openHAB-Item bestätigt und an den KNX-Bus weitergeleitet.

#### D. Befehls-Echo & Unbedingte Neuberechnung (Der Vorfall am Abend des 10.11.2026)
* **Symptom:** openHAB-Log wurde mit hunderten `ItemCommandEvent` und `ItemStatePredictedEvent` überflutet:
  `Item 'Heizung_Seminar_Betriebsart' received command 3.0`
  `Item 'Heizung_Saal_HAVC_item' received command 3`
  `Item 'Heizung_Jugendraum' received command 1` usw., mehrfach pro Sekunde quer über alle Räume.
* **Ursachen:**
  1. In `RoomHeaterHandler.java` rief `processChannelState` bei `isExplicitCommand == true` unkonditioniert `getCallback().postCommand(...)` auf `CHANNEL_HVAC_MODE` auf. Bei jedem Klick oder jeder Rückkopplung an `handleCommand()` wurde derselbe Befehl wieder an openHAB zurückgepostet -> Ping-Pong-Schleife zwischen ThingManager und Handler.
  2. Am Ende von `processChannelState()` wurde unkonditioniert `evaluateHeatingLogic()` aufgerufen – selbst wenn sich der Eingangswert gar nicht geändert hatte oder es sich um Anzeige-Channels (`upcomingEvent1`, etc.) handelte.
  3. In `ChurchToolsHandlerFactory.java` wurden Items doppelt verarbeitet, wenn sie sowohl via `ItemChannelLinkRegistry` gebunden als auch in `knxHvacModeItem` konfiguriert waren.
* **Behebung:**
  1. Redundantes `postCommand` bei `isExplicitCommand` in `processChannelState` entfernt. Der openHAB ThingManager/Bus verteilt UI-Befehle bereits selbst.
  2. `evaluateHeatingLogic()` wird nur noch bei **tatsächlicher Wertänderung** relevanter Steuerkanäle (`currentTemp`, `targetTemp`, `summerMode`, `heatingEnabled`, `actuatorTargetTemp`, `hvacMode`) ausgeführt. Reine Anzeige-Kanäle lösen keine Berechnungen mehr aus.
  3. `ChurchToolsHandlerFactory` trackt verarbeitete Things pro Event (`handledThings`), sodass ein Handler pro Item-Statuswechsel nie mehrfach aufgerufen wird.
  4. Alle 14 Unit-Tests (inklusive Loop-Prüfung) erfolgreich.

---

### 5.3 Implementierte Lösungen

#### Datei: `src/main/java/org/openhab/binding/churchtoolsheating/internal/ChurchToolsHandlerFactory.java`
* Registrierung auf den EventBus auf **ausschließlich** `Collections.singleton(ItemStateChangedEvent.TYPE)` reduziert.
* `ItemCommandEvent` und `ItemStateEvent` vollständig entfernt. Eigene Befehle werden niemals abgefangen; der Event-Loop ist dauerhaft ausgeschlossen.
* Dynamische Anbindung an die openHAB `ItemChannelLinkRegistry`: Verknüpfte KNX-Items werden out-of-the-box ohne manuelle Rules oder Profile erkannt.

#### Datei: `src/main/java/org/openhab/binding/churchtoolsheating/internal/RoomHeaterHandler.java`
1. **Explizite vs. Externe Befehle (`isExplicitCommand`):**
   * `handleCommand`: Übergibt `isExplicitCommand = true` (Widget / Rule / REST-API).
   * `receive` / `onItemNameStateChanged`: Übergibt `isExplicitCommand = false` (KNX-Bus).
2. **Sollwert-Handbetrieb (`CHANNEL_ACTUATOR_TARGET_TEMP`):**
   * Löst Handbetrieb nur aus, wenn die Automatik im Ruhezustand ist (`targetRelayState == OFF`) und die Temperatur über `offTemperature + 0.4 °C` gedreht wird.
   * Wird die Temperatur auf oder unter `offTemperature` (z. B. 12 °C oder 17 °C) abgesenkt, wird der Handbetrieb sofort beendet und das Relais ausgeschaltet.
3. **HVAC-Modus-Handbetrieb (`CHANNEL_HVAC_MODE`):**
   * **Außerhalb eines Termins (`targetRelayState == OFF`):**
     * Modus 1 (Komfort) oder 2 (Standby) aktiviert 6 Stunden Handbetrieb (`manualOverrideUntil`), schaltet Relais `ON`.
     * Modus 3 (Nacht) oder 4 (Frost) löscht `manualOverrideUntil` und schaltet Relais `OFF`.
   * **Während eines aktiven Termins (`targetRelayState == ON`):**
     * Modus 3 (Nacht) oder 4 (Frost) aktiviert einen **manuellen AUS-Handbetrieb** für 6 Stunden: Relais bleibt `OFF`, Modus bleibt `Nacht (3)`, die Automatik wird gesperrt und schaltet nicht mehr sofort wieder auf Komfort zurück (kein Hin- und Herspringen!).
     * Modus 1 (Komfort) beendet den AUS-Handbetrieb (`manualOverrideUntil = null`) und nimmt das normale Heizen für den Termin wieder auf.
   * Bei regulärem Heizbeginn der Automatik (`manualOverrideUntil == null && targetRelayState == ON && mode == 1`) wird kein Handbetrieb ausgelöst.
4. **Timeout-Rückkehr:**
   * Nach Ablauf der 6 Stunden kehrt der Raum automatisch zum regulären Zeitplan zurück.
5. **Kein Eingriff beim Deaktivieren der Heizautomatik (Hands-off):**
   * Das frühere `justDisabled`-Verhalten, das beim Ausschalten der Automatik einmalig Relais und HVAC-Modus zwangsweise auf Nacht (3) gesetzt hat, wurde vollständig entfernt.
   * Wird `heatingEnabled` auf `OFF` geschaltet, fasst das Binding den KNX-Bus nicht mehr an – der aktuelle Modus bleibt exakt so stehen, wie er ist.

#### Datei: `src/main/resources/OH-INF/thing/thing-types.xml`
* `enableExternalManualMode`: Checkbox "KNX Handbetrieb erlauben" (Default: `true`).
* `externalManualModeDuration`: Dauer in Stunden (Default: `6`).
* Optionale direkte Item-Zuordnung: `knxHvacModeItem`, `knxTargetTempItem`, `knxCurrentTempItem`.

### 5.5 Bidirektionale Steuerung konfigurierter KNX-Items (16. November 2026)

* **Symptom:**
  Im Elternkindraum startete das Vorheizen für einen Termin (`Status Relais: Ein (Heizt)`, `Sollwert Vorlauf: 21,5 °C`), aber auf dem KNX-Bus blieb der Aktor auf `Nacht` und `12,0 °C` stehen. Bei manuellem Klick auf die Widget-Buttons schaltete er sofort um. Der Saal funktionierte einwandfrei.
* **Ursachenanalyse:**
  1. Im Saal war das KNX-Item direkt mit dem openHAB-Channel `hvacMode` des Raum-Things verknüpft -> `callback.postCommand` erreichte den KNX-Bus.
  2. Im Elternkindraum waren die KNX-Items in den Thing-Konfigurationsfeldern `knxHvacModeItem` (`EK-Heizung-Betriebsart`) und `knxTargetTempItem` (`Temperatur EK soll`) eingetragen, aber **nicht** mit den Thing-Channels verlinkt.
  3. Das Binding lauschte bisher nur auf diese Items (`onItemNameStateChanged`), sendete bei Heizbeginn aber **keine Befehle** an sie hinaus.
* **Implementierte Lösung:**
  1. `EventPublisher` wird per OSGi Declarative Services in `ChurchToolsHandlerFactory` injiziert und an die `RoomHeaterHandler` übergeben.
  2. In `updateHvacMode` und `updateActuatorTargetTemp` prüft das Binding nun, ob `knxHvacModeItem` bzw. `knxTargetTempItem` konfiguriert sind. Falls das Item nicht bereits mit dem entsprechenden Channel verknüpft ist, sendet das Binding den Schaltbefehl (`Komfort = 1` / `Nacht = 3`) und die Solltemperatur (`21,5 °C` / `12,0 °C`) per `EventPublisher.post(ItemEventFactory.createCommandEvent(...))` **direkt an das KNX-Item**!
  3. Zusätzliche Absicherung: Bei `newActuatorTemp <= offTemp` wird nur dann ein manueller AUS-Handbetrieb ausgelöst, wenn die Solltemperatur zuvor tatsächlich im Heizbetrieb war (`currentExpected > offTemp + 0.4`).
  4. Alle 21 Unit-Tests (inklusive Direct-KNX-Item-Befehlstest, Startup-Sync-Test, Frost/Nacht-FlipFlop-Test, Self-Echo-Filter-Test, EarlyStop-Test und Setpoint-1Grad-Test) erfolgreich.
  5. **Fix gegen sofortiges Rücksetzen des Nacht-Handbetriebs:** Beim Umschalten auf Nacht während eines Termins bestätigte der KNX-Aktor seine Absenktemperatur (12 °C). Die Abfrage in `CHANNEL_ACTUATOR_TARGET_TEMP` hatte den gerade aktivierten 4h/6h-Handbetrieb 18 ms später fälschlich als "Temperaturabsenkung beendet Handbetrieb" interpretiert und gelöscht. Dies ist nun strikt auf `targetRelayState == OFF && currentExpected > (offTemp + 1.0)` begrenzt – der Nacht-Handbetrieb während Terminen bleibt damit felsenfest aktiv!
  6. **Automatisches Einlesen persistierter Item-Werte nach openHAB-Neustart (`syncInputParametersFromItems`):** Über `ItemChannelLinkRegistry` und `ItemRegistry` liest das Binding die aktuellen/persistierten Werte für `targetTemperature` (`Sollwert Vorlauf`, z. B. 21,5 °C), `currentTemperature` (`Ist-Temperatur`, z. B. 12,8 °C), `heatingEnabled` und `summerMode` direkt aus den openHAB-Items aus, ohne darauf warten zu müssen, dass ein Slider oder Sensor nach dem Neustart manuell bewegt wird.
  7. **Fix gegen Nacht (3) / Frost (4) Flip-Flop (17.11.2026):** Wenn ein Raum im Ruhebetrieb (`targetRelayState == OFF`) manuell auf **Frost (4)** geschaltet wurde, während `offHvacMode = 3` (Nacht) konfiguriert war, löschte das Binding `manualOverrideUntil` und versuchte in derselben Millisekunde über `evaluateHeatingLogic()` wieder `3` (Nacht) zu erzwingen, was auf dem KNX-Bus zu einem Endlos-Ping-Pong zwischen `3` und `4` führte. Nun akzeptiert `evaluateHeatingLogic()` im Ruhebetrieb sowohl `3` (Nacht) als auch `4` (Frost) als gültigen Aus-Zustand (`expectedHvacMode == 3 || expectedHvacMode == 4`), ohne dagegenzusteuern.
  8. **Fix gegen Jugendraum-Echo-Ping-Pong & hängengebliebenes Vorheiz-Banner (18.11.2026):**
     - `ChurchToolsHandlerFactory.receive()` ignoriert nun alle `ItemStateChangedEvent`s, deren `event.getSource()` vom Binding selbst stammt (`churchtoolsheating`).
     - `CHANNEL_MANUAL_OVERRIDE_UNTIL` löscht den Handbetrieb nur noch bei echten expliziten Befehlen (`isExplicitCommand == true`), niemals mehr durch eigene `ItemStateChangedEvent (to UNDEF)`-Echos vom EventBus.
     - `expectedHvacMode` und `expectedActuatorTargetTemp` werden sofort vor dem Absenden von Folgebefehlen aktualisiert.
     - `relayState` startet mit `null` statt `OnOffType.OFF`, sodass beim ersten Durchlauf nach einem Neustart oder JAR-Update garantiert `heatingRelay = OFF` und `actualHeatingStart = UNDEF` an openHAB gesendet werden (verhindert ein hängengebliebenes grünes „Vorheizen aktiv seit ...“-Banner).
  9. **Energiespar-Option: Vorzeitiges Abschalten vor Terminende (`earlyStopMinutes`, 19.11.2026):**
     - Neues Einstellungsfeld `Vorzeitiges Abschalten vor Terminende (Minuten)` (`earlyStopMinutes`, 0–240 Minuten, Standard `0`) in `thing-types.xml` und `RoomHeaterHandler.java`.
     - Schaltet die Heizung (Relais `OFF`, HVAC-Modus `offHvacMode`, Sollwert `offTemperature`) bereits $X$ Minuten vor dem regulären Terminende ab, während der Termin selbst noch bis zum tatsächlichen Ende in der Terminliste angezeigt wird.
  10. **Sollwert-Änderung (> 1.0 °C) ohne Betriebsart-Umschaltung (21.11.2026):**
     - Eine Änderung von `CHANNEL_ACTUATOR_TARGET_TEMP` (Aktor-Sollwert KNX) ändert **niemals** mehr die Betriebsart (`hvacMode`), damit der KNX-Taster (MDT / Z41) nicht seinen internen Komfort-Preset über den neuen Sollwert schreibt.
     - Erst bei einer Abweichung von **mehr als `1.0 °C`** (`Math.abs(newActuatorTemp - currentExpected) > 1.0`) wird der Handbetrieb (`manualOverrideUntil`) für die eingestellten Stunden aktiviert (kleine Änderungen wie `10.0 -> 10.5 °C` lösen keinen Handbetrieb aus). Nach Ablauf des Handbetriebs wird der Sollwert automatisch wieder auf den Standardwert zurückgesetzt.
  11. **Halte-Logik für das Vorheizen (Preheating Latch, 22.11.2026):**
     - Sobald das Vorheizen für einen Termin gestartet ist (`targetRelayState == ON`), werden `latchedHeatingEventStart` und `latchedVorlaufZeit` für diesen Termin festgehalten.
     - Steigt während des Aufheizens die Raumtemperatur (`currentTemp`), verschiebt sich `vorlaufZeit` nicht mehr nachträglich in die Zukunft und unterbricht das Vorheizen nicht mehr zwischendurch.
  12. **Intelligentes Abschalten beim Deaktivieren der Heizautomatik (`Option C`, 27.11.2026):**
     - Wird `Heizautomatik` (`heatingEnabled`) auf `OFF` (oder `Sommerbetrieb` auf `ON`) geschaltet, geht das CT-Relais (`heatingRelay = OFF`) und das grüne Heizphasen-Banner (`actualHeatingStart = UNDEF`) immer sofort aus.
     - Befand sich der Raum zum Zeitpunkt des Abschaltens im **automatischen Termin-Heizbetrieb** (`manualOverrideUntil == null`), wird die Heizung zusätzlich **einmalig auf dem KNX-Bus abgeschaltet** (`offHvacMode` & `offTemperature`).
     - Befand sich der Raum hingegen im **Handbetrieb** (`manualOverrideUntil != null`) oder im Ruhebetrieb, wird nur die Automatik samt Banner deaktiviert und der **KNX-Bus bleibt unberührt**.
     - Zudem überschreibt `syncInputParametersFromItems()` bereits empfangene Live-Zustände (`heatingEnabledReceived`, `summerModeReceived`, etc.) nicht mehr mit verzögerten ItemRegistry-Werten.
  13. **Vorlaufzeiten in Minuten/HH:MM & globales Ignore-Keyword `#keineheizung` (13.12.2026):**
     - `vorlauf1–4` akzeptieren nun neben Dezimalstunden (`1.0`, `2.5`) auch `HH:MM` (`0:15`, `1:30`) und Minuten-Angaben (`20m`, `45 min`) – 100 % abwärtskompatibel zu bestehenden Raum-Things.
     - Neues globales Bridge-Feld `ignoreKeyword` (Standard: `#keineheizung`): Enthält Titel, Untertitel oder Beschreibung (`note`/`description`) einer ChurchTools-Buchung dieses Keyword (Groß-/Kleinschreibung egal), wird der Termin komplett ignoriert (weder geheizt noch in openHAB angezeigt).
  14. **openHAB Add-ons Fork & Upstream-Qualitätsstandards (25.12.2026):**
     - Binding im `itseogo/openhab-addons` Fork (`C:\Users\jkid\Documents\openhab-addons`, Branch `churchtoolsheating-binding`, Commit `96c4a491`, openHAB `5.4.0-SNAPSHOT`) integriert (`bundles/org.openhab.binding.churchtoolsheating`, `bundles/pom.xml`, `bom/openhab-addons/pom.xml`, `CODEOWNERS`).
     - Alle Java-Klassen mit EPL-2.0-Lizenzheader, `@author`, `@NonNullByDefault` / `@Nullable`, Spotless-Formatierung und sauberer Fehlerbehandlung (`IOException` statt `RuntimeException`, `.equals()` statt `==`) auf openHAB-Upstream-Niveau gebracht.
     - Voller openHAB-Build inkl. `markdownlint`, `spotless`, Eclipse JDT Null-Analyse, 28 Unit-Tests, `xml:validate`, Static Analysis Tool (Checkstyle/PMD/SpotBugs: 0 Fehler, 0 Warnungen), `karaf:verify` und 10 s HTTP-Connect/Read-Timeouts + `conn.disconnect()` erfolgreich. Code-Stand inkl. englischer `thing-types.xml` + `OH-INF/i18n/churchtoolsheating.properties` & `churchtoolsheating_de.properties` zurück in das Standalone-Repo synchronisiert.

---

## 6. Wichtige Wiederherstellungspunkte (Git Recovery Points)

Falls in künftigen Chat-Verläufen ein bestimmter Stand wiederhergestellt werden soll:

| Commit | Beschreibung | Zustand |
|---|---|---|
| **Aktuell (HEAD)** | **openHAB 5.2.3-SNAPSHOT (25.12.2026):** Synchronisiert mit `openhab-addons` Fork (`churchtoolsheating-binding`, `96c4a491`): EPL-2.0-Header, `@NonNullByDefault`/`@Nullable`, Spotless, SAT-konform (0 Fehler/0 Warnungen), 28 Unit-Tests. | **Empfohlen / Produktiv** |
| `7b17ec1` | Stand vom 13.12.2026 mit Minuten-Vorlauf (`HH:MM`/`20m`) und `#keineheizung`. | Stabil, vor openHAB-Upstream-Angleichung. |
| `40779b2` | Stand vom 27.11.2026 mit Option-C Abschaltlogik. | Stabil, vor Minuten-Vorlauf & `#keineheizung`. |
| `bb615ca` | Stand vom 22.11.2026 mit Preheating-Latch und aktualisierter README. | Stabil, vor Option-C Abschaltlogik. |
| `676ab66` | Stand vom 21.11.2026 mit Sollwert-Handbetrieb ab `> 1.0 °C` ohne Betriebsart-Änderung. | Stabil, vor Preheating-Latch. |
| `e347e2a` | Stand vom 19.11.2026 mit `earlyStopMinutes`. | Stabil, vor 1.0 °C Sollwert-Entkopplung. |
| `5efdf91` | Stand vom 18.11.2026 mit Jugendraum-Echo-Fix und Banner-Reset. | Stabil, vor `earlyStopMinutes`. |
| `3270f36` | Version-Bump auf openHAB 5.2.3-SNAPSHOT (17.11.2026). | Stabil, vor Jugendraum-Echo-Fix. |
| `a02ad3c` | Stand 5.2.1-SNAPSHOT mit Nacht/Frost-Flip-Flop-Fix (17.11.2026). | Stabil. |
| `c6aebb5` | Stand vom 16.11.2026 mit Startup-Sync und Direct-KNX-Item-Support. | Stabil, vor Frost/Nacht-Flip-Flop-Fix. |
| `a22c4c3` | Fix gegen sofortiges Löschen des Nacht-Handbetriebs durch 12 °C-Sollwert-Rückmeldung während aktivem Termin. | Stabil, ohne Startup-Item-Sync. |
| `27353ed` | Bidirektionale Steuerung für `knxHvacModeItem` und `knxTargetTempItem` via `EventPublisher`. | Stabil, aber 12 °C-Echo löschte Nacht-Override. |
| `27a4357` | Command-Storm-Loop behoben (`postCommand`-Echo entfernt, bedarfsgesteuerte Neuberechnung, Factory-Deduplizierung). | Stabil, vor direkter KNX-Item-Sendung. |
| `e166536` | Stand mit Loop-Fix und EventSubscriber-Bereinigung (10.11.2026). | Stabil, aber Nacht während Termin setzte Override noch zurück. |
| `dd5dbbe` | Stand vom 10.11.2026 morgens (vor dem Loop-Fix). | Stabil, aber noch ohne die Widget-Entkopplung. |
| `1b46a3a` | Stand vor Einführung des EventSubscribers. | Rein kanalbasiert ohne direkte EventBus-Lauschung. |

### Build-Befehl zur Wiederherstellung:
```powershell
& "C:\Users\jkid\.m2\wrapper\dists\apache-maven-3.9.16\0daed3be3ebd1c706f0e69e8b07c6b73f5cc4ea3dfce72a8d0ec2e849ca2ddb0\bin\mvn.cmd" clean package -DskipTests
```
Artefakt: `target/org.openhab.binding.churchtoolsheating-5.2.3-SNAPSHOT.jar`


