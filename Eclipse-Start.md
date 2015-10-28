Wenn man das vorbereitete Projekt in Eclipse laufen lassen will (Verbindung zu mysql database herstellen), muss man folgende Anleitung befolgen

## Anleitung

### Neues Projekt erstellen
Erstellt in Eclipse ein neues GWT Projekt. Achtet dabei darauf, dass es MovieMap heisst und dass ihr App-Engine **NICHT** verwendet. Weniger Arbeit gibts wenn ihr euer Package einfach "com" nennt. Wenn mann App Engine verwendet kann man nicht auf meine MySql Datenbank zugreifen. Dies ist für die Entwicklungsphase notwendig und erst wenn wir das App deployen, können wir Google Cloud SQL und somit App Engine verwenden.

### Files ersetzen
Nun müsst ihr die Files, die Eclipse erstellt hat, mit denen vom Github repo ersetzen. Alle an dem richtigen Ort, der im commit angegeben wurde (vielleicht in der History schauen). Verbessert die Fehler, d.h. gebt eure Packages an.

Noch darauf achten, dass in run configurations bei den Arguments am Ende com.MovieMap steht und nicht etwa com.example...
Fertig! Nun solltet ihr die Klasse MovieMap im Super Dev Mode laufen lassen können, mit dem Aufruf localhost:8888 im Browser wird der JavaCode kompiliert und wenn ihr dann den Button betätigt, sollte vorläufig drei Einträge folgen (siehe dazu wiki Eintrag Datenbank).