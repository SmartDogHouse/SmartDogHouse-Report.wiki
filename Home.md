Welcome to the Report wiki!
## Istruzioni d'uso per il team

### Aggiungere un task/issue relativo al report
- Nella Project board creare una nota e convertire la nota in Issue /oppure/ creare una Issue e assengarla alla Project Board
- Assegnare eventualmente l'issue ad una milestone (ce n'è una per capitolo)

### Aggiungere un capitolo/sottocapitolo relativo al report
#### Capitolo
- creare una milestone con il nome del capitolo
- generare tante issue quanti i sottocapitoli e assegnarli alla milestone. 
#### Sottocapitolo
- Nella Project board creare una nota con il nome del sottocapitolo e convertire la nota in Issue /oppure/ creare una Issue e assengarla alla Project Board
- Assegnare l'issue alla milestone (ce n'è una per capitolo)

## Generare il sito web in locale
- Clonare la repo
- Clonare la repo per lo stile di pandoc
- Installare Docker
- Eseguire:
```sudo docker run --rm --volume "`pwd`:/data" --user `id -u`:`id -g` pandoc/latex:latest -d ./pandoc-uikit/config.yaml   -o ./index.html main.tex```

