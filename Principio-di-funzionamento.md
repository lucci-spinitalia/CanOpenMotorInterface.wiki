Il programma canopenshell accetta i comandi direttamente dal suo standard input ed accetta determinati comandi a seconda dello stato in cui si trova.
Appena viene inizializzato tramite il comando CT0, crea nella cartella temporanea "/tmp" una named pipe su cui scrivere le posizioni aggiornate dei motori, più altre informazioni accessorie. 

_ATTENZIONE_
_Il programma canopenshell è stato scritto per aggiornare i dati sui motori con una frequenza di 100 Hz. Per evitare rallentamenti consistenti e ritardi in scrittura, è' estremamente importante che la cartella "/tmp" sia mappata in ram._
