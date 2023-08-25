Welcome to the Polyparty wiki!

Used Resources:
Models via https://poly.pizza/. For detailled credits see ../kotlin/cga/exercise/game/Scene.

# TODOS 

[M:Meike; Fa:Fabian; Fe:Felix]

## Framework

### Modelle 

- zu Scene hinzufügen (+ Texturen/TexMapping in Blender hinzufügen) [M - DONE für Overworld, WIP für Memorize Game]

- Spielfiguren raussuchen und in OpenGL laden [M - bis jetzt: Eichhörnchen + Schnecke]

- Hüpfanimation [Fa - DONE]

### Shader-Implementierung

- Cel-Shading (Toon Shading) und/oder Shadow-Mapping [Fe]


### Skybox-Implementierung 

- mit extra Code oder einfache Kugel mit Textur [Fa - DONE (erstmal)]


## Game-Logic

### Allgemein

- Game Interface? ("Choose Your Character", Win Screen, o.ä.) [Fa] // kinda cancelled bzw. wird einfach in blender gemacht

- 2-Spieler-Lösung (Kamera/Scene Graph wie?) [M/Fa - done more or less]

- Orbit Camera [Fa - Done]

### Overworld/Hub

- "Press Button to start game" (?) und Teleportierung (von Overworld zu einzelnen Games) -> Kamerapositionen [Fa - Done] - gelöst: Scene-Wechsel

- Collision (statisch, für nicht-bewegende Objekte z.B. Gartenwände) [M - Done]

### Springseil

- Springen (gravity faken maybe) [Fe]

- Timing beim Springen (oder Collision) [Fe]

- Seil animieren [Fe]

- allg. Game Logic (wann verloren/gewonnen, etc.) [Fe]

- fixed Cam [Fe]

- Spielort (wo man hinteleportiert wird) gestalten - am Besten im Einklang mit dem main-Garten (dem Gartenschlauch entsprechendes Seil in grün o.ä.)

### Memorize-Spiel [M]

- Interaktion mit Objekten/Gegenständen (mit keys?) [M - Done]

- fixed Cam (Perspektivenwechsel - first person?) [M - Done]

- allg. Game Logic (Wie wird die Richtigkeit überprüft? Win Handling, etc.) [M - Done] 

- Spielort (wo man hinteleportiert wird) gestalten - am Besten im Einklang mit dem main-Garten (vllt. gleiche Gegenstände o.ä.) [M]

### Racing-Game [Fa] (?)





