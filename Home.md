# Komplette lamp installation auf docker container.
Anleitung ist für Nico, 
- .tar Verzeichnis mit Dateien entpacken
- Achtung die Dateien in dr-zeitler musste ich erst sudo chmod 777 *.*, sonst keine Übertragung
- docker image aus .gzip laden, wo speichere ich die Datei? Wie gross ist sie?
- eigentlich muss nur die hauptseite geringfügig geändert werden, dafür brauche ich kein lamp.
  Warum kommt der ganze html-code in eine einzige zeile?
- wenn der html code übersichtlich wäre, könnte Nioo leicht eine Urlaubsanzeige einfügen und auf den Server hochladen.
- habe ad hoc geniale Lösung gefunden. mit <!--......-->

sudo usermod -aG docker $USER
vorher aber eigentlich Create the docker group. sudo groupadd docker


docker auf anderem Linux aus Paketquellen installiert, ganz einfach -> nächstes Mal.
Nach dem starten des Containers (docker load < gzip) IST automatisch die Datenbank eingerichtet. Wieso eigentlich?
