## Aufgabenstellung:
1. Prüfen ob ein Prozess "cmc" Prozess läuft. 
2. Als User dieses Prozesses soll dann Überprüft werden ob ein Hostname überwacht wird - per Livestatus. 
3. Das Skript so aufbauen, dass später auch andere Hostnamen geprüft werden können z.B. über Configdatei.

## Die Lösung in Bash:

```bash
#!/bin/bash

# Check if cmc process is running
if pgrep cmc >/dev/null 2>&1 ; then
    echo "cmc process is running"
else
    echo "cmc process is not running"
    exit 1
fi

# Check if config file exists
if [ ! -f config.txt ]; then
    echo "Config file not found"
    exit 1
fi

# Loop over hostnames in config file and check if they are monitored
while read -r HOSTNAME || [[ -n "$HOSTNAME" ]]; do
    # Query Livestatus for host info
    LIVESTATUS_SOCKET="/var/lib/check_mk/live"
    LIVESTATUS_QUERY="GET hosts\nFilter: name = $HOSTNAME\nLimit: 1\nColumns: name\nOutputFormat: json\n"
    HOST_OUTPUT=$(echo -e "$LIVESTATUS_QUERY" | unixcat "$LIVESTATUS_SOCKET" | sed '1,1d')
    
    # Check if host is being monitored
    if [ "$HOST_OUTPUT" == "[]" ]; then
        echo "$HOSTNAME is not being monitored"
    else
        echo "$HOSTNAME is being monitored"
    fi
done < config.txt

```



Erklärung:
```bash
#!/bin/bash

# Prüfen, ob der cmc-Prozess läuft

if pgrep cmc >/dev/null 2>&1; then
    echo "cmc process is running"
else
    echo "cmc process is not running"
    exit 1
fi
```
Der Bash-Code prüft, ob der Prozess "cmc" läuft, indem er mit dem Befehl pgrep cmc alle Prozesse sucht, die "cmc" im Namen haben. Mit >/dev/null 2>&1 wird die Standardausgabe (stdout) und die Fehlerausgabe (stderr) von pgrep umgeleitet, so dass sie nicht in der Konsole ausgegeben wird.

Wieso habe ich das gemacht: Dadurch wird das Skript bei einem fehlenden Prozess "cmc" nicht mit einer Fehlermeldung belastet.

```bash
# Prüfen, ob die Konfigurationsdatei existiert
if [ ! -f config.txt ]; then
    echo "Config file not found"
    exit 1
fi
```
Die Bedingung prüft, ob die Datei config.txt im aktuellen Verzeichnis existiert. Wenn die Datei nicht existiert, gibt der Code die Meldung "Config file not found" aus und beendet das Skript mit dem Exit-Code 1, was bedeutet, dass ein Fehler aufgetreten ist. Das heißt, wenn die Datei config.txt nicht vorhanden ist, kann das Skript nicht ausgeführt werden, da es den Namen des Hosts nicht auslesen kann

```bash
# Schleife über die Hostnamen in der Konfigurationsdatei und prüfen, ob sie überwacht werden
while read -r HOSTNAME || [[ -n "$HOSTNAME" ]]; do
    # Abfrage von Livestatus für Host-Informationen
    LIVESTATUS_SOCKET="/var/lib/check_mk/live"
    LIVESTATUS_QUERY="GET hosts\nFilter: name = $HOSTNAME\nLimit: 1\nColumns: name\nOutputFormat: json\n"
    HOST_OUTPUT=$(echo -e "$LIVESTATUS_QUERY" | unixcat "$LIVESTATUS_SOCKET" | sed '1,1d')
```
die Bedingung liest eine Zeile aus der Konfigurationsdatei und speichert den Hostnamen in der Variablen $HOSTNAME. Wenn keine weiteren Zeilen in der Konfigurationsdatei vorhanden sind, wird die Schleife beendet. || [[ -n "$HOSTNAME" ]] stellt sicher, dass die Schleife auch dann weiterläuft, wenn die letzte Zeile der Konfigurationsdatei keine neue Zeile enthält.

Die Variable LIVESTATUS_SOCKET speichert den Pfad des Livestatus-Sockets

Die Variable LIVESTATUS_QUERY speichert die Livestatus-Abfrage in der Variablen $LIVESTATUS_QUERY. Dabei wird der aktuelle Hostname in die Abfrage eingefügt.

HOST_OUTPUT= führt die Livestatus-Abfrage aus und speichert das Ergebnis in der Variablen $HOST_OUTPUT. Dabei wird die Abfrage an unixcat übergeben, dass die Verbindung zum Livestatus-Socket herstellt. sed '1,1d' entfernt die erste Zeile des Ergebnisses, die den Abfragetyp enthält.
Das Ergebnis der Abfrage kann nun weiterverarbeitet werden, um festzustellen, ob der Host überwacht wird.

```bash
# Prüfen, ob der Host überwacht wird
if echo "$result" | grep -q "$HOSTNAME"; then
    echo "$HOSTNAME is being monitored"
else
    echo "$HOSTNAME is not being monitored"
    exit 1
fi
done < config.txt
```
Dieser Codeblock überprüft, ob der aktuelle Hostname, der in der Variable HOSTNAME gespeichert ist, von Check_MK überwacht wird.
Die Ausgabe von Check_MK wird in der Variablen result gespeichert. Der Befehl grep sucht nach dem Hostnamen in der Ausgabe. Wenn der Hostname in der Ausgabe gefunden wird, wird die Meldung ausgegeben, dass der Hostname überwacht wird. 




















