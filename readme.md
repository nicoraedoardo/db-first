# Tabella "AutoUsate"

| Nome colonna          | Tipo di dato  | Attributi            | Indice      |
| --------------------- | ------------- | -------------------- | ----------- |
| id                    | BIGINT        | NOT NULL, UNIQUE, AI | PRIMARY KEY |
| marca                 | VARCHAR(50)   | NOT NULL             |             |
| modello               | VARCHAR(50)   | NOT NULL             |             |
| anno_immatricolazione | YEAR          | NOT NULL             |             |
| chilometri            | INT           | NOT NULL             |             |
| carburante            | VARCHAR(20)   | NOT NULL             |             |
| cambio                | VARCHAR(20)   |                      |             |
| cilindrata            | INT           |                      |             |
| potenza_cv            | INT           |                      |             |
| colore                | VARCHAR(30)   |                      |             |
| numero_proprietari    | INT           |                      |             |
| prezzo                | DECIMAL(10,2) | NOT NULL             |             |
| disponibile           | BOOLEAN       | NOT NULL             |             |
| targa                 | VARCHAR(15)   | UNIQUE               |             |
| data_arrivo           | DATE          |                      |             |
| note                  | TEXT          |                      |             |
