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
```
Diese Codezeilen überprüfen, ob der Hostname, der aus der Konfigurationsdatei oder dem Argument extrahiert wurde, von Check_MK überwacht wird. Die Ausgabe der Livestatus-Abfrage wird in der Variablen $result gespeichert. Das Kommando grep sucht in dieser Ausgabe nach dem Hostnamen und gibt 0 zurück, wenn der Hostname gefunden wurde, und 1, wenn nicht.


## Die Lösung in Python:


```python
#!/usr/bin/env python

import json, os, socket, subprocess

#Überprüfen, ob der Prozess "cmc" läuft
try:
    subprocess.check_output(["pgrep", "cmc"])
    cmc_running = True

except subprocess.CalledProcessError:
    cmc_running = False

```
Dieser Befehl führt einen Shell-Befehl aus, der alle Prozess-IDs von Prozessen zurückgibt, die den String "cmc" im Namen haben. Das pgrep-Kommando wird hierbei verwendet, um nach Prozessen zu suchen, die auf einem Linux-System ausgeführt werden. Wenn der Prozess mit dem Namen "cmc" läuft, wird eine Prozess-ID zurückgegeben, andernfalls wird eine Fehlermeldung ausgegeben.

```python
#Wenn der Prozess "cmc" läuft, den überwachten Host abrufen:
if cmc_running:
    # Für eine lokale Site: Dateipfad zum Socket
    address = "%s/tmp/run/live" % os.getenv("OMD_ROOT")
    # Für lokale/remote Sites: TCP-Adresse/Port für Livestatus-Socket
    #address = ("localhost", 6557)
```
Diese Zeile legt die Adresse des Livestatus-Sockets fest, an den das Skript sich verbinden soll. Die Adresse wird aus der Umgebungsvariable "OMD_ROOT" ausgelesen und an "/tmp/run/live" angehängt.

```python
    # Verbindung zu Livestatus herstellen
    family = socket.AF_INET if type(address) == tuple else socket.AF_UNIX
    sock = socket.socket(family, socket.SOCK_STREAM)
    sock.connect(address)
```
Hier wird die Familie des Sockets festgelegt: Entweder AF_INET für einen TCP-Socket oder AF_UNIX für einen UNIX-Socket.
Es wird eine Socket-Verbindung zur Livestatus-Adresse aufgebaut.
```python
    # Unsere Anfrage senden und Livestatus wissen lassen, dass wir fertig sind
    sock.sendall("GET hosts\nColumns: name\nFilter: state = 0\nOutputFormat: json\n")
    sock.shutdown(socket.SHUT_WR)
```
Hier wird ein GET-Befehl an den Livestatus-Server gesendet, der den aktuellen Status abruft und als JSON formatiert ausgibt. Anschließend wird die Schreibseite des Sockets geschlossen.
```python
    # Die Antwort als JSON-String empfangen
    chunks = []
    while len(chunks) == 0 or chunks[-1] != "":
        chunks.append(sock.recv(4096))
    sock.close()
    reply = "".join(chunks)
```
Hier wird die Antwort des Servers empfangen, die möglicherweise in mehreren Teilen (Chunks) ankommt. Die Chunks werden in eine Liste gespeichert, bis das Ende der Antwort erreicht ist. Dann wird der Socket geschlossen und die einzelnen Chunks werden zu einem String zusammengefügt.
```python
    # Die geparste Antwort ausgeben
    hostnames = json.loads(reply)
    if len(hostnames) > 0:
        monitored_host = hostnames[0]["name"]
    else:
        monitored_host = "unknown"
else:
    monitored_host = "cmc is not running"
```
Hier wird die Antwort von Livestatus als JSON interpretiert 
Sowie Überprüft wie viele Host von Livestatus überwacht werden
```python
# Ausgabe des Ergebnisses
print("cmc status: %s" % ("running" if cmc_running else "not running"))
print("monitored host: %s" % monitored_host)
```
Zum Schluss noch eine Abschließende Ausgabe zur Übersicht


