# Tabella "AutoUsate"

# Struttura tabella "AutoUsate"

| Nome colonna          | Tipo di dato | Attributi            | Indice      |
| --------------------- | ------------ | -------------------- | ----------- |
| id                    | BIGINT       | NOT NULL, UNIQUE, AI | PRIMARY KEY |
| marca                 | VARCHAR(50)  | NOT NULL             |             |
| modello               | VARCHAR(50)  | NOT NULL             |             |
| anno_immatricolazione | YEAR         | NOT NULL             |             |
| chilometri            | INT          | NOT NULL             |             |
| carburante            | VARCHAR(20)  | NOT NULL             |             |
| cambio                | VARCHAR(20)  |                      |             |
| cilindrata            | INT          |                      |             |
| potenza_cv            | INT          |                      |             |
