# MarthPOS · Vom QR-Code bis zur Rechnung

**Lernprojekt für Anwendungsentwicklung und Systemintegration** · [Zurück zum Profil](https://github.com/Shehryar-Marth)

Ein Gast an Tisch 4 bestellt über das Handy. Die Küche sieht den Auftrag, beginnt mit der Zubereitung und meldet das Essen als fertig. Der Service bestätigt die Ausgabe und kann die Rechnung auf mehrere Personen aufteilen. Alle Buchungen sind simuliert.

## Ein Test mit der letzten Portion

Die Küche hat zwölf Portionen. Elf sind bereits bestellt. Zwei Gäste versuchen gleichzeitig, die letzte Portion zu bestellen.

| Anfrage | Beobachtetes Ergebnis |
| --- | --- |
| Erste erfolgreiche Buchung | HTTP 200 · Der Bestand sinkt auf null. |
| Konkurrierende Buchung | HTTP 409 · Die letzte Portion ist bereits vergeben. |
| Stornierung vor der Zubereitung | Eine Portion ist wieder verfügbar. |

Entscheidend ist der Zeitpunkt der Bestandsprüfung. Der Server sperrt den Datensatz mit `SELECT … FOR UPDATE`, prüft die Menge und speichert Bestellung und Bestand in derselben Transaktion. Die zweite Transaktion wartet und liest anschließend den aktualisierten Bestand.

## Aufbau der Java-Version

```mermaid
flowchart TD
    G["Gast · QR-Code für Tisch 1 bis 6"] --> A["Spring Boot · Java 21"]
    K["Küche"] --> S["Spring Security · Rollenprüfung"]
    D["Service und Verwaltung"] --> S
    S --> A
    A --> P[("PostgreSQL · Bestellungen und Bestand")]
```

| Bereich | Umsetzung |
| --- | --- |
| Gastansicht | Deutsche und englische Speisekarte, Warenkorb, Service-Ruf und Bestellstatus |
| Backend | Der Server berechnet Preise in Cent und prüft Mengen, Rollen und Statuswechsel. |
| Netzwerk | Die geöffneten Ansichten fragen alle drei Sekunden nach Änderungen. |
| Betrieb | Docker Compose definiert getrennte Dienste für Anwendung und Datenbank. Die Konfiguration liest Passwörter aus Umgebungsvariablen. |

## Was wurde geprüft?

- **Zugriffsrechte** – Gäste können keine Küchenbons bearbeiten. Der Service kann keine Vorräte nachfüllen.
- **Wiederholte Anfragen** – Ein erneuter Versuch mit derselben Bestellkennung erzeugt innerhalb der letzten 500 Kennungen keinen zweiten Auftrag.
- **Neustart** – Nach einem Neustart von Spring Boot war die abgeschlossene Rechnung weiterhin in PostgreSQL vorhanden.

Die Integrationstests liefen lokal mit Java 21 und PostgreSQL 16.4. Der Docker-Start wurde noch nicht getestet. Eine separate private Webdemo läuft mit Cloudflare Workers und D1.

## Grenzen und nächste Schritte

Für sechs Tische ist ein gemeinsamer JSONB-Datensatz übersichtlich. Bei vielen gleichzeitigen Bestellungen müssten dadurch auch unabhängige Tische aufeinander warten. Als nächsten Schritt möchte ich Bestellpositionen und Vorräte auf eigene Tabellen verteilen und die Wartezeiten vergleichen.

Das Projekt entstand mit KI-Unterstützung. Quellcode und Webdemo sind privat. Es gibt keine Verbindung zu einem echten Restaurantbetrieb oder Zahlungsdienst.
