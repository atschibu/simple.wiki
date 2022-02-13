# Komplette lamp installation auf docker container.
Anleitung ist für Nico, 
- .tar Verzeichnis mit Dateien entpacken
- Achtung die Dateien in dr-zeitler musste ich erst sudo chmod 777 *.*, sonst keine Übertragung
- docker image aus .gzip laden, wo speichere ich die Datei? Wie gross ist sie?
- docker installation aus repository geht auch
- eigentlich muss nur die hauptseite geringfügig geändert werden, dafür brauche ich kein lamp.
  Warum kommt der ganze html-code in eine einzige zeile?
- wenn der html code übersichtlich wäre, könnte Nioo leicht eine Urlaubsanzeige einfügen und auf den Server hochladen.
- habe ad hoc geniale Lösung gefunden. mit <!--......-->
- docker container aus dockerfile selbst generieren,
- Krankheits- Urlaubsanzeige erstellen und auf Server hochladen,
Ich mach es jetzt selbst von Anfang an auf beamer neu. Möglichst alle Schritte dokumentieren.

1. Installation von docker
docker läuft doch auf dem Mac, oder?
By default, APT doesn’t use HTTPS. Install the following packages that will allow APT to use a repository over HTTPS.
sudo apt-get install \
apt-transport-https \
ca-certificates \
curl \
gnupg-agent \
software-properties-common

For enabling the Docker repo, the official Docker key is important. Time to add the official GPG key of Docker into the APT keyring.
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
Even after the successful addition of the key, it’s safe to verify the key. Run the following command –
sudo apt-key fingerprint 0EBFCD88
-- In the case of Docker, there are 3 different repositories – “stable” (recommended for everyone), “nightly” or “test”. Let’s configure the “stable” repo.
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu
focal stable"

lsb_release -a -> una   es geht aber um die Paketquellen, die sind von focal <https://linuxmint.com/download_all.php>

sudo apt update nochmal
sudo apt install docker-ce docker-ce-cli containerd.io

newgrp docker
sudo usermod -aG docker $USER

docker auf anderem Linux aus Paketquellen installiert, ganz einfach -> nächstes Mal.
Nach dem starten des Containers (docker load < gzip) IST automatisch die Datenbank eingerichtet. Wieso eigentlich?
