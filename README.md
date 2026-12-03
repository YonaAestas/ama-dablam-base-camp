# Ama Dablam Base Camp

Ein 3D-Pixel-Idle-Game im Browser. Es simuliert das Basislager des Ama Dablam (6848 m) im Khumbu, Nepal, über die Jahreszeiten hinweg.

## Spielen

`index.html` im Browser öffnen. Es gibt nichts zu installieren. Eine Internetverbindung ist nötig, weil three.js und die Schriften aus dem Netz geladen werden.

## Was passiert

- **Saisons:** Herbst (ab 25. September), Frühjahr (ab 1. Februar) und Monsun (Juni bis September)
- **Expeditionen:** Teams kommen mit Yaks an, akklimatisieren sich, gehen in Rotationen und brechen zum Gipfel auf
- **Route:** über den Südwestgrat mit Lager 1 (5700 m), Lager 2 am Gelben Turm (5900 m) und Lager 3 (~6100 m)
- **Ereignisse:** Helikopter-Evakuierungen und Wetter (Sturm, Schneefall, Nebel, Regen)
- **Tag und Nacht:** Alpenglühen, Stirnlampen am Grat, Milchstraße, Sternschnuppen
- **Monsun:** grüne Wiesen mit Blumen, Yak-Herde an der Kharka, tiefe Wolken
- **Idle:** Der Spielstand wird im Browser gespeichert und läuft bis zu drei Spieltage weiter, während man weg ist

## Steuerung

- Ziehen dreht die Kamera, Mausrad oder zwei Finger zoomen, Rechtsklick verschiebt
- Knöpfe für Geschwindigkeit, Kameraansichten, Auflösung (480 / 720 / 960), Pixel-Kanten und Beschriftung
- Leertaste pausiert

## Technik

- Eine einzige HTML-Datei mit [three.js](https://threejs.org/) r147 (über jsDelivr)
- Prozedurales Gelände, nach Fotos und einem Panorama vom Basislager geformt
- Eigene Shader für Pixel-Kanten, Oberflächendetails und Milchstraße

## Quellen

- Lagerhöhen nach [SummitClimb](https://www.summitclimb.de/de/touren/expeditionen/asien/ama-dablam)
- Die Agenturnamen im Spiel sind erfunden
