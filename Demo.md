# [Indice](https://github.com/v1enna/moto-db/wiki) ⮊ Provare la demo

MotoDB include di default 4 operazioni indicate in `Config` e uno script SQL nella directory `/sql/`. Se non si desidera provare la demo (utile per verificare la corretta installazione del software) è possibile saltare in toto questo pagina.

Un ideale script di creazione del database ha la seguente struttura:
- Distruggere il database e lo schema, se esistono
- Distruggere eventuali utenti, se ne esistono
- Creare il database e lo schema
- Creare l'utente
- Fornire i permessi all'utente

Tutto ciò va eseguito **prima di creare le tabelle**, in cima al file _.sql_. Di sdeguito è possibile trovare lo snippet contenuto nell'archivio scaricato e che si suggerisce di implementatare nel proprio script SQL. Il file di popolamento del database, invece, non richiede particolari modifiche.

```sql
USE mysql;
DROP USER IF EXISTS 'example_username'@'localhost';
CREATE USER 'example_username'@'localhost' IDENTIFIED BY 'example_password';
DROP DATABASE IF EXISTS example_database;
CREATE DATABASE example_database;
GRANT ALL ON example_database.* TO 'example_username'@'localhost';
SET SQL_SAFE_UPDATES = 0;
USE example_database;
```

**Sostituisce `example_database`, `example_database` e `example_database` con ciò che si preferisce, ed inserire in `Config` i valori inseriti. 

Lanciato lo script sopraindicato, è possibile creare una tabella di prova indicata e popolarla.

```sql
CREATE TABLE example_table(
	id int NOT NULL,
	nome varchar(16) NOT NULL,
    cognome varchar(16) NOT NULL,
    
    PRIMARY KEY(id)
);
```

```sql
INSERT INTO example_table VALUES 
	(0, "Raffaele", "Zheng"),
	(1, "Mario", "Rossi"),
    (2, "Jolyne", "Kujo"),
    (3, "Francesco", "Rossi");
```

Assicurarsi che i dati siano stati aggiunti correttamente tramite `SELECT * FROM example_table`.

Adesso è possibile compilare `App` ed eseguire le quattro operazioni esemplificative proposte, e cioè:
```sql

# Operazione 1
# Seleziona tutti i dati di esempio.
SELECT * FROM example_table

# Operazione 2
# Seleziona solo la colonna 'nome' dai dati d'esempio, in base all'ID.
SELECT nome FROM example_table WHERE id = {ID Esempio}

# Operazione 3
# Seleziona solo la colonna 'id' dai dati d'esempio, in base al nome e al cognome.
SELECT id FROM example_table WHERE nome = \"{Nome}\" AND cognome = \"{Cognome}\"
# Si notino i caratteri di escape (\) prima degli apici.

# Operazione 4
# Svuota la tabella d'esempio.
DELETE FROM example_table
```

In modo del tutto analogo a come è stata inizializzata questa demo, è possibile riprodurre gli stessi risultati sulla propria realtà d'interesse, a patto che si abbiano già le query delle operazioni e gli script di creazione e popolamento del database.