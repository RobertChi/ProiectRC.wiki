**Transmission Control Protocol**

Este un protocol de comunicație care asigură schimbul de date intre dispozitive. TCP permite transmisia de informații in ambele direcții, ceea ce inseamnă că poate trimite si primi date in același timp. Protocolul organizează datele in pachete. Pe langă datele care trebuie transferate, pachetele conțin și informații de control. Orice pierdere a datelor este detectată si corectată, altfel TCP fiind un protocol sigur.



**Modelul Serviciului TCP**

Serviciul TCP trebuie asigurat atat de emitator cat si de receptor deoarece se bazează pe principiul end-to-end și folosește sockeți. Fiecarui socket îi corespunde un număr cu rol de adresă numit adresa IP a destinatarului si un alt numar alcatuit din 16 biti numit port. Pentru ca serviciul TCP să fie obținut trebuie realizată explicit o conexiune între mașina care transmite mesajul și cea care îl recepționează. 
Astfel TCP poate fi comparat cu o conexiune telefonica din punct de vedere al modului în care utilizatorul vede această conexiune. Diferența de baza este dată de faptul că mesajele sunt transmise prin intermediul pachetelor fără a bloca o linie telefonica în cazul netransmiterii de informație.
Modul de operare al protocolului TCP implica existenta a trei faze: realizarea conexiunii, transmiterea informației și intreruperea conexiunii.
Ea poate fi realizata astfel:


**Socket**

Este un tip de comunicare între un server și un client, în care datele sunt transmise în timp real (live), datele sunt transmise la milisecundă de la server la client, sau invers (comunicație duplex).





