# Update: AmneziaWG

Das ursprüngliche Konzept aus der [README](README.md) wurde übernommen: WireGuard als Split-Tunnel-VPN, Pi-hole als DNS-Server und WGDashboard zur Verwaltung. Hier steht nur, was sich geändert hat.

## Hintergrund

In der Schule und in manchen anderen öffentlichen Netzwerken hat mein normaler WireGuard-VPN nicht funktioniert. Dort gibt es eine DNS-Sperre und der Verbindungsaufbau wurde offenbar blockiert. Das ist ein Problem, weil ich meine Dienste zu Hause und die DNS-Filterung über Pi-hole auch unterwegs nutzen möchte.

Ein VPN-Anbieter wie Proton VPN hat mit seinem Stealth-Protokoll zwar funktioniert, aber der Verkehr wird dabei nicht nach Hause geleitet. Ich hätte also weder Zugriff auf meine Heimserver noch meinen Pi-hole gehabt. Deshalb wollte ich eine Lösung, die ähnlich unauffällig ist, aber weiterhin bei mir zu Hause endet.

## Was sich geändert hat

Ich nutze jetzt zusätzlich **AmneziaWG**. Das ist eine abgewandelte Version von WireGuard, die ihren Datenverkehr verschleiert. Firewalls erkennen den Verkehr dadurch nicht mehr so leicht als WireGuard.

Der Rest ist größtenteils gleich geblieben:

- WGDashboard unterstützt AmneziaWG, ich konnte also die gleiche Oberfläche weiterverwenden.
- Ich habe eine neue Konfiguration neben der alten angelegt. Der alte WireGuard-Server läuft unverändert weiter, so konnte ich in Ruhe testen.
- Die neue Konfiguration hat ein eigenes Subnetz, damit sich beide nicht in die Quere kommen.
- Auf dem Handy brauche ich jetzt die AmneziaWG-App statt der normalen WireGuard-App, weil die normale App die Verschleierung nicht versteht.

## Neuer Port

Der alte VPN lief auf einem ungewöhnlichen Port. Solche Ports werden in öffentlichen Netzwerken oft gesperrt. Der neue läuft deshalb auf **Port 443 (UDP)**. Der wird eher durchgelassen, weil er auch für moderne Webseiten genutzt wird.

Mein Webserver nutzt zwar ebenfalls Port 443, aber über TCP. Weil TCP und UDP getrennte Ports sind, kommen sich beide nicht in die Quere. In der Fritz!Box habe ich dafür eine eigene Freigabe nur für UDP und nur für IPv4 angelegt.

## Split-Tunneling und DNS

Hier hat sich nichts geändert. Durch den Tunnel laufen weiterhin nur die DNS-Anfragen zu Pi-hole und die Verbindungen zu meinem Heimnetz. Der restliche Internetverkehr geht direkt über das jeweilige Netzwerk raus.

Das hat bei der DNS-Sperre den Vorteil, dass die Anfragen verschlüsselt im Tunnel nach Hause laufen. Das Netzwerk vor Ort sieht sie dadurch nicht und kann sie auch nicht blockieren.
