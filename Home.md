Welcome to the Polyparty wiki!

Used Resources:
Models via https://poly.pizza/. For detailled credits see ../kotlin/cga/exercise/game/Scene.

# TODOS 

[M:Meike; Fa:Fabian; Fe:Felix]

## Framework

### Modelle 

- zu Scene hinzufügen (+ Texturen/TexMapping in Blender hinzufügen) [M - DONE für Overworld]

- Spielfiguren raussuchen und in OpenGL laden [M]

- Hüpfanimation [Fa - DONE]

### Shader-Implementierung

- Cel-Shading (Toon Shading) und/oder Shadow-Mapping [Fe]

- Licht/Schatten (Tageslicht)

### Skybox-Implementierung 

- mit extra Code oder einfache Kugel mit Textur [Fa - DONE (erstmal)]


## Game-Logic

### Allgemein

- Game Interface? ("Choose Your Character", Win Screen, o.ä.) [Fa]

- 2-Spieler-Lösung (Kamera/Scene Graph wie?) [M]

- Orbit Camera [Fa]

### Overworld/Hub

- "Press Button to start game" (?) und Teleportierung (von Overworld zu einzelnen Games) -> Kamerapositionen [M]

- Collision (statisch, für nicht-bewegende Objekte z.B. Gartenwände) [M - Done]

### Springseil

- Springen (gravity faken maybe) [Fe]

- Timing beim Springen (oder Collision) [Fe]

- Seil animieren [Fe]

- allg. Game Logic (wann verloren/gewonnen, etc.) [Fe]

- fixed Cam [Fe]

- Spielort (wo man hinteleportiert wird) gestalten - am Besten im Einklang mit dem main-Garten (dem Gartenschlauch entsprechendes Seil in grün o.ä.)

### Sortierspiel

- Interaktion mit Objekten/Gegenständen (drag&drop? oder mit keys?)

- fixed Cam (Perspektivenwechsel - first person?)

- allg. Game Logic (Wie wird die Ordnung der Gegenstände geprüft? Wie wird die Richtigkeit überprüft? Zeitlimit? Abbruch wenn einer alles richtig hat? ...)

- Spielort (wo man hinteleportiert wird) gestalten - am Besten im Einklang mit dem main-Garten (vllt. gleiche Gegenstände o.ä.)





