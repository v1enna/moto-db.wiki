# [Indice](https://github.com/v1enna/moto-db/wiki) ⮊ Esempi di operazioni

Questa pagina propone alcuni esempi comuni di query implementabili nel proprio progetto, e vuole essere un punto di riferimento in caso di incertezza su comune implementare una certa operazione della realtà d'interesse in `Operation` di MotoDB.

Una `Operation` è definita come segue.
```java
new Operation(String query, String description)
```

La seguenti Operation ed eventuali varianti di questo tipo, in cui non vengono rispettati i tipi strettamente richiesti, non compileranno.
```java
new Operation("La mia query")
new Operation(La mia query)
new Operation(La mia query, "La mia descrizione")
new Operation("La mia query", La mia descrizione)
new Operation(Type<? extends Object>, ...)
```


La seguente `Operation` verrà caricata correttamente da MotoDB, ma quando si proverà a cliccare sul bottone _Esegui_ nel `QueryViewer`, il database restituirà un errore. In ogni caso, il programma non terminerà la sua regolare esecuzione ed anzi attenderà l'immissione di una nuova operazione.
```java
new Operation("Una query grezza", "Una descrizione")
```

I successivi esempi sono corretti e funzionerebbero se nel database specificato nel `Config` fosse presente la tabella `la_mia_tabella` caratterizzata da `colonna1`, `colonna2` e `colonna3`.
```java
new Operation("SELECT * FROM la_mia_tabella", "Una prima descrizione")
new Operation("SELECT * FROM la_mia_tabella", "Una seconda descrizione)
new Operation("SELECT colonna1, colonna2 FROM la_mia_tabella, "Una terza descrizione")
```

Se voglio che l'utente inserisca un dato in input, utilizzo gli **`Alias`**. Si supponga che `colonna1` e `colonna2` contengano interi.
```java
new Operation("SELECT colonna1, colonna2, colonna3 FROM la_mia_tabella WHERE colonna1 = {Valore}" , "Descrizione")
new Operation("SELECT colonna1, colonna2, colonna3 FROM la_mia_tabella WHERE colonna1 = {Il nome del mio Alias}", "Descrizione")
new Operation("SELECT colonna1, colonna2, colonna3 FROM la_mia_tabella WHERE colonna1 = {Valore 1} AND colonna2 = {Valore 2}", "Descrizione")
```

Adesso, si supponga che `colonna3` contenga stringhe. La prima operazione non produrrebbe il risultato atteso, mentre la seconda e la terza sì.
```java
new Operation("SELECT * FROM la_mia_tabella WHERE colonna3 = {Valore}", "Descrizione")
new Operation("SELECT * FROM la_mia_tabella WHERE colonna3 = '{Valore}'", "Descrizione")
new Operation("SELECT * FROM la_mia_tabella WHERE colonna3 = \"{Valore}\"", "Descrizione")
```

E' possibile concatenare delle stringhe sia nella query che nella descrizione.
```java
new Operation("SELECT *" + " FROM la_mia_tabella", "Descrizione")
new Operation("SELECT * FROM la_mia_tabella WHERE" + " colonna3 = '{Valore}'", "La" + " mia " + "descrizione")
```

**Non c'è un vero limite alla complessità della query o alla lunghezza della descrizione.** Si può impiegare qualsiasi tipo di keyword e comando riconosciuto dai driver MySQL (persino `CREATE TABLE ..` o `USE database`, per dire), rendendo questo tipo di utilizzo molto flessibile e comodo.