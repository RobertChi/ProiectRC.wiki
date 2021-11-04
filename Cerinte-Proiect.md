**Transfer fișiere – controlul congestiei**

* Două view-uri: unul pentru transmisie, unul pentru recepție 
* Două sau mai multe perechi de instanțe ale aplicației (tx-rx) trebuie să poată să ruleze pe aceleași mașini sau în același LAN  
* Comunicația va fi implementată prin datagrame UDP  
* Formatul pachetelor va fi stabilit de echipă  
* View-ul pentru recepție trebuie să permită „pierderea” voită a unor pachete pentru a putea demonstra funcționarea mecanismului  
* Posibilitatea de configurare a mecanismului de control (dacă este aplicabil)  
* Se va implementa (la alegere) unul dintre mecanismele de control specifice TCP (vezi lista https://en.wikipedia.org/wiki/TCP_congestion_control) 
