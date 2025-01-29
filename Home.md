Welcome to the tourdebar_2 wiki!


🏗 Architektur des Projekts


Bearbeiten
📡 Frontend (Browser)  <====>  🎮 Backend (Flask)  <====>  🗄 Supabase (PostgreSQL + Echtzeit)
🌍 Hauptkomponenten
1️⃣ Frontend (HTML, JavaScript, WebSockets)

Läuft im Browser der Spieler
Zeigt den aktuellen Spielstatus an
Schickt Aktionen (z. B. „Bier trinken“) und Backend
Reagiert auf Echtzeit-Updates
2️⃣ Backend (Flask, Render gehostet)

Flask-Server mit REST-API für Spielverwaltung
WebSockets für Echtzeit-Updates
Verbindung zu Supabase (CRUD-Operationen)
3️⃣ Datenbank (Supabase, PostgreSQL)

Speichert Spielstände, Spieler & Teams
Unterstützt Echtzeit-Updates
Flask liest/schreibt Daten über Supabase-API
🖼 Diagramm der Architektur
Hier eine vereinfachte Übersicht der Kommunikation:


Bearbeiten
🌍 Frontend (Browser)
   ├── Spielstatus abrufen (GET /game_state)
   ├── Aktion senden (POST /join_game, WebSocket "player_action")
   └── Echtzeit-Updates empfangen (WebSocket "update_game")

🎮 Flask-Backend (Render)
   ├── REST-API für Spielverwaltung (Flask)
   ├── WebSockets für Live-Updates (Flask-SocketIO)
   ├── Datenbank-Anfragen an Supabase
   └── Spiel-Logik (z. B. Teamwechsel, Punkte berechnen)

🗄 Supabase (PostgreSQL + Realtime)
   ├── Speichert Spieler & Teams
   ├── Synchronisiert Spielstände in Echtzeit
   ├── Sendet Live-Updates an Flask/WebSockets
   └── API-Zugriff für CRUD-Operationen
🛠 Detaillierter Ablauf (Spielstart & Aktionen)
1️⃣ Spieler ruft die Webseite auf
Der Browser lädt die HTML-Seite mit JavaScript
JavaScript öffnet eine WebSocket-Verbindung zum Flask-Server
2️⃣ Spieler tritt einem Team bei
Spieler klickt auf „Beitreten“
Frontend (JS) sendet eine Anfrage an Flask:






