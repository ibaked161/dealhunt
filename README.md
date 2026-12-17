# 🏷️ DealHunt

**Alle Spiele-Angebote von Steam, PlayStation, Xbox und Nintendo Switch in einer App.**

👉 **Live ansehen: [ibaked161.github.io/dealhunt](https://ibaked161.github.io/dealhunt/)**

DealHunt sammelt die aktuellen Rabatte aus den offiziellen Stores und zeigt sie gemeinsam in einer schnellen, dunklen Web-App, die man auf dem iPhone oder Android-Handy wie eine echte App zum Home-Bildschirm hinzufügen kann.

---

## ✨ Funktionen

- **Alle Plattformen in einer Liste:** Steam, PlayStation (PS4/PS5), Xbox und Nintendo Switch
- **Rund 5.000 PlayStation-Angebote**, die 1.000 beliebtesten Xbox-Angebote, dazu Steam- und Switch-Sales
- **Filter** nach Plattform und Mindestrabatt (ab 50 % / ab 75 %) sowie **🎁 Geschenkt** (Spiele, die normalerweise Geld kosten und gerade gratis sind) und **🆓 Free-to-play** (die beliebtesten dauerhaft kostenlosen Spiele aller vier Plattformen)
- **Suche** nach Spielnamen
- **Sortierung** nach Rabatt, Preis, Name oder „endet bald“
- **Enddatum** der Angebote, wo der Store es verrät
- **PS-Plus-Hinweise:** Mitgliederpreis mit Extra-Rabatt oder „In PS Plus Extra/Premium enthalten“
- **Preisverlauf:** Tippen auf ein Spiel zeigt die Preiskurve, Tiefst- und Höchstpreis – bei PlayStation zusätzlich Sonys Tiefstpreis der 30 Tage vor dem Angebot (zeigt, ob der Rabatt echt ist)
- **Eigene Spiele erkennen:** Steam-Name und PSN-Online-ID eingeben – Spiele aus deiner Steam-Bibliothek und PlayStation-Spiele, die du schon gespielt hast, werden markiert und lassen sich ausblenden
- **Spiele und DLCs getrennt:** Umschalter für Spiele, DLCs oder beides; mit Konto zusätzlich der Reiter „Meine DLCs“ mit reduzierten Erweiterungen für deine eigenen Spiele
- **Merkliste** ⭐ – wird lokal auf deinem Gerät gespeichert; über die Suche findest du auch Spiele, die gerade nicht reduziert sind, und kannst sie dir merken
- Ein Tipp auf ein Spiel öffnet es direkt im jeweiligen Store
- Kein Konto, keine Anmeldung, keine Werbung

## 📱 Auf dem Handy installieren

1. [ibaked161.github.io/dealhunt](https://ibaked161.github.io/dealhunt/) in Safari (iPhone) oder Chrome (Android) öffnen
2. **Teilen → Zum Home-Bildschirm** (iPhone) bzw. **⋮ → App installieren** (Android)
3. Fertig – DealHunt startet jetzt wie eine normale App

## 🛠️ Wie es funktioniert

DealHunt besteht aus zwei Teilen:

- **Die App** – dieses Repo: eine einzige [`index.html`](index.html) mit Oberfläche, Filtern, Suche und Merkliste, gehostet über **GitHub Pages**.
- **Ein kleiner Daten-Dienst** auf Cloudflare, der die aktuellen Angebote aus den Stores abruft, aufbereitet, 3 Stunden zwischenspeichert und einmal täglich alle Preise für den Preisverlauf speichert. Browser dürfen die Store-Seiten aus Sicherheitsgründen (CORS) nicht direkt abfragen, deshalb läuft dieser Schritt auf dem Server.

Alle Preise gelten für den **deutschen Store in Euro**. Es werden keine Konten, Passwörter oder API-Schlüssel benötigt.

## 🗺️ Geplant

- [ ] Filter, der Billig-Sammlungen und Shovelware ausblendet
- [ ] Benachrichtigung, wenn ein Spiel auf der Merkliste im Angebot ist
- [ ] Weitere Länder und Währungen

## ⚠️ Hinweis

DealHunt ist ein privates Hobbyprojekt und steht in **keiner Verbindung** zu Valve, Sony Interactive Entertainment, Microsoft oder Nintendo. Alle Marken, Spielnamen und Bilder gehören ihren jeweiligen Inhabern. Die Preise werden direkt aus den öffentlichen Store-Seiten gelesen – maßgeblich ist immer der Preis im jeweiligen Store. Die genutzten Store-Schnittstellen sind nicht offiziell dokumentiert und können sich jederzeit ändern.
