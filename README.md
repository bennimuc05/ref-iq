# REF IQ Website

Offizielle Website von REF IQ – der App für Schiedsrichter.
Weniger Zweifel. Mehr Entscheidungen.

Launch 2027 geplant. Beta-Warteliste auf der Website.

Optionales Konto mit Synchronisierung zwischen Geräten; ohne Konto bleibt alles lokal auf dem Gerät.

Optional: Du musst dein Postfach nicht verbinden. REF IQ funktioniert auch ohne IMAP vollständig und ohne Einschränkung. Du kannst eine Ansetzungs-E-Mail einfach kopieren und einfügen oder mit REF IQ teilen – das Spiel wird genauso eingetragen. Die IMAP-Anleitung (`imap-anleitung.html`) ist nur für alle, die die Automatik möchten.

## Dateien

- `index.html` – Startseite mit Beta-Warteliste (Bilder sind als Data-URIs eingebettet, damit die Seite als eine Datei funktioniert)
- `imap-anleitung.html` – Schritt-für-Schritt-Anleitung für die optionale IMAP-Automatik (GMX, WEB.DE, Yahoo, iCloud, Gmail und andere)
- `404.html` – Fehlerseite im REF-IQ-Design
- `og-image.png` – Vorschaubild für Links (Open Graph / Twitter) und Favicon der Unterseiten
- `sitemap.xml`, `robots.txt` – für Suchmaschinen

## Technik und Cache (ehrlich)

Die Website läuft auf GitHub Pages. GitHub Pages erlaubt **keine eigenen HTTP-Header**: `Cache-Control`, `Expires` oder Sicherheits-Header lassen sich dort nicht selbst setzen – die Auslieferung und das Caching steuert GitHub. Meta-Angaben wie `http-equiv="Cache-Control"` werden von Browsern für das HTTP-Caching praktisch ignoriert und wären hier nur Schein-Genauigkeit, deshalb stehen keine in den Seiten.

Es gibt bewusst **keinen Service Worker**: Bei einer kleinen statischen Website wäre der Nutzen gering, das Risiko aber real, dass Besucher nach einem Update eine veraltete Version aus dem Cache sehen (stale content). Wenn die Website einmal eigene Assets mit Dateinamen-Hashes bekommt, kann man das neu bewerten.

Bilder auf der Startseite sind eingebettet (Data-URIs). Dadurch ist `index.html` groß, braucht aber keine weiteren Requests. Nicht-hero Bilder nutzen `loading="lazy"` und `decoding="async"` mit festen `width`/`height` gegen Layout-Shift; das eigentliche Laden spart das bei eingebetteten Bildern nicht, nur Dekodieren und Rendern werden verschoben. Als eigene Dateien auslagern wäre erst sinnvoll, wenn die Bilder als Binärdateien ins Repository kommen.
