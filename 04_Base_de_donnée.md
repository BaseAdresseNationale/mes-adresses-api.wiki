# Information DB

La Base de donnée est PostgresSQL

Elle utilise les extensions:
- `CREATE EXTENSION IF NOT EXISTS postgis;`
- `CREATE EXTENSION IF NOT EXISTS "uuid-ossp";`

Les ids PRIMARY KEY des tables sont des [ObjectId MongoDB](https://www.mongodb.com/docs/manual/reference/method/ObjectId/), stocker sous forme de varchar(24). Cela est du a la rétro-compatibilité avec le legacy qui utilisait une base de donnée MongoDB

# Schema DB

![postgres mes-adresses-api drawio](https://github.com/user-attachments/assets/991b94c6-f36a-4c5a-a35c-33086c097ddf)
