Open Git Bash

Go to your directory, which is generally C:\Users\your_user\git\your_folder

You will see a line stating (other than the folder you are in) the branch in blue, where your are working.

Apri il terminale nella directory del progetto ed esegui:

git branch

Il branch con l’asterisco (*) è quello su cui stai lavorando. Se non è il branch su cui vuoi mandare le modifiche, passa al branch desiderato.

Se devi spostarti su un branch esistente:

git checkout nome-branch

Oppure, se vuoi creare un nuovo branch e passare subito ad esso:

git checkout -b nome-nuovo-branch

2. Aggiungi le modifiche al repository locale

    Controlla quali file sono stati modificati:

git status

Se ti dice Untracked files vuol dire che alcuni files non sono tracciati, se vuoi tracciarli fai git add .

Se vuoi aggiungere tutti i file modificati:

git add .

In alternativa, puoi specificare singoli file:

    git add percorso/del/file

3. Crea un commit

    Scrivi un messaggio descrittivo che spieghi le modifiche apportate:

git commit -m "Descrizione delle modifiche apportate"