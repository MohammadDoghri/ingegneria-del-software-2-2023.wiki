Welcome to the ingegneria-del-software-2-2023 wiki!

Questa è una fork della repository che abbiamo usato per collaborare, riscontrando problemi con heroku usando l'altra.


Sezione Introduttiva
• Membri del Team:

[Mohammad Doghri](https://github.com/MohammadDoghri)

[Davide Battaglia](https://github.com/DavideBattaglia)

[Marco Bertolini](https://github.com/MarcoBertolini1998)

• Project idea: applicazione per rendere disponibili e noleggiare le proprie biciclette 

• Links

• [Github repository](https://github.com/MohammadDoghri/ingegneria-del-software-2-2023/)

• [Api docs](https://rentbike.herokuapp.com/api-docs/)

• [Heroku](https://rentbike.herokuapp.com/)

> UTENTE COMUNE
> > email: "user@user"

> > password: "user"

> UTENTE ADMIN (possibilità di rendere tutte le bici nuovamente disponibili)
> > email: "admin@admin"

> > password: "admin"



Sezione generale

• Organizzazione Repository:

Models = modelli per creazione collections database;

Test = racchiude i file .js per la fase di test;

Routes = racchiude tutte le api;

Vievs = raccoglie tutte le pagine .ejs;

Server.js = creazione del server e collegamento a mongodb.

• Strategia di Branching: useremo una featured based strategy

• Product backlog ([link a Milestone #4](https://docs.google.com/document/d/1nPuM-8mJvaq38wRGazf-ADvMYxeSWDWmGBdxsxJnWlE/edit?usp=sharing))

• Definizione di “Done” : Il codice è revisionato/testato da un altro membro del team la documentazione è scritta e revisionata Il codice è adeguatamente commentato Le richieste delle user stories devono essere soddisfatte almeno in modo essenziale Il codice deve essere condiviso su github 


Sezione Sprint #1 

• Goal:

VETRINA: Come utente voglio avere accesso alla vetrina per visualizzare gli articoli.

PRENOTAZIONI : Come utente voglio verificare la disponibilità di un mezzo in un determinato giorno e voglio prenotare un determinato numero di biciclette.

CARRELLO: Come utente voglio poter visualizzare tutti gli articoli che sto per prenotare.

REGISTRAZIONE: Come nuovo utente voglio registrarmi al sito per poterci accedere.

LOG IN: Come utente voglio identificarmi  per poter accedere al sito web.

• [Sprint Planning](https://docs.google.com/spreadsheets/d/1vsTw-EpXHAbIw0T-XN9pxV8DzcTFY4fyV9VzreHd2pI/edit?usp=sharing) 

• Test cases ([link allo spreadsheet dei test cases per lo sprint](https://docs.google.com/spreadsheets/d/1vbXQQnv6DBWDA3S-jbGIcikTsy4XTv8VRhtxFayY_m0/edit?usp=sharing))

• Sprint retrospective: abbiamo deciso di eliminare almeno per il momento la sezione carrello, perché ci siamo resi conto non sia fondamentale per il progetto.


Sezione Sprint #2 
• Goal:

LOG OUT: Come utente voglio effettuare il log out per essere sicuro che nessuno utilizzi il mio profilo.

UTENTE ADMIN: abbiamo inserito una differenziazione tra utenti;

FUNZIONE LIBERA: funzione per rendere nuovamente disponibili tutte le bici del database.

• [Sprint Planning](https://docs.google.com/spreadsheets/d/1XYy527oJo29UgaKQKvjL4je8ju416ujqGyDEKYiXZmc/edit?usp=sharing) 

• Test cases ([link allo spreadsheet dei test cases per lo sprint](https://docs.google.com/spreadsheets/d/1vbXQQnv6DBWDA3S-jbGIcikTsy4XTv8VRhtxFayY_m0/edit?usp=sharing))

• Sprint retrospective: durante la progettazione ci siamo accorti che fosse necessaria una funzione per cambiare la password sapendo la propria email

Sezione finale

• Lo stack utilizzato e' quello di nodejs express mongoDB per il bakend e pagine ejs per il front il prodotto viene automaticamente deployed su Heroku ad ogni cambiamento alla main branch

• Conclusioni: l'applicazione da noi creata ci sembra efficacie e funzionale seppur essenziale
