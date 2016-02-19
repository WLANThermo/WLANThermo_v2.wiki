# Changelog 0.0.2-0
* Jetzt mit Alarmfunktion über PHP-Script einstellbar.

# Changelog 0.0.3-0
* Add: Alarme für Minimaltemperatur
* Add: Email bei Alarm

# Changelog 0.0.3-1
* Add: Bei Alarm kommt jetzt im Browser ein Alarmton
  *         HTML5 Support erforderlich
  *         (funzt nicht mit Google Chrome auf dem Handy)
  *         getestet mit Firefox 19.0, IE10, Safari
* Add: Auth_Modul aktiviert bei lighttpd für  Verzeichnis ./control
  *         Passwort für Benutzer wlanthermo wird bei der Installation erzeugt.
* Fix: Verlagerung der Alarmeinstellungen in den geschützen Bereich ./control

# Changelog 0.0.4-0
*   Add: KTYPE-Sensor
*   Add: LCD-Support 20x4
*   Fix: Fehler Doku behoben

# Changelog 0.1.0-1
*   Neue GUI von Florian Riedl, Neuer Service plot

# Changelog 0.1.0-2
*   Bugfix bei der Anzeige der Backendversion
*   Verlagerung der Konfiguration nach /var/www/conf
*   Erweiterung der Konfigurationsdatei um einen neuen Boolean-Parameter 'write_new_log_on_restart'
*   Lege Backup der alten Konfiguration bei der Installation an

# Changelog 0.1.0-3
*   Aufnahme des Watchdog von Joe16

# Changelog 0.1.0-3a
*   Bugfix: Erzeugung falscher Kopfzeile in der csv behoben. index.html entfernt.

# Changelog 0.1.1-0beta
*   Add: Komplett überarbeitetes UI, Shutdown möglich, mehr Konfigurationsmöglichkeiten Plot,
*   Add:Watchdog stark erweitert (Shutdown, Plotterdienst, NewLog, LCD-Schnittstelle uvm.)
*   Bugfix: Inkonsistenz bei Alarmwerten intern/Webinterface behoben.
*   Add: Doku angepasst.

# Changelog 1.0.0-0
*   Add: Komplett neue Engine, Neues UI, LCD-Modul ausgelagert, Pitmaster-Funktion, WLAN-Konfiguration
*   Add: Webcam Funktionalitaet
*   Change: Plott wird nur erzeugt, wenn UI aufgeschaltet,
*   Add: Doku angepasst.

# Changelog 2.0.0-0
*   Backend: 2.0.0-0 Frontend: 1.1.3-0
*   Add: Hardware Version 2, Shutdown/Reboot, Plotfunktion erweitert, RaspiCam Funtionalitaet
*   Add: WhatsApp Unterstuetzung
*   Change: Viele Verbesserungen
*   Add: Doku ausgelagert auf wlanthermo.com.

# Changelog 2.0.0-1
*   Backend: 2.0.0-1 Frontend: 1.1.3-0
*   FIX: Behebung der 5-fachen Temperaturlogs
*   FIX: Überflüssige Dateizugriffe beseitigt
*   ADD: Ergänze Kanalnamen in den Alarmmeldungen

# Changelog 2.0.0-2 Update Beta
*   Backend: 2.0.0-2 Frontend 2.0.2-0
*   ADD: Anzeige der IP-Adresse im LCD beim Starten
*   ADD: Neuer Sensor FANTAST_NEU
*   ADD: Unterstuetzung Hardware V3 - unterschiedliche servod fuer Luefter und Servo
*   ADD: Update Funktion Beta mit Paket von a-thinnes.de

# Changelog 2.0.2-3 Frontend 2.0.2-3
*   FIX: Synchronisierung der Versionen Paket - Backend - Frontend
*   ADD: Alle Funktionen der Beta
*   ADD: GUI 2.0.2-3
*   FIX: Lüfter laeuft nach boot durch bei V3
*   FIX: Fehlerbehandlung bei misslungenem Update-Download

# Changelog 2.0.2-5
*   ADD: Thermologs in MB
*   FIX: Updatebenachrichtigungen

# Changelog 2.0.2-6
*   FIX: Pitmasterfunktion bring Raspberry Pi2 zum Absturz. Neue servod.
*   FIX: Kleiner Fehler im GUI

# Changelog 2.0.2-7
*   FIX: Fehler beim ersten Aufruf GUI
*   FIX: Fehler im Updatescript
*   ADD: Update-URL konfigurierbar

# Changelog 2.0.2-8
*   FIX: Fehler im Update-Script beseitigt
*   FIX: K-Type wird wieder unterstuetzt
*   ADD: PT-100 und PT1000 wird unterstuetzt

# Changelog 2.1.0-0
*  ADD: Median Filter zur Beseitigung von Störungen der Temp-Fuehler
*  ADD: Echter PID-Regler eingebaut. Danke an Haeuslebauer und a.schaefer85!
*  FIX: Messwertschwankungen aufgrund von Timimgproblemen insbesondere beim Pi 2 behoben. Danke an Pest für die Aenderung!
*  FIX: Zwei Fehler in wlt_2_lcd_204.py behoben.
  *       IP-Adresse wurde nicht angezeigt bei deutscher Lokalisierung
*  FIX: In der wlanthermo.conf war Kanal 8 nicht mit 47k-Widerstand konfiguriert

# Changelog 2.1.0-1
*  FIX: Timimgkorrektur fuer LCD zur Beseitigung sporadisch auftauchender kryptischer Zeichen in der ersten Zeile
*  FIX: Fuenffach Logs behoben

# Changelog 2.1.0-2
*  FIX: Zeitweise Anzeige 0,1 bei unbelegtem Kanal

# Changelog 2.1.0-3
*  FIX: Nach Softwareupdate Alarm, obwohl keine Warntemperatur ueber/unterschritten

# Changelog 2.1.0-4
*  FIX: Erzeuge temperaturen.csv fuer Alarme aus der conf beim Start.

# Changelog 2.1.0-5
*  FIX: Generiere Versionsnummer im Display aus header.php und nicht aus conf.

# Changelog 2.1.0-6
*  FIX: compy startet nicht bei Neuinstallation, Display bleibt bei IP-Adresse hängen

# Changelog 2.3.0-0
*  ADD : Nextion Display
*  FIX: Pitmaster
*  FIX: Diverse GUI Teile
*  ADD: Jessie kompatibel
*  ADD: Pitmaster IO mit PWM
*  ADD: Pitmaster 25kHz PWM-Lüfter
*  ADD: Pitmaster Plot
*  ADD: pigpiod zum Paket hinzugefügt
*  CHANGE: Pitmaster IO-Ansteuerung auf pigpiod geändert
*  CHANGE: Austauschdateien werden nicht mehr direkt geschrieben

# Changelog 2.3.0-1
*  FIX: Fehler im Update Script behoben (GUI)

# Changelog 2.3.0-3
*  FIX: Pitmaster beim Neustart
*  FIX: Herunterfahren über Display
*  ADD: Alarm quittieren über das Display
*  ADD: Nextion Display über Terminal flashen möglich
*  ADD: Nextion V0.7 überarbeitet auf Alarm quittieren + neue Sondereichen bei der Password eingabe mit Shift

# Changelog 2.3.1-0
* FIX: Shutdown des Displays beim herunterfahren über WebGUI
* FIX: Hinzufügen mehrerer WLANs über das Display
* FIX: Nextion v0.9 RAM-Bedarf verbessert
* FIX: Nextion v0.9 Tastaturen angepasst
* FIX: Nextion v0.9 Shutdown gefixt
* ADD: Refresh der WebGUI-Werte beim ändern über das Display
* CHANGE: Nextion v0.9 Neue Symbole für Temp min/max