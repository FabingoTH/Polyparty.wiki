Welcome to the Polyparty wiki!

Used Resources:
Models via https://poly.pizza/. For detailled credits see ../kotlin/cga/exercise/game/Scene.

# TODOS [M:Meike; Fa:Fabian; Fe:Felix]

## Framework:

### Modelle 

- zu Scene hinzufügen (+ Texturen/TexMapping in Blender hinzufügen) [M - DONE für Overworld]

- Spielfiguren raussuchen und in OpenGL laden [M]


### Shaderimplementierung

- Cel-Shading (Toon Shading) und/oder Shadow-Mapping angucken

- Licht/Schatten (Tageslicht)

### Skybox-Implementierung 

- mit extra Code oder einfache Kugel mit Textur [Fa - DONE (erstmal)]



## Game-Logic: 

### 0. Allgemein

0.0 Game Interface? ("Choose Your Character", Win Screen, etc.)

0.2 2-Spieler-Lösung (Kamera/Scene Graph wie?)

### 1. Overworld/Hub

1.1 "Press Button to start game" (?) und Teleportierung (von Overworld zu einzelnen Games) -> Kamerapositionen [M]

1.2 Collision (statisch, für nicht-bewegende Objekte z.B. Bäume im Garten) [M]

### 2. Springseil

2.1 Springen (gravity faken maybe) 

2.2 Timing beim Springen (oder Collision)

2.3 Seil animieren

2.4 allg. Game Logic (wann verloren/gewonnen, etc.)

2.5 fixed Cam 

3.4 Spielort (wo man hinteleportiert wird) gestalten - am Besten im Einklang mit dem main-Garten (dem Gartenschlauch entsprechendes Seil in grün o.ä.)

### 3. Sortierspiel

3.1 Interaktion mit Objekten/Gegenständen (drag&drop? oder mit keys?)

3.2 fixed Cam (Perspektivenwechsel - first person?)

3.3 allg. Game Logic (Wie wird die Ordnung der Gegenstände geprüft? Wie wird die Richtigkeit überprüft? Zeitlimit? Abbruch wenn einer alles richtig hat? ...)

3.4 Spielort (wo man hinteleportiert wird) gestalten - am Besten im Einklang mit dem main-Garten (vllt. gleiche Gegenstände o.ä.)





