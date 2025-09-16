# Docker Basics — Kurzbeschreibungen der Images

Kurze, prägnante Beschreibungen der in diesem Projekt verwendeten Docker-Images.

## Pi-hole
**Image:** `pihole/pihole`  
**Kurzbeschreibung:** DNS- und Werbeblocker auf Netzwerkebene. Filtert Werbung/Tracker für alle Clients im LAN. Typische Ports: `53` (DNS), `80` (Web-UI). Persistente Daten in Volumes für `/etc/pihole` und `/etc/dnsmasq.d`.

## Portainer
**Image:** `portainer/portainer-ce`  
**Kurzbeschreibung:** Web-basierte Verwaltungsoberfläche für Docker (Container, Netzwerke, Volumes, Stacks). Typischer Port: `9000` (Web-UI). Speichert Konfigurationen in einem Persistenz-Volume (z. B. `portainer_data`).

## Watchtower
**Image:** `containrrr/watchtower`  
**Kurzbeschreibung:** Überwacht Container-Images und aktualisiert laufende Container automatisch, wenn neue Images verfügbar sind. Eignet sich für automatische Updates, erfordert aber Vorsicht (Downtime/Kompatibilität).

## Nginx
**Image:** `nginx`  
**Kurzbeschreibung:** Leistungsfähiger Webserver / Reverse-Proxy. Häufig eingesetzt als HTTPS-Termination oder zum Weiterleiten/Load-Balancing von Diensten. Typische Ports: `80`, `443`. Konfiguration über `conf.d` und Volumes für Webcontent/Zertifikate.
