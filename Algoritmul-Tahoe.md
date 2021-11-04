**Algoritmul Tahoe**

        Când apare o pierdere, se foloseşte retransmisia rapidă, sstresh devine dimensiunea curentă a ferestrei, se reia algoritmul Slow Start, cu dimensiunea iniţială a ferestrei, atunci când se ajunge la pragul sstresh, TCP schimbă algoritmul de evitare a congestiei astfel încât dimensiunea cwnd creşte cu SMS/CWND (creştere liniară). Dacă se primesc trei ACK-uri duplicate (adică patru ACK-uri care recunosc același pachet, care nu sunt salvate pe date și nu modifică fereastra publicitară a receptorului), Tahoe efectuează o retransmisie rapidă, setează pragul de pornire lentă la jumătate din congestia curentă fereastră, reduce fereastra de congestie la 1 MSS și se resetează la starea de Slow Start.


**Algoritmul Slow Start **

        Transmiterea pachetelor este conditionata de primirea de catre transmitator a unor ACK-uri (acknowledgements). Astfel apare o problema atunci cand o conexiune incepe pentru prima data, pentru ca pentru a trimite pachete receptorului avem nevoie de ACK-uri trimise catre transmitator. Pentru a trece peste aceasta problema, algoritmul Tahoe dicteaza ca atunci cand o conexiune incepe sau reincepe dupa pierderea unui pachet, conexiunea TCP trebuie sa treaca printr-o procedura numita Slow Start. 
	Astfel, algoritmul Slow Start sugereaza ca transmitatorul are fereastra de congestie de dimensiune 1, adica poate trimite doar un pachet, iar la fiecare ACK primit din partea receptorului, fereastra de congestie se dubleaza. Deci, numarul de pachete creste exponential pentru fiecare ACK primit, pana la pierderea unui pachet, moment in care conexiunea se intrerupe si dimensiunea ferestrei de congestie se reseteaza la 1.
	Algortimul Tahoe detecteaza pierderea pachetelor prin timeout-uri. Daca dupa o perioada de timp predefinita de la transmiterea unui pachet, acesta nu primeste niciun ACK atunci pachetul este considerat pierdut si se reia conexiunea, incepand cu pachetul pierdut.


**Controlul Congestiei**

        Pentru a evita congestia, Algoritmul Tahoe foloseste “Additive Increase Multiplicative Decrease”. Pierderea unui pachet este considerat un semn de congestie, iar Tahoe seteaza dimensiunea ferestrei de congestie la 1 si trece in algoritmul de Slow Start. Apoi dimesniunea ferestrei creste continuu pana la aparitia unui timeout, deci a unui pachet pierdut, moment in care se reia algoritmul Slow Start.




