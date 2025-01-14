# Zoo-Website Dokumentation
Inhaltsverzeichnis
Projektübersicht
Funktionen
Technologien
Installation und Einrichtung
Projektstruktur
Komponentenbeschreibung
Datenmodell
Benutzeranleitung
Zukünftige Erweiterungen

## Projektübersicht
Das Zoo-Website-Projekt ist eine interaktive Webanwendung, die Besuchern eine digitale Plattform bietet, um den Zoo zu erkunden. Die Anwendung ermöglicht den Kauf von Tickets, die Erkundung der Zoo-Karte, das Anzeigen von Informationen über Tiere und die Kontaktaufnahme mit dem Zoo.

### Ziele:
Bereitstellung einer benutzerfreundlichen Plattform zur Erkundung des Zoos.
Möglichkeit zur Vorab-Ticketbuchung.
Informative und ansprechende Präsentation der Tiere.

### Startseite:
Begrüßt die Benutzer mit einer Übersicht des Zoos.
Direkter Zugang zur Ticketbuchung und interaktiven Karte.
Interaktive Zoo-Karte:
Darstellung der Zoo-Karte mit Markern für verschiedene Tiere.
Beim Klicken auf einen Marker werden Informationen zu dem jeweiligen Tier angezeigt.

### Tierseiten:
Detaillierte Informationen über jedes Tier, einschließlich Bilder und Beschreibungen.
Filterfunktion nach Tierkategorien.

### Ticketbuchung:
Benutzer können verschiedene Ticketarten auswählen und kaufen.
Dynamische Preisberechnung basierend auf der Ticketanzahl und -art.

### Kontaktseite:
Informationen zur Kontaktaufnahme und ein Formular für Nachrichten.
Anzeige der Öffnungszeiten und Anfahrtsbeschreibung.
Technologien

### Frontend:
React, React Router

### Styling:
CSS, CSS Grid, Flexbox

### Datenverwaltung: 
Lokale JSON-Daten für Tiere

### Entwicklungstools: 
Visual Studio Code, Node.js, npm

## Installation und Einrichtung

### Voraussetzungen:
Node.js installiert
npm installiert

### Schritte zur Installation:
Repository klonen:
bash
Code kopieren
git clone https://github.com/timeo2342/Modul322abschluss.git

### Zum Projektverzeichnis wechseln:
cd zoo-website

### Abhängigkeiten installieren:
npm install

### Projekt starten:
npm start

### Projektstruktur:

zoo-website

> public

> > aussichtsplatform.jpg

> > elefanten.jpg

> > favicon.ico

> > Fütterungszeit.jpg

> > Giraffen.webp

> > index.html

> > Karte.png

> > logo192.png

> > logo512.png

> > Löwen.jpg

> > manifest.json

> > Pinguine.avif

> > robots.txt

> > Sehenswürdigkeiten.jpg

> > tiere.jpg

> > Tiershow.jpg

> src

> > components

> > > Navigation.js

> > > Navigation.css

> > pages

> > > AnimalsPage.css

> > > AnimalsPage.js

> > > AttractionsPage.css

> > > AttractionsPage.js

> > > ContactPage.css

> > > ContactPage.js

> > > HomePage.css

> > > HomePage.js

> > > MapPage.css

> > > MapPage.js

> > > TicketsPage.css

> > > TicketsPage.js

> > App.css

> > App.js

> > App.test.js

> > index.css

> > index.js

> > logo.svg

> > reportWebVitals.js

> > setupTests.js

> > zooData.js

> .gitignore

> package-log.json

> package.json

> README.md

## Komponentenbeschreibung
### 1. App.js
Hauptkomponente der Anwendung.
Definiert das Routing zwischen verschiedenen Seiten (Home, Tickets, Map, etc.).

### 2. HomePage.js
Enthält die Begrüßung, kurze Informationen über den Zoo und den "Jetzt Tickets buchen" Button.

### 3. MapPage.js
Zeigt die interaktive Karte des Zoos.
Marker für Tiere, die bei Klick detaillierte Informationen anzeigen.

### 4. AnimalsPage.js
Listet die Tiere im Zoo mit Filteroptionen nach Kategorien.

### 5. TicketsPage.js
Ermöglicht den Kauf von Tickets.
Dynamische Berechnung des Gesamtpreises basierend auf Ticketanzahl und -art.

### 6. ContactPage.js
Stellt die Kontaktinformationen bereit.
Ein Formular zur Kontaktaufnahme mit dem Zoo.
Datenmodell
Die Tierdaten werden lokal in der Datei zooData.js verwaltet. 

## Ein Beispiel für ein Tierobjekt:

`const zooAnimals = [`
  `{`
    `id: 1,`
    `name: "Elefanten",`
    `description: "Die Elefanten sind die größten Landtiere der Erde.",`
    `image: "/elefanten.jpg",`
  `},`
  `{`
    `id: 2,`
    `name: "Löwen",`
    `description: "Löwen sind soziale Großkatzen, die in Rudeln leben.",`
    `image: "/loewen.jpg",`
  `},`
  `{`
    `id: 3,`
    `name: "Pinguine",`
    `description: "Pinguine sind flugunfähige Vögel, die in der Antarktis leben.",`
    `image: "/pinguine.jpg",`
  `},`
`];`

## Benutzeranleitung

### 1. Navigation:

### Home: 
Startseite mit Begrüßung und Schnellzugriff auf Tickets.

### Map: 
Interaktive Karte zur Erkundung der Tiere im Zoo.

### Animals: 
Übersicht aller Tiere mit Filteroptionen.

### Tickets: 
Seite zur Buchung von Tickets.

### Contact:
Kontaktformular und Informationen.


### 2. Interaktion:

### Karte: 
Klicken Sie auf die Marker, um mehr über die Tiere zu erfahren.
Ticketbuchung: 
Wählen Sie die gewünschte Ticketart und Anzahl aus, um die Gesamtpreise zu sehen.

## Usability-Tests:
### Wir haben die ganze Webseite gut durchgetestet:

> Button

> Links

> Filterfunktionen

> Walkthrough von Benutzeroberfläche wurde durchgeführt

## Barrierefreiheit:

> Unsere Webseite kann von allen Menschen genutzt werden

## Zukünftige Erweiterungen
### Backend-Integration: 
Einführung einer echten Backend-Datenbank zur Speicherung von Tierdaten und Ticketkäufen.

### Benutzeranmeldung: 
Registrierungs- und Login-System für Benutzer.

### Erweiterte Karte: 
Hinzufügen von Routen und weiteren interaktiven Elementen auf der Karte.

### Mehrsprachigkeit: 
Unterstützung für mehrere Sprachen.